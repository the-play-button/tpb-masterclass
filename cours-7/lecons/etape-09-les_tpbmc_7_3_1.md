# La répétition décide : quand un cas descend dans le conteneur

**Ce que tu sauras faire.** Dire à quel moment un travail de la factory devient un travail du conteneur. Lire les signaux de répétition dans les traces. Dire ce qui ne descend jamais, et pourquoi. Expliquer au client pourquoi son conteneur commence vide et se remplit.

**Pourquoi chez un client.** Le client paie un conteneur pour qu'il traite seul de plus en plus de cas. Si chaque cas difficile reste dans la factory, il paie deux fois : le conteneur, puis le travail de la factory, cent fois plus cher. La descente est ce qui fait baisser son coût par cas. Le FDE qui sait lire la répétition sait dire au client ce qui va descendre le mois prochain, et pourquoi le reste ne descendra pas.

<!-- schéma : l-automatisation-descend | L'automatisation descend : la factory miroir traite des handovers répétés ; la répétition se compte par intention et par classe ; une amélioration se propose, se décide puis s'applique, au niveau de la configuration de l'instance ou du moteur publié en version neuve et adopté ; le conteneur traite ensuite le cas seul sous Sonnet -->

## Le principe : le LLM garde l'inconnu, le déterminisme prend le répété

L'écosystème a deux côtés, et chaque côté a sa force.

- La **factory** tourne sous Opus, un modèle frontière. Elle lit, cherche, essaie, se trompe et recommence. Elle est faite pour l'inconnu. Elle coûte cher par cas.
- Le **conteneur** tourne sur des étapes déterministes et des agents Sonnet aux skills fins. Il est fait pour le répété. Il coûte peu par cas.

Un domaine commence toujours en mode factory, parce qu'au début tout est inconnu. Un conteneur commence donc vide : il délègue tout à son miroir. Puis, cas après cas, ce qui se répète descend : une intention reconnue, une procédure, un workflow. Avec le temps, le conteneur traite la plus grande part, et la factory ne garde que l'inconnu.

C'est le cœur de l'objectif de TPB : à terme, toute l'agentic factory se transforme en agentic container, domaine par domaine, à mesure que la répétition structure le travail.

## Les signaux de répétition

La répétition ne se devine pas : elle se compte dans les traces. Quatre signaux comptent.

1. **La même intention en handover.** Si `invoice::duplicate` sort dix fois en une semaine avec la classe `no_procedure`, une procédure manque.
2. **La même classe sur la même ressource.** Si `missing_access` revient toujours sur le même compte bancaire, une connexion manque.
3. **Des traitements `done_alone` semblables.** Si la factory a fait le même geste seule à chaque fois (la même commande de la CLI, avec les mêmes paramètres), ce geste peut devenir une action du conteneur.
4. **Des corrections semblables de l'approver.** Si l'approver corrige toujours le même passage d'un brouillon (une formule de politesse, un délai annoncé), une guidance manque.

Un seul cas ne suffit pas. On attend la répétition, parce qu'une amélioration tirée d'un cas unique sur-apprend : elle encode une exception comme une règle.

## Ce qui ne descend jamais

Certains cas restent à la factory, ou à une personne, quelle que soit leur fréquence.

- Les cas `human_only` par nature : une menace juridique, une crise, une décision de direction.
- Les messages qui engagent l'organisation sans précédent : une première réponse à un régulateur, une négociation.
- Les cas où l'erreur ne se reprend pas et où la répétition n'a pas encore prouvé la sûreté.

La règle n'est pas « tout automatiser ». La règle est « automatiser ce qui se répète et se prouve ».

## Le coût de la descente

Une descente a un coût : écrire la procédure, la tester sur les cas passés (le rejeu), la publier, la faire adopter. Pour un cas qui revient deux fois par an, ce coût dépasse le gain. Pour un cas qui revient dix fois par semaine, le gain est immédiat. Le calcul se fait avec les nombres du cours 6 : un cas qui reste dans la factory coûte de l'ordre de 18 $, le même cas dans le conteneur de l'ordre de 0,14 $. Dix cas par semaine font environ 180 $ par semaine dans la factory, et moins de 2 $ dans le conteneur.

## L'alternative, et son coût

L'alternative serait de construire le conteneur complet avant de l'ouvrir : imaginer toutes les procédures, puis les écrire. C'est l'approche classique d'un projet d'automatisation. Elle échoue pour deux raisons : on écrit des procédures pour des cas qui n'arrivent jamais, et on oublie ceux qui arrivent tous les jours. Commencer vide et laisser la répétition décider coûte quelques semaines de factory au début, et évite des mois de procédures inutiles.

## Exercice

Voici les handovers d'une semaine dans un conteneur de support :

| Intention | Classe | Nombre | Issue de la factory |
|---|---|---|---|
| `order::change_address` | `missing_capability` | 14 | `handed_to_person` |
| `order::invoice_copy` | `no_procedure` | 23 | `done_alone` |
| `complaint::legal_threat` | `human_only` | 2 | `handed_to_person` |
| `product::sizing_question` | `low_confidence` | 6 | `done_alone` |

1. Classe ces quatre lignes par ordre de priorité de descente.
2. Pour la première, dis ce qui descend : une procédure, une action, une guidance ?
3. Dis laquelle ne descendra jamais, et pourquoi.
