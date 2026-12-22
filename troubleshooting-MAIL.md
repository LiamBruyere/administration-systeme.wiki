# Troubleshooting mail – Situation 1

- auteur : Bruyere Liam 
- date : 21/12/2026 
- usage des IAGs : utilisation de claude opus5.2 en effort moyen pour la correction d’orthographe, la vérification de la bonne structure du document et afin d'avoir des indices lorsque j'étais bloqué

## 1. Bug report

### Signalement
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.   

### Système concerné
Labo GNS3 (version 2.2.49), projet `Admin-I-troubleshooting-mail-2024-1`. Les machines sont des conteneurs Docker, sur le réseau 192.168.0.0/24.

| Machine | Rôle | Adresse IP |
|---|---|---|
| directeur | Poste client (mutt, utilisateur toto) | 192.168.0.10 (DHCP) |
| atelier | Poste client (mutt, utilisateur tutu) | DHCP |
| dhcp | Serveur DHCP | 192.168.0.1 |
| resolver | Résolveur DNS | 192.168.0.2 |
| soa | DNS faisant autorité pour `woodytoys.lab` | 192.168.0.3 |
| mail | Serveur mail (Postfix + Dovecot) | 192.168.0.5 |
| router | Passerelle vers Internet | 192.168.0.254 |

| Logiciel | Rôle | Version |
|---|---|---|
| Postfix | Serveur d'envoi (SMTP) | 3.4.13 |
| Dovecot | Serveur de lecture (IMAP/POP3) | 2.3.7.2 |
| Mutt | Client mail | 1.13.2 |

<img width="728" height="571" alt="image" src="https://github.com/user-attachments/assets/01c7f364-03af-4bf2-95bb-418191bf352e" />

### Étapes pour reproduire le bug
1. Importer le projet dans GNS3 et démarrer toutes les machines.
2. Sur `resolver` et `soa` : `cd /etc/bind && named -g &`
3. Sur `dhcp` : `dhcpd -d &`
4. Sur `mail` : `postfix start`, puis `dovecot`
5. Sur `directeur` : `su - toto`, puis `mutt`
6. Dans mutt, envoyer un mail à tutu :
   1. touche `m`
   2. To: `tutu@woodytoys.lab`, puis Entrée
   3. Subject: test, puis entrée 
   4. écrire un mot : test ensuite ctrl +o, puis entrée, ctrl +x
   5. touche `y` 

### Résultat attendu / résultat obtenu
- **Attendu :** le mail de toto (envoyé depuis le poste du directeur) est accepté par le serveur mail, puis arrive dans la boîte de réception de `tutu@woodytoys.lab`.
- **Obtenu :** le serveur refuse le mail dès l'envoi. Mutt affiche l'erreur `554 5.7.1 ... Recipient address rejected: Access denied` et le mail n'est jamais envoyé.

<img width="2266" height="226" alt="image" src="https://github.com/user-attachments/assets/eb47b3fe-74f1-494f-b634-7fbd360a1141" />


```
SMTP session failed: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied
```

## 2. Collecte des symptômes
L'enquête procède par élimination : on vérifie d'abord ce qui fonctionne (réseau, DNS, lecture des mails) pour isoler la partie en panne, puis on analyse l'envoi avec netstat, les logs de Postfix et Wireshark.

### 2.1 Couche réseau – configuration IP du directeur
**Outil :** `ip a` sur directeur – pour vérifier que le poste a bien reçu une adresse IP.
- **Attendu :** une adresse IP présente dans le réseau de l'entreprise (192.168.0.0/24), attribuée par le DHCP selon la plage (192.168.0.10 - 192.168.0.100)
- **Obtenu :**
```
root@directeur:/# ip a
9: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 02:90:87:94:7c:04 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.10/24 scope global eth0
```
- **Conclusion :** le directeur a bien l'adresse 192.168.0.10, dans le réseau de l'entreprise (192.168.0.0/24). Sa configuration IP est correcte : le DHCP et la configuration réseau du poste ne sont pas en cause.

### 2.2 DNS – résolution du nom du serveur mail
**Outil :** `dig @192.168.0.3 mail.woodytoys.lab` sur soa – pour vérifier que le DNS connaît bien le serveur mail et donne sa bonne adresse IP.
- **Attendu :** `status: NOERROR`, avec dans l'ANSWER SECTION l'adresse du serveur mail : `mail.woodytoys.lab → 192.168.0.5`.
- **Obtenu :**
```
root@soa:/# dig @192.168.0.3 mail.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 65456
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
mail.woodytoys.lab.     86400   IN      A       192.168.0.5
```
- **Conclusion :** soa répond `NOERROR` avec le flag `aa` (réponse du serveur responsable de la zone) : `mail.woodytoys.lab` correspond bien à 192.168.0.5. Le DNS n'est donc pas en cause.

### 2.3 Lecture des mails – mutt sur directeur
**Outil :** mutt sur directeur (compte toto) – pour vérifier que la lecture des mails fonctionne.
- **Attendu :** mutt se connecte au serveur et affiche la boîte de réception de toto avec ses messages.
- **Obtenu :**

<img width="1642" height="1180" alt="image" src="https://github.com/user-attachments/assets/7717c446-2e82-480c-afad-2610537e6df7" />


- **Conclusion :** la boîte de réception de toto s'affiche, donc la lecture fonctionne. Pour y arriver, mutt a dû obtenir l'adresse du serveur grâce au DNS, l'atteindre à travers le réseau, et parler à Dovecot sur le port 143. Ces trois éléments ne sont donc pas en cause : le problème concerne uniquement l'envoi (Postfix, port 25).

### 2.4 Couche transport – netstat sur mail
**Outil :** `netstat -tlnp` sur mail – pour vérifier que Postfix et Dovecot sont démarrés et écoutent sur les bons ports.
- **Attendu :** port 25 (SMTP) → Postfix (`master`), port 143 (IMAP) → Dovecot, accessibles depuis le réseau.
- **Obtenu :**
```
root@mail:/# netstat -tlnp
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:143             0.0.0.0:*               LISTEN      867/dovecot
tcp        0      0 0.0.0.0:25              0.0.0.0:*               LISTEN      861/master
tcp        0      0 0.0.0.0:110             0.0.0.0:*               LISTEN      867/dovecot
tcp6       0      0 :::143                  :::*                    LISTEN      867/dovecot
tcp6       0      0 :::25                   :::*                    LISTEN      861/master
tcp6       0      0 :::110                  :::*                    LISTEN      867/dovecot
```
- **Conclusion :** `master` (Postfix) écoute sur le port 25 (SMTP) et Dovecot sur le port 143 (IMAP), à l'adresse `0.0.0.0`, c'est-à-dire sur toutes les interfaces. Postfix est donc démarré et joignable depuis le réseau : la panne n'est pas un service arrêté ni un mauvais port.

### 2.5 Logs de Postfix
**Outil :** `tail -n 20 /var/log/postfix.log` sur mail – pour voir ce que Postfix enregistre de son côté quand il refuse le mail.
- **Attendu :** Postfix accepte le mail et le met dans sa file d'attente (une ligne avec un numéro de suivi), sans ligne `reject`.
- **Obtenu :**
```
root@mail:/# tail -n 20 /var/log/postfix.log
Dec 21 16:26:58 mail postfix/smtpd[876]: NOQUEUE: reject: RCPT from unknown[192.168.0.10]: 554 5.7.1 <tutu@woodytoys.lab>: Recipient address rejected: Access denied; from=<toto@woodytoys.lab> to=<tutu@woodytoys.lab> proto=SMTP helo=<directeur.woodytoys.lab>
```
- **Conclusion :** Postfix confirme le refus (`reject`, code 554). Le mail n'entre même pas dans la file d'attente (`NOQUEUE`). Surtout, le log indique l'adresse IP du client refusé : 192.168.0.10, c'est-à-dire le poste du directeur.

### 2.6 Wireshark – dialogue SMTP entre directeur et mail
**Outil :** Wireshark sur le câble directeur ↔ Switch, filtre `smtp` – pour suivre le dialogue entre mutt et Postfix étape par étape.
- **Attendu :** un code `250` (OK) à chaque étape, y compris après `RCPT TO`, puis l'envoi du contenu du mail (`DATA`) et sa mise en file d'attente (`250 Ok: queued`).
- **Obtenu :**

<img width="2742" height="422" alt="image" src="https://github.com/user-attachments/assets/aaec2078-65fb-473e-aaf3-0e615827aed2" />

- **Conclusion :** Postfix accepte la connexion, le `HELO` et l'expéditeur toto (`250 Ok`), mais refuse au moment du `RCPT TO` avec le code 554. Le problème ne vient donc pas de toto, mais du droit de la machine 192.168.0.10 à envoyer des mails.

## 3. Identification et description du problème

### Synthèse des indices
- Le poste du directeur a une configuration IP correcte et le DNS donne la bonne adresse du serveur mail (2.1, 2.2).
- La lecture des mails fonctionne : le réseau, le DNS et Dovecot ne sont pas en cause. Le problème concerne uniquement l'envoi (2.3).
- Postfix est démarré et écoute sur le port 25, sur toutes les interfaces (2.4).
- Postfix refuse le mail au moment du `RCPT TO`, avec le code `554 5.7.1 Access denied` (2.5, 2.6).
- L'expéditeur toto est accepté (`250 Ok`), mais les logs montrent que c'est le client **192.168.0.10** qui est refusé (2.5, 2.6).

### Hypothèse
Postfix applique une règle d'accès basée sur l'adresse IP du client : l'adresse du directeur (192.168.0.10) ne fait pas partie des réseaux qu'il autorise à envoyer des mails.

### Vérification de l'hypothèse
Le fichier de configuration principal de Postfix est `/etc/postfix/main.cf`. On l'affiche sans les commentaires :

```
root@mail:/# grep -v '^#' /etc/postfix/main.cf | grep -v '^$'
myhostname = mail.woodytoys.lab
mydomain = woodytoys.lab
myorigin = $mydomain
mydestination = $myhostname localhost.$mydomain localhost $mydomain
smtpd_banner = $myhostname ESMTP $mail_name
mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128
smtpd_relay_restrictions = permit_mynetworks, reject
maillog_file=/var/log/postfix.log
```

Deux lignes expliquent le refus :
- `mynetworks` est la liste des réseaux de confiance de Postfix.
- `smtpd_relay_restrictions = permit_mynetworks, reject` : Postfix accepte le mail si le client fait partie de `mynetworks`, et le refuse sinon.

Le réseau de l'entreprise est **192**.168.0.0/24, mais la configuration indique **182**.168.0.0/24, sans doute à cause d'une faute de frappe. Le directeur (192.168.0.10) ne fait donc partie d'aucun réseau autorisé (ni 182.168.0.0/24, ni 127.0.0.0/8, ni ::1). Postfix applique `reject`, d'où le code 554.

La lecture n'était pas touchée, car elle passe par Dovecot, qui n'utilise pas ce paramètre de Postfix.

**L'hypothèse est confirmée.**

## 4. Proposition de solution

### Correction

Dans le fichier `/etc/postfix/main.cf` du serveur mail, on corrige le réseau autorisé dans la ligne `mynetworks` en remplaçant **182**.168.0.0/24 par **192**.168.0.0/24 :

```
root@mail:/# nano /etc/postfix/main.cf
mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128
```

On vérifie que Postfix lit bien la nouvelle valeur :

```
root@mail:/var/log# postconf mynetworks
mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128
```

On demande ensuite à Postfix de relire sa configuration, sans l'arrêter :

```
root@mail:/var/log# postfix reload
postfix/postfix-script: refreshing the Postfix mail system
```

### Validation

On renvoie un mail de toto à tutu depuis le poste du directeur, en suivant les mêmes étapes que dans le Bug report, et on vérifie le résultat avec les mêmes outils.

**Wireshark (câble directeur ↔ Switch, filtre `smtp`)**

<img width="3122" height="620" alt="image" src="https://github.com/user-attachments/assets/f1df3d47-4e00-46da-b676-7634d6d01689" />


Comparaison avec la capture d'avant la correction :

| Étape | Avant correction | Après correction |
|---|---|---|
| `RCPT TO:<tutu@woodytoys.lab>` | `554 5.7.1 Access denied` | `250 2.1.5 Ok` |
| `DATA` (contenu du mail) | jamais atteint | `354 End data with <CR><LF>.<CR><LF>` |
| Fin de l'envoi | connexion coupée | `250 2.0.0 Ok: queued as 18215AAB93` |

Postfix accepte maintenant le destinataire, reçoit le contenu du mail et le place dans sa file d'attente sous le numéro `18215AAB93`.

**Logs de Postfix (suivi du mail par son numéro)**

`root@mail:/var/log# grep 18215AAB93 /var/log/postfix.log`

> `Dec 21 19:22:16 mail postfix/smtpd[917]: 18215AAB93: client=unknown[192.168.0.10]`
>
> `Dec 21 19:22:16 mail postfix/qmgr[916]: 18215AAB93: from=<toto@woodytoys.lab>, size=463, nrcpt=1 (queue active)`
>
> `Dec 21 19:22:16 mail postfix/local[922]: 18215AAB93: to=<tutu@woodytoys.lab>, relay=local, delay=0.07, delays=0.05/0.01/0/0, dsn=2.0.0, status=sent (delivered to mailbox)`
>
> `Dec 21 19:22:16 mail postfix/qmgr[916]: 18215AAB93: removed`

Le client 192.168.0.10, refusé avant la correction, est maintenant accepté. Le mail passe par la file d'attente puis est livré dans la boîte de tutu (`status=sent (delivered to mailbox)`).

**Réception (mutt de tutu sur atelier)**

<img width="1646" height="1158" alt="image" src="https://github.com/user-attachments/assets/4efe42de-01d0-479b-abb4-d8652d57e159" />

Le mail « test envoie » envoyé par toto apparaît bien dans la boîte de réception de tutu.

### Conclusion

La correction de la ligne `mynetworks` résout le problème : Postfix accepte de nouveau les mails envoyés depuis le réseau de l'entreprise (192.168.0.0/24). Les trois vérifications (Wireshark, logs, réception par tutu) confirment que les employés peuvent à nouveau envoyer des mails.