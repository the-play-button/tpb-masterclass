# La preuve Gorgias : le support de PXP rejoué en ombre, et notre marge face à Gorgias

## En bref

- Le support de PXP tourne dans l'agentic container seul, sous Sonnet, en ombre : rien ne part chez un client, Gorgias continue de servir.
- Sur 160 cas jugés, notre réponse vaut celle de Gorgias ou mieux 93 fois sur 110, sans aucun fait inventé (Gorgias en invente 18). Sur les 34 cas les plus difficiles, aucun cas n'est moins bon pour les deux jurés.
- Le rejeu complet a commencé : 481 cas sont rejoués, sur 5 430. Il bute sur un obstacle de données : 1 831 tickets n'ont pas leur client dans le magasin du rejeu.
- PXP paie 0,90 $ à Gorgias par interaction automatisée. Le même travail nous coûte environ 0,14 $ par ticket, soit 84 % de marge. Tu vises 85 % sur l'agentic container, la marge de Gorgias.
- Ce document te pose 4 décisions. Chacune porte ses options et ma recommandation.

## Ce qui est prouvé

Le jury est Opus 5.5 avec GPT-6.2 Astra : il juge, il ne répond pas.

| Rejeu | Cas | Réglés sans humain (nous / Gorgias) | Meilleure | Égale | Moins bonne | Fait inventé (nous / Gorgias) |
|---|---|---|---|---|---|---|
| 20 cas, avant les liens d'intention (01/12) | 20 | 0 / 11 | 1 | 1 | 12 | 0 / 0 |
| 20 cas, après les liens d'intention | 20 | 9 / 11 | 5 | 3 | 4 | 2 / 1 |
| 160 cas (02/12) | 160 | 91 / 99 | 78 | 15 | 17 | 0 / 18 |
| 34 cas difficiles (03/12) | 34 | — | 18 | 10 meilleurs ou égaux | 0 | 0 |

- Les 17 cas moins bons et les 47 désaccords du jury ont chacun reçu une cause, puis une correction.
- **Sonnet bat Opus sur ce banc** : sur les mêmes 34 cas, Sonnet donne 19 meilleures réponses et 4 moins bonnes ; Opus donne 6 meilleures et 7 moins bonnes, pour un coût double.

## Ce que le rejeu a corrigé dans l'architecture

Chaque écart trouvé a été corrigé à sa source, sans table nouvelle :
- l'instance installée n'avait aucun lien d'intention : ils sont maintenant posés depuis les skills de l'organisation ;
- l'ombre tenait par convention : chaque instance a maintenant un plafond de phase, un guardrail et un contrôle à chaque montée ;
- 18 réponses sur 68 étaient dans une autre langue que celle du client : le logiciel nomme la langue, et la réponse la suit ;
- l'agent disait « je ne peux pas confirmer » sans lire le dossier : il lit le dossier d'abord ;
- le lien de suivi d'un colis, la date de réception d'un retour, les horaires et la page du client manquaient : le support les lit.

## Le rejeu complet, où il en est

Tu as demandé de prouver qu'on sait reproduire Gorgias complètement, en ombre, sous Sonnet, et de mesurer ce que cela consomme.

- **Le corpus** : 3 319 tickets portent une étiquette de l'IA de Gorgias. Ils donnent 5 430 cas à rejouer.
- **L'avancement, relevé le 06/12 au soir** : 481 cas rejoués, 300 tickets rejoués en entier, pour 40,82 $ (0,085 $ par cas).
- **Ce que montrent déjà ces 300 tickets** : Gorgias en règle 152 sans humain, nous 168, et les deux 118. Nous choisissons le même skill que Gorgias 357 fois sur 467.
- **Le jury n'a pas encore tourné** sur ce rejeu.
- **L'obstacle** : 1 831 tickets n'ont pas leur client dans le magasin du rejeu. Sans ce client, le rejeu ne peut pas lire ses commandes. Il faut compléter le magasin avant de rejouer ces tickets.
- **Le coût de la mesure entière** est d'environ 1 140 $ de jetons, consommés sur les comptes de la flotte. Ce n'est pas une dépense nouvelle.

## Ce que PXP paie à Gorgias

J'ai lu ces chiffres le 06/12 dans la facturation de Gorgias de PXP. La facture du 22/01/2026 (10 528 $) les confirme.

| Abonnement | Prix par an | Volume inclus | Utilisé du 22/01 au 06/12 | Prix unitaire |
|---|---|---|---|---|
| AI Agent | 4 428 $ | 4 920 interactions automatisées | 3 906 | 0,90 $ par interaction |
| Helpdesk Pro | 3 600 $ | 24 000 tickets | 9 917 | 0,36 $ par ticket utilisé |
| Voice | 2 500 $ | 6 000 tickets voix | 12 | 208 $ par ticket voix utilisé |

L'abonnement Voice est presque inutilisé : 12 tickets en dix mois et demi, pour 2 500 $. C'est une économie à dire à PXP.

## Notre coût et notre marge

| Notre coût par ticket | Marge à 0,90 $ | Où on en est |
|---|---|---|
| 0,14 $ (mesuré, tout par Sonnet) | 84 % | Juste sous ta cible |
| 0,135 $ | 85 % | Ta cible, la marge de Gorgias |
| 0,09 $ | 90 % | Au-dessus de ta cible |

Ce coût ne compte ni le jury (il mesure la qualité, il ne tourne pas en production) ni l'infrastructure (de l'ordre du centime par ticket).

Trois leviers font passer de 84 % à 85 % et au-delà :
- **Le déterminisme.** Aujourd'hui, aucun cas ne passe sans modèle. Les intentions qui se répètent (statut de commande, suivi, retour) peuvent passer par des règles, des flows et du contexte préparé.
- **Le cache.** Chaque cas écrit 1,6 fois plus de cache qu'il n'en relit. Un début de prompt stable, relu d'un cas à l'autre, inverse ce rapport ; une lecture de cache coûte environ douze fois moins qu'une écriture.
- **Un petit modèle** pour reconnaître l'intention et résumer le contexte. Sonnet garde la réponse.

Un point reste à confirmer : la définition exacte d'une « interaction automatisée » dans le contrat de Gorgias. Si Gorgias compte chaque réponse et non chaque ticket, son prix par ticket monte, et notre marge aussi.

## Les décisions

**G1. Quel seuil de réussite pour la preuve ?**
- Option A : une qualité égale à Gorgias en moyenne.
- Option B : aucun ticket « moins bon » pour les deux jurés, et zéro fait inventé, sur tout le corpus ; chaque désaccord du jury est relu, cause par cause.
- **Je recommande B.** C'est le niveau atteint sur les 34 cas difficiles, et c'est ce que veut dire « reproduire Gorgias complètement ».

**G2. Que se passe-t-il après la preuve ?**
- Option A : l'instance réelle de PXP monte en phase dès que le seuil est atteint.
- Option B : l'ombre reste jusqu'à ta décision ; monter la phase reste ton geste.
- **Je recommande B.**

**G3. Que fait-on des 1 831 tickets sans client dans le magasin ?**
- Option A : les rejouer sans les données du client.
- Option B : compléter le magasin du rejeu avec les clients de PXP, puis les rejouer.
- Option C : les laisser hors de la preuve.
- **Je recommande B.** Un rejeu sans les commandes du client ne mesure pas notre vraie réponse, et les écarter laisserait une famille de tickets hors de la preuve.

**G4. Quel prix pour notre support ?**
- Option A : le même prix que Gorgias, 0,90 $ par ticket réglé par l'agent.
- Option B : un prix sous celui de Gorgias, pour gagner le client.
- **Je recommande A tant que notre coût n'est pas nettement sous 0,135 $**, puis de baisser le prix seulement quand les leviers ont fait baisser le coût. C'est une décision business : elle est à toi.

Le détail du rejeu, ses rapports et la facture lue sont sur la forge, dans l'initiative « Les containers par organisation ».
