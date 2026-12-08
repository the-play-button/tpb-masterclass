# Le conteneur agentique traite, ou passe la main

**Ce que tu sauras faire.** Dire ce que produit un conteneur selon sa phase. Dire quand il passe la main, et ce que porte un passage de main. Suivre un cas réel, la veille produit, du tri jusqu'au SUPERVISOR.

**Pourquoi chez un client.** Un client juge son conteneur sur deux choses : ce qu'il produit, et ce qu'il fait quand il ne sait pas. Un conteneur qui invente une réponse coûte la confiance du client ; un conteneur qui passe la main avec sa raison la gagne. Le FDE qui lit un passage de main sait quelle procédure ajouter.

Le message arrive dans le conteneur agentique de son domaine. Une campagne de l'instance le prend et fait tourner sa séquence (partie 3, leçon 2).

## Il sait faire : il produit

L'intention choisit la procédure. Les étapes déterministes préparent le cas. L'agent final intervient à un seul nœud. Le conteneur produit alors, selon sa phase :

- un **brouillon** dans la boîte de l'organisation (une relance de recouvrement, une réponse au support) ;
- un **dépôt** (une pièce comptable) ;
- un **digest** (un résumé envoyé à une personne) ;
- une **écriture** dans une application.

Sa phase est un plafond. Un conteneur en `dry-run` ne produit rien de visible. Un conteneur en `draft` ne fait que proposer. Rien ne part au nom d'une personne au-delà de la phase.

## Il ne sait pas : il passe la main

Le conteneur écrit alors une **trace de cas** de type passage de main (handover), avec sa raison et sa classe. La trace porte l'organisation, l'instance, l'exécution et le cas.

Matthieu : « La clé, c'est vraiment que c'est pas censé tout revenir vers toi, mais d'abord sur Agentic Container, ensuite toi et ensuite l'humain. »

Un conteneur agentique sans procédure passe la main pour chaque cas, et c'est voulu. Matthieu dit que le conteneur doit « savoir dire, en gros, ça c'est pas dans mes process, ça part en handover ». Chaque passage de main devient une amélioration proposée au conteneur (leçon 4).

Aujourd'hui, les moteurs accounting et it-ops écrivent ce passage de main typé. Le support passe encore la main à un humain par un autre chemin. La partie 6 montre comment la boucle se referme.

## Exemple : la veille produit de TPB

La veille produit est un workflow standard du conteneur agentique : elle n'a ni agent à part ni campagne à part. Gorgias annonce une refonte de son suivi en temps réel. Le message arrive dans une boîte de PXP.

1. Le tri de PXP le reconnaît par une règle : l'adresse exacte de l'expéditeur, l'intention `product::market-watch`, l'organisation TPB.
2. Le tri le remet au conteneur product de TPB. Le texte du message voyage dans la requête du cas, car ce conteneur ne lit pas les boîtes de PXP.
3. L'agent suit la procédure épinglée sur l'instance, `watch-the-market`. Un script lit les liens de l'annonce. L'agent écrit une note de veille dans le dossier de l'instance. Rien ne part chez un tiers.
4. Une ligne de feuille de route est une décision : elle part au SUPERVISOR, en passage de main de classe `human_only`.

La même procédure sert aussi le rendez-vous de veille, une campagne hebdomadaire de l'instance qui relit les sources de ses réglages (`watch.sources`). Ce rendez-vous ne part jamais à l'installation : il est posé en brouillon.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| La phase est un plafond | L'agent décide lui-même s'il envoie | Le client sait toujours ce qui peut partir à son nom. Le coût : un conteneur en `draft` attend une validation, même pour une réponse évidente. |
| Un passage de main quand il n'y a pas de procédure | L'agent improvise une réponse | Une réponse improvisée peut être fausse et partir au client ; un passage de main garde le cas et nomme le trou. Le coût : au début, beaucoup de cas remontent, au prix de la factory. |
| Le passage de main porte une classe typée | Un texte libre qui explique la raison | Une classe se compte et se route vers son titulaire (partie 3, leçon 5). Le coût : l'agent doit choisir la bonne classe. |
| Le texte du message voyage dans la requête du cas | Le conteneur de destination lit la boîte d'une autre organisation | Aucun conteneur ne lit les boîtes d'une autre organisation. Le coût : la requête porte le texte, et sa taille est bornée. |

## Exercice

Un conteneur Help desk en phase `draft` reçoit « annulez ma commande et remboursez-moi », mais il n'a pas de procédure d'annulation. Dis ce qu'il produit, ce qu'il écrit dans sa trace, et ce que voit le client.

## À retenir

- Le conteneur agentique produit selon sa phase : brouillon, dépôt, digest, écriture.
- Rien ne part au-delà de sa phase.
- Quand il ne sait pas, il écrit un passage de main, avec sa raison et sa classe.

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Le flux cible d'un ticket ».
