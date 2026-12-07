# Configuration des permissions NTFS avancées (AGDLP)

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
- [3. Matrice des permissions NTFS](#3-matrice-des-permissions-ntfs)
- [4. Configuration via interface graphique](#4-configuration-via-interface-graphique)
- [5. Configuration via PowerShell](#5-configuration-via-powershell)
- [6. Validation et audit des ACL](#6-validation-et-audit-des-acl)

## 2. Contexte

Dans le cadre de l'infrastructure **CUB**, le serveur de fichiers Windows Server héberge les partages réseau destinés aux différents services métiers. Afin de garantir le principe du moindre privilège et de maintenir une gestion des droits évolutive, l'attribution des permissions NTFS repose sur le modèle **AGDLP** (*Account → Global Group → Domain Local Group → Permissions*).

Ce composant s'intègre directement avec l'**Active Directory** :

- Les comptes utilisateurs (`A`) sont membres de groupes globaux métier (`GG_`).
- Les groupes globaux sont imbriqués dans des groupes locaux de domaine (`DL_`) représentant une ressource et un niveau d'accès (ex. `DL_Compta_RW`, `DL_Commun_Depot`).
- Les permissions NTFS (`P`) sont appliquées **exclusivement** aux groupes `DL_` ainsi qu'aux comptes système indispensables (`SYSTEM`, `Administrateurs`, `CRÉATEUR PROPRIÉTAIRE`).

> [!info] Combinaison Partage SMB et NTFS
> Les autorisations de partage SMB sont configurées de manière permissive (`Utilisateurs authentifiés : Contrôle total` ou `Modification`). Le filtrage réel et granulaire des accès est intégralement assuré par les ACL NTFS.

## 3. Matrice des permissions NTFS

Avant toute intervention sur le serveur de fichiers, la cible de sécurité est formalisée dans la matrice ci-dessous. L'exemple s'appuie sur l'arborescence `D:\Partages\Commun` avec un sous-dossier de dépôt `D:\Partages\Commun\Depot`.

| Dossier | Héritage | Principal (Groupe / Compte) | Étendue d'application | Lecture / Exécution | Écriture / Création | Suppression | Contrôle total |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `SYSTEM` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `BUILTIN\Administrateurs` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `DL_Commun_RO` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-x: | :lucide-x: | :lucide-x: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `DL_Commun_RW` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-x: |
| `D:\Partages\Commun\Depot` | :lucide-x: Désactivé | `DL_Depot_Write` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-x: | :lucide-x: |
| `D:\Partages\Commun\Depot` | :lucide-x: Désactivé | `CRÉATEUR PROPRIÉTAIRE` | Sous-dossiers et fichiers uniquement | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |

> [!note] Fonctionnement du dossier de dépôt sans suppression
> Le groupe `DL_Depot_Write` peut lire et déposer des fichiers, mais ne peut supprimer aucun élément existant. L'ajout de `CRÉATEUR PROPRIÉTAIRE` avec une portée restreinte aux sous-dossiers et fichiers permet à chaque utilisateur de modifier ou supprimer **uniquement ses propres fichiers**.

## 4. Configuration via interface graphique

4.1.  **Désactivation de l'héritage NTFS.** Isoler le dossier cible de l'arborescence parente pour éviter toute fuite de droits par défaut (notamment le groupe `Utilisateurs`).

- Effectuer un clic droit sur le dossier (`D:\Partages\Commun`) puis ouvrir **Propriétés** > onglet **Sécurité** > bouton **Avancé**.
- Cliquer sur **Désactiver l'héritage**.
- Sélectionner **Convertir les autorisations héritées en autorisations explicites sur cet objet**.
- Supprimer les entrées `Utilisateurs` (`BUILTIN\Users`) présentes dans la liste des autorisations.

> [!warning] Maintien de l'accès administratif
> Ne jamais choisir *Supprimer toutes les autorisations héritées* sans recréer immédiatement `SYSTEM` et `Administrateurs` en Contrôle total, au risque de verrouiller l'accès au dossier.

4.2.  **Attribution des droits aux groupes `DL_`.** Associer les groupes locaux de domaine définis dans la matrice.

- Dans la fenêtre **Paramètres de sécurité avancés**, cliquer sur **Ajouter** > **Sélectionner un principal**.
- Saisir le nom du groupe (ex. `CUB\DL_Commun_RW`) puis valider.
- Définir **Type** sur `Autoriser` et **S'applique à** sur `Ce dossier, les sous-dossiers et les fichiers`.
- Cocher les autorisations de base souhaitées (`Modification` pour `DL_Commun_RW`, `Lecture et exécution` pour `DL_Commun_RO`), puis valider par **OK**.

4.3.  **Configuration des permissions spéciales (dépôt sans suppression et `CRÉATEUR PROPRIÉTAIRE`).** Restreindre la suppression sur le dossier `D:\Partages\Commun\Depot` tout en permettant l'autogestion des fichiers déposés.

- Désactiver l'héritage sur `D:\Partages\Commun\Depot` (même procédure que l'étape 4.1) et retirer les groupes `DL_Commun_*` inutiles.
- Cliquer sur **Ajouter**, sélectionner le groupe `CUB\DL_Depot_Write`, puis cliquer sur **Afficher les autorisations avancées**.
- Cocher les autorisations suivantes (et laisser **Suppression** ainsi que **Suppression de sous-dossiers et de fichiers** décochées) :
  - `Parcours du dossier / exécuter le fichier`
  - `Liste du dossier / lecture de données`
  - `Attributs de lecture` et `Attributs étendus de lecture`
  - `Création de fichiers / écriture de données`
  - `Création de dossiers / ajout de données`
  - `Attributs d'écriture` et `Attributs étendus d'écriture`
  - `Autorisations de lecture`
- Cliquer à nouveau sur **Ajouter**, sélectionner le principal `CRÉATEUR PROPRIÉTAIRE`.
- Définir **S'applique à** sur `Sous-dossiers et fichiers uniquement` et cocher `Contrôle total` (ou `Modification`).
- Valider l'ensemble en cliquant sur **Appliquer** puis **OK**.

## 5. Configuration via PowerShell

> [!tip] Exécution en mode élevé
> Toutes les commandes suivantes doivent être exécutées dans une console PowerShell ouverte **En tant qu'administrateur** sur le serveur de fichiers.

5.1.  **Désactivation de l'héritage et nettoyage des droits par défaut.** Charger l'ACL actuelle du dossier, couper l'héritage en conservant les règles converties, puis retirer le groupe `BUILTIN\Utilisateurs`.

```powershell
$Path = "D:\Partages\Commun"
$Acl = Get-Acl -Path $Path$Acl.SetAccessRuleProtection($true,$true)
$Acl.Access \vert{} Where-Object {$_.IdentityReference -eq "BUILTIN\Utilisateurs" } | ForEach-Object { $Acl.RemoveAccessRule($_) }
Set-Acl -Path $Path -AclObject$Acl
```

- `Get-Acl -Path $Path` : Récupère l'objet de sécurité (ACL : *Access Control List*) actuellement appliqué sur le dossier.
- `SetAccessRuleProtection($true, $true)` : Le premier `$true` désactive l'héritage (`isProtected`) ; le second `$true` convertit les droits hérités en droits explicites (`preserveInheritance`).
- `Where-Object` / `RemoveAccessRule($_)` : Filtre les entrées appartenant au groupe local `BUILTIN\Utilisateurs` et les supprime de l'objet ACL en mémoire.
- `Set-Acl -Path $Path -AclObject $Acl` : Écrit et applique l'objet ACL modifié sur le système de fichiers NTFS.

5.2.  **Attribution des droits à un groupe `DL_`.** Créer une règle d'accès NTFS standard (`Modify`) pour le groupe `CUB\DL_Commun_RW` et l'appliquer récursivement aux sous-dossiers et fichiers.

```powershell
$Path = "D:\Partages\Commun"
$Acl = Get-Acl -Path $Path$Rule = New-Object System.Security.AccessControl.FileSystemAccessRule("CUB\DL_Commun_RW", "Modify", "ContainerInherit,ObjectInherit", "None", "Allow")
$Acl.SetAccessRule($Rule)
Set-Acl -Path $Path -AclObject$Acl
```

- `New-Object System.Security.AccessControl.FileSystemAccessRule(...)` : Instancie une nouvelle règle d'accès NTFS (ACE : *Access Control Entry*).
- `"CUB\DL_Commun_RW"` : Identité du groupe local de domaine ciblé.
- `"Modify"` : Niveau de droits accordé (lecture, écriture, exécution et suppression). Utiliser `"ReadAndExecute"` pour un groupe en lecture seule.
- `"ContainerInherit,ObjectInherit"` : Drapeaux d'héritage indiquant que la règle s'applique au dossier, aux sous-dossiers (`ContainerInherit`) et aux fichiers (`ObjectInherit`).
- `"None"` : Drapeau de propagation standard (la règle s'applique dès le dossier courant).
- `"Allow"` : Type de règle (autorisation explicite).
- `$Acl.SetAccessRule($Rule)` : Ajoute la règle (ou remplace une règle existante pour le même principal) dans l'ACL en mémoire.

5.3.  **Configuration du dépôt sans suppression et de `CRÉATEUR PROPRIÉTAIRE`.** Appliquer les droits combinés `ReadAndExecute,Write` (qui excluent nativement la suppression) au groupe `DL_Depot_Write`, puis configurer `CRÉATEUR PROPRIÉTAIRE` sur les sous-éléments uniquement.

```powershell
$DepotPath = "D:\Partages\Commun\Depot"
$Acl = Get-Acl -Path$DepotPath
$Acl.SetAccessRuleProtection($true, $true)$RuleDepot = New-Object System.Security.AccessControl.FileSystemAccessRule("CUB\DL_Depot_Write", "ReadAndExecute,Write", "ContainerInherit,ObjectInherit", "None", "Allow")
$RuleCreator = New-Object System.Security.AccessControl.FileSystemAccessRule([System.Security.Principal.SecurityIdentifier]"S-1-3-0", "FullControl", "ContainerInherit,ObjectInherit", "InheritOnly", "Allow")
$Acl.SetAccessRule($RuleDepot)
$Acl.SetAccessRule($RuleCreator)
Set-Acl -Path $DepotPath -AclObject$Acl
```

- `"ReadAndExecute,Write"` : Combinaison de droits permettant la lecture, le parcours, la création et l'écriture de fichiers/dossiers sans accorder le droit `Delete`.
- `[System.Security.Principal.SecurityIdentifier]"S-1-3-0"` : Identifiant de sécurité universel (SID) du compte `CRÉATEUR PROPRIÉTAIRE`. L'utilisation du SID rend la commande indépendante de la langue du système d'exploitation (FR/EN).
- `"InheritOnly"` : Drapeau de propagation essentiel pour `CRÉATEUR PROPRIÉTAIRE` ; il restreint l'application de la règle aux **sous-dossiers et fichiers uniquement** sans impacter le dossier racine `Depot`.

## 6. Validation et audit des ACL

6.1.  **Contrôle de l'état de l'héritage et des règles appliquées.** Vérifier la conformité des droits NTFS par rapport à la matrice définie en section 3.

```powershell
$Path = "D:\Partages\Commun\Depot"
$Acl = Get-Acl -Path$Path
Write-Host "Héritage désactivé : $($Acl.AreAccessRulesProtected)"
$Acl.Access | Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited, InheritanceFlags, PropagationFlags -AutoSize
```

- `$Acl.AreAccessRulesProtected` : Retourne `True` si l'héritage est bien désactivé sur le dossier, `False` sinon.
- `$Acl.Access` : Liste l'ensemble des entrées ACE actives sur le dossier.
- `Format-Table ... -AutoSize` : Formate la sortie en tableau lisible en affichant le groupe, les droits exacts, le type (`Allow`/`Deny`), l'état d'héritage (`IsInherited`) ainsi que les portées de propagation.

> [!success] Critères d'acceptation
> La mise en production est validée lorsque `AreAccessRulesProtected` vaut `True`, que `BUILTIN\Utilisateurs` n'apparaît plus dans le tableau, et qu'un utilisateur membre de `DL_Depot_Write` peut créer un fichier dans `Depot`, supprimer son propre fichier, mais reçoit un **Accès refusé** lors d'une tentative de suppression du fichier d'un autre utilisateur.
