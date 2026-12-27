# Le grand architecte et les opérateurs d'un moteur

**Ce que tu sauras faire.** Dire qui change un moteur, par quel groupe du bastion, et par quels gestes : publier une version, régler sa politique, décider une amélioration du moteur, ouvrir le moteur à une organisation. Dire ce que le grand architecte ne fait pas seul sur l'instance d'un client.

**Pourquoi chez un client.** Un client demande parfois : « qui chez vous peut changer notre agent ? ». La réponse précise rassure. Le moteur ne change que par les opérateurs du moteur, par une version publiée et prouvée. L'instance du client ne change que par ce que son architecte autorise. Personne ne modifie son conteneur à la main, en silence.

## Le grand architecte

Le **grand architecte** est la personne qui change les moteurs et les instances. Chez TPB aujourd'hui, c'est Matthieu. Il dessine les moteurs, décide de leurs versions, et peut intervenir sur une instance quand son propriétaire le permet.

Il ne travaille pas seul : il désigne d'autres **opérateurs** du moteur. Ensemble, ils forment un groupe du bastion propre à chaque moteur : `agentic-container-engine-operators:<moteur>`. La fiche du moteur nomme ce groupe dans `operatorsGroupId`. Seuls ses membres changent le moteur.

Un conteneur peut aussi entrer dans ce groupe : par exemple le conteneur de l'organisation qui écrit un moteur, pour lire les instances et leurs mesures comme un opérateur. Son identité de service entre au groupe par une commande dédiée. Les traces des cas restent chez chaque client : un opérateur lit les mesures, pas les conversations, sauf si le client a ouvert l'accès `read`.

## Les gestes des opérateurs

| Geste | Ce qu'il fait | Ce qu'il exige |
|---|---|---|
| Publier une version | figer le contenu de la source du moteur en une version neuve | le rejeu des cas passés, et une source sans donnée de client |
| Régler la politique d'une version | sa phase la plus haute, sa disponibilité | pour monter en `live` : le rejeu à blanc de chaque nœud d'agent sur une instance qui sert la version |
| Décider une amélioration du moteur | passer une amélioration de niveau `engine` de `proposed` à `kept` | la répétition prouvée sur plusieurs organisations |
| Ouvrir le moteur | ajouter une organisation à `installableBy` | la décision du grand architecte |
| Retirer le moteur | `status: retired`, avec un successeur | les instances migrées vers le successeur |

Une version publiée ne contient aucune donnée de client : ni nom de domaine réel, ni référence de client. Le script de publication le refuse. Les cas de test d'une source s'écrivent avec des domaines d'exemple et des références neutres. Cette règle protège chaque client : ce qu'un moteur apprend de lui ne sort jamais vers les autres sous forme de donnée.

## Ce que le grand architecte ne fait pas seul

Le grand architecte peut beaucoup, mais pas tout.

- **Il ne lit pas l'instance d'un client sans son accord.** L'accès de l'auteur (`authorAccess`) est réglé par le propriétaire. À `none`, TPB ne voit pas l'instance.
- **Il ne fait pas monter une instance en `live` à la place de son propriétaire.** La phase d'une instance reste une décision humaine de son organisation, dans la limite de la politique de sa version.
- **Il ne fait jamais reculer une instance pour finir une adoption.** Une adoption qui baisserait le plafond d'une instance déjà `live` est refusée : l'instance attend que la version neuve fasse ses preuves.
- **Il n'envoie pas de message de la factory au nom d'un client sans approbation.** Le chemin factory → approver vaut pour lui aussi.

## Le grand architecte dans la boucle d'amélioration

Les améliorations de niveau `engine` lui remontent. Il les lit avec leurs preuves : combien d'organisations, combien de cas, quelle classe de handover évitée, quel rejeu. Il décide une fois. Une amélioration retenue part dans la source du moteur, puis dans une version neuve. Quand il hésite, il garde l'amélioration en `proposed` et demande plus de cas : une décision prise sur trop peu de cas encode une exception.

Pour les changements qui pèsent lourd (remplacer un job agentique, retirer un moteur, changer le découpage des domaines), un agent qui doute demande au grand architecte par une carte dans TPB Approvals avant d'agir. C'est l'une des rares décisions que la factory ne prend pas seule.

## Un exemple réel : le retrait des mots d'avant

Le retrait de « Supervisor » et « Reviewer » est un geste d'opérateur. Les contrats des moteurs ont changé : c'est le moteur. Les sources des 33 moteurs ont été réécrites, puis chaque moteur publie une version neuve. Les instances adoptent, avec leurs réglages renommés, une par une. Aucun propriétaire n'a perdu un réglage, et aucune instance n'a changé de phase. Le grand architecte a décidé des mots ; les opérateurs ont fait le geste ; les instances ont suivi par adoption.

## L'alternative, et son coût

On pourrait donner à chaque FDE le droit de changer le moteur pour son client. Les demandes iraient plus vite. Mais chaque FDE ferait diverger le moteur pour son client, et le moteur ne serait plus le même pour tous : plus de comparaison, plus de descente partagée, plus de version reproductible. Un groupe d'opérateurs étroit coûte une file de décisions. Il garde un moteur unique par domaine.

## Exercice

Une FDE constate que trois clients du support demandent la même chose : répondre aux questions sur la garantie avec le numéro de série de l'article.

1. Écris l'amélioration : sa source, son niveau, ce qu'elle change dans la source du moteur.
2. Liste les gestes des opérateurs, dans l'ordre, jusqu'à ce que le premier client en profite.
3. Dis ce que la FDE peut faire seule tout de suite pour ces trois clients, en attendant la version.
