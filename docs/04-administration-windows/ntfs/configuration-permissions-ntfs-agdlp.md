# Configuration des permissions NTFS avancées (AGDLP)

---

## Informations

* **Auteur :** Louis MEDO
* **Date :** 07/12/2026
* **Domaine :** Administration Windows

---

## 1. Sommaire

* [1. Sommaire](#1-sommaire)
* [2. Contexte](#2-contexte)
* [3. Matrice des permissions NTFS](#3-matrice-des-permissions-ntfs)
* [4. Configuration via interface graphique](#4-configuration-via-interface-graphique)
* [5. Configuration via icacls](#5-configuration-via-icacls)
* [6. Validation et audit des ACL](#6-validation-et-audit-des-acl)

## 2. Contexte

Dans le cadre de l'infrastructure **CUB**, le serveur de fichiers Windows Server héberge les partages réseau destinés aux différents services métiers. Afin de garantir le principe du moindre privilège et de maintenir une gestion des droits évolutive, l'attribution des permissions NTFS repose sur le modèle **AGDLP** (*Account → Global Group → Domain Local Group → Permissions*).

Ce composant s'intègre directement avec l'**Active Directory** :

* Les comptes utilisateurs (`A`) sont membres de groupes globaux métier (`GG_`).
* Les groupes globaux sont imbriqués dans des groupes locaux de domaine (`DL_`) représentant une ressource et un niveau d'accès (ex. `DL_Compta_RW`, `DL_Commun_Depot`).
* Les permissions NTFS (`P`) sont appliquées **exclusivement** aux groupes `DL_` ainsi qu'aux comptes système indispensables (`SYSTEM`, `Administrateurs`, `CRÉATEUR PROPRIÉTAIRE`).

> [!info] Combinaison Partage SMB et NTFS
> Les autorisations de partage SMB sont configurées de manière permissive (`Utilisateurs authentifiés : Contrôle total` ou `Modification`). Le filtrage réel et granulaire des accès est intégralement assuré par les ACL NTFS.

## 3. Matrice des permissions NTFS

Avant toute intervention sur le serveur de fichiers, la cible de sécurité est formalisée dans la matrice ci-dessous. L'exemple s'appuie sur l'arborescence `D:\Partages\Commun` avec un sous-dossier de dépôt `D:\Partages\Commun\Depot`.

| Dossier | Héritage | Principal (Groupe / Compte) | Étendue d'application | Lecture / Exécution | Écriture / Création | Suppression | Contrôle total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `SYSTEM` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `BUILTIN\Administrateurs` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `DL_Commun_RO` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-x: | :lucide-x: | :lucide-x: |
| `D:\Partages\Commun` | :lucide-x: Désactivé | `DL_Commun_RW` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-x: |
| `D:\Partages\Commun\Depot` | :lucide-x: Désactivé | `DL_Depot_Write` | Ce dossier, sous-dossiers et fichiers | :lucide-check: | :lucide-check: | :lucide-x: | :lucide-x: |
| `D:\Partages\Commun\Depot` | :lucide-x: Désactivé | `CRÉATEUR PROPRIÉTAIRE` | Sous-dossiers et fichiers uniquement | :lucide-check: | :lucide-check: | :lucide-check: | :lucide-check: |

> [!note] Fonctionnement du dossier de dépôt sans suppression
> Le groupe `DL_Depot_Write` peut lire et déposer des fichiers, mais ne peut supprimer aucun élément existant. L'ajout de `CRÉATEUR PROPRIÉTAIRE` avec une portée restreinte aux sous-dossiers et fichiers permet à chaque utilisateur de modifier ou supprimer **uniquement ses propres fichiers**.

## 4. Configuration via interface graphique

4.1. **Désactivation de l'héritage NTFS.** Isoler le dossier cible de l'arborescence parente pour éviter toute fuite de droits par défaut (notamment le groupe `Utilisateurs`).

* Effectuer un clic droit sur le dossier (`D:\Partages\Commun`) puis ouvrir **Propriétés** > onglet **Sécurité** > bouton **Avancé**.
* Cliquer sur **Désactiver l'héritage**.
* Sélectionner **Convertir les autorisations héritées en autorisations explicites sur cet objet**.
* Supprimer les entrées `Utilisateurs` (`BUILTIN\Users`) présentes dans la liste des autorisations.

> [!warning] Maintien de l'accès administratif
> Ne jamais choisir *Supprimer toutes les autorisations héritées* sans recréer immédiatement `SYSTEM` et `Administrateurs` en Contrôle total, au risque de verrouiller l'accès au dossier.

4.2. **Attribution des droits aux groupes `DL_`.** Associer les groupes locaux de domaine définis dans la matrice.

* Dans la fenêtre **Paramètres de sécurité avancés**, cliquer sur **Ajouter** > **Sélectionner un principal**.
* Saisir le nom du groupe (ex. `CUB\DL_Commun_RW`) puis valider.
* Définir **Type** sur `Autoriser` et **S'applique à** sur `Ce dossier, les sous-dossiers et les fichiers`.
* Cocher les autorisations de base souhaitées (`Modification` pour `DL_Commun_RW`, `Lecture et exécution` pour `DL_Commun_RO`), puis valider par **OK**.

4.3. **Configuration des permissions spéciales (dépôt sans suppression et `CRÉATEUR PROPRIÉTAIRE`).** Restreindre la suppression sur le dossier `D:\Partages\Commun\Depot` tout en permettant l'autogestion des fichiers déposés.

* Désactiver l'héritage sur `D:\Partages\Commun\Depot` (même procédure que l'étape 4.1) et retirer les groupes `DL_Commun_*` inutiles.
* Cliquer sur **Ajouter**, sélectionner le groupe `CUB\DL_Depot_Write`, puis cliquer sur **Afficher les autorisations avancées**.
* Cocher les autorisations suivantes (et laisser **Suppression** ainsi que **Suppression de sous-dossiers et de fichiers** décochées) :
* `Parcours du dossier / exécuter le fichier`
* `Liste du dossier / lecture de données`
* `Attributs de lecture` et `Attributs étendus de lecture`
* `Création de fichiers / écriture de données`
* `Création de dossiers / ajout de données`
* `Attributs d'écriture` et `Attributs étendus d'écriture`
* `Autorisations de lecture`


* Cliquer à nouveau sur **Ajouter**, sélectionner le principal `CRÉATEUR PROPRIÉTAIRE`.
* Définir **S'applique à** sur `Sous-dossiers et fichiers uniquement` et cocher `Contrôle total` (ou `Modification`).
* Valider l'ensemble en cliquant sur **Appliquer** puis **OK**.

## 5. Configuration via icacls

> [!tip] Exécution en mode élevé
> Toutes les commandes suivantes doivent être exécutées dans une console PowerShell ou CMD ouverte **En tant qu'administrateur** sur le serveur de fichiers.

5.1. **Désactivation de l'héritage et nettoyage des droits par défaut.** Couper l'héritage en conservant les droits existants convertis en explicites, puis supprimer le groupe `BUILTIN\Utilisateurs`.

```powershell
icacls "D:\Partages\Commun" /inheritance:d
icacls "D:\Partages\Commun" /remove:g "BUILTIN\Utilisateurs"

```

* `icacls` : Utilitaire natif Windows permettant d'afficher et de modifier les ACL NTFS.
* `/inheritance:d` : Désactive l'héritage et copie les autorisations héritées en autorisations explicites (préserve `SYSTEM` et `Administrateurs`).
* `/remove:g` : Supprime toutes les autorisations accordées (`g` = *grant*) au groupe spécifié.

5.2. **Attribution des droits aux groupes `DL_`.** Accorder la modification (`M`) à `DL_Commun_RW` et la lecture/exécution (`RX`) à `DL_Commun_RO` de manière récursive.

```powershell
icacls "D:\Partages\Commun" /grant "CUB\DL_Commun_RW:(OI)(CI)M"
icacls "D:\Partages\Commun" /grant "CUB\DL_Commun_RO:(OI)(CI)RX"

```

* `/grant` : Ajoute une règle d'autorisation NTFS pour le principal indiqué.
* `(OI)` (*Object Inherit*) : Applique la permission aux **fichiers**.
* `(CI)` (*Container Inherit*) : Applique la permission aux **sous-dossiers**.
* `M` : Droit **Modification** (lecture, écriture, exécution, suppression).
* `RX` : Droit **Lecture et exécution**.

5.3. **Configuration du dépôt sans suppression et de `CRÉATEUR PROPRIÉTAIRE`.** Isoler le sous-dossier `Depot`, appliquer les droits combinés `RX,W` au groupe `DL_Depot_Write` et configurer `CRÉATEUR PROPRIÉTAIRE` sur les sous-éléments uniquement.

```powershell
icacls "D:\Partages\Commun\Depot" /inheritance:d
icacls "D:\Partages\Commun\Depot" /remove:g "BUILTIN\Utilisateurs" "CUB\DL_Commun_RW" "CUB\DL_Commun_RO"
icacls "D:\Partages\Commun\Depot" /grant "CUB\DL_Depot_Write:(OI)(CI)(RX,W)"
icacls "D:\Partages\Commun\Depot" /grant "*S-1-3-0:(OI)(CI)(IO)F"

```

* `(RX,W)` : Combinaison de **Lecture/Exécution (`RX`)** et **Écriture (`W`)**, autorisant le dépôt sans accorder le droit de suppression.
* `*S-1-3-0` : SID universel de `CRÉATEUR PROPRIÉTAIRE` (le préfixe `*` est obligatoire avec `icacls` pour indiquer un SID ; rend la commande indépendante de la langue de l'OS).
* `(IO)` (*Inherit Only*) : Restreint l'application de la règle aux **sous-dossiers et fichiers uniquement**, sans l'appliquer au dossier racine `Depot`.
* `F` : Droit **Contrôle total** (*Full Control*).

## 6. Validation et audit des ACL

6.1. **Contrôle de l'état de l'héritage et des règles appliquées.** Afficher les permissions effectives du dossier pour vérifier leur conformité avec la matrice.

```powershell
icacls "D:\Partages\Commun\Depot"

```

* Exécuté sans option, `icacls` liste chaque principal suivi de ses drapeaux d'héritage et de ses droits NTFS.
* **Indicateur d'héritage :** La présence du marqueur `(I)` signifie qu'une règle est héritée. Son absence confirme que l'héritage est bien désactivé.

> [!success] Critères d'acceptation
> La mise en production est validée lorsque aucune entrée ne comporte le marqueur `(I)`, que `BUILTIN\Utilisateurs` n'apparaît plus, et qu'un utilisateur membre de `DL_Depot_Write` peut créer un fichier dans `Depot`, supprimer son propre fichier, mais reçoit un **Accès refusé** lors d'une tentative de suppression du fichier d'un autre utilisateur.
