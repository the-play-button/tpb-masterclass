# Qui décide quoi : le client, son superviseur, Matthieu

**Ce que tu sauras faire.** Dire, pour chaque couche du produit, qui la possède et ce que le client peut y changer. Envoyer une demande de capacité au bon endroit. Expliquer la différence entre une phase et l'ombre.

**Pourquoi chez un client.** Un client demande souvent de changer une chose qui n'est pas à lui : le comportement d'un moteur, une fonction qui manque, la phase d'un conteneur. Si le FDE accepte, il code chez ce client une version que personne d'autre n'aura, et le produit se divise. S'il refuse sans explication, le client se sent ignoré. Avec des frontières claires, le FDE dit oui à ce qui est au client, et envoie le reste au bon endroit.

## Les couches et leurs propriétaires

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur d'un domaine et ses versions | TPB | Rien : une version nouvelle atteint son instance par adoption |
| La roadmap du produit | TPB, et Matthieu seul pour son contenu | Demander une capacité, suivre sa demande |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur |
| Les skills de son organisation | Le client | Écrire, épingler, retirer ses skills |
| La phase de chaque instance | Matthieu aujourd'hui, le client demain, sur la preuve | Demander la montée |
| Ses connexions | Le client, par le bastion | Consentir, retirer |

Un **moteur** est ce que TPB construit une fois pour un domaine et publie en versions figées. Une **instance** est ce moteur installé pour une organisation, avec ses réglages : c'est le conteneur agentique de cette organisation pour ce domaine. Tu verras ces mots en détail dans la partie 5.

## La demande d'un client ne décide pas du produit

Un client demande souvent une capacité que le produit n'a pas. Ce n'est pas au FDE de la coder chez lui. La demande va à la roadmap de TPB, par l'**agent de roadmap**, un agent final du conteneur Product de TPB.

Cet agent avance la demande sans Matthieu seulement si quatre conditions tiennent ensemble :
1. l'élément est déjà dans la roadmap ;
2. son design porte la validation de Matthieu ;
3. son coût estimé tient dans l'enveloppe ;
4. l'agentic factory n'est pas gelée.

Sinon, il pose une question produit à Matthieu dans tpb-approval. Le client entend alors : « J'ai transmis ta demande à l'équipe produit. »

## La phase et l'ombre

Chaque instance a une **phase** : `dry-run` (elle travaille et n'envoie rien), `draft` (un humain valide chaque envoi), puis `live` (elle envoie seule). Une instance naît en `dry-run`. Monter une phase est un geste humain, sur une preuve.

L'**ombre** (shadow) n'est pas une phase. C'est un réglage de l'instance qui la plafonne en `dry-run`, quelle que soit la phase de ses campagnes. Il ne sert qu'à une preuve, quand l'instance travaille à côté d'un outil qu'elle doit égaler, comme chez PXP pendant la preuve face à Gorgias.

Un conteneur qui reproduit le travail d'une personne n'est donc pas en ombre. Le conteneur Accounting qui refait le travail de l'expert-comptable d'un client fait son travail normal : c'est le fonctionnement nominal d'un conteneur agentique.

## Exemple : trois demandes d'un même client

- « Je veux que les réponses soient signées par Claire, pas par le service client. » C'est un réglage de son instance : le FDE le change avec lui.
- « Je veux que le conteneur calcule aussi mes frais de port vers la Suisse. » Le moteur ne le fait pas : la demande va à la roadmap.
- « Je veux que le conteneur envoie seul dès demain. » C'est une montée de phase : elle se fait sur la preuve, par le titulaire de ce geste.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le client ne change jamais le moteur | Une copie du moteur modifiée pour chaque client | Une copie modifiée ne reçoit plus les améliorations des autres. Le coût : un client attend la roadmap pour une capacité nouvelle. |
| L'agent de roadmap avance seul sous quatre conditions | Chaque demande attend Matthieu | Matthieu ne relit que ce qui sort du cadre qu'il a validé. Le coût : un cadre à tenir à jour, et un risque de demande avancée trop vite si une condition est mal lue. |
| L'ombre est un réglage, pas une phase | Une quatrième phase « ombre » | Une phase dit ce que fait une campagne ; l'ombre dit ce qu'une instance a le droit de faire pendant une preuve. Les mélanger cache qui plafonne quoi. Le coût : deux notions à lire au lieu d'une. |

## Exercice

Un client te demande trois choses : ajouter une boîte e-mail au tri, retirer un skill qu'il a écrit, et faire répondre le conteneur en allemand alors que le moteur ne gère que le français et l'anglais. Pour chacune, dis qui la possède et ce que tu fais.

## À retenir

- TPB possède le moteur et la roadmap ; le client possède sa configuration, ses skills et ses connexions.
- Une demande de capacité va à la roadmap, jamais à un développement chez le client.
- Monter une phase est le geste d'un humain, sur la preuve. L'ombre est un réglage de preuve, pas une phase.

Source : l'étude « Comment je lance mon produit », parties « Ce que nous vendons » et « La roadmap et son agent » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
