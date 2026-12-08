# L'état du miroir : ce qui est comblé, en cours, ouvert

**Ce que tu sauras faire.** Lire l'état de chaque pièce du miroir : comblée, en cours ou ouverte. Dire ce qui manque encore à chaque pièce ouverte. Prévenir un client de ce que la cible ne fait pas encore.

**Pourquoi chez un client.** Un client croit souvent que tout ce qui est dans la cible marche déjà. Si tu lui promets une pièce encore ouverte, il découvre le trou en production. Le FDE qui connaît l'état du miroir dit ce qui marche, ce qui arrive, et comment on contourne un trou en attendant.

## Les trois états

- **Comblé** : la pièce a sa forme des deux côtés, et un commit le prouve.
- **En cours** : une partie est faite ; il reste un geste nommé.
- **Ouvert** : le trou est connu, et un plan le porte.

## Ce qui est comblé

- **Les deux sortes de skills** : la règle, l'outil qui lit la sorte, les outils de création et de mise à jour, et le check `container_skill_shape`. Les 110 skills de conteneur du miroir passent l'épreuve de forme.
- **L'agent** : un même contrat de profil d'agent sert la version d'un moteur et le canal de la factory.
- **Le contrat de thème du SDK React** : un relevé fait sur le bastion a montré que neuf applications ne lisaient pas les couleurs du SDK ; elles les lisent toutes, et un check le tient.

## Ce qui est en cours

| Pièce | Ce qui est fait | Ce qui manque |
|---|---|---|
| De l'intention au skill | La recherche de skills lit les intentions, et le rang du skill activé s'enregistre | Lire la mesure : le premier résultat doit être le bon dans 90 % des cas |
| Retour sur un guardrail | Le verdict d'un guardrail s'enregistre sur la trace, à la fin du tour | Faire passer l'outil de retour de la factory par ce chemin, puis prouver un vrai verdict enregistré |
| Mesure et coût | Chaque activation enregistre son skill et son rang | Rattacher le coût d'un travail de la factory à son skill |

## Ce qui est ouvert

| Pièce | Le trou | Ce qui le comblera |
|---|---|---|
| Skill | Le container n'a pas de ligue, et la factory n'épingle pas ses skills | Les ligues de skills, conçues depuis la cible |
| Guardrail | Le container ne rattache pas un guardrail à un skill | Un guardrail qui appartient à son skill, et des stades jusqu'au petit modèle |
| Workflow et flow | La factory n'a pas de graphe, et une réponse passe toujours par un modèle | L'usine en mode conteneur : ses orchestrateurs deviennent des workflows |
| Règle | Aucune règle n'est jouée hors des guardrails | Une phrase qui se répète devient un guardrail, puis une règle |
| Suggestion | Le sort d'un brouillon de la factory n'est pas mesuré | Le tri mesure le sort de chaque brouillon |
| Mémoire | Deux magasins : les mémoires de COGS et les pages de l'instance | Une capitalisation dans les skills |
| Amélioration | Le dream de la factory ne met pas les skills à jour | Le dream qui propose les mises à jour de skills |
| Passage de main | Un conteneur client ne passe pas encore la main à la factory | Un conteneur sans procédure passe la main |
| Identité | Un agent de la factory agit avec les droits d'une personne | L'échange de jetons, qui touche le cœur sécurité du bastion et attend l'accord de Matthieu |
| Context priming | Rien ne produit les amorces par la répétition | Des amorces nées des cas répétés |

## Exemple : ce que tu dis à un client

Un client demande : « Quand mon conteneur ne sait pas faire, est-ce que la factory reprend seule ? » L'état du miroir te donne la réponse : la pièce « passage de main » est ouverte. Tu lui dis : « Pas encore seule. Aujourd'hui, le cas va au rôle superviseur de ton instance, qui le remonte. Le passage de main automatique est le prochain chantier. »

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un état par pièce, prouvé par un commit ou porté par un plan | Un pourcentage d'avancement global | Un pourcentage cache le trou qui gêne ton client ; un état par pièce le nomme. Le coût : un document à tenir à jour à chaque pièce comblée. |
| Le retour sur un guardrail passe par un seul chemin, la trace | Garder le fichier de la factory et la trace du container | Deux chemins pour le même fait divergent, et personne ne sait lequel croire. Le coût : l'ancien historique ne migre pas, faute de trace de cas. |
| L'identité déléguée attend l'accord de Matthieu | L'agent garde les droits d'une personne en attendant | Le cœur sécurité du bastion ne change pas sans son accord. Le coût : la factory agit encore avec les droits d'une personne. |

## Exercice

Un client veut que son conteneur apprenne seul de ses erreurs. Lis le tableau, puis dis-lui ce qui marche aujourd'hui, ce qui ne marche pas encore, et ce qu'il peut faire en attendant.

## À retenir

- Une pièce est comblée, en cours ou ouverte ; chaque état a sa preuve ou son plan.
- Les deux sortes de skills et l'agent sont comblés.
- Le workflow de la factory, le passage de main vers la factory et l'identité déléguée sont encore ouverts : ne les promets pas.

Source : [le miroir entre l'agentic factory et l'agentic container](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/7-le-miroir-factory-container.md), parties « Les pièces, une par une » et « Ce que les autres chantiers ont ajouté au miroir ».
