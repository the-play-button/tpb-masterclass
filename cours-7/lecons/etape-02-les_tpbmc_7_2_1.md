# Le traitement monte : conteneur, factory miroir, approver

**Ce que tu sauras faire.** Suivre un cas que le conteneur ne sait pas traiter, du conteneur jusqu'à la personne qui décide. Nommer la trace qui le porte et ce que chaque étape y écrit.

**Pourquoi chez un client.** Un client demande : « que se passe-t-il quand l'agent ne sait pas ? ». La réponse décide de sa confiance. Un FDE qui répond « le cas va à la factory miroir de votre domaine, puis à votre approver si une personne doit décider » donne un chemin, pas une promesse.

## Le chemin, en trois étapes

1. **Le conteneur** reçoit le message, le reconnaît, puis le traite par une procédure de son instance. S'il n'a pas de procédure, ou pas le droit, ou pas la confiance, il écrit une **trace de cas `handover`** : sa phrase (pourquoi il passe la main) et sa classe (`no_procedure`, `missing_capability`, `missing_access`, `out_of_policy`, `low_confidence`, `human_only`). Le skill du socle qui l'écrit est `hand-over-to-the-factory-mirror`.
2. **La factory miroir** de l'organisation et du domaine reçoit la trace. Le SUPERVISOR la lui route ; il ne la traite pas. La factory miroir fait le geste elle-même, ou le prépare pour une personne, puis écrit son **traitement** sur la trace : son issue, ses gestes, son coût, et l'amélioration qu'elle en tire.
3. **L'approver** reçoit ce qu'une personne doit décider : une carte dans TPB Approvals. Un message qui part de la factory vers l'extérieur passe toujours par lui.

## Pourquoi la factory miroir n'est pas un rôle de la boucle

Un rôle de la boucle est une personne ou un agent qu'une instance atteint par une **surface** (une messagerie, une carte, un canal), avec un délai. La factory miroir ne s'atteint pas ainsi : chaque conteneur lui passe ses cas par la même trace, et le routage est le même pour tous. La mettre dans les rôles de la boucle créerait deux chemins pour le même cas. Un seul chemin, c'est une erreur visible.

## Exercice

Un client de la restauration reçoit une demande de privatisation que son conteneur ne sert pas. Écris la trace : sa phrase, sa classe, et ce que la factory miroir écrira dans son traitement si elle ajoute une procédure.
