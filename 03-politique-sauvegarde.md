# Politique de sauvegarde et de restauration

**NovaTech Services** — Version 1.0 — Document rattaché à la PSSI

---

## 1. Objectif
Garantir que les données et systèmes de NovaTech Services peuvent être **restaurés** dans des délais compatibles avec l'activité, après une erreur, une panne, une cyberattaque (rançongiciel) ou un sinistre.

> Une sauvegarde n'a de valeur que si sa restauration a été testée.

## 2. Périmètre
- Serveurs (contrôleurs de domaine, serveur de fichiers, serveur applicatif ERP).
- Bases de données.
- Données Microsoft 365 (messagerie, OneDrive, SharePoint, Teams) : Microsoft assure la disponibilité du service mais pas une sauvegarde au sens de cette politique, d'où une solution tierce dédiée.
- Configurations des équipements réseau (pare-feu, commutateurs, bornes Wi-Fi).
- **Hors périmètre** : les postes de travail ne sont pas sauvegardés directement ; les utilisateurs doivent stocker leurs fichiers sur OneDrive ou les partages réseau (redirection des dossiers « Documents » et « Bureau »).

## 3. Définitions
- **RPO** (*Recovery Point Objective*) : perte de données maximale admissible, exprimée en durée.
- **RTO** (*Recovery Time Objective*) : durée maximale admissible d'interruption avant le rétablissement du service.
- **Sauvegarde complète** : copie de l'intégralité des données.
- **Sauvegarde incrémentale** : copie des données modifiées depuis la dernière sauvegarde, quelle qu'elle soit.
- **Sauvegarde immuable** : sauvegarde qui ne peut être ni modifiée ni supprimée pendant sa durée de rétention.

## 4. Stratégie : règle 3-2-1-1-0

| Règle | Mise en œuvre chez NovaTech |
|---|---|
| **3** copies des données | Production + sauvegarde locale + copie externalisée |
| **2** supports différents | Stockage NAS dédié + stockage objet cloud |
| **1** copie hors site | Réplication vers un stockage cloud hébergé en France / UE |
| **1** copie hors ligne ou immuable | Stockage cloud avec verrouillage d'objets (immutabilité 30 jours) + disque externe mensuel conservé au coffre de l'agence de Grenoble |
| **0** erreur | Vérification automatique de chaque sauvegarde et tests de restauration réguliers |

## 5. Objectifs par service

| Service / données | Criticité | RPO | RTO |
|---|---|:-:|:-:|
| Active Directory | Critique | 24 h | 4 h |
| ERP / facturation (base de données) | Critique | 1 h | 8 h |
| Serveur de fichiers | Élevée | 4 h | 8 h |
| Messagerie et collaboration (M365) | Élevée | 24 h | 24 h |
| Coffre-fort de mots de passe | Critique | 24 h | 4 h |
| Configurations réseau | Moyenne | À chaque modification | 24 h |
| Intranet / outils internes | Faible | 24 h | 72 h |

## 6. Planification et rétention
Le détail figure en **annexe A3**. Synthèse :

| Type | Fréquence | Rétention |
|---|---|---|
| Incrémentale | Toutes les 4 h (fichiers), toutes les heures (journaux de base de données) | 14 jours |
| Complète quotidienne | Chaque nuit à 22 h | 30 jours |
| Complète hebdomadaire | Vendredi soir | 3 mois |
| Complète mensuelle | Dernier jour ouvré du mois | 12 mois |
| Annuelle (archive) | 31 décembre | Selon obligations légales (jusqu'à 10 ans pour les pièces comptables) |

Les données personnelles ne sont pas conservées au-delà des durées prévues par le registre des traitements ; la purge des sauvegardes expirées est automatique.

## 7. Sécurité des sauvegardes
- **Chiffrement** AES-256 des sauvegardes au repos et en transit ; clés stockées dans le coffre-fort de mots de passe, avec une copie papier sous enveloppe scellée au coffre.
- **Isolation** : le serveur de sauvegarde n'est pas membre du domaine Active Directory et dispose de comptes propres avec MFA, afin qu'une compromission du domaine ne permette pas de détruire les sauvegardes.
- Le stockage de sauvegarde est placé dans un VLAN dédié, accessible uniquement depuis le serveur de sauvegarde.
- Accès à la console de sauvegarde réservé à 2 administrateurs nommés.
- Toute suppression manuelle de sauvegarde nécessite la validation du RSSI.

## 8. Supervision
- Rapport automatique quotidien envoyé à la DSI.
- Tout échec est analysé et corrigé **le jour ouvré suivant** ; deux échecs consécutifs sur un système critique déclenchent une alerte au RSSI.
- Contrôle de l'espace de stockage disponible (alerte à 80 %).

## 9. Tests de restauration

| Test | Fréquence | Périmètre |
|---|---|---|
| Restauration de fichiers | Mensuelle | Échantillon aléatoire de fichiers et dossiers |
| Restauration d'une base de données | Trimestrielle | ERP sur un environnement de test, avec contrôle de cohérence |
| Restauration complète d'un serveur | Semestrielle | Un serveur critique restauré dans un environnement isolé |
| Exercice PRA | Annuel | Scénario de rançongiciel : reconstruction à partir de la copie immuable, mesure du RTO réel |

Chaque test fait l'objet d'un procès-verbal (**annexe A4**) : date, périmètre, durée, résultat, écarts constatés et actions correctives.

## 10. Procédure de restauration
1. **Demande** : ticket au support précisant les éléments à restaurer et la date souhaitée.
2. **Validation** : le responsable des données valide la demande (le RSSI pour les données « Secret »).
3. **Restauration** de préférence dans un emplacement alternatif pour éviter d'écraser des données récentes.
4. **Vérification** par le demandeur.
5. **Clôture** du ticket.

**En cas de cyberattaque**, la restauration n'intervient qu'après :
- l'isolement et l'analyse des systèmes compromis ;
- l'identification d'un point de restauration sain, antérieur à la compromission ;
- la réinitialisation des mots de passe des comptes concernés, notamment des comptes à privilèges.

## 11. Rôles

| Acteur | Rôle |
|---|---|
| DSI | Configure, supervise et teste les sauvegardes ; réalise les restaurations |
| RSSI | Valide la politique, contrôle les tests, valide les suppressions et les restaurations sensibles |
| Responsables de service | Expriment les besoins (RPO/RTO), valident les restaurations de leurs données |
| Utilisateurs | Enregistrent leurs fichiers aux emplacements sauvegardés |

## 12. Indicateurs

| Indicateur | Cible |
|---|---|
| Taux de réussite des sauvegardes | ≥ 99 % |
| Tests de restauration réalisés / planifiés | 100 % |
| RTO mesuré lors de l'exercice PRA ≤ RTO cible | Oui |
| Délai de correction d'un échec de sauvegarde | ≤ 1 jour ouvré |
