# Le coût d'un ticket : l'agentic factory face à l'agentic container

## En bref

- Ta question : combien coûte une chose faite en full LLM, avec Opus, dans l'agentic factory, et combien on économise en la productisant dans l'agentic container ?
- Un ticket coûte 0,90 $ chez Gorgias, environ 0,14 $ dans l'agentic container, et 18 $ en médiane dans l'agentic factory, au prix public des modèles.
- Le seul geste comparable mesuré aujourd'hui est le tri d'un message : environ 2 $ au SUPERVISOR, et rien au container quand une règle le range.
- Deux fuites ressortent de la semaine : les compactions de contexte (11,5 % du coût) et 17 101 $ de travail hors de tout ticket.
- Le coût de chaque ticket peut se suivre automatiquement : les données existent, il manque quatre pièces.
- Ce document te pose 5 décisions. Chacune porte ses options et ma recommandation.

## Les deux noms

| Nom | Ce que c'est | Son moteur |
|---|---|---|
| Agentic factory | Ce qui tourne aujourd'hui : le SUPERVISOR, les superagents, les orchestrateurs, les opérateurs et les moteurs de l'usine | Beaucoup de LLM, sous Opus 5.5 |

**Le produit, c'est les deux**, avec le superviseur donné au client et toutes les surfaces où l'humain décide. Chaque ticket se refacture : tu vises 85 % de marge sur l'agentic container et environ 50 % sur l'agentic factory.
| Agentic container | Les containers des domaines, proches de Gorgias : un moteur versionné, des instances par organisation, des règles, des intentions, des flows | Beaucoup de déterminisme, et Sonnet pour le reste |

## Le coût d'un ticket, de chaque côté

| | Coût par ticket | Comment il est mesuré |
|---|---|---|
| Gorgias (le support de PXP) | 0,90 $ par interaction automatisée | La facture de PXP : 4 428 $ par an pour 4 920 interactions |
| Agentic container (le support de PXP, sous Sonnet) | Environ 0,14 $ | Le rejeu de la preuve Gorgias : 0,085 $ par cas, 1,64 cas par ticket |
| Agentic factory (un ticket confié par le SUPERVISOR à une voie, sous Opus) | 18 $ en médiane ; 50 $ pour le quart le plus cher ; 133 $ pour le dixième le plus cher | Ma mesure de la semaine du 30/11 au 06/12 sur mac.home, sur 420 tickets |

**Ces coûts sont au prix public des modèles.** Aujourd'hui, l'agentic factory tourne sur nos abonnements (24 comptes, au plus 2 700 € par mois) et coûte donc beaucoup moins en trésorerie. Mais seul le prix public compare la factory, le container et Gorgias.

**Les tickets ne sont pas de même nature.** Un ticket de la factory est souvent un développement ou une étude. Un ticket de support est une réponse à un client.

## La semaine du 30/11 au 06/12, sur mac.home

| Ce qui est mesuré | Valeur |
|---|---|
| Le coût de la semaine, tous canaux | 94 580 $ (398 canaux actifs) |
| Les tickets de la semaine | 604, dont 420 rattachés à leur travail sur ce poste |
| Le coût médian d'un ticket | 18,06 $ |
| Le coût médian d'un ticket fermé | 9,34 $ |
| La part du SUPERVISOR par ticket | 3,89 $ |
| Le travail hors de tout ticket ouvert | 17 101 $ |

Le coût, par origine du tour d'agent :

| Origine | Part | Coût par tour |
|---|---|---|
| Un message humain ou relayé | 44,4 % | 4,43 $ |
| L'agent qui continue seul | 38,7 % | 9,73 $ |
| Une compaction du contexte | 11,5 % | 12,06 $ |
| Une relance de guardrail | 2,5 % | 8,04 $ |
| COGS (une reprise, un message système) | 2,2 % | 10,92 $ |
| Un réveil | 0,7 % | 2,00 $ |
| Un battement d'orchestrateur | 0,1 % | 7,71 $ |

Ce que la semaine montre :
- **Les compactions coûtent cher** : 12 $ chacune. Un ticket court, dans un contexte court, n'en a pas.
- **Le travail hors ticket est grand** : 17 101 $ ne tombent dans aucun ticket, donc dans aucun coût rattachable.
- **La mesure est partielle** : un seul poste, et les voies Codex ne sont pas comptées.

## Le coût de chaque pièce, d'un côté et de l'autre

| Pièce | Agentic factory | Agentic container | L'économie |
|---|---|---|---|
| Le tri d'un message | Environ 2 $ par décision du SUPERVISOR | 0 $ quand une règle le range | Environ 2 $ par message ; environ 340 $ par semaine pour les seules décisions « bruit » |
| La réponse à un client | La factory ne fait pas de support | 0,14 $ ; 0,90 $ chez Gorgias | 84 % de marge au prix de Gorgias |
| Un ticket confié à une voie | 18 $ en médiane | À mesurer quand une famille de tickets passe en workflow | À mesurer |
| Un guardrail | 8,04 $ par relance qu'il provoque | 0 $ pour une règle | Environ 8 $ par relance évitée |
| La compaction du contexte | 12,06 $ chacune | Aucune : un cas tient dans un contexte court | 10 878 $ par semaine sur ce poste |
| Un battement d'orchestrateur | 7,71 $ | 0 $ quand un workflow finit sans geste nouveau | À mesurer |
| Une réponse type | Le modèle écrit chaque réponse | 0 $ par un flow | Le coût d'un tour par réponse |

## Ce qui existe et ce qui manque pour suivre chaque ticket

Ce qui existe déjà :
- l'usage de chaque canal et de chaque tour, sur toute la flotte ;
- le coût de chaque geste du SUPERVISOR ;
- le coût en dollars de chaque exécution d'agent, rendu par Claude Code et gardé par COGS ;
- la liste des tickets du SUPERVISOR, avec leur porteur, leur ouverture et leur fermeture.

Ce qui manque :
1. **Le ticket n'est pas posé sur l'exécution.** Ma mesure rattache donc le travail par l'heure, et partage un tour entre les tickets ouverts du même canal.
2. **Aucune route ne rend le coût d'un canal sur une période**, alors que COGS a la donnée.
3. **Les voies Codex ne sont pas comptées.**
4. **La mesure ne tourne sur aucune cadence** : je l'ai lancée une fois.

## Les décisions

**C1. Le ticket est-il posé sur chaque exécution d'agent ?**
- Option A : on garde le rattachement par l'heure.
- Option B : quand le SUPERVISOR confie un travail, COGS enregistre le ticket sur l'exécution.
- **Je recommande B.** Le coût d'un ticket devient la somme exacte de ses exécutions.

**C2. Une route de lecture des coûts dans COGS ?**
- **Je recommande oui** : le coût par exécution et par canal, sur une période.

**C3. Un relevé automatique chaque lundi ?**
- **Je recommande oui**, sur toute la flotte, voies Codex comprises, versé dans la trace de chaque ticket.

**C4. Le coût sur la carte de chaque ticket fermé ?**
- **Je recommande oui**, à côté de sa preuve.

**C5. Quelle base pour comparer les coûts ?**
- Option A : le coût réel des abonnements.
- Option B : le prix public des modèles, avec le coût réel écrit à côté.
- **Je recommande B.** C'est la seule base qui compare la factory, le container et Gorgias.

Le script de mesure et le détail ticket par ticket sont sur la forge, dans l'initiative « Les containers par organisation ».
