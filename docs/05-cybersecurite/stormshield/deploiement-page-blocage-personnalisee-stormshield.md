# Déploiement d'une page de blocage personnalisée sur Stormshield (SNS)

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 10/12/2026
- **Domaine :** Sécurité / Filtrage Web (Stormshield SNS)

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Fonctionnement des pages de blocage Stormshield](#3-fonctionnement-des-pages-de-blocage-stormshield)
- [4. Déploiement de la page personnalisée](#4-deploiement-de-la-page-personnalisee)
- [5. Association et validation](#5-association)

## 2. Contexte

Dans le cadre de l'infrastructure **CUB**, le pare-feu **Stormshield** assure le filtrage applicatif et le contrôle d'accès Web (filtrage d'URL via le proxy HTTP/HTTPS) pour les postes clients du réseau interne.

Lorsqu'un utilisateur tente d'accéder à une ressource web interdite par la politique de sécurité, le pare-feu interrompt la connexion et renvoie une page HTML d'information. Le déploiement d'une **page de blocage personnalisée** (`blockpage_03`) permet d'harmoniser la communication visuelle aux couleurs de l'organisation, d'indiquer clairement le motif du blocage à l'utilisateur et de faciliter la remontée d'incidents auprès du support.

Le code source HTML de la page personnalisée est versionné et stocké localement dans le dépôt de documentation à l'emplacement suivant : [stormshield-blockpage-cub](./assets/deploiement-page-blocage-personnalisee-stormshield/stormshield-blockpage-cub.html.txt)

## 3. Fonctionnement des pages de blocage Stormshield

Le pare-feu Stormshield SNS intègre un mécanisme natif de gestion des messages de blocage HTTP/HTTPS :

- **Emplacements disponibles :** Stormshield met à disposition **4 modèles de pages HTML personnalisables** (`BlockPage_00`, `BlockPage_01`, `BlockPage_02` et `BlockPage_03`). Cela permet d'afficher des messages distincts selon le contexte (ex. : blocage de sécurité, catégorie non professionnelle, accès restreint).
- **Interception par le proxy :** Lorsqu'un flux HTTP (ou HTTPS soumis à l'inspection SSL) correspond à une règle de filtrage d'URL dont l'action est définie sur `BlockPage_03`, le proxy du pare-feu intercepte la requête et injecte directement le code HTML configuré en réponse au navigateur client.
- **Variables dynamiques :** Au moment de servir la page, le moteur SNS peut substituer des variables dynamiques dans le code HTML afin de fournir du contexte à l'utilisateur :

| Variable | Description                                                        |
| :------- | :----------------------------------------------------------------- |
| `$host`  | Nom d'hôte (domaine) de la ressource bloquée                       |
| `$url`   | URL complète de la page demandée par le client                     |

> [!warning] Ressources externes et autonomie du code HTML
> La page étant servie directement par le pare-feu lors d'un refus d'accès réseau, le navigateur client peut ne pas être en mesure de charger des ressources distantes (polices, feuilles de style CDN, images externes). Le fichier HTML doit donc être **autonome** : privilégiez le CSS intégré (`<style>`) et les images encodées en **Base64** ou en **SVG inline**.

> [!info] Support multilingue
> Par défaut, les gabarits Stormshield gèrent l'affichage multilingue en fonction de la langue configurée dans le navigateur client. Le remplacement complet du code source par un fichier HTML personnalisé surcharge ce comportement.

## 4. Déploiement de la page personnalisée {#4-deploiement-de-la-page-personnalisee}

4.1. **Récupérer le code source HTML.** Ouvrir le fichier source versionné dans les ressources de la procédure afin de copier l'intégralité du code HTML de la page personnalisée CUB.

- [stormshield-blockpage-cub](./assets/deploiement-page-blocage-personnalisee-stormshield/stormshield-blockpage-cub.html.txt)

4.2. **Accéder à la gestion des pages de blocage.** Se connecter à l'interface d'administration web du pare-feu Stormshield SNS, puis naviguer vers le menu :

**Configuration** > **Notifications** > **Block messages** > **Block pages**

4.3. **Éditer la page `blockpage_03`.** Dans la liste des pages de blocage disponibles, sélectionner **`blockpage_03`**, ouvrir l'éditeur HTML et coller le code précédemment récupéré depuis `./assets/stormshield-blockpage/blockpage_03.html`.

![Accès au menu Block pages dans Stormshield](./assets/deploiement-page-blocage-personnalisee-stormshield/01-menu-blockpages.png)

4.4. **Appliquer la configuration.** Cliquer sur **Apply** (Appliquer) puis confirmer l'enregistrement de la configuration sur le pare-feu afin que la nouvelle page soit prise en compte par le proxy.

## 5. Association

> [!note] Activation dans la politique de filtrage
> La modification de `blockpage_03` ne suffit pas à elle seule pour afficher la page aux utilisateurs. Elle doit impérativement être référencée comme action dans une règle de **Filtrage d'URL** (**Security policy** > **URL filtering**), elle-même rattachée au profil d'inspection actif dans les règles de filtrage réseau.

5.1. **Tester le rendu depuis un poste client.** Depuis un poste du réseau interne soumis à la politique de filtrage, tenter d'accéder à une URL appartenant à une catégorie bloquée avec l'action `BlockPage_03`.

| Critère de validation                     | Résultat attendu                                    |
| :---------------------------------------- | :-------------------------------------------------- |
| Chargement de la page personnalisée CUB   | :lucide-check: Page HTML affichée sans erreur       |
| Rendu graphique (CSS / Logo)              | :lucide-check: Mise en forme complète hors ligne    |
| Substitution des variables dynamiques     | :lucide-check: URL / domaine correctement renseigné |

![Rendu de la page de blocage sur un navigateur client](./assets/deploiement-page-blocage-personnalisee-stormshield/02-validation-rendu.png)
