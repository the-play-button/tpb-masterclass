# L'intention et la phase

Deux notions décident du sort d'un message : l'intention choisit le chemin, la phase borne ce que le chemin a le droit de faire.

## Le catalogue d'intentions

Chaque skill du container écrit ses intentions dans un fichier, avec des exemples. Le **catalogue d'intentions** de l'instance les projette tous. Chaque intention nomme son skill.

Le catalogue n'est pas un agrégat. C'est une **projection** : il se refait à chaque adoption d'une version, depuis les skills. Le corriger à la main n'a pas de sens ; on corrige le skill.

## La phase : trois plafonds

La phase dit jusqu'où un conteneur agentique peut aller : `dry-run` (rien de visible), `draft` (un brouillon), ou `live` (l'envoi). Elle a trois plafonds, chacun sur un vecteur distinct :

| Plafond | Qui le tient | Ce qu'il dit |
|---|---|---|
| La version du moteur | TPB | Jusqu'où on fait confiance à ce moteur |
| L'instance | Son propriétaire | Ce qu'il permet chez lui (par exemple l'ombre de PXP, qui plafonne ses instances en `dry-run`) |
| La séquence | Son auteur | Ce que le graphe sait faire sans risque |

La campagne porte en plus sa propre décision. Le planificateur calcule **une seule fois** la phase qui s'applique : la plus basse de toutes.

## Une projection n'est pas un doublon

Le plafond de l'instance appartient à tpb-genai-agents. Le planificateur en tient une **projection**, nourrie par l'événement « le plafond de phase d'une instance a changé ». Un seul BC écrit le plafond ; l'autre le lit par son événement. C'est un patron des frontières, pas une copie.

## Qui monte une phase

Aujourd'hui, monter la phase d'une instance est le geste de Matthieu, sur une preuve (partie 7). Je recommande (décision P3 de l'étude du lancement) que ce geste passe au rôle superviseur du client, avec un seuil écrit par moteur, quand TPB aura trois clients.

## À retenir

- L'intention choisit le skill ; le catalogue est une projection des skills.
- La phase a trois plafonds ; la plus basse s'applique, calculée une seule fois.
- Le planificateur lit le plafond de l'instance par un événement : un écrivain, une projection.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », section 3.
