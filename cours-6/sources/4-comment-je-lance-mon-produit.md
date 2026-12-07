# Comment je lance mon produit : l'agentic container pour Julien et Enguerrand

## En bref

- Nous vendons une organisation qui tourne sur ses containers de domaine, ses règles et son tri, sur des moteurs qui appartiennent à TPB.
- Le client règle ses instances et ses skills. TPB seul décide des moteurs, de leurs versions et de la roadmap.
- Un agent dédié, dans le container Product de TPB, reçoit chaque demande de capacité d'un client : il avance un élément déjà dans ta roadmap, ou il te passe la main.
- L'implémentation commence par la preuve et la mesure, puis la gouvernance du produit, puis une organisation cliente, et finit par le canal (Slack, Teams).
- Le produit, c'est tout : les containers, l'agentic factory, le superviseur donné au client et chaque surface où l'humain décide.
- Chaque ticket est budgété, parce qu'il se refacture. Tu vises 85 % de marge sur l'agentic container, comme Gorgias, et environ 50 % sur l'agentic factory. Un ticket de support nous coûte environ 0,14 $ : il doit passer sous 0,135 $ pour tenir 85 % au prix de Gorgias (0,90 $).
- Chaque conteneur a sa boucle de feedback : il pose les feedbacks pendant le travail, et son dream les prend en compte. Le Rêve du support est désactivé, pas supprimé, comme tu l'as demandé.
- Ce document te pose 28 décisions. Chacune porte ses options et ma recommandation.

## Ce qui a changé depuis la première passe

Tu as écrit le 06/12 à 19:02 UTC que la première passe manquait de profondeur. Trois erreurs sont corrigées :
1. **Le client ne décide pas du produit.** La première passe laissait une demande de client devenir un agent par l'atelier. Une demande de capacité passe désormais par ta roadmap et par son agent.
2. **Le canal n'est pas le sujet.** Slack et Teams sont la dernière couche et la plus légère. Le poids est dans la preuve, la gouvernance et l'identité.
3. **L'identité est plus avancée que je ne l'écrivais.** Le runtime sait déjà agir pour la personne qui lance l'exécution, et le ticket d'instance du bastion est en production. Il manque la preuve en dev et un lien : l'expéditeur vérifié d'un message doit devenir la personne pour qui l'exécution agit.

## Ce que nous vendons

**Le produit, c'est tout.** Tu l'as écrit le 06/12 : « contrairement à Gorgias, nous, ce qu'on va vendre, c'est une IA qui sait tout faire ». Gorgias ne vend que son agent de support. Nous vendons l'ensemble : les containers des domaines, l'agentic factory, le superviseur et toutes les surfaces où l'humain décide.

- **Le superviseur est donné au client.** Il travaille lui-même à mettre à jour les containers du client. Son coût est d'environ 20 fois celui d'un container, et tu l'acceptes : le client le paie pour que son agence se configure seule.
- **Chaque ticket a son budget, parce qu'il se refacture.** La marge visée est de 85 % sur le travail de l'agentic container, comme Gorgias, et d'environ 50 % sur le travail de l'agentic factory, qui coûte beaucoup plus cher.
- **Un client paie les domaines qu'il prend.** Un client qui n'a pris qu'Accounting ne fait que des demandes d'Accounting. Une demande ou un message qui irait vers un domaine qu'il n'a pas reçoit une proposition d'upsell, jamais un refus muet : « Vous n'avez pas accès. Par contre, on peut le faire. Vous pouvez souscrire à tel plan pour l'avoir. »

Une organisation cliente reçoit :
- **une instance par domaine** de son activité (Strategy, Lead sales, Customer sales, Delivery, Help desk, Accounting…), avec son premier cas et un passage de main pour tout le reste ;
- **le tri**, la porte d'entrée, qui range chaque message vers le container de son domaine ;
- **un front joignable**, l'« assistant » dont tu parlais : une campagne du domaine Strategy, qui reçoit les messages du dirigeant, les confie aux containers par le tri et rend le résultat ;
- **le superviseur**, qui reprend ce que les containers lui passent et met à jour leur configuration ;
- **tpb-approval**, la seule surface de validation.

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur et ses versions | TPB | Rien : il reçoit les versions. |
| La roadmap | TPB, et toi seul pour son contenu | Demander une capacité, voir l'état de sa demande. |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur. |
| L'espace de skills de son organisation | Le client | Écrire, épingler, retirer ses skills. |
| La phase de chaque instance | Toi aujourd'hui, le client demain, sur la preuve | Demander la montée. |
| Ses connexions | Le client, par le bastion | Consentir, retirer. |

## La roadmap et son agent

**Où vit la roadmap.** Aucune roadmap de produit structurée n'existe aujourd'hui : tes intentions vivent dans tes initiatives, tes ADR et tes messages. Le BC tasks porte déjà ce domaine, sur l'ERD du RDD : un projet de roadmap, ses livrables, et le lien vers Linear. Il n'y a aucune table nouvelle à créer.

**L'agent.** Le container Product de TPB existe déjà, en dry-run. Son premier cas devient « la demande de capacité ». Il respecte la règle « le logiciel ne lance jamais l'agentique » : il écrit sa décision, et le SUPERVISOR ouvre la voie de développement.

**Le routage des passages de main, par cause.** Aujourd'hui, tout passage de main va au SUPERVISOR. Je propose une destination par cause :

| Cause du passage de main | Où il va | Qui décide |
|---|---|---|
| Le moteur ne sait pas faire | Le container Product de TPB | L'agent de roadmap |
| L'instance n'a pas la procédure | Une amélioration de sa configuration | Le client |
| Une connexion ou un droit manque | Une demande de consentement | La personne qui possède la connexion |
| Hors de la politique, ou réservé à un humain | Le rôle superviseur de l'instance | Le client |
| L'agent n'est pas sûr de lui | Le SUPERVISOR | L'agentic factory, puis toi |

**Quand l'agent avance un élément sans toi.** Quatre conditions doivent tenir ensemble :
1. l'élément est dans ta roadmap ;
2. son design porte ta validation ;
3. son coût estimé tient dans l'enveloppe ;
4. le gel de l'usine n'est pas posé.

Alors il écrit sa décision sur l'élément, passe la main au SUPERVISOR avec la décision prise, et répond au client : « C'est prévu. Nous l'avançons pour toi. » Sinon, il t'écrit une carte produit avec la demande mot pour mot, le nombre d'organisations qui la demandent, les éléments proches, le coût estimé et sa recommandation. Le client entend alors : « J'ai transmis ta demande à l'équipe produit. »

**Ce que coûte une décision.** Aujourd'hui, une demande de capacité coûte environ 2 $ de décision au SUPERVISOR, puis 18 $ en médiane de travail. Demain, la décision coûte quelques centimes sous Sonnet, et seul le développement d'un élément avancé coûte un ticket de l'agentic factory.

## Le parcours d'un client : Julien (WGE)

1. **Les identités.** Julien a son identité au bastion dans WGE. Chaque connexion est consentie par son titulaire.
2. **L'installation.** Le tri, puis les containers de ses domaines actifs, chacun en dry-run. WGE a déjà 14 containers.
3. **La preuve, container par container**, par un rejeu en ombre sur l'historique réel, comme pour Gorgias. Ses premiers cas sont la Shipment Request (environ 26 par mois) et le Production Order (environ 11 par mois).
4. **La montée de phase sur la preuve** : brouillon d'abord, envoi après des semaines de brouillons acceptés sans retouche.
5. **Le front joignable**, sur le canal qu'il utilise déjà : sa boîte Outlook, puis WhatsApp.
6. **La boucle de retour** : chaque passage de main suit sa cause, et chaque décision du tri devient une règle.
7. **La mesure mensuelle** : le coût de chaque ticket et la marge de chaque container.

Deux journées types montrent la frontière :
- Julien écrit « Prépare la Shipment Request de la commande Guyard de demain. » Le container Delivery la calcule par son script et la pousse en brouillon dans tpb-approval. Aucune voie de l'agentic factory ne tourne.
- Julien écrit « Je veux un suivi des retards de mes fournisseurs chaque lundi. » Aucun moteur ne sait le faire. L'agent de roadmap avance l'élément s'il est prévu, ou t'écrit une carte produit.

## Ce que je ferais pour l'implémenter

| Lot | Poids | Ce qu'il contient |
|---|---|---|
| 0. Prouver et mesurer | Critique | Le rejeu complet de Gorgias ; le coût de chaque ticket, automatique ; le retour des décisions vers le conteneur. |
| 1. Gouverner le produit | Critique | La roadmap dans le BC tasks ; l'agent de roadmap ; le routage des passages de main par cause ; la règle d'adoption des versions. |
| 2. Faire tourner une organisation cliente | Fort | La preuve d'identité en dev ; l'expéditeur qui devient la personne pour qui l'exécution agit ; le help desk de TPB ; l'isolation par organisation ; le seuil de chaque montée de phase. |
| 3. Le front joignable et les canaux | Moyen, puis faible | La campagne « assistant » ; l'e-mail et WhatsApp ; Slack et Teams en dernier. |
| 4. Le prix | Fort avant la première facture | L'ancre Gorgias ; un coût sous 0,135 $ (85 %) ; le budget refacturé de chaque ticket ; les conditions d'Anthropic. |

Les lots 0 et 1 partent ensemble. Le lot 2 part après la preuve d'identité en dev. Le lot 3 part quand un premier container client est en phase brouillon. Le lot 4 se décide avant la première facture.

## Deux sortes de skills

Les skills de l'agentic factory sont écrits pour Opus, avec leurs scripts. Les skills de l'agentic container sont courts, écrits pour Sonnet, et choisis par l'intention du cas. Un cas répété va dans le container ; le reste escalade vers la factory. Le document « L'ERD du conteneur agentique » détaille cette distinction et ses six décisions.

## Le coût d'un ticket

Un ticket coûte 0,90 $ chez Gorgias, environ 0,14 $ dans l'agentic container, et 18 $ en médiane dans l'agentic factory, au prix public des modèles. Le document « Le coût d'un ticket » donne la mesure complète.

## La boucle de feedback et le dream de chaque conteneur

Tu as répondu le 06/12, sur la carte du Rêve du support : « Pour moi, tout conteneur agentique doit avoir sa feedback loop. […] La feedback loop, c'est poser les feedbacks, mais après, il faut les prendre en compte, ces feedbacks, et c'est ça, le dream. » Cette section pousse ce sujet.

### Les trois principes

1. **Les conteneurs sont fixes et opinionated.** Chaque domaine a un seul conteneur, le même pour toute organisation. Une organisation règle son instance ; elle ne dessine pas son conteneur.
2. **Chaque conteneur a sa boucle de feedback, en deux temps.** D'abord, le conteneur pose les feedbacks pendant le travail. Ensuite, son dream les relit et les prend en compte, en proposant des améliorations.
3. **Le workflow de dream change d'un conteneur à l'autre.** Le squelette est commun, mais ce qu'il lit, ce qu'il écrit et sa cadence suivent le domaine.

### Ce qu'est un feedback

Un feedback est un fait posé pendant le travail, jamais un avis rédigé après coup :
- le sort d'un brouillon : envoyé tel quel, modifié, rejeté ;
- une note ou un CSAT du client ;
- un passage de main, avec sa cause ;
- une intention corrigée ;
- le pouce posé sur un guardrail ;
- une décision du SUPERVISOR ou la tienne sur un cas ;
- le coût mesuré du cas.

### Le squelette commun d'un dream

Le dream d'un conteneur suit le modèle du COGS Dream, qui marche chaque nuit pour chaque personne : la consolidation de la mémoire
d'abord, puis l'amélioration des surfaces, en plusieurs étapes, sous Opus. Tu l'as corrigé le 07/12 : « le Dream, c'est avant tout la
consolidation des mémoires normalement. […] Il est sous Opus, il a pas genre 3 étapes. » Le rêveur est un méta-agent : il améliore le
conteneur et ne traite aucun cas.

1. **Un lot déterministe**, sans modèle, lit les cas fermés depuis la dernière passe, leurs feedbacks, toutes les mémoires de
   l'instance et les propositions encore ouvertes. Sans rien de nouveau, le dream s'arrête là, et il ne coûte rien.
2. **Le rêveur**, un agent sous Opus (`<moteur>-dreamer`), fait la passe en étapes dans une seule session :
   - **A, la mémoire** : il fusionne, réécrit ou retire les mémoires de l'instance. Un script écrit chaque changement après avoir gardé
     l'état premier de la mémoire ; rien n'est supprimé, une mémoire retirée reste lisible ;
   - **B, les procédures** : la nouvelle version d'un skill dont la procédure manquait ou se trompait ;
   - **C, les intentions** : des exemples pour une intention ratée ;
   - **D, les guardrails** : un cas pour le banc d'un guardrail qui s'est trompé ;
   - **E, la connaissance** : un article pour un fait qui manquait.
3. **Une écriture déterministe** range chaque proposition de B à E, à l'état « proposée ». En dry-run, elle est seulement planifiée.
4. **Un journal déterministe** écrit ce que la passe a lu, ce qu'elle a changé, ce qu'elle propose et ce qui reste à trancher.
5. **La bonne personne décide.** Une amélioration propre à une organisation (une procédure, une règle, une connaissance) va au rôle
   superviseur de l'instance. Une amélioration qui vaut pour toutes les organisations va au container Product de TPB, donc à ta
   roadmap : aucun dream ne change un moteur directement.

Ce squelette est en place depuis le 07/12 : le skill `dream-of-an-agentic-container` porte les étapes et leurs scripts, et le socle
commun des moteurs porte le rêveur et sa séquence. Le Rêve du support garde ses propres nœuds, éteint.

### Le dream proposé pour chaque conteneur

Les coûts sont des estimations au prix public d'Opus 5.5, à mesurer à la première passe réelle. Une passe coûte environ 1 à 4 $, plafonnée à 5 $ ; une semaine sans cas nouveau ne coûte rien. Un dream hebdomadaire coûte donc 4 à 20 $ par mois pour un conteneur qui a des cas, et un dream quotidien peut monter à 120 $.

| Conteneur | Ce qu'il lit | Ce qu'il écrit | Cadence | Coût estimé par instance |
|---|---|---|---|---|
| Help desk | Les conversations fermées : transférées, corrigées, notées ; le sort des brouillons ; le CSAT | Des consignes apprises en « SI … ALORS … », des exemples d'intention, des articles de connaissance | Chaque jour au-dessus de 20 cas fermés par jour, sinon chaque semaine | 4 à 20 $ par mois chaque semaine, jusqu'à 120 $ chaque jour |
| Le tri des messages (la porte d'entrée, pas un domaine) | Les qualifications, les décisions sur les conversations sans réponse, les messages qui sont remontés, les règles qui se sont trompées | Des règles du tri ; le retrait des règles qui ne servent plus | À chaque décision, sans modèle (déjà en place) ; une revue des règles chaque semaine | Moins de 2 $ par mois |
| Lead sales | Le sort des réponses aux prospects, les rendez-vous pris, les rebonds, les désinscriptions | Des modèles de réponse, des corrections de cible, des exemples d'intention | Chaque semaine | 4 à 20 $ par mois |
| Customer sales | Les changements du CRM rejetés ou corrigés | Des règles d'hygiène du CRM | Chaque jour (sa boucle existe déjà) | Moins de 5 $ par mois |
| Accounting (recouvrement compris) | Les écritures corrigées, les rapprochements rejetés, les retours du recouvrement | Des règles de rapprochement, des correspondances de fournisseurs | Chaque semaine, et une passe à chaque clôture mensuelle | 5 à 24 $ par mois |
| Delivery | Les Shipment Requests et Production Orders corrigés, les contrôles en échec, les passages de main | Des paramètres de configuration, des règles | Chaque semaine | 4 à 20 $ par mois s'il a des cas chaque semaine |
| Strategy (le front joignable du dirigeant) | Les demandes du dirigeant et leur issue : fait, en validation, bloqué | Des intentions et des flows pour les demandes qui reviennent | Chaque semaine | 4 à 20 $ par mois s'il a des cas chaque semaine |
| Product (TPB seulement) | Les demandes de capacité, les décisions de l'agent de roadmap, le coût réel des éléments avancés | La carte hebdomadaire de la demande, pour ta roadmap | Chaque semaine | 4 à 20 $ par mois s'il a des cas chaque semaine |
| Engineering | Les checks d'entropie en échec, corrigés ou contournés | Des améliorations de checks | Chaque semaine | 4 à 20 $ par mois s'il a des cas chaque semaine |
| Les autres domaines, dans leur première version | Les passages de main, par cause | Des procédures proposées pour les cas qui manquent, des demandes de capacité pour la roadmap | Chaque semaine | Presque rien tant qu'ils ont peu de cas |

Pour une organisation de 14 conteneurs comme WGE, dont trois ont des cas aujourd'hui, le total serait d'environ 15 à 60 $ par mois, au prix public des modèles. Il dépasserait 100 $ si le help desk passait au dream quotidien : c'est ta décision (L6).

### Ce qui est fait aujourd'hui

- **Le workflow du Rêve du support est désactivé, pas supprimé.** L'orchestrateur du conteneur l'a confié à une voie le 06/12 à 20:37 UTC : le déclencheur de 04:00 est désactivé en dev et en production, la campagne et sa définition restent en place, et une nouvelle version du moteur empêche qu'une adoption le réarme.
- **Le dream global d'une machine reste tel qu'il est.** Il porte la mémoire d'une personne ; les dreams des conteneurs portent leurs cas. Les deux ne se fondent pas.

Les cinq décisions de la boucle sont dans « Les décisions », sous « La boucle de feedback et le dream ».

## Les décisions

### La roadmap

**R1. Où vit la roadmap ?**
- Option A : une table nouvelle dans tpb-genai-agents.
- Option B : des projets et des livrables du BC tasks, déjà sur l'ERD du RDD.
- **Je recommande B.** Le domaine existe, et le marché a ses éditeurs (Linear, Productboard) derrière la même API.

**R2. Route-t-on les passages de main par cause ?**
- Option A : tout continue d'aller au SUPERVISOR.
- Option B : une destination par cause, décidée à un seul endroit, pour les 18 moteurs à la fois.
- **Je recommande B.** Chaque passage de main au SUPERVISOR coûte environ 2 $ de décision et 18 $ de travail.

**R3. Quand l'agent avance-t-il un élément sans toi ?**
- **Je recommande les quatre conditions** : dans la roadmap, design validé par toi, coût estimé sous 50 $ (le quart le plus cher des tickets de l'agentic factory), gel non posé. Au-delà, il t'écrit une carte.

**R4. Que dit-on au client ?**
- **Je recommande** « C'est prévu » pour un élément avancé, avec une date seulement si la voie en tient une, et « J'ai transmis ta demande à l'équipe produit » sinon. Le client suit sa demande dans son ticket.

**R5. Comment une instance cliente reçoit-elle une nouvelle version du moteur ?**
- Option A : le client choisit quand l'adopter.
- Option B : l'adoption est automatique après un rejeu en ombre de la version sur les cas de l'instance, sans changement de phase, avec une note au client.
- **Je recommande B.**

### Le produit

**P1. Qui lancer en premier ?**
- **Je recommande Julien (WGE)** : il a son identité, 14 containers et 20 sous-skills outillés. Enguerrand ensuite, après la création de son identité dans PXP.

**P2. Quel canal pour le front ?**
- **Je recommande le canal que le dirigeant utilise déjà** : sa boîte e-mail, puis WhatsApp. Slack et Teams viennent à la demande d'un client.

**P3. Qui monte la phase d'un container client ?**
- Option A : toi, toujours.
- Option B : toi tant que nous avons moins de trois clients, puis le rôle superviseur du client, avec un seuil écrit par moteur.
- **Je recommande B.**

**P4. Faut-il sortir « ton assistant » du SUPERVISOR ?**
- **Je recommande oui**, comme campagne « assistant » du domaine Strategy de TPB, après le premier client.

**P5. Faut-il une instance du help desk pour TPB ?**
- **Je recommande oui, avant le premier client** : elle reçoit les tickets techniques des clients et leurs demandes de capacité écrites.

### Le prix

**Pr1. Quel prix ?**
- **Je recommande un prix par interaction réglée, ancré sur Gorgias (0,90 $)**, avec ta marge de 85 % sur l'agentic container, donc un coût sous 0,135 $. Le travail de l'agentic factory se refacture au ticket, avec environ 50 % de marge.

**Pr2. Qui paie pour WGE et pour PXP ?**
- **Je recommande la refacturation informatique de WGE qui existe déjà**, et une décision à part pour PXP.

**Pr3. Comptes Claude partagés ou dédiés ?**
- **Je recommande les comptes partagés**, et un compte dédié seulement pour un client qui l'exige et le paie.

### La sécurité

**S1. Quelle isolation entre organisations ?**
- Option A : une machine par personne.
- Option B : un environnement d'exécution par organisation sur un nœud Linux, sans accès à l'agentic factory.
- **Je recommande B, avant le premier client externe.** Il ferme la fuite entre organisations pour un coût bien plus bas.

**S2. Que voit le client de ce que TPB fait chez lui ?**
- **Je recommande qu'il voie l'audit du bastion sur son organisation.**

**S3. Un abonnement Claude individuel peut-il servir le travail d'une autre entreprise ?**
- **Je recommande de faire vérifier les conditions d'Anthropic avant la première facture.** Une réponse négative change le coût de tout le modèle.

**S4. Faut-il un « go bastion » pour l'IDP ?**
- **Je recommande de le donner seulement si la preuve d'identité en dev montre** que l'application d'échange de jetons actuelle ne suffit pas.

**S5. L'expéditeur vérifié d'un message devient-il la personne pour qui l'exécution agit ?**
- **Je recommande oui**, à l'étape du tri qui reconnaît déjà l'auteur, et nulle part ailleurs.

### Le coût

**C1. Le ticket est-il posé sur chaque exécution d'agent ?**
- **Je recommande oui** : le coût d'un ticket devient alors la somme exacte de ses exécutions.

**C2. Une route de lecture des coûts dans COGS ?**
- **Je recommande oui** : le coût par exécution et par canal, sur une période.

**C3. Un relevé automatique chaque lundi ?**
- **Je recommande oui**, sur toute la flotte, voies Codex comprises.

**C4. Le coût sur la carte de chaque ticket fermé ?**
- **Je recommande oui.**

**C5. Quelle base pour comparer les coûts ?**
- **Je recommande le prix public des modèles**, avec le coût réel des abonnements écrit à côté.

### La boucle de feedback et le dream

**L1. Quand le dream d'un conteneur tourne-t-il ?**
- Option A : dès l'installation, en dry-run, avec des améliorations seulement planifiées.
- Option B : chaque moteur déclare son dream, mais son déclencheur reste éteint ; il s'allume pour un conteneur qui a de vrais cas fermés, sur ton accord.
- **Je recommande B**, comme tu l'as décidé pour le support.

**L2. Quelle cadence ?**
- **Je recommande chaque semaine par défaut**, chaque jour au-dessus de 20 cas fermés par jour, et une passe de plus à chaque clôture pour Accounting.

**L3. Où va une amélioration qui vaut pour toutes les organisations ?**
- Option A : le dream modifie le moteur.
- Option B : elle va au container Product de TPB, donc à ta roadmap.
- **Je recommande B.** Seul TPB décide d'un moteur.

**L4. Comment juge-t-on un dream ?**
- **Je recommande de compter la part de ses propositions gardées.** Un dream dont la plupart des propositions sont rejetées se corrige, comme un guardrail qui se trompe.

**L5. Le dream d'une machine et ceux des conteneurs restent-ils séparés ?**
- **Je recommande oui** : l'un porte la mémoire d'une personne, les autres portent les cas d'un conteneur. Les deux suivent le même
  modèle, celui du COGS Dream : la mémoire d'abord, puis les surfaces, sous Opus.

**L6. Quel budget pour une passe du dream d'un conteneur ?**
- Avant le 07/12, une passe était un appel de l'agent du domaine sous Sonnet, plafonné à 1,5 $. Le rêveur sous Opus coûte environ 1 à
  4 $ par passe.
- Option A : plafonner une passe à 5 $. Un dream hebdomadaire coûte alors 4 à 20 $ par mois pour un conteneur qui a des cas.
- Option B : garder 1,5 $. Le rêveur s'arrête avant la fin de sa passe dès qu'il réécrit un skill entier.
- **Je recommande A.** Les versions des moteurs qui portent ce budget ne se publient qu'après ta décision.

Le détail technique, la première passe et les sources sont sur la forge, dans l'initiative « Les containers par organisation ».
