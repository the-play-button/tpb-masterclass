# Le budget d'un ticket et les marges : 85 % sur l'agentic container, environ 50 % sur l'agentic factory

**Ce que tu sauras faire.** Dire ce qu'est un ticket et pourquoi il a un coût et un budget. Calculer le coût maximal d'un ticket pour une marge donnée. Repérer un cas qui coûte trop cher parce qu'il passe trop souvent par l'agentic factory.

**Pourquoi chez un client.** Chaque ticket se refacture au client. Un conteneur qui répond bien mais coûte trop cher fait perdre de l'argent à TPB à chaque message. Le FDE qui règle une instance regarde donc deux choses : la qualité de ses réponses et le coût de ses tickets. Un client voit aussi ce coût, quand il compare le prix de TPB à celui de Gorgias.

## Le ticket

Chez TPB, un travail se compte en **tickets** : un cas traité de bout en bout, comme un e-mail de client réglé ou une facture rapprochée. Chaque ticket a un coût, parce que chaque appel à un modèle coûte. Et chaque ticket a un budget, parce qu'il se refacture au client.

## Les marges visées

- **85 % de marge sur le travail de l'agentic container**, comme Gorgias ;
- **environ 50 % de marge sur le travail de l'agentic factory**, qui coûte beaucoup plus cher.

## Le calcul

Gorgias facture environ **0,90 $** une interaction réglée. Pour garder 85 % de marge à ce prix, un ticket d'un conteneur agentique doit coûter moins de 0,90 × 0,15 = **0,135 $**.

Les mesures d'une semaine de travail réel donnent un ordre de grandeur :
- un ticket coûte environ **0,14 $** dans l'agentic container (le conteneur support de PXP, sous Sonnet) ;
- il coûte **18 $** en médiane dans l'agentic factory, au prix public des modèles.

L'écart est de plus de cent fois. C'est pour ça qu'un cas qui se répète doit quitter l'agentic factory et devenir une séquence du moteur de son domaine.

## Exemple : un cas qui passe trop souvent la main

Un conteneur du support règle 900 tickets dans le mois, à 0,14 $ chacun : 126 $. Il passe la main au superviseur pour 100 autres tickets, toujours le même cas (un retour de produit abîmé), à 18 $ chacun : 1 800 $. Ce seul cas coûte quinze fois tout le reste. Une séquence pour ce cas dans le moteur ramènerait ces 100 tickets à environ 14 $.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Deux marges : 85 % sur le container, environ 50 % sur la factory | Une seule marge sur tout | Le travail de la factory coûte cent fois plus : à 85 %, son prix ferait fuir le client. Le coût : deux prix à expliquer. |
| Un prix ancré sur celui de Gorgias | Un prix calculé sur nos seuls coûts | Le client compare d'abord à l'outil qu'il connaît. Le coût : nos coûts doivent tenir sous ce prix, ce qui force le passage du répétable au container. Ce prix reste une recommandation : ne le promets pas à un client comme une décision. |
| Un budget par ticket | Un forfait mensuel sans compte par ticket | Le budget rend visible le cas qui coûte trop, et le cas qui doit devenir une séquence. Le coût : un suivi par ticket (partie 8). |

## Exercice

Un conteneur traite 2 000 tickets par mois. 1 800 restent dans le conteneur à 0,12 $ ; 200 passent par la factory à 18 $. Calcule son coût mensuel, puis le coût moyen d'un ticket. Dis si ce conteneur tient la marge de 85 % au prix de 0,90 $, et ce que tu regardes en premier pour le corriger.

## À retenir

- Chaque ticket a un coût et un budget, parce qu'il se refacture.
- Marges visées : 85 % sur l'agentic container, environ 50 % sur l'agentic factory.
- Un ticket d'un conteneur agentique doit coûter moins de 0,135 $ ; un ticket de l'agentic factory coûte environ cent fois plus.

Sources : l'étude « Le coût d'un ticket » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md)) ; l'étude « Comment je lance mon produit », partie sur le prix ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
