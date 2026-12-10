# Gestion des objets Ordinateurs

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
- [3. Prérequis](#3-prerequis)
- [4. Déplacement via l'interface graphique](#4-deplacement-via-linterface-graphique)
- [5. Déplacement via PowerShell](#5-deplacement-via-powershell)
- [6. Vérification et application des stratégies](#6-verification-et-application-des-strategies)

## 2. Contexte

Lorsqu'un poste de travail ou un serveur rejoint le domaine Active Directory de l'infrastructure CUB, son objet Ordinateur est placé par défaut dans le conteneur `Computers` (`CN=Computers`). Ce conteneur n'étant pas une Unité d'Organisation (UO), il ne peut pas recevoir directement de stratégies de groupe (GPO) dédiées.

Le classement rigoureux des postes dans leurs UO respectives permet d'assurer :

- L'application automatique des GPO de sécurité et de configuration propres à chaque service.
- La délégation granulaire des droits d'administration.
- La maintenabilité et la lisibilité de l'annuaire Active Directory.

> [!warning] Impact sur les GPO
> Un poste laissé dans le conteneur `Computers` n'hérite que de la `Default Domain Policy`. Son déplacement dans une UO cible déclenchera l'application des GPO liées à cette UO lors du prochain rafraîchissement.

## 3. Prérequis {#3-prerequis}

| Prérequis | Description |
| :--- | :--- |
| **Droits AD** | :lucide-check: Compte membre du groupe `Admins du domaine` ou disposant d'une délégation de contrôle (suppression dans `Computers`, création dans l'UO cible). |
| **Outils** | :lucide-check: Console RSAT (`dsa.msc`) et module PowerShell `ActiveDirectory` installés sur le poste d'administration ou accès au Contrôleur de Domaine. |
| **Convention** | :lucide-check: Connaissance de l'arborescence des UO et de la convention de nommage des postes CUB. |

## 4. Déplacement via l'interface graphique {#4-deplacement-via-linterface-graphique}

4.1. **Ouvrir la console Active Directory.** Lancez l'outil *Utilisateurs et ordinateurs Active Directory* via la commande d'exécution (`Win + R`).

```powershell title="Exécution rapide"
dsa.msc
```

- `dsa.msc` : Fichier de console MMC (Microsoft Management Console) permettant d'administrer les objets Active Directory.

4.2. **Localiser l'objet Ordinateur.** Dépliez l'arborescence du domaine CUB et sélectionnez le conteneur par défaut `Computers`.

4.3. **Déplacer le poste vers son UO cible.** Faites un clic droit sur l'objet ordinateur concerné, cliquez sur **Déplacer...**, sélectionnez l'UO de destination dans l'arborescence, puis validez par **OK**.

> [!tip] Sélection multiple
> Il est possible de sélectionner plusieurs postes simultanément avec les touches `Ctrl` ou `Maj`, puis d'effectuer un clic droit -> **Déplacer...** pour les classer en une seule opération.

## 5. Déplacement via PowerShell {#5-deplacement-via-powershell}

> [!note] Exécution privilégiée
> Toutes les commandes ci-dessous doivent être exécutées dans un terminal PowerShell lancé avec des privilèges d'administration Active Directory.

5.1. **Lister les postes en attente de classement.** Affichez les objets ordinateurs actuellement présents dans le conteneur par défaut `Computers`.

```powershell title="Lister le conteneur Computers"
Get-ADComputer -Filter * -SearchBase "CN=Computers,DC=cub,DC=local" | Select-Object Name, DistinguishedName
```

- `Get-ADComputer` : Cmdlet permettant de récupérer un ou plusieurs objets ordinateurs dans Active Directory.
- `-Filter *` : Sélectionne l'ensemble des objets ordinateurs sans restriction.
- `-SearchBase` : Limite la recherche au conteneur spécifié (ici le conteneur par défaut `CN=Computers`).
- `|` (Pipeline) : Transmet le résultat de la première commande en entrée de la seconde.
- `Select-Object` : Filtre l'affichage pour ne retourner que le nom (`Name`) et le chemin LDAP complet (`DistinguishedName`).

5.2. **Récupérer le chemin LDAP (DN) de l'UO cible.** Identifiez le `DistinguishedName` exact de l'UO de destination avant d'effectuer le déplacement.

```powershell title="Rechercher une UO"
Get-ADOrganizationalUnit -Filter 'Name -like "*Postes*"' | Select-Object Name, DistinguishedName
```

- `Get-ADOrganizationalUnit` : Cmdlet permettant d'interroger les Unités d'Organisation de l'annuaire.
- `-Filter 'Name -like "*Postes*"'` : Recherche les UO dont le nom contient la chaîne `Postes`.

5.3. **Déplacer un poste spécifique.** Déplacez un ordinateur identifié par son nom vers l'UO cible.

```powershell title="Déplacement unitaire"
Get-ADComputer -Identity "PC-COMPTA-01" | Move-ADObject -TargetPath "OU=Comptabilite,OU=Postes,DC=cub,DC=local"
```

- `-Identity` : Désigne précisément l'objet ordinateur à cibler par son nom NetBIOS, son SamAccountName ou son DN.
- `Move-ADObject` : Cmdlet permettant de déplacer un objet Active Directory d'un conteneur ou d'une UO vers un autre emplacement.
- `-TargetPath` : Spécifie le `DistinguishedName` de l'UO de destination.

5.4. **Déplacer plusieurs postes par filtre de nommage.** Automatisez le classement manuel de plusieurs postes partageant un même préfixe.

```powershell title="Déplacement en masse" hl_lines="1"
Get-ADComputer -Filter 'Name -like "PC-COMPTA-*"' -SearchBase "CN=Computers,DC=cub,DC=local" | Move-ADObject -TargetPath "OU=Comptabilite,OU=Postes,DC=cub,DC=local" -WhatIf
```

- `-Filter 'Name -like "PC-COMPTA-*"'` : Cible uniquement les postes dont le nom commence par `PC-COMPTA-`.
- `-WhatIf` : Simule l'exécution de la commande sans appliquer de modification réelle. **Retirez ce paramètre** une fois le résultat validé pour exécuter le déplacement.

> [!warning] Protection contre la suppression accidentelle
> Si un objet ou une UO source est protégé contre la suppression accidentelle, le déplacement peut échouer avec une erreur d'accès refusé. Il faudra temporairement désactiver cette protection via `Set-ADObject -ProtectedFromAccidentalDeletion $false` avant le déplacement, puis la réactiver.

## 6. Vérification et application des stratégies {#6-verification-et-application-des-strategies}

6.1. **Vérifier le nouvel emplacement.** Contrôlez que le `DistinguishedName` du poste reflète bien sa nouvelle UO.

```powershell title="Contrôle d'emplacement"
Get-ADComputer -Identity "PC-COMPTA-01" | Select-Object Name, DistinguishedName
```

- `Get-ADComputer -Identity` : Interroge l'objet déplacé pour confirmer son nouveau chemin dans l'annuaire.

6.2. **Forcer la mise à jour des GPO à distance.** Déclenchez immédiatement l'application des stratégies de groupe liées à la nouvelle UO sur le poste client.

```powershell title="Rafraîchissement GPO distant"
Invoke-GPUpdate -Computer "PC-COMPTA-01" -Force
```

- `Invoke-GPUpdate` : Planifie une actualisation immédiate des stratégies de groupe sur un ordinateur distant (nécessite les flux pare-feu WinRM / RPC ouverts).
- `-Computer` : Indique le nom du poste cible.
- `-Force` : Réapplique l'ensemble des GPO, même celles qui n'ont pas été modifiées.