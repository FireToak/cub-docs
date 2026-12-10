# Mémo d'utilisation de Wireshark

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 09/12/2026
- **Domaine :** Réseau & Sécurité

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Capture de trafic et filtres de capture (BPF)](#3-capture-de-trafic-et-filtres-de-capture-bpf)
- [4. Filtres d'affichage essentiels](#4-filtres-daffichage-essentiels)
- [5. Fonctionnalités fondamentales d'analyse](#5-fonctionnalites-fondamentales-danalyse)
- [6. Fiche rappel des filtres Wireshark](#6-fiche-rappel-des-filtres-wireshark)

## 2. Contexte

**Wireshark** est un analyseur de protocoles réseau permettant de capturer et d'inspecter les paquets circulant sur une interface en temps réel ou depuis un fichier `.pcap` / `.pcapng`. Dans le cadre de l'infrastructure CUB, il est utilisé pour diagnostiquer les anomalies réseau (pertes de paquets, latences, réinitialisations TCP), vérifier la conformité des flux applicatifs (DNS, HTTP, TLS) et valider le chiffrement des communications.

> [!warning] Confidentialité et droits de capture
> Une capture réseau expose l'intégralité du trafic non chiffré (mots de passe en clair, jetons de session, données métier). Limitez toujours la capture au strict nécessaire, stockez les fichiers `.pcapng` dans un espace sécurisé et ne lancez jamais l'interface graphique Wireshark en tant que `root` (ajoutez plutôt l'utilisateur au groupe `wireshark` sous Linux).

## 3. Capture de trafic et filtres de capture (BPF)

3.1. **Distinguer les filtres de capture des filtres d'affichage.** Les filtres de capture utilisent la syntaxe **BPF** (*Berkeley Packet Filter*) et s'appliquent **avant** l'enregistrement des paquets pour réduire la taille des fichiers. Les filtres d'affichage s'appliquent **après** la capture dans la barre principale pour isoler des paquets sans les supprimer.

```text title="Exemples de filtres de capture (syntaxe BPF)"
host 192.168.10.10
net 192.168.10.0/24 and not port 22
tcp port 80 or tcp port 443
```

- `host 192.168.10.10` : Capture uniquement le trafic entrant et sortant de cette adresse IP.
- `net 192.168.10.0/24 and not port 22` : Capture tout le sous-réseau en excluant le trafic SSH (utile pour ne pas polluer la capture avec sa propre session).
- `tcp port 80 or tcp port 443` : Capture uniquement les flux HTTP et HTTPS.

3.2. **Capturer le trafic sur un serveur Linux distant (sans interface graphique).** En environnement serveur, la capture s'effectue en ligne de commande avec `tcpdump` ou `tshark`, puis le fichier est rapatrié pour être analysé dans Wireshark.

```bash title="Capture distante avec tcpdump"
sudo tcpdump -i eth0 -s 0 -w capture_web.pcap host 192.168.10.10 and port 443
```

- `-i eth0` : Spécifie l'interface réseau à écouter (`any` pour toutes les interfaces).
- `-s 0` : (*Snaplen*) Capture l'intégralité de chaque paquet sans le tronquer.
- `-w capture_web.pcap` : Écrit les paquets bruts dans un fichier exploitable par Wireshark.

> [!tip] Capture circulaire pour les incidents intermittents
> Pour surveiller un problème aléatoire sans saturer le disque, utilisez les options de rotation de Wireshark (**Capture > Options > Output > Create a new file automatically** avec *Ring buffer*) ou l'option `-C <Mo> -W <nombre>` avec `tcpdump`.

## 4. Filtres d'affichage essentiels

4.1. **Filtrer par adresse IP et par port.** La barre de filtre d'affichage (en haut de Wireshark) passe au vert lorsque la syntaxe est valide et au rouge en cas d'erreur.

```text title="Filtres IP et ports"
ip.addr == 192.168.10.10
ip.src == 192.168.10.10 && ip.dst == 10.0.0.5
tcp.port == 443 || udp.port == 53
```

- `ip.addr ==` : Affiche les paquets où l'IP est soit source, soit destination.
- `ip.src ==` / `ip.dst ==` : Filtre strictement sur l'IP source ou l'IP de destination.
- `&&` (`and`), `||` (`or`), `!` (`not`) : Opérateurs logiques permettant de combiner plusieurs conditions.

> [!note] Piège classique avec l'opérateur !=
> N'utilisez pas `ip.addr != 192.168.10.10` pour exclure une machine : l'expression reste vraie dès lors que l'autre IP du paquet (source ou destination) est différente. Utilisez toujours `!(ip.addr == 192.168.10.10)`.

4.2. **Filtrer les protocoles applicatifs et rechercher du texte.**

```text title="Filtres applicatifs et recherche de contenu"
dns && dns.qry.name contains "loutik.fr"
http.request.method == "POST"
tls.handshake.extensions_server_name contains "loutik.fr"
frame contains "error"
```

- `contains` : Recherche une chaîne de caractères (sensible à la casse) dans un champ ou dans toute la trame (`frame`).
- `dns.qry.name` : Nom de domaine demandé dans une requête DNS.
- `http.request.method` : Méthode HTTP (`GET`, `POST`, `PUT`, `DELETE`).
- `tls.handshake.extensions_server_name` : Filtre sur le champ **SNI** (*Server Name Indication*) d'une connexion HTTPS pour identifier le domaine contacté malgré le chiffrement.

4.3. **Isoler les anomalies réseau et les drapeaux TCP.**

```text title="Filtres de diagnostic TCP"
tcp.analysis.flags
tcp.flags.reset == 1
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

- `tcp.analysis.flags` : Affiche toutes les anomalies détectées par Wireshark (retransmissions, paquets dupliqués, fenêtres saturées).
- `tcp.flags.reset == 1` : Isole les paquets `RST` indiquant une coupure brutale ou un port fermé.
- `tcp.flags.syn == 1 && tcp.flags.ack == 0` : Isole uniquement les nouvelles tentatives de connexion TCP (premier paquet du *3-way handshake*).

## 5. Fonctionnalités fondamentales d'analyse {#5-fonctionnalites-fondamentales-danalyse}

5.1. **Reconstituer une conversation complète (*Follow Stream*).** Permet de lire un échange complet (requête + réponse) dans une fenêtre dédiée plutôt que paquet par paquet.

- **Action :** Clic droit sur un paquet du flux > **Follow** > **TCP Stream** (ou **UDP Stream** / **HTTP Stream**).
- **Effet :** Applique automatiquement un filtre `tcp.stream eq <numéro>` et affiche les données échangées en rouge (client vers serveur) et en bleu (serveur vers client).

5.2. **Analyser les anomalies globales (*Expert Information*).** Regroupe automatiquement toutes les erreurs, avertissements et notes détectés sur l'ensemble de la capture.

- **Action :** Menu **Analyze > Expert Information**.
- **Utilité :** Permet de repérer en quelques secondes les retransmissions massives, les checksums invalides ou les erreurs de négociation TLS.

5.3. **Identifier les hôtes et flux les plus consommateurs (*Statistics*).** Indispensable pour diagnostiquer une saturation de bande passante ou un comportement anormal.

- **Conversations (`Statistics > Conversations`) :** Liste toutes les paires d'IP/ports qui communiquent, triables par volume d'octets ou nombre de paquets.
- **Protocol Hierarchy (`Statistics > Protocol Hierarchy`) :** Affiche la répartition en pourcentage de chaque protocole dans la capture.
- **I/O Graphs (`Statistics > I/O Graphs`) :** Génère un graphique du débit (paquets/s ou octets/s) dans le temps pour visualiser les pics de trafic ou les coupures.

5.4. **Extraire des fichiers transférés en clair (*Export Objects*).**

- **Action :** Menu **File > Export Objects > HTTP** (ou **SMB**, **TFTP**, **IMF**).
- **Utilité :** Permet de récupérer directement des fichiers, images ou payloads transférés sur le réseau dans un flux non chiffré.

5.5. **Personnaliser les colonnes et le format temporel.**

- **Temps relatif :** Menu **View > Time Display Format > Seconds Since Previous Displayed Packet** permet de repérer immédiatement les temps de latence entre une requête et sa réponse.
- **Ajout rapide de colonne :** Dans le panneau central (détail du paquet), clic droit sur n'importe quel champ (ex : `http.host` ou `dns.qry.name`) > **Apply as Column** ou **Apply as Filter**.

## 6. Fiche rappel des filtres Wireshark

### Filtres Réseau (Couches 2 & 3)

| Besoin | Filtre d'affichage |
| :--- | :--- |
| Trafic d'une adresse IP (source ou destination) | `ip.addr == 192.168.10.10` |
| Exclure une adresse IP | `!(ip.addr == 192.168.10.10)` |
| Trafic d'un sous-réseau entier | `ip.addr == 192.168.10.0/24` |
| Trafic entre deux machines précises | `ip.addr == 192.168.10.10 && ip.addr == 10.0.0.5` |
| Filtrer par adresse MAC | `eth.addr == aa:bb:cc:dd:ee:ff` |
| Requêtes et réponses ARP | `arp` |
| Trafic ICMP (ping, traceroute, unreachable) | `icmp` |
| Filtrer sur un VLAN spécifique (802.1Q) | `vlan.id == 20` |

### Filtres Transport (Couche 4 : TCP / UDP)

| Besoin | Filtre d'affichage |
| :--- | :--- |
| Port TCP ou UDP spécifique | `tcp.port == 443` / `udp.port == 53` |
| Plage de ports TCP | `tcp.port >= 8000 && tcp.port <= 8080` |
| Nouvelles connexions TCP (SYN) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Connexions réinitialisées (RST) | `tcp.flags.reset == 1` |
| Fermetures de connexions (FIN) | `tcp.flags.fin == 1` |
| Retransmissions TCP (pertes de paquets) | `tcp.analysis.retransmission` |
| Toutes les anomalies TCP | `tcp.analysis.flags` |
| Isoler un flux TCP précis | `tcp.stream eq 0` |

### Filtres Applicatifs (Couche 7)

| Protocole / Besoin | Filtre d'affichage |
| :--- | :--- |
| Toutes les requêtes DNS | `dns.flags.response == 0` |
| Toutes les erreurs DNS (ex : NXDOMAIN) | `dns.flags.rcode != 0` |
| Requêtes HTTP uniquement | `http.request` |
| Erreurs serveur ou client HTTP (4xx / 5xx) | `http.response.code >= 400` |
| Négociation TLS (Handshake) | `tls.handshake` |
| Domaine HTTPS via SNI | `tls.handshake.extensions_server_name == "loutik.fr"` |
| Trafic DHCP (attribution d'IP) | `dhcp` (ou `bootp` sur anciennes versions) |
| Trafic SSH | `ssh` |
