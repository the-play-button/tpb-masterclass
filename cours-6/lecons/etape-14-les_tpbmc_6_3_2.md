# L'agentic container : des workflows pour ce qui se répète

Le second monde est l'**agentic container** : l'ensemble des conteneurs agentiques de la partie 2, un par domaine dans chaque organisation. C'est ce que TPB vend.

## Ce qu'il fait

Un conteneur agentique traite ce qui se répète : un ticket de support, une Shipment Request, une relance, un code de vérification à classer. Son agent final ne cherche pas quoi faire : une séquence le lui dit.

Matthieu, le 3 décembre 2026 : « quand on parle à un agent de support, on parle pas à un agent en fait, on parle à un workflow. Un message, il rentre dans une pile et du coup, il n'est pas immédiatement traité par un LLM ».

## Le chemin d'un message

1. **Le tri** lit le message et reconnaît son domaine (partie 2).
2. **L'intention** du message (ce qu'il demande) est reconnue, par des règles puis un petit modèle (Haiku). Le **catalogue d'intentions** de l'instance relie cette intention à son skill, sans modèle.
3. **Le workflow** prend la suite. Dans l'ERD, un workflow est une **campagne** (ce qui le déclenche) et sa **séquence** (le graphe de ses étapes).
4. Quand c'est possible, un **flow** répond sans LLM : une sous-séquence déterministe.
5. Sinon, l'**agent final** du conteneur, sous **Sonnet**, reçoit le cas déjà préparé (le context priming) et un skill court. Il écrit sa réponse.
6. Une **règle** ou un guardrail de l'instance vérifie la réponse avant son départ.

## La phase

Une instance naît en **`dry-run`** : elle fait tout, sauf l'envoi. Elle passe ensuite en **`draft`** : une personne valide chaque réponse dans tpb-approval. Elle passe en **`live`**, et envoie seule, seulement après des semaines de brouillons acceptés sans retouche. Monter une phase est le geste d'un humain, sur une preuve (partie 7).

## Ce qu'il coûte

Un ticket du conteneur support de PXP, sous Sonnet, coûte environ **0,14 $**, contre 0,90 $ chez Gorgias. Pour tenir 85 % de marge au prix de Gorgias, il doit passer sous 0,135 $ (partie 8).

## À retenir

- Un conteneur agentique traite ce qui se répète, par des workflows.
- Un workflow est une campagne et sa séquence ; un flow répond sans LLM.
- L'agent final du conteneur tourne sous Sonnet, sur un cas déjà préparé.
- Une instance naît en `dry-run`, et un humain monte sa phase sur la preuve.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), parties « Ce que l'ERD contient aujourd'hui » et « Les deux mondes, pièce par pièce » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Le coût d'un ticket ».
