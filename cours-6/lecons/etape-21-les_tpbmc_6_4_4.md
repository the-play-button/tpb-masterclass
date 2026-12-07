# Le SUPERVISOR reprend ce qui lui est passé

Un passage de main arrive au **SUPERVISOR**, l'agent polymorphique de l'agentic factory qui reprend les cas pour lesquels un conteneur agentique n'a pas de procédure.

## Ce qu'il fait

À son battement, le SUPERVISOR lit les passages de main de chaque instance. Pour chacun :

- **il sait faire seul** : il le fait (une commande tpb, un brouillon dans la bonne boîte) ;
- **seul un humain peut** : il l'écrit à l'humain.

Il écrit à l'humain par trois chemins seulement :

- une **carte tpb-approval** pour une décision, une validation ou un paiement ;
- un **brouillon** dans la boîte de la bonne organisation, pour un message à un tiers ;
- une **note** dans le dossier for_user d'une initiative, pour un avis qui ne bloque rien.

## Le cycle de vie d'une réponse de l'humain

Une réponse de l'humain sur une carte suit un cycle que le SUPERVISOR tient. Matthieu a accepté le 6 décembre 2026 ses six décisions (carte `cycle-de-vie-d-une-reponse-six-adr`, réponse « A ») :

- **chaque étape s'écrit sur le suivi** de la réponse : relayée à une voie, rapportée, rendue ;
- **un relais a toujours une échéance** : 4 heures, ou 9 heures du matin (heure de Paris) pour un relais fait la nuit ;
- **un rapport qui fait moins que la demande est « réduit »** : le SUPERVISOR le juge ainsi et relance la voie ;
- **la nuit, le rattrapage relance seul** les réponses dont le relais a dépassé son échéance ;
- **« fait » veut dire « geste fait »**, jamais « relayé » ;
- **le garde-fou de fin de tour juge seulement si la réponse est traitée ou relayée** ; le retour a un seul juge, le rattrapage.

## Ce qu'il ne reçoit pas

Le SUPERVISOR ne reçoit pas un message brut d'une boîte d'entreprise. Il ne reçoit qu'un passage de main d'un conteneur. C'est la cible : aujourd'hui, certaines boîtes lui envoient encore des messages bruts, et le plan du tri les fait passer par les conteneurs.

## L'amélioration revient au conteneur

Le SUPERVISOR ne fait pas que traiter le cas. Il propose une **amélioration** au conteneur qui a passé la main : un changement de la configuration de son instance, ou une capacité à ajouter au moteur par la roadmap. Le critère : un même genre de message ne remonte pas deux fois au SUPERVISOR.

Le cas suivant du même genre est alors traité par le conteneur, sans passage de main. Ce n'est pas un retour en arrière dans le flux : c'est un passage nouveau, qui repart du début (doctrine § 21).

## Pourquoi le SUPERVISOR coûte cher

Le SUPERVISOR tourne sous Opus. Une décision lui coûte environ 2 $, puis le travail environ 18 $ en médiane. Chez un client, le superviseur est donné au client, et un de ses tickets coûte environ cent fois celui d'un conteneur agentique (partie 1, leçon 2). Chaque passage de main évité est donc de la marge.

## À retenir

- Le SUPERVISOR lit les passages de main et les traite, ou les écrit à l'humain.
- Il écrit à l'humain par une carte, un brouillon ou une note.
- Il renvoie une amélioration au conteneur : le même genre de message ne doit pas remonter deux fois.
- Une réponse de l'humain a un suivi, et chaque relais a une échéance.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Le retour d'une décision au conteneur » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La roadmap et son agent ».
