# Le flux de l'usine, à part : le builder et l'assistant

Il existe un second flux, qui ne passe pas par le tri. Un FDE doit savoir le distinguer du premier.

## Le flux de l'usine

Quand Matthieu écrit au SUPERVISOR, il contourne le tri. C'est son rôle de **constructeur** (le builder) : il fait construire le produit par l'agentic programming factory. Ce flux est celui de l'usine, pas celui du produit.

## L'assistant du client

Le client, lui, n'écrit pas au SUPERVISOR. Il aura un **assistant** : une campagne du domaine Strategy de son organisation. L'assistant reçoit les messages du dirigeant, les confie aux conteneurs par le tri, et rend le résultat. Ses messages suivent donc le flux cible des leçons 1 à 4.

| | Le flux de l'usine | Le flux du produit |
|---|---|---|
| Qui écrit | Matthieu, le constructeur | Le client, ses équipes, ses clients |
| La porte | Le canal du SUPERVISOR | Le tri |
| Ce qui répond | Des voies de l'agentic factory | Les conteneurs des domaines |
| Son but | Construire et réparer le produit | Faire tourner l'entreprise du client |

## Pourquoi les séparer

- **Le coût.** Le flux de l'usine coûte un ticket de factory (environ 18 $). Le flux du produit vise quelques centimes.
- **La sécurité.** Le flux de l'usine a accès à tout l'outillage de TPB. Le client ne doit jamais l'atteindre.
- **La mesure.** La marge se mesure sur le flux du produit. Mélanger les deux fausserait les chiffres.

## À retenir

- Matthieu écrit au SUPERVISOR : c'est le flux de l'usine, celui du constructeur.
- Le client écrit à son assistant : ses messages suivent le flux du produit, par le tri.
- Les deux flux ne se mélangent pas : coût, sécurité et mesure l'exigent.

Source : [l'étude du flux tracé](https://docs.google.com/document/d/1C9VpmdKQZc2yifgY0hHHEJ2FZhJTD6S1Eks1MHF86C8/edit), partie « Le flux cible d'un ticket » ; [l'étude du lancement](https://docs.google.com/document/d/1Ufp3AWdyO9SYFCcUMqf5IzR8wq0OAbJPLODmOk2AfOM/edit), partie « Ce que nous vendons ».
