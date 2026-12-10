# Gestion des comptes utilisateurs Active Directory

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
- [3. Création et configuration via l'interface graphique](#3-creation-et-configuration-via-linterface-graphique)
- [4. Création et configuration via PowerShell](#4-creation-et-configuration-via-powershell)
- [5. Vérification et validation](#5-verification-et-validation)

## 2. Contexte

La gestion standardisée des comptes utilisateurs dans Active Directory Domain Services (AD DS) est un prérequis essentiel pour maintenir la sécurité et la cohérence de l'infrastructure CUB. Cette procédure couvre le cycle de provisionnement initial d'un collaborateur selon les normes suivantes :

| Paramètre | Standard appliqué | Exemple |
| :--- | :--- | :--- |
| **Convention de nommage (`SamAccountName`)** | 1ère lettre du prénom + nom en minuscules (`pnom`) | `jdupont` |
| **Mot de passe initial** | Temporaire avec changement forcé à la 1ère connexion | `pwdLastSet = 0` |
| **Lecteur réseau personnel** | Mappage dynamique via variable d'environnement | `\\SRV-FICHIERS\Perso\%USERNAME%` |

> [!info] Intégration infrastructure
> Le serveur de fichiers hébergeant le partage `Perso` doit disposer des droits de partage et NTFS appropriés (Contrôle total pour `Admins du domaine` et `SYSTEM`, droit de création/accès pour le propriétaire) afin que l'utilisateur puisse accéder à son espace personnel dès l'ouverture de session.

## 3. Création et configuration via l'interface graphique {#3-creation-et-configuration-via-linterface-graphique}

3.1. **Ouverture de la console d'administration.** Lancez la console *Utilisateurs et ordinateurs Active Directory* depuis le contrôleur de domaine ou un poste d'administration équipé des outils RSAT via la commande `Exécuter` (`Win + R`).

```powershell
dsa.msc
```

- `dsa.msc` : Ouvre la console Microsoft Management Console (MMC) dédiée à la gestion des objets Active Directory.

3.2. **Création du compte utilisateur.** Déployez l'arborescence du domaine, effectuez un clic droit sur l'Unité d'Organisation (OU) cible (ex. `Utilisateurs`), puis sélectionnez **Nouveau > Utilisateur**. Renseignez les champs en respectant la convention `pnom` :

- **Prénom** : `Jean`
- **Nom** : `Dupont`
- **Nom complet** : `Jean Dupont`
- **Nom d'ouverture de session de l'utilisateur** : `jdupont`

3.3. **Configuration du mot de passe temporaire.** Cliquez sur **Suivant**, saisissez le mot de passe temporaire respectant la politique de complexité du domaine, puis configurez les options de sécurité :

- Cochez **L'utilisateur doit changer le mot de passe à la prochaine ouverture de session**.
- Décochez les autres cases (`L'utilisateur ne peut pas changer le mot de passe`, `Le mot de passe n'expire jamais`, `Le compte est désactivé`).
- Cliquez sur **Suivant**, puis **Terminer**.

3.4. **Configuration du lecteur réseau personnel.** Double-cliquez sur le compte nouvellement créé pour ouvrir ses propriétés, puis accédez à l'onglet **Profil**. Dans la section **Dossier de base** :

- Sélectionnez l'option **Connecter** et choisissez la lettre de lecteur (ex. `P:`).
- Dans le champ **À**, saisissez le chemin UNC utilisant la variable dynamique : `\\SRV-FICHIERS\Perso\%USERNAME%`.
- Cliquez sur **Appliquer** puis **OK**.

> [!tip] Résolution automatique de la variable
> Dès que vous cliquez sur **Appliquer**, la console ADUC remplace automatiquement `%USERNAME%` par le `SamAccountName` de l'utilisateur (`jdupont`), crée physiquement le dossier sur le serveur de fichiers et y applique les droits NTFS exclusifs pour l'utilisateur.

## 4. Création et configuration via PowerShell {#4-creation-et-configuration-via-powershell}

4.1. **Création du compte et configuration des attributs AD.** Ouvrez une console PowerShell en tant qu'administrateur et exécutez la commande suivante pour créer le compte avec son mot de passe temporaire et son lecteur réseau :

```powershell
New-ADUser -Name "Jean Dupont" -GivenName "Jean" -Surname "Dupont" -SamAccountName "jdupont" -UserPrincipalName "jdupont@cub.local" -Path "OU=Utilisateurs,DC=cub,DC=local" -AccountPassword (ConvertTo-SecureString "ChangezMoiSvp" -AsPlainText -Force) -ChangePasswordAtLogon $true -HomeDrive "P:" -HomeDirectory "\\SRV-FICHIERS\Perso\jdupont" -Enabled $true
```

- `New-ADUser` : Cmdlet permettant de créer un nouvel objet utilisateur dans Active Directory.
- `-Name` / `-GivenName` / `-Surname` : Définissent respectivement le nom complet, le prénom et le nom de famille.
- `-SamAccountName` : Définit l'identifiant de connexion selon la convention `pnom`.
- `-UserPrincipalName` : Définit l'identifiant complet au format `login@domaine`.
- `-Path` : Indique le Distinguished Name (DN) de l'OU de destination.
- `-AccountPassword (ConvertTo-SecureString ... -AsPlainText -Force)` : Convertit le mot de passe temporaire en chaîne sécurisée (`SecureString`) obligatoire pour AD.
- `-ChangePasswordAtLogon $true` : Force le changement du mot de passe à la première ouverture de session.
- `-HomeDrive` / `-HomeDirectory` : Associent la lettre de lecteur et le chemin UNC du dossier personnel.
- `-Enabled $true` : Active immédiatement le compte utilisateur.

> [!warning] Création du répertoire physique
> Contrairement à la console graphique ADUC, `New-ADUser` renseigne uniquement l'attribut dans l'annuaire. Il faut créer le dossier et appliquer les droits NTFS manuellement.

4.2. **Création du dossier personnel sur le serveur de fichiers.** Créez le répertoire correspondant au compte utilisateur :

```powershell
New-Item -Path "\\SRV-FICHIERS\Perso\jdupont" -ItemType Directory
```

- `New-Item` : Crée un nouvel élément dans le système de fichiers.
- `-Path` : Chemin UNC du dossier à créer.
- `-ItemType Directory` : Spécifie que l'élément à créer est un dossier.

4.3. **Attribution des droits NTFS.** Accordez à l'utilisateur le droit de modification sur son dossier personnel :

```powershell
icacls "\\SRV-FICHIERS\Perso\jdupont" /grant "CUB\jdupont:(OI)(CI)M"
```

- `icacls` : Utilitaire en ligne de commande permettant de gérer les listes de contrôle d'accès (ACL) NTFS.
- `/grant` : Ajoute une autorisation pour l'utilisateur spécifié.
- `(OI)(CI)` : Active l'héritage des droits sur les fichiers (`Object Inherit`) et les sous-dossiers (`Container Inherit`).
- `M` : Attribue le droit de Modification (`Modify`).

## 5. Vérification et validation {#5-verification-et-validation}

5.1. **Contrôle des attributs Active Directory.** Vérifiez que le compte est actif, que le changement de mot de passe est bien forcé et que le lecteur réseau est correctement mappé.

```powershell
Get-ADUser -Identity "jdupont" -Properties HomeDrive, HomeDirectory, pwdLastSet |
    Select-Object SamAccountName, Enabled, HomeDrive, HomeDirectory, pwdLastSet
```

- `Get-ADUser` : Interroge l'annuaire pour récupérer les propriétés du compte ciblé.
- `-Properties` : Demande explicitement les attributs non retournés par défaut (`HomeDrive`, `HomeDirectory`, `pwdLastSet`).
- `Select-Object` : Filtre l'affichage pour ne présenter que les champs de contrôle pertinents.

> [!success] Critères de validation
> La mise en production est conforme lorsque :
>
> - `Enabled` retourne `True`.
> - `pwdLastSet` retourne `0` (indiquant le changement de mot de passe obligatoire à la prochaine connexion).
> - `HomeDrive` affiche `P:` et `HomeDirectory` affiche `\\SRV-FICHIERS\Perso\jdupont`.
> - L'ouverture de session sur un poste client du domaine demande immédiatement un nouveau mot de passe et monte le lecteur `P:`.
