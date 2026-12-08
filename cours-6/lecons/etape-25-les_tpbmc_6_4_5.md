# Le flux de l'usine, à part : le builder et l'assistant

Il existe un second flux, qui ne passe pas par le tri. Un FDE doit savoir le distinguer du premier.

## Le flux de l'usine

Quand Matthieu écrit au SUPERVISOR, il contourne le tri. C'est son rôle de **constructeur** (le builder) : il fait construire le produit par l'agentic programming factory. Ce flux est celui de l'usine, pas celui du produit.

## L'assistant du client

Le client, lui, n'écrit pas au SUPERVISOR. Il aura un **assistant** : une campagne du conteneur agentique Strategy de son organisation, avec son agent final. L'assistant reçoit les messages du dirigeant, les confie aux conteneurs agentiques par le tri, et rend le résultat. Ses messages suivent donc le flux cible des leçons 1 à 4.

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

## À retenir

- Matthieu écrit au SUPERVISOR : c'est le flux de l'usine, celui du constructeur.
- Le client écrit à son assistant : ses messages suivent le flux du produit, par le tri.
- Les deux flux ne se mélangent pas : coût, sécurité et mesure l'exigent.

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Le flux cible d'un ticket » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « Ce que nous vendons ».
