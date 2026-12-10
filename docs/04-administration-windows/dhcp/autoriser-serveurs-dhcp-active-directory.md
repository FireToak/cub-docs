# Autoriser les serveurs DHCP dans l'Active Directory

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
- [3. Procédure via l'interface graphique (Console DHCP)](#3-procedure-via-linterface-graphique-console-dhcp)
- [4. Procédure via PowerShell (Directement sur l'AD)](#4-procedure-via-powershell-directement-sur-lad)

## 2. Contexte

Dans une infrastructure Active Directory, un serveur Windows disposant du rôle DHCP ne peut pas distribuer d'adresses IP tant qu'il n'est pas explicitement autorisé dans l'annuaire AD DS. Ce mécanisme de sécurité empêche le déploiement de serveurs DHCP pirates (*Rogue DHCP*) sur le réseau.

Dans le cadre de l'infrastructure CUB, l'autorisation enregistre le nom FQDN et l'adresse IP du serveur DHCP dans la partition de configuration de l'Active Directory, permettant ainsi au service DHCP de démarrer et de répondre aux requêtes clients sur les différents VLANs.

> [!warning] Prérequis de droits
> L'autorisation d'un serveur DHCP dans l'Active Directory nécessite d'être membre du groupe **Administrateurs de l'entreprise** (*Enterprise Admins*).

## 3. Procédure via l'interface graphique (Console DHCP) {#3-procedure-via-linterface-graphique-console-dhcp}

3.1. **Connexion au serveur d'administration.** Connectez-vous au serveur **WAC** (Windows Admin Center) en RDP, puis ouvrez la console d'administration **DHCP**.

![Console d'administration DHCP](./assets/autoriser-serveurs-dhcp-active-directory/01-console-administration.png)

3.2. **Ouverture de la gestion des serveurs autorisés.** Faites un clic droit sur la racine **DHCP** dans le volet de gauche, puis sélectionnez **Gérer les serveurs autorisés**.

![Menu contextuel Gérer les serveurs autorisés](./assets/autoriser-serveurs-dhcp-active-directory/02-menu-gerer-serveurs-autorises.png)

3.3. **Lancement de l'autorisation.** Dans la fenêtre qui s'ouvre, cliquez sur le bouton **Autoriser**.

![Fenêtre de gestion des serveurs autorisés](./assets/autoriser-serveurs-dhcp-active-directory/03-fenetre-gerer-serveurs-autorises.png)

3.4. **Saisie du serveur DHCP.** Indiquez le nom (ou l'adresse IP) du serveur DHCP à autoriser dans le champ dédié.

![Saisie du nom du serveur DHCP](./assets/autoriser-serveurs-dhcp-active-directory/04-saisie-nom-serveur-dhcp.png)

3.5. **Confirmation de la résolution.** Cliquez sur **OK** pour valider la résolution du nom et de l'adresse IP du serveur.

![Confirmation du nom et de l'IP du serveur](./assets/autoriser-serveurs-dhcp-active-directory/05-confirmation-nom-ip-serveur.png)

3.6. **Sélection du serveur.** Sélectionnez votre serveur dans la liste des serveurs autorisés, puis cliquez sur **OK**.

![Sélection du serveur dans la liste](./assets/autoriser-serveurs-dhcp-active-directory/06-selection-serveur-autorise.png)

3.7. **Vérification du résultat final.** Le serveur apparaît désormais comme actif et autorisé dans la console DHCP (icône verte).

![Résultat final du serveur DHCP autorisé](./assets/autoriser-serveurs-dhcp-active-directory/07-resultat-final-serveur-autorise.png)

## 4. Procédure via PowerShell (Directement sur l'AD) {#4-procedure-via-powershell-directement-sur-lad}

4.1. **Autoriser le serveur DHCP dans l'Active Directory.** Ouvrez une console PowerShell en tant qu'administrateur sur le contrôleur de domaine et exécutez la commande suivante :

```powershell
Add-DhcpServerInDC -DnsName "srv-dhcp.cub.local" -IPAddress "10.0.0.10"
```

- `Add-DhcpServerInDC` : Cmdlet PowerShell permettant d'ajouter un serveur DHCP à la liste des serveurs autorisés dans l'Active Directory.
- `-DnsName` : Nom complet (FQDN) du serveur DHCP à autoriser (à adapter selon votre infrastructure).
- `-IPAddress` : Adresse IPv4 du serveur DHCP à autoriser (à adapter selon votre infrastructure).

4.2. **Vérifier la liste des serveurs autorisés.** Contrôlez que le serveur est bien enregistré dans l'annuaire AD :

```powershell
Get-DhcpServerInDC
```

- `Get-DhcpServerInDC` : Cmdlet PowerShell qui interroge l'Active Directory et affiche le nom DNS ainsi que l'adresse IP de tous les serveurs DHCP actuellement autorisés.

> [!tip] Révoquer une autorisation
> En cas d'erreur ou de décommissionnement, vous pouvez retirer l'autorisation d'un serveur DHCP avec la commande : `Remove-DhcpServerInDC -DnsName "srv-dhcp.cub.local" -IPAddress "10.0.0.10"`.
