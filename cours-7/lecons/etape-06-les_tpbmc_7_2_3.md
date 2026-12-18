# La factory miroir : une par organisation et par domaine

**Ce que tu sauras faire.** Dire ce qu'est la factory miroir d'un conteneur, qui la lance, ce qu'elle fait d'un handover, et ce qu'elle écrit à la fin. Distinguer la factory miroir du SUPERVISOR qui lui route le cas. Lire un traitement sur une trace : son issue, ses gestes, son coût, son amélioration.

**Pourquoi chez un client.** Le client veut savoir qui traite ce que son conteneur ne sait pas faire, et si ce travail le rend meilleur. La réponse est la factory miroir de son domaine : une part de l'usine de TPB qui ne travaille que pour lui, sur ce domaine. Elle traite le cas, puis elle fait descendre une amélioration. Un FDE qui sait lire un traitement peut montrer au client le coût de chaque cas sorti et ce qu'il a rapporté.

## Le miroir

Chaque conteneur a son miroir dans la factory : même organisation, même domaine. Le conteneur du support d'une marque de mode a sa factory miroir « support de cette marque ». Le conteneur de la comptabilité d'une holding a la sienne. Un miroir commun à plusieurs organisations ne serait pas propre : il mélangerait les données, les règles et les priorités de clients différents.

Concrètement, la factory miroir est un orchestrateur de la factory, sous Opus, avec les skills du domaine. Elle porte la même connaissance que le conteneur, en plus large : les skills longs de la factory, les outils de la CLI, l'accès au code et aux données. Le dossier de chaque miroir vit dans le hub `capitalize-the-factory-into-agentic-containers`, sous `miroirs/<domaine>/`.

## Le chemin d'un handover dans la factory

1. **Le routage.** Le SUPERVISOR lit les traces `handover` non traitées et les envoie à la factory miroir de leur organisation et de leur domaine. Il ne traite pas le cas. C'est un geste de tri, fait par un script : il n'a pas besoin de jugement.
2. **Le traitement.** La factory miroir lit la trace, sa phrase, sa classe et tout ce que le conteneur a déjà lu. Elle fait le geste elle-même (une commande de la CLI, un brouillon, une correction de donnée), ou elle le prépare pour une personne (une carte dans TPB Approvals, un brouillon à valider, une note dans le dossier `for_user/` d'une initiative).
3. **L'écriture du traitement.** Elle écrit sur la trace un objet `treatment`, défini par le contrat `HandoverTreatment`.
4. **L'amélioration.** Elle propose ce qui évitera le prochain handover du même genre.

## Ce que dit un traitement

| Champ | Ce qu'il porte |
|---|---|
| `issue` | `done_alone` (la factory a fait le geste), `handed_to_person` (une personne décide ou agit), `no_follow_up` (rien à faire, avec la raison) |
| `gestures` | chaque geste fait, par son genre (`tpb_command`, `draft`, `approval_card`, `for_user_note`, `message`) et la référence qu'il a laissée |
| `personRequest` | ce qu'on a demandé à une personne, et sa réponse quand elle arrive |
| `cost` | les tokens et les minutes du tour qui a traité le cas |
| `treatedAt`, `closedAt` | quand le cas a été traité, quand il a été fermé |
| `improvement` | l'amélioration renvoyée au conteneur, et son niveau : `engine` ou `configuration` |
| `noImprovementReason` | la raison nommée quand il n'y a pas d'amélioration |

Le contrat impose deux règles. Un traitement renvoie une amélioration **ou** dit pourquoi il n'y en a pas, jamais les deux, jamais aucune. Et un cas confié à une personne nomme ce qu'on lui a demandé. Ces règles rendent le traitement mesurable : un traitement sans amélioration et sans raison est refusé à l'écriture.

## Lire `done_alone` comme un signal

L'issue `done_alone` est la plus intéressante. Elle dit : la factory a pu faire le geste seule, sans personne. Donc ce geste aurait pu rester dans le conteneur, s'il avait eu la procédure, l'outil ou l'accès. Chaque `done_alone` est un candidat à la descente. Un client dont les handovers finissent souvent en `done_alone` a un conteneur qui peut beaucoup progresser, vite.

À l'inverse, `handed_to_person` dit qu'une personne était nécessaire. Ces cas montent encore d'un étage : vers l'approver, la leçon suivante.

## L'alternative, et son coût

On pourrait faire traiter les handovers par le SUPERVISOR lui-même, sans miroir. Il connaît toute la flotte. Mais il connaît mal chaque domaine, et il mélangerait les organisations dans un seul contexte. Il deviendrait aussi un goulot : un seul agent pour tous les cas sortis de tous les conteneurs. Le miroir coûte un orchestrateur par organisation et par domaine ; il rapporte un contexte propre, une connaissance du domaine, et des améliorations ciblées.

## Exercice

Une trace `handover` de classe `missing_access` arrive à la factory miroir du recouvrement d'un client. La factory obtient l'accès, vérifie l'encaissement, puis prépare un brouillon de réponse que la responsable comptable doit valider.

1. Écris l'issue du traitement et ses gestes.
2. Écris `personRequest` avant la réponse de la responsable.
3. Choisis le niveau de l'amélioration, et dis pourquoi.
