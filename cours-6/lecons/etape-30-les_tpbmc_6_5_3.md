# L'intention et la phase

**Ce que tu sauras faire.** Dire d'où vient le catalogue d'intentions, et pourquoi on ne le corrige jamais à la main. Calculer la phase qui s'applique à partir de ses trois plafonds. Dire qui monte une phase.

**Pourquoi chez un client.** Deux questions reviennent chez un client : « pourquoi ce message a pris ce chemin ? » et « pourquoi rien n'est parti ? ». La première se lit dans l'intention, la seconde dans la phase. Le FDE qui sait les lire répond sans ouvrir le code.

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

Aujourd'hui, monter la phase d'une instance est le geste de Matthieu, sur une preuve (partie 7). Dans la cible, ce geste passe au rôle superviseur du client, avec un seuil écrit par moteur, quand TPB aura trois clients.

## Exemple : rien n'est parti

Le support d'un client a écrit dix bonnes réponses, et aucune n'est partie. Tu lis les plafonds : la version permet `live`, la campagne est en `live`, la séquence permet `live`, mais l'instance est plafonnée en `draft`. La phase qui s'applique est `draft` : les dix réponses attendent dans tpb-approval. Rien n'est cassé ; le client doit valider, ou décider de monter son plafond sur une preuve.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le catalogue d'intentions est une projection des skills | Un catalogue édité à la main dans l'instance | Le skill reste la seule source ; le catalogue ne diverge jamais de lui. Le coût : une intention se corrige dans son skill, puis par une adoption. |
| Trois plafonds, la plus basse s'applique | Une seule phase, sur l'instance | Chacun borne son vecteur : TPB son moteur, le client son organisation, l'auteur son graphe. Le coût : il faut lire trois valeurs pour comprendre la phase. |
| La phase se calcule une seule fois, au planificateur | Chaque étape vérifie la phase à nouveau | Un seul nœud décide (doctrine § 21). Le coût : le planificateur doit tenir la projection du plafond de l'instance à jour. |
| Le plafond de l'instance est lu par un événement | Le planificateur garde sa propre copie, écrite à la main | Un seul écrivain ; l'autre BC suit l'événement. Le coût : un événement à publier et à consommer. |
| Le superviseur du client montera la phase, avec un seuil par moteur | Matthieu monte toujours chaque phase | Le client décide chez lui, sur un seuil écrit. Le coût : un seuil à définir et à mesurer pour chaque moteur. |

## Exercice

L'instance d'un client est plafonnée en `live`, sa campagne est en `draft`, la séquence permet `live`, et la version du moteur est plafonnée en `dry-run`. Dis quelle phase s'applique, ce que voit le client, et qui peut changer chaque plafond.

## À retenir

- L'intention choisit le skill ; le catalogue est une projection des skills.
- La phase a trois plafonds ; la plus basse s'applique, calculée une seule fois.
- Le planificateur lit le plafond de l'instance par un événement : un écrivain, une projection.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », section 3.
