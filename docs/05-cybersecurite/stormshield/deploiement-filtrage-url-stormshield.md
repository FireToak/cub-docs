# Déploiement du filtrage URL sur Stormshield SNS

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 10/12/2026
- **Domaine :** Cybersécurité

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Création des listes de filtrage personnalisées](#3-creation-des-listes-de-filtrage-personnalisees)
- [4. Configuration de la politique de filtrage URL](#4-configuration-de-la-politique-de-filtrage-url)
- [5. Application de la politique sur une règle de filtrage (ACL)](#5-application-de-la-politique-sur-une-regle-de-filtrage-acl)

## 2. Contexte

Cette procédure détaille la mise en œuvre du filtrage URL applicatif sur le pare-feu Stormshield Network Security de l'infrastructure **CUB**.

Le filtrage URL s'appuie sur la base de données embarquée (*Embedded URL database*) complétée par des listes personnalisées (liste blanche et liste noire). Il s'intègre directement dans la politique de filtrage réseau en inspectant les flux HTTP sortants des postes clients (règle `reseau_client_proxy_internet`) afin de bloquer les catégories indésirables et de rediriger les utilisateurs vers la page de blocage personnalisée de l'entreprise (**`BlockPage_03`**).

## 3. Création des listes de filtrage personnalisées {#3-creation-des-listes-de-filtrage-personnalisees}

3.1. **Accéder à la gestion des objets URL.** Dans l'interface d'administration web du Stormshield, naviguer vers **Configuration > Objects > URL**, puis s'assurer d'être dans l'onglet **URL**.

3.2. **Créer les catégories personnalisées.** Cliquer sur le bouton **+ Add** pour créer les deux groupes d'URL spécifiques à l'infrastructure CUB :

- `url_allowlist_cub` : Liste blanche regroupant les domaines explicitement autorisés par l'entreprise.
- `url_blacklist_cub` : Liste noire regroupant les domaines explicitement interdits par l'entreprise.

![Création des catégories d'URL personnalisées](./assets/deploiement-filtrage-url-stormshield/01-objects-url-add.png)

## 4. Configuration de la politique de filtrage URL

4.1. **Accéder à la politique de filtrage.** Naviguer vers **Configuration > Security Policy > URL filtering** et sélectionner la politique dédiée **`(0) CUB URL`**.

4.2. **Importer les catégories prédéfinies.** Cliquer sur **+ Add all predefined categories** pour charger les catégories issues de l'*Embedded URL database*, puis utiliser le bouton **+ Add** pour ajouter les règles personnalisées.

4.3. **Configurer les règles de filtrage.** Appliquer la matrice de règles suivante dans l'ordre exact d'évaluation :

| N° | Statut | Action | Catégorie URL | Commentaire |
| :- | :- | :- | :- | :- |
| 1 | `on` | `BlockPage_03` | `compromised_urls` | Block the URLs of Compromised URLs group |
| 2 | `on` | `BlockPage_03` | `ads` | Interdiction des publicités |
| 3 | `on` | `BlockPage_03` | `pornography` | Interdiction des sites pornographique |
| 4 | `on` | `BlockPage_03` | `proxy` | Interdiction des sites proxy |
| 5 | `on` | `BlockPage_03` | `online` | Interdiction des réseaux sociaux |
| 6 | `on` | `BlockPage_03` | `warez` | Interdiction des sites de piratages |
| 7 | `on` | `BlockPage_03` | `entertainment` | Interdiction des sites de culture et de loisir |
| 8 | `on` | `BlockPage_03` | `illegal` | Interdiction des sites illégaux |
| 9 | `on` | `BlockPage_03` | `url_blacklist_cub` | Interdiction des domaines bloqués par l'entreprise |
| 10 | `on` | `Pass` | `url_allowlist_cub` | Autoriser des domaines par l'entreprise. |
| 11 | `on` | `Pass` | `Any` | Autorisation par défaut du trafic restant |

![Configuration des règles de filtrage URL](./assets/deploiement-filtrage-url-stormshield/02-security-policy-url-filtering.png)

4.4. **Sélectionner les actions de filtrage.** Dans la colonne **Action**, choisir le comportement attendu pour chaque catégorie :

- `Pass` : Autorise l'accès à l'URL correspondante.
- `Block` : Bloque la requête silencieusement sans afficher de page d'erreur dédiée.
- `BlockPage_00` à `BlockPage_02` : Bloque l'accès et affiche les pages de blocage par défaut du pare-feu.
- `BlockPage_03` : Bloque l'accès et affiche la page d'erreur personnalisée **CUB**.

> [!info] Page de blocage personnalisée
> L'action **`BlockPage_03`** correspond à la page d'erreur personnalisée aux couleurs de l'infrastructure **CUB**. Elle doit être systématiquement sélectionnée pour l'ensemble des règles de blocage afin d'informer l'utilisateur de la raison du refus.

## 5. Application de la politique sur une règle de filtrage (ACL) {#5-application-de-la-politique-sur-une-regle-de-filtrage-acl}

5.1. **Éditer la règle de filtrage HTTP.** Naviguer vers **Configuration > Security Policy > Filter - NAT** (politique `(8) CUB`, onglet **FILTERING**), puis double-cliquer sur la règle concernée (ici la règle n°16 **`reseau_client_proxy_internet`**).

5.2. **Activer l'inspection URL.** Dans la fenêtre d'édition de la règle, sélectionner le menu **Inspection** sur la gauche, puis configurer les paramètres suivants :

- **General > Inspection level** : `IPS`
- **General > Inspection profile** : `Depending on traffic direction`
- **Application inspection > URL filtering** : Activer l'option (`on`) et sélectionner la politique **`CUB URL`** dans le menu déroulant.

![Activation du filtrage URL sur la règle ACL](./assets/deploiement-filtrage-url-stormshield/03-filter-nat-inspection-url.png)

5.3. **Valider et appliquer la configuration.** Cliquer sur **OK** pour fermer la fenêtre d'édition de la règle, puis sur **APPLY** en bas à droite pour pousser la politique en production.

> [!warning] Impact en production
> L'activation de la politique via le bouton **APPLY** est immédiate. Vérifier l'absence d'erreurs dans le panneau **CONFIGURATION VALIDATOR** avant de valider.
