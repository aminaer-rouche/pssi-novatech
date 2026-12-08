# Politique de Sécurité des Systèmes d'Information (PSSI)

**NovaTech Services** — Version 1.0

| Rôle | Nom | Date |
|---|---|---|
| Rédaction | RSSI | 02/12/2026 |
| Validation | Direction générale | — |
| Classification | Interne | |
| Révision | Annuelle ou après tout changement majeur | |

---

## 1. Objet et portée

### 1.1 Objet
La présente PSSI définit les objectifs, l'organisation et les règles de sécurité applicables au système d'information (SI) de NovaTech Services. Elle exprime l'engagement de la direction à protéger les informations de l'entreprise, de ses clients et de ses salariés.

### 1.2 Périmètre
La PSSI s'applique :
- à l'ensemble des **sites** (siège de Lyon, agence de Grenoble) et au **télétravail** ;
- à tous les **actifs** du SI : postes de travail, serveurs, équipements réseau, terminaux mobiles, applications, services cloud (Microsoft 365, ERP/CRM hébergé) et données ;
- à toutes les **personnes** accédant au SI : salariés, stagiaires, alternants, intérimaires, prestataires et partenaires.

### 1.3 Documents associés
- Politique de gestion des accès (`02-politique-gestion-acces.md`)
- Politique de sauvegarde et de restauration (`03-politique-sauvegarde.md`)
- Charte informatique (à signer par chaque utilisateur)
- Procédure de gestion des incidents de sécurité

---

## 2. Enjeux et objectifs de sécurité

### 2.1 Enjeux
NovaTech Services intervient sur les systèmes de ses clients et détient des informations confidentielles (contrats, identifiants, données personnelles). Une atteinte à la sécurité pourrait entraîner :
- un arrêt de l'activité et des pertes financières ;
- une atteinte à l'image et une perte de confiance des clients ;
- des sanctions légales (RGPD, obligations contractuelles).

### 2.2 Critères de sécurité (DICT)

| Critère | Définition | Objectif |
|---|---|---|
| **D**isponibilité | L'information est accessible quand on en a besoin | Services critiques disponibles aux heures ouvrées ; reprise selon les RTO définis |
| **I**ntégrité | L'information est exacte et complète | Aucune modification non autorisée ou non tracée |
| **C**onfidentialité | L'information n'est accessible qu'aux personnes autorisées | Accès selon le besoin d'en connaître |
| **T**raçabilité | Les actions sont enregistrées et imputables | Journalisation des accès et opérations sensibles |

### 2.3 Objectifs stratégiques
1. Protéger les données clients et les données personnelles.
2. Garantir la continuité des services essentiels.
3. Maîtriser les accès au SI.
4. Sensibiliser l'ensemble du personnel.
5. Respecter les obligations légales, réglementaires et contractuelles.
6. Améliorer continuellement le niveau de sécurité.

---

## 3. Analyse des besoins et des risques

### 3.1 Actifs essentiels et besoins de sécurité
Échelle : 1 = faible, 2 = moyen, 3 = fort, 4 = critique.

| Actif essentiel | D | I | C | T |
|---|:-:|:-:|:-:|:-:|
| Données clients et contrats | 3 | 4 | 4 | 3 |
| Identifiants d'accès aux SI clients | 3 | 4 | 4 | 4 |
| Données RH et paie | 2 | 4 | 4 | 3 |
| Comptabilité / facturation (ERP) | 3 | 4 | 3 | 3 |
| Messagerie et collaboration (M365) | 4 | 3 | 3 | 2 |
| Annuaire Active Directory | 4 | 4 | 3 | 4 |

### 3.2 Principaux scénarios de risque

| # | Scénario | Gravité | Vraisemblance | Niveau |
|---|---|:-:|:-:|:-:|
| R1 | Rançongiciel chiffrant serveurs et sauvegardes en ligne | 4 | 3 | **Critique** |
| R2 | Hameçonnage menant au vol d'identifiants M365 | 3 | 4 | **Critique** |
| R3 | Compromission d'un compte administrateur | 4 | 2 | Élevé |
| R4 | Fuite de données par un ancien salarié dont le compte est resté actif | 3 | 2 | Élevé |
| R5 | Perte ou vol d'un ordinateur portable non chiffré | 3 | 3 | Élevé |
| R6 | Panne matérielle du serveur de fichiers | 3 | 2 | Moyen |
| R7 | Sinistre physique (incendie, dégât des eaux) sur le siège | 4 | 1 | Moyen |
| R8 | Erreur de manipulation (suppression de fichiers) | 2 | 4 | Moyen |

Les politiques d'accès (R2, R3, R4) et de sauvegarde (R1, R6, R7, R8) traitent en priorité ces risques.

---

## 4. Organisation de la sécurité

### 4.1 Rôles et responsabilités

| Acteur | Responsabilités |
|---|---|
| **Direction générale** | Valide la PSSI, alloue les moyens, accepte les risques résiduels |
| **RSSI** | Pilote la sécurité, rédige et met à jour les politiques, suit les indicateurs, coordonne la gestion des incidents |
| **DPO** (externalisé) | Veille à la conformité RGPD, tient le registre des traitements |
| **Service informatique (DSI)** | Met en œuvre les mesures techniques, administre le SI, réalise les sauvegardes |
| **Responsables de service** | Valident les demandes d'accès de leur équipe, participent à la revue des droits |
| **Service RH** | Informe la DSI des arrivées, mobilités et départs ; intègre la charte au contrat |
| **Utilisateurs** | Respectent la charte informatique, signalent tout incident |
| **Prestataires** | Respectent les clauses de sécurité de leur contrat |

### 4.2 Comité sécurité
Un comité réunissant la direction, le RSSI, la DSI et le DPO se tient **chaque trimestre** pour suivre les indicateurs, les incidents et l'avancement du plan d'action.

---

## 5. Règles de sécurité

### 5.1 Classification de l'information

| Niveau | Exemples | Règles principales |
|---|---|---|
| **Public** | Plaquette commerciale, site web | Aucune restriction |
| **Interne** | Procédures, organigramme | Diffusion limitée au personnel |
| **Confidentiel** | Contrats, devis, données clients | Accès restreint au besoin d'en connaître, chiffrement lors des échanges externes |
| **Secret** | Données RH/paie, identifiants clients, clés de chiffrement | Accès nominatif, chiffrement obligatoire, traçabilité renforcée |

### 5.2 Ressources humaines
- Signature de la charte informatique et d'une clause de confidentialité à l'embauche.
- Sensibilisation obligatoire à l'arrivée puis annuellement ; campagnes d'hameçonnage simulé deux fois par an.
- Procédure de départ : désactivation des accès le dernier jour au plus tard, restitution du matériel.

### 5.3 Gestion des accès
Voir la **politique de gestion des accès**. Principes clés : comptes nominatifs, moindre privilège, MFA, séparation des comptes d'administration, revue périodique des droits.

### 5.4 Sécurité physique
- Salle serveur fermée à clé, accès par badge réservé à la DSI, journal d'accès.
- Onduleur et climatisation pour la salle serveur.
- Verrouillage automatique des postes après 10 minutes d'inactivité.

### 5.5 Sécurité des postes et des terminaux
- Antivirus/EDR géré centralement sur tous les postes et serveurs.
- Chiffrement des disques (BitLocker) sur tous les ordinateurs portables.
- Pas de droits d'administrateur local pour les utilisateurs.
- Mises à jour de sécurité appliquées sous 15 jours (sous 72 h pour les vulnérabilités critiques exploitées).
- Ports USB : supports amovibles analysés automatiquement ; usage restreint pour les postes manipulant des données « Secret ».

### 5.6 Sécurité des réseaux
- Segmentation en VLAN : utilisateurs, serveurs, administration, Wi-Fi invité, équipements IoT/imprimantes.
- Pare-feu avec politique « tout ce qui n'est pas autorisé est interdit » et revue semestrielle des règles.
- Accès distant uniquement via VPN avec MFA.
- Wi-Fi interne en WPA3-Entreprise (ou WPA2-Entreprise), Wi-Fi invité isolé du réseau interne.

### 5.7 Exploitation
- Inventaire à jour du matériel et des logiciels.
- Journalisation centralisée (authentifications, accès aux données sensibles, actions d'administration) conservée 1 an.
- Gestion des changements : toute modification d'infrastructure est documentée et validée.

### 5.8 Sauvegarde et continuité
Voir la **politique de sauvegarde et de restauration**. Principes clés : règle 3-2-1-1-0, copie hors ligne/immuable, tests de restauration réguliers, RPO/RTO définis par service.

### 5.9 Gestion des incidents
1. **Signalement** immédiat par l'utilisateur au support (téléphone ou adresse dédiée).
2. **Qualification** par la DSI et le RSSI (gravité, périmètre).
3. **Confinement** (isolement du poste, désactivation de compte…).
4. **Éradication et restauration**.
5. **Notification** : CNIL sous 72 h en cas de violation de données personnelles présentant un risque ; information des clients concernés selon les contrats.
6. **Retour d'expérience** et mise à jour des mesures.

### 5.10 Relations avec les tiers
- Clauses de sécurité et de confidentialité dans les contrats prestataires.
- Accès des prestataires nominatif, limité dans le temps et tracé.
- Vérification de la conformité RGPD des sous-traitants (art. 28).

### 5.11 Conformité
- Tenue du registre des traitements (RGPD).
- Respect des durées de conservation légales.
- Audit interne annuel de l'application de la PSSI.

---

## 6. Sanctions
Le non-respect de la PSSI et de la charte informatique peut entraîner des sanctions disciplinaires conformément au règlement intérieur, sans préjudice d'éventuelles poursuites.

## 7. Pilotage et amélioration continue

| Indicateur | Cible |
|---|---|
| Taux de postes à jour des correctifs critiques | ≥ 95 % |
| Taux d'utilisateurs sensibilisés dans l'année | 100 % |
| Taux de clic lors des campagnes d'hameçonnage simulé | < 10 % |
| Comptes de partants désactivés le jour du départ | 100 % |
| Tests de restauration réussis | 100 % des tests planifiés |
| Délai moyen de traitement d'un incident de sécurité | < 48 h |

La PSSI est revue **chaque année** selon le cycle PDCA (planifier, réaliser, vérifier, améliorer), ainsi qu'après tout incident majeur ou changement significatif du SI.
