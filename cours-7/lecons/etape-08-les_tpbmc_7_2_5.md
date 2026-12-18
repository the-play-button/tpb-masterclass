# Exercice : suivre trois cas qui montent

**Ce que tu sauras faire.** Dérouler un cas réel du conteneur jusqu'à la personne qui décide, étage par étage. Pour chaque étage, écrire ce qu'il lit, ce qu'il écrit, et qui agit. Repérer à quel étage un cas aurait pu s'arrêter.

**Pourquoi chez un client.** Pendant une revue avec un client, tu ouvres ses traces de la semaine et tu expliques ce qui est sorti du conteneur, pourquoi, et ce qui a été fait. Cet exercice t'entraîne à cette lecture. Il t'apprend aussi à voir, dans chaque cas sorti, l'amélioration qui l'aurait gardé dans le conteneur.

## La consigne

Pour chacun des trois cas, remplis ce tableau :

| Étage | Question |
|---|---|
| Le conteneur | Quelle intention ? Quel lien d'intention ? Quelle classe de handover, et quelle phrase ? |
| Le SUPERVISOR | À quelle factory miroir route-t-il la trace ? |
| La factory miroir | Quelle issue ? Quels gestes ? Quel coût probable ? |
| L'approver | Reçoit-il une carte ? Laquelle, avec quelle recommandation ? |
| L'amélioration | Quel niveau (`engine` ou `configuration`) ? Ou quelle raison de ne pas en faire ? |

## Cas 1 : un support de mode, une adresse à changer

Une cliente écrit deux heures après sa commande : elle s'est trompée de numéro de rue et demande de corriger l'adresse. Le conteneur reconnaît l'intention `order::change_address`. L'organisation a lié cette intention au skill « modifier une commande », mais ce skill ne sait changer qu'une commande non encore préparée. Celle-ci est déjà en préparation chez le logisticien, et l'outil du logisticien n'expose pas de modification d'adresse.

## Cas 2 : une comptabilité, un fournisseur inconnu

Le conteneur de comptabilité reçoit une facture d'un nouveau fournisseur, en livres sterling, pour un abonnement logiciel. Il sait lire la facture et proposer une écriture, mais il ne trouve aucun compte de charge associé à ce fournisseur, et la règle de l'organisation interdit de créer un fournisseur sans validation.

## Cas 3 : un recouvrement, une menace

Un débiteur répond à une relance par un message agressif et annonce qu'il saisit un avocat. Le conteneur reconnaît une contestation, mais le ton et la menace d'action en justice relèvent par nature d'une personne.

## Corrigé

**Cas 1.** Le conteneur : intention `order::change_address`, liée, mais le geste n'existe pas dans l'outil. Classe `missing_capability`. Phrase : « La cliente demande de changer le numéro de rue de sa commande, passée il y a deux heures ; la commande est en préparation chez le logisticien ; son API ne permet pas de modifier l'adresse d'une commande en préparation. » Le SUPERVISOR route la trace à la factory miroir du support de cette organisation. La factory écrit au logisticien par la messagerie de l'organisation, mais c'est un message sortant : elle prépare un brouillon et une carte. Issue `handed_to_person`, gestes `draft` et `approval_card`. L'approver reçoit la carte : « Envoyer ce message au logisticien pour corriger l'adresse ? Recommandation : Oui. » Amélioration au niveau `engine` si le logisticien sert plusieurs organisations (ajouter l'outil quand son API le permettra, ou une procédure standard de demande au logisticien), sinon `configuration`.

**Cas 2.** Classe `out_of_policy` : l'outil peut créer le fournisseur, la règle l'interdit sans validation. Phrase : « Facture d'un nouveau fournisseur de logiciel en livres sterling ; aucun compte de charge associé ; la règle de l'organisation interdit de créer un fournisseur sans validation. » La factory miroir de la comptabilité propose le fournisseur, son compte de charge et l'écriture convertie. Elle ne crée rien : issue `handed_to_person`, carte à l'approver. Amélioration `configuration` : une règle de l'organisation qui dit quel compte prend un abonnement logiciel, pour que le prochain fournisseur de ce genre soit proposé complet.

**Cas 3.** Classe `human_only`. Phrase : « Le débiteur conteste la relance et annonce une action en justice ; le ton est agressif ; aucune réponse automatique ne convient. » La factory miroir arrête les relances de ce débiteur (un geste `tpb_command`), prépare un résumé du dossier et une proposition de réponse. Issue `handed_to_person`. Pas d'amélioration du moteur : `noImprovementReason` dit qu'un cas qui menace d'une action en justice doit toujours sortir du conteneur. C'est une bonne raison : certains cas ne doivent jamais descendre.

## Ce qu'on retient

Dans les trois cas, le conteneur s'est arrêté au bon moment, avec une phrase qui suffit à commencer. La factory n'a rien recherché. L'approver a reçu une décision, pas une question. Et deux cas sur trois laissent une amélioration : c'est cette part qui fait baisser le coût du client semaine après semaine.
