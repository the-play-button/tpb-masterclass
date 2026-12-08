# Suivre le coût de chaque ticket

**Ce que tu sauras faire.** Lire le coût d'une semaine de la factory par origine de tour. Nommer les deux fuites. Dire ce qui manque pour connaître le coût exact de chaque ticket.

**Pourquoi chez un client.** Une marge qui ne se mesure pas se perd sans bruit. Chez un client, tu dois pouvoir dire, ticket par ticket, ce qu'il a coûté et pourquoi. Le FDE qui sait lire ces coûts trouve la fuite avant qu'elle mange la marge.

Une marge ne se tient que si elle se mesure, ticket par ticket. Voici ce qui se mesure déjà, ce qui fuit, et ce qui manque.

## Ce que montre une semaine de la factory

Sur une semaine de mesure de décembre 2026, sur un seul poste :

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

Les données existent : l'usage de chaque tour, le coût de chaque exécution d'agent, la liste des tickets. Il manque quatre pièces :

1. **poser le ticket sur chaque exécution d'agent**, pour que son coût soit la somme exacte de ses exécutions ;
2. **une route de lecture des coûts dans COGS**, par exécution et par canal, sur une période ;
3. **un relevé automatique chaque lundi**, sur toute la flotte, voies Codex comprises ;
4. **le coût sur la carte de chaque ticket fermé**, à côté de sa preuve.

## Exemple : un ticket qui coûte trop

Un ticket de la factory a coûté 64 $, quand la médiane est de 18 $. Tu lis ses tours : deux compactions (24 $), trois relances de guardrail (24 $), et le travail lui-même. La moitié du coût vient de deux fuites, pas du travail. Le ticket était trop long pour un seul contexte : découpé en deux, il n'aurait eu aucune compaction.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le ticket posé sur chaque exécution d'agent | Le coût d'un ticket estimé par sa durée | La somme exacte des exécutions ne se discute pas avec le client. Le coût : chaque exécution doit porter son ticket, sans oubli. |
| Un relevé automatique chaque lundi, sur toute la flotte | Un relevé à la main, quand on y pense | Une fuite se voit dans la semaine, sur toutes les machines. Le coût : un relevé de plus à tenir. |
| Le coût sur la carte de chaque ticket fermé | Le coût dans un rapport à part | La personne qui ferme le ticket voit son coût à côté de sa preuve. Le coût : une carte un peu plus chargée. |

## Exercice

Une semaine montre 15 % du coût en compactions et 25 % hors de tout ticket. Dis ce que chaque chiffre veut dire, et ce que tu changes en premier.

## À retenir

- Un tour coûte selon son origine ; les compactions et le travail hors ticket sont les deux fuites.
- Chaque geste qui passe au container a un coût qui tombe, souvent à zéro.
- Le coût exact d'un ticket demande que le ticket soit posé sur chaque exécution.

Source : [l'étude « Le coût d'un ticket »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md).
