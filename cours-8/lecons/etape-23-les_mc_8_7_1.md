# Le script à côté de la fiche

**Ce que tu sauras faire.** Ouvrir le script de ta campagne pendant une session du dialer. Avancer dans l'arbre en cliquant la réponse que tu entends. Revenir à un nœud du chemin par le fil d'Ariane. Ouvrir la fiche du prospect dans le CRM de ton organisation, sans quitter l'appel.

**Pourquoi chez un client.** Un script appris par cœur s'oublie au premier imprévu. Un script imprimé sur une feuille ne suit pas la conversation : il faut chercher la bonne réponse pendant que le prospect parle. Le dialer montre seulement le nœud où tu es, et les réponses qui en partent. Tu restes dans la conversation, et le script te suit.

## Où se trouve le script

Une campagne du dialer peut pointer un script d'appel. Les campagnes de TPB le font : le script SDR des fabricants de textile pour les appels à froid, le script de l'account executive pour les rendez-vous. Les campagnes quotidiennes, que le conteneur lead-sales prépare chaque matin, reçoivent leur script par le réglage de l'instance. Tu n'as rien à choisir.

Pendant une session, l'écran de session (`/active-session/`) montre la fiche du contact : son nom, sa société, son numéro, son heure locale. Si la campagne a un script, un bouton apparaît : « Voir le script de cet appel » (« Show this call's script »). Il attire ton attention une fois, au premier appel. Un clic ouvre le script :
- sur un ordinateur, à côté de la fiche ;
- sur un téléphone, dans une feuille qui monte du bas de l'écran.

Une campagne sans script garde la fiche seule.

## Lire un nœud

Le script s'ouvre sur son premier nœud, l'ouverture. Un nœud contient trois sortes de lignes :
- **les répliques**, que tu dis à voix haute ;
- **les indications de jeu**, en italique, qui disent comment le dire ou ce qu'il faut faire (« Compte jusqu'à cinq en silence ») ;
- **les boutons**, un par réponse possible du prospect.

Tu lis les répliques, tu écoutes, puis tu cliques le bouton qui correspond à ce que tu viens d'entendre. Le dialer affiche le nœud suivant. Si le prospect dit « je suis occupé » au milieu de la scène, tu cliques « Je suis occupé » : le dialer t'amène au nœud de cette objection, avec ses mots.

Le script ne pilote jamais le téléphone. Aucun clic dans le script ne raccroche, ne compose ou ne met en attente. Les commandes de l'appel restent au bas de l'écran, à leur place habituelle.

## Le fil d'Ariane

En haut du script, une ligne montre le chemin que tu as suivi : « Intro › Où ça bloque › Qualification ». Chaque étape est cliquable. Elle te ramène au nœud où tu étais, sur **ce** chemin.

Le fil sert dans deux cas :
- tu as cliqué la mauvaise réponse, et tu veux revenir d'un pas ;
- le prospect revient sur un point déjà traité, et tu veux relire ce que dit le script.

Le fil ne change rien à l'arbre : le script n'a toujours pas de retour en arrière (partie 3). Le fil est seulement l'historique de ton écran.

## Ouvrir le prospect dans le CRM

Pendant l'appel ou à l'écran de fin, deux liens peuvent apparaître sous la fiche :
- « Ouvrir le contact dans le CRM » ;
- « Ouvrir la tâche dans le CRM », quand l'appel vient d'une tâche de rappel du CRM.

Ils ouvrent la fiche du prospect dans le CRM de **ton** organisation, dans un nouvel onglet. Le dialer ne sait pas quel CRM est derrière : HubSpot pour une organisation, CRM by TPB pour une autre. Le lien et le libellé sont les mêmes. C'est voulu : un commercial apprend un geste, et ce geste reste vrai le jour où son organisation change de CRM.

Le lien n'apparaît que si la campagne le connaît. Une campagne créée à partir d'une liste sans CRM (un fichier de numéros) n'en a pas.

**Quand l'utiliser.** Avant un appel, pour lire l'historique : un appel précédent, une note, un e-mail. Après un rendez-vous pris, pour vérifier que le contact a son adresse e-mail et sa société. Pas pendant la scène : tu écoutes le prospect, pas son historique.

## Le choix, son alternative et son coût

**Le choix de TPB : le script vit dans le dialer, nœud par nœud, à côté de la fiche.**

**L'alternative : le script dans un document à part.** Un PDF ou une page de wiki, ouvert dans un autre onglet. Chaque commercial le lit à sa façon, et le garde sous les yeux s'il le veut.

**Ce que coûte l'alternative.**
- **Le commercial cherche pendant que le prospect parle.** Un document de dix pages ne dit pas où aller quand le prospect dit « on a déjà un logiciel ».
- **Les versions divergent.** Un commercial garde une vieille copie, un autre a la nouvelle. Personne ne sait laquelle est vraie.
- **Rien ne remonte.** Un document ne dit pas à l'équipe où les appels se perdent, ni ce qui manque. Le dialer le peut : c'est la leçon suivante.

**Ce que coûte notre choix.** Un commercial expérimenté peut trouver l'arbre rigide : il connaît son script, et il improvise. Il garde le droit d'improviser. Mais il clique quand même la réponse entendue : c'est ce qui permet à l'équipe de savoir où chaque appel est allé.

## Exercice

En dev, ton manager te donne une campagne de test en mode « Fiche d'abord », avec des numéros fictifs et le script SDR. Lance la session sans appeler personne. Puis :
1. ouvre le script, et parcours le chemin « C'est nous », « Au-dessus de vingt millions », « Réservé » ;
2. reviens à « Où ça bloque » par le fil d'Ariane, puis prends le chemin « Ça coûte combien ? » ;
3. note chaque nœud où tu as hésité sur le bouton à cliquer, et pourquoi.

Rends ta liste à ton manager. Un bouton sur lequel deux commerciaux hésitent est souvent un bouton mal nommé.
