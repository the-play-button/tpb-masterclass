# La campagne, la séquence et l'exécution

Le travail d'un conteneur agentique vit dans un autre BC que son instance : l'orchestration, **tpb-scheduler**. Trois entités y suffisent.

## La campagne : pour qui, quand, à quelle phase, avec quel budget

Une campagne n'est pas un simple déclenchement. Elle porte :

- de 1 à N séquences : la principale, ou des variantes A/B ;
- sa **population** (à qui elle s'applique) ;
- sa **phase** ;
- sa **fenêtre** et son **taux d'échantillon** ;
- son **budget** ;
- sa **fenêtre de conversion** ;
- sa **clé de groupe** ;
- l'instance qui la porte.

Ces mots viennent de LRM, le BC du lead, où la campagne est née. Matthieu tient à garder cette évolution.

## La séquence : le graphe

Une **séquence** est le graphe des étapes : ses nœuds, ses branches, les variantes d'un nœud. Ses versions sont immuables : une exécution tourne sur une version précise.

Une séquence publiée dans une version du moteur est installée dans le planificateur. La séquence installée cite sa source et porte un verrou. Une séquence verrouillée ne change que par l'adoption d'une version (V5).

## L'exécution : un sujet qui traverse une séquence

Une **exécution** est un sujet (un ticket, un client, une facture) qui traverse une séquence. Elle garde son état, les signaux qu'elle attend et les sorties de chaque nœud. En DDD, c'est un **process manager** : un état persisté entre des événements.

## Et le « workflow » ?

« Workflow » est le mot de la doctrine pour la forme d'un graphe : un DDAUG (doctrine § 21). C'est aussi le mot qu'une personne emploie pour « une campagne et ses séquences ». Ce n'est ni une entité ni une table.

Matthieu, doctrine § 22 : « Une campagne reçoit le message, et sa séquence le pousse dans des étapes déterministes. »

Ce point n'est pas fermé. Matthieu, le 6 décembre 2026, sur la carte de l'ERD : « En soi, je pense qu'on veut parler de workflow, honnêtement, parce que c'est le terme qu'Anthropic a défini. Le fait qu'on n'ait pas d'entité workflow, honnêtement, ça me dérange aussi. » La repasse DDD a gardé campagne, séquence et exécution ; c'est la recommandation Q4 de la partie 9, à challenger.

## À retenir

- La campagne dit pour qui, quand, à quelle phase et avec quel budget.
- La séquence est le graphe ; ses versions sont immuables.
- L'exécution est un sujet qui traverse une séquence.
- « Workflow » nomme la forme, pas une entité.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », sections 1 et 2.
