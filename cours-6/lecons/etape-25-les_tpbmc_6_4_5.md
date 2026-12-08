# Le flux de l'usine, à part : le builder et l'assistant

**Ce que tu sauras faire.** Distinguer le flux de l'usine du flux du produit : qui écrit, par quelle porte, ce qui répond, pour quel but. Dire pourquoi un client n'atteint jamais le SUPERVISOR.

**Pourquoi chez un client.** Un dirigeant veut souvent « parler à l'IA qui fait tout ». Il aura son assistant, pas le SUPERVISOR. Si tu le branches sur l'usine, il touche à tout l'outillage de TPB, et chaque message lui coûte un ticket de factory. Le FDE qui tient la frontière protège le client, TPB et la marge.

Il existe un second flux, qui ne passe pas par le tri.

## Le flux de l'usine

Quand Matthieu écrit au SUPERVISOR, il contourne le tri. C'est son rôle de **constructeur** (le builder) : il fait construire le produit par l'agentic programming factory. Ce flux est celui de l'usine, pas celui du produit.

## L'assistant du client

Le client, lui, n'écrit pas au SUPERVISOR. Il a un **assistant** : une campagne du conteneur agentique Strategy de son organisation, avec son agent final. L'assistant reçoit les messages du dirigeant, les confie aux conteneurs agentiques par le tri, et rend le résultat. Ses messages suivent donc le flux cible des leçons 1 à 4.

| | Le flux de l'usine | Le flux du produit |
|---|---|---|
| Qui écrit | Matthieu, le constructeur | Le client, ses équipes, ses clients |
| La porte | Le canal du SUPERVISOR | Le tri |
| Ce qui répond | Des voies de l'agentic factory | Les conteneurs agentiques des domaines |
| Son but | Construire et réparer le produit | Faire tourner l'entreprise du client |

## Pourquoi les séparer

- **Le coût.** Le flux de l'usine coûte un ticket de factory (environ 18 $). Le flux du produit vise moins de 0,135 $ par ticket.
- **La sécurité.** Le flux de l'usine a accès à tout l'outillage de TPB. Le client ne doit jamais l'atteindre.
- **La mesure.** La marge se mesure sur le flux du produit. Mélanger les deux fausserait les chiffres.

## Exemple : le compte rendu du lundi

Le dirigeant d'un client écrit à son assistant : « Prépare mon compte rendu de la semaine. » L'assistant demande les chiffres au conteneur Accounting et les deals au conteneur Lead sales, puis il rend un résumé. Tout passe par le flux du produit, pour quelques centimes. Le même jour, Matthieu écrit au SUPERVISOR : « Ajoute au compte rendu les retards de livraison. » C'est une capacité nouvelle : elle passe par le flux de l'usine, et une voie la construit.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Deux flux séparés | Un seul flux pour le constructeur et le client | Le client n'atteint jamais l'outillage de TPB, et la marge se mesure sur le seul flux du produit. Le coût : deux portes d'entrée, et une demande du client qui demande une capacité nouvelle doit remonter par un passage de main. |
| L'assistant du client est une campagne de Strategy | Un agent à part, hors des conteneurs | L'assistant suit le flux du produit, avec sa phase, ses droits et son coût. Le coût : il ne fait que ce que les conteneurs du client savent faire. |

## Exercice

Un dirigeant demande à son FDE l'accès « au même agent que Matthieu ». Écris en trois phrases ta réponse : ce qu'il aura, pourquoi, et comment une capacité nouvelle lui arrivera quand même.

## À retenir

- Matthieu écrit au SUPERVISOR : c'est le flux de l'usine, celui du constructeur.
- Le client écrit à son assistant : ses messages suivent le flux du produit, par le tri.
- Les deux flux ne se mélangent pas : coût, sécurité et mesure l'exigent.

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Le flux cible d'un ticket » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Ce que nous vendons ».
