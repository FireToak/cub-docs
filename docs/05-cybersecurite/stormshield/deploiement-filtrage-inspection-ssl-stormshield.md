# Déploiement du filtrage et de l'inspection SSL sur Stormshield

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
- [3. Création des listes de domaines (CN)](#3-creation-des-listes-de-domaines-cn)
- [4. Configuration de la politique de filtrage SSL](#4-configuration-de-la-politique-de-filtrage-ssl)
- [5. Création de la règle d'inspection SSL](#5-creation-de-la-regle-dinspection-ssl)
- [6. Résolution de problèmes](#6-resolution-de-problemes)

## 2. Contexte

Cette procédure détaille la mise en place du filtrage et du déchiffrement SSL/TLS sur le pare-feu au sein de l'infrastructure **CUB**.

L'objectif est de contrôler et d'inspecter les flux HTTPS sortants provenant des postes clients (`RESEAU_CLIENTS`) vers Internet, tout en appliquant des listes d'autorisation et de blocage basées sur les noms de certificats (*Certificate Names* - CN) et les catégories prédéfinies.

> [!info] Accès à l'interface d'administration
> Connectez-vous à l'interface web d'administration du pare-feu Stormshield à l'adresse : `https://192.168.4.205`.

## 3. Création des listes de domaines (CN) {#3-creation-des-listes-de-domaines-cn}

3.1. **Accéder à la gestion des noms de certificats.** Dans le menu latéral, naviguez vers **Configuration > Objects > URL**, puis sélectionnez l'onglet **Certificate Names (CN)**. Cliquez sur **+ Add** puis sur **CN category**.

![Menu Certificate Names](./assets/deploiement-filtrage-inspection-ssl-stormshield/01-menu-certificat-names.png)

3.2. **Nommer la catégorie.** Saisissez le nom de la liste dans le champ **Group name** (ex. : `Liste_Autorise` ou `Liste_Interdit`) et validez en cliquant sur **Apply**.

![Création d'une catégorie CN](./assets/deploiement-filtrage-inspection-ssl-stormshield/02-creation-categorie-cn.png)

3.3. **Ajouter les noms de domaines.** Sélectionnez la liste nouvellement créée, cliquez sur **+ Add** dans le panneau de droite et renseignez les domaines à filtrer (ex. : `*.linkedin.com`, `badssl.com`). Cliquez sur **Apply** pour enregistrer.

![Ajout des URLs dans la catégorie](./assets/deploiement-filtrage-inspection-ssl-stormshield/03-ajout-urls-categorie.png)

> [!note] Syntaxe des caractères génériques (Wildcards)
> Le caractère `*` est uniquement valide s'il est placé au début du nom de domaine et immédiatement suivi d'un point (ex. : `*.domaine.com`).

## 4. Configuration de la politique de filtrage SSL {#4-configuration-de-la-politique-de-filtrage-ssl}

4.1. **Importer les catégories prédéfinies.** Naviguez vers **Security Policy > SSL filtering** et sélectionnez votre politique (ex. : `(0) SSLFilter_00`). Cliquez sur **+ Add all predefined categories** pour charger la base de catégories intégrée.

![Politique de filtrage SSL](./assets/deploiement-filtrage-inspection-ssl-stormshield/04-politique-filtrage-ssl.png)

4.2. **Définir les actions de filtrage.** Pour chaque catégorie ainsi que pour vos listes personnalisées (à ajouter via **+ Add**), choisissez l'action appropriée dans la colonne **Action** :

| Action | Description |
| :--- | :--- |
| `Decrypt` | Déchiffre et inspecte le flux SSL/TLS. |
| `Pass without decrypting` | Autorise le flux sans déchiffrement (recommandé pour la catégorie `bank`). |
| `Block without decrypting` | Bloque la connexion immédiatement sans déchiffrement. |
| `BlockPage_00` à `BlockPage_03` | Bloque la connexion et affiche la page de blocage personnalisée correspondante. |

## 5. Création de la règle d'inspection SSL {#5-creation-de-la-regle-dinspection-ssl}

5.1. **Lancer l'assistant d'inspection SSL.** Allez dans **Security Policy > Filter - NAT**, sélectionnez la politique active (ex. : `(8) CUB`), puis cliquez sur **+ New rule > SSL inspection rule**.

![Création d'une règle d'inspection SSL](./assets/deploiement-filtrage-inspection-ssl-stormshield/05-creation-regle-inspection-ssl.png)

5.2. **Paramétrer la règle.** Dans la fenêtre **SSL Inspection Wizard**, renseignez les champs suivants puis cliquez sur **Finish** :

- **Source hosts** : Réseau source à inspecter (ex. : `RESEAU_CLIENTS`)
- **Destination** : `Internet`
- **Dest. port** : `ssl_srv`
- **SSL filter policy** : Sélectionnez la politique configurée à l'étape 4 (ex. : `SSLFilter_00`)

![Assistant d'inspection SSL](./assets/deploiement-filtrage-inspection-ssl-stormshield/06-assistant-inspection-ssl.png)

> [!tip] Activation de la politique
> Pensez à cliquer sur **Activate** dans le bandeau supérieur de la politique de filtrage pour appliquer la nouvelle règle en production.

## 6. Résolution de problèmes {#6-resolution-de-problemes}

> [!warning] Perte d'accès à Internet après activation
> Si les postes clients ne parviennent plus à accéder à Internet suite à l'activation du proxy SSL, le comportement par défaut de conservation de l'IP source peut entrer en conflit avec le routage ou le NAT.

6.1. **Désactiver la conservation de l'adresse IP source.** Naviguez vers **Application Protection > Protocols > SSL**, puis ouvrez l'onglet **Proxy**. Décochez la case **Keep original source IP address** et cliquez sur **Apply**.

![Configuration du proxy SSL](./assets/deploiement-filtrage-inspection-ssl-stormshield/07-configuration-proxy-ssl.png)
