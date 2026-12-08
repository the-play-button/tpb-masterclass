# Ce que TPB vend : un conteneur agentique par domaine

**Ce que tu sauras faire.** Dire en deux phrases ce que TPB vend, et en quoi c'est différent d'un outil de support comme Gorgias. Distinguer un moteur, une instance et un conteneur agentique. Expliquer à un client pourquoi son conteneur naît sans rien envoyer.

**Pourquoi chez un client.** Un client compare TPB à ce qu'il connaît déjà : un outil de support, un chatbot, un développement sur mesure. S'il croit acheter un agent sur mesure, il attend un projet sans fin et une facture de développement. S'il comprend qu'il achète un conteneur par domaine, déjà construit et réglé pour lui, il attend une installation, une preuve et une montée en charge. Ce chapitre s'adresse à un **FDE** (forward deployed engineer, l'ingénieur déployé chez le client) : c'est toi qui poses cette attente.

## Ce que fait un FDE

Un FDE ne fait pas que du code. Il installe le produit chez un client, il le règle, il prouve qu'il marche, et il fait remonter ce qui manque. Les cours 0 à 5 t'ont donné les bases : le framework, le DDD, les outils, le travail avec un agent. Ce chapitre te donne **la cible** : ce que TPB construit, et pourquoi.

## Un conteneur par domaine, pas un seul

Gorgias vend un seul conteneur agentique : celui du support client (le help desk). Il ne couvre que ce domaine. TPB vend un conteneur agentique pour **chaque domaine de l'entreprise du client**. Le support est un de ces domaines. La comptabilité, la vente, la livraison et la stratégie en sont d'autres.

Une entreprise se décrit avec la même carte, quelle qu'elle soit : le framework The Perfect Business du cours 1. Ses domaines sont les mêmes partout. Un conteneur agentique qui tient un domaine chez un client le tient donc chez un autre. Seuls les réglages changent.

## Le moteur, l'instance, le conteneur

- TPB construit **un moteur par domaine**, une seule fois, et le publie en versions figées. Une version porte les séquences du moteur (ses workflows), ses agents, ses skills et ses règles.
- Une organisation cliente installe le moteur de chaque domaine qu'elle prend. Elle obtient une **instance** de ce moteur, avec ses réglages.
- Cette instance est **son conteneur agentique** de ce domaine. Un conteneur agentique n'est pas un agent : il contient des agents.

Pour quatre organisations et dix-sept domaines, il y a donc 68 conteneurs agentiques, mais seulement 17 moteurs. La partie 5 détaille ces mots.

## Exemple : une boutique qui prend trois domaines

Une boutique en ligne prend le support, la comptabilité et la livraison. Tu installes pour elle trois moteurs : help-desk, accounting et delivery. Elle a alors trois conteneurs agentiques. Le conteneur du support lit ses e-mails de clients, celui de la comptabilité rapproche ses factures, celui de la livraison prépare ses expéditions. Une autre boutique qui prend les mêmes domaines reçoit les mêmes moteurs, avec ses propres réglages : son ton, ses boîtes, ses connexions.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un conteneur par domaine, pour toute l'entreprise | Un seul domaine, le support, comme Gorgias | Le marché du support est pris. Chaque domaine ajouté vend un conteneur de plus au même client. Le coût : dix-sept moteurs à construire et à tenir, au lieu d'un. |
| Un moteur construit une fois, installé partout | Un agent sur mesure chez chaque client | Le sur mesure ne se répète pas : chaque client coûte un projet. Un moteur se construit une fois et s'améliore pour tous. Le coût : un client ne règle que ce que le contrat de réglages du moteur prévoit. |
| Une instance qui naît en `dry-run` | Une instance qui envoie dès son installation | Personne ne sait encore si l'instance fait aussi bien que l'équipe du client. Le coût : quelques semaines de preuve avant le premier envoi seul. |

## Ce qui change pour toi

Chez un client, tu ne construis pas un agent sur mesure. Tu installes pour lui les moteurs qui existent, tu règles chaque instance, et tu prouves qu'elle fait aussi bien que ce qu'il a. Une instance naît en phase `dry-run` : elle travaille et n'envoie rien. Elle passe ensuite en `draft` (une personne valide chaque envoi), puis en `live` (elle envoie seule). Chaque montée de phase est un geste humain, fait sur une preuve.

Ce qui manque au produit ne se code pas chez le client. La demande remonte à la roadmap de TPB (leçon 3).

## Exercice

Un client te dit : « Je veux un agent qui répond à mes clients et qui fait mes factures. » Écris en trois phrases ce que tu lui installes, combien de conteneurs agentiques il aura, et ce que ces conteneurs feront pendant leurs premières semaines.

## À retenir

- Gorgias vend un seul conteneur agentique, celui du support. TPB vend un conteneur agentique par domaine du framework.
- Un conteneur agentique contient des agents ; il n'est pas un agent.
- TPB publie un moteur par domaine. Le conteneur agentique d'une organisation est l'instance de ce moteur, et il naît en `dry-run`.
- Ton rôle de FDE : installer les instances, les régler, prouver leur travail et faire remonter ce qui manque.

Source : l'étude « Comment je lance mon produit », partie « Ce que nous vendons » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
