# Les décisions encore ouvertes, à challenger

Ce cours décrit une cible. Une partie de cette cible est décidée ; une autre partie attend encore la réponse de Matthieu. Cette leçon sépare les deux. Elle donne chaque question ouverte avec sa recommandation, pour que tu puisses la challenger.

État relevé le 7 décembre 2026, sur les cartes de décision de tpb-approval.

## Ce que Matthieu a déjà décidé

- **Le produit, c'est tout** : l'agentic container, l'agentic factory, le SUPERVISOR et chaque surface où un humain décide (partie 1).
- **Un conteneur par domaine** du framework The Perfect Business, par organisation (partie 2). Les noms du framework restent en anglais : delivery reste delivery.
- **Tout message passe d'abord par le tri**, qui le range et le remet au conteneur de son domaine. Le canal du SUPERVISOR est un contournement de ce flux, pas le flux (partie 4).
- **Les marges visées** : environ 85 % sur l'agentic container, environ 50 % sur l'agentic factory (partie 8).
- **La preuve Gorgias avance par petits échantillons**, jusqu'à « same or better » plusieurs fois de suite. Le rejeu complet vient après (partie 7).

## Ce qui reste ouvert

Une recommandation n'est pas une décision. Chaque ligne ci-dessous s'écrit « je recommande », avec le numéro de sa carte. Les numéros F se répètent d'une étude à l'autre : on nomme donc toujours la carte avec le numéro.

### La carte des domaines (F1 à F17)

Aucune réponse au 7 décembre. Source : [l'étude « Un conteneur par domaine »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md).

- **F1. Lead marketing.** Je recommande un seul conteneur `lead-marketing` par organisation, avec une campagne et un skill par plateforme.
- **F2. Création.** Il n'y a pas de recommandation : c'est la question ouverte de Matthieu. Le premier critère est : tpb-messaging portera-t-il un reel et une vidéo comme un message ?
- **F3. Le travail de livraison.** Je recommande Delivery pour toute la logistique, comme le dit Matthieu ; Product reste la roadmap.
- **F4. La phrase coupée sur Delivery.** Je la lis « pour les produits physiques (WGE, PXP) ».
- **F5. Le suivi de commande.** Je recommande Self-delivery pour le suivi d'un à plusieurs, et Delivery pour le suivi d'un à un.
- **F6. Les articles d'onboarding.** Je recommande le Help center pour les articles, et Self-delivery pour les séquences qui y renvoient.
- **F7. Product et Factory.** Je recommande de fondre le domaine `factory` dans `product`. C'est un changement en production : il attend la réponse.
- **F8. Engineering et IT ops.** Je recommande deux conteneurs : Engineering fait le logiciel ; IT ops tient le parc et les accès.
- **F9. Le devis.** Je recommande Offer pour le moteur de devis ; Lead sales l'appelle pendant un deal.
- **F10. PLG qui va chercher son client.** Je recommande que PLG produise la valeur gratuite, et que l'envoi passe par Lead sales.
- **F11. TPB Tasks.** Je recommande Strategy ; Project management n'est pas un conteneur à part.
- **F12. Une déclaration fiscale.** Je recommande Accounting pour le calcul, et Admin pour l'échange avec l'administration.
- **F13. Une demande DSAR.** Je recommande Legal pour la demande et sa réponse, et IT ops pour la collecte technique.
- **F14. Les fonctions support.** Je recommande six conteneurs : Accounting, Admin, Legal, People, Engineering, IT ops.
- **F15. Quand un lead devient client.** Je recommande l'offre acceptée : le lead quitte tpb-lrm et le client vit dans tpb-crm.
- **F16. Les autres cibles.** Je recommande People pour les Workers, Strategy pour les Partners, et la fonction qui achète pour les Externs.
- **F17. Les dépôts sans rôle.** Une seule question reste : tpb-api-broker doit-il vivre, ou les connexions restent-elles au bastion ?

### La carte de l'ERD (Q1 à Q11, H1 à H3, K1 à K6)

Matthieu a répondu le 6 décembre par une demande de repasse DDD, pas par un choix. La repasse a changé Q1 et Q4 (partie 5). Source : [l'étude de l'ERD](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md).

- **Q1. L'agent.** Je recommande : la définition d'un agent est une valeur de la version du moteur ; son exécution est le run ; le contrat commun aux deux mondes est le profil d'agent.
- **Q4. Le workflow.** Je recommande de garder campagne, séquence et exécution. « Workflow » est le mot d'une personne pour une campagne et ses séquences, pas une table.
- **Q2, Q3, Q5 à Q11.** Je recommande l'ordre de la page selon le modèle de Matthieu, le guardrail rattaché à son skill, les campagnes gardées, le flow comme un workflow sans nœud `agent`, et une séance d'ERD avant de toucher à la page.
- **H1 à H3. Le passage de main.** Je recommande un seul chemin de retour vers le tri, un code de vérification remis seulement à l'agent qui l'attend, et ce critère : un même expéditeur ne remonte jamais deux fois au SUPERVISOR.
- **K1 à K6. Les deux sortes de skills.** Je recommande deux noms (skill de l'agentic factory, skill de l'agentic container), la sorte lue dans la forme du skill, un seul check tpb-entropy comme garde, les nœuds Opus nommés et comptés au coût de la factory, et un seul espace de skills par organisation.

### La carte du flux (F1 à F9)

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md).

- **F9. Comment le tri remet un message.** Je recommande l'option B : le tri publie l'événement « message reconnu », et le conteneur démarre sur le même message, dans la même conversation. Un renvoi à une adresse « + » couperait le fil, et WhatsApp n'a pas d'adresse « + ».
- **F1 à F8. La trace d'un ticket.** Je recommande un identifiant né à l'entrée, la trace de cas de tpb-genai-agents pour les deux mondes, des hooks qui l'écrivent, l'intention posée par le tri, et une revue chaque lundi.

### La carte du lancement (R, P, Pr, S, C, L)

Matthieu a fermé la carte de la seconde passe le 6 décembre : il n'est pas contre ce qu'il a lu, et ces recommandations entrent dans les plans d'exécution. Elles ne reviennent pas en carte ; elles restent à challenger. Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md).

- **R1 à R5. La roadmap.** Je recommande la roadmap dans le BC tasks, un routage des passages de main par classe, un agent de roadmap qui avance seul sous quatre conditions, et une adoption automatique des versions après un rejeu en ombre.
- **P1 à P5. Le produit.** Je recommande Julien (WGE) en premier, le canal que le dirigeant utilise déjà, Matthieu qui monte la phase tant que TPB a moins de trois clients, et une instance du help desk pour TPB avant le premier client.
- **Pr1 à Pr3. Le prix.** Je recommande un prix par interaction résolue, ancré sur Gorgias (0,90 $), la refacturation existante pour WGE, et le pool de comptes partagés.
- **S1 à S5. La sécurité.** Je recommande un runner par organisation, l'audit du bastion visible par le client, une vérification des conditions d'Anthropic avant la première facture, et l'expéditeur vérifié comme appelant, posé au nœud du tri.
- **C1 à C5. Le coût.** Je recommande le ticket enregistré sur le run, une route de lecture des coûts, un relevé chaque lundi, le coût sur la carte, et le prix public des modèles comme base. Source : [l'étude « Le coût d'un ticket »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md).
- **L1 à L5. Le dream.** Je recommande un dream déclaré par chaque moteur et allumé sur accord, une passe chaque semaine par défaut, les améliorations communes dans la roadmap de TPB, une mesure par la part des propositions gardées, et des dreams de machine et de conteneur séparés.

## Comment challenger

- Lis la recommandation, puis sa source. Cherche le cas qu'elle ne couvre pas.
- Une objection s'écrit sur la carte de tpb-approval, avec son numéro et le nom de la carte. Pour la carte du lancement, déjà fermée, elle s'écrit au SUPERVISOR, avec son numéro.
- Ta réponse change l'étude, puis le cours, puis les plans d'exécution. Le livrable final, ce sont ces plans.

## Où se place ce cours

Ce cours vient après le cours 5, le projet guidé. Les cours 0 à 5 t'apprennent à travailler chez TPB aujourd'hui. Ce cours 6 décrit la cible : ce que TPB construit et vend. Il change à chaque décision de Matthieu.
