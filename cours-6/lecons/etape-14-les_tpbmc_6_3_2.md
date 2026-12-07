# L'agentic container : des workflows pour ce qui se répète

Le second monde est l'**agentic container**, le conteneur de la partie 2. C'est lui que TPB vend, un par domaine.

## Ce qu'il fait

L'agentic container traite ce qui se répète : un ticket de support, une Shipment Request, une relance, un code de vérification à classer. Il ne cherche pas quoi faire. Un workflow le lui dit.

Matthieu, le 3 décembre 2026 : « quand on parle à un agent de support, on parle pas à un agent en fait, on parle à un workflow. Un message, il rentre dans une pile et du coup, il n'est pas immédiatement traité par un LLM ».

## Le chemin d'un message

1. **Le tri** lit le message et reconnaît son domaine (partie 2).
2. **Le catalogue d'intentions** du conteneur reconnaît ce que le message demande. Il choisit le skill sans modèle.
3. **Le workflow** prend la suite. Dans l'ERD, un workflow est une **campagne** (ce qui le déclenche) et sa **séquence** (le graphe de ses étapes).
4. Quand c'est possible, un **flow** répond sans LLM : une sous-séquence déterministe.
5. Sinon, un agent **Sonnet** reçoit le cas déjà préparé (le context priming) et un skill court. Il écrit sa réponse.
6. Une **règle** ou un guardrail de l'instance vérifie la réponse avant son départ.

## La phase

Un conteneur naît en **dry-run** : il fait tout, sauf l'envoi. Il passe ensuite en **brouillon** : une personne valide chaque réponse dans tpb-approval. Il n'envoie seul qu'après des semaines de brouillons acceptés sans retouche. Monter une phase est le geste d'un humain, sur une preuve (partie 7).

## Ce qu'il coûte

Un ticket de support dans l'agentic container coûte environ **0,14 $**, contre 0,90 $ chez Gorgias. Pour tenir 85 % de marge au prix de Gorgias, il doit passer sous 0,135 $ (partie 8).

## À retenir

- L'agentic container traite ce qui se répète, par des workflows.
- Un workflow est une campagne et sa séquence ; un flow répond sans LLM.
- L'agent du conteneur tourne sous Sonnet, sur un cas déjà préparé.
- Un conteneur naît en dry-run, et un humain monte sa phase sur la preuve.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), parties « Ce que l'ERD contient aujourd'hui » et « Les deux mondes, pièce par pièce » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Le coût d'un ticket ».
