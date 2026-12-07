# Ce que la preuve Gorgias a appris

Le conteneur agentique support de PXP est le premier conteneur mis à l'épreuve face à un outil du marché : le conteneur agentique de Gorgias, que PXP utilise pour son help desk. Cette leçon donne ses chiffres et ses leçons, relevés le 7 décembre 2026.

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

## Les classes encore ouvertes

- Un écart que les données n'expliquent pas (un paiement en trop, un suivi contradictoire) finit sans passage de main.
- Une procédure à moitié dite (un délai, des frais de retour).
- Une donnée déjà donnée par le client, redemandée.
- Le mauvais skill choisi, dans de rares cas.
- Des détails de produit sans source.

## Les itérations

| Itération | Jugés | Meilleurs | Égaux | Moins bons | Faits inventés (nous / Gorgias) | Coût par cas |
|---|---|---|---|---|---|---|
| 01 (6 décembre) | 43 | 33 | 6 | 4 | 1 / 8 | 0,071 $ |
| 02 (7 décembre) | 43 | 38 | 3 | 2 | 1 / 15 | 0,065 $ |

Ni l'une ni l'autre n'est encore « same or better » : la série n'a pas commencé. Les réponses moins bonnes passent de 4 à 2, et chacune a sa cause.

## Le coût et la marge

PXP paie 0,90 $ à Gorgias par interaction automatisée. Le même travail nous coûte environ 0,14 $ par ticket en production, soit 84 % de marge. La cible est 85 % (partie 8).

## À retenir

- Le premier gain vient de la structure (les liens d'intention), pas du modèle.
- Sur les 34 cas difficiles, Sonnet donne plus de réponses meilleures qu'Opus (19 contre 6), pour la moitié du coût.
- Chaque perte a une classe, corrigée à sa source ; la série « same or better » n'est pas encore atteinte.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; la mémoire du skill de distillation (« pxp-support »), relue le 7 décembre 2026.
