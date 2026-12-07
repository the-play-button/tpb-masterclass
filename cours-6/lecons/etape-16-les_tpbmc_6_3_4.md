# Un cas passe de la factory au container : la répétition décide

Les deux mondes ne sont pas fermés. Un cas va de l'un à l'autre, dans les deux sens.

## La règle

Matthieu, le 6 décembre 2026 :

> « quand on a un cas qu'on a déjà vu, qui est répété, qui s'automatise bien, ça va dans un agentic container. Sinon, ça escalade vers l'agentic factory. »

- **Du container vers la factory** : un cas inconnu fait un **passage de main**. Le conteneur agentique n'a pas de procédure pour ce cas ; l'agentic factory reprend.
- **De la factory vers le container** : un cas qui se répète **descend**. Ce que la factory a appris devient une séquence du moteur de son domaine.

## Deux journées de Julien (WGE)

- Julien écrit : « Prépare la Shipment Request de la commande Guyard de demain. » Le conteneur agentique Delivery de WGE la calcule par une action de son moteur et la pousse en brouillon dans tpb-approval. Aucune voie de la factory ne tourne.
- Julien écrit : « Je veux un suivi des retards de mes fournisseurs chaque lundi. » Aucun moteur n'a de séquence pour ce travail. La demande remonte : elle devient un élément de la roadmap (leçon 5), puis un travail de la factory.

## Comment un cas descend : le découpage

Un skill de la factory ne se copie pas dans le conteneur. Il se **découpe** :

- le cas répété devient des **intentions** ;
- les données à chercher deviennent du **contexte préparé** avant l'agent (le context priming) ;
- les scripts deviennent des **actions** du moteur ;
- le jugement qui reste devient un **skill court**, pour Sonnet.

Le nouveau skill ne sert qu'après un rejeu sur des cas réels. Le skill de la factory reste, pour les cas inconnus.

## Une pièce monte d'un stade seulement sur sa mesure

Chaque pièce évolue par stades, « comme un Pokémon ». Une pièce ne monte d'un stade que si sa mesure le prouve, sur un rejeu de cas réels. Quelques exemples :

| Pièce | Ce qui la fait monter |
|---|---|
| Skill | Trois réponses concordantes à « qu'est-ce qui t'aurait aidé ? », puis un rejeu sous Sonnet au moins aussi bon qu'Opus |
| Flow | La même réponse part telle quelle au moins 20 fois |
| Script | Deux moteurs l'appellent, ou il écrit dans un BC : il devient une action |
| Orchestrateur | Ses battements finissent souvent sans geste nouveau : il devient un workflow |

## À retenir

- L'inconnu monte à la factory ; le répété descend au container.
- Un skill descend par découpage, jamais par copie.
- Une pièce ne monte d'un stade que sur une mesure.

Source : la doctrine de TPB, § 22 ; [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « L'évolution de chaque pièce » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Le parcours d'un client : Julien (WGE) ».
