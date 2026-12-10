# Déploiement de la méthode AGDLP sous Active Directory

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
- [3. Règles de nommage et d'imbrication](#3-regles-de-nommage-et-dimbrication)
- [4. Déploiement via l'interface graphique](#4-deploiement-via-linterface-graphique)
- [5. Déploiement via PowerShell](#5-deploiement-via-powershell)

## 2. Contexte

La méthode **AGDLP** (*Account, Global, Domain Local, Permission*) est la recommandation officielle de Microsoft pour structurer la gestion des droits d'accès au sein d'un annuaire Active Directory.

Au sein de l'infrastructure **CUB**, ce modèle s'intègre directement sur le contrôleur de domaine Active Directory afin de découpler l'identité des utilisateurs des permissions appliquées sur les ressources réseau (partages SMB, imprimantes, applications). Ce découplage facilite l'administration quotidienne, garantit l'application du principe de moindre privilège et simplifie les audits de sécurité.

> [!info] Principe de la chaîne AGDLP
> Les **Comptes utilisateurs (A)** sont placés dans des **Groupes Globaux (G)** représentant un rôle ou un service. Ces groupes globaux sont imbriqués dans des **Groupes de Domaine Local (DL)** qui représentent une ressource et un niveau d'accès. Enfin, les **Permissions (P)** NTFS ou de partage sont attribuées uniquement aux groupes `DL_`.

## 3. Règles de nommage et d'imbrication {#3-regles-de-nommage-et-dimbrication}

Avant toute création, la convention de nommage suivante doit être respectée sur le domaine CUB :

| Préfixe | Étendue (Scope) | Rôle | Exemple |
| :--- | :--- | :--- | :--- |
| `G_` | Global | Regroupe les comptes utilisateurs par service ou fonction | `G_Compta` |
| `DL_` | Domaine Local | Représente l'accès à une ressource avec son droit (`RO`, `RW`) | `DL_Partage_Compta_RW` |

> [!warning] Règle d'imbrication stricte
> Il ne faut jamais attribuer de permissions directement à un utilisateur ou à un groupe Global (`G_`). De même, un groupe de Domaine Local (`DL_`) ne doit jamais contenir directement un compte utilisateur.

## 4. Déploiement via l'interface graphique {#4-deploiement-via-linterface-graphique}

4.1. **Ouvrir la console d'administration.** Lancer la console **Utilisateurs et ordinateurs Active Directory** (`dsa.msc`) depuis le Gestionnaire de serveur ou via la commande `Exécuter` (`Win + R`).

4.2. **Créer le groupe Global (`G_`).** Faire un clic droit sur l'Unité d'Organisation (OU) cible (ex : `OU=Groupes`), puis sélectionner **Nouveau > Groupe**. Renseigner les paramètres suivants :

- **Nom du groupe :** `G_Compta`
- **Étendue du groupe :** `Globale`
- **Type de groupe :** `Sécurité`

4.3. **Créer le groupe de Domaine Local (`DL_`).** Répéter l'opération dans l'OU dédiée aux ressources avec les paramètres suivants :

- **Nom du groupe :** `DL_Partage_Compta_RW`
- **Étendue du groupe :** `Domaine local`
- **Type de groupe :** `Sécurité`

4.4. **Ajouter les utilisateurs dans le groupe Global (`A -> G`).** Double-cliquer sur `G_Compta`, ouvrir l'onglet **Membres**, cliquer sur **Ajouter**, saisir le nom des utilisateurs (ex : `j.dupont`) puis valider.

4.5. **Imbriquer le groupe Global dans le groupe Domaine Local (`G -> DL`).** Double-cliquer sur `DL_Partage_Compta_RW`, ouvrir l'onglet **Membres**, cliquer sur **Ajouter**, saisir `G_Compta` puis valider.

4.6. **Vérifier les appartenances.** Ouvrir les propriétés du compte utilisateur (`j.dupont`) et consulter l'onglet **Membre de** pour vérifier sa présence dans `G_Compta`. Ouvrir ensuite les propriétés de `G_Compta` et consulter l'onglet **Membre de** pour confirmer son imbrication dans `DL_Partage_Compta_RW`.

## 5. Déploiement via PowerShell {#5-deploiement-via-powershell}

> [!note] Prérequis
> Les commandes suivantes doivent être exécutées manuellement dans une console **PowerShell en tant qu'administrateur** sur le contrôleur de domaine (ou un poste équipé des outils RSAT Active Directory).

5.1. **Créer le groupe Global (`G_`).** Utiliser la cmdlet `New-ADGroup` pour créer le groupe de sécurité global dans l'OU spécifiée.

```powershell title="Création du groupe Global"
New-ADGroup -Name "G_Compta" -SamAccountName "G_Compta" -GroupCategory Security -GroupScope Global -Path "OU=Groupes,DC=cub,DC=lan" -Description "Groupe global du service Comptabilité"
```

- `New-ADGroup` : Cmdlet permettant de créer un nouveau groupe dans Active Directory.
- `-Name` : Nom complet (CN) du groupe dans l'annuaire.
- `-SamAccountName` : Nom pré-Windows 2000 utilisé pour l'identification unique sur le domaine.
- `-GroupCategory` : Définit le type de groupe (`Security` pour la gestion des droits, par opposition à `Distribution`).
- `-GroupScope` : Définit l'étendue du groupe (`Global`).
- `-Path` : Chemin LDAP (*Distinguished Name*) de l'OU où sera stocké le groupe.
- `-Description` : Texte descriptif facilitant l'exploitation.

5.2. **Créer le groupe de Domaine Local (`DL_`).** Exécuter `New-ADGroup` en modifiant l'étendue vers `DomainLocal`.

```powershell title="Création du groupe de Domaine Local"
New-ADGroup -Name "DL_Partage_Compta_RW" -SamAccountName "DL_Partage_Compta_RW" -GroupCategory Security -GroupScope DomainLocal -Path "OU=Groupes,DC=cub,DC=lan" -Description "Accès lecture/écriture sur le partage Comptabilité"
```

- `-GroupScope DomainLocal` : Définit le groupe comme groupe de Domaine Local, destiné à recevoir les permissions sur les ressources.

5.3. **Ajouter un utilisateur au groupe Global (`A -> G`).** Utiliser `Add-ADGroupMember` pour lier le compte utilisateur au groupe `G_`.

```powershell title="Ajout de l'utilisateur dans le groupe Global"
Add-ADGroupMember -Identity "G_Compta" -Members "j.dupont"
```

- `Add-ADGroupMember` : Cmdlet permettant d'ajouter un ou plusieurs objets (utilisateurs, ordinateurs ou groupes) en tant que membres d'un groupe AD.
- `-Identity` : Nom du groupe cible qui reçoit les membres.
- `-Members` : Identifiant (`SamAccountName`) de l'utilisateur à ajouter (plusieurs valeurs peuvent être séparées par une virgule).

5.4. **Imbriquer le groupe Global dans le groupe Domaine Local (`G -> DL`).** Utiliser la même cmdlet pour placer `G_Compta` à l'intérieur de `DL_Partage_Compta_RW`.

```powershell title="Imbrication du groupe Global dans le groupe Domaine Local"
Add-ADGroupMember -Identity "DL_Partage_Compta_RW" -Members "G_Compta"
```

- `-Identity "DL_Partage_Compta_RW"` : Groupe de Domaine Local cible.
- `-Members "G_Compta"` : Groupe Global imbriqué dans le groupe de Domaine Local.

5.5. **Vérifier les membres directs et récursifs du groupe `DL_`.** Contrôler que l'imbrication résout bien les utilisateurs finaux grâce à `Get-ADGroupMember`.

```powershell title="Vérification récursive des membres"
Get-ADGroupMember -Identity "DL_Partage_Compta_RW" -Recursive | Select-Object Name, SamAccountName, ObjectClass
```

- `Get-ADGroupMember` : Cmdlet qui liste les membres d'un groupe Active Directory.
- `-Identity` : Nom du groupe à inspecter.
- `-Recursive` : Explore tous les groupes imbriqués pour afficher uniquement les comptes finaux (utilisateurs) qui héritent des droits.
- `|` (*Pipeline*) : Transmet le résultat de la première commande en entrée de la suivante.
- `Select-Object` : Filtre l'affichage pour ne conserver que les colonnes utiles (`Name`, `SamAccountName`, `ObjectClass`).

5.6. **Vérifier l'appartenance d'un groupe ou d'un utilisateur.** Utiliser `Get-ADPrincipalGroupMembership` pour afficher tous les groupes dont un objet est membre direct.

```powershell title="Vérification des groupes d'un objet"
Get-ADPrincipalGroupMembership -Identity "G_Compta" | Select-Object Name, GroupScope
```

- `Get-ADPrincipalGroupMembership` : Cmdlet qui retourne la liste des groupes Active Directory auxquels appartient un utilisateur, un ordinateur ou un groupe.
- `-Identity "G_Compta"` : Objet dont on souhaite vérifier les appartenances (doit retourner `DL_Partage_Compta_RW`).

> [!tip] Prise en compte des nouveaux droits
> L'ajout d'un utilisateur dans un groupe de sécurité n'est effectif qu'après le renouvellement de son jeton Kerberos. L'utilisateur doit fermer puis rouvrir sa session Windows (ou exécuter `klist purge` dans un terminal) pour que les nouvelles permissions s'appliquent.
