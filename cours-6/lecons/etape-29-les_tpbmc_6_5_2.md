# La campagne, la séquence et l'exécution

**Ce que tu sauras faire.** Dire ce que porte une campagne, une séquence et une exécution. Dire laquelle tu modifies pour changer une population, un graphe ou un budget. Expliquer pourquoi « workflow » n'est pas une entité, et quelle autre voie reste ouverte.

**Pourquoi chez un client.** Un client parle de « son workflow ». Toi, tu dois savoir s'il parle de la campagne (à qui, quand, avec quel budget), de la séquence (les étapes) ou d'une exécution (un ticket précis). Sans ce vocabulaire, tu modifies le graphe quand il voulait seulement changer la population.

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

Une séquence publiée dans une version du moteur est installée dans le planificateur. La séquence installée cite sa source et porte un verrou. Une séquence verrouillée ne change que par l'adoption d'une version.

## L'exécution : un sujet qui traverse une séquence

Une **exécution** est un sujet (un ticket, un client, une facture) qui traverse une séquence. Elle garde son état, les signaux qu'elle attend et les sorties de chaque nœud. En DDD, c'est un **process manager** : un état persisté entre des événements.

## Et le « workflow » ?

« Workflow » est le mot de la doctrine pour la forme d'un graphe : un DDAUG (doctrine § 21). C'est aussi le mot qu'une personne emploie pour « une campagne et ses séquences ». Dans l'ERD d'aujourd'hui, ce n'est ni une entité ni une table.

La doctrine (§ 22) le dit ainsi : « Une campagne reçoit le message, et sa séquence le pousse dans des étapes déterministes. »

Matthieu n'est pas fermé sur ce point : « En soi, je pense qu'on veut parler de workflow, honnêtement, parce que c'est le terme qu'Anthropic a défini. Le fait qu'on n'ait pas d'entité workflow, honnêtement, ça me dérange aussi. » La partie 9 garde cette question ouverte.

## Exemple : la relance des factures

Un client veut relancer ses factures en retard. La **campagne** dit : les factures de plus de 30 jours, chaque lundi, en phase `draft`, avec un budget de 5 $ par passe. La **séquence** dit : lire les factures, préparer le texte, écrire le brouillon, attendre la réponse sept jours, relancer une seconde fois. Chaque facture en retard est une **exécution** qui traverse la séquence. Pour relancer aussi les factures de 15 jours, tu changes la campagne, pas la séquence.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| La campagne porte population, phase, fenêtre et budget | Ces réglages vivent dans la séquence | Le même graphe sert plusieurs populations et plusieurs budgets, et une variante A/B se compare sur la même campagne. Le coût : deux objets à lire pour comprendre un envoi. |
| Les versions de séquence sont immuables | On modifie la séquence en place | Une exécution en cours ne change pas de graphe sous ses pieds. Le coût : chaque changement est une version nouvelle. |
| Une séquence verrouillée change seulement par une adoption | Le client modifie la séquence installée | La séquence du moteur reste celle que TPB a testée. Le coût : le client ne retouche pas le graphe d'un moteur ; il passe par la roadmap. |
| Pas d'entité « workflow » : campagne, séquence, exécution | Une entité « workflow », le mot du marché | Trois entités disent chacune une chose ; une quatrième ferait doublon avec la campagne et sa séquence. Le coût : le mot que tout le monde emploie n'est pas dans l'ERD. Matthieu garde la question ouverte. |

## Exercice

Un client dit : « Change mon workflow pour qu'il n'envoie rien le week-end, et ajoute une étape de vérification du stock. » Sépare sa demande : ce qui va dans la campagne, ce qui va dans la séquence, et qui fait chaque changement.

## À retenir

- La campagne dit pour qui, quand, à quelle phase et avec quel budget.
- La séquence est le graphe ; ses versions sont immuables.
- L'exécution est un sujet qui traverse une séquence.
- « Workflow » nomme la forme, pas une entité ; la question reste ouverte.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », sections 1 et 2.
