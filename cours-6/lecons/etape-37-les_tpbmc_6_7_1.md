# Prouver avant d'agir

**Ce que tu sauras faire.** Dire ce que veut dire « same or better », et comment on le mesure. Dire ce qui garantit que rien ne part pendant la preuve. Nommer les trois temps de la preuve, dans leur ordre.

**Pourquoi chez un client.** Un client a déjà un outil ou une équipe qui répond à ses clients. Il ne remplace pas ce qui marche sur une promesse. Le FDE qui sait prouver « same or better » sur les vrais cas du client, sans rien envoyer, obtient le droit de monter une phase.

Un conteneur agentique ne remplace pas ce qu'un client a déjà (un humain, un outil comme Gorgias) parce qu'on le dit. Il le remplace quand on l'a **prouvé**, sur ses vrais cas.

## Same or better

Le critère tient en trois mots : **same or better**. Sur les mêmes cas, la réponse du conteneur vaut celle de l'existant, ou mieux. Et elle n'invente aucun fait.

La preuve se mesure cas par cas, jamais à l'impression. Un conteneur qui « a l'air bien » sur dix exemples choisis ne prouve rien.

## Rien ne part pendant la preuve

Pendant toute la preuve, rien ne part vers un client :

- le conteneur tourne dans une **instance de test** de l'organisation (pour PXP : project-x-paris-shop-test) ;
- l'instance réelle du client n'est jamais touchée ;
- chaque étape du banc prouve l'ombre avant de tourner : l'envoi est prouvé à zéro.

## La preuve décide de la phase

La preuve est ce qui permet de monter une phase (partie 5, leçon 3) :

1. **`dry-run`** : le conteneur fait tout, rien ne part. L'ombre (shadow) plafonne une instance à cette phase ;
2. **`draft`** : une personne valide chaque réponse dans tpb-approval ;
3. **`live`** : le conteneur envoie seul, après des semaines de brouillons acceptés sans retouche.

Monter une phase est le geste d'un humain. Aujourd'hui, c'est celui de Matthieu.

## Les trois temps de la preuve

1. **La distillation sur de petits échantillons** (leçon 3) : trouver et corriger les trous, vite.
2. **Le backtest** (leçon 2) : rejouer l'historique en masse, seulement après la distillation.
3. **Le shadow** (leçon 2) : tourner en direct sur les vrais messages, sans rien envoyer.

## Exemple : le support d'une boutique

Une boutique utilise Gorgias pour son help desk. Le FDE installe le conteneur Help desk dans une instance de test. Il tire 60 tickets passés, un par strate, et les rejoue : le jury compare chaque réponse à celle de Gorgias. Il corrige les trous, puis recommence sur 60 tickets neufs. Après trois échantillons « same or better » d'affilée, il rejoue tout l'historique, puis il branche l'ombre sur les vrais messages. Pendant tout ce temps, Gorgias continue de répondre aux clients de la boutique.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Same or better, cas par cas, sans fait inventé | Une démo sur quelques exemples choisis | Une démo choisit ses cas ; une mesure cas par cas montre les pertes. Le coût : un banc, un jury et des centaines de cas jugés. |
| Une instance de test, l'instance réelle jamais touchée | La preuve dans l'instance réelle, en `dry-run` | Une erreur de réglage pendant la preuve ne peut pas atteindre un client. Le coût : une deuxième instance à installer et à régler comme la vraie. |
| L'envoi prouvé à zéro avant chaque étape | On fait confiance au réglage de phase | Une ombre qui tient par convention finit par fuir. Le coût : un contrôle à chaque étape du banc. |
| La distillation d'abord, le rejeu de masse ensuite | Le rejeu de masse tout de suite | Un rejeu de masse rejoue les mêmes trous des milliers de fois, au prix fort. Le coût : plusieurs itérations avant la mesure à grande échelle. |

## Exercice

Un client veut passer son conteneur Help desk en `live` la semaine prochaine. Dis ce que tu lui demandes de voir avant, dans l'ordre, et ce qui reste vrai pendant toute la preuve.

## À retenir

- Le critère est « same or better », sans fait inventé, mesuré cas par cas.
- Rien ne part pendant la preuve ; l'instance réelle du client n'est jamais touchée.
- La preuve décide de la phase, et un humain monte la phase.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; le skill de la distillation d'un conteneur agentique.
