# Les rôles dans l'ERD : l'approver, le handover, l'architecte, les opérateurs

**Ce que tu sauras faire.** Lire dans l'ERD où vit chaque personne de la boucle, et ce qui la représente : une surface, une trace, une origine, un groupe.

**Pourquoi chez un client.** Pendant l'installation, tu demandes au client qui décide pour son conteneur. Tu dois savoir ce que la version demande vraiment : un approver, pas un superviseur.

## Où vit chaque personne

| Personne | Dans l'ERD | Ce qu'elle y porte |
|---|---|---|
| L'approver | `RoleSurface` de l'instance, rôle `approver` | sa surface (`messaging`, `approval`, `cogs`), son identité au bastion, son délai de réponse |
| La personne qui a demandé | `ActionConfirmation`, rôle `requester` | elle accepte une action avant qu'elle parte, sans surface : la conversation l'atteint |
| La factory miroir | la trace `handover` et son `HandoverTreatment` | aucune surface ; le traitement écrit sur la trace |
| L'architecte d'une entreprise | `GuidanceOrigin`, origine `architect` ; l'accès de l'auteur (`authorAccess`) qu'il règle | ses mots et leur date, quand une guidance vient de sa demande |
| Le grand architecte | le groupe des opérateurs du moteur (`operatorsGroupId`) ; l'ouverture du moteur (`engineDisclosure`) | il change le moteur et ses versions |

## Les valeurs fermées

Un rôle de la boucle est `trigger`, `requester`, `approver` ou `recipient`. Une surface de rôle ne porte que l'approver. Un retour d'une personne a pour producteur `approver`. Une valeur hors de ces listes est refusée à l'écriture : c'est ce qui empêche un mot d'avant de revenir.

## Exercice

Un client veut que ses remboursements de plus de 100 € attendent l'accord de sa responsable. Écris la confirmation de l'action et la surface de rôle de son instance.
