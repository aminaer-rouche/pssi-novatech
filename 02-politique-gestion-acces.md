# Politique de gestion des accès

**NovaTech Services** — Version 1.0 — Document rattaché à la PSSI

---

## 1. Objectif
Garantir que seules les personnes autorisées accèdent aux ressources du SI, avec les droits strictement nécessaires à leur mission, et que chaque accès soit traçable.

## 2. Périmètre
Tous les comptes (utilisateurs, administrateurs, services, prestataires, invités) sur l'ensemble des ressources : Active Directory, Microsoft 365, ERP/CRM, serveurs de fichiers, équipements réseau, VPN, applications métiers.

## 3. Principes fondamentaux

| Principe | Application |
|---|---|
| **Compte nominatif** | Un compte = une personne. Comptes partagés interdits (sauf exception validée par le RSSI et tracée) |
| **Moindre privilège** | Droits minimaux nécessaires à la mission |
| **Besoin d'en connaître** | Accès aux données limité à ce qui est nécessaire |
| **Séparation des tâches** | Une même personne ne peut pas demander, valider et attribuer un accès |
| **Séparation des comptes d'administration** | Les administrateurs utilisent un compte standard pour la bureautique et un compte dédié pour l'administration |
| **Gestion par rôles (RBAC)** | Les droits sont attribués à des groupes correspondant aux métiers, pas directement aux utilisateurs |

## 4. Cycle de vie des comptes

### 4.1 Arrivée
1. Le service RH crée la demande au moins **5 jours ouvrés** avant l'arrivée (formulaire en annexe A2).
2. Le responsable hiérarchique indique le **profil métier** et les accès complémentaires.
3. La DSI crée le compte et l'ajoute aux groupes correspondant au profil (annexe A1).
4. Le mot de passe initial est transmis de manière sécurisée et doit être changé à la première connexion ; l'enrôlement MFA est obligatoire.
5. L'utilisateur signe la charte informatique avant l'ouverture effective.

### 4.2 Mobilité interne
- Les droits liés à l'ancien poste sont **retirés** et ceux du nouveau poste attribués (pas de cumul).
- Le nouveau responsable valide la modification.

### 4.3 Départ
- Le RH informe la DSI dès que la date est connue.
- Le compte est **désactivé au plus tard à la fin du dernier jour** (immédiatement en cas de départ conflictuel).
- La boîte aux lettres est transférée au responsable si nécessaire, pendant 30 jours au maximum.
- Le compte est **supprimé 90 jours** après désactivation, après archivage des données utiles.
- Le matériel, les badges et les jetons MFA physiques sont restitués.

### 4.4 Comptes temporaires (stagiaires, prestataires, intérimaires)
- Date d'expiration **obligatoire** à la création, au plus égale à la fin du contrat.
- Accès limités au périmètre de la mission.
- Prestataires : accès distant uniquement via le VPN ou un bastion, avec traçabilité des sessions.

### 4.5 Comptes de service
- Inventoriés, avec un responsable désigné.
- Mot de passe long et aléatoire (≥ 30 caractères) ou comptes de service gérés (gMSA).
- Ouverture de session interactive interdite.

### 4.6 Comptes inactifs
Tout compte non utilisé depuis **60 jours** est automatiquement désactivé puis signalé au responsable.

## 5. Authentification

### 5.1 Mots de passe

| Type de compte | Longueur minimale | Autres exigences |
|---|---|---|
| Utilisateur (avec MFA) | 12 caractères | Phrase de passe encouragée, liste de mots de passe interdits |
| Administrateur | 16 caractères | MFA obligatoire |
| Compte de service | 30 caractères | Aléatoire, stocké dans le coffre-fort de mots de passe |

- Pas d'expiration périodique imposée, mais **changement obligatoire en cas de suspicion de compromission**.
- Réutilisation des 10 derniers mots de passe interdite.
- Verrouillage du compte après 5 tentatives échouées pendant 15 minutes.
- Les mots de passe ne doivent jamais être notés en clair ni transmis par courriel. Un **gestionnaire de mots de passe** validé par la DSI est fourni.

### 5.2 Authentification multifacteur (MFA)
Obligatoire pour :
- les accès distants (VPN, Microsoft 365 depuis l'extérieur) ;
- tous les comptes d'administration ;
- les applications contenant des données « Confidentiel » ou « Secret » ;
- les accès des prestataires.

Méthodes autorisées par ordre de préférence : clé de sécurité FIDO2, application d'authentification avec notification et correspondance de nombre, code TOTP. Le SMS n'est toléré qu'en solution de secours.

## 6. Comptes à privilèges
- Liste nominative des administrateurs tenue par le RSSI et revue **trimestriellement**.
- Nombre d'administrateurs du domaine réduit au strict minimum (2 personnes + 1 compte de secours sous enveloppe scellée).
- Administration depuis des postes dédiés ou un bastion, jamais depuis un poste utilisé pour la navigation web ou la messagerie.
- Modèle d'administration en niveaux (*tiering*) : les comptes d'administration du domaine ne se connectent jamais sur les postes utilisateurs.
- Toutes les actions d'administration sont journalisées.

## 7. Accès aux données et aux applications
- Partages réseau organisés par service ; droits NTFS attribués aux **groupes**, jamais aux utilisateurs individuels.
- Données « Secret » (RH, paie, identifiants clients) : groupes restreints, accès tracés, chiffrement.
- Identifiants d'accès aux SI clients stockés exclusivement dans le coffre-fort de mots de passe, avec partage par équipe.

## 8. Accès distants et nomades
- VPN avec MFA ; tunnel complet pour les postes de l'entreprise.
- Accès depuis un équipement personnel limité à la messagerie web et à l'environnement collaboratif, avec accès conditionnel.
- Déconnexion automatique des sessions VPN inactives après 30 minutes.

## 9. Revue des droits

| Périmètre | Fréquence | Responsable |
|---|---|---|
| Comptes à privilèges | Trimestrielle | RSSI |
| Droits sur données « Secret » | Semestrielle | Responsables de service + RSSI |
| Ensemble des comptes et groupes | Annuelle | DSI + responsables de service |
| Comptes prestataires | À chaque fin de mission + trimestrielle | DSI |

Chaque revue fait l'objet d'un compte rendu ; les droits injustifiés sont retirés sous 5 jours ouvrés.

## 10. Journalisation et contrôle
Sont journalisés et conservés 1 an :
- les connexions réussies et échouées ;
- les créations, modifications et suppressions de comptes et de groupes ;
- les utilisations de comptes à privilèges ;
- les accès aux dossiers « Secret ».

Des alertes sont configurées pour : ajout d'un membre dans un groupe d'administration, nombreuses tentatives échouées, connexion depuis un pays inhabituel.

## 11. Indicateurs

| Indicateur | Cible |
|---|---|
| Comptes désactivés le jour du départ | 100 % |
| Comptes utilisateurs avec MFA activé | 100 % |
| Comptes inactifs > 60 jours encore actifs | 0 |
| Revues de droits réalisées dans les délais | 100 % |
| Nombre de comptes administrateurs du domaine | ≤ 3 |
