# Validation de la configuration des ACL

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 02/12/2026
- **Domaine :** Réseau

---

## 1. Contexte du test

Cette procédure valide la politique de filtrage (ACL) déployée sur les interfaces **WAN (DMZ)**, **LAN** et **ADM** du pare-feu, conformément à la matrice de flux *CUB - Table de filtrage*. Les tests vérifient l'application des règles d'autorisation (couches 3, 4 et 7 du modèle OSI) ainsi que le blocage par défaut (*Default Deny*).

| Zone / Interface | Équipements / Cibles clés | Flux autorisés |
| :--- | :--- | :--- |
| **WAN -> DMZ** | Web (`192.36.4.20`, `.21`), DNS (`192.36.4.10`, `.11`) | TCP 80/443, TCP/UDP 53 |
| **LAN** | DMZ Web, Internet (`!RFC1918`), Pare-feu (`192.168.44.254`) | TCP 22/80/443, UDP 123, ICMP |
| **ADM** | Pare-feu (`192.168.4.205`) depuis `192.168.4.192/28` | TCP 22/443, ICMP |

---

## 2. Procédures de validation

### 2.1. [WAN -> DMZ] Accès HTTP/HTTPS aux serveurs Web (Règle 3)

**Objectif :** Vérifier qu'un client externe (WAN) peut joindre les serveurs Web en DMZ sur les ports TCP 80 et 443.

**Commande utilisée :**

```bash title="Depuis un poste WAN"
nc -zv -w 3 192.36.4.20 80 443
```

- `nc` : Utilitaire *Netcat* permettant de tester l'ouverture de sockets TCP/UDP (couche 4).
- `-z` : Mode scan sans envoi de données applicatives.
- `-v` : Mode verbeux affichant le détail de la connexion.
- `-w 3` : Délai d'expiration (*timeout*) fixé à 3 secondes.
- `192.36.4.20 80 443` : Adresse IP du serveur Web DMZ et ports cibles.

**Résultat attendu :**

```bash
Connection to 192.36.4.20 80 port [tcp/http] succeeded!
Connection to 192.36.4.20 443 port [tcp/https] succeeded!
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.2. [WAN -> DMZ] Résolution DNS vers les serveurs NS (Règle 4)

**Objectif :** Vérifier que les requêtes DNS (UDP/TCP 53) depuis le WAN atteignent les serveurs `192.36.4.10` et `192.36.4.11`.

**Commande utilisée :**

```bash title="Depuis un poste WAN"
dig @192.36.4.10 dortmund.cub.sioplc.fr +time=3 +tries=1
```

- `dig` : Outil d'interrogation DNS (couche 7 sur UDP/53 par défaut).
- `@192.36.4.10` : Spécifie le serveur DNS cible en DMZ.
- `+time=3` : Délai d'attente maximal de 3 secondes.
- `+tries=1` : Limite le test à une seule tentative.

**Résultat attendu :**

```bash
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45123
;; SERVER: 192.36.4.10#53(192.36.4.10)
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.3. [WAN -> DMZ] Blocage SSH par Default Deny (Règle 20)

**Objectif :** Vérifier que le port SSH (TCP 22) des serveurs DMZ est strictement bloqué depuis le WAN.

**Commande utilisée :**

```bash title="Depuis un poste WAN"
nc -zv -w 3 192.36.4.20 22
```

- `nc` : Teste l'établissement d'une session TCP (3-way handshake).
- `-z` : Mode scan sans transfert de données.
- `-v` : Affiche le statut de la tentative.
- `-w 3` : Coupe la tentative après 3 secondes si le paquet est *drop*.

**Résultat attendu :**

```bash
nc: connect to 192.36.4.20 port 22 (tcp) timed out: Operation now in progress
```

> [!tip] Vérification des journaux
> Contrôler dans les logs du pare-feu qu'une alerte de refus (*DROP/DENY*) apparaît bien pour le flux `WAN -> 192.36.4.20:22`.

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.4. [LAN -> DMZ] Accès SSH et Web vers la DMZ (Règle 2)

**Objectif :** Valider que les postes du LAN peuvent administrer (TCP 22) et consulter (TCP 80/443) les serveurs Web en DMZ.

**Commande utilisée :**

```bash title="Depuis un poste LAN"
nc -zv -w 3 192.36.4.20 22 80 443
```

- `nc` : Vérifie l'accessibilité des ports TCP cibles.
- `-zv` : Scan de ports en mode verbeux.
- `-w 3` : Timeout de 3 secondes.
- `22 80 443` : Ports SSH, HTTP et HTTPS autorisés par la règle 2 du Firewall LAN.

**Résultat attendu :**

```bash
Connection to 192.36.4.20 22 port [tcp/ssh] succeeded!
Connection to 192.36.4.20 80 port [tcp/http] succeeded!
Connection to 192.36.4.20 443 port [tcp/https] succeeded!
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.5. [LAN -> INTERNET] Accès Web et synchronisation NTP (Règles 3 & 4)

**Objectif :** Vérifier la sortie Internet depuis le LAN sur les ports HTTP/HTTPS (`!RFC1918`) et NTP (UDP 123).

**Commande utilisée :**

```bash title="Depuis un poste LAN"
curl -I --connect-timeout 3 https://1.1.1.1 && ntpdate -q pool.ntp.org
```

- `curl` : Client de transfert HTTP/HTTPS (couche 7).
- `-I` : Récupère uniquement les en-têtes HTTP (*HEAD*).
- `--connect-timeout 3` : Limite le temps de connexion à 3 secondes.
- `ntpdate` : Client de synchronisation horaire NTP (UDP 123).
- `-q` : Mode requête seule (interroge le serveur sans modifier l'horloge locale).

**Résultat attendu :**

```bash
HTTP/2 200
server: cloudflare
...
server 162.159.200.1, stratum 3, offset -0.001245, delay 0.03210
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.6. [INTER-CO -> PARE-FEU] Test ICMP vers le pare-feu (Règle 5)

**Objectif :** Vérifier que le réseau d'interconnexion (`INTER-CO`) peut pinger l'interface `192.168.44.254` du pare-feu.

**Commande utilisée :**

```bash title="Depuis un équipement du réseau INTER-CO"
ping -c 4 192.168.44.254
```

- `ping` : Envoie des requêtes *ICMP Echo Request* (couche 3).
- `-c 4` : Limite l'envoi à 4 paquets.
- `192.168.44.254` : Adresse IP de l'interface du pare-feu.

**Résultat attendu :**

```bash
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.7. [ADM -> PARE-FEU] Accès d'administration et ICMP (Règles 1 & 2)

**Objectif :** Valider l'accès SSH (22), HTTPS (443) et ICMP vers le pare-feu (`192.168.4.205`) depuis le sous-réseau d'administration (`192.168.4.192/28`).

**Commande utilisée :**

```bash title="Depuis un poste ADM (192.168.4.192/28)"
nc -zv -w 3 192.168.4.205 22 443 && ping -c 2 192.168.4.205
```

- `nc -zv -w 3` : Vérifie l'ouverture des ports TCP 22 et 443 avec un timeout de 3 secondes.
- `&&` : Exécute la seconde commande uniquement si la première réussit.
- `ping -c 2` : Envoie 2 requêtes ICMP Echo Request vers l'interface d'administration.

**Résultat attendu :**

```bash
Connection to 192.168.4.205 22 port [tcp/ssh] succeeded!
Connection to 192.168.4.205 443 port [tcp/https] succeeded!
2 packets transmitted, 2 received, 0% packet loss
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................

---

### 2.8. [LAN -> ADM] Validation du cloisonnement de l'interface ADM (Règle 20)

**Objectif :** Vérifier qu'un poste du réseau LAN ne peut pas accéder à l'interface d'administration du pare-feu (`192.168.4.205`).

**Commande utilisée :**

```bash title="Depuis un poste LAN"
nc -zv -w 3 192.168.4.205 22 443
```

- `nc -zv` : Tente d'établir une connexion TCP sur les ports d'administration.
- `-w 3` : Limite l'attente à 3 secondes pour confirmer le blocage silencieux (*DROP*).

**Résultat attendu :**

```bash
nc: connect to 192.168.4.205 port 22 (tcp) timed out: Operation now in progress
nc: connect to 192.168.4.205 port 443 (tcp) timed out: Operation now in progress
```

**Statut :**

- [ ] Ok
- [ ] KO

**Commentaire :**

................................................................................................................................................................................................................................................................................................................................................................
