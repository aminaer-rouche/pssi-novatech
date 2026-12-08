# Annexe A3 – Plan de sauvegarde détaillé

## Architecture

```
 [Serveurs de production]           [M365]
          │                            │
          ▼                            ▼
 [Serveur de sauvegarde] ◄──── [Solution de sauvegarde M365]
   (hors domaine, VLAN dédié)
          │
          ├──► Copie 1 : NAS local chiffré (rétention courte)
          ├──► Copie 2 : stockage objet cloud UE, immuable 30 jours
          └──► Copie 3 : disque externe mensuel, hors ligne, coffre de l'agence de Grenoble
```

## Planification

| Système | Méthode | Fréquence | Fenêtre | Rétention locale | Rétention cloud |
|---|---|---|---|---|---|
| Contrôleurs de domaine (état système) | Image | Quotidienne | 22h00 | 14 j | 30 j |
| Serveur de fichiers | Incrémentale | Toutes les 4 h (8h–20h) | — | 14 j | 30 j |
| Serveur de fichiers | Complète | Quotidienne | 22h30 | 30 j | 3 mois (hebdo) |
| Base ERP – journaux de transactions | Incrémentale | Toutes les heures | — | 7 j | 30 j |
| Base ERP | Complète | Quotidienne | 23h00 | 30 j | 12 mois (mensuelle) |
| Coffre-fort de mots de passe | Export chiffré | Quotidienne | 23h30 | 30 j | 12 mois |
| Microsoft 365 | Sauvegarde API | 3 fois par jour | — | — | 12 mois |
| Configurations réseau | Export automatique | À chaque modification + hebdomadaire | — | 12 mois | 12 mois |
| Disque hors ligne | Complète de l'ensemble | Mensuelle | Dernier vendredi | — | 12 mois (rotation de 3 disques) |

## Rotation des disques hors ligne
Trois disques (D1, D2, D3) sont utilisés en rotation : un est branché le temps de la sauvegarde mensuelle, puis débranché et transporté au coffre de l'agence ; le plus ancien revient au siège pour le cycle suivant.
