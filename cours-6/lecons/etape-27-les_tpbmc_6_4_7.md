# Exercice : suivre trois messages réels de bout en bout

**Ce que tu sauras faire.** Suivre un message nœud par nœud : le tri, le conteneur, le SUPERVISOR, l'humain. Dire ce qui manque pour que le même genre de message ne remonte plus.

**Pourquoi chez un client.** Chaque semaine chez un client, tu liras des messages qui sont remontés trop haut. Ton travail est de trouver le nœud qui aurait dû les garder, et d'y ajouter la règle ou l'intention qui manque. Cet exercice part de trois vrais messages arrivés dans les boîtes de TPB.

Trois messages sont arrivés le même soir dans les boîtes de TPB. Matthieu en a fait un cas d'école : « Agentic Container into supervisor into moi ». L'expéditeur du troisième est anonymisé.

## Les messages

1. Un SMS de Klaviyo, avec un code de vérification.
2. Un e-mail d'Ente, avec un code de vérification.
3. Un e-mail d'un expert-comptable, au sujet de la reprise d'une société du groupe.

Pour chaque message, réponds à trois questions :

- Que fait le tri ?
- Que fait le SUPERVISOR ?
- Que fait l'humain ?

Puis réponds à une quatrième : qu'est-ce qui manque pour que le même genre de message ne remonte plus ?

## Le corrigé

| Le message | Le tri | Le SUPERVISOR | L'humain |
|---|---|---|---|
| Le SMS de Klaviyo | Il ne le range pas : la règle Klaviyo couvre l'e-mail, pas le SMS | Il sait que Matthieu remet à zéro son code TOTP, et il le classe en bruit | Rien |
| L'e-mail d'Ente | Il ne le range pas : aucune règle ne connaît Ente | Il le classe en bruit | Rien |
| L'e-mail de l'expert-comptable | Il ne le range pas | Il le confie à la voie d'Accounting, qui écrit un brouillon | Matthieu approuve le brouillon |

**Ce qui manque : le retour.** Les deux codes ont été bien classés, mais le tri n'a rien appris. Le prochain code d'Ente remontera de la même façon. La décision du SUPERVISOR doit revenir au tri sous forme de règle (partie 6).

## Les pièges

- **Un canal échappe à la règle.** La règle Klaviyo existe pour l'e-mail, pas pour le SMS. Une règle se pense par canal.
- **Un code de vérification n'est pas toujours du bruit.** Un agent qui se connecte l'attend parfois. Le classer en bruit peut casser une connexion.
- **Le troisième message aurait dû aller au conteneur agentique Accounting de l'organisation**, pas au SUPERVISOR. Le tri ne le rangeait pas : c'est une intention qui lui manque.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| La décision du SUPERVISOR revient au tri comme une règle | Le SUPERVISOR classe chaque code à la main, à chaque fois | Le même message ne coûte qu'une fois le prix d'Opus. Le coût : une règle à écrire et à tenir par expéditeur et par canal. |
| Une règle se pense par canal | Une règle par expéditeur, tous canaux confondus | Un même expéditeur n'écrit pas la même chose par SMS et par e-mail. Le coût : plus de règles. |
| Un code de vérification attendu par un agent n'est pas du bruit | Tout code de vérification est du bruit | Une connexion d'agent ne casse pas faute de son code. Le coût : le tri doit savoir quel agent attend quel code. |

## À retenir

- Suis toujours un message nœud par nœud : tri, conteneur, SUPERVISOR, humain.
- Un message bien traité par le SUPERVISOR n'est pas fini : sa décision doit revenir au tri ou au conteneur agentique, comme une règle ou une amélioration.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Le cas d'école ».
