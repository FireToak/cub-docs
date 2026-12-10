# Installer RSAT pour la gestion des services (AD, DNS, DHCP, GPO)

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 02/12/2026
- **Domaine :** Administration Windows

---

## 1. Sommaire

- [1. Sommaire](#1-sommaire)
- [2. Contexte](#2-contexte)
- [3. Prérequis](#3-prerequis)
- [4. Inventaire des fonctionnalités RSAT](#4-inventaire-des-fonctionnalites-rsat)
- [5. Déploiement des outils d'administration](#5-deploiement-des-outils-dadministration)
- [6. Vérification du déploiement](#6-verification-du-deploiement)

---

## 2. Contexte

Les outils **RSAT** (*Remote Server Administration Tools*) permettent d'administrer à distance les rôles et fonctionnalités Windows Server depuis un poste ou un serveur d'administration dédié (bastion).

Dans l'infrastructure **CUB**, ce déploiement permet de centraliser la gestion des services critiques (**Active Directory**, **DNS**, **DHCP** et **GPO**) sans ouvrir de session RDP directement sur les contrôleurs de domaine, réduisant ainsi la surface d'attaque. Le serveur hébergeant RSAT doit disposer des flux réseau autorisés (LDAP/LDAPS, Kerberos, RPC, DNS) vers les serveurs de l'infrastructure cible.

---

## 3. Prérequis {#3-prerequis}

> [!warning] Privilèges requis
> L'installation de fonctionnalités Windows Server nécessite une session ouverte avec un compte disposant des **privilèges d'administrateur local** et une console **PowerShell exécutée en tant qu'administrateur**.

- Serveur Windows Server opérationnel et intégré au domaine (ou disposant d'une connectivité réseau vers le domaine).
- Accès au référentiel de fonctionnalités Windows (local ou via Windows Update / WSUS).

---

## 4. Inventaire des fonctionnalités RSAT {#4-inventaire-des-fonctionnalites-rsat}

4.1. **Lister les outils RSAT disponibles.** Exécutez la commande suivante pour auditer l'état (`Available` ou `Installed`) des fonctionnalités RSAT présentes sur le système.

```powershell
Get-WindowsFeature -Name RSAT*
```

- `Get-WindowsFeature` : Cmdlet PowerShell permettant de récupérer la liste et l'état des rôles et fonctionnalités Windows Server.
- `-Name RSAT*` : Filtre les résultats à l'aide du caractère générique `*` pour n'afficher que les fonctionnalités dont le nom commence par `RSAT`.

> [!info] Cas particulier des GPO
> La console de gestion des stratégies de groupe (**GPMC**) est une fonctionnalité distincte de la hiérarchie `RSAT*`. Son nom système est `GPMC`.

---

## 5. Déploiement des outils d'administration {#5-deploiement-des-outils-dadministration}

Le tableau ci-dessous récapitule les fonctionnalités ciblées pour l'administration de l'infrastructure CUB :

| Service géré | Nom de la fonctionnalité | Rôle principal |
| :----------- | :----------------------- | :------------- |
| **Active Directory** | `RSAT-AD-Tools` | Consoles AD DS/AD LDS, Centre d'administration et module PowerShell AD |
| **DNS** | `RSAT-DNS-Server` | Gestionnaire DNS et module PowerShell associé |
| **DHCP** | `RSAT-DHCP` | Console d'administration DHCP et module PowerShell associé |
| **GPO** | `GPMC` | Console de gestion des stratégies de groupe (*Group Policy Management*) |

5.1. **Installer les fonctionnalités ciblées.** Déployez l'ensemble des outils requis en une seule commande idempotente incluant toutes les sous-fonctionnalités.

```powershell
Install-WindowsFeature -Name RSAT-AD-Tools, RSAT-DNS-Server, RSAT-DHCP, GPMC -IncludeAllSubFeature
```

- `Install-WindowsFeature` : Cmdlet PowerShell dédiée à l'installation de rôles et fonctionnalités sur Windows Server.
- `-Name` : Spécifie la liste des fonctionnalités à installer, séparées par des virgules.
- `-IncludeAllSubFeature` : Force l'installation automatique de toutes les sous-fonctionnalités dépendantes (consoles graphiques MMC et modules PowerShell).

---

## 6. Vérification du déploiement {#6-verification-du-deploiement}

6.1. **Contrôler l'état d'installation via PowerShell.** Vérifiez que les quatre fonctionnalités affichent bien l'état `Installed`.

```powershell title="Validation post-déploiement"
Get-WindowsFeature -Name RSAT-AD-Tools, RSAT-DNS-Server, RSAT-DHCP, GPMC | Where-Object InstallState -eq "Installed"
```

- `|` (*Pipeline*) : Transmet les objets retournés par la première commande en entrée de la seconde.
- `Where-Object` : Filtre les objets selon une condition spécifique.
- `InstallState -eq "Installed"` : Ne conserve que les fonctionnalités dont la propriété d'état est strictement égale (`-eq`) à `Installed`.

6.2. **Accéder aux consoles graphiques.** Une fois la validation effectuée, les outils sont accessibles depuis :

- Le menu **Outils** du **Gestionnaire de serveur** (*Server Manager*).
- Le dossier **Outils d'administration Windows** dans le menu **Démarrer**.

> [!success] Déploiement validé
> Si les 4 fonctionnalités apparaissent avec le statut `Installed` et que les consoles s'ouvrent sans erreur, le serveur est prêt pour l'administration distante de l'infrastructure CUB.
