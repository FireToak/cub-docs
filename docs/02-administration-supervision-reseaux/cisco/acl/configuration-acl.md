# Créer et gérer une ACL Cisco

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
- [3. Créer des groupes d'objets (Object-Groups)](#3-creer-des-groupes-dobjets-object-groups)
- [4. Construire l'ACL avec numéros de séquence et commentaires](#4-construire-lacl-avec-numeros-de-sequence-et-commentaires)
- [5. Modifier et renuméroter une ACL en production](#5-modifier-et-renumeroter-une-acl-en-production)
- [6. Appliquer l'ACL en toute sécurité et sauvegarder](#6-appliquer-lacl-en-toute-securite-et-sauvegarder)

## 2. Contexte

En environnement de production (comme l'infrastructure CUB), la gestion manuelle d'ACL contenant des dizaines d'adresses IP individuelles devient rapidement source d'erreurs. Cette procédure détaille la mise en œuvre pratique d'une ACL étendue Cisco en appliquant les standards d'ingénierie : utilisation d'**Object-Groups**, documentation intégrée via **commentaires (`remark`)**, gestion fine des **numéros de séquence** et sécurisation du déploiement à distance.

## 3. Créer des groupes d'objets (Object-Groups) {#3-creer-des-groupes-dobjets-object-groups}

3.1. **Créer un groupe réseau (`object-group network`).** Les groupes permettent de factoriser plusieurs adresses IP ou sous-réseaux sous un nom unique. Si l'IP d'un serveur change, une seule modification dans le groupe met à jour toutes les ACL qui l'utilisent.

```cisco title="Création d'un groupe d'adresses IP (Cisco IOS)"
Router(config)# object-group network GRP_SERVEURS_WEB
Router(config-network-group)# description Serveurs Web de production CUB
Router(config-network-group)# host 10.0.10.10
Router(config-network-group)# host 10.0.10.11
Router(config-network-group)# 10.0.10.128 255.255.255.240
Router(config-network-group)# exit
```

- `object-group network <NOM>` : Crée un groupe d'objets de type réseau (adresses IP / sous-réseaux).
- `description <TEXTE>` : Ajoute une description administrative au groupe.
- `host <IP>` : Ajoute une adresse IP unique (`/32`) dans le groupe.
- `10.0.10.128 255.255.255.240` : Ajoute un sous-réseau entier (ici en **masque de sous-réseau classique**, pas en *wildcard mask*).

> [!warning] Attention au format du masque
> Dans un `object-group network`, Cisco utilise le **masque de sous-réseau standard** (`255.255.255.0`), contrairement aux lignes d'ACL classiques qui utilisent le **wildcard mask** (`0.0.0.255`).

3.2. **Créer un groupe de services (`object-group service`).** Regrouper les protocoles et ports applicatifs évite de multiplier les règles redondantes dans l'ACL.

```cisco title="Création d'un groupe de services (Cisco IOS)"
Router(config)# object-group service GRP_FLUX_WEB
Router(config-service-group)# description Ports HTTP et HTTPS
Router(config-service-group)# tcp eq 80
Router(config-service-group)# tcp eq 443
Router(config-service-group)# exit
```

- `object-group service <NOM>` : Crée un groupe dédié aux protocoles et ports (Couche 4).
- `tcp eq 80` / `tcp eq 443` : Définit les ports TCP autorisés dans ce groupe.

## 4. Construire l'ACL avec numéros de séquence et commentaires {#4-construire-lacl-avec-numeros-de-sequence-et-commentaires}

4.1. **Rédiger l'ACL étendue nommée.** En production, utilisez toujours des ACL **nommées** (plus lisibles que les numéros), documentez chaque bloc avec `remark` et attribuez explicitement des numéros de séquence espacés (de 10 en 10) pour faciliter les futures insertions.

```cisco title="Création de l'ACL avec groupes, commentaires et séquences" hl_lines="2 3 5"
Router(config)# ip access-list extended ACL_VLAN20_IN
Router(config-ext-nacl)# remark === [10-19] Flux Web vers serveurs CUB ===
Router(config-ext-nacl)# 10 permit object-group GRP_FLUX_WEB 192.168.20.0 0.0.0.255 object-group GRP_SERVEURS_WEB
Router(config-ext-nacl)# remark === [20-29] Resolution DNS ===
Router(config-ext-nacl)# 20 permit udp 192.168.20.0 0.0.0.255 host 10.0.10.5 eq 53
Router(config-ext-nacl)# remark === [999] Refus explicite et journalisation ===
Router(config-ext-nacl)# 999 deny ip any any log
Router(config-ext-nacl)# exit
```

- `remark <TEXTE>` : Insère un commentaire (max 100 caractères). Les commentaires n'ont aucun impact sur les performances ni sur le filtrage et ne possèdent pas de numéro de séquence.
- `10` / `20` / `999` : Numéros de séquence explicites définissant l'ordre d'évaluation des ACE.
- `object-group <NOM>` : Appelle les groupes de services ou de réseaux créés à l'étape 3.
- `999 deny ip any any log` : Bonne pratique indispensable pour rendre le refus implicite visible dans les compteurs (`show access-lists`) et journaliser les paquets rejetés.

> [!tip] Convention de nommage recommandée
> Nommez vos ACL selon un format strict : `ACL_<ZONE_OU_VLAN>_<DIRECTION>` (ex : `ACL_VLAN20_IN`, `ACL_DMZ_OUT`). Cela permet d'identifier immédiatement où et dans quel sens l'ACL doit être appliquée.

## 5. Modifier et renuméroter une ACL en production {#5-modifier-et-renumeroter-une-acl-en-production}

5.1. **Insérer ou supprimer une règle précise.** Grâce aux numéros de séquence, il n'est plus nécessaire de supprimer et recréer toute l'ACL pour effectuer un ajustement.

```cisco title="Insertion et suppression par numéro de séquence"
Router(config)# ip access-list extended ACL_VLAN20_IN
Router(config-ext-nacl)# 15 permit icmp 192.168.20.0 0.0.0.255 object-group GRP_SERVEURS_WEB echo
Router(config-ext-nacl)# no 20
Router(config-ext-nacl)# exit
```

- `15 permit icmp ... echo` : Insère une règle de ping (`echo`) exactement entre les séquences `10` et `20`.
- `no 20` : Supprime uniquement la règle numéro `20` sans toucher au reste de l'ACL.

5.2. **Renuméroter l'ACL (`resequence`).** Après plusieurs insertions manuelles (`11`, `12`, `13`), il peut ne plus rester d'espace entre deux règles. La commande `resequence` réorganise proprement les numéros.

```cisco title="Renumérotation des séquences"
Router(config)# ip access-list resequence ACL_VLAN20_IN 10 10
```

- `ip access-list resequence <NOM> <DEBUT> <PAS>` : Renumérote toutes les ACE de l'ACL en commençant à `10` avec un incrément de `10` (`10, 20, 30...`).

## 6. Appliquer l'ACL en toute sécurité et sauvegarder {#6-appliquer-lacl-en-toute-securite-et-sauvegarder}

6.1. **Prévenir la coupure d'accès à distance (Safety Net).** Avant d'appliquer une ACL sur un équipement administré à distance (SSH), programmez un redémarrage automatique. Si l'ACL vous bloque par erreur, l'équipement redémarrera sur sa dernière configuration sauvegardée.

```cisco title="Programmation d'un rollback automatique"
Router# reload in 10
Proceed with reload? [confirm]
```

- `reload in 10` : Programme un redémarrage du routeur dans 10 minutes (sans sauvegarder la configuration en cours).

6.2. **Appliquer l'ACL sur l'interface et valider.**

```cisco title="Application et vérification de l'ACL"
Router(config)# interface GigabitEthernet0/0.20
Router(config-subif)# ip access-group ACL_VLAN20_IN in
Router(config-subif)# end
Router# show access-lists ACL_VLAN20_IN
```

- `ip access-group ACL_VLAN20_IN in` : Active le filtrage en entrée sur la sous-interface du VLAN 20.
- `show access-lists <NOM>` : Affiche les règles, les groupes résolus et les compteurs de paquets (*matches*) pour valider que le trafic légitime passe.

6.3. **Annuler le redémarrage et sauvegarder.** Une fois les tests de connectivité et l'accès SSH validés, annulez le `reload` et enregistrez la configuration.

```cisco title="Validation finale et persistance"
Router# reload cancel
Router# clear access-list counters ACL_VLAN20_IN
Router# copy running-config startup-config
```

- `reload cancel` : Annule le redémarrage programmé.
- `clear access-list counters <NOM>` : Remet à zéro les compteurs de *matches* après les tests (utile pour partir sur une base propre en production).
- `copy running-config startup-config` : Sauvegarde la configuration active dans la NVRAM pour qu'elle persiste après un redémarrage.

| Bonne pratique | Objectif opérationnel |
| :--- | :--- |
| **ACL nommées + `remark`** | Lisibilité immédiate lors des audits et du dépannage. |
| **Object-Groups** | Maintenance centralisée et réduction de la taille de l'ACL. |
| **Pas de 10 + `resequence`** | Permet d'insérer des règles sans recréer l'ACL. |
| **`deny ip any any log`** | Visibilité sur les flux bloqués via Syslog et compteurs. |
| **`reload in <min>`** | Filet de sécurité anti-verrouillage lors des modifications à distance. |
