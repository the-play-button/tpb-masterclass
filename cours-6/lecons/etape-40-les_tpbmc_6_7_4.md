# Ce que la preuve Gorgias a appris

**Ce que tu sauras faire.** Lire les chiffres d'une preuve face à un outil du marché. Dire ce qui a le plus amélioré les réponses. Dire ce qu'un backtest sait reproduire du passé, et ce qu'il ne sait pas.

**Pourquoi chez un client.** Le premier client qui compare ton conteneur à son outil actuel te demandera des chiffres, et il te demandera ce qu'ils ne disent pas. La preuve Gorgias est le premier cas complet : ses chiffres, ses défauts corrigés et ses limites te donnent un modèle de réponse.

Le conteneur agentique support de PXP est le premier conteneur mis à l'épreuve face à un outil du marché : le conteneur agentique de Gorgias, que PXP utilise pour son help desk. Cette leçon donne ses chiffres et ses leçons, relevés en décembre 2026.

## Les premiers échantillons

| Échantillon | Cas | Meilleure | Égale | Moins bonne | Fait inventé (nous / Gorgias) |
|---|---|---|---|---|---|
| 20 cas, avant les liens d'intention | 20 | 1 | 1 | 12 | 0 / 0 |
| 20 cas, après les liens d'intention | 20 | 5 | 3 | 4 | 2 / 1 |
| 160 cas | 160 | 78 | 15 | 17 | 0 / 18 |
| 34 cas difficiles | 34 | 18 | 10 meilleurs ou égaux | 0 | 0 |
| 485 cas stratifiés, 307 jugés | 485 | 222 | 43 | 42 | 5 / 66 |

Deux faits ressortent :

- **Les liens d'intention ont fait passer les réponses moins bonnes de 12 à 4 sur 20.** Sans eux, l'instance installée ne savait pas choisir ses skills.
- **Sonnet bat Opus sur ce banc.** Sur les mêmes 34 cas difficiles, Sonnet donne 19 meilleures réponses et 4 moins bonnes ; Opus en donne 6 meilleures et 7 moins bonnes, pour un coût double.

## Les classes de défaut corrigées à leur source

- L'instance n'avait aucun lien d'intention : ils sont posés depuis les skills de l'organisation.
- La réponse était parfois dans une autre langue que celle du client : le logiciel nomme la langue, et la réponse la suit.
- L'agent disait « je ne peux pas confirmer » sans lire le dossier : il lit le dossier d'abord.
- Le banc rejouait sans les photos des clients : le rejeu les télécharge avant de rejouer.
- Un domaine sans procédure de la boutique passait à une personne : le skill répond depuis la connaissance, et passe la main seulement si rien ne décrit le cas.
- Un retour enregistré chez le prestataire de retours était lu comme « aucun retour » : le skill des retours lit maintenant les étiquettes de la commande.
- L'ombre tenait par convention : chaque instance a un plafond de phase, un guardrail et un contrôle à chaque montée.

- Une recherche de produit cherchait le genre du produit (« pantalon ») et trouvait cinq autres modèles : le logiciel cherche maintenant le nom du produit que le client a acheté.
- Un réglage du ton était sur l'instance, mais le moteur ne le citait pas : un réglage n'existe qu'une fois lu par le moteur, et il traverse six endroits dans l'ordre (contrat, code qui le lit, paquets, schéma des réglages du moteur, banc, instance).
- Une demande déjà ouverte dans le portail de retours était ignorée : elle est l'état du cas, et l'agent la dit d'abord (v25).
- Une réponse courte sautait des étapes : la concision raccourcit la formulation, jamais les étapes (v25).

## Les classes encore ouvertes

- Un écart que les données n'expliquent pas (un paiement en trop, un suivi contradictoire) finit sans passage de main.
- Une donnée déjà donnée par le client, redemandée.
- Le mauvais skill choisi, dans de rares cas.
- Des détails de produit sans source.
- Les deux règles de la v25 (le portail de retours, les étapes d'une réponse courte) ne sont pas encore mesurées sur un échantillon neuf.

## Les dix itérations

| Itération | Jugés | Meilleurs | Égaux | Moins bons | Faits inventés (nous / Gorgias) | Coût par cas |
|---|---|---|---|---|---|---|
| 01 | 43 | 33 | 6 | 4 | 1 / 8 | 0,071 $ |
| 02 | 43 | 38 | 3 | 2 | 1 / 15 | 0,065 $ |
| 03 | 43 | 29 | 9 | 5 | 1 / 7 | 0,075 $ |
| 04 | 44 | 34 | 2 | 8 | 2 / 8 | 0,070 $ |
| 05 | 37 | 25 | 9 | 3 | 0 / 7 | 0,071 $ |
| 06 | 38 | 32 | 6 | 0 | 0 / 10 | 0,078 $ |
| 07 | 42 | 35 | 5 | 2 | 0 / 10 | 0,074 $ |
| 08 | 46 | 41 | 2 | 3 | 1 / 10 | 0,074 $ |
| 09 | 44 | 41 | 2 | 1 | 0 / 11 | 0,074 $ |
| 10 | 33 | 27 | 5 | 1 | 0 / 10 | 0,067 $ |
| **Total** | **413** | **335** | **49** | **29** | **6 / 96** | |

Chaque itération tire un échantillon neuf et stratifié, jamais un cas déjà vu. Elle est « same or better » si aucun cas n'est moins bon, d'après les deux jurés, et si nous n'inventons aucun fait. La cible était trois itérations « same or better » d'affilée, en dix itérations au plus.

- **La cible n'est pas atteinte.** Seule l'itération 06 est « same or better ». La boucle s'est arrêtée au maximum de dix.
- **La tendance est nette.** Depuis l'itération 07, chaque échantillon a 1 à 3 réponses moins bonnes, et les deux derniers en ont une seule. Nous n'inventons plus de fait depuis l'itération 09, quand Gorgias en invente une dizaine par échantillon.
- **81 % des réponses jugées sont meilleures** (335 sur 413), 12 % égales et 7 % moins bonnes.

## Le rejeu en masse, et ce qu'un backtest sait reproduire

Après les dix itérations, tout le corpus repasse au banc sur la dernière version (v25) : 5 430 cas en 28 lots. Le banc ne rejoue que les tickets qui ont une fiche client, sinon l'agent répondrait sans la commande que Gorgias voyait. Il compare donc 5 146 cas. Le rejeu prend environ 9 heures, puis le jury juge chaque réponse.

Un backtest doit voir le monde tel qu'il était à l'heure du ticket. Nous n'avons pas de sauvegarde datée de la boutique, du CRM ni du help desk. Le banc reconstruit donc le passé état par état :

| État du passé | Se reproduit ? | Comment |
|---|---|---|
| La conversation, ses pièces jointes, son heure | Oui, exactement | Les messages sont datés |
| L'état de la commande, quand Gorgias a lancé une action | Oui | La sortie de son action donne l'état d'alors |
| L'état de la commande, sinon | En partie | La fiche du jour, sans ce qui est postérieur au message. Un statut changé après le message est masqué, et un statut masqué pousse l'agent à passer la main |
| Les demandes du portail de retours | En partie | Filtrées par leur date, leur statut montré seulement s'il a eu le temps de tenir |
| Le suivi du transporteur | Non | Le banc lit le statut du jour |
| Le stock, les prix, le catalogue | Non | Ils datent de la lecture du catalogue, et la disponibilité est rendue « inconnue » |
| Les procédures du jour du ticket | Non | Gorgias répondait avec les procédures d'alors, nous avec celles d'aujourd'hui |
| La suite de la conversation | Non | Dès que notre réponse diverge, le client suivant répond à Gorgias |

**Le backtest est pertinent pour le raisonnement, pas pour le contexte du moment.** Le bilan sépare chaque cas selon la façon dont son passé est reconstruit. Le verdict se lit d'abord sur les cas fidèles : ceux qui ne lisent aucun état, et ceux dont Gorgias a lu l'état à l'heure du message. Une règle ne se tire jamais d'un fait que le banc ne rejoue pas : l'itération 10 a failli en tirer une du stock d'un autre jour. Le contexte du moment se prouve par l'ombre, en direct (leçon 6.7.2).

## Où va ce qu'on apprend : le hub du conteneur agentique

Chaque itération finit par une capitalisation. Chaque cas perdu donne une leçon générale, rangée une seule fois, à son niveau :

- **Ce qui vaut pour tout conteneur agentique** va dans le hub `the-play-button-agentic-container`, dans son dossier `knowledge/` (41 leçons à la fin de la preuve). C'est le skill qui dit ce qu'est le conteneur agentique : moteurs, versions, instances, campagnes, skills et guardrails. Il route vers les skills qui créent un moteur, installent une instance ou font tourner son dream.
- **La méthode de distillation** va dans le skill `distill-an-agentic-container`.
- **Ce qui ne vaut que pour le support de PXP** va dans les skills de PXP.
- **Ce que le modèle de données doit porter** va dans le rapport, puis dans l'ERD.

On active le hub avant de travailler dans le conteneur ou sur lui, et quand on écrit une leçon apprise dans un conteneur. Le moteur suivant part ainsi de ce que la preuve Gorgias a appris, au lieu de le réapprendre.

## Le coût et la marge

PXP paie 0,90 $ à Gorgias par interaction automatisée. Le même travail nous coûte environ 0,14 $ par ticket en production, soit 84 % de marge. La cible est 85 % (partie 8).

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| L'agent final sous Sonnet | L'agent final sous Opus | Sur les 34 cas difficiles, Sonnet fait mieux (19 meilleures contre 6), pour la moitié du coût. Le coût : un skill court et des liens d'intention, sans lesquels Sonnet se perd. |
| Le verdict se lit d'abord sur les cas fidèles | Le verdict sur tout le corpus | Un cas dont le passé n'est pas reconstruit mesure le banc, pas l'agent. Le coût : moins de cas au premier verdict. |
| Le contexte du moment se prouve par l'ombre | On construit une sauvegarde datée de chaque système | L'ombre voit le monde tel qu'il est, sans copie à tenir. Le coût : il faut attendre des semaines de vrais messages. |
| Chaque leçon est rangée une fois, à son niveau | Chaque leçon reste dans le skill de PXP | Le moteur suivant part de ce que la preuve a appris. Le coût : il faut décider du niveau de chaque leçon. |

## Exercice

Un client te montre le tableau des dix itérations et dit : « Vous n'avez pas atteint votre cible, donc ça ne marche pas. » Écris ta réponse en quatre phrases : ce que dit la cible, ce que dit la tendance, ce que le backtest ne sait pas mesurer, et l'étape suivante.

## À retenir

- Le premier gain vient de la structure (les liens d'intention), pas du modèle.
- Sur les 34 cas difficiles, Sonnet donne plus de réponses meilleures qu'Opus (19 contre 6), pour la moitié du coût.
- En dix itérations, 81 % des réponses sont meilleures que celles de Gorgias et 7 % moins bonnes. La série « same or better » n'est pas atteinte.
- Un backtest mesure le raisonnement. Le contexte du moment se prouve en ombre.
- Chaque perte a une classe, corrigée à sa source, et sa leçon va dans le hub du conteneur agentique.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; la mémoire du skill de distillation (« pxp-support »), relue à la fin de la preuve.
