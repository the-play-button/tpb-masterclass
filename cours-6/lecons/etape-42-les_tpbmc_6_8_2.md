# Suivre le coût de chaque ticket

Une marge ne se tient que si elle se mesure, ticket par ticket. Voici ce qui se mesure déjà, ce qui fuit, et ce qui manque.

## Ce que montre une semaine de la factory

Sur la semaine du 30 novembre au 6 décembre 2026, sur un seul poste :

- le coût de la semaine, tous canaux : 94 580 $ au prix public ;
- 604 tickets, dont 420 rattachés à leur travail ;
- le coût médian d'un ticket : 18,06 $ ; d'un ticket fermé : 9,34 $.

Le coût d'un tour d'agent dépend de ce qui l'a lancé :

| Origine du tour | Part du coût | Coût par tour |
|---|---|---|
| Un message humain ou relayé | 44,4 % | 4,43 $ |
| L'agent qui continue seul | 38,7 % | 9,73 $ |
| Une compaction du contexte | 11,5 % | 12,06 $ |
| Une relance de guardrail | 2,5 % | 8,04 $ |

## Les deux fuites

- **Les compactions** coûtent 12 $ chacune, soit 11,5 % du coût. Un cas du container tient dans un contexte court : il n'en a aucune.
- **Le travail hors de tout ticket** : 17 101 $ dans la semaine ne tombent dans aucun ticket. Ce coût ne se refacture à personne.

## Le coût d'une pièce, d'un côté et de l'autre

| Pièce | Agentic factory | Agentic container |
|---|---|---|
| Le tri d'un message | Environ 2 $ par décision du SUPERVISOR | 0 $ quand une règle le range |
| Un guardrail | 8,04 $ par relance qu'il provoque | 0 $ pour une règle |
| Une réponse type | Le modèle écrit chaque réponse | 0 $ par un flow |

Chaque geste qui passe de la factory au container est donc une économie mesurable. Les seules décisions « bruit » du SUPERVISOR coûtent environ 340 $ par semaine ; des règles du tri les ramènent à zéro.

## Ce qui manque pour suivre chaque ticket

Les données existent : l'usage de chaque tour, le coût de chaque exécution d'agent, la liste des tickets. Il manque quatre pièces, et je recommande chacune (décisions C1 à C4) :

1. **poser le ticket sur chaque exécution d'agent**, pour que son coût soit la somme exacte de ses exécutions ;
2. **une route de lecture des coûts dans COGS**, par exécution et par canal, sur une période ;
3. **un relevé automatique chaque lundi**, sur toute la flotte, voies Codex comprises ;
4. **le coût sur la carte de chaque ticket fermé**, à côté de sa preuve.

## À retenir

- Un tour coûte selon son origine ; les compactions et le travail hors ticket sont les deux fuites.
- Chaque geste qui passe au container a un coût qui tombe, souvent à zéro.
- Le coût exact d'un ticket demande que le ticket soit posé sur chaque exécution.

Source : [l'étude « Le coût d'un ticket »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md).
