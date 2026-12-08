# Exercice : suivre trois messages réels de bout en bout

Le 6 décembre 2026 à 18:27 UTC, trois messages sont arrivés dans les boîtes de TPB. Matthieu en a fait un cas d'école : « Agentic Container into supervisor into moi ». L'expéditeur du troisième est anonymisé.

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

## À retenir

- Suis toujours un message nœud par nœud : tri, conteneur, SUPERVISOR, humain.
- Un message bien traité par le SUPERVISOR n'est pas fini : sa décision doit revenir au tri ou au conteneur agentique, comme une règle ou une amélioration.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Le cas d'école : trois messages du 06/12 à 18:27 UTC ».
