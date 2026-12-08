# D'où viennent les messages : toutes les boîtes, WhatsApp, les shared mailboxes

**Ce que tu sauras faire.** Dire de quelles sources naît un ticket. Dire à quelle organisation appartient un message, et pourquoi il la garde jusqu'à sa réponse. Dire quel flux reste hors des conteneurs.

**Pourquoi chez un client.** Le premier geste d'une installation est de brancher les boîtes du client. Si tu oublies sa boîte partagée de la comptabilité ou son WhatsApp, le conteneur ne voit pas la moitié de ses demandes, et le client croit que le produit ne marche pas. Le FDE qui connaît les sources les branche toutes dès le premier jour.

Cette partie suit un message, de son arrivée à sa réponse. Elle commence par la source.

## Un ticket naît de n'importe quel message

Un ticket naît de **toutes les boîtes**. Un message peut venir :

- d'une boîte e-mail d'une personne (Gmail ou Microsoft 365) ;
- d'une **shared mailbox**, une boîte partagée par une équipe (par exemple la boîte de la comptabilité de WGE) ;
- d'un message **WhatsApp** reçu ;
- d'un SMS ;
- des propres messages WhatsApp du dirigeant.

Il n'y a pas de formulaire de ticket à remplir. Le client écrit comme il écrit déjà, là où il écrit déjà. C'est au produit de reconnaître le ticket.

## Une boîte appartient à une organisation

Chaque boîte branchée appartient à une organisation au bastion (TPB, WGE, PXP, KOMDAN…). Le message garde cette organisation tout au long du flux. Un conteneur agentique de WGE ne voit jamais un message de PXP.

## Ce qui reste hors du flux

Les messages personnels de Matthieu au SUPERVISOR restent hors des conteneurs agentiques : c'est le flux de l'usine (partie 3). Tout le reste entre par le tri.

## Exemple : une PME de distribution

Une PME a trois boîtes : celle du dirigeant, la boîte partagée « commandes » et la boîte partagée « compta ». Ses clients lui écrivent aussi sur WhatsApp. Le FDE branche les quatre sources dans l'organisation de la PME. Un client écrit sur WhatsApp « ma commande n'est pas arrivée » : le message entre dans le tri, avec l'organisation de la PME, comme un e-mail l'aurait fait.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un ticket naît de n'importe quel message | Un formulaire ou un portail de tickets | Le client n'apprend rien et ne change pas ses habitudes ; aucune demande ne se perd hors du portail. Le coût : le produit doit reconnaître un ticket dans un message libre, y compris le bruit. |
| Chaque boîte appartient à une organisation | Une boîte commune, triée ensuite par client | Un message ne peut pas fuir vers une autre organisation : la frontière est posée à la source. Le coût : chaque boîte se branche dans la bonne organisation, au bastion. |
| Le flux de l'usine reste à part | Les messages de Matthieu passent aussi par le tri | Le SUPERVISOR reçoit l'inconnu, pas le flux d'un client. Le coût : deux portes d'entrée à tenir. |

## Exercice

Un client te dit : « Nos clients nous écrivent par e-mail, par WhatsApp et par le chat de notre site. » Liste les sources que tu branches, et celle pour laquelle tu dois vérifier qu'un connecteur existe.

## À retenir

- Un ticket naît de n'importe quel message : e-mail, shared mailbox, WhatsApp, SMS.
- Le client n'apprend rien de nouveau : il écrit là où il écrit déjà.
- Chaque message garde l'organisation de sa boîte.

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Le flux cible d'un ticket ».
