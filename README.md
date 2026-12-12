# TP : Serveur DNS BIND9 (cache, zones, secondaire et sécurisation)

**Université Cheikh Anta Diop – École Supérieure Polytechnique**
Département Génie Informatique – Licence 3 GLSI A – Module : Service réseau avancé
Enseignant : Dr. KEBA GUEYE – Année 2026-2027

**Réalisé par :**

* El Hadji Makhtar DRAMÉ (travail individuel : serveur Ubuntu sous VirtualBox, client Windows)

---

## Sommaire

1. [Introduction et objectifs](#introduction-et-objectifs)
2. [Environnement et adaptations](#environnement-et-adaptations)
3. [Étape 1 : Cache récursif, redirecteur et ACL](#étape-1--cache-récursif-redirecteur-et-acl)
4. [Étape 2 : Zone directe](#étape-2--zone-directe)
5. [Étape 3 : Zone inverse](#étape-3--zone-inverse)
6. [Étape 4 : Intégration avec Kea (DHCP)](#étape-4--intégration-avec-kea-dhcp)
7. [Étape 5 : Serveur secondaire ns2](#étape-5--serveur-secondaire-ns2)
8. [Étape 6 : Sécurisation](#étape-6--sécurisation)
9. [Difficultés rencontrées et solutions](#difficultés-rencontrées-et-solutions)
10. [Limites et points non réalisés](#limites-et-points-non-réalisés)
11. [Conclusion](#conclusion)

---

## Introduction et objectifs

Le **DNS** (*Domain Name System*) traduit les noms de machines en adresses IP (résolution directe) et les adresses IP en noms (résolution inverse). **BIND9** est le serveur DNS le plus répandu sous Linux.

Ce TP a pour objectifs :

* installer BIND9 comme **cache récursif** avec un redirecteur (*forwarder*) et une liste de contrôle d'accès (ACL) limitée au réseau local ;
* créer une **zone directe** (SOA, NS, A, CNAME, MX, TXT) et une **zone inverse** (PTR) ;
* faire distribuer le serveur DNS et le domaine par le serveur DHCP Kea ;
* configurer un **serveur secondaire** avec transfert de zone (`allow-transfer`, `notify`) ;
* sécuriser le serveur : masquage de la version, filtrage du port 53, contrôle des transferts de zone, analyse des journaux.

## Environnement et adaptations

Le sujet prévoit plusieurs machines (ns1, ns2, dhcp, srv-web, client). Le TP étant réalisé seul, les machines sont représentées ainsi :

| Rôle | Nom | Adresse | Réalisation |
|---|---|---|---|
| Serveur DNS primaire | `ns1.glsi.local` | `192.168.1.127` | Machine virtuelle Ubuntu 24.04 (service `named`) |
| Serveur DNS secondaire | `ns2.glsi.local` | `192.168.1.128` | **Simulé sur la même machine** : deuxième instance de BIND (service `named-ns2`, configuration `/etc/bind/ns2/`), sur une adresse IP alias |
| Serveur web / SSH / noVNC | `srv-web.glsi.local` | `192.168.1.20` | Adresse IP alias de la même machine |
| Serveur DHCP (Kea) | `dhcp.glsi.local` | `192.168.1.5` | Enregistrement DNS (Kea tourne sur la machine du TP précédent) |
| Serveur de messagerie | `mail.glsi.local` | `192.168.1.127` | Enregistrement DNS pour l'exemple du MX |
| Client | `pc` | `192.168.1.40` | Machine physique Windows, DNS réglé sur `192.168.1.127` |

Autres adaptations par rapport au sujet :

* le domaine est **`glsi.local`** (au lieu de `groupeX.lab`) et le réseau **`192.168.1.0/24`** (au lieu de `192.168.X.0/24`) ;
* les commandes sont saisies depuis Windows par une connexion SSH vers la machine Ubuntu ;
* les `dig` affichent l'avertissement *« .local is reserved for Multicast DNS »* : le suffixe `.local` est réservé au DNS multicast (mDNS). Il est sans conséquence pour ce TP, car les requêtes sont envoyées explicitement à notre serveur.

---

## Étape 1 : Cache récursif, redirecteur et ACL

Un serveur **récursif** résout les noms externes pour le compte de ses clients. Il garde les réponses en **cache** pour répondre plus vite aux requêtes suivantes. Un **redirecteur** (*forwarder*) envoie les requêtes externes à des serveurs choisis (ici Google et Cloudflare), et une **ACL** limite qui peut utiliser le serveur.

### Installation

```bash
sudo apt install bind9 bind9utils bind9-doc -y
sudo systemctl status named
```

### Configuration (`/etc/bind/named.conf.options`)

```
options {
    directory "/var/cache/bind";

    // Masquer la version de BIND
    version "none";

    // ACL : on n'accepte les requetes que du LAN et de localhost
    recursion yes;
    allow-recursion { 192.168.1.0/24; 127.0.0.0/8; };
    allow-query     { 192.168.1.0/24; 127.0.0.0/8; };

    // Forwarder : requetes externes vers Google et Cloudflare
    forwarders {
        8.8.8.8;
        1.1.1.1;
    };

    dnssec-validation auto;

    // Ecoute sur localhost et sur l'IP de ns1
    listen-on { 127.0.0.1; 192.168.1.127; };
    listen-on-v6 { any; };
};
```

![Configuration de named.conf.options](images/01-config-options-cache-acl.png)

| Directive | Rôle |
|---|---|
| `recursion yes` | Active la résolution récursive |
| `allow-recursion` / `allow-query` | Réservent le service au réseau `192.168.1.0/24` et à la machine locale |
| `forwarders` | Les requêtes externes sont envoyées à `8.8.8.8` (Google) et `1.1.1.1` (Cloudflare) |
| `dnssec-validation auto` | Validation DNSSEC des réponses |
| `listen-on` | Le serveur écoute sur `127.0.0.1` et sur son adresse `192.168.1.127` |

### Vérification et redémarrage

```bash
sudo named-checkconf
sudo systemctl restart named
```

`named-checkconf` ne renvoie aucune erreur.

![Vérification et redémarrage](images/02-verification-redemarrage-named.png)

### Test du cache : deux requêtes identiques

```bash
dig @192.168.1.127 google.com
dig @192.168.1.127 google.com
```

| Requête | Query time | TTL des réponses |
|---|---|---|
| 1re (cache vide) | **53 ms** | 127 |
| 2e (cache rempli) | **1 ms** | 114 |

La première requête passe par le redirecteur. La seconde est servie directement par le cache : le temps de réponse tombe à 1 ms et le TTL a diminué (127 → 114), ce qui montre que la réponse vient du cache et décompte son temps de vie.

![Comparaison du Query time](images/03-cache-query-time.png)

---

## Étape 2 : Zone directe

La zone `glsi.local` est déclarée dans `named.conf.local` (voir l'étape 5), et ses enregistrements sont dans `/etc/bind/zones/db.glsi`.

![Fichier de zone db.glsi](images/04-zone-directe-db-glsi.png)

| Type | Enregistrement | Rôle |
|---|---|---|
| **SOA** | `ns1.glsi.local.` / `admin.glsi.local.`, serial 3 | Autorité de la zone et paramètres de transfert (refresh 604800, retry 86400, expire 2419200, TTL négatif 604800) |
| **NS** | `ns1`, `ns2` | Serveurs de noms de la zone |
| **A** | `ns1` → .127, `ns2` → .128, `dhcp` → .5, `srv-web` → .20, `mail` → .127 | Noms des machines fixes |
| **CNAME** | `ssh`, `novnc`, `www` → `srv-web.glsi.local.` | Alias vers le serveur web |
| **MX** | `10 mail.glsi.local.` | Serveur de messagerie du domaine |
| **TXT** | `"TP DNS solo - glsi.local"` | Texte libre |

### Validation de la zone

```bash
sudo named-checkzone glsi.local /etc/bind/zones/db.glsi
```

![named-checkzone : OK](images/05-named-checkzone-directe.png)

### Tests avec dig

```bash
dig @192.168.1.127 srv-web.glsi.local
dig @192.168.1.127 ssh.glsi.local
dig @192.168.1.127 novnc.glsi.local
dig @192.168.1.127 TXT glsi.local
```

Toutes les réponses sont `NOERROR` avec le flag `aa` (réponse faisant autorité). Pour `ssh` et `novnc`, la réponse contient le CNAME **puis** l'enregistrement A de `srv-web` (`192.168.1.20`).

![Résolution de srv-web](images/06-dig-srv-web.png)

![Résolution du CNAME ssh](images/07-dig-cname-ssh.png)

![Résolution du CNAME novnc](images/08-dig-cname-novnc.png)

![Enregistrement TXT](images/09-dig-txt.png)

### Connexion SSH par nom

Depuis Windows, dont le DNS est réglé sur `192.168.1.127` :

```powershell
ssh makhtxr@ssh.glsi.local
```

Le nom est résolu en `192.168.1.20` (via le CNAME) et la connexion à la machine Ubuntu réussit.

![SSH par nom](images/10-ssh-par-nom.png)

---

## Étape 3 : Zone inverse

La zone inverse `1.168.192.in-addr.arpa` associe une adresse IP à un nom grâce à des enregistrements **PTR**. Elle est définie dans `/etc/bind/zones/db.inv` (serial 4) : un PTR par machine fixe, avec **un seul nom par adresse**.

![Fichier de zone db.inv](images/11-zone-inverse-db-inv.png)

```bash
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/zones/db.inv
```

![named-checkzone de la zone inverse](images/12-named-checkzone-inverse.png)

### Tests avec dig -x

```bash
dig @192.168.1.127 -x 192.168.1.127
dig @192.168.1.127 -x 192.168.1.20
dig @192.168.1.127 -x 192.168.1.5
dig @192.168.1.127 -x 192.168.1.128
```

| Adresse | Nom retourné |
|---|---|
| `192.168.1.127` | `ns1.glsi.local.` |
| `192.168.1.20` | `srv-web.glsi.local.` |
| `192.168.1.5` | `dhcp.glsi.local.` |
| `192.168.1.128` | `ns2.glsi.local.` |

![PTR de ns1](images/13-dig-x-ns1.png)

![PTR de srv-web](images/14-dig-x-srv-web.png)

![PTR de dhcp](images/15-dig-x-dhcp.png)

![PTR de ns2](images/16-dig-x-ns2.png)

---

## Étape 4 : Intégration avec Kea (DHCP)

Le serveur DHCP Kea distribue aux clients l'adresse du serveur DNS et le nom de domaine, avec les options `domain-name-servers` et `domain-name` de `/etc/kea/kea-dhcp4.conf` :

```bash
sudo grep -A6 "domain-name" /etc/kea/kea-dhcp4.conf
```

Les clients DHCP reçoivent désormais **`192.168.1.127`** (le serveur ns1) comme DNS et **`glsi.local`** comme domaine.

![Options DNS de Kea](images/17-kea-options-dns.png)

---

## Étape 5 : Serveur secondaire ns2

Un serveur **secondaire** garde une copie de la zone obtenue par **transfert de zone** depuis le primaire. Il continue de répondre si le primaire tombe. Le primaire prévient le secondaire d'un changement avec la directive `notify`, et le secondaire compare le **numéro de série** (serial) du SOA pour savoir s'il doit recharger la zone.

### Configuration du primaire (`/etc/bind/named.conf.local`)

Chaque zone autorise le transfert vers les deux adresses et notifie ns2 :

```
zone "glsi.local" {
    type master;
    file "/etc/bind/zones/db.glsi";
    allow-transfer { 192.168.1.127; 192.168.1.128; };
    notify yes;
    also-notify { 192.168.1.128; };
};

zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.inv";
    allow-transfer { 192.168.1.127; 192.168.1.128; };
    notify yes;
    also-notify { 192.168.1.128; };
};
```

![named.conf.local du primaire](images/18-named-conf-local-transfert.png)

### Simulation de ns2

ns2 est une deuxième instance de BIND lancée sur la même machine :

* configuration dédiée : `/etc/bind/ns2/named.conf` (avec `named.conf.options` et `named.conf.local`) ;
* service systemd `named-ns2` (`named -c /etc/bind/ns2/named.conf -u bind -f`) ;
* écoute sur l'adresse alias `192.168.1.128` ;
* zones déclarées en `type slave`.

### Transfert de zone

Les fichiers `db.glsi.ns2` et `db.inv.ns2` apparaissent dans `/var/cache/bind/` : ils ont été créés par le **transfert de zone** depuis ns1.

```bash
ls -l /var/cache/bind/
```

![Fichiers de zone transférés](images/19-fichiers-transferes-ns2.png)

### ns2 répond avec autorité

```bash
dig @192.168.1.128 srv-web.glsi.local
```

La réponse est `NOERROR`, avec le flag `aa` et l'adresse `192.168.1.20` : ns2 répond lui-même avec autorité, grâce à sa copie de la zone.

![ns2 répond avec autorité](images/20-dig-ns2-srv-web.png)

### Propagation d'une modification

Le serial de la zone a été incrémenté sur ns1 (3 → 4). Le même numéro est lu sur ns2 :

```bash
dig @192.168.1.128 SOA glsi.local
```

Le SOA retourné par ns2 contient le serial **4** : la modification a été propagée.

![Propagation du serial](images/21-propagation-serial.png)

Le journal de `named-ns2` montre aussi les notifications reçues de ns1 pour les deux zones, avec `zone is up to date` :

![Alias IP, état de ns2 et notifications](images/23-alias-ip-statut-ns2.png)

La capture montre les trois adresses de l'interface `enp0s3` (`192.168.1.127`, `192.168.1.20` et `192.168.1.128`), le service `named-ns2` en **active (running)**, et les notifications `received notify … zone is up to date`.

### Tentative de transfert depuis le client

Depuis Windows, une demande de transfert de zone complet (AXFR) est refusée :

```
nslookup
> server 192.168.1.127
> set type=AXFR
> glsi.local
*** ns1.glsi.local ne parvient pas à trouver glsi.local : Query refused
```

Seules les adresses `192.168.1.127` et `192.168.1.128` sont autorisées par `allow-transfer`.

![AXFR refusé depuis le client](images/22-axfr-refuse-client.png)

### Arrêt du primaire : la résolution continue

Pour vérifier que le secondaire est autonome, on arrête ns1, on interroge ns2, puis on relance ns1 :

```bash
sudo systemctl stop named
dig @192.168.1.128 srv-web.glsi.local
sudo systemctl start named
```

Alors que ns1 est arrêté, ns2 répond toujours : `NOERROR`, flag `aa`, `srv-web.glsi.local` → `192.168.1.20`. Il sert la zone à partir de sa propre copie.

![Résolution par ns2 pendant l'arrêt de ns1](images/30-arret-ns1-resolution-ns2.png)

Le service `named-ns2` n'a pas été interrompu par l'arrêt de ns1 : il est **active (running)** depuis le 11 décembre à 20:30:47 (13 heures plus tôt). Dès que ns1 est relancé, il lui envoie une notification pour les deux zones (`received notify … zone is up to date`, 09:44:10).

![ns2 reste actif et reçoit les notifications de ns1](images/31-ns2-reste-active.png)

---

## Étape 6 : Sécurisation

### Transfert de zone restreint

Les transferts sont limités par `allow-transfer` aux deux serveurs DNS (voir l'étape 5). Le refus de l'AXFR depuis un poste du réseau le prouve.

### Masquage de la version de BIND

La directive `version "none";` est ajoutée aux options de **ns1** et de **ns2** (`/etc/bind/ns2/named.conf.options`). Sans elle, une requête de type CHAOS révèle la version exacte (`9.18.39-0ubuntu0.24.04.9-Ubuntu`), ce qui aide un attaquant à chercher des failles connues.

```bash
dig @192.168.1.127 version.bind CHAOS TXT
dig @192.168.1.128 version.bind CHAOS TXT
```

Les deux serveurs répondent maintenant **`"none"`**. (L'avertissement `recursion requested but not available` est normal : une requête CHAOS n'est jamais récursive.)

![Version masquée sur ns1](images/26-version-masquee-ns1.png)

![Version masquée sur ns2](images/27-version-masquee-ns2.png)

### Filtrage du port 53

Le pare-feu `ufw` n'autorise le port 53 (TCP et UDP) que depuis le réseau `192.168.1.0/24` :

```bash
sudo ufw allow from 192.168.1.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.1.0/24 to any port 53 proto tcp
sudo ufw status verbose
```

La politique par défaut est `deny (incoming)`. La règle `6080/tcp` visible dans la liste a été ouverte temporairement pour le test noVNC.

![Pare-feu ufw](images/28-pare-feu-ufw.png)

### Analyse des journaux

```bash
sudo journalctl -u named --since "10 min ago"
```

Le journal montre la commande de rechargement reçue (`received control channel command 'reload'`), le rechargement de `/etc/bind/named.conf`, puis le chargement des zones, sans message d'erreur dans l'extrait.

![Journaux de named](images/29-journaux-named.png)

---

## Difficultés rencontrées et solutions

| Problème | Solution |
|---|---|
| Avertissement `.local is reserved for Multicast DNS` dans les `dig` | Sans conséquence : le suffixe `.local` est réservé au mDNS, mais les requêtes sont envoyées directement à notre serveur. Un domaine comme `groupeX.lab` (sujet) évite l'avertissement |
| `dig -x 192.168.1.127` renvoyait deux noms (`mail` et `ns1`) | Un seul PTR par adresse a été conservé dans `db.inv` |
| La version de BIND était toujours visible après un premier essai | La directive `version "none";` n'avait pas été enregistrée dans le fichier : réécriture complète de `named.conf.options` avec `tee`, puis redémarrage |
| **ns2 s'arrêtait à chaque redémarrage de ns1** | Les deux instances partagent la même machine et le même canal de contrôle `rndc` (127.0.0.1:953) : l'ordre d'arrêt de ns1 atteignait ns2. Ajout de `controls { };` dans `/etc/bind/ns2/named.conf` pour désactiver ce canal sur ns2 |

Le journal de ns2 montre l'arrêt reçu (`received control channel command 'stop'`) :

![Diagnostic : arrêt de ns2](images/24-diagnostic-arret-ns2.png)

Après la correction, le fichier `named.conf` de ns2 contient `controls { };`, ses options contiennent `version "none";`, et le service reste actif après un redémarrage de ns1 (le journal reçoit les notifications de ns1 sans interruption) :

![Correction : controls { } sur ns2](images/25-correction-controls-ns2.png)

---

## Limites et points non réalisés

* **Clé TSIG :** une clé HMAC-SHA256 (`ns1-ns2-key`) a été générée, mais elle **n'est pas activée** dans la configuration finale. Le transfert de zone est protégé uniquement par l'ACL sur les adresses IP (`allow-transfer`). Une clé TSIG authentifierait en plus les serveurs par signature cryptographique. Le secret de la clé n'est volontairement pas publié.
* **Test sur un client DHCP :** les options DNS de Kea sont configurées (étape 4), mais le test `ping srv-web` (nom court) sur un client n'a pas été réalisé.
* **Accès noVNC par nom :** la résolution du nom `novnc.glsi.local` est validée (CNAME, étape 2). Le test dans un navigateur n'est pas présenté.
* **ns2 simulé :** ns2 partage la machine de ns1 : l'arrêt du service `named` de ns1 n'affecte pas ns2, mais une panne de la machine entière les arrêterait tous les deux, contrairement à un secondaire sur un hôte distinct.

## Conclusion

Ce TP a permis de mettre en place un serveur DNS BIND9 complet : un cache récursif avec redirecteur (le temps de réponse passe de 53 ms à 1 ms à la seconde requête), des zones directe et inverse validées par `named-checkzone` et `dig`, et la distribution du DNS et du domaine par le serveur DHCP Kea.

Un serveur secondaire, simulé sur la même machine par une seconde instance de BIND, reçoit les zones par transfert, répond avec autorité et reçoit les modifications du primaire grâce à `notify` et au numéro de série. La sécurisation passe par l'ACL de récursion, la restriction des transferts de zone par adresse IP, le masquage de la version, le filtrage du port 53 limité au réseau local et l'analyse des journaux. Le problème rencontré (l'arrêt de ns2 par le redémarrage de ns1) illustre une limite de la simulation sur une seule machine, résolue en désactivant le canal de contrôle partagé.
