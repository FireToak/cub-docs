# Utilisation de Nmap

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
- [3. Découverte d'hôtes sur le réseau](#3-decouverte-dhotes-sur-le-reseau)
- [4. Scan des ports ouverts](#4-scan-des-ports-ouverts)
- [5. Détection des versions de services et de l'OS](#5-detection-des-versions-de-services-et-de-los)
- [6. Commandes avancées, scripts NSE et export](#6-commandes-avancees-scripts-nse-et-export)
- [7. Récapitulatif des options et états de ports](#7-recapitulatif-des-options-et-etats-de-ports)

## 2. Contexte

**Nmap** (*Network Mapper*) est l'outil de référence pour l'audit réseau, la cartographie d'infrastructure et la vérification de surface d'exposition. Dans le cadre de l'infrastructure CUB, il permet de valider les règles de filtrage (pare-feu), de recenser les équipements actifs sur les différents VLAN et de vérifier les versions exactes des services exposés avant et après une mise en production.

> [!warning] Cadre légal et impact production
> L'exécution de scans Nmap doit impérativement être autorisée sur le périmètre ciblé. Les scans agressifs (`-A`, `-T5`) ou les scans UDP massifs peuvent saturer des équipements réseau sensibles ou déclencher des alertes IDS/IPS.

## 3. Découverte d'hôtes sur le réseau {#3-decouverte-dhotes-sur-le-reseau}

3.1. **Identifier les machines actives sur un sous-réseau (Ping Scan).** Cette commande découvre les hôtes joignables sans scanner leurs ports.

```bash title="Découverte d'hôtes (Ping Scan)"
sudo nmap -sn 192.168.10.0/24
```

- `sudo` : Exécute la commande avec les privilèges root, permettant d'utiliser les requêtes ARP sur le réseau local (plus rapides et fiables que l'ICMP).
- `-sn` : (*Ping Scan*) Désactive le scan de ports et se limite à la découverte d'hôtes actifs.
- `192.168.10.0/24` : Plage réseau ciblée au format CIDR.

3.2. **Forcer une découverte ARP sur un LAN.** Utile lorsque les pare-feu locaux bloquent le protocole ICMP (ping).

```bash title="Découverte ARP uniquement"
sudo nmap -sn -PR 192.168.10.0/24
```

- `-PR` : Force l'envoi de requêtes ARP (fonctionne uniquement sur le même segment réseau / VLAN).

## 4. Scan des ports ouverts

4.1. **Effectuer un scan TCP SYN (furtif et rapide).** C'est le scan par défaut en tant que `root`. Il n'achève pas la poignée de main TCP (*3-way handshake*).

```bash title="Scan TCP SYN sur les 1000 ports les plus courants"
sudo nmap -sS 192.168.10.10
```

- `-sS` : (*TCP SYN Scan*) Envoie un paquet `SYN`. Si la cible répond `SYN/ACK`, le port est ouvert et Nmap envoie un `RST` pour fermer la connexion.

4.2. **Effectuer un scan TCP Connect sans privilèges root.** À utiliser si l'accès `sudo` n'est pas disponible.

```bash title="Scan TCP Connect"
nmap -sT 192.168.10.10
```

- `-sT` : (*TCP Connect Scan*) Utilise l'appel système `connect()` de l'OS et complète le *3-way handshake* (plus lent et plus facilement journalisé par les services cibles).

4.3. **Scanner des ports spécifiques ou l'intégralité des 65 535 ports.**

```bash title="Ciblage de ports précis et scan complet"
sudo nmap -sS -p 22,80,443,8000-8080 192.168.10.10
sudo nmap -sS -p- 192.168.10.10
```

- `-p 22,80,443,8000-8080` : Scanne uniquement les ports et plages de ports spécifiés.
- `-p-` : Raccourci pour scanner tous les ports TCP de `1` à `65535`.

4.4. **Scanner les ports UDP.** Indispensable pour auditer des services comme DNS (53), DHCP (67/68), NTP (123) ou SNMP (161).

```bash title="Scan UDP sur les 50 ports les plus fréquents"
sudo nmap -sU --top-ports 50 192.168.10.10
```

- `-sU` : (*UDP Scan*) Active le scan en protocole UDP.
- `--top-ports 50` : Limite le scan aux 50 ports les plus courants afin de réduire le temps d'exécution.

> [!tip] Optimisation du temps de scan UDP
> Le protocole UDP étant sans connexion, un scan complet `-p-` peut prendre plusieurs heures. Privilégiez toujours `--top-ports` ou une liste précise avec `-p 53,123,161`.

## 5. Détection des versions de services et de l'OS {#5-detection-des-versions-de-services-et-de-los}

5.1. **Identifier les services et leurs versions exactes.** Nmap interroge les bannières des ports ouverts pour déterminer le logiciel et sa version.

```bash title="Détection de versions de services"
sudo nmap -sV --version-intensity 5 192.168.10.10
```

- `-sV` : (*Version Detection*) Sonde les ports ouverts pour identifier le service et sa version (ex : `OpenSSH 9.2p1 Debian`).
- `--version-intensity 5` : Définit l'intensité des sondes de `0` (léger) à `9` (exhaustif). La valeur par défaut est `7`.

5.2. **Détecter le système d'exploitation (OS Fingerprinting).**

```bash title="Détection de l'OS"
sudo nmap -O 192.168.10.10
```

- `-O` : Analyse les caractéristiques de la pile TCP/IP de la cible (TTL, taille de fenêtre, options TCP) pour estimer l'OS. Nécessite au moins un port ouvert et un port fermé.

5.3. **Lancer un scan complet (Agressif).** Regroupe les principales options d'audit en un seul argument.

```bash title="Scan agressif complet"
sudo nmap -A -T4 192.168.10.10
```

- `-A` : Active simultanément la détection d'OS (`-O`), la détection de versions (`-sV`), les scripts NSE par défaut (`-sC`) et le `traceroute` (`--traceroute`).
- `-T4` : Modèle de temporisation (*Timing Template*) adapté aux réseaux locaux rapides et fiables (échelle de `T0` très lent à `T5` très agressif).

## 6. Commandes avancées, scripts NSE et export {#6-commandes-avancees-scripts-nse-et-export}

6.1. **Ignorer la découverte d'hôte (contourner le blocage ICMP).** Si un serveur bloque le ping, Nmap le considère comme hors ligne par défaut.

```bash title="Scan sans phase de ping préalable"
sudo nmap -Pn -sS -p 22,80,443 192.168.10.10
```

- `-Pn` : (*No Ping*) Considère toutes les cibles comme actives et lance directement le scan de ports.

6.2. **Utiliser le moteur de scripts NSE (*Nmap Scripting Engine*).** Permet d'automatiser la détection de vulnérabilités ou la récupération d'informations précises (certificats TLS, titres HTTP, partages SMB).

```bash title="Exécution de scripts NSE"
sudo nmap -sV -sC 192.168.10.10
sudo nmap -sV --script=vuln 192.168.10.10
sudo nmap -p 443 --script=ssl-cert,ssl-enum-ciphers 192.168.10.10
```

- `-sC` : Exécute la catégorie de scripts par défaut (`default`), considérés comme sûrs et utiles.
- `--script=vuln` : Lance les scripts de détection de vulnérabilités connues (CVE).
- `--script=ssl-cert,ssl-enum-ciphers` : Vérifie la validité du certificat TLS et liste les suites de chiffrement acceptées sur le port 443.

6.3. **Exporter les résultats pour traçabilité ou traitement automatisé.**

```bash title="Export multi-formats et verbosité"
sudo nmap -sS -sV -T4 -v -oA audit_serveur_web 192.168.10.10
```

- `-v` : (*Verbose*) Affiche les ports ouverts en temps réel pendant le scan (`-vv` pour plus de détails).
- `-oA audit_serveur_web` : (*Output All*) Génère automatiquement 3 fichiers : `.nmap` (lisible), `.gnmap` (filtrable avec `grep`), et `.xml` (exploitable par des outils tiers ou scripts d'automatisation).

> [!note] Ciblage multiple depuis un fichier
> Pour auditer un parc de serveurs défini dans un fichier texte (une IP ou un nom d'hôte par ligne), utilisez l'option `-iL` : `sudo nmap -sS -sV -iL liste_serveurs.txt`.

## 7. Récapitulatif des options et états de ports {#7-recapitulatif-des-options-et-etats-de-ports}

### États de ports retournés par Nmap

| État | Signification |
| :--- | :--- |
| `open` | :lucide-check: Une application écoute activement sur ce port et accepte les connexions. |
| `closed` | :lucide-x: Le port est joignable (réponse `RST`), mais aucun service n'écoute dessus. |
| `filtered` | :lucide-shield-alert: Un pare-feu ou un filtre réseau bloque les sondes ; Nmap ne peut pas déterminer l'état réel. |
| `unfiltered` | :lucide-help-circle: Le port est accessible, mais Nmap ne peut pas confirmer s'il est ouvert ou fermé (scan ACK). |
| `open\|filtered` | :lucide-help-circle: Aucune réponse reçue (fréquent en UDP). Le port est soit ouvert, soit bloqué par un pare-feu. |

### Mémo des différents cas d'usage

| Besoin | Commande recommandée |
| :--- | :--- |
| Découvrir les machines d'un VLAN | `sudo nmap -sn 192.168.10.0/24` |
| Audit rapide des ports courants + versions | `sudo nmap -sS -sV -T4 192.168.10.10` |
| Audit exhaustif (tous les ports + scripts) | `sudo nmap -sS -sV -sC -p- -T4 -oA audit_complet 192.168.10.10` |
| Cible derrière un pare-feu bloquant le ping | `sudo nmap -Pn -sS -p 80,443 192.168.10.10` |
| Vérifier les services UDP critiques | `sudo nmap -sU -p 53,67,123,161 192.168.10.10` |
