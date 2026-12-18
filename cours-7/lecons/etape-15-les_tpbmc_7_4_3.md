# Le catalogue et la configuration : ce que la plateforme fournit, ce que l'organisation règle

**Ce que tu sauras faire.** Distinguer ce qu'une organisation reçoit du catalogue de la plateforme et ce qu'elle règle elle-même. Lire les réglages d'une instance contre le contrat de sa version. Dire comment une intention du catalogue devient un travail de l'instance, par un lien d'intention, un skill et une action.

**Pourquoi chez un client.** Pendant l'installation, le client règle son conteneur. Il doit savoir ce qu'il peut régler (son ton, ses plafonds, ses équipes, ses skills) et ce qu'il reçoit tel quel (les intentions du domaine, les recettes de règles). Un FDE qui mélange les deux fait régler au client des choses que la plateforme écrase, ou lui cache des réglages qu'il pourrait changer seul.

## Le catalogue : un vocabulaire commun

Le catalogue de la plateforme est commun à toutes les organisations. Il sert de vocabulaire.

**Les intentions.** Une intention (`INTENT`) dit ce que veut un message : `order::refund`, `invoice::duplicate`, `subscription::cancel`. Elle a un domaine, une définition et des exemples. La liste est fermée et partagée : deux organisations du même domaine reconnaissent les mêmes intentions. C'est ce qui permet de comparer leurs conteneurs, et de faire descendre une amélioration dans le moteur pour tous.

**Les recettes de règles.** Une recette (`RULE_RECIPE`) est une règle type qu'une organisation peut adopter : un plafond de remboursement, une fenêtre d'horaires, une source interdite. L'organisation remplit ses valeurs.

**Les limites et les langues.** Les limites de la plateforme (`PLATFORM_LIMIT`) et les langues servies (`PLATFORM_LOCALE`).

**Les modèles.** Des modèles de skills, de guidances et d'articles : un point de départ qu'une organisation copie et adapte.

**Les comptes de runtime.** Les comptes Claude et Codex qui font tourner les agents, et leurs relevés d'usage : la plateforme les choisit, l'organisation ne les voit pas.

## La configuration : ce que l'organisation règle

**Les réglages** (`STORE_CONFIGURATION`). Le périmètre, le ton, le handover (dont `recipientRole`, l'équipe qui reçoit un cas passé), les canaux, la phase. Chaque réglage est jugé contre le **contrat des réglages** de la version que suit l'instance : un JSON Schema publié avec la version. Un réglage hors contrat est refusé. Un moteur peut aussi verrouiller certains réglages dans ses valeurs par défaut : l'organisation les lit, mais ne les change pas.

Exemple : le moteur de recouvrement publie dans son contrat un réglage `approverLanguage` (la langue des cartes envoyées à l'approver). Une organisation le règle à `fr`. Si une version neuve renomme ce réglage, l'adoption écrit le nouveau nom avec la même valeur. Sinon, le script qui lit le réglage ne trouverait plus rien.

**Les skills de l'organisation** (`SKILL`). Une organisation peut ajouter ses propres skills : une procédure propre à son métier, que le moteur n'a pas. Un skill porte ses intentions (`SKILL_INTENT`) et ses traductions.

**Les liens d'intention** (`INTENT_LINK`). Pour chaque intention du catalogue, l'organisation dit ce qu'elle en fait :

| État | Sens | Effet |
|---|---|---|
| `linked` | un skill de l'instance la sert | le conteneur traite le cas |
| `not_linked` | aucun choix encore | le conteneur passe la main (`no_procedure`) |
| `handover` | l'organisation veut que cette intention sorte toujours | le conteneur passe la main, par choix |

L'état `handover` est utile. Une organisation peut décider que toute demande de résiliation sort du conteneur, même si un skill sait la traiter : elle veut qu'une personne parle au client qui part.

**Les actions** (`ACTION`). Une action est l'usage d'un outil par l'instance : une opération qualifiée du catalogue (lire un suivi, créer un avoir), ses entrées calculées sur le cas, sa condition, sa confirmation, et l'identité sous laquelle elle agit (celle de l'instance ou celle de la personne qui appelle).

**Les règles et les garde-fous** (`RULE`, `RULE_SET`, `GUARDRAIL`). Ce que l'organisation interdit ou impose : une longueur maximale, une source interdite, une ouverture obligatoire.

**Les flows** (`FLOW`). Des chaînes d'étapes sans modèle, pour les cas assez simples pour ne pas demander d'agent.

**Les guidances et la connaissance** (`GUIDANCE`, `KNOWLEDGE_SOURCE`). Une guidance est un texte « quand, si, alors » donné à l'agent quand la situation correspond. Elle a une origine : `author` (écrite par l'auteur), `architect` (demandée par l'architecte de l'entreprise, avec ses mots et leur date) ou `learned` (apprise du dream, avec sa provenance). Les sources de connaissance sont les documents que l'instance peut lire.

## L'alternative, et son coût

On pourrait laisser chaque organisation définir ses propres intentions, librement. Elle les nommerait à sa façon. Mais deux organisations du même domaine ne parleraient plus la même langue : impossible de comparer leurs handovers, impossible de faire descendre une procédure dans le moteur pour toutes. Le catalogue fermé coûte un peu de souplesse. Il rend chaque amélioration partageable.

## Exercice

Une organisation de support veut :
- que son agent signe « L'équipe Service Client » ;
- que toute demande de résiliation parte à une personne ;
- qu'un remboursement de plus de 50 € attende sa responsable ;
- que l'agent lise sa FAQ interne.

Pour chaque souhait, nomme l'objet de la configuration qui le porte, et ce qu'on y écrit.
