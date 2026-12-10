# Configuration du Proxy Web HTTPS sur Stormshield

![Bannière CUB](https://cub.bts.loutik.fr/assets/banniere_cub.png)

---

## Informations

- **Auteur :** Louis MEDO
- **Date :** 09/12/2026
- **Domaine :** Cybersécurité

---

## 1. Sommaire

- [2. Contexte](#2-contexte)
- [3. Prérequis](#3-prerequis)
- [4. Configuration du profil de filtrage SSL](#4-configuration-du-profil-de-filtrage-ssl)
- [5. Configuration du profil d'analyse protocolaire SSL](#5-configuration-du-profil-danalyse-protocolaire-ssl)
- [6. Création et application des règles de filtrage pare-feu (HTTPS)](#6-creation-et-application-des-regles-de-filtrage-pare-feu-https)
- [7. Validation et tests de fonctionnement](#7-validation-et-tests-de-fonctionnement)

---

## 2. Contexte

L'inspection SSL/TLS (Proxy Web HTTPS) permet au pare-feu de l'infrastructure **CUB** de déchiffrer à la volée les flux chiffrés (`TCP/443`) sortant des réseaux utilisateurs vers Internet. Ce mécanisme assure l'application effective du filtrage URL et de l'analyse antivirale/IPS sur le trafic HTTPS, tout en garantissant la conformité RGPD grâce à des exceptions ciblées pour les flux sensibles.

Ce composant s'intègre directement avec :

- L'infrastructure à clés publiques (**PKI**) interne (autorité de certification de signature).
- L'annuaire **Active Directory** (déploiement du certificat racine sur les postes clients via GPO).
- Le moteur de **filtrage URL** existant du pare-feu.

---

## 3. Prérequis {#3-prerequis}

> [!warning] Dépendance PKI et confiance client
> Sans le déploiement préalable du certificat de l'autorité de certification (CA) de signature dans le magasin d'autorités racines de confiance des postes clients (via GPO), les navigateurs afficheront systématiquement des alertes de sécurité (`ERR_CERT_AUTHORITY_INVALID`).

3.1. **Vérification des objets existants.** S'assurer que les éléments suivants sont présents et opérationnels sur le pare-feu :

| Composant | Rôle | Statut requis |
| :--- | :--- | :--- |
| **CA de signature SSL** | Génère dynamiquement les certificats présentés aux clients | :lucide-check: Importée avec clé privée |
| **Profil de filtrage URL** | Définit les catégories web autorisées/bloquées | :lucide-check: Configuré |
| **GPO Certificat Racine** | Distribue la CA publique aux postes du domaine CUB | :lucide-check: Appliquée |

---

## 4. Configuration du profil de filtrage SSL

Le profil de filtrage SSL détermine le comportement du proxy selon la catégorie ou la destination du flux HTTPS.

4.1. **Création du profil de filtrage.** Accéder au menu **Politique de sécurité > Filtrage SSL**, sélectionner un profil dédié (ex. `CUB_SSL_Filter`) et définir les règles dans l'ordre strict suivant :

| Priorité | Action | Catégories / Destinations | Justification |
| :--- | :--- | :--- | :--- |
| **1** | **Passer sans déchiffrer** | Banques, Santé, Gouvernement, Mises à jour OS | Conformité RGPD, secret médical/bancaire et *Certificate Pinning* |
| **2** | **Bloquer sans déchiffrer** | Malware, Phishing, Sites illicites | Blocage immédiat basé sur le champ SNI/CN sans surcharge CPU |
| **3** | **Déchiffrer** | `Any` (Par défaut) | Inspection approfondie du reste du trafic HTTPS |

> [!danger] Conformité RGPD
> Le déchiffrement des flux bancaires, de santé ou de messagerie personnelle est interdit par la réglementation. La règle **Passer sans déchiffrer** doit impérativement être positionnée en **première position** du profil.

4.2. **Sauvegarde du profil.** Valider et enregistrer la politique de filtrage SSL avant de l'associer au profil d'analyse protocolaire.

---

## 5. Configuration du profil d'analyse protocolaire SSL {#5-configuration-du-profil-danalyse-protocolaire-ssl}

Le profil d'analyse protocolaire lie le moteur proxy SSL à la CA de signature et aux profils de filtrage.

5.1. **Association des profils et de la CA.** Accéder à **Profils d'inspection > Profils d'analyse protocolaire > SSL** (dans le profil d'inspection cible, ex. `IPS_01`) et configurer les paramètres suivants :

- **Autorité de certification (CA) :** Sélectionner la CA de signature dédiée au proxy (ex. `CA-CUB-PROXY-SSL`).
- **Profil de filtrage SSL :** Associer le profil créé à l'étape 4 (`CUB_SSL_Filter`).
- **Profil de filtrage URL :** Associer le profil de filtrage URL actif de l'infrastructure CUB.

5.2. **Durcissement de la validation des certificats.** Dans le même menu, activer les vérifications suivantes pour les certificats présentés par les serveurs distants :

- **Certificat expiré :** Bloquer.
- **Autorité de certification inconnue / auto-signée :** Bloquer.
- **Vérification de révocation (CRL / OCSP) :** Activer si le pare-feu dispose d'un accès direct aux points de distribution CRL/OCSP.

> [!tip] Optimisation des performances
> Conserver la mise en cache des certificats générés activée sur le pare-feu afin de réduire la charge CPU lors des connexions répétées vers les mêmes domaines.

---

## 6. Création et application des règles de filtrage pare-feu (HTTPS) {#6-creation-et-application-des-regles-de-filtrage-pare-feu-https}

Pour que le trafic HTTPS soit intercepté par le moteur proxy, la règle de filtrage doit explicitement invoquer le profil d'inspection SSL.

6.1. **Création de la règle de filtrage.** Accéder à **Politique de sécurité > Filtrage et NAT** et ajouter la règle suivante dans la politique active :

| Statut | Action | Source | Destination | Port Dest. | Inspection | Profil d'inspection |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| :lucide-check: Activé | **Passer** | `Network_LAN_Users` | `Internet` | `https` (`TCP/443`) | **Proxy SSL** | `IPS_01` |

6.2. **Activation de la politique.** Cliquer sur **Activer la politique** pour appliquer la configuration en production.

> [!info] Journalisation
> Vérifier que le niveau de log de la règle est défini sur **Log** afin de tracer les connexions déchiffrées, contournées ou bloquées dans les journaux Web/SSL.

---

## 7. Validation et tests de fonctionnement

Les tests doivent être exécutés depuis un poste client du réseau `Network_LAN_Users` afin de valider à la fois le déchiffrement et les exceptions RGPD.

7.1. **Vérification d'un flux déchiffré.** Exécuter la commande suivante pour inspecter l'émetteur du certificat présenté pour un site standard :

```bash
openssl s_client -connect www.example.com:443 -servername www.example.com </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject
```

- `openssl s_client` : Ouvre une connexion TLS brute vers un serveur distant pour inspecter la poignée de main (*handshake*).
- `-connect <hôte:port>` : Spécifie l'adresse et le port TCP (`443`) à contacter.
- `-servername <domaine>` : Envoie l'extension **SNI** (*Server Name Indication*), indispensable pour que le proxy SSL identifie le domaine cible.
- `</dev/null 2>/dev/null` : Ferme immédiatement l'entrée standard pour éviter que la commande ne reste bloquée et masque les erreurs non critiques.
- `openssl x509 -noout -issuer -subject` : Extrait uniquement l'émetteur (`issuer`) et le sujet (`subject`) du certificat reçu.

> [!success] Résultat attendu (Flux déchiffré)
> Le champ `issuer` doit afficher le nom de l'autorité de signature interne (`CA-CUB-PROXY-SSL`).

7.2. **Vérification d'un flux sensible (Exception RGPD).** Répéter la commande vers un domaine bancaire ou gouvernemental :

```bash
openssl s_client -connect www.impots.gouv.fr:443 -servername www.impots.gouv.fr </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject
```

> [!success] Résultat attendu (Flux non déchiffré)
> Le champ `issuer` doit afficher l'autorité de certification publique d'origine (ex. `Certigna`, `DigiCert`) et **non** la CA interne CUB.
