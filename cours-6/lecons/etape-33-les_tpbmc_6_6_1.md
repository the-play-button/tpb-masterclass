# Ce qu'est un feedback

**Ce que tu sauras faire.** Dire ce qu'est un feedback, et le distinguer d'un avis. Nommer les sortes de feedback qu'un conteneur pose pendant le travail. Dire les trois principes de la boucle de feedback.

**Pourquoi chez un client.** Un client te demandera « comment votre IA s'améliore ? ». La réponse honnête tient en un mot : ses feedbacks. Si le conteneur ne les pose pas, il n'apprend rien, et le client corrige les mêmes brouillons chaque semaine. Le FDE qui sait ce qu'est un feedback vérifie qu'ils sont posés dès l'installation.

Un conteneur agentique s'améliore par ses cas. Cette partie montre comment : il pose des feedbacks pendant le travail, puis son dream les prend en compte.

## La règle de Matthieu

> « Pour moi, tout conteneur agentique doit avoir sa feedback loop. […] La feedback loop, c'est poser les feedbacks, mais après, il faut les prendre en compte, ces feedbacks, et c'est ça, le dream. »

> « Les conteneurs, ils seront fixes pour n'importe quelle organisation. À partir de là, on va, je pense, caler effectivement systématiquement des dreams, mais potentiellement, ce ne sera peut-être pas exactement les mêmes dreams. On va se permettre de customiser les workflows de dream par conteneur. »

## Un feedback est un fait, pas un avis

Un feedback est un fait posé **pendant le travail**, jamais un avis rédigé après coup. En voici les sortes :

- le sort d'un brouillon : envoyé tel quel, modifié, rejeté ;
- une note ou un CSAT (la satisfaction) du client ;
- un passage de main, avec sa cause ;
- une intention corrigée ;
- le pouce posé sur un guardrail (son verdict était juste, ou faux) ;
- une décision du SUPERVISOR ou de Matthieu sur un cas ;
- le coût mesuré du cas.

## Pourquoi « pendant le travail »

Un fait posé sur le moment est exact et gratuit. Un avis écrit plus tard dépend de la mémoire de celui qui l'écrit, et il coûte un appel de modèle.

Le meilleur feedback ne demande aucun effort à personne. Quand une personne corrige un brouillon avant de l'envoyer, l'écart entre le brouillon et l'envoi **est** le feedback.

## Les trois principes de la boucle

1. **Les moteurs sont fixes et opinionated.** Chaque domaine a un seul moteur, le même pour toute organisation. Une organisation règle son instance ; elle ne dessine pas le moteur.
2. **Chaque conteneur agentique a sa boucle, en deux temps** : il pose les feedbacks pendant le travail ; puis son dream consolide sa mémoire et propose des améliorations à partir de ces feedbacks.
3. **Le dream change d'un moteur à l'autre.** Le squelette est commun ; ce qu'il lit, ce qu'il écrit et sa cadence suivent le domaine.

## Exemple : une relance corrigée

Le conteneur de recouvrement propose une relance : « Votre facture est en retard. » La comptable la modifie avant l'envoi : « Votre facture n° 1042, échue le 15, reste à régler. » Personne n'a écrit d'avis. Le feedback est posé tout seul : brouillon modifié, avec l'écart entre les deux textes. Si dix relances sont corrigées de la même façon, le dream proposera d'ajouter le numéro et l'échéance au skill.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un feedback est un fait posé pendant le travail | Une enquête ou un avis demandé après le cas | Le fait est exact et gratuit ; un avis est rare, tardif et coûte un appel de modèle. Le coût : chaque surface (brouillon, guardrail, passage de main) doit enregistrer son fait. |
| L'écart entre le brouillon et l'envoi est le feedback | On demande à la personne pourquoi elle a corrigé | La personne ne fait rien de plus que son travail. Le coût : l'écart dit quoi, pas toujours pourquoi ; le dream doit le deviner sur plusieurs cas. |
| Des moteurs fixes, le même pour toute organisation | Chaque organisation dessine son moteur | Les feedbacks de tous les clients améliorent le même moteur. Le coût : une organisation ne change pas le moteur, seulement son instance. |
| Un dream par moteur, sur un squelette commun | Un seul dream identique partout | Chaque domaine lit et écrit des choses différentes. Le coût : un dream à tenir par moteur. |

## Exercice

Dans la liste des sortes de feedback, choisis-en trois qu'un conteneur Help desk pose sans que personne n'écrive rien. Pour chacune, dis ce que le dream peut en apprendre.

## À retenir

- Un feedback est un fait posé pendant le travail : le sort d'un brouillon, une note, un passage de main, une correction.
- Le meilleur feedback ne coûte rien : c'est l'écart entre ce que l'agent final propose et ce que la personne fait.
- Chaque conteneur agentique a sa boucle : poser les feedbacks, puis les prendre en compte.

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La boucle de feedback et le dream de chaque conteneur ».
