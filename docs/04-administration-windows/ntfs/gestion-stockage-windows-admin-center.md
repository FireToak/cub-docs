# Gestion du stockage Windows Server à distance via Windows Admin Center (WAC)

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
- [3. Connexion à Windows Admin Center (WAC)](#3-connexion-a-windows-admin-center-wac)
- [4. Initialisation du disque brut](#4-initialisation-du-disque-brut)
- [5. Création et formatage du volume NTFS](#5-creation-et-formatage-du-volume-ntfs)

## 2. Contexte

Cette procédure détaille la mise en service à distance d'un nouveau disque dur brut attaché au serveur **AD0** au sein de l'infrastructure **CUB**.

L'administration est réalisée via **Windows Admin Center (WAC)** afin de centraliser la gestion système sans ouvrir de session RDP directe sur le contrôleur de domaine. L'opération consiste à initialiser le disque en **GPT**, créer un volume **NTFS** nommé **DATA** et lui attribuer la lettre de lecteur **F:**.

> [!info] Prérequis
>
> - Le disque virtuel ou physique doit être préalablement rattaché à la machine **AD0** depuis l'hyperviseur.
> - Disposer d'un compte d'administration autorisé à gérer le serveur **AD0** via WinRM / Windows Admin Center.

## 3. Connexion à Windows Admin Center (WAC) {#3-connexion-a-windows-admin-center-wac}

3.1. **Accéder à l'interface web WAC.** Ouvrir un navigateur web, saisir l'URL du serveur **Windows Admin Center** et s'authentifier avec un compte administrateur du domaine.

- [WAC](https://192.168.4.5)

3.2. **Sélectionner le serveur cible.** Dans l'inventaire des serveurs, cliquer sur **AD0** pour établir la connexion distante.

![Sélectionner le serveur cible](./assets/gestion-stockage-windows-admin-center/01-selectionner-serveur-cible.png)

3.3. **Ouvrir le gestionnaire de stockage.** Dans le panneau de navigation latéral, descendre dans la section **Outils** puis cliquer sur **Stockage**.

![Ouvrir le gestionnaire de stockage](./assets/gestion-stockage-windows-admin-center/02-ouvrir-gestionnaire-stockage.png)

## 4. Initialisation du disque brut

4.1. **Sélectionner le disque non initialisé.** Dans l'onglet **Disques**, repérer le disque à l'état non initialisé (hors ligne ou inconnu), le sélectionner puis cliquer sur **Initialiser le disque**.

![Initialiser le disque](./assets/gestion-stockage-windows-admin-center/03-initialiser-disque.png)

4.2. **Choisir le style de partition.** Sélectionner **GPT (GUID Partition Table)** puis valider l'initialisation.

![Choix du style de partition GPT](./assets/gestion-stockage-windows-admin-center/04-choisir-style-partition.png)

> [!tip] Pourquoi choisir GPT ?
> Le style de partition **GPT** est le standard moderne recommandé en production. Contrairement au MBR, il supporte les disques de plus de 2 To, permet de créer un nombre quasi illimité de partitions et intègre une redondance de la table de partition (CRC32) pour une meilleure résilience.

## 5. Création et formatage du volume NTFS {#5-creation-et-formatage-du-volume-ntfs}

5.1. **Configurer le nouveau volume.** Sélectionner le disque fraîchement initialisé, cliquer sur **Créer un volume**, puis renseigner les paramètres suivants :

| Paramètre | Valeur à configurer |
| :--- | :--- |
| **Lettre de lecteur** | `F` |
| **Nom de volume** | `DATA` |
| **Système de fichiers** | `NTFS` |
| **Utiliser la taille maximale** | :lucide-check: Coché |

![Paramètres de création du volume NTFS](./assets/gestion-stockage-windows-admin-center/05-parametres-creation-volume-ntfs.png)

5.2. **Valider la création.** Cliquer sur **Créer** pour lancer le partitionnement et le formatage du volume.

> [!warning] Impact sur les données
> Le formatage d'un volume efface intégralement les données éventuellement présentes sur l'espace sélectionné. Vérifier impérativement le numéro du disque cible avant de valider.

5.3. **Vérifier le déploiement.** Une fois l'opération terminée, contrôler dans l'onglet **Volumes** de WAC que le lecteur **DATA (F:)** apparaît bien avec l'état **Sain (Healthy)** et le système de fichiers **NTFS**.

> [!success] Validation
> Le volume **DATA (F:)** est désormais monté, formaté en NTFS et prêt à héberger des données sur le serveur **AD0**.
