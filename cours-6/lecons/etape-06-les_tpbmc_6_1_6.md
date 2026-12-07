# Le lancement : Julien d'abord, puis Enguerrand

Le premier client d'un produit compte plus que les suivants : c'est lui qui prouve que le produit marche. L'étude du lancement recommande de commencer par **Julien, de Wonder-Grip Europe (WGE)**, puis **Enguerrand, de Project X Paris (PXP)** (recommandation P1, que Matthieu n'a pas contestée le 6 décembre 2026).

## Pourquoi Julien d'abord

- Il a déjà son identité au bastion, dans l'organisation de WGE.
- WGE a 16 instances installées le 7 décembre 2026 : le tri, auto-reply et quatorze conteneurs agentiques de domaine. Elle a aussi des skills outillés.
- Ses premiers cas sont connus et réguliers : la Shipment Request (environ 26 par mois) et le Production Order (environ 11 par mois).

Enguerrand vient ensuite, après la création de son identité dans l'organisation de PXP. Les instances de PXP restent en ombre jusque-là : elles sont plafonnées en `dry-run`, et rien ne part vers un client de PXP.

## Le parcours d'un client, en sept étapes

1. **Les identités** : la personne a son identité au bastion ; chaque connexion est consentie par son titulaire.
2. **L'installation** : le tri, puis le moteur de chacun de ses domaines. Chaque instance naît en `dry-run`.
3. **La preuve, conteneur par conteneur** : un rejeu de son historique réel (un backtest), puis une ombre sur ses messages en direct, comme pour Gorgias.
4. **La montée de phase sur la preuve** : `draft` d'abord, `live` après des semaines de brouillons acceptés sans retouche.
5. **Le front joignable** sur le canal qu'il utilise déjà : sa boîte e-mail, puis WhatsApp.
6. **La boucle de retour** : chaque passage de main suit sa cause, et chaque décision du tri peut devenir une règle.
7. **La mesure mensuelle** : le coût de chaque ticket et la marge de chaque instance.

## Deux journées types

- Julien écrit : « Prépare la Shipment Request de la commande Guyard de demain. » Le conteneur agentique Delivery de WGE la calcule par une action de son moteur et la pousse en brouillon dans tpb-approval. Aucune voie de l'agentic factory ne tourne.
- Julien écrit : « Je veux un suivi des retards de mes fournisseurs chaque lundi. » Aucun moteur n'a de séquence pour ce travail. La demande va à la roadmap.

## À retenir

- Le premier client est celui qui a déjà les identités, des instances et des cas réguliers.
- Le parcours va de l'installation en `dry-run` au `live`, sur la preuve.
- Un cas connu reste dans le conteneur agentique ; un besoin nouveau va à la roadmap.

Source : l'étude « Comment je lance mon produit », partie « Le parcours d'un client : Julien (WGE) » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
