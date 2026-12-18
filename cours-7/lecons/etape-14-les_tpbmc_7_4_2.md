# Le moteur et sa version : ce que TPB publie une fois

**Ce que tu sauras faire.** Lire la fiche d'un moteur et de ses versions. Dire ce que chaque champ décide : qui peut installer le moteur, qui peut le changer, ce qu'il ouvre aux instances. Dire ce que veut dire une version `superseded` ou `withdrawn`, et ce que la phase la plus haute d'une version interdit.

**Pourquoi chez un client.** Un client demande souvent un changement « dans l'agent ». Si ce changement est dans le moteur, il ne peut arriver que par une version neuve, et il arrivera aussi chez les autres clients du domaine. Si tu sais lire la fiche du moteur, tu sais dire au client si son changement est possible, qui le décide, et quand il arrivera chez lui.

## Le moteur : `ENGINE`

Un moteur est ce que TPB construit une fois par domaine. Sa fiche porte peu de champs, et chacun décide quelque chose.

| Champ | Ce qu'il décide |
|---|---|
| `engineId` | le nom stable du moteur : `help-desk`, `accounting`, `receivables`… |
| `authorOrganizationId` | l'organisation qui a construit le moteur ; aujourd'hui, TPB |
| `status` | `active` ou `retired` ; un moteur retiré peut nommer son successeur (`successorEngineId`) |
| `operatorsGroupId` | le groupe du bastion des opérateurs : le grand architecte et ceux qu'il désigne. Eux seuls changent le moteur |
| `defaultDisclosure` | ce que le moteur ouvre par défaut aux instances : ses skills, ses agents, ses séquences, ses politiques, son évaluation, son benchmark |
| `installableBy` | les organisations à qui TPB ouvre le moteur ; l'organisation auteur toujours |
| `revision` | la révision lue ; une écriture qui ne cite pas la dernière révision est refusée |

Le champ `revision` mérite un mot. Deux personnes peuvent vouloir changer la même fiche en même temps. Chaque écriture cite la révision qu'elle a lue. Si quelqu'un a écrit entre-temps, la révision a changé, et l'écriture est refusée : on relit, puis on réécrit. Ce mécanisme évite qu'une écriture efface l'autre en silence.

## La version : `ENGINE_VERSION`

Une version est une photo complète du moteur à un instant : ses agents, ses skills (ceux qu'il porte et ceux qu'il cite au KMS à une révision précise), ses séquences, ses campagnes, le contrat de ses réglages, ses actions, ses limites, ses rôles de la boucle (l'approver seul), ses raisons de retour et ses cartes de mesure. Elle porte aussi qui l'a publiée et quand.

Une version publiée ne change jamais. C'est la règle qui rend tout le reste possible :

- on sait exactement ce que chaque instance exécute, puisque chaque instance suit une version ;
- on peut rejouer une version sur des cas passés et comparer ;
- une correction devient une version neuve, que chaque instance adopte à son rythme.

## La politique d'une version : `ENGINE_VERSION_POLICY`

Après la publication, TPB décide encore deux choses sur une version.

**Sa phase la plus haute** (`maxPhase`). Une instance a une phase : `dry-run` (elle répond à blanc, rien ne part), `draft` (elle prépare des brouillons qu'une personne envoie) ou `live` (elle envoie seule ce que ses règles permettent). La politique dit la phase la plus haute qu'une campagne de cette version peut atteindre. Une version neuve naît souvent avec un plafond bas : elle doit faire ses preuves avant d'envoyer seule.

Une version ne monte en `live` qu'après le rejeu à blanc de chacun de ses nœuds d'agent sur une instance qui la sert. Une adoption qui ferait baisser le plafond d'une instance déjà `live` est refusée : on ne fait jamais reculer une instance pour finir une adoption.

À ne pas confondre : l'**ombre** n'est pas une phase. C'est un réglage d'une instance qui la plafonne en `dry-run`, pour qu'elle tourne à côté d'un humain sans rien envoyer.

**Sa disponibilité** (`availability`). `available` : la version s'adopte. `superseded` : une version plus récente la remplace ; les instances qui la suivent tournent encore, mais on n'y installe plus rien de neuf. `withdrawn` : la version est retirée, en général pour un défaut ; les instances doivent en sortir.

## Ce que le moteur cite au KMS

Une version peut citer des skills du KMS à une révision précise (`ENGINE_VERSION_CITED_SKILL`). Le KMS lit cette liste avant d'archiver une page : une page qu'une version cite ne disparaît pas, même si elle a changé depuis. Le moteur reste reproductible, même quand ses sources bougent.

## L'alternative, et son coût

On pourrait laisser chaque instance suivre « la dernière version » automatiquement. Le client aurait toujours le dernier correctif. Mais un défaut d'une version neuve toucherait tous les clients en même temps, sans preuve préalable chez aucun. La version suivie, plus l'adoption, coûte un geste par instance. Elle rapporte la possibilité de prouver avant de propager, et de dire exactement qui exécute quoi.

## Exercice

La version 14 du moteur de recouvrement est publiée avec `maxPhase: draft`. Une instance d'un client tourne en `live` sur la version 13.

1. Dis ce qui se passe si on adopte la version 14 sur cette instance.
2. Dis ce qu'il faut faire avant que la version 14 puisse monter en `live`.
3. Dis ce que devient la version 13 quand la 14 monte en `live`, et ce que cela change pour les instances qui la suivent.
