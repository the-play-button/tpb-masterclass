# Le conteneur agentique traite, ou passe la main

Le message arrive dans le conteneur agentique de son domaine. Une campagne de l'instance le prend et fait tourner sa séquence (partie 3, leçon 2).

## Il sait faire : il produit

L'intention choisit la procédure. Les étapes déterministes préparent le cas. L'agent final intervient à un seul nœud. Le conteneur produit alors, selon sa phase :

- un **brouillon** dans la boîte de l'organisation (une relance de recouvrement, une réponse au support) ;
- un **dépôt** (une pièce comptable) ;
- un **digest** (un résumé envoyé à une personne) ;
- une **écriture** dans une application.

Sa phase est un plafond. Un conteneur en `dry-run` ne produit rien de visible. Un conteneur en `draft` ne fait que proposer. Rien ne part au nom d'une personne au-delà de la phase.

## Il ne sait pas : il passe la main

Le conteneur écrit alors une **trace de cas** de type passage de main (handover), avec sa raison. La trace porte l'organisation, l'instance, l'exécution et le cas.

Matthieu, le 5 décembre 2026 : « La clé, c'est vraiment que c'est pas censé tout revenir vers toi, mais d'abord sur Agentic Container, ensuite toi et ensuite l'humain. »

Un conteneur agentique sans procédure passe la main pour chaque cas, et Matthieu le veut ainsi. Le 7 décembre, il a écrit que le conteneur doit « savoir dire, en gros, ça c'est pas dans mes process, ça part en handover ». Chaque passage de main devient une amélioration proposée au conteneur (leçon 4).

## Un exemple : la veille produit de TPB

La veille produit est un workflow standard du conteneur agentique : elle n'a ni agent à part ni campagne à part. Le 7 décembre 2026,
Gorgias annonce une refonte de son suivi en temps réel. Le message arrive dans une boîte de PXP.

1. Le tri de PXP le reconnaît par une règle : l'adresse exacte de l'expéditeur, l'intention `product::market-watch`, l'organisation TPB.
2. Le tri le remet au conteneur product de TPB. Le texte du message voyage dans la requête du cas, car ce conteneur ne lit pas les boîtes
   de PXP.
3. L'agent suit la procédure épinglée sur l'instance, `watch-the-market`. Un script lit les liens de l'annonce. L'agent écrit une note de
   veille dans le dossier de l'instance. Rien ne part chez un tiers.
4. Une ligne de feuille de route est une décision : elle part au SUPERVISOR, en passage de main de classe `human_only`.

La même procédure sert aussi le rendez-vous de veille, une campagne hebdomadaire de l'instance qui relit les sources de ses réglages
(`watch.sources`). Ce rendez-vous ne part jamais à l'installation : il est posé en brouillon.

## Le trou connu

Depuis le 6 décembre 2026 à 14:08 UTC (D6, en production sur le geste de Matthieu), un passage de main porte une classe typée et repart avec une amélioration proposée. Les moteurs accounting et it-ops l'écrivent. Le support passe encore la main à un humain par un autre chemin. La partie 6 montre comment la boucle se referme.

## À retenir

- Le conteneur agentique produit selon sa phase : brouillon, dépôt, digest, écriture.
- Rien ne part au-delà de sa phase.
- Quand il ne sait pas, il écrit un passage de main, avec sa raison.

Source : [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Le flux cible d'un ticket » ; la chaîne conteneur, SUPERVISOR, humain, décrite dans l'initiative « Les containers par organisation ».
