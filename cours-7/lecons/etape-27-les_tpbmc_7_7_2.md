# Les quatre cartes de la vue d'ensemble, et les onglets du moteur

**Ce que tu sauras faire.** Lire la vue d'ensemble de la page d'un moteur, carte par carte, et dire ce que chacune apprend à son lecteur. Savoir quel onglet ouvrir pour aller plus loin : Contenu, Versions, Amélioration, Ouverture, Opérateurs. Repérer sur la page ce qu'un opérateur doit faire aujourd'hui.

**Pourquoi chez un client.** La page d'un moteur est l'outil de travail de l'équipe de TPB qui porte un domaine. Un FDE qui la lit en deux minutes sait quelles instances attendent une adoption, lesquelles n'ont pas d'approver, et quelles améliorations attendent une décision. C'est ce qui lui permet de dire au client, avec des faits, ce qui arrive chez lui et quand.

## Carte 1 : les conteneurs du moteur

La page s'ouvre sur la description du moteur, dans la langue du lecteur, puis sur quatre tuiles de mesure :

| Tuile | Ce qu'elle compte | Ce qu'on en tire |
|---|---|---|
| Instances | les instances du moteur que l'auteur peut lire | la taille du moteur |
| Sur la version la plus récente | les instances qui suivent la dernière version | ce qui reste à adopter |
| Versions | le numéro de la dernière version | le rythme des publications |
| Instances hors de portée | les instances dont l'accès de l'auteur est fermé | ce que la page ne voit pas, dit et non caché |

La dernière tuile applique la règle « une erreur se voit ». Une instance que l'auteur ne peut pas lire n'est pas omise : elle est comptée et nommée comme hors de portée. Une valeur inconnue s'affiche « — », jamais zéro.

Sous les tuiles, une liste range les instances **par version**, de la plus récente à la plus ancienne. Une instance sur une version ancienne attend une adoption : c'est souvent le premier travail du jour.

## Carte 2 : le traitement qui monte

Elle dit le chemin d'un cas que le conteneur ne sait pas traiter seul : il part à la factory miroir de son organisation et de son domaine, par une trace de handover. La factory le traite, puis améliore le conteneur ; une décision qu'une personne doit prendre arrive à son approver dans TPB Approvals.

Cette carte est courte parce que le chemin est le même pour tous les conteneurs. Elle sert de rappel, et elle évite une erreur classique : chercher sur la page une surface « factory » par instance, qui n'existe pas.

## Carte 3 : les humains de la boucle

C'est la carte la plus dense. Pour chaque instance, une ligne :

- **l'architecte de l'entreprise** : l'organisation propriétaire, et l'accès de l'auteur qu'elle a réglé (aucun, lecture, opération) ;
- **l'approver** : son titulaire, sa surface et son délai (« Approver Claire · approval · répond en 240 min ») ;
- ou bien la mention **« Aucun approver : rien ne part sans lui. »**

Cette dernière mention est un signal. Une instance sans approver ne peut confirmer aucune action qui l'exige, et ne peut pas recevoir les cas confiés à une personne : elle ne quittera pas `dry-run` sans lui. Le FDE voit d'un coup d'œil quelles installations ne sont pas finies.

La carte se ferme sur **le grand architecte** : celui qui change le moteur et ses instances. Un lien ouvre l'onglet Opérateurs, où l'on voit les membres du groupe.

## Carte 4 : l'automatisation qui descend

Elle dit ce que devient la répétition : ce qui se répète dans la factory miroir devient une intention, un skill et un workflow du moteur, publiés dans une version neuve et adoptés par ses instances. Un lien ouvre l'onglet Amélioration, où les améliorations proposées attendent leur décision.

## Les onglets

| Onglet | Ce qu'on y trouve | Quand l'ouvrir |
|---|---|---|
| Vue d'ensemble | les tuiles et les quatre cartes | chaque jour |
| Contenu | les agents, les skills, les séquences et les campagnes de la dernière version | pour comprendre ce que le moteur fait vraiment |
| Versions | chaque version, sa politique (phase la plus haute, disponibilité), sa date | avant une adoption, ou pour retirer une version |
| Amélioration | les améliorations proposées, leur source, leurs preuves | pour décider ce qui part dans la version suivante |
| Ouverture | ce que le moteur ouvre par défaut aux instances | quand un client demande à voir plus |
| Opérateurs | le groupe des opérateurs du moteur | pour savoir qui décide, ou ajouter un opérateur |

Chaque onglet a sa propre adresse : un lien vers la page porte l'onglet dans ses paramètres. On peut donc partager « la page du moteur de recouvrement, onglet Versions » d'un seul lien.

## Lire la page pour décider du travail du jour

Une lecture type d'un opérateur, le matin :

1. Tuile « Sur la version la plus récente » : 9 sur 14. Cinq instances attendent l'adoption de la dernière version. Ouvrir Versions pour vérifier sa politique, puis adopter.
2. Carte des humains : deux instances « Aucun approver ». Écrire à leurs FDE : l'installation n'est pas finie.
3. Tuile « Instances hors de portée » : une. Rien à faire : c'est le choix du client. Les mesures agrégées suffisent.
4. Onglet Amélioration : trois propositions de niveau `engine`, dont une avec des preuves dans quatre organisations. La décider.

## L'alternative, et son coût

On aurait pu mettre toute l'information dans une seule grande table : une ligne par instance, vingt colonnes. Tout serait là. Mais rien ne serait lisible : ni le chemin du cas, ni la boucle, ni ce qui demande un geste. Quatre cartes dans l'ordre de l'écosystème coûtent un peu de défilement. Elles disent quoi faire.

## Exercice

Ouvre la page du moteur de support dans le Hub de dev : https://cogshub.theplaybutton.dev/?agentsView=1&engine=help-desk, puis l'onglet « Vue d'ensemble ».

1. Relève les quatre tuiles, et dis le premier geste qu'elles demandent.
2. Pour une instance sans approver, écris ce que son propriétaire doit régler avant de quitter `dry-run`.
3. Ouvre l'onglet Versions : la dernière version peut-elle monter en `live` ? Qu'est-ce qui le prouve ?
