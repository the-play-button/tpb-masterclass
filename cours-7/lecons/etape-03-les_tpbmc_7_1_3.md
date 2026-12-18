# Les mots d'aujourd'hui, et ce qui garde son nom

**Ce que tu sauras faire.** Donner pour chaque mot d'avant son mot d'aujourd'hui, dans le contrat, dans la page et à l'oral. Dire ce qui garde son nom malgré la ressemblance : le SUPERVISOR de la factory, le vocabulaire de TPB Approvals, les versions déjà publiées. Corriger un texte en choisissant le bon mot, pas le mot le plus proche.

**Pourquoi chez un client.** Le client entend tes mots, puis il les répète à son équipe. Si tu dis « votre superviseur recevra les cas difficiles », il nomme quelqu'un, et cette personne attend des messages qui n'arriveront jamais. Si tu dis « la factory miroir de votre domaine traite les cas que le conteneur passe ; votre approver décide quand une personne doit décider », il nomme la bonne personne pour le bon geste.

## La table des mots

| Mot d'avant | Mot d'aujourd'hui | Où on le lit | Ce qu'il nomme |
|---|---|---|---|
| le rôle `supervisor` d'un conteneur | **la factory miroir** | la trace `handover` et son traitement | la part de l'usine de TPB qui porte le même domaine pour la même organisation ; elle prend chaque handover, puis améliore le conteneur |
| `reviewer` | **`approver`** | `RoleSurface`, `ActionConfirmation`, le producteur d'un retour | la personne qui décide avant que le travail parte ; elle reçoit les cartes dans TPB Approvals |
| l'origine `supervisor` d'une guidance | **`architect`** | `GuidanceOrigin` | les mots d'une personne technique du client, avec leur date, quand une guidance vient de sa demande |
| `supervisorEmail` (recouvrement) | **`architectEmail`** | les réglages d'une instance | l'adresse de la personne technique du client |
| `reviewerRoles`, `reviewerLanguage`, `perReviewer` | **`approverRoles`, `approverLanguage`, `perApprover`** | les réglages d'une instance | les rôles, la langue et le découpage par personne qui décide |
| le skill `hand-over-to-the-supervisor` | **`hand-over-to-the-factory-mirror`** | le socle de chaque moteur | le skill qui écrit la trace `handover` |
| `handover.reviewerRole` (support) | **`handover.recipientRole`** | les réglages du moteur de support | l'équipe qui reçoit un cas passé |
| (pas de mot) | **le grand architecte** | le groupe des opérateurs d'un moteur | la personne qui change les moteurs et les instances |

## Ce qui garde son nom

Trois choses ressemblent aux mots d'avant et ne changent pas.

**Le SUPERVISOR de la factory.** Écrit en capitales, c'est le superagent de l'agentic factory. Il bat le rythme des orchestrateurs, il relaie la parole de l'humain, il route chaque handover vers la factory miroir de son organisation et de son domaine. Il ne traite pas le cas lui-même. Son type de tâche `supervisor`, ses comptes réservés et ses indicateurs gardent leur nom. La différence tient en une phrase : le rôle d'avant était une personne du client derrière un conteneur ; le SUPERVISOR est un agent de TPB au-dessus de toute l'usine.

**Le vocabulaire de TPB Approvals.** Dans l'application d'approbation, une carte est une « review », et la personne qui l'ouvre la « review ». Ces mots appartiennent à l'outil, pas au conteneur. L'approver d'un conteneur reçoit des cartes ; l'outil les appelle reviews. On ne renomme pas un outil pour aligner son vocabulaire sur un domaine qui l'utilise.

**Les instantanés.** Une version publiée d'un moteur est figée : le texte de ses skills et de ses agents garde ses 43 076 occurrences, et une version neuve le remplace. Une seule exception touche les versions stockées : les valeurs fermées que le contrat relit à chaque lecture (les rôles de la boucle, le rôle qui confirme une action). Une ligne qui porte une valeur que le contrat ne connaît plus ne se lit plus ; la migration les a donc réécrites, avec le code qui les lit. La partie 8 revient sur cette frontière. Une migration de base déjà appliquée ne se réécrit pas. Une copie gelée d'un moteur (un dossier marqué comme gelé, qu'un hook protège) ne change pas. Corriger ces instantanés serait mentir sur l'histoire : on les remplace, on ne les falsifie pas.

## Choisir le mot par le geste, pas par la ressemblance

Un texte d'avant ne se corrige pas par une substitution aveugle. On lit la phrase et on demande quel geste elle décrit.

- « Le cas passe au superviseur » décrit un **handover** : le mot juste est « la factory miroir ».
- « Le superviseur valide le remboursement » décrit une **décision avant le départ** : le mot juste est « l'approver ».
- « Le superviseur a demandé qu'on ne relance jamais le dimanche » décrit une **demande de changement** d'une personne technique du client : le mot juste est « l'architecte de l'entreprise », et la guidance née de cette demande a pour origine `architect`.
- « Le SUPERVISOR route le cas » décrit l'agent de la factory : la phrase ne change pas.

Une même phrase d'avant peut donc donner trois mots différents. C'est pour cela que le retrait a commencé par un inventaire classé, occurrence par occurrence, et non par un remplacement global.

## L'alternative, et son coût

On aurait pu garder un seul mot neuf pour tout, par exemple « superviseur humain ». C'est simple à écrire. C'est faux à l'usage : le geste du handover, celui de la décision et celui de la demande de changement n'ont ni la même personne, ni le même délai, ni la même surface. Un mot pour trois gestes recrée exactement l'ambiguïté qu'on retire.

## Exercice

Corrige chacune de ces phrases avec le mot d'aujourd'hui, et nomme le geste qu'elle décrit :

1. « Si l'agent ne trouve pas la commande, il transfère au superviseur. »
2. « Le reviewer accepte chaque avoir de plus de 200 €. »
3. « Le superviseur du client nous a demandé de toujours citer le numéro de contrat. »
4. « Le SUPERVISOR a routé douze handovers cette nuit. »
