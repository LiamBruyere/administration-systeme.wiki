# Troubleshooting DNS – Situation 2

- Auteur : Bruyere Liam 
- Date de publication de la première version : 27 novembre 2026
- Exercice : **Situation 2** (`Labo-Admin-I-2024-troubleshooting-dns-2`)

## 1. Bug Report

### Signalement

Le directeur signale qu'il n'arrive plus à accéder aux services internes de l'entreprise (site web `www.woodytoys.lab`). La résolution des noms Internet (ex. `www.google.com`) fonctionne normalement.

### Système concerné

- Simulation GNS3 (version 2.2.49) : projet `Labo-Admin-I-2024-troubleshooting-dns-2`. Les machines sont des conteneurs Docker (images `labo-admin-1/*`).
- Serveurs DNS (`resolver` et `soa`) : BIND 9.18.28-0ubuntu0.20.04.1-Ubuntu
- Serveur DHCP : Internet Systems Consortium DHCP Server 4.4.1

Adressage de l'infrastructure (réseau 192.168.0.0/24) :

| Machine | Rôle | Adresse IP |
|---|---|---|
| dhcp | Serveur DHCP | 192.168.0.1 |
| resolver | Résolveur DNS récursif (utilisé par les clients) | 192.168.0.2 |
| soa | Serveur DNS autoritaire pour `woodytoys.lab` | 192.168.0.3 |
| www | Serveur web | 192.168.0.4 |
| mail | Serveur mail | 192.168.0.5 |
| router | Passerelle vers Internet | 192.168.0.254 |
| direction, atelier | Postes clients (adresse obtenue par DHCP) | 192.168.0.10 – 192.168.0.100 |

<img width="825" height="682" alt="image" src="https://github.com/user-attachments/assets/ae274ca4-fb65-44a9-8173-f4084a6ff747" />

### Étapes pour reproduire le bug

1. Importer le projet dans GNS3 et démarrer toutes les machines (la VM doit disposer d'une connectivité Internet).
2. Sur `dhcp` : `dhcpd -d &`
3. Sur `resolver` et sur `soa` : `cd /etc/bind && named -g &`
4. Sur `direction` : `ping -c 3 www.woodytoys.lab`

### Résultat attendu / résultat obtenu

- **Attendu** : le nom `www.woodytoys.lab` est résolu en 192.168.0.4 et le serveur web répond au ping.
- **Obtenu** : le nom n'est pas résolu.

```
root@direction:/# ping -c 3 www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
```

## 2. Collecte des symptômes

L'analyse procède couche par couche : réseau, transport puis application.

### 2.1 Couche réseau

**Outil : logs du serveur DHCP (`dhcpd -d`) et `ip a` sur `direction`**, pour vérifier que le poste a reçu une configuration IP.

- Output attendu : un échange DHCP complet (DISCOVER, OFFER, REQUEST, ACK) et une adresse dans la plage 192.168.0.10 – 192.168.0.100.
- Output obtenu (extrait des logs de `dhcpd`) :

```
DHCPDISCOVER from 06:15:f7:f0:c1:27 via eth0
DHCPOFFER on 192.168.0.11 to 06:15:f7:f0:c1:27 via eth0
DHCPREQUEST for 192.168.0.11 (192.168.0.1) from 06:15:f7:f0:c1:27 via eth0
DHCPACK on 192.168.0.11 to 06:15:f7:f0:c1:27 via eth0
```

```
root@direction:/# ip a
[...]
10: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 06:15:f7:f0:c1:27 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.11/24 scope global eth0
```

L'adresse MAC de `direction` (06:15:f7:f0:c1:27) correspond à celle de l'échange DHCP : le poste a bien reçu l'adresse 192.168.0.11.

**Outil : `ping`, depuis `direction`, vers l'IP du serveur web.**

- Output attendu : des réponses ICMP Echo Reply.
- Output obtenu :

```
root@direction:/# ping -c 3 192.168.0.4
PING 192.168.0.4 (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4: icmp_seq=1 ttl=64 time=3.75 ms
64 bytes from 192.168.0.4: icmp_seq=2 ttl=64 time=0.981 ms
64 bytes from 192.168.0.4: icmp_seq=3 ttl=64 time=0.228 ms

--- 192.168.0.4 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
```

**Conclusion : le poste a une configuration IP valide et joint le serveur web par son adresse IP. Le serveur est donc accessible : c'est la résolution du nom qui échoue.**

### 2.2 Résolution de noms depuis le client

**Outil : affichage de `/etc/resolv.conf` sur `direction`.**

- Output attendu : `nameserver 192.168.0.2` (adresse du résolveur).
- Output obtenu :

```
root@direction:/# cat /etc/resolv.conf
search woodytoys.lab
nameserver 192.168.0.2
```

Le client utilise bien le résolveur de l'entreprise.

**Outil : `dig` depuis `direction`, pour un nom externe puis pour un nom interne.**

1. `dig www.google.com`
   - Output attendu : `status: NOERROR` avec des adresses IP dans l'ANSWER SECTION.
   - Output obtenu :

```
root@direction:/# dig www.google.com
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12023
;; flags: qr rd ra; QUERY: 1, ANSWER: 8, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.google.com.		280	IN	A	142.251.156.119
[...]
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
```

2. `dig www.woodytoys.lab`
   - Output attendu : `status: NOERROR`, ANSWER SECTION contenant `www.woodytoys.lab. IN A 192.168.0.4`.
   - Output obtenu :

```
root@direction:/# dig www.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 43602
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; AUTHORITY SECTION:
.			10777	IN	SOA	a.root-servers.net. nstld.verisign-grs.com. 2026112700 1800 900 604800 86400

;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
```

Le résolveur répond `NXDOMAIN` (le nom n'existe pas). La section AUTHORITY contient le SOA de la **zone racine d'Internet** (`a.root-servers.net`) et non celui de `woodytoys.lab` (`soa.woodytoys.lab`). La réponse négative vient donc des serveurs racine d'Internet, pour qui le domaine `.lab` n'existe pas, et non de notre serveur autoritaire.

**Conclusion : le résolveur est joignable et résout correctement les noms externes. Pour la zone interne `woodytoys.lab`, il devrait obtenir la réponse auprès du serveur autoritaire `soa` (192.168.0.3), mais la réponse qu'il renvoie provient d'Internet. Le résolveur n'obtient vraisemblablement pas de réponse de `soa` : c'est l'échange entre `resolver` et `soa` qu'il faut observer.**

### 2.3 Échanges DNS du résolveur

**Outil : Wireshark, sur le lien entre `resolver` et le switch, filtre `dns || icmp`.** Le cache du résolveur est d'abord vidé (`rndc flush` sur `resolver`), sans quoi il renverrait directement le `NXDOMAIN` mémorisé (TTL de 10777 s observé ci-dessus) sans contacter `soa`. On exécute ensuite `dig www.woodytoys.lab` sur `direction`.

- Output attendu (situation normale) :
  1. Requête DNS `direction` (192.168.0.11) → `resolver` (192.168.0.2) pour `www.woodytoys.lab`
  2. Requête DNS `resolver` → `soa` (192.168.0.3)
  3. Réponse DNS `soa` → `resolver` contenant 192.168.0.4
  4. Réponse DNS `resolver` → `direction` contenant 192.168.0.4
- Output obtenu :

<img width="1782" height="277" alt="image" src="https://github.com/user-attachments/assets/43303a14-ea39-41df-9bac-7fc2c9df9287" />

On observe que :

- le résolveur transmet bien la requête à 192.168.0.3, port UDP 53 ;
- 192.168.0.3 ne renvoie **pas de réponse DNS** mais un message **ICMP Destination unreachable (Port unreachable)** ;
- [À COMPLÉTER / ajuster selon ta capture : le résolveur interroge ensuite les serveurs racine d'Internet, puis renvoie `NXDOMAIN` au client.]

Un ICMP *Port unreachable* signifie que la machine 192.168.0.3 est joignable, mais qu'**aucun processus n'écoute sur le port UDP 53 de cette adresse**.

**Conclusion : le résolveur contacte le bon serveur, mais `soa` ne répond pas aux requêtes DNS sur son adresse 192.168.0.3. Il faut examiner le service DNS sur `soa`.**

### 2.4 Le serveur autoritaire `soa`

**Outil : `dig` depuis `direction`, en interrogeant directement `soa`.**

- Output attendu : `status: NOERROR`, flag `aa` (réponse autoritaire), adresse 192.168.0.4.
- Output obtenu :

```
root@direction:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused

; <<>> DiG 9.18.28-0ubuntu0.20.04.1-Ubuntu <<>> @192.168.0.3 www.woodytoys.lab
; (1 server found)
;; global options: +cmd
;; no servers could be reached
```

« Connection refused » confirme qu'aucun service n'écoute sur le port 53 de 192.168.0.3.

**Outil : `ip a`, sur `soa`**, pour vérifier que le serveur possède bien son adresse.

```
root@soa:/# ip a
[...]
7: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UNKNOWN group default qlen 1000
    link/ether 92:de:14:9e:cd:60 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.3/24 scope global eth0
```

L'adresse 192.168.0.3 est bien configurée sur `eth0`.

**Outil : `netstat -nltpu`, sur `soa`.**

- Output attendu : `named` à l'écoute sur le port 53 (TCP et UDP) de l'adresse **192.168.0.3**, en plus de 127.0.0.1.
- Output obtenu :

```
root@soa:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      571/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      571/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      571/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      571/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      571/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      571/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           571/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           571/named           
```

Le processus `named` (PID 571) est bien démarré, mais il n'écoute sur le port 53 (TCP et UDP) **que sur 127.0.0.1**. Aucune ligne ne mentionne `192.168.0.3:53`. Le port 953 correspond au canal de contrôle `rndc`. Les lignes sont en double car `named` utilise 2 « listeners » par interface (cf. logs : « using 2 UDP listeners per interface »).

**Outil : logs de démarrage de `named` sur `soa` (`named -g`).**

- Output attendu : une ligne `listening on IPv4 interface lo, 127.0.0.1#53` **et** une ligne `listening on IPv4 interface eth0, 192.168.0.3#53`.
- Output obtenu (extrait) :

```
27-Nov-2026 15:45:51.060 starting BIND 9.18.28-0ubuntu0.20.04.1-Ubuntu (Extended Support Version) <id:>
[...]
27-Nov-2026 15:45:51.069 loading configuration from '/etc/bind/named.conf'
[...]
27-Nov-2026 15:45:51.073 listening on IPv4 interface lo, 127.0.0.1#53
27-Nov-2026 15:45:51.074 generating session key for dynamic DNS
[...]
27-Nov-2026 15:45:51.080 command channel listening on 127.0.0.1#953
[...]
27-Nov-2026 15:45:51.084 zone 0.168.192.in-addr.arpa/IN: loaded serial 2024111501
27-Nov-2026 15:45:51.085 zone woodytoys.lab/IN: loaded serial 2024111501
27-Nov-2026 15:45:51.085 all zones loaded
27-Nov-2026 15:45:51.090 running
```

Les logs confirment que seule l'interface `lo` est utilisée : il n'y a aucune ligne pour `eth0`. Ils montrent aussi que les deux zones (`woodytoys.lab` et la zone inverse) sont chargées sans erreur.

**Outil : `dig` sur `soa` lui-même, en local puis via son adresse réseau.**

```
root@soa:/# dig www.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 9051
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4
;; SERVER: 127.0.0.1#53(127.0.0.1) (UDP)

root@soa:/# dig @192.168.0.3 www.woodytoys.lab
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; communications error to 192.168.0.3#53: connection refused
;; no servers could be reached
```

Interrogé via 127.0.0.1, `soa` répond correctement et de manière autoritaire (flag `aa`, réponse 192.168.0.4). Interrogé via sa propre adresse 192.168.0.3, il refuse la connexion, même en local.

**Conclusion : la zone `woodytoys.lab` est correcte et `named` fonctionne, mais il n'est accessible que via l'adresse de boucle locale 127.0.0.1.**

## 3. Identification et description du problème

Synthèse des indices :

- Le poste a une configuration IP valide et joint les serveurs par IP (2.1) : le problème est applicatif.
- Le client utilise le bon résolveur, qui résout les noms Internet mais renvoie `NXDOMAIN` pour `www.woodytoys.lab`, avec une réponse provenant des serveurs racine d'Internet et non de `soa` (2.2).
- Wireshark montre que le résolveur interroge `soa` (192.168.0.3), qui répond par un ICMP *Port unreachable* (2.3).
- Sur `soa`, `netstat` et les logs de `named` montrent que le service n'écoute que sur 127.0.0.1, alors que l'adresse 192.168.0.3 est bien configurée et que la zone répond en local (2.4).

**Hypothèse : `named` sur `soa` est configuré pour n'écouter que sur l'adresse de boucle locale (directive `listen-on` de BIND). Il ne reçoit donc pas les requêtes que le résolveur lui envoie sur 192.168.0.3. N'obtenant pas de réponse, le résolveur tente de résoudre le nom par lui-même via les serveurs racine d'Internet, qui répondent que `.lab` n'existe pas : le client reçoit `NXDOMAIN`.**

Les noms Internet ne sont pas touchés car le résolveur les résout lui-même via les serveurs racine : il n'a besoin de `soa` que pour la zone `woodytoys.lab` et sa zone inverse.

**Vérification dans la configuration**, fichier `/etc/bind/named.conf` sur `soa` :

```
options {
        directory "/var/cache/bind";
        allow-recursion {
        none;
        };
        recursion no;
        listen-on { 127.0.0.1; };          # <-- n'écoute que sur la boucle locale
        listen-on-v6 { none; };
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        allow-query {127.0.0.1; 192.168.0.0/24;};
};
```

L'hypothèse est confirmée : `listen-on { 127.0.0.1; };` limite l'écoute à l'interface `lo`. La directive `allow-query` autorise pourtant le réseau 192.168.0.0/24, mais elle n'a aucun effet tant que le serveur n'écoute pas sur l'interface qui reçoit ces requêtes.

## 4. Proposition de solution

### Correction

Dans `/etc/bind/named.conf` sur `soa`, on remplace la directive par :

```
listen-on { any; };
```

Ensuite :

1. On vérifie la syntaxe avec `named-checkconf` (aucun output = pas d'erreur).
2. On redémarre `named` sur `soa`.
3. Sur `resolver`, on vide le cache avec `rndc flush`, sinon il continuerait à servir le `NXDOMAIN` mis en cache pendant la panne.

### Validation

Correction appliquée et vérifiée sur `soa` :

```
root@soa:/# sed -i 's/listen-on { 127.0.0.1; };/listen-on { any; };/' /etc/bind/named.conf
root@soa:/# named-checkconf
root@soa:/# named -g > /var/log/named.log 2>&1 &
```

`named` écoute désormais aussi sur l'adresse réseau de `soa` (192.168.0.3:53, en TCP et en UDP) :

```
root@soa:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      595/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      595/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      595/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      595/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      595/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      595/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      595/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      595/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           595/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           595/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           595/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           595/named           
```

Après avoir vidé le cache du résolveur (`rndc flush`), le directeur résout de nouveau le nom via le résolveur et joint le serveur web :

```
root@direction:/# dig www.woodytoys.lab
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 47819
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;www.woodytoys.lab.		IN	A

;; ANSWER SECTION:
www.woodytoys.lab.	86400	IN	A	192.168.0.4

;; Query time: 3 msec
;; SERVER: 192.168.0.2#53(192.168.0.2) (UDP)
;; WHEN: Fri Nov 27 15:58:24 UTC 2026

root@direction:/# ping -c 3 www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=0.304 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.219 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=0.174 ms

--- www.woodytoys.lab ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2058ms
```

La réponse est `NOERROR` avec l'enregistrement `www.woodytoys.lab. IN A 192.168.0.4`, fournie par le résolveur (192.168.0.2), et le ping aboutit.

Le nom `www.woodytoys.lab` est de nouveau résolu en 192.168.0.4 : le directeur peut accéder aux services internes de l'entreprise.
