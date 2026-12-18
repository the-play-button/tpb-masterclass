# L'approver et TPB Approvals : rien ne sort de la factory sans une personne

**Ce que tu sauras faire.** Dire qui est l'approver d'un conteneur, comment il est atteint, ce qu'il reçoit et ce qu'il décide. Dire pourquoi un message sortant de la factory passe toujours par une personne, alors qu'un conteneur automatisé peut envoyer seul. Écrire une demande à l'approver qu'il peut trancher en dix secondes.

**Pourquoi chez un client.** L'approver est souvent la seule personne du client qui voit le travail des agents chaque jour. S'il reçoit des demandes floues, il les laisse attendre, et les cas s'accumulent. S'il reçoit des cartes claires, il décide vite, et le conteneur apprend de chaque décision. Le FDE qui installe un conteneur choisit l'approver avec le client, règle sa surface et son délai, et montre à quoi ressemble une bonne carte.

## Qui est l'approver

L'approver est **la personne qui décide avant que le travail parte**. C'est le mot d'aujourd'hui pour ce que le premier modèle appelait « Reviewer ». Mais le sens a changé : le Reviewer relisait chaque brouillon d'un agent personnel ; l'approver ne voit que ce qui demande vraiment une décision humaine.

Dans l'ERD, l'approver est le seul rôle qu'une instance atteint par une **surface de rôle** (`RoleSurface`). La surface dit trois choses :

- **où** l'approver est atteint : `approval` (une carte dans TPB Approvals), `messaging` (un message) ou `cogs` (un canal de COGS) ;
- **qui** tient le rôle : une personne, un agent ou un workflow, par son identité au bastion ;
- **en combien de minutes** il doit répondre (`answerWithinMinutes`). Passé ce délai, la demande expire et l'action ne part pas.

Aujourd'hui, pour les conteneurs de TPB, l'approver est Matthieu. Demain, plusieurs approvers se partageront les décisions selon un RACI : qui décide de quoi, dans quel domaine, pour quel montant.

## Ce que l'approver reçoit

Trois chemins mènent à l'approver.

1. **Une confirmation d'action.** Une action du conteneur peut exiger l'accord de l'approver quand une condition est vraie : un remboursement de plus de 100 €, un avoir sur une facture déjà payée. L'action attend la réponse, ou expire.
2. **Un handover confié à une personne.** Quand la factory miroir finit un traitement en `handed_to_person`, elle prépare une carte ou un brouillon, et l'approver décide.
3. **Un message sortant de la factory.** Tout message que la factory veut envoyer à l'extérieur (à un client du client, à un fournisseur, à une administration) passe par une carte. La factory ne l'envoie jamais seule.

## Pourquoi la factory n'envoie jamais seule

La différence entre la factory et le conteneur est la différence entre l'inconnu et le répété. Le conteneur n'envoie seul que ce qu'un process automatisé, prouvé sur des cas répétés, sait faire : une réponse de suivi de commande, une relance de facture selon un calendrier validé. La factory, elle, traite par définition ce que le conteneur ne sait pas faire. Un message qui en sort n'a jamais été prouvé sur des cas semblables. Une personne doit donc le voir.

Les délais de réponse promis au client final ne changent pas cette règle. Si une réponse doit partir en moins de quatre heures, c'est à l'approver de tenir ce délai, pas à la factory d'envoyer sans lui. Une approbation passe avant un délai.

## Une carte que l'on tranche en dix secondes

Une carte dans TPB Approvals suit trois rubriques : ce qu'on demande, la recommandation, le contexte. Comparons deux cartes pour le même cas.

- Faible : « Le client de la facture 418 conteste. Que fait-on ? »
- Forte : « Ce que je te demande : envoyer cette réponse au client (texte entier dans Détails). Ma recommandation : Oui. Le virement du 3 est arrivé sur le second compte ; je l'ai rapproché, la facture est soldée. Le contexte : le client a joint sa preuve ; le conteneur n'avait pas l'accès à ce compte ; il l'a maintenant. »

La carte forte porte tout ce qu'il faut pour répondre sans rien ouvrir. Ses boutons portent une intention (« Envoyer », « Modifier », « Ne pas envoyer »), pas un simple « OK ».

## Ce que la décision apprend au conteneur

Chaque décision de l'approver est un **retour** (`Feedback`) dont le producteur est `approver`. Un brouillon accepté tel quel confirme une procédure. Un brouillon corrigé montre un écart : la différence entre le brouillon et le texte envoyé est enregistrée (`editDifference`). Ces écarts nourrissent le dream et les améliorations du conteneur. L'approver n'est donc pas seulement un garde : c'est la source la plus fiable de ce que le conteneur doit apprendre.

## L'alternative, et son coût

On pourrait laisser la factory envoyer seule quand elle est « sûre ». Elle gagnerait des heures sur certains cas. Mais un message faux envoyé à un client final ne se reprend pas, et la confiance perdue coûte plus que toutes les heures gagnées. Tant qu'un cas n'est pas répété et prouvé, il passe par une personne. Quand il l'est, il descend dans le conteneur, qui l'envoie seul.

## Exercice

Un conteneur de support propose un geste commercial de 30 € à une cliente mécontente. L'organisation a une règle : un geste au-delà de 20 € demande l'accord de la responsable du service client.

1. Écris la confirmation de l'action : son rôle et sa condition.
2. Écris la surface de rôle de la responsable : sa surface et son délai.
3. Écris les trois rubriques de la carte qu'elle recevra.
