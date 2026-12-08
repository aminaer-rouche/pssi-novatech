# PSSI – NovaTech Services

Rédaction d'une **Politique de Sécurité des Systèmes d'Information (PSSI)** pour une PME fictive, accompagnée de deux politiques thématiques :

- une **politique de gestion des accès** ;
- une **politique de sauvegarde et de restauration**.

> ⚠️ L'entreprise *NovaTech Services* est **fictive**. Ce projet est réalisé dans un cadre de formation / portfolio. Les documents peuvent servir de base de travail mais doivent être adaptés à toute organisation réelle.

---

## 🎯 Objectifs du projet

- Définir un cadre de sécurité cohérent pour une PME d'environ 60 salariés.
- Traduire les grands principes (confidentialité, intégrité, disponibilité, traçabilité) en règles concrètes et vérifiables.
- S'appuyer sur des référentiels reconnus : **ISO/IEC 27001 et 27002 (2022)**, **guide d'hygiène informatique de l'ANSSI**, **RGPD**.
- Produire des documents directement exploitables : rôles, procédures, matrices de droits, plan de sauvegarde, indicateurs.

## 🏢 Contexte de l'entreprise fictive

| Élément | Description |
|---|---|
| Raison sociale | NovaTech Services (SAS) |
| Activité | Prestations de services numériques et maintenance informatique pour des clients professionnels |
| Effectif | ~60 salariés sur 2 sites (siège à Lyon, agence à Grenoble) |
| Infrastructure | Active Directory (Windows Server), serveur de fichiers, ERP/CRM, messagerie Microsoft 365, pare-feu, VPN, Wi-Fi invité séparé |
| Données sensibles | Données clients et contrats, données RH et paie, données de facturation, identifiants d'accès aux systèmes clients |

## 📁 Structure du dépôt

```
.
├── README.md
├── 01-PSSI.md                          # Politique générale de sécurité du SI
├── 02-politique-gestion-acces.md       # Identification, authentification, habilitations
├── 03-politique-sauvegarde.md          # Sauvegarde, restauration, PCA/PRA
└── annexes/
    ├── A1-matrice-habilitations.md     # Matrice rôles / ressources / droits
    ├── A2-formulaire-demande-acces.md  # Modèle de demande d'accès
    ├── A3-plan-sauvegarde.md           # Planification détaillée des sauvegardes
    ├── A4-fiche-test-restauration.md   # Modèle de procès-verbal de test
    └── A5-glossaire.md
```

## 🧭 Démarche suivie

1. **Analyse du contexte** : activités, actifs essentiels, parties prenantes, contraintes légales.
2. **Identification des besoins de sécurité** (DICT) pour chaque actif essentiel.
3. **Analyse des risques simplifiée** (inspirée d'EBIOS Risk Manager) : sources de risque, scénarios, gravité × vraisemblance.
4. **Rédaction de la PSSI** : principes, organisation, règles par domaine.
5. **Déclinaison opérationnelle** : politique d'accès et politique de sauvegarde, avec procédures et annexes.
6. **Définition d'indicateurs** pour piloter et améliorer la sécurité dans le temps.

## 🛠️ Compétences mobilisées

- Gouvernance de la sécurité et rédaction de politiques
- Analyse de risques et classification de l'information
- Gestion des identités et des accès (IAM), principe du moindre privilège, MFA
- Stratégie de sauvegarde (règle 3-2-1-1-0), RPO / RTO, PCA / PRA
- Conformité : RGPD, ISO 27001/27002, recommandations ANSSI

## 📚 Références

- ISO/IEC 27001:2022 – Systèmes de management de la sécurité de l'information
- ISO/IEC 27002:2022 – Mesures de sécurité de l'information
- ANSSI – Guide d'hygiène informatique (42 mesures)
- ANSSI – Recommandations relatives à l'authentification multifacteur et aux mots de passe
- Règlement (UE) 2016/679 (RGPD)
- CNIL – Guide de la sécurité des données personnelles

## 👤 Auteur

Amina ER-ROUCHE – projet réalisé dans le cadre de ma formation.
