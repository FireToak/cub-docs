# Gestion des Unités d'Organisation (UO) Active Directory

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 07/12/2026
- **Domaine :** Administration Windows

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Conventions de nommage et arborescence](#3-conventions-de-nommage-et-arborescence)
- [4. Déploiement via l'interface graphique](#4-deploiement-via-linterface-graphique)
- [5. Déploiement sans interface graphique (PowerShell)](#5-deploiement-sans-interface-graphique-powershell)
- [6. Vérification et validation](#6-verification-et-validation)

## 2. Contexte

Les Unités d'Organisation (UO / OU) constituent la structure logique de base de l'annuaire Active Directory au sein de l'infrastructure CUB. Elles permettent d'organiser les objets (utilisateurs, ordinateurs, groupes, serveurs), de déléguer les droits d'administration par périmètre et d'appliquer finement les stratégies de groupe (GPO).

Une arborescence rigoureuse, couplée à une convention de nommage stricte et à la protection contre la suppression accidentelle, garantit la maintenabilité de l'annuaire, évite les erreurs humaines en production et facilite l'automatisation (IaC / scripting).

> [!warning] Prérequis d'exécution
> Les opérations suivantes doivent être exécutées depuis un contrôleur de domaine (DC) ou un poste d'administration équipé des outils **RSAT** (*Remote Server Administration Tools*) avec un compte membre du groupe **Admins du domaine**.

## 3. Conventions de nommage et arborescence

Afin de maintenir une cohérence sur l'ensemble du domaine Active Directory (`cub.local` à adapter selon l'environnement), les règles suivantes s'appliquent :

| Règle | Standard appliqué | Exemple |
| :---- | :---------------- | :------ |
| **Préfixe** | `OU_` pour identifier clairement le type d'objet | `OU_Utilisateurs` |
| **Casse** | PascalCase ou MAJUSCULES pour les sites/services | `OU_Services`, `OU_IT` |
| **Caractères** | Aucun accent, espace ou caractère spécial | `OU_Compta` (et non `OU_Comptabilité`) |
| **Profondeur** | Maximum 3 à 4 niveaux pour limiter la complexité des GPO | `OU_CUB > OU_Utilisateurs > OU_IT` |

> [!tip] Architecture recommandée
> Évitez de créer des objets dans les conteneurs par défaut (`Users`, `Computers`), car il est impossible d'y lier directement des GPO. Regroupez toute l'arborescence métier sous une UO racine dédiée (ex: `OU_CUB`).

## 4. Déploiement via l'interface graphique {#4-deploiement-via-linterface-graphique}

4.1. **Ouvrir la console Active Directory.** Lancer la console *Utilisateurs et ordinateurs Active Directory* (`dsa.msc`) depuis le Gestionnaire de serveur ou via la commande `Exécuter` (`Win + R`).

4.2. **Activer les fonctionnalités avancées.** Dans le menu supérieur, cliquer sur **Affichage** puis cocher **Fonctionnalités avancées**.

![Activer les fonctionnalités avancées](./assets/gestion-unites-organisation-active-directory/01-activer-fonctionnalites-avancees.png)

> [!note] Pourquoi activer les fonctionnalités avancées ?
> Cette option affiche l'onglet **Objet** dans les propriétés des UO, indispensable pour vérifier ou modifier l'état de la protection contre la suppression accidentelle après création.

4.3. **Créer l'UO racine et les sous-UO.** Faire un clic droit sur le nom du domaine (ou sur l'UO parente) > **Nouveau** > **Unité d'organisation**.

![Créer l'UO racine et les sous-UO](./assets/gestion-unites-organisation-active-directory/02-creer-ou-racine-sous-ou.png)

4.4. **Nommer et protéger l'UO.** Saisir le nom conformément à la convention (ex: `OU_CUB`), vérifier que la case **Protéger le conteneur contre une suppression accidentelle** est bien cochée, puis valider par **OK**.

![Nommer et protéger l'UO.](./assets/gestion-unites-organisation-active-directory/03-nommer-proteger-ou.png)

4.5. **Vérifier ou activer la protection a posteriori.** Faire un clic droit sur une UO existante > **Propriétés** > onglet **Objet** > cocher **Protéger l'objet contre une suppression accidentelle** > **Appliquer** puis **OK**.

![Vérifier ou activer la protection a posteriori.](./assets/gestion-unites-organisation-active-directory/04-verification-activation-protection-suppression-accidentelle.png)

## 5. Déploiement sans interface graphique (PowerShell) {#5-deploiement-sans-interface-graphique-powershell}

5.1. **Importer le module Active Directory.** Charger le module nécessaire pour interagir avec l'annuaire en ligne de commande.

```powershell
Import-Module ActiveDirectory
```

- `Import-Module` : Cmdlet PowerShell permettant de charger un module dans la session courante.
- `ActiveDirectory` : Module officiel Microsoft contenant les commandes de gestion de l'annuaire AD.

5.2. **Créer l'arborescence complète avec protection activée.** Utiliser un script idempotent qui crée l'UO racine puis les sous-UO en activant nativement la protection contre la suppression.

```powershell
$DomainDN = (Get-ADDomain).DistinguishedName
$RootOUName = "OU_CUB"
$RootOUPath = "OU=$RootOUName,$DomainDN"

# Création de l'UO racine
New-ADOrganizationalUnit -Name $RootOUName -Path $DomainDN -ProtectedFromAccidentalDeletion$true

# Création des sous-UO métier
$SubOUs = @("OU_Utilisateurs", "OU_Ordinateurs", "OU_Serveurs", "OU_Groupes")

foreach ($OU in$SubOUs) {
    New-ADOrganizationalUnit -Name $OU -Path $RootOUPath -ProtectedFromAccidentalDeletion$true
}
```

- `Get-ADDomain` : Récupère les informations du domaine Active Directory courant.
- `.DistinguishedName` : Propriété retournant le nom distingué (DN) du domaine (ex: `DC=cub,DC=local`).
- `New-ADOrganizationalUnit` : Cmdlet permettant de créer une nouvelle Unité d'Organisation.
- `-Name` : Spécifie le nom de l'UO à créer.
- `-Path` : Définit le chemin LDAP (DN) du conteneur parent où l'UO sera créée.
- `-ProtectedFromAccidentalDeletion $true` : Active l'attribut de sécurité empêchant la suppression accidentelle de l'UO.
- `foreach` : Boucle itérant sur chaque élément du tableau `$SubOUs` pour automatiser la création.

5.3. **Activer la protection sur des UO existantes.** Appliquer la protection en masse sur toutes les UO de l'arborescence qui ne seraient pas encore protégées.

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=OU_CUB,DC=cub,DC=local" |
    Set-ADObject -ProtectedFromAccidentalDeletion $true
```

- `Get-ADOrganizationalUnit` : Recherche et liste les UO dans l'annuaire.
- `-Filter *` : Sélectionne l'ensemble des UO sans filtre restrictif.
- `-SearchBase` : Limite le périmètre de recherche à une UO spécifique (ici `OU_CUB`).
- `|` (Pipeline) : Transmet les objets retournés par la première commande directement en entrée de la suivante.
- `Set-ADObject` : Modifie les attributs d'un objet Active Directory existant.

## 6. Vérification et validation

6.1. **Contrôler l'arborescence et l'état de la protection.** Lister les UO créées et vérifier que la propriété `ProtectedFromAccidentalDeletion` est bien à `True`.

```powershell
Get-ADOrganizationalUnit -Filter * -SearchBase "OU=OU_CUB,DC=cub,DC=local" -Properties ProtectedFromAccidentalDeletion |
    Select-Object Name, DistinguishedName, ProtectedFromAccidentalDeletion |
    Format-Table -AutoSize
```

- `-Properties ProtectedFromAccidentalDeletion` : Demande explicitement à Active Directory de retourner cet attribut (non affiché par défaut).
- `Select-Object` : Filtre les colonnes à afficher (`Name`, `DistinguishedName`, `ProtectedFromAccidentalDeletion`).
- `Format-Table -AutoSize` : Formate la sortie sous forme de tableau lisible en ajustant automatiquement la largeur des colonnes.

> [!success] Critère de validation
> Toutes les UO de l'arborescence cible doivent apparaître dans le tableau avec la valeur `True` dans la colonne `ProtectedFromAccidentalDeletion` et respecter strictement le préfixe `OU_`.
