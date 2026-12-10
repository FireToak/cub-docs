# Analyse des droits effectifs (Partage SMB vs NTFS)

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
- [3. Matrice de calcul des droits effectifs](#3-matrice-de-calcul-des-droits-effectifs)
- [4. Diagnostic et résolution via l'interface graphique](#4-diagnostic-et-resolution-via-linterface-graphique)
- [5. Diagnostic et résolution via PowerShell](#5-diagnostic-et-resolution-via-powershell)
- [6. Validation et bonnes pratiques](#6-validation-et-bonnes-pratiques)

---

## 2. Contexte

Au sein de l'infrastructure CUB, l'accès aux ressources partagées sur les serveurs de fichiers Windows Server repose sur deux couches de sécurité distinctes : les **permissions de partage SMB** (accès réseau) et les **permissions NTFS** (accès système de fichiers local et réseau).

Lorsqu'un utilisateur accède à un dossier via le réseau (`\\SERVEUR\Partage`), Windows évalue les deux ensembles de droits et applique systématiquement **la règle la plus restrictive**. Un conflit entre ces deux couches provoque fréquemment des erreurs d'accès refusé (`Access Denied`), même lorsque les droits NTFS semblent correctement configurés. Cette procédure définit la méthodologie standardisée de diagnostic et de remédiation (GUI et PowerShell).

> [!warning] Priorité absolue du Refus explicite
> Dans l'évaluation des ACL (Access Control Lists), un **Refus (Deny)** explicite l'emporte toujours sur une **Autorisation (Allow)**, qu'elle provienne du partage SMB ou du système de fichiers NTFS.

---

## 3. Matrice de calcul des droits effectifs

Pour déterminer le droit final d'un utilisateur accédant à une ressource via SMB :

1. Cumuler les permissions **SMB** de l'utilisateur et de ses groupes (le plus permissif l'emporte, sauf *Deny*).
2. Cumuler les permissions **NTFS** de l'utilisateur et de ses groupes (le plus permissif l'emporte, sauf *Deny*).
3. Comparer les deux résultats : **le droit le plus restrictif s'applique**.

| Permission Partage SMB | Permission NTFS      | Droit effectif (Réseau)              |
| :--------------------- | :------------------- | :----------------------------------- |
| Lecture                | Contrôle total       | :lucide-check: Lecture seule         |
| Contrôle total         | Lecture              | :lucide-check: Lecture seule         |
| Modification           | Modification         | :lucide-check-check: Modification    |
| Contrôle total         | Refus (Deny)         | :lucide-x: Aucun accès               |
| Refus (Deny)           | Contrôle total       | :lucide-x: Aucun accès               |

> [!info] Accès local
> Si l'utilisateur ouvre une session directement sur le serveur (localement ou via RDP), seules les permissions **NTFS** s'appliquent. Les permissions de partage SMB sont ignorées.

---

## 4. Diagnostic et résolution via l'interface graphique {#4-diagnostic-et-resolution-via-linterface-graphique}

4.1. **Vérification des permissions de partage SMB.** Identifier les restrictions imposées au niveau réseau.

- Faire un clic droit sur le dossier partagé > **Propriétés**.
- Ouvrir l'onglet **Partage** > cliquer sur **Partage avancé...** > **Autorisations**.
- Vérifier les groupes présents (ex: `Tout le monde`, `Utilisateurs authentifiés`) et le niveau d'accès attribué (*Lecture*, *Modifier*, *Contrôle total*).

4.2. **Vérification des permissions NTFS.** Contrôler les ACL appliquées au système de fichiers et l'état de l'héritage.

- Dans les **Propriétés** du dossier, ouvrir l'onglet **Sécurité** > cliquer sur **Avancé**.
- Contrôler la liste des entrées d'autorisation, la colonne **Type** (*Autoriser* ou *Refuser*) et la colonne **Hérité de**.

4.3. **Simulation des droits effectifs.** Utiliser l'outil intégré de Windows pour calculer automatiquement le résultat final en incluant l'appartenance aux groupes Active Directory.

- Dans la fenêtre **Paramètres de sécurité avancés**, ouvrir l'onglet **Accès effectif** (*Effective Access*).
- Cliquer sur **Sélectionner un utilisateur** et renseigner le compte concerné.
- Cliquer sur **Afficher l'accès effectif**.
- Analyser la colonne **Accès limité par** : Windows indique explicitement si le blocage provient des *Autorisations de partage* (SMB) ou des *Autorisations de fichier* (NTFS).

---

## 5. Diagnostic et résolution via PowerShell {#5-diagnostic-et-resolution-via-powershell}

> [!note] Prérequis d'exécution
> Toutes les commandes ci-dessous doivent être exécutées dans une console PowerShell ouverte en tant qu'**Administrateur** sur le serveur de fichiers.

5.1. **Audit des permissions de partage SMB.** Lister les droits réseau appliqués sur un partage spécifique.

```powershell
Get-SmbShareAccess -Name "Partage_CUB" | Format-Table -AutoSize
```

- `Get-SmbShareAccess` : Récupère la liste de contrôle d'accès (ACL) du partage SMB.
- `-Name "Partage_CUB"` : Nom du partage réseau cible.
- `Format-Table -AutoSize` : Formate la sortie en tableau lisible ajusté automatiquement.

5.2. **Audit des permissions NTFS.** Afficher les droits NTFS détaillés, y compris l'héritage et les refus explicites.

```powershell
(Get-Acl -Path "D:\Partages\Partage_CUB").Access | Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited | Format-Table -AutoSize
```

- `Get-Acl -Path` : Lit le descripteur de sécurité NTFS du dossier spécifié.
- `.Access` : Extrait uniquement la collection des règles d'accès (ACE).
- `Select-Object` : Filtre l'affichage sur le compte/groupe (`IdentityReference`), les droits (`FileSystemRights`), le type Allow/Deny (`AccessControlType`) et l'héritage (`IsInherited`).

5.3. **Remédiation : Standardisation des droits SMB.** Aligner le partage sur le standard d'ingénierie (gestion permissive sur le partage, filtrage granulaire sur NTFS).

```powershell
Grant-SmbShareAccess -Name "Partage_CUB" -AccountName "Utilisateurs authentifiés" -AccessRight Change -Force
Revoke-SmbShareAccess -Name "Partage_CUB" -AccountName "Tout le monde" -Force
```

- `Grant-SmbShareAccess` : Accorde un droit sur le partage SMB.
- `-AccountName` : Compte ou groupe cible (`Utilisateurs authentifiés` ou `Authenticated Users` sur un OS EN).
- `-AccessRight Change` : Attribue le droit *Modification* (recommandé en production plutôt que `Full` pour éviter la modification d'ACL par les utilisateurs).
- `Revoke-SmbShareAccess` : Supprime l'entrée de partage trop permissive (`Tout le monde`).
- `-Force` : Exécute l'action sans demande de confirmation interactive.

5.4. **Remédiation : Ajustement des droits NTFS.** Appliquer ou corriger une permission NTFS sur un groupe Active Directory (méthode `icacls` recommandée pour sa fiabilité en production).

```powershell
icacls "D:\Partages\Partage_CUB" /grant "CUB\DL_Partage_CUB_RW:(OI)(CI)M"
```

- `icacls` : Utilitaire natif Windows de gestion des ACL NTFS.
- `/grant` : Ajoute une autorisation sans écraser les droits existants.
- `(OI)` : *Object Inherit* — propage le droit aux fichiers contenus dans le dossier.
- `(CI)` : *Container Inherit* — propage le droit aux sous-dossiers.
- `M` : Droit *Modification* (`R` pour Lecture, `F` pour Contrôle total).

---

## 6. Validation et bonnes pratiques

> [!tip] Standard d'architecture SMB / NTFS
> Pour éliminer les conflits de droits en production, appliquer systématiquement la règle suivante :
>
> - **Partage SMB :** `Utilisateurs authentifiés` avec le droit **Modification** (ou **Contrôle total** si la gestion des droits par les propriétaires est requise) et `Administrateurs` en **Contrôle total**.
> - **NTFS :** Appliquer le principe du **moindre privilège** de manière granulaire uniquement via des groupes de sécurité Active Directory (méthode **AGDLP**).

6.1. **Test de validation final.** Vérifier l'accès depuis un poste client membre du domaine avec un compte de test appartenant au groupe cible :

- Vérifier l'ouverture du chemin UNC (`\\SERVEUR\Partage_CUB`).
- Tester la création, la modification et la suppression d'un fichier test selon le profil de droits attendu.
