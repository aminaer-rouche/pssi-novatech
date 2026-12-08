# Annexe A1 – Matrice des habilitations

Légende : **L** = lecture, **E** = lecture/écriture, **A** = administration, **—** = aucun accès.

## Profils métiers et ressources

| Ressource | Direction | Commercial | Technicien | Comptabilité | RH | DSI (compte standard) | DSI (compte admin) | Prestataire |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Messagerie M365 | E | E | E | E | E | E | — | — |
| Partage « Commun » | E | E | E | E | E | E | A | — |
| Partage « Commercial » | L | E | L | — | — | — | A | — |
| Partage « Technique » | L | — | E | — | — | E | A | L (périmètre mission) |
| Partage « Comptabilité » | L | — | — | E | — | — | A | — |
| Partage « RH » (Secret) | L | — | — | — | E | — | A* | — |
| CRM | L | E | L | L | — | — | A | — |
| ERP – facturation | L | L | — | E | — | — | A | — |
| ERP – paie (Secret) | L | — | — | — | E | — | A* | — |
| Coffre-fort – identifiants clients (Secret) | — | — | E (son équipe) | — | — | E | A | — |
| VPN | E | E | E | E | E | E | E | E (temporaire) |
| Console de sauvegarde | — | — | — | — | — | — | A (2 personnes) | — |
| Équipements réseau | — | — | — | — | — | — | A | — |

\* Accès technique uniquement, sans consultation du contenu métier, journalisé et revu chaque trimestre.

## Groupes Active Directory associés

| Groupe | Profil |
|---|---|
| `GG_Direction` | Direction |
| `GG_Commercial` | Commercial |
| `GG_Technique` | Technicien |
| `GG_Compta` | Comptabilité |
| `GG_RH` | RH |
| `GG_DSI` | DSI (compte standard) |
| `GG_Admins_T0` / `GG_Admins_T1` | Administration du domaine / des serveurs |
| `GG_Presta_<nom>` | Prestataire (avec expiration) |

Les groupes globaux (`GG_`) sont imbriqués dans des groupes de domaine local (`DL_`) qui portent les permissions NTFS (méthode AGDLP).
