# Configuration de la redirection de port (PAT) sur routeur Cisco

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 16/12/2026
- **Domaine :** Réseau

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Définition des interfaces NAT](#3-definition-des-interfaces-nat)
- [4. Configuration de la redirection de port](#4-configuration-de-la-redirection-de-port)
- [5. Vérification et validation](#5-verification-et-validation)
- [6. Sauvegarde de la configuration](#6-sauvegarde-de-la-configuration)

## 2. Contexte

La redirection de port (ou **PAT statique** — *Port Address Translation*) permet d'exposer un service interne hébergé sur un serveur privé (LAN ou DMZ) vers l'extérieur via l'adresse IP publique du routeur Cisco en bordure de l'infrastructure CUB.

Dans ce déploiement, les flux entrants arrivant sur l'interface WAN du routeur sur un port spécifique sont traduits et acheminés vers l'adresse IP privée et le port du serveur cible.

| Paramètre | Valeur d'exemple | Rôle |
| :--- | :--- | :--- |
| **Interface WAN (`outside`)** | `GigabitEthernet0/0` | Interface exposée vers Internet / réseau externe |
| **Interface LAN/DMZ (`inside`)** | `GigabitEthernet0/1` | Interface reliée au réseau interne hébergeant le service |
| **IP interne du serveur** | `192.168.10.50` | Adresse IP privée du serveur cible |
| **Protocole / Port** | `TCP 443` | Protocole et port du service à exposer (ex : HTTPS) |

> [!warning] Sécurité et filtrage
> La redirection de port expose directement un service interne. Assurez-vous que les règles de pare-feu (ACL) sur l'interface `outside` autorisent uniquement le trafic légitime vers ce port et que le serveur cible est durci.

## 3. Définition des interfaces NAT {#3-definition-des-interfaces-nat}

3.1. **Passer en mode de configuration globale.** Accédez au mode privilégié puis au mode de configuration du routeur Cisco IOS.

```cisco title="Cisco IOS - Mode configuration"
enable
configure terminal
```

- `enable` : Passe du mode utilisateur (`>`) au mode d'exécution privilégié (`#`).
- `configure terminal` : Ouvre le mode de configuration globale (`(config)#`) pour modifier la configuration active.

3.2. **Identifier l'interface interne (`inside`).** Déclarez l'interface connectée au réseau local (LAN ou DMZ) comme zone interne pour la traduction d'adresses.

```cisco title="Cisco IOS - Interface Inside" hl_lines="2"
interface GigabitEthernet0/1
 ip nat inside
 exit
```

- `interface GigabitEthernet0/1` : Sélectionne l'interface physique reliée au réseau interne.
- `ip nat inside` : Marque l'interface comme faisant partie du réseau privé (source des adresses locales internes).
- `exit` : Quitte le mode de configuration d'interface pour revenir en configuration globale.

3.3. **Identifier l'interface externe (`outside`).** Déclarez l'interface connectée au réseau externe (WAN) comme zone publique.

```cisco title="Cisco IOS - Interface Outside" hl_lines="2"
interface GigabitEthernet0/0
 ip nat outside
 exit
```

- `interface GigabitEthernet0/0` : Sélectionne l'interface physique reliée au WAN.
- `ip nat outside` : Marque l'interface comme faisant partie du réseau externe (destination/source des adresses globales).

## 4. Configuration de la redirection de port

4.1. **Créer la règle de PAT statique.** Associez le port externe de l'interface WAN au couple IP/port du serveur interne.

```cisco title="Cisco IOS - Redirection de port (IP dynamique sur WAN)"
ip nat inside source static tcp 192.168.10.50 443 interface GigabitEthernet0/0 443
```

- `ip nat inside source static` : Définit une traduction statique persistante entre une adresse locale interne et une adresse globale externe.
- `tcp` : Protocole de transport concerné (`tcp` ou `udp`).
- `192.168.10.50` : Adresse IP privée du serveur interne hébergeant le service.
- `443` (premier) : Port d'écoute local sur le serveur interne.
- `interface GigabitEthernet0/0` : Utilise l'adresse IP actuellement configurée sur l'interface WAN (recommandé si l'IP publique est obtenue via DHCP).
- `443` (second) : Port public exposé sur l'interface WAN.

> [!tip] Cas d'une adresse IP publique fixe
> Si l'interface WAN dispose d'une adresse IP publique statique (ex : `203.0.113.10`), remplacez `interface GigabitEthernet0/0` directement par l'adresse IP :
> `ip nat inside source static tcp 192.168.10.50 443 203.0.113.10 443`

4.2. **Autoriser le flux dans l'ACL entrante (si applicable).** Si une liste de contrôle d'accès (ACL) filtre le trafic entrant sur l'interface WAN, ajoutez une règle explicite pour autoriser le port redirigé.

```cisco title="Cisco IOS - Règle ACL entrante"
ip access-list extended WAN_IN
 permit tcp any host 203.0.113.10 eq 443
 exit
```

- `ip access-list extended WAN_IN` : Ouvre l'ACL étendue nommée `WAN_IN`.
- `permit tcp any host 203.0.113.10 eq 443` : Autorise les paquets TCP depuis n'importe quelle source (`any`) vers l'IP publique du routeur sur le port `443`.

## 5. Vérification et validation {#5-verification-et-validation}

5.1. **Contrôler la table de traduction NAT.** Vérifiez que l'entrée statique est bien présente et active dans la table NAT du routeur.

```cisco title="Cisco IOS - Vérification NAT"
end
show ip nat translations
```

- `end` : Quitte le mode de configuration globale pour revenir en mode privilégié (`#`).
- `show ip nat translations` : Affiche toutes les traductions NAT actives (statiques et dynamiques) avec les correspondances *Inside global* et *Inside local*.

5.2. **Vérifier les statistiques et la configuration active.** Contrôlez les compteurs de paquets traduits (`hits`) lors d'un test de connexion depuis l'extérieur.

```cisco title="Cisco IOS - Statistiques et configuration"
show ip nat statistics
show running-config | include ip nat
```

- `show ip nat statistics` : Affiche le nombre total de traductions actives, les interfaces marquées `inside`/`outside` et les compteurs de paquets traduits (*hits* / *misses*).
- `show running-config | include ip nat` : Filtre la configuration active pour n'afficher que les lignes contenant `ip nat`.

> [!note] Validation de bout en bout
> Effectuez un test de connectivité depuis un réseau externe (ex : `nc -zv <IP_PUBLIQUE> 443` ou `curl -I https://<IP_PUBLIQUE>`) et vérifiez l'incrémentation du compteur `hits` dans `show ip nat statistics`.

## 6. Sauvegarde de la configuration

6.1. **Persister la configuration en NVRAM.** Enregistrez la configuration active afin qu'elle soit conservée après un redémarrage du routeur.

```cisco title="Cisco IOS - Sauvegarde"
copy running-config startup-config
```

- `copy running-config startup-config` : Copie la configuration en cours d'exécution (RAM) vers le fichier de configuration de démarrage (NVRAM).
