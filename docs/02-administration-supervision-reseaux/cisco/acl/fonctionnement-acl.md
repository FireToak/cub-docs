# Fonctionnement et configuration des ACL Cisco

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 09/12/2026
- **Domaine :** Réseau / Sécurité (Cisco IOS)

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Vocabulaire et principes de fonctionnement](#3-vocabulaire-et-principes-de-fonctionnement)
- [4. Les ACL Standards (Simples)](#4-les-acl-standards-simples)
- [5. Les ACL Étendues](#5-les-acl-etendues)
- [6. Application sur une interface et vérification](#6-application-sur-une-interface-et-verification)

## 2. Contexte

Les **ACL** (*Access Control Lists*) sont des listes séquentielles de règles appliquées sur les interfaces d'un routeur ou d'un commutateur de niveau 3 Cisco. Dans l'infrastructure CUB, elles permettent de filtrer le trafic réseau inter-VLAN, de restreindre l'accès aux services critiques (bases de données, interfaces d'administration) et de sécuriser les flux entrants et sortants selon le principe du moindre privilège.

## 3. Vocabulaire et principes de fonctionnement

3.1. **Vocabulaire fondamental Cisco.** Maîtriser la terminologie officielle est indispensable pour concevoir et auditer une politique de filtrage :

| Terme | Définition |
| :--- | :--- |
| **ACL** (*Access Control List*) | Ensemble ordonné de règles de filtrage appliquées à une interface réseau. |
| **ACE** (*Access Control Entry*) | Une ligne individuelle (une règle `permit` ou `deny`) au sein d'une ACL. |
| **Wildcard Mask** (*Masque générique*) | Masque inversé utilisé par Cisco pour identifier les bits d'une adresse IP à vérifier (`0`) ou à ignorer (`1`). |
| **Implicit Deny** (*Refus implicite*) | Règle invisible `deny any` présente à la toute fin de chaque ACL. Tout paquet ne correspondant à aucune règle explicite est détruit. |
| **Sens `in` / `out`** | Direction du trafic analysé par rapport au routeur : `in` (paquet entrant dans l'interface avant routage) ou `out` (paquet sortant de l'interface après routage). |

3.2. **Mécanisme d'évaluation séquentielle.** Lorsqu'un paquet traverse une interface protégée par une ACL, le routeur compare l'en-tête du paquet à chaque ACE **de haut en bas** (ordre séquentiel). Dès qu'une correspondance (*match*) est trouvée, l'action associée (`permit` ou `deny`) est exécutée immédiatement et l'analyse s'arrête.

> [!warning] Attention à l'ordre des règles et au refus implicite
>
> - Placez toujours les règles les plus **spécifiques** en haut de l'ACL et les plus **générales** en bas.
> - Une ACL contenant uniquement des règles `deny` bloquera **100 % du trafic** à cause de l'*Implicit Deny*. Il faut au minimum une règle `permit` pour laisser passer le trafic légitime.

3.3. **Calcul du masque générique (*Wildcard Mask*).** Le masque générique s'obtient en soustrayant le masque de sous-réseau classique à `255.255.255.255`.

| Masque de sous-réseau | Wildcard Mask | Mot-clé équivalent | Signification |
| :--- | :--- | :--- | :--- |
| `255.255.255.255` (`/32`) | `0.0.0.0` | `host <IP>` | Correspond à une seule adresse IP exacte. |
| `255.255.255.0` (`/24`) | `0.0.0.255` | — | Correspond à tout le réseau `/24`. |
| `0.0.0.0` (`/0`) | `255.255.255.255` | `any` | Correspond à n'importe quelle adresse IP. |

## 4. Les ACL Standards (Simples)

4.1. **Caractéristiques et placement.** Une ACL standard filtre le trafic uniquement sur l'**adresse IP source** (Couche 3). Elle utilise les numéros de `1` à `99` (et `1300` à `1999`), ou un nom explicite (recommandé en production).

> [!tip] Règle de placement (Standard)
> Une ACL standard doit toujours être placée **au plus près de la destination**. Comme elle ne filtre que l'IP source, la placer près de la source bloquerait l'accès de l'hôte à l'ensemble du réseau.

4.2. **Création d'une ACL standard nommée.** Exemple autorisant un poste d'administration spécifique et bloquant le reste du sous-réseau :

```cisco title="Configuration ACL Standard (Cisco IOS)"
Router(config)# ip access-list standard ACL_ADMIN_VTY
Router(config-std-nacl)# permit host 192.168.10.50
Router(config-std-nacl)# deny 192.168.10.0 0.0.0.255
Router(config-std-nacl)# permit any
Router(config-std-nacl)# exit
```

- `ip access-list standard <NOM>` : Crée une ACL standard nommée et entre dans son sous-mode de configuration (`config-std-nacl`).
- `permit host 192.168.10.50` : Autorise uniquement l'adresse IP source `192.168.10.50` (`host` équivaut au wildcard `0.0.0.0`).
- `deny 192.168.10.0 0.0.0.255` : Refuse tout le reste du réseau `192.168.10.0/24`.
- `permit any` : Autorise toutes les autres sources (évite le blocage par l'*Implicit Deny*).

## 5. Les ACL Étendues

5.1. **Caractéristiques et placement.** Une ACL étendue offre un filtrage granulaire (Couches 3 et 4) basé sur le **protocole** (`ip`, `tcp`, `udp`, `icmp`), l'**IP source**, l'**IP destination** et les **ports TCP/UDP**. Elle utilise les numéros de `100` à `199` (et `2000` à `2699`), ou un nom.

> [!tip] Règle de placement (Étendue)
> Une ACL étendue doit toujours être placée **au plus près de la source** afin de bloquer le trafic indésirable le plus tôt possible et d'éviter de consommer inutilement de la bande passante sur le réseau.

5.2. **Création d'une ACL étendue nommée.** Exemple autorisant les flux web (HTTPS) et DNS depuis le VLAN Utilisateurs vers le VLAN Serveurs, tout en bloquant le reste :

```cisco title="Configuration ACL Étendue (Cisco IOS)" hl_lines="2 3"
Router(config)# ip access-list extended ACL_VLAN_USERS_IN
Router(config-ext-nacl)# permit tcp 192.168.20.0 0.0.0.255 host 10.0.10.10 eq 443
Router(config-ext-nacl)# permit udp 192.168.20.0 0.0.0.255 host 10.0.10.5 eq 53
Router(config-ext-nacl)# deny ip any any log
Router(config-ext-nacl)# exit
```

- `ip access-list extended <NOM>` : Crée une ACL étendue nommée et entre dans son sous-mode (`config-ext-nacl`).
- `tcp` / `udp` / `ip` : Protocole ciblé par la règle (`ip` englobe tous les protocoles IPv4).
- `192.168.20.0 0.0.0.255` : Réseau source autorisé.
- `host 10.0.10.10` : Adresse IP de destination exacte.
- `eq 443` / `eq 53` : Opérateur de comparaison de port (`eq` = égal à, `neq` = différent de, `gt` = supérieur à, `lt` = inférieur à, `range` = plage de ports).
- `deny ip any any log` : Rend le refus implicite explicite et génère un message de journalisation (*syslog*) à chaque paquet bloqué.

## 6. Application sur une interface et vérification

6.1. **Application de l'ACL sur une interface.** Une ACL créée n'a aucun effet tant qu'elle n'est pas liée à une interface dans un sens précis (`in` ou `out`).

> [!note] Limite par interface
> On ne peut appliquer qu'**une seule ACL par interface, par protocole (IPv4/IPv6) et par direction** (`in` ou `out`).

```cisco title="Application sur une interface"
Router(config)# interface GigabitEthernet0/0.20
Router(config-subif)# ip access-group ACL_VLAN_USERS_IN in
Router(config-subif)# exit
```

- `interface GigabitEthernet0/0.20` : Sélectionne l'interface (ou sous-interface VLAN) à protéger.
- `ip access-group <NOM> in` : Applique l'ACL sur le trafic **entrant** dans cette interface.

6.2. **Vérification et audit des compteurs.** Vérifier que l'ACL est bien active et que les paquets correspondent aux règles attendues :

```cisco title="Commandes de diagnostic"
Router# show access-lists
Router# show ip interface GigabitEthernet0/0.20
```

- `show access-lists` : Affiche l'ensemble des ACL configurées, leurs numéros de séquence et le nombre de correspondances (*matches*) pour chaque ACE.
- `show ip interface <INTERFACE>` : Confirme quelle ACL est appliquée sur l'interface et dans quel sens (*Inbound* ou *Outbound*).
