# Un cas passe de la factory au container : la répétition décide

**Ce que tu sauras faire.** Dire dans quel sens un cas passe d'un monde à l'autre, et pourquoi. Découper un skill de la factory en pièces du conteneur. Dire quelle mesure fait monter une pièce d'un stade.

**Pourquoi chez un client.** Le jour de l'installation, le conteneur d'un client sait peu de choses, et beaucoup de cas remontent à la factory. Chaque cas qui se répète et descend dans son conteneur baisse son coût et accélère ses réponses. Le FDE qui pilote ce passage fait baisser la facture du client mois après mois.

## La règle

Matthieu :

> « quand on a un cas qu'on a déjà vu, qui est répété, qui s'automatise bien, ça va dans un agentic container. Sinon, ça escalade vers l'agentic factory. »

- **Du container vers la factory** : un cas inconnu fait un **passage de main**. Le conteneur agentique n'a pas de procédure pour ce cas ; l'agentic factory reprend.
- **De la factory vers le container** : un cas qui se répète **descend**. Ce que la factory a appris devient une séquence du moteur de son domaine.

## Exemple : deux demandes de Julien (WGE)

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

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| La répétition décide du monde d'un cas | Une personne décide, cas par cas, ce qui va au conteneur | La répétition se mesure, sans avis ; un cas descend quand il revient. Le coût : il faut compter les cas, et les premiers passent par la factory, au prix fort. |
| Un skill descend par découpage | Le skill de la factory est copié dans le conteneur | Une copie garde la longueur et les scripts : Sonnet la lit mal et la marge fond. Le coût : chaque descente est un vrai travail de la factory. |
| Une pièce monte d'un stade seulement sur un rejeu | Elle monte dès qu'elle paraît prête | Un stade monté trop tôt envoie des réponses fausses à des clients. Le coût : un rejeu sur des cas réels avant chaque montée. |
| Le skill de la factory reste après la descente | Il est retiré une fois le cas descendu | Un cas voisin, encore inconnu, en a besoin. Le coût : deux textes vivent pour le même savoir. |

## Exercice

Un conteneur Help desk passe la main à la factory pour « changer l'adresse de livraison d'une commande déjà partie », quinze fois cette semaine. Dis si ce cas doit descendre, puis liste ce que deviennent ses intentions, ses données, ses scripts et son jugement.

## À retenir

- L'inconnu monte à la factory ; le répété descend au container.
- Un skill descend par découpage, jamais par copie.
- Une pièce ne monte d'un stade que sur une mesure.

Source : la doctrine de TPB, § 22 ; [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « L'évolution de chaque pièce » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Le parcours d'un client : Julien (WGE) ».
