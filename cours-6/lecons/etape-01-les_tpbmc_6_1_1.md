# Ce que TPB vend : un conteneur agentique par domaine

Ce chapitre s'adresse à un **FDE** (forward deployed engineer, l'ingénieur déployé chez le client). Un FDE ne fait pas que du code. Il installe le produit chez un client, il le règle, il prouve qu'il marche, et il fait remonter ce qui manque. Les cours 0 à 5 t'ont donné les bases : le framework, le DDD, les outils, le travail avec un agent. Ce chapitre te donne **la cible** : ce que TPB construit, et pourquoi.

## La phrase de départ

Matthieu, le 6 décembre 2026 : « contrairement à Gorgias, nous, ce qu'on va vendre, c'est une IA qui sait tout faire ».

Gorgias vend un seul conteneur agentique : celui du support client (le help desk). Il ne couvre que ce domaine. TPB vend un conteneur agentique pour **chaque domaine de l'entreprise du client**. Le support est un de ces domaines. La comptabilité, la vente, la livraison et la stratégie en sont d'autres.

## Pourquoi c'est possible

Une entreprise se décrit avec la même carte, quelle qu'elle soit : le framework The Perfect Business du cours 1. Ses domaines sont les mêmes partout. Un conteneur agentique qui tient un domaine chez un client le tient donc chez un autre. Seuls les réglages de son instance changent.

TPB construit donc **un moteur par domaine**, une seule fois, et le publie en versions figées. Une version porte les séquences du moteur (ses workflows), ses agents, ses skills et ses règles. Une organisation cliente installe le moteur de chaque domaine qu'elle prend. Elle a alors **son conteneur agentique** de ce domaine : une **instance** du moteur, avec ses réglages. Un conteneur agentique n'est pas un agent : il contient des agents.

Matthieu, le 7 décembre 2026, pour quatre organisations et dix-sept domaines : « […] je veux effectivement 4 fois 17 containers. Mais ça ne veut pas dire que je veux 4 fois 17 moteurs. Je veux juste 17 engines. » La partie 5 détaille ces mots.

## Ce qui change pour toi

Chez un client, tu ne construis pas un agent sur mesure. Tu installes pour lui les moteurs qui existent, tu règles chaque instance, et tu prouves qu'elle fait aussi bien que ce qu'il a. Une instance naît en phase `dry-run` : elle travaille et n'envoie rien. Elle passe ensuite en `draft` (une personne valide chaque envoi), puis en `live` (elle envoie seule). Chaque montée de phase est un geste humain, fait sur une preuve.

Ce qui manque au produit ne se code pas chez le client. La demande remonte à la roadmap de TPB (leçon 3).

## À retenir

- Gorgias vend un seul conteneur agentique, celui du support. TPB vend un conteneur agentique par domaine du framework.
- Un conteneur agentique contient des agents ; il n'est pas un agent.
- TPB publie un moteur par domaine. Le conteneur agentique d'une organisation est l'instance de ce moteur, et il naît en `dry-run`.
- Ton rôle de FDE : installer les instances, les régler, prouver leur travail et faire remonter ce qui manque.

Source : l'étude « Comment je lance mon produit », partie « Ce que nous vendons » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
