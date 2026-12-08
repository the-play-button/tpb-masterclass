# Exercice : placer un travail sur le miroir

**Ce que tu sauras faire.** Prendre un travail réel chez un client, dire dans quel monde il tourne aujourd'hui, et quelles pièces il doit traverser pour descendre dans son conteneur.

**Pourquoi chez un client.** Ton premier mois chez un client, c'est ce geste, répété : un travail arrive, tu le places sur le miroir, et tu décides s'il reste dans la factory ou s'il descend. Le faire bien, c'est faire baisser la facture du client sans perdre la qualité de ses réponses.

## La méthode

Pour chaque travail, réponds à quatre questions :

1. **Se répète-t-il ?** Si non, il reste dans la factory.
2. **Quelles pièces lui faut-il dans le container ?** Intentions, skill court, actions, context priming, règle, flow.
3. **Ces pièces sont-elles comblées ?** Lis l'état du miroir (leçon 7).
4. **Quelle mesure le fera descendre ?** Un rejeu sous Sonnet, un nombre de réponses identiques, deux moteurs qui appellent le même script.

## Les travaux

1. Un client de restaurant demande chaque soir le chiffre d'affaires du jour, par plat.
2. Un client demande une seule fois de brancher son nouvel outil de paie.
3. Le support d'une boutique reçoit trente fois par jour « je n'ai pas reçu mon code promo ».
4. Une voie de la factory relit chaque semaine les erreurs d'un projet et ouvre les corrections.
5. Un conteneur Lead sales reçoit une réponse de prospect dans une langue que son skill ne couvre pas.

## Le corrigé

1. **Il descend.** Il se répète chaque soir. Il lui faut une action du moteur (le calcul par plat) et un flow qui envoie le chiffre sans LLM. La mesure : la même forme de réponse part telle quelle vingt fois.
2. **Il reste dans la factory.** Il ne se répète pas : c'est un travail d'intégration, fait une fois par une voie.
3. **Il descend vite.** Le volume est fort. Il lui faut une intention, un skill court (« SI le code n'est pas arrivé ALORS renvoie-le »), et une action qui renvoie le code. La mesure : un rejeu sous Sonnet au moins aussi bon qu'Opus.
4. **Il peut descendre, mais une pièce est ouverte.** La relecture se répète chaque semaine, mais le workflow de la factory est ouvert sur le miroir : ses orchestrateurs sont encore des agents. Il reste dans la factory, sous un méta-agent Opus, jusqu'à ce que l'usine passe en mode conteneur.
5. **Il monte.** C'est un cas inconnu pour ce conteneur. Il fait un passage de main. Si ces réponses reviennent souvent, un skill de cette langue descendra ensuite.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| On place chaque travail avec quatre questions | On fait descendre tout ce qui paraît simple | Un travail qui paraît simple peut toucher une pièce encore ouverte. Le coût : quelques minutes de lecture du miroir pour chaque travail. |
| Un travail descend seulement sur une mesure | Il descend dès qu'il se répète | La répétition dit qu'il faut descendre ; la mesure dit que le conteneur fait aussi bien. Le coût : un rejeu avant chaque descente. |

## À retenir

- Un travail se place sur le miroir par quatre questions : la répétition, les pièces, leur état, la mesure.
- Une pièce ouverte retient un travail dans la factory, même s'il se répète.
- L'inconnu monte toujours ; le répété descend sur sa mesure.

Source : [le miroir entre l'agentic factory et l'agentic container](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/7-le-miroir-factory-container.md) ; [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « L'évolution de chaque pièce ».
