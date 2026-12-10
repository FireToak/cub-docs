# Configuration du Proxy Web HTTP Transparent sur Stormshield

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 09/12/2026
- **Domaine :** Cybersécurité

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Création des groupes d'URL personnalisés](#3-creation-des-groupes-durl-personnalises)
- [4. Configuration du profil de filtrage URL](#4-configuration-du-profil-de-filtrage-url)
- [5. Association au profil d'analyse applicative HTTP (IPS / Proxy)](#5-association-au-profil-danalyse-applicative-http-ips-proxy)
- [6. Création et application des règles de filtrage pare-feu (TCP/80)](#6-creation-et-application-des-regles-de-filtrage-pare-feu-tcp80)
- [7. Validation et vérification](#7-validation-et-verification)

## 2. Contexte

Dans le cadre de la sécurisation des flux sortants de l'infrastructure **CUB**, un proxy Web HTTP en mode **transparent** est déployé directement sur le pare-feu périmétrique (Stormshield SNS).

Ce composant intercepte le trafic HTTP (`TCP/80`) issu des réseaux internes sans nécessiter de configuration manuelle sur les postes clients. Il s'intègre dans la chaîne de traitement du pare-feu en combinant le moteur de filtrage réseau, le moteur d'inspection applicative (**IPS / Proxy**) et la base de catégorisation d'URL afin de contrôler l'accès aux ressources Web.

> [!info] Limitation du mode transparent HTTP
> Cette procédure couvre uniquement le flux HTTP en clair (`TCP/80`). Le filtrage du trafic chiffré (`TCP/443`) nécessite la mise en place complémentaire d'un proxy SSL (inspection TLS / SNI).

## 3. Création des groupes d'URL personnalisés {#3-creation-des-groupes-durl-personnalises}

3.1. **Créer la liste blanche d'autorisations.** Accéder au menu `Configuration > Objets > Groupes d'URL`, puis créer un nouveau groupe nommé `URL_Whitelist_CUB` contenant les domaines métier ou techniques explicitement autorisés.

3.2. **Créer la liste noire de blocages.** Dans le même menu, créer un second groupe nommé `URL_Blacklist_CUB` regroupant les domaines explicitement interdits par la politique de sécurité.

| Nom du groupe       | Rôle            | Exemples d'entrées                        | Statut          |
| :------------------ | :-------------- | :---------------------------------------- | :-------------- |
| `URL_Whitelist_CUB` | Liste blanche   | `*.cub.local`, `deb.debian.org`           | :lucide-check:  |
| `URL_Blacklist_CUB` | Liste noire     | `*.exemple-interdit.com`, `*.streaming.*` | :lucide-x:      |

> [!tip] Syntaxe des jokers (Wildcards)
> Utiliser le préfixe `*.` pour inclure l'ensemble des sous-domaines associés à un nom de domaine racine.

## 4. Configuration du profil de filtrage URL

4.1. **Initialiser le profil de filtrage.** Naviguer vers `Configuration > Politique de sécurité > Filtrage URL`, sélectionner un profil disponible (ex : `Profil_URL_CUB`) et activer le filtrage.

4.2. **Définir les règles de filtrage par ordre de priorité.** Le moteur évalue les règles séquentiellement de haut en bas ; les exceptions doivent donc impérativement précéder les blocages.

| Priorité | Groupe / Catégorie d'URL                     | Action              | Page de blocage       |
| :------- | :------------------------------------------- | :------------------ | :-------------------- |
| `1`      | `URL_Whitelist_CUB`                          | :lucide-check: Passer | Aucune                |
| `2`      | `URL_Blacklist_CUB`                          | :lucide-x: Bloquer  | `Page_Blocage_CUB`    |
| `3`      | Catégories interdites (Malware, Jeux, Adulte) | :lucide-x: Bloquer  | `Page_Blocage_CUB`    |
| `4`      | `any` (Trafic restant)                       | :lucide-check: Passer | Aucune                |

4.3. **Configurer la page de blocage.** Dans l'onglet `Pages de blocage` du menu `Filtrage URL`, sélectionner ou personnaliser le message HTML (`Page_Blocage_CUB`) retourné à l'utilisateur lors d'un accès refusé, en indiquant la raison du blocage et le contact du support IT.

> [!warning] Ordre d'évaluation
> Si une catégorie interdite est placée au-dessus de `URL_Whitelist_CUB`, les exceptions définies dans la liste blanche ne seront pas appliquées.

## 5. Association au profil d'analyse applicative HTTP (IPS / Proxy) {#5-association-au-profil-danalyse-applicative-http-ips-proxy}

PARTE A MODIFIER

5.1. **Accéder aux profils d'inspection applicative.** Ouvrir `Configuration > Politique de sécurité > Inspection applicative > Profils d'inspection` et sélectionner le profil dédié aux flux sortants (ex : `IPS_CUB_Out`).

5.2. **Activer l'analyse HTTP et lier le profil URL.** Dans la section `Protocoles > HTTP` du profil d'inspection :

- Activer l'analyse proxy HTTP.
- Associer le profil de filtrage URL `Profil_URL_CUB` au champ **Filtrage d'URL**.
- Appliquer les modifications.

## 6. Création et application des règles de filtrage pare-feu (TCP/80) {#6-creation-et-application-des-regles-de-filtrage-pare-feu-tcp80}

6.1. **Créer la règle de filtrage pour le trafic HTTP.** Aller dans `Configuration > Politique de sécurité > Filtrage et NAT`, puis ajouter une règle dans l'onglet `Filtrage` :

| Statut | Action | Source | Destination | Port Dest. | Inspection | Profil d'inspection | Journalisation |
| :----- | :----- | :----- | :---------- | :--------- | :--------- | :------------------ | :------------- |
| `ON`   | Passer | `Network_LAN_CUB` | `Internet` | `http` (`TCP/80`) | **IPS** | `IPS_CUB_Out` | Activée |

6.2. **Activer la politique de sécurité.** Cliquer sur **Appliquer**, puis sur **Enregistrer et activer** afin de pousser la configuration en production sur le pare-feu.

> [!danger] Impact sur les flux existants
> Vérifier que la règle de filtrage HTTP avec inspection IPS est positionnée au-dessus d'une éventuelle règle générique autorisant `any` vers `Internet`, sans quoi le trafic ne sera pas inspecté par le proxy transparent.

## 7. Validation et vérification {#7-validation-et-verification}

7.1. **Tester l'interception depuis un poste client du LAN.** Exécuter une requête HTTP vers un domaine autorisé puis vers un domaine présent dans `URL_Blacklist_CUB`.

```bash
curl -I http://deb.debian.org
# Attendu : HTTP/1.1 200 OK

curl -i http://exemple-interdit.com
# Attendu : HTTP/1.1 403 Forbidden (avec le corps HTML de Page_Blocage_CUB)
```

- `curl` : Utilitaire en ligne de commande permettant d'effectuer des requêtes réseau (ici HTTP).
- `-I` : Envoie une requête `HEAD` pour afficher uniquement les en-têtes de la réponse HTTP.
- `-i` : Inclut les en-têtes de la réponse HTTP dans la sortie standard en plus du corps de la page (permet de vérifier le code retour et le contenu de la page de blocage).

7.2. **Contrôler les journaux d'activité.** Dans l'interface d'administration du pare-feu, consulter `Monitoring > Journaux > Filtrage Web` pour confirmer que les requêtes HTTP sont bien traitées par le profil `Profil_URL_CUB` et que les blocages remontent avec la catégorie correspondante.
