# Le SUPERVISOR reprend ce qui lui est passé

**Ce que tu sauras faire.** Dire ce que fait le SUPERVISOR d'un passage de main. Nommer les trois chemins par lesquels il écrit à un humain. Suivre le cycle de vie d'une réponse humaine. Dire pourquoi chaque passage de main évité est de la marge.

**Pourquoi chez un client.** Chez un client, le superviseur est le rôle qui reçoit ce que son conteneur ne sait pas faire. Il coûte cent fois un ticket de conteneur. Le FDE qui comprend le SUPERVISOR sait réduire ce qui remonte, et il sait dire au client par quel chemin une décision lui sera demandée.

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

Une réponse de l'humain sur une carte suit un cycle que le SUPERVISOR tient :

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

## Exemple : un remboursement hors politique

Le conteneur Help desk d'un client passe la main : un client demande un remboursement de 300 €, au-delà de la politique. Le SUPERVISOR ne peut pas décider seul : il écrit une carte tpb-approval au responsable. Le responsable répond « oui » ; le SUPERVISOR prépare le brouillon de réponse dans la boîte du support, puis il propose une amélioration : un seuil de remboursement dans la configuration de l'instance. Le prochain cas sous ce seuil ne remontera plus.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Trois chemins vers l'humain : carte, brouillon, note | Un message dans un chat, à chaque fois | Chaque chemin a son suivi : une carte a sa réponse, un brouillon sa validation, une note ne bloque rien. Le coût : trois surfaces à connaître pour l'humain. |
| Un relais a une échéance, et le rattrapage relance seul | Le SUPERVISOR relance quand il y pense | Une réponse humaine ne se perd jamais entre deux voies. Le coût : un rattrapage qui tourne chaque nuit. |
| Le SUPERVISOR ne reçoit que des passages de main | Il lit aussi les boîtes brutes | Il reçoit seulement ce qu'un conteneur n'a pas su faire : moins de volume, au prix d'Opus. Le coût : toutes les boîtes doivent passer par un tri et un conteneur. |
| Chaque passage de main produit une amélioration | Le SUPERVISOR traite le cas et s'arrête | Sans amélioration, le même cas remonte chaque semaine, au prix fort. Le coût : un travail de plus par passage de main. |

## Exercice

Le même genre de question remonte trois fois en une semaine au superviseur d'un client. Dis ce qui a manqué dans le cycle, et quelle amélioration tu proposes au conteneur.

## À retenir

- Le SUPERVISOR lit les passages de main et les traite, ou les écrit à l'humain.
- Il écrit à l'humain par une carte, un brouillon ou une note.
- Il renvoie une amélioration au conteneur : le même genre de message ne doit pas remonter deux fois.
- Une réponse de l'humain a un suivi, et chaque relais a une échéance.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Le retour d'une décision au conteneur » ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La roadmap et son agent ».
