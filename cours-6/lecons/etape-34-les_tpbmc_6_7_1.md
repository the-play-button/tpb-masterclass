# Prouver avant d'agir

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

## À retenir

- Le critère est « same or better », sans fait inventé, mesuré cas par cas.
- Rien ne part pendant la preuve ; l'instance réelle du client n'est jamais touchée.
- La preuve décide de la phase, et un humain monte la phase.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; le skill de la distillation d'un conteneur agentique.
