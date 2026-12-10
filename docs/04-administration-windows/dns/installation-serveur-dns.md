# Installation du service DNS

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
- [4. Installation via l'interface graphique (GUI)](#4-installation-via-linterface-graphique-gui)
- [5. Installation via PowerShell](#5-installation-via-powershell)
- [6. Vérification du déploiement](#6-verification-du-deploiement)

## 2. Contexte

Le service **DNS (Domain Name System)** assure la résolution de noms (FQDN vers adresses IP et inversement) au sein de l'infrastructure CUB. Il constitue une brique critique indispensable au bon fonctionnement d'Active Directory, à la localisation des services internes et à l'accès aux ressources externes via des redirecteurs.

| Flux | Protocole | Port | Usage |
| :--- | :--- | :--- | :--- |
| Requêtes clients | `UDP` | `53` | Résolution de noms standard |
| Transferts de zones | `TCP` | `53` | Réplication entre serveurs DNS et requêtes > 512 octets |

## 3. Prérequis {#3-prerequis}

> [!warning] Configuration réseau impérative
> Le serveur Windows doit impérativement disposer d'une **adresse IP statique** avant l'installation du rôle DNS. Un bail DHCP entraînerait une rupture de la résolution de noms sur l'ensemble du réseau.

- Disposer d'un compte membre du groupe **Administrateurs** local.
- Avoir renommé le serveur selon la convention de nommage de l'infrastructure (ex: `SRV-DNS-01`).
- Vérifier que les ports **53 TCP/UDP** sont ouverts sur le pare-feu local et réseau.

## 4. Installation via l'interface graphique (GUI)

4.1. **Ouvrir l'assistant d'ajout de rôles.** Lancer le **Gestionnaire de serveur** (*Server Manager*), puis cliquer sur **Gérer** > **Ajouter des rôles et des fonctionnalités**.

4.2. **Sélectionner le type d'installation et le serveur.**

- Cliquer sur **Suivant** jusqu'à l'étape *Type d'installation* et sélectionner **Installation basée sur un rôle ou une fonctionnalité**.
- À l'étape *Sélection du serveur*, choisir le serveur cible dans le pool de serveurs, puis cliquer sur **Suivant**.

4.3. **Sélectionner le rôle Serveur DNS.**

- Cocher la case **Serveur DNS**.
- Dans la fenêtre contextuelle qui s'affiche, cliquer sur **Ajouter des fonctionnalités** pour inclure les outils d'administration (console MMC DNS et module PowerShell).
- Cliquer sur **Suivant** jusqu'à l'étape *Confirmation*.

4.4. **Lancer l'installation.**

- Cliquer sur **Installer** et attendre la fin du déploiement.
- Une fois terminé, cliquer sur **Fermer**.

> [!info] Redémarrage
> L'installation du rôle DNS seul ne nécessite généralement pas de redémarrage du serveur.

## 5. Installation via PowerShell

5.1. **Vérifier la disponibilité du rôle.** Ouvrir une console PowerShell en tant qu'administrateur et vérifier l'état actuel du rôle DNS.

```powershell
Get-WindowsFeature -Name DNS
```

- `Get-WindowsFeature` : Cmdlet permettant de lister les rôles et fonctionnalités disponibles ou installés sur Windows Server.
- `-Name DNS` : Filtre l'affichage uniquement sur le rôle nommé `DNS`.

5.2. **Installer le rôle DNS et ses outils d'administration.** Exécuter la commande d'installation suivante :

```powershell
Install-WindowsFeature -Name DNS -IncludeManagementTools
```

- `Install-WindowsFeature` : Cmdlet dédiée à l'installation de rôles et fonctionnalités Windows Server.
- `-Name DNS` : Spécifie l'identifiant du rôle **Serveur DNS** à installer.
- `-IncludeManagementTools` : Installe automatiquement la console graphique DNS et le module PowerShell `DnsServer` nécessaires à l'administration.

## 6. Vérification du déploiement {#6-verification-du-deploiement}

6.1. **Contrôler l'état du service Windows.** Vérifier que le service `DNS` est bien en cours d'exécution (`Running`).

```powershell title="verify_dns_service.ps1"
Get-Service -Name DNS
```

- `Get-Service` : Récupère l'état des services Windows sur la machine locale.
- `-Name DNS` : Cible spécifiquement le service DNS Server.

6.2. **Tester la résolution locale.** Valider que le serveur répond correctement aux requêtes DNS.

```powershell
Resolve-DnsName -Name localhost -Server 127.0.0.1
```

- `Resolve-DnsName` : Cmdlet PowerShell moderne remplaçant `nslookup` pour effectuer des requêtes de résolution DNS.
- `-Name localhost` : Nom d'hôte à résoudre.
- `-Server 127.0.0.1` : Force l'interrogation directe du serveur DNS local fraîchement installé.

> [!success] Validation
> Si le service est à l'état `Running` et que `Resolve-DnsName` retourne l'adresse de bouclage (`127.0.0.1` / `::1`), le service DNS est opérationnel et prêt pour la création des zones de recherche directe et inversée.
