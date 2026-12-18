# Workflow dans le conteneur, playlist dans la factory

**Ce que tu sauras faire.** Employer « workflow » et « playlist » dans leur sens exact. Dire ce que chacun porte, sous quel modèle, avec quelles forces et quelles faiblesses. Dire pourquoi l'un ne remplace pas l'autre, et où vit un travail transverse comme le dream.

**Pourquoi chez un client.** Le client entend parler d'automatisation et imagine un seul outil. Il y en a deux, avec des promesses opposées. Un workflow de son conteneur tourne seul, vite et pour peu cher, sur un cas prouvé. Une playlist de la factory fait avancer un agent Opus sur un travail long et nouveau. Si tu promets un workflow pour un travail qui demande une playlist, tu promets une automatisation qui n'existe pas encore.

## Deux mots, deux mondes

| | Le workflow | La playlist |
|---|---|---|
| Où il vit | dans un conteneur | dans la factory |
| Ce qu'il est | une campagne et sa séquence : des étapes ordonnées, déclenchées par un événement ou un horaire | une suite de messages qu'on donne à un agent, un par un, à un rythme |
| Le modèle | des étapes sans modèle, puis un modèle non frontière (Sonnet) sur un skill fin | un agent Opus, qui lit des skills longs et lance des outils |
| Ce qu'il porte | un process déjà automatisé, répété et prouvé | un travail d'agent : nouveau, long, ou qui demande du jugement |
| Sa force | coût bas, délai court, comportement prévisible, mesurable cas par cas | jugement, adaptation, capacité à traiter l'inconnu |
| Sa faiblesse | ne sait faire que ce qu'on lui a appris | coût élevé, durée variable, résultat moins prévisible |

Les deux tournent sur le même moteur d'exécution (le séquenceur de tpb-scheduler). C'est pour cela qu'on les confond. Mais leur usage est opposé, et le choix des mots sert à ne pas se tromper : on dit **workflow** dans un conteneur, **playlist** dans la factory.

## Le workflow : un DDAUG

Un workflow de conteneur suit la règle du DDAUG : un graphe orienté, dédupliqué, acyclique et unidirectionnel. Chaque étape existe une fois. Le graphe peut brancher (si l'intention est liée, sinon handover), mais il ne revient jamais en arrière. Une étape lit ce que la précédente a produit et ne refait pas son contrôle. Si une étape trouve son entrée fausse, on corrige l'étape d'avant, on n'ajoute pas un contrôle de plus.

Cette forme rend le workflow mesurable. Chaque étape a un coût, une durée et un taux d'échec. On sait où un cas s'est arrêté, et pourquoi.

## La playlist : un agent qui avance

Une playlist donne à un agent de la factory un travail en plusieurs messages : « lis ces 200 pages », puis « classe ce que tu as lu », puis « écris la synthèse ». Elle sert aussi à rythmer un agent long : un battement toutes les heures, qui lui demande où il en est. Elle sert enfin à distiller une tâche lourde (des centaines de pièces, un livre, une longue vidéo) en morceaux qu'un agent traite un par un.

Une playlist ne remplace pas un workflow. Elle n'a pas les étapes déterministes, le coût bas, ni la mesure par étape. Si un travail de playlist se répète assez, il descend : ses étapes deviennent un workflow du conteneur.

## Le conteneur commence vide

Un conteneur neuf n'a presque aucun workflow métier. Il a les workflows du socle : recevoir un message, le trier, écrire la trace, passer la main. Tout le reste va à sa factory miroir. C'est voulu : on ne met dans un conteneur que ce qui a fait ses preuves.

## Le dream et l'amélioration continue : du factory land

Le dream relit les cas fermés d'un conteneur et propose des améliorations. Le travail des miroirs, l'évolution des moteurs et le dream sont aujourd'hui du **factory land** : ils tournent sous Opus, en autonomie, et rien n'en passe dans un conteneur sans une décision explicite du grand architecte.

Un travail transverse de TPB, comme le dream de tous les conteneurs, vit chez TPB, côté factory, dans le domaine de l'ingénierie ou de la product factory. On ne le découpe pas par domaine client : le découper le dénaturerait, parce qu'il compare justement les domaines entre eux.

## L'alternative, et son coût

Une erreur réelle illustre le coût d'un mauvais choix de mot. Le dream tournait comme une playlist de neuf messages dans la factory. Il a été migré vers un workflow de conteneur, et ses neuf messages sont devenus un seul. Le job semblait tourner : chaque exécution finissait « terminée ». Mais l'agent ne recevait plus qu'une consigne sur neuf, et le dream est resté en surface pendant deux semaines sans que personne le voie. La leçon : remplacer un travail d'agent par un workflow demande de prouver que le remplaçant dit tout ce que l'ancien disait, message par message. Une exécution « terminée » ne prouve rien sur le contenu.

## Exercice

Pour chaque travail, dis s'il vit dans un workflow de conteneur ou dans une playlist de factory, et pourquoi :

1. Relancer chaque facture impayée à J+7, J+15 et J+30, avec le modèle de lettre validé.
2. Lire les 300 factures d'un nouveau client pour comprendre ses fournisseurs.
3. Répondre à « où est ma commande ? » pour une boutique en ligne.
4. Comparer chaque semaine les handovers de tous les conteneurs du support et proposer des améliorations du moteur.
