# Le miroir : chaque pièce existe des deux côtés

**Ce que tu sauras faire.** Dire ce que veut dire « la factory est le miroir du container ». Nommer les pièces que les deux mondes partagent. Dire comment on reconnaît, crée, met à jour et contrôle chaque sorte de skill, avec l'outil qui le fait.

**Pourquoi chez un client.** Chez un client, tu travailles dans les deux mondes à la fois : sa factory te sert à construire, son conteneur tourne seul. Si une pièce n'a pas la même forme des deux côtés, ce que tu apprends dans la factory ne descend pas dans le conteneur. Le miroir te dit, pièce par pièce, où passer une chose d'un monde à l'autre.

## L'idée

Matthieu : « la factory doit être le miroir de l'agentic container ».

Chaque pièce existe des deux côtés. La factory, sous Opus, avec ses scripts et des agents polymorphiques, garde l'inconnu. Le container, sous Sonnet, avec des workflows déterministes, prend ce qui se répète. Une même pièce a donc deux formes : sa forme de factory et sa forme de container.

## Les pièces partagées

| Pièce | Dans la factory | Dans le container |
|---|---|---|
| De l'intention au skill | La recherche de skills, que le modèle confirme | Le catalogue d'intentions, sans modèle |
| Skill | Un dossier au KMS | Un skill épinglé à une révision |
| Guardrail | Des fichiers joués par les hooks | Des réglages joués par le logiciel |
| Agent | Un canal, un modèle, des skills actifs | Un fichier de la version du moteur |
| Workflow | Les playlists, les tâches, les scripts | La campagne et sa séquence |
| Flow | Une réponse passe toujours par un modèle | Une sous-séquence sans agent |
| Règle | Les phrases de la doctrine | Des règles jouées par le logiciel |
| Suggestion | Les brouillons dans tpb-approval | Le brouillon et son sort |
| Mémoire | Les mémoires de COGS et les dossiers d'initiative | Les pages de l'espace de l'instance |
| Amélioration | Le dream de COGS | Le dream du conteneur |
| Passage de main | Le SUPERVISOR et ses cartes | Le passage de main unique de l'instance |
| Identité | L'agent agit avec les droits d'une personne | L'identité de service de l'instance |
| Context priming | L'agent fait sa reconnaissance | Les nœuds déterministes avant l'agent |
| Mesure | Les comptes et leur régime | Le coût par trace |

La phase n'existe que dans le container : la factory est notre atelier, et tout y est réel.

## Les deux sortes de skills, outillées

La leçon 3 a posé les deux sortes. Le miroir les outille de bout en bout :

| Geste | L'outil | Ce qu'il fait |
|---|---|---|
| Reconnaître la sorte | `python3 -m tpb_sdk.skills kind <handle>` | Il lit la forme du dossier : un fichier d'intentions et aucun code font un skill du container. |
| Créer un skill de la factory | le skill `skill-authoring` | Il écrit un dossier long, avec ses scripts. |
| Créer des skills du container | le skill `create-container-skill` | Il éclate un skill de la factory en petits skills d'un seul cas, puis les fait passer une épreuve rejouée. |
| Mettre à jour | le skill `update-skill` | Il lit la sorte, puis il applique l'épreuve de cette sorte : la ligue pour la factory, le rejeu en ombre pour le container. |
| Tenir la règle | le check `container_skill_shape` de tpb-entropy | Il refuse une procédure de conteneur avec du code ou sans intentions. |

Un skill du container n'a pas de code, son en-tête porte seulement son nom et sa description, et ses intentions sont complètes. Son texte se juge par l'épreuve rejouée, jamais par ses titres.

## Exemple : une règle de remboursement

Dans la factory, la règle « on ne rembourse pas au-delà de 50 € sans validation » est une phrase de la doctrine, que l'agent lit et respecte. Dans le container, la même règle est jouée par le logiciel : une réponse qui propose plus de 50 € part en brouillon, quel que soit l'agent. C'est la même pièce, une règle, sous ses deux formes. Quand la phrase revient souvent dans la factory, elle descend : elle devient un guardrail, puis une règle du conteneur.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un miroir : chaque pièce a ses deux formes | Deux mondes conçus à part, chacun avec ses pièces | Ce qui est appris dans la factory descend dans le container pièce par pièce, sans traduction. Le coût : chaque pièce doit exister des deux côtés, et chaque écart est un trou à combler. |
| Un outil par geste sur les skills | Un seul outil qui crée et met à jour toutes les sortes | Chaque sorte a son épreuve : la ligue pour l'une, le rejeu en ombre pour l'autre. Le coût : quatre outils à connaître. |
| Un check de tpb-entropy tient la forme d'un skill du container | Une relecture humaine de chaque skill | Le check lit tous les skills à chaque passage, sans oubli. Le coût : un check à tenir juste quand la forme évolue. |

## Exercice

Choisis trois pièces du tableau. Pour chacune, écris en une phrase ce qu'elle devient quand un cas descend de la factory vers le container.

## À retenir

- La factory est le miroir du container : chaque pièce a sa forme de factory et sa forme de container.
- La sorte d'un skill se lit dans sa forme, et un outil existe pour chaque geste : reconnaître, créer, mettre à jour, contrôler.
- La phase n'existe que dans le container.

Source : [le miroir entre l'agentic factory et l'agentic container](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/7-le-miroir-factory-container.md), parties « L'idée en une phrase » et « Les deux sortes de skills ».
