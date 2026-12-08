# Le context priming : préparer le travail avant l'agent

**Ce que tu sauras faire.** Dire ce qu'est le context priming, et ce qu'il économise. Dire d'où vient ce qu'on prépare. Dire pourquoi ce n'est pas une table de l'ERD.

**Pourquoi chez un client.** Chaque recherche qu'un agent fait lui-même coûte un appel de modèle, et une chance de se tromper. Préparer ses données avant lui rend la réponse plus juste et moins chère. Le FDE qui sait le faire baisse le coût par ticket du client sans toucher à la qualité.

Un agent qui cherche lui-même ses données paie un appel de modèle à chaque recherche. Le **context priming** met l'information dans son prompt avant qu'il démarre.

## La vision de Matthieu

Doctrine § 22 : « Le context priming met l'information dans le prompt avant l'agent. Le workflow agrège les données de façon déterministe (le CRM, les commandes, l'activité, des fichiers capitalisés) ; un petit modèle les résume si besoin. L'agent reçoit un travail déjà fait en grande partie. »

Matthieu : « en fait, c'est ce qu'on appelle du context priming ».

## Exemple : un ticket de support

Un client écrit : « Où est ma commande ? »

- **Sans context priming**, l'agent lit le message, cherche le client dans le CRM, cherche sa commande, appelle le transporteur, puis répond. Il fait quatre recherches, à chaque ticket, au prix d'un modèle.
- **Avec context priming**, le workflow a déjà fait ces recherches, de façon déterministe : le client, sa dernière commande, le statut du colis. L'agent reçoit tout dans son prompt. Il n'a plus qu'à écrire la réponse.

Beaucoup de messages reçoivent même leur réponse sans agent : un flow suffit quand la réponse est toujours la même.

## D'où vient ce qu'on prépare

Le context priming naît de la répétition. Quand la trace montre que les mêmes recherches reviennent ticket après ticket, elles deviennent une étape du workflow (leçon 3). C'est l'une des quatre pièces que la trace alimente :

- les tickets d'une même famille donnent les exemples d'intention d'un skill ;
- les mêmes recherches deviennent du **contexte préparé** ;
- la même réponse, envoyée plusieurs fois, devient un flow sans LLM ;
- les mêmes skills activés ensemble deviennent un agent final.

## Ce n'est pas une table

Le context priming est un **usage** du schéma du conteneur (ses campagnes, ses séquences, ses intentions), pas un objet de son ERD. Tu ne trouveras pas de table « context priming » : tu trouveras des nœuds déterministes dans une séquence, avant le nœud de l'agent.

## La question qui l'améliore

Après un cas, une question améliore le skill : « qu'est-ce qui t'aurait aidé avant ton lancement ? » Ce qu'un workflow aurait pu préparer de façon déterministe, sur un cas répétitif, devient du context priming.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Les données sont préparées avant l'agent, de façon déterministe | L'agent cherche lui-même avec ses outils | Une recherche déterministe ne coûte presque rien et ne se trompe pas de client. Le coût : chaque recherche préparée est un nœud à construire et à tenir. |
| Un petit modèle résume si les données sont trop longues | L'agent final lit tout, brut | Le prompt de l'agent reste court, et Sonnet suffit. Le coût : un appel à un petit modèle de plus. |
| On prépare seulement ce que la trace montre répété | On prépare tout ce qui pourrait servir | Une préparation inutile allonge le prompt et coûte à chaque ticket. Le coût : les premiers tickets se font sans préparation. |
| Un usage de la séquence, pas une table | Une entité « contexte » dans l'ERD | Les nœuds de la séquence suffisent ; une table ferait une deuxième place pour la même chose. Le coût : il faut lire la séquence pour savoir ce qui est préparé. |

## Exercice

Un conteneur de recouvrement cherche, à chaque relance, la facture, l'historique des paiements du client et ses dernières réponses. Dis ce que tu prépares avant l'agent, ce qu'un petit modèle résume, et ce qu'il reste à l'agent.

## À retenir

- Le context priming prépare les données avant l'agent, de façon déterministe.
- L'agent reçoit un travail déjà fait en grande partie : il fait moins d'appels de modèle.
- C'est un usage de la séquence, pas une table.

Source : la doctrine de TPB, § 22 ; [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Pourquoi la trace compte ».
