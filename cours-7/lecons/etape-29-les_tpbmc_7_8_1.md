# L'inventaire par un script : classer chaque occurrence avant de changer

**Ce que tu sauras faire.** Écrire l'inventaire d'un mot qui traverse plusieurs dépôts, des sources de moteurs et une base de production. Donner à chaque occurrence une classe par une règle écrite, avec son mot cible. Faire échouer l'inventaire quand une occurrence n'a pas de classe, et le prouver sur ses propres défauts.

**Pourquoi chez un client.** Chez un client, un mot change plus souvent qu'on ne le croit : une équipe se renomme, un réglage prend un nom plus clair, un statut se dédouble. Si tu changes le mot là où tu le vois, tu en oublies la moitié, et le conteneur lit l'autre moitié. L'inventaire par script est ce qui transforme « je crois que c'est partout » en « voici les 14 616 endroits, et chacun a sa règle ».

<!-- schéma : un-seul-geste | Changer un mot dans tout le système : l'inventaire par script classe chaque occurrence ; puis un seul geste dans l'ordre des lecteurs : le contrat ferme la valeur, la migration réécrit la donnée avec le code qui la lit, le SDK et les pages suivent, les sources des moteurs sont réécrites, chaque moteur publie une version neuve, chaque instance l'adopte avec ses réglages renommés ; à part, les instantanés qui ne changent pas -->

## Pourquoi un script, et pas une recherche

Une recherche à l'œil (`grep`, puis lecture) marche pour vingt occurrences. Elle échoue pour des milliers, pour trois raisons :

- on se fatigue, et on saute des lignes ;
- on ne sait pas refaire la même lecture demain, pour prouver que rien n'est revenu ;
- on ne distingue pas les sens : « supervisor » nomme le rôle d'avant dans une ligne, le SUPERVISOR de la factory dans la suivante, la supervision d'un processus dans une troisième.

Un script fait les trois choses : il lit tout, il se rejoue, et il applique des règles écrites qui distinguent les sens.

## Ce que l'inventaire lit

L'inventaire du retrait des mots d'avant a lu cinq sources :

1. **Les dépôts de code** : tpb-genai-agents (contrats, backend, runtime), tpb-cogs (l'interface et cogsd), tpb-sdk, tpb-cli, tpb-agentic-framework (l'ERD). Une recherche git par dépôt, sur les fichiers suivis.
2. **Les sources des moteurs**, au KMS : 33 moteurs, avec leurs manifestes, leurs skills, leurs agents, leurs réglages.
3. **Les skills des conteneurs** : les procédures écrites pour les instances.
4. **La production**, par les clients du SDK : les surfaces de rôle de chaque instance, les retours, les réglages, les versions publiées.
5. **Les versions publiées**, comptées à part : elles sont figées, et leur texte ne change pas.

Résultat : 14 616 occurrences dans les quatre premières sources, et 43 076 dans les versions publiées de 33 moteurs.

## Les classes

Chaque occurrence reçoit une classe par une règle. Les règles sont ordonnées : la première qui s'applique décide. Exemples de classes :

| Classe | Exemple | Mot cible |
|---|---|---|
| rôle d'avant dans un contrat | `z.enum(['trigger','requester','reviewer','supervisor',…])` | la liste sans `reviewer` ni `supervisor`, avec `approver` |
| rôle d'avant dans une donnée | une surface `supervisor/messaging/human` | supprimée |
| producteur d'un retour | `producer.kind = 'reviewer'` | `approver` |
| origine d'une guidance | `origin.kind = 'supervisor'` | `architect` |
| nom d'un skill du socle | `hand-over-to-the-supervisor` | `hand-over-to-the-factory-mirror` |
| le SUPERVISOR d'aujourd'hui | « le SUPERVISOR route les handovers » | inchangé |
| un autre sens | « la supervision du processus de paie », « code reviewer » | inchangé |
| un instantané | une migration déjà appliquée, une version publiée, une copie gelée | inchangé |

Le script a une option `--check` : il échoue si une seule occurrence reste « à classer ». C'est la règle qui force à décider de chaque cas, au lieu d'en laisser un dans l'ombre.

## Le script se trompe aussi : on le prouve sur ses défauts

Un inventaire qui sort zéro ne prouve rien s'il n'a rien lu. Trois défauts réels du premier passage le montrent :

1. **Une exclusion qui vidait un dépôt.** Une option d'exclusion mal écrite pour la recherche git faisait sortir zéro résultat pour tout un dépôt, sans erreur. Correction : la forme exacte de l'exclusion, et un échec nommé (`GIT_GREP_FAILED`) quand une source rend zéro alors qu'elle doit avoir des occurrences.
2. **Une ligne coupée.** Une ligne de production tronquée à 300 caractères cachait le mot après la coupe. Correction : classer la ligne entière.
3. **Un nom d'initiative pris pour un mot.** Une ligne qui citait le nom d'une initiative contenant « supervisor » se classait comme un rôle d'avant. Correction : retirer les noms d'initiatives avant de classer.

Chaque défaut est devenu une règle du script, et le contrôle de fin du plan vérifie que chaque source a des occurrences.

## Mesurer la production pour décider

L'inventaire ne dit pas seulement où est le mot. Il dit combien de données le portent, et cela décide de la méthode. En production : 107 surfaces `supervisor`, 9 surfaces `reviewer`, 1 surface `approver`, 3 retours `reviewer`, 6 instances de support avec `handover.reviewerRole`. On pouvait donc supprimer les surfaces `supervisor` (personne ne les tenait), renommer les `reviewer` en `approver`, et réécrire quelques centaines de lignes par une migration. Sur des millions de lignes, la méthode aurait été différente.

## L'alternative, et son coût

On aurait pu remplacer « supervisor » par « factory mirror » partout, par une commande de substitution. Une heure de travail. Mais le SUPERVISOR d'aujourd'hui aurait été renommé, les migrations appliquées réécrites, et « la supervision du processus de paie » serait devenue absurde. L'inventaire classé a coûté une journée. Il a évité des centaines de corrections fausses.

## Exercice

Un moteur de RH porte un mot d'avant : `manager` pour la personne qui valide un congé. Le mot cible est `approver`.

1. Liste les cinq sources que ton inventaire doit lire.
2. Écris quatre classes, avec un exemple d'occurrence pour chacune, dont une qui ne change pas.
3. Dis comment ton script prouve qu'il a bien lu chaque source.
