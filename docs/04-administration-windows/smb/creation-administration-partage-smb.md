# Création et administration de partages SMB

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
- [3. Méthode via l'Interface Graphique](#3-methode-via-linterface-graphique)
- [4. Méthode via PowerShell](#4-methode-via-powershell)

## 2. Contexte

Le protocole **SMB (Server Message Block)** permet le partage de fichiers et de répertoires sur le réseau au sein de l'infrastructure **CUB**. Ce service s'appuie sur le port **TCP 445** et s'intègre directement à l'annuaire **Active Directory** pour l'authentification des utilisateurs et des groupes.

Deux types de partages sont administrés selon le besoin :

| Type de partage | Syntaxe | Visibilité réseau | Cas d'usage |
| :-------------- | :------ | :---------------- | :---------- |
| **Standard** | `Partage` | Visible lors du parcours réseau (`\\Serveur`) | Dossiers communs de services |
| **Caché** | `Partage$` | Masqué du parcours réseau (accès direct requis) | Dossiers sensibles, administratifs ou personnels |

> [!warning] Autorisations de partage vs Autorisations NTFS
> Lorsqu'un utilisateur accède à un fichier via le réseau, Windows combine les autorisations de **Partage** et les autorisations **NTFS** : **la permission la plus restrictive l'emporte**. Par bonne pratique d'ingénierie, on applique généralement des droits larges au niveau du partage (ex : `Modifier` ou `Contrôle total` pour `Utilisateurs authentifiés`) et on gère la granularité fine exclusivement via les ACL NTFS.

## 3. Méthode via l'Interface Graphique {#3-methode-via-linterface-graphique}

3.1. **Création du répertoire local.** Ouvrir l'**Explorateur de fichiers**, naviguer vers le volume de données dédié (ex : `D:\Partages`) et créer un nouveau dossier (ex : `Commun` ou `Direction`).

3.2. **Création du partage SMB (Standard ou Caché).** Effectuer un clic droit sur le dossier créé, sélectionner **Propriétés**, puis ouvrir l'onglet **Partage** et cliquer sur **Partage avancé**.

1. Cocher la case **Partager ce dossier**.
2. Saisir le **Nom du partage** :
   - Pour un partage standard : `Commun`
   - Pour un partage caché : ajouter le caractère `$` à la fin du nom (ex : `Direction$`).

> [!info] Accès à un partage caché
> Un partage se terminant par `$` n'apparaît pas lorsque l'on explore `\\<NomServeur>`. Il reste accessible en saisissant son chemin UNC complet : `\\<NomServeur>\Direction$`.

3.3. **Configuration des autorisations de partage.** Dans la fenêtre **Partage avancé**, cliquer sur **Autorisations**.

1. Sélectionner le groupe par défaut `Tout le monde` et cliquer sur **Supprimer** (principe du moindre privilège).
2. Cliquer sur **Ajouter**, saisir le nom du groupe Active Directory cible (ex : `GG_Direction` ou `Utilisateurs authentifiés`), puis valider.
3. Cocher les autorisations souhaitées (**Contrôle total**, **Modifier** ou **Lecture**).
4. Cliquer sur **Appliquer** puis **OK** sur l'ensemble des fenêtres.

## 4. Méthode via PowerShell {#4-methode-via-powershell}

> [!tip] Prérequis d'exécution
> Ouvrir une console **PowerShell** en tant qu'**Administrateur** sur le serveur de fichiers.

4.1. **Création du répertoire local.** Créer l'arborescence cible sur le disque avant de la partager.

```powershell title="Création du répertoire"
New-Item -Path "D:\Partages\Commun" -ItemType Directory
```

- `New-Item` : Cmdlet permettant de créer un nouvel élément (fichier, dossier, clé de registre).
- `-Path` : Chemin absolu du répertoire à créer.
- `-ItemType Directory` : Spécifie que l'élément créé est un dossier.

4.2. **Création d'un partage SMB standard.** Exposer le répertoire sur le réseau avec des autorisations initiales.

```powershell title="Création d'un partage standard"
New-SmbShare -Name "Commun" -Path "D:\Partages\Commun" -FullAccess "DOMAINE\GG_Admins" -ChangeAccess "DOMAINE\GG_Utilisateurs" -ReadAccess "DOMAINE\GG_Lecteurs"
```

- `New-SmbShare` : Cmdlet qui crée un nouveau partage réseau SMB.
- `-Name` : Nom du partage visible sur le réseau.
- `-Path` : Chemin local du répertoire à partager.
- `-FullAccess` : Attribue l'autorisation **Contrôle total** au compte ou groupe spécifié.
- `-ChangeAccess` : Attribue l'autorisation **Modifier** au compte ou groupe spécifié.
- `-ReadAccess` : Attribue l'autorisation **Lecture** au compte ou groupe spécifié.

4.3. **Création d'un partage SMB caché.** Ajouter simplement le suffixe `$` au paramètre `-Name`.

```powershell title="Création d'un partage caché"
New-SmbShare -Name "Direction$" -Path "D:\Partages\Direction" -FullAccess "DOMAINE\GG_Admins" -ChangeAccess "DOMAINE\GG_Direction" -Description "Partage confidentiel Direction"
```

- `-Name "Direction$"` : Le symbole `$` final masque le partage lors de l'énumération réseau.
- `-Description` : Ajoute un commentaire descriptif visible par les administrateurs.

4.4. **Modification des autorisations d'un partage existant.** Ajouter ou révoquer l'accès d'un groupe sans recréer le partage.

```powershell title="Ajout d'une autorisation"
Grant-SmbShareAccess -Name "Commun" -AccountName "DOMAINE\GG_Compta" -AccessRight Change -Force
```

- `Grant-SmbShareAccess` : Ajoute une règle d'autorisation sur un partage SMB existant.
- `-AccountName` : Compte utilisateur ou groupe Active Directory ciblé.
- `-AccessRight` : Niveau d'accès accordé (`Full`, `Change` ou `Read`).
- `-Force` : Applique la modification sans demander de confirmation interactive.

```powershell title="Suppression d'une autorisation"
Revoke-SmbShareAccess -Name "Commun" -AccountName "Tout le monde" -Force
```

- `Revoke-SmbShareAccess` : Retire toutes les autorisations de partage associées au compte ou groupe spécifié.

4.5. **Vérification et suppression.** Contrôler l'état des partages et leurs droits, ou supprimer un partage obsolète.

```powershell title="Audit des partages et des droits"
Get-SmbShare
Get-SmbShareAccess -Name "Direction$"
```

- `Get-SmbShare` : Liste l'ensemble des partages SMB actifs sur le serveur (y compris les partages administratifs et cachés).
- `Get-SmbShareAccess` : Affiche la liste des comptes/groupes et leurs niveaux d'autorisation pour un partage donné.

```powershell title="Suppression d'un partage"
Remove-SmbShare -Name "Commun" -Force
```

- `Remove-SmbShare` : Supprime uniquement le partage réseau (le répertoire local et les fichiers sur le disque sont conservés).
