# L'agentic container : des workflows pour ce qui se répète

**Ce que tu sauras faire.** Suivre le chemin d'un message dans un conteneur agentique : le tri, l'intention, le workflow, le flow, l'agent final, la règle. Dire dans quelle phase est une instance, et ce qui la fait monter.

**Pourquoi chez un client.** Le conteneur agentique est ce que TPB vend au client. Quand il demande « qui a écrit cette réponse ? » ou « pourquoi ce message n'est pas parti ? », la réponse est sur ce chemin. Le FDE qui le connaît trouve l'étape en cause, au lieu d'accuser « l'IA ».

## Ce qu'il fait

Le second monde est l'**agentic container** : l'ensemble des conteneurs agentiques de la partie 2, un par domaine dans chaque organisation. Un conteneur agentique traite ce qui se répète : un ticket de support, une Shipment Request, une relance, un code de vérification à classer. Son agent final ne cherche pas quoi faire : une séquence le lui dit.

Matthieu : « quand on parle à un agent de support, on parle pas à un agent en fait, on parle à un workflow. Un message, il rentre dans une pile et du coup, il n'est pas immédiatement traité par un LLM ».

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

## Exemple : « Où est ma commande ? »

Un client de PXP écrit au support. Le tri le remet au conteneur Help desk. Des règles reconnaissent l'intention « suivi de commande ». Le workflow va chercher la commande et son suivi chez le transporteur. Le suivi est clair : un flow écrit la réponse avec le lien de suivi, sans LLM. Si le suivi était bloqué depuis trois jours, l'agent final sous Sonnet recevrait la commande, le suivi et le skill « colis bloqué », puis il écrirait la réponse. En phase `draft`, la réponse attend la validation d'une personne dans tpb-approval.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un workflow avant tout LLM | Un agent qui lit chaque message et décide seul | Le workflow fait le travail répétitif sans modèle, et l'agent reçoit un cas déjà préparé. Le coût : chaque intention demande un travail de construction, et un cas nouveau n'a pas encore de workflow. |
| L'intention reconnue par des règles, puis par Haiku | Un grand modèle reconnaît chaque intention | Les règles ne coûtent rien et Haiku coûte peu. Le coût : les règles se tiennent à jour quand les messages changent. |
| L'agent final sous Sonnet | L'agent final sous Opus | Sonnet tient la marge de 85 %. Le coût : le skill doit être court et précis, parce que Sonnet juge moins bien seul. |
| Trois phases, montées par un humain | Une instance qui part en `live` tout de suite | Une réponse fausse envoyée à un client coûte sa confiance. Le coût : des semaines de brouillons avant l'envoi seul. |

## Exercice

Une réponse du conteneur Help desk d'un client est partie avec un mauvais numéro de suivi. Dis à quelles étapes du chemin la faute a pu naître, et ce que tu lis pour trouver la bonne.

## À retenir

- Un conteneur agentique traite ce qui se répète, par des workflows.
- Un workflow est une campagne et sa séquence ; un flow répond sans LLM.
- L'agent final du conteneur tourne sous Sonnet, sur un cas déjà préparé.
- Une instance naît en `dry-run`, et un humain monte sa phase sur la preuve.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), parties « Ce que l'ERD contient aujourd'hui » et « Les deux mondes, pièce par pièce » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Le coût d'un ticket ».
