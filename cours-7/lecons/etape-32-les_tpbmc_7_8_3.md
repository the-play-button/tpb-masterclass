# La donnée part avec son code : la migration, et les réglages à l'adoption

**Ce que tu sauras faire.** Écrire la migration qui réécrit les données qu'un contrat relit, et la servir avec le code qui les lit. Dire quelle donnée change par une migration et laquelle change à l'adoption d'une version. Tester une migration sur une base réelle avant de la livrer.

**Pourquoi chez un client.** Les données du client vivent dans la base du BC : ses surfaces de rôle, ses retours, ses réglages. Si le code change sans elles, son conteneur ne lit plus ses propres données. Si elles changent sans le code, l'ancien code les refuse. La seule voie sûre est la même livraison pour les deux. Le client ne voit rien, et c'est le but.

## Trois sortes de données, trois chemins

| Donnée | Exemple | Qui la lit | Comment elle change |
|---|---|---|---|
| Une valeur fermée stockée dans une table du BC | une surface `reviewer`, un retour de producteur `reviewer` | le contrat, à chaque lecture | une **migration**, servie avec le contrat |
| Une valeur fermée dans le contenu stocké d'une version publiée | `loopRoles` d'une version, le rôle qui confirme une action | le contrat, à chaque lecture de la version | la **même migration** : la ligne doit rester lisible |
| Un réglage qu'un script du moteur lit par son nom | `reviewerRoles` du recouvrement, `handover.reviewerRole` du support | le script du moteur, pas le contrat du BC | à l'**adoption** de la version neuve, avec ses réglages renommés |

La troisième ligne mérite attention. Un réglage du recouvrement est lu par le script de la version suivie, par son nom. Si on le renomme dans la base alors que l'instance suit encore l'ancienne version, l'ancien script ne trouve plus son réglage. Le renommage doit donc arriver **au moment où l'instance passe à la version qui lit le nouveau nom** : c'est l'adoption, qui porte les réglages renommés dans le même geste.

Le réglage du support (`handover.reviewerRole`) est un cas à part : c'est le runtime du BC qui le lit, pas un script de version. Il change donc par la migration, livrée avec le runtime qui lit `recipientRole`.

## La migration du retrait

La migration du retrait des mots d'avant fait cinq choses, sur quelques centaines de lignes en tout :

1. **Les surfaces de rôle.** Supprimer chaque surface `supervisor` : la factory miroir prend les handovers sans rôle. Renommer chaque surface `reviewer` en `approver`, sauf si l'instance a déjà une surface `approver` (une seule surface par rôle) : dans ce cas, supprimer la surface `reviewer`.
2. **Les rôles déclarés par une version.** Dans le contenu de chaque version, retirer `supervisor` de `loopRoles`, et renommer `reviewer` en `approver`, sauf si la version déclare déjà l'approver.
3. **Les confirmations d'action.** Une action confirmée par un rôle d'avant est confirmée par l'approver.
4. **Les retours.** Un retour de producteur `reviewer` ou `supervisor` a pour producteur `approver`.
5. **Le support.** `handover.reviewerRole` devient `handover.recipientRole`, avec sa valeur.

Chaque étape porte sa raison en commentaire, avec la mesure de production d'avant : 107, 9, 1, 3, 6. Un lecteur futur sait pourquoi la migration existe et ce qu'elle a touché.

## Pourquoi une migration et pas du code

Une migration de données seule demande une justification : pourquoi ni le code ni l'API ne suffisent. Ici, la raison est écrite en tête : chaque ligne de ces tables est relue par le contrat, qui ne connaît plus `reviewer` ni `supervisor` ; aucun chemin de code ne réécrit des lignes stockées ; et une version publiée ne se réécrit jamais par l'API. Sans migration, ces lignes deviennent illisibles au premier déploiement.

## Un piège de SQLite : le tableau devenu texte

Une migration D1 qui réécrit un champ JSON par `json_set(…, '$.x', (SELECT …))` stocke le résultat de la sous-requête comme une **chaîne**, même quand c'est un tableau. Le champ `loopRoles` serait devenu le texte `"[{…}]"` au lieu d'un tableau, et le contrat l'aurait refusé. La correction : envelopper la sous-requête dans `json((SELECT …))`. Le test de la migration relit le champ comme un tableau, pas comme un texte.

Un second piège a été trouvé en écrivant la migration : un bloc qui réécrivait l'origine des mémoires visait une table supprimée par une migration plus ancienne. La migration aurait échoué en production. Le test sur une base migrée de bout en bout l'a montré avant la livraison.

## Le test d'une migration

Le test d'une migration rejoue toutes les migrations sur une base vide, insère des lignes qui portent les valeurs d'avant, applique la migration, puis relit chaque ligne par le contrat. Les quatre cas du retrait :

- une surface `supervisor` disparaît ;
- une surface `reviewer` devient `approver`, et une instance qui avait déjà un approver garde une seule surface ;
- le contenu d'une version relit `loopRoles` comme un tableau, sans rôle d'avant ;
- un retour `reviewer` relit `approver`.

Un test d'une migration plus ancienne qui touchait les mêmes lignes est aussi rejoué : les deux migrations s'appliquent l'une après l'autre sans se contredire.

## L'alternative, et son coût

On aurait pu laisser les anciennes lignes et les traduire à la lecture, dans le code. Aucune migration, aucun risque de base. Mais un code de traduction qui vit pour toujours, un contrat qui accepte en secret une valeur qu'il dit refuser, et des lignes qui portent encore le mot d'avant pour tout outil qui lit la base sans ce code. La migration coûte un test sérieux. Elle laisse une base qui dit la vérité.

## Exercice

Le moteur de RH renomme le réglage `managerEmail` en `approverEmail`, lu par le script de la séquence des congés. Le contrat du BC ferme aussi le producteur `manager` d'un retour en `approver`.

1. Dis quelle donnée change par une migration, et laquelle à l'adoption.
2. Écris les étapes de la migration, avec leur raison.
3. Écris les trois cas du test de la migration.
