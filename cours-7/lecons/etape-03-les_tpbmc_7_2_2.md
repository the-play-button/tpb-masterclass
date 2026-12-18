# L'automatisation descend : de la factory miroir au conteneur

**Ce que tu sauras faire.** Dire comment un cas traité par la factory miroir devient un travail que le conteneur fait seul. Nommer ce qui change dans le conteneur, et ce qui ne change pas.

**Pourquoi chez un client.** Le client paie un conteneur pour qu'il traite seul de plus en plus de cas. Si chaque cas difficile reste dans la factory, il paie deux fois : le conteneur, puis le travail de la factory. La descente est ce qui fait baisser son coût par cas.

## Ce qui descend

Quand un cas se répète, la factory miroir en tire une **amélioration** :
- pour l'instance seule : une procédure de l'organisation, une guidance, une règle ;
- pour le moteur : une intention, un skill ou un workflow, publiés dans une **version neuve** du moteur, puis adoptés par ses instances.

Une amélioration se propose, se décide une fois, puis s'applique par sa cible. Une amélioration du moteur se décide par ses opérateurs, le grand architecte et ceux qu'il désigne.

## Ce qui ne descend pas

Ce qui reste un jugement nouveau reste dans la factory : le LLM garde l'inconnu, et ce qui se répète passe au déterminisme. Un skill de la factory est écrit pour un grand modèle qui lit et lance des outils. Un skill du conteneur est plus fin, déclenché par un workflow, et tourne sous un modèle plus petit. On ne met jamais l'un à la place de l'autre.

## Exercice

La factory miroir a traité cinq fois la même demande de facture en double. Écris ce qu'elle propose, sa cible (instance ou moteur), et qui décide.
