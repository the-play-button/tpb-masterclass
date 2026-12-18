# Les sources des moteurs, ce qui ne change pas, et la preuve que rien ne reste

**Ce que tu sauras faire.** Réécrire les sources de dizaines de moteurs par un script, dans chaque langue, sans toucher au code entre guillemets. Garder les copies d'un skill du socle égales à leur source. Dire ce qui ne doit pas changer, et pourquoi. Prouver la fin du retrait par des contrôles rejoués, pas par une impression.

**Pourquoi chez un client.** Le texte des skills d'un moteur est ce que lit l'agent du conteneur du client. Un skill qui dit encore « passe la main au superviseur » fait agir l'agent comme si un superviseur existait, même quand le contrat et la page disent le contraire. Et une preuve de fin mal faite laisse un mot d'avant revenir dans une version suivante. Le client ne voit pas ces textes, mais il voit leurs effets.

## Réécrire les sources par un script

Les sources des 33 moteurs vivent au KMS. Elles contiennent 641 fichiers touchés par le retrait : manifestes, skills en Markdown, doctrines d'agents, contrats de réglages, en plusieurs langues. Un réécrivain les a changés en un passage. Ses règles :

- **Le skill renommé** : le dossier `hand-over-to-the-supervisor` devient `hand-over-to-the-factory-mirror`, et chaque citation suit.
- **Les clés de réglages** : `reviewerRoles` devient `approverRoles`, `reviewerLanguage` devient `approverLanguage`, `supervisorEmail` devient `architectEmail`, `perReviewer` devient `perApprover`.
- **Les phrases, par langue** : « handed over to the supervisor » devient « handed over to the factory mirror », et de même en français, en espagnol, en allemand… Une seconde passe rattrape les formes que la première a laissées.
- **La prose seule** : dans un fichier Markdown, `reviewer` devient `approver` et `supervisor` devient `architect` **hors du code entre accents graves**. Un nom de commande ou d'outil cité dans le texte ne change pas par accident.
- **Le manifeste** : `loopRoles` ne garde que l'approver.

Avant d'écrire, le réécrivain a gardé une copie datée de toutes les sources, restaurable. Après, un test a rejoué chaque source modifiée.

## Les copies du socle restent égales à leur source

Chaque moteur porte les skills du socle commun (le handover, la trace, les entrées). Ces copies ne s'éditent pas à la main : un générateur les écrit depuis le socle, et une option `--check` échoue si une copie dérive de sa source.

Un défaut réel l'a montré. Une phrase du générateur était coupée sur deux chaînes Python : « handed over to the » sur une ligne, « factory mirror » sur la suivante. Le remplacement de texte n'a pas vu la phrase entière. Le générateur aurait réécrit l'ancien texte à la génération suivante. Le `--check` l'a vu : on a corrigé le générateur, puis régénéré. La règle : un mot renommé dans le socle se prouve par le `--check` du générateur et celui de la projection, jamais par une recherche dans les copies.

## Ce qui ne change pas

Quatre choses gardent le mot d'avant, et c'est juste.

| Ce qui garde le mot | Pourquoi |
|---|---|
| Le texte des versions publiées (43 076 occurrences) | une version publiée est figée : une version neuve la remplace, et l'instance adopte |
| Les migrations déjà appliquées | elles disent ce qui a été fait ; les réécrire mentirait sur l'histoire de la base |
| Les copies gelées d'un moteur (dossiers marqués gelés) | un hook refuse toute écriture : ce sont des archives |
| Le vocabulaire de TPB Approvals (review, reviewer) | c'est le vocabulaire d'un outil, pas du conteneur |

Ajoutons le SUPERVISOR de la factory, qui garde son nom. Chaque exception est écrite dans le dossier de l'initiative, avec sa raison, pour qu'un agent futur ne la « corrige » pas.

## La preuve de fin

La fin d'un retrait se prouve par des contrôles rejoués, chacun avec son code de sortie :

1. **L'inventaire rejoué** sur origin : zéro occurrence classée « rôle d'avant » hors des instantanés.
2. **Les contrats** : la liste des rôles ne contient que les quatre valeurs ; un test d'écriture d'une surface `supervisor` reçoit 400.
3. **La migration** : ses tests passent, et la production mesurée après le déploiement ne porte plus que des surfaces `approver`.
4. **Les générateurs** : `--check` du socle et de la projection sortent 0.
5. **L'ERD régénéré** : l'explication de l'ERD refuse de s'écrire tant que l'ERD vient de contrats d'avant, puis passe.

Chaque contrôle vit dans le sidecar du plan, un script qui se rejoue. Un plan ne se ferme pas sur une phrase (« c'est fait ») : il se ferme sur la sortie de ses contrôles.

## L'ordre de ce qui reste

Après le code et la donnée, il reste ce qui dépend de versions neuves : chaque moteur publie sa version neuve, chaque instance l'adopte avec ses réglages renommés, puis les procédures des conteneurs suivent. Tant qu'une instance n'a pas adopté, elle suit sa version, avec l'ancien texte. C'est mesuré et dit : la page du moteur montre combien d'instances restent sur l'ancienne version.

## L'alternative, et son coût

On aurait pu réécrire aussi les versions publiées, pour que « tout soit propre ». Le retrait aurait semblé complet en un jour. Mais on aurait perdu la capacité de rejouer une version telle qu'elle a tourné, et une instance aurait changé de comportement sans adoption, sans preuve, sans le savoir. Garder les instantanés coûte quelques semaines où l'ancien texte tourne encore. Cela garde la vérité de ce qui a tourné.

## Exercice

Le moteur de RH renomme le skill du socle `escalate-to-manager` en `escalate-to-approver`.

1. Écris trois règles de ton réécrivain, dont une qui protège le code entre accents graves.
2. Dis comment tu prouves que les copies du socle dans chaque moteur sont à jour.
3. Liste ce qui garde l'ancien nom après le retrait, et la raison de chaque cas.
