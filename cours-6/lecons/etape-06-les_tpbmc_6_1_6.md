# Le lancement : Julien d'abord, puis Enguerrand

**Ce que tu sauras faire.** Choisir le premier client d'un lancement, et dire pourquoi. Dérouler les sept étapes du parcours d'un client, de l'installation au `live`. Distinguer un cas qui reste dans le conteneur d'un besoin qui va à la roadmap.

**Pourquoi chez un client.** Le premier client prouve que le produit marche, ou qu'il ne marche pas. Un premier client mal choisi (sans identités, sans cas réguliers, sans temps) fait échouer la preuve pour de mauvaises raisons. Le FDE qui connaît le parcours sait aussi à chaque instant à quelle étape en est son client, et ce qui manque pour passer à la suivante.

## Le choix du premier client

L'étude du lancement recommande de commencer par **Julien, de Wonder-Grip Europe (WGE)**, puis **Enguerrand, de Project X Paris (PXP)**.

Julien d'abord, pour trois raisons :
- il a déjà son identité au bastion, dans l'organisation de WGE ;
- WGE a déjà ses instances : le tri, auto-reply et quatorze conteneurs agentiques de domaine, avec des skills outillés ;
- ses premiers cas sont connus et réguliers : la Shipment Request (environ 26 par mois) et le Production Order (environ 11 par mois).

Enguerrand vient ensuite, après la création de son identité dans l'organisation de PXP. Les instances de PXP restent en ombre jusque-là : elles sont plafonnées en `dry-run`, et rien ne part vers un client de PXP.

## Le parcours d'un client, en sept étapes

1. **Les identités** : la personne a son identité au bastion ; chaque connexion est consentie par son titulaire.
2. **L'installation** : le tri, puis le moteur de chacun de ses domaines. Chaque instance naît en `dry-run`.
3. **La preuve, conteneur par conteneur** : un rejeu de son historique réel (un backtest), puis une ombre sur ses messages en direct, comme pour Gorgias.
4. **La montée de phase sur la preuve** : `draft` d'abord, `live` après des semaines de brouillons acceptés sans retouche.
5. **Le front joignable** sur le canal qu'il utilise déjà : sa boîte e-mail, puis WhatsApp.
6. **La boucle de retour** : chaque passage de main suit sa cause, et chaque décision du tri peut devenir une règle.
7. **La mesure mensuelle** : le coût de chaque ticket et la marge de chaque instance.

## Exemple : deux journées de Julien

- Julien écrit : « Prépare la Shipment Request de la commande de demain. » Le conteneur agentique Delivery de WGE la calcule par une action de son moteur et la pousse en brouillon dans tpb-approval. Aucune voie de l'agentic factory ne tourne.
- Julien écrit : « Je veux un suivi des retards de mes fournisseurs chaque lundi. » Aucun moteur n'a de séquence pour ce travail. La demande va à la roadmap.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un premier client déjà outillé (WGE) | Le client au plus gros volume | Un gros volume sans identités ni instances passe ses premières semaines en installation. Le coût : la preuve porte sur des volumes plus petits. |
| La preuve avant toute montée de phase | Un `live` rapide, corrigé en route | Une erreur envoyée à un client du client ne se rattrape pas. Le coût : des semaines de brouillons avant le premier envoi seul. |
| Le canal que le client utilise déjà | Une application nouvelle pour lui | Un client n'apprend pas un outil de plus pour parler à son conteneur. Le coût : TPB se branche sur chaque canal (e-mail, WhatsApp). |

## Exercice

Un nouveau client a des identités au bastion, mais aucune instance, et des cas irréguliers. Dis à quelle étape du parcours il en est, ce que tu fais cette semaine, et ce qui manque avant sa première montée de phase.

## À retenir

- Le premier client est celui qui a déjà les identités, des instances et des cas réguliers.
- Le parcours va de l'installation en `dry-run` au `live`, sur la preuve.
- Un cas connu reste dans le conteneur agentique ; un besoin nouveau va à la roadmap.

Source : l'étude « Comment je lance mon produit », partie « Le parcours d'un client : Julien (WGE) » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
