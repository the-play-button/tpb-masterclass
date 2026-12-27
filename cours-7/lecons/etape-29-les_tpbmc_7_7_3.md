# Exercice : lire la page d'un moteur et en tirer le travail de la semaine

**Ce que tu sauras faire.** Partir d'une vue d'ensemble réelle et écrire la liste ordonnée des gestes qu'elle demande : adoptions, installations à finir, décisions d'amélioration, demandes d'accès. Dire pour chaque geste qui le fait et ce qui le prouve.

**Pourquoi chez un client.** La page d'un moteur ne sert à rien si on la regarde sans agir. Un FDE de TPB la lit chaque semaine et repart avec des gestes datés pour chaque client du domaine. Cet exercice t'apprend à faire cette lecture vite et dans le bon ordre, celui du risque.

## La page à lire

Voici la vue d'ensemble du moteur de recouvrement client, telle qu'un opérateur la lit un lundi matin.

**La description.** Recouvrement client : rapproche les paiements reçus, prépare les relances de ce qui reste dû, apprend du sort de chaque brouillon.

**Les tuiles.**

| Tuile | Valeur |
|---|---|
| Instances | 8 |
| Sur la version la plus récente (v14) | 3 |
| Versions | 14 |
| Instances hors de portée | 1 |

**Par version.** Version 14 : 3 instances. Version 13 : 4 instances. Version 11 : 1 instance.

**Les humains de la boucle.**

| Instance | Architecte de l'entreprise · accès de l'auteur | Approver |
|---|---|---|
| holding-a-receivables | holding A · opération | Approver la responsable comptable · messaging · répond en 480 min |
| marque-b-receivables | marque B · lecture | Approver le directeur financier · approval · répond en 240 min |
| marque-c-receivables | marque C · lecture | Aucun approver : rien ne part sans lui. |
| distributeur-d-receivables | distributeur D · aucun | Approver l'assistante de gestion · messaging · répond en 1 440 min |
| … | … | … |

**L'onglet Versions.** La version 14 a pour politique `maxPhase: draft`, disponibilité `available`. La version 13 : `live`, `available`. La version 11 : `live`, `superseded`.

**L'onglet Amélioration.** Trois propositions : « écrire la référence de la facture dans l'objet de chaque relance » (niveau `engine`, source `review`, vue chez 4 organisations) ; « relancer le distributeur D par courrier papier » (niveau `configuration`, source `handover`) ; « ne pas relancer en août » (niveau `engine`, source `dream`, vue chez 1 organisation).

## La consigne

1. Classe les gestes de la semaine par ordre de risque, du plus urgent au moins urgent.
2. Pour chaque geste, dis qui le fait (un opérateur, le FDE, le client) et ce qui prouvera qu'il est fait.
3. Dis quelles instances ne doivent pas adopter la version 14 cette semaine, et pourquoi.
4. Décide chacune des trois améliorations : garder, attendre ou retirer.

## Corrigé

**1 et 2. Les gestes, par risque.**

1. **L'instance sur la version 11.** Sa version est `superseded` : elle tourne encore, mais elle ne reçoit plus rien, et elle porte peut-être encore des réglages d'avant les renommages. Elle adopte la version 13 (la plus récente en `live`). Qui : un opérateur, par l'outil d'adoption, qui consent dans le même geste ce que l'adoption retire. Preuve : sa ligne passe en version 13, et ses consentements se relisent tous disponibles.
2. **marque-c sans approver.** Ses relances préparées n'ont personne pour les relire : rien ne part. Qui : le FDE, avec l'architecte de marque C. Preuve : la ligne affiche un approver, sa surface et son délai.
3. **distributeur-d avec un délai de 1 440 minutes.** Un jour entier pour répondre, sur une relance : acceptable, mais à vérifier avec le client. Qui : le FDE. Preuve : le délai réglé correspond à ce que le client tient vraiment, mesuré sur ses réponses passées.
4. **L'instance hors de portée.** Rien à faire : c'est le choix de son propriétaire. On le note, on ne le contourne pas.

**3. La version 14.** Elle est plafonnée en `draft`. Les instances déjà `live` sur la version 13 ne l'adoptent pas cette semaine : l'adoption baisserait leur plafond, et elle serait refusée. La version 14 doit d'abord faire ses preuves : le rejeu à blanc de chacun de ses nœuds d'agent, sur une réplique d'une instance réelle. Ensuite seulement, sa politique monte en `live`, et les instances adoptent.

**4. Les améliorations.**

- La référence de facture dans l'objet : **garder**. Niveau `engine`, vue chez quatre organisations, née de corrections d'approvers : c'est exactement ce qui doit descendre. Elle part dans la source du moteur, pour la version 15.
- Le courrier papier pour le distributeur D : **garder**, au niveau `configuration`. Elle concerne une seule organisation ; la factory miroir l'écrit sur l'instance.
- Ne pas relancer en août : **attendre**. Une seule organisation, une source `dream`. Une règle tirée d'un seul cas encode une exception : on attend d'autres cas, ou on la propose au niveau `configuration` pour cette organisation seule.

## Ce qu'on retient

L'ordre de lecture suit le risque : une version remplacée, une installation sans approver, un délai mal réglé, puis les améliorations. Chaque geste a son porteur et sa preuve, et aucune instance ne recule pour finir une adoption.
