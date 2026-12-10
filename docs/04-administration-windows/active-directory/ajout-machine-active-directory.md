# Ajout d'une machine au domaine Active Directory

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
- [4. Jonction au domaine via PowerShell](#4-jonction-au-domaine-via-powershell)
- [5. Jonction au domaine via l'interface graphique (GUI)](#5-jonction-au-domaine-via-linterface-graphique)
- [6. Vérification et validation](#6-verification)

---

## 2. Contexte

L'intégration d'un poste client ou d'un serveur Windows au domaine Active Directory (AD DS) de l'infrastructure **CUB** permet de centraliser l'authentification (Kerberos/NTLM), la gestion des accès et l'application des stratégies de groupe (GPO).

Pour fonctionner, la machine cible dépend directement des contrôleurs de domaine (DC) pour la résolution de noms (**DNS** sur le port `53`), l'annuaire (**LDAP/LDAPS** sur les ports `389`/`636`), l'authentification (**Kerberos** sur le port `88`) et la synchronisation horaire (**NTP** sur le port `123`).

> [!warning] Attention !
> Un décalage horaire supérieur à 5 minutes entre la machine cible et le contrôleur de domaine entraînera un échec immédiat de l'authentification Kerberos lors de la jonction.

---

## 3. Prérequis {#3-prerequis}

3.1. **Configurer le serveur DNS principal.** Pointer l'interface réseau de la machine cible vers l'adresse IP du contrôleur de domaine (DNS interne CUB) afin de pouvoir résoudre les enregistrements SRV du domaine.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("192.168.10.10")
```

- `Set-DnsClientServerAddress` : Cmdlet PowerShell permettant de configurer les adresses des serveurs DNS sur une interface réseau.
- `-InterfaceAlias` : Nom de la carte réseau concernée (ex: `"Ethernet"`).
- `-ServerAddresses` : Adresse IP du contrôleur de domaine faisant office de serveur DNS.

3.2. **Vérifier la résolution DNS et la connectivité réseau.** Tester la joignabilité du domaine avant d'exécuter la jonction.

```powershell
Resolve-DnsName -Name "local.dortmund.cub.sioplc.fr" -Type SRV
Test-NetConnection -ComputerName "local.dortmund.cub.sioplc.fr" -Port 389
```

- `Resolve-DnsName` : Interroge le serveur DNS pour vérifier la résolution du domaine.
- `-Type SRV` : Vérifie spécifiquement les enregistrements de service Active Directory.
- `Test-NetConnection` : Teste la connectivité réseau vers une cible sur un port TCP donné (`389` pour LDAP).

> [!note] Nom d'hôte (Hostname)
> Assurez-vous que la machine respecte la convention de nommage de l'infrastructure CUB avant la jonction (ex: `SRV-WEB-01` ou `PC-ADMIN-01`).

---

## 4. Jonction au domaine via PowerShell

4.1. **Exécuter la jonction au domaine.** Ouvrir un terminal PowerShell en tant qu'administrateur et lancer la commande d'intégration avec redémarrage automatique.

```powershell
Add-Computer -DomainName "local.dortmund.cub.sioplc.fr" -Credential "DORTMUND\Administrateur" -Restart
```

- `Add-Computer` : Cmdlet permettant d'ajouter l'ordinateur local à un domaine ou un groupe de travail.
- `-DomainName` : Nom DNS complet (FQDN) du domaine Active Directory cible.
- `-Credential` : Compte disposant des droits de jonction au domaine (une fenêtre de saisie du mot de passe s'ouvrira).
- `-OUPath` : *(Optionnel)* Chemin LDAP de l'Unité d'Organisation (OU) dans laquelle placer l'objet ordinateur.
- `-Restart` : Redémarre automatiquement la machine une fois la jonction effectuée pour appliquer les changements.

![Exécution PowerShell et invite d'identifiants](./assets/ajout-machine-active-directory/02-powershell-join.png)

---

## 5. Jonction au domaine via l'interface graphique

> [!tip] Usage
> Utiliser cette méthode uniquement si PowerShell est indisponible ou dans le cadre d'un déploiement manuel ponctuel.

5.1. **Ouvrir les propriétés système.** Lancer la fenêtre des propriétés système via la commande `Exécuter` (`Win + R`).

```batch
sysdm.cpl
```

- `sysdm.cpl` : Raccourci du Panneau de configuration ouvrant directement les **Propriétés système**.

5.2. **Modifier l'appartenance au domaine.**

1. Dans l'onglet **Nom de l'ordinateur**, cliquer sur **Modifier...**.
2. Sélectionner **Domaine** et saisir le nom du domaine (`local.dortmund.cub.sioplc.fr`).
3. Cliquer sur **OK**, puis renseigner les identifiants d'un compte autorisé (`CUB\Administrateur`).
4. Valider le message de bienvenue dans le domaine et redémarrer la machine.

![Propriétés système - Modification du domaine](./assets/ajout-machine-active-directory/03-gui-domain.png)

---

## 6. Vérification

6.1. **Contrôler l'état de la jonction.** Après le redémarrage, se connecter avec un compte du domaine (`DORTMUND\utilisateur`) et vérifier la relation d'approbation sécurisée (Secure Channel).

```powershell
(Get-CimInstance -ClassName Win32_ComputerSystem).Domain
Test-ComputerSecureChannel -Verbose
```

- `Get-CimInstance -ClassName Win32_ComputerSystem` : Récupère les informations système de la machine ; la propriété `.Domain` doit retourner `local.dortmund.cub.sioplc.fr`.
- `Test-ComputerSecureChannel` : Vérifie que le canal sécurisé entre la machine locale et le contrôleur de domaine est actif et fonctionnel (doit retourner `True`).
- `-Verbose` : Affiche les détails de l'exécution de la commande.

6.2. **Tableau de contrôle post-déploiement.**

| Contrôle                     | Commande / Outil                     | Résultat attendu                  |
| :--------------------------- | :----------------------------------- | :-------------------------------- |
| Appartenance au domaine      | `systeminfo \| findstr /B /C:"Domaine"` | `cub.local`                       |
| Canal sécurisé AD            | `Test-ComputerSecureChannel`         | :lucide-check: `True`             |
| Application des GPO          | `gpupdate /force`                    | :lucide-check: Mise à jour réussie |
| Présence dans l'annuaire AD  | Console `dsa.msc` (sur le DC)        | Objet ordinateur présent dans l'OU |
