# L'approver dans l'ERD : sa surface, son délai, ses confirmations

**Ce que tu sauras faire.** Écrire la surface de rôle d'un approver : sa surface, son titulaire, son délai. Écrire la confirmation d'une action : le rôle qui confirme et sa condition. Dire ce qui se passe quand l'approver ne répond pas dans son délai, et pourquoi c'est le bon comportement.

**Pourquoi chez un client.** L'approver est le réglage le plus sensible d'une installation. Trop de confirmations, et l'approver se noie : les cas attendent, le client trouve le conteneur lent. Trop peu, et un geste coûteux part sans personne. Le FDE règle avec le client ce qui demande vraiment une décision, et à qui.

## La surface de rôle : `RoleSurface`

Une instance atteint son approver par une surface. Elle porte quatre champs.

| Champ | Valeurs | Sens |
|---|---|---|
| `role` | `approver` | le seul rôle qui a une surface |
| `surface` | `approval`, `messaging`, `cogs` | une carte dans TPB Approvals, un message, un canal de COGS |
| `holder` | une personne, un agent ou un workflow, par son identité au bastion | qui tient le rôle |
| `answerWithinMinutes` | un nombre entier | le délai de réponse ; passé ce délai, la demande expire et l'action ne part pas |

Une instance a au plus une surface par rôle. C'est pour cela que la migration du retrait a supprimé une surface `reviewer` quand l'instance avait déjà une surface `approver`, au lieu de créer un doublon.

Quelle surface choisir ? `approval` est le choix par défaut : une carte avec ses trois rubriques et ses boutons, lisible sur téléphone, qui garde la décision. `messaging` sert quand l'approver vit dans sa boîte (un brouillon placé dans la boîte de son expéditeur, comme pour les relances). `cogs` sert quand l'approver est un agent ou une personne qui travaille dans COGS.

## La confirmation d'une action : `ActionConfirmation`

Une action peut demander une confirmation avant de partir. Le contrat a deux formes :

- `none` : l'action part sans confirmation ;
- `role` : un rôle de la boucle doit confirmer, quand une condition est vraie. Le rôle est `requester` ou `approver`. La condition est une expression CEL sur le cas ; vide, elle vaut toujours.

Exemples :

| Action | Confirmation | Pourquoi |
|---|---|---|
| Lire le suivi d'un colis | `none` | une lecture ne change rien |
| Annuler une commande | `role: requester`, sans condition | la cliente doit dire oui avant qu'on annule |
| Rembourser | `role: approver`, condition `parameters.amount > 100` | au-delà de 100 €, la responsable décide |
| Créer un fournisseur | `role: approver`, sans condition | la règle de l'organisation l'impose toujours |

La manière d'atteindre le rôle (la conversation pour la personne qui demande, TPB Approvals pour l'approver) n'est jamais écrite dans l'action. Elle vient de la surface de l'instance. Une même version de moteur sert ainsi des organisations qui atteignent leur approver de façons différentes.

## Le délai qui expire

Quand le délai passe sans réponse, la demande expire et l'action ne part pas. Le cas reste ouvert, avec son issue, et il revient à la factory miroir ou à une personne.

C'est voulu. L'alternative (l'action part si personne ne dit non) transforme le silence en accord. Un approver en congé autoriserait sans le savoir tous les remboursements de la semaine. Une demande qui expire est visible : on la compte, on voit que l'approver est débordé, on ajuste le délai, le seuil ou le titulaire.

## Le retour de l'approver

Chaque décision de l'approver est un retour de producteur `approver`. Une confirmation acceptée, refusée ou expirée est un signal. Un brouillon corrigé garde son écart. Ces retours mesurent la qualité du conteneur du point de vue de la personne qui connaît le mieux le métier.

## Régler le bon seuil

Un exemple réel montre l'équilibre. Un conteneur de support confirmait tout remboursement. L'approver recevait quarante cartes par jour, dont trente-cinq de moins de 20 €. Il validait tout sans lire. Le seuil a été remonté à 50 € : huit cartes par jour, toutes lues. Le nombre de remboursements contestés n'a pas bougé. Le bon seuil n'est pas le plus bas : c'est celui où chaque carte reçoit une vraie décision.

## L'alternative, et son coût

On pourrait écrire la confirmation dans le texte du skill (« demande l'accord de la responsable avant de rembourser »). C'est simple. Mais un texte ne garantit rien : un agent peut l'oublier, et rien ne bloque l'action. La confirmation écrite dans l'action est appliquée par le runtime, à chaque appel. Elle coûte un champ de plus dans l'action. Elle rend la règle impossible à contourner.

## Exercice

Un conteneur de comptabilité paie des factures fournisseurs.

1. Écris la confirmation de l'action « payer » : rôle et condition, pour une organisation qui veut valider tout paiement de plus de 5 000 €, et tout paiement à un fournisseur créé depuis moins de 30 jours.
2. Choisis la surface de l'approver, et un délai cohérent avec un paiement à échéance.
3. Dis ce qui arrive à une facture dont la demande expire la veille de son échéance, et qui doit agir.
