# Le miroir entre l'agentic factory et l'agentic container : l'état de chaque pièce

Copie du document de la voie node-1 (commit `306b129f6b` du dépôt tpb-plans, dossier `cross-repo/2026-12-06_les-containers-par-organisation-container-supervisor-humain/`), gardée telle quelle pour le cours 6, partie 3, leçons 6 à 8.

Voie 🧬 node-1 (`0cad85ad`), plan 13 de cette initiative. État au 07/12/2026 vers 16:30 UTC.

La carte des deux mondes est la section 4 de
[l'étude de l'ERD](for_user/2026-12-06_l-erd-du-conteneur-agentique-sa-page-et-les-deux-mondes-usine-polymorphe-et-saas-agentique.md).
Elle nomme les pièces que les deux mondes partagent, ce que chacun fait de chaque pièce, et le trou de chaque côté. Ce document dit où en
est chaque trou :
- **comblé** : avec ses commits ;
- **en cours** : avec ce qui manque ;
- **ouvert** : avec le plan ou la décision qui le porte.

## L'idée en une phrase

Matthieu, 07/12 10:41 UTC : « la factory doit être le miroir de l'agentic container ». Chaque pièce existe des deux côtés. La factory
(Opus, avec ses scripts, polymorphe) garde l'inconnu. Le container (Sonnet, avec des workflows, déterministe) prend ce qui se répète.

## Les deux sortes de skills (K1 à K3)

| Question | Réponse | État |
|---|---|---|
| Quelles sont les deux sortes ? | Un **skill de la factory** est lu par Opus, avec ses scripts. Un **skill du container** est court, choisi par intention et lu par Sonnet dans un workflow. | comblé (doctrine § 22) |
| Comment reconnaît-on la sorte ? | Par la forme du dossier : un `skill-intents.json` et **aucun code** font un skill du container. Un skill de la factory peut aussi porter des intentions (`initiative` en porte). | comblé : tpb-sdk `6acee492eff4` (`python3 -m tpb_sdk.skills kind <handle>`) |
| Qui crée chaque sorte ? | `skill-authoring` crée un skill de la factory. `create-container-skill` en éclate un en petits skills d'un seul cas, sur le modèle de PXP, puis les fait passer une épreuve rejouée. | comblé : skills `skill-authoring` et `create-container-skill` |
| Qui met à jour ? | `update-skill`, qui lit la sorte et applique l'épreuve de cette sorte : `validate.py` et la ligue pour la factory, le rejeu en ombre pour le container. | comblé : skill `update-skill` |
| Quelle est la forme d'un skill du container ? | Pas de code, un frontmatter réduit à `name` et `description`, et des intentions complètes. Un fichier d'intentions vide est permis : genai donne alors une intention implicite (handle et description). Le texte se juge par l'épreuve, jamais par ses titres. | comblé : les 110 skills de conteneur du miroir passent `create-container-skill verifier` |
| Qui tient la règle ? | Le check `container_skill_shape` de tpb-entropy : une procédure de conteneur sans code et avec ses intentions, et un agent Sonnet de moteur qui ne cite pas de skill de la factory hors de sa version. Les skills propres d'un moteur (son passage de main) sont ses actions, pas des procédures. | comblé : tpb-entropy `676c2ef3`, à 0 sur le miroir |

## Les pièces, une par une

| Pièce | La factory | Le container | Le trou | État |
|---|---|---|---|---|
| **De l'intention au skill** | La recherche de `using-skills`, que le modèle confirme | Le catalogue d'intentions, sans modèle | La factory ne lisait pas les intentions, et rien ne mesurait si le premier résultat était le bon | **en cours** : la recherche lit les intentions (skill `using-skills`), et le rang du skill activé s'enregistre (tpb-cogs `03ace0a507`, COGS 19.25.0). Il reste à lire la mesure : le premier résultat doit être le bon dans 90 % des cas |
| **Skill** | Un dossier au KMS, noté par la ligue | Un skill épinglé à une révision | Le container n'a pas de ligue, et la factory n'épingle pas | **ouvert** : le design des ligues du 06/12. `kind_of` donne déjà la sorte à la ligue |
| **Guardrail** | Des fichiers joués par les hooks | Des réglages joués par le logiciel | Le container ne rattache pas un guardrail à un skill, et aucun des deux n'a de stade « petit modèle » | **ouvert** : Q3 (le guardrail appartient au skill) et les quatre stades de la partie 5 de l'étude |
| **Retour sur un guardrail** | Un fichier écrit par `retour_guardrail.py` | Le feedback `guardrail_verdict` sur une trace | Deux chemins pour le même fait | **en cours** (plan 13.1). Faits : genai `d7dc61bf` (le producteur `agent`, l'entrée jugée) et `f9338b2f` (la liste par guardrail, migration 122) ; tpb-cogs `cc2e53924` et `0867ed9a6` (l'outil `create_guardrail_verdict`), puis `668b336848` (le verdict attend la fin du tour, migration 215, dans COGS 19.25.1). Reste : basculer `retour_guardrail.py`, puis prouver un vrai verdict enregistré en fin de tour. L'historique des 3 504 retours ne migre pas : il n'a pas de trace de cas |
| **Agent** | Un canal, un modèle, des skills actifs | Un fichier de la version | Pas d'interface commune | **comblé** (plan 10) : `AgentProfileSchema` sert la version et le canal (genai `5fbdc157`, tpb-cogs `9bcd24b7c4`, clos en `fb1b175f80`) |
| **Workflow** | Les playlists, les tâches, les scripts | La campagne et sa séquence | La factory n'a pas de graphe : ses orchestrateurs sont des agents | **ouvert** : plan 17 (l'usine en mode conteneur) |
| **Flow** | Une réponse passe toujours par un modèle | Une sous-séquence sans agent | Pas de flow dans la factory | **ouvert** : plan 17 |
| **Rules** | Les phrases de la doctrine | Des règles jouées par le logiciel | Aucune règle jouée hors des guardrails | **ouvert** : une phrase qui se répète devient un guardrail, puis une règle |
| **Suggestions** | Les brouillons dans tpb-approval | Le brouillon et `draft_outcome` | Le sort d'un brouillon de la factory n'est pas mesuré | **ouvert** : plan 16 (le tri), qui touche les mêmes brouillons |
| **Mémoire et connaissance** | Les mémoires de COGS et les dossiers d'initiative | Les pages de l'espace de l'instance | Deux magasins | **ouvert** : la question 4 du deep dive « Capitaliser dans les skills » |
| **Amélioration (le dream)** | Le dream de COGS, `update-skill` | Le dream du conteneur et ses améliorations | Le dream de la factory ne met pas les skills à jour | **ouvert** : le plan 05 du même deep dive |
| **Passage de main** | Le SUPERVISOR, les cartes | Le passage de main unique | Un conteneur client n'escalade pas encore vers l'atelier | **ouvert** : plan 14 (un conteneur sans procédure passe la main) |
| **Identité et droits** | L'agent agit avec les droits de Matthieu | L'identité de service de l'instance | Pas de droits délégués | **ouvert** : l'échange de jetons, qui touche le cœur sécurité du bastion (« go bastion ») |
| **Phase** | Tout est réel | Le plafond de phase | — | **sans objet** : la factory est notre atelier |
| **Context priming** | L'agent fait sa reconnaissance | Les nœuds déterministes avant l'agent | Pas de script d'amorce dans la factory | **ouvert** : les amorces existent des deux côtés (`amorce/`), mais rien ne les produit encore par la répétition |
| **Mesure et coût** | Les comptes, le régime | Le coût par trace | Le coût d'un travail de la factory n'est pas rattaché à son skill | **en cours** : chaque activation enregistre déjà son skill et son rang de recherche ; le coût par skill reste ouvert |

## Ce que les autres chantiers ont ajouté au miroir

| Point | État |
|---|---|
| **Le contrat de thème du SDK React** (relevé par 💶 sur le bastion) : les composants lisent des variables de Tailwind v4, et neuf hôtes en Tailwind v3 ne les définissaient pas | **comblé** : tpb-sdk-react 44.3.0 publie le pont (tpb-sdk `382429177`), les neuf hôtes l'importent (approval `b5107919`, ats `48d676d`, bastion `14f8f37b1`, enrichment `66b2b10a`, kms `599486a4`, lrm `046ebb86`, sales `a31349d` puis `1cc36a2`, scheduler `0c9d363c`, utils `15ea685`), et le check `sdk_react_tailwind_v3_host_without_the_color_bridge` le tient (tpb-entropy `fdad3698`) |
| **L'épreuve compare tout ce qu'un agent produit** (relevé par 🔑 sur Gorgias) : la réponse, la note interne, les étiquettes | **ouvert** : l'épreuve des deux sortes de skills suit cette règle (`ourWrittenSide` du banc de Gorgias) |

## Les décisions prises en route

Elles sont écrites, avec leur raison, dans `for_user/2026-12-07_les-decisions-du-chantier-principal.md` (décisions 9 à 14).
