# Exercice : planifier le retrait d'un mot de bout en bout

**Ce que tu sauras faire.** Écrire le plan complet d'un changement de mot qui traverse le système : l'inventaire, le contrat, la migration, les sources, les versions, les adoptions, les pages, la preuve. Placer chaque étape dans l'ordre des lecteurs. Nommer ce qui ne change pas.

**Pourquoi chez un client.** Les changements de mot arrivent souvent à l'installation et dans les premiers mois : une équipe qui se renomme, un rôle qui se précise. Un FDE qui sait écrire ce plan en une heure évite une semaine de corrections au compte-gouttes, et une panne visible chez le client.

## La situation

Le moteur de recrutement (`ats`) porte un mot d'avant : `interviewer`, pour la personne qui valide un candidat avant l'envoi d'une offre. Dans le modèle d'aujourd'hui, cette personne décide avant que le travail parte : c'est l'**approver**. Le mot `interviewer` garde un autre sens, juste : la personne qui mène un entretien.

Ce que tu sais :

- le contrat des rôles de la boucle du moteur accepte `interviewer` en plus de `approver` ;
- un réglage `interviewerEmails` est lu par le script de la séquence des offres ;
- la production compte 14 surfaces `interviewer/messaging/human`, réparties sur 6 instances ;
- 2 instances ont aussi une surface `approver` ;
- les skills du moteur disent « fais valider l'offre par l'interviewer » ;
- la page de l'instance affiche « Interviewer » comme étiquette d'un rôle ;
- un skill de la factory écrit « l'interviewer mène l'entretien technique ».

## La consigne

Écris le plan, étape par étape, dans l'ordre. Pour chaque étape : ce qui change, la preuve, et ce qui casserait si l'étape partait trop tôt.

## Corrigé

**Étape 1 : l'inventaire.** Un script lit les dépôts, la source du moteur `ats`, les skills des conteneurs de recrutement et la production. Deux classes principales : `interviewer` au sens de l'approver (à changer) et `interviewer` au sens de l'entretien (à garder). La phrase « l'interviewer mène l'entretien technique » est dans la seconde. Preuve : `--check` sort 0, et chaque source a des occurrences.

**Étape 2 : le contrat.** La liste des rôles retire `interviewer`. Rupture : version majeure du paquet de contrats. Le pair du runtime monte dans le même commit. Preuve : un test d'écriture d'une surface `interviewer` reçoit 400. Trop tôt (avant la migration) : les 14 surfaces deviendraient illisibles.

**Étape 3 : la migration, servie avec le contrat.** Les 14 surfaces `interviewer` deviennent `approver`, sauf sur les 2 instances qui ont déjà une surface `approver` : là, la surface `interviewer` est supprimée (une surface par rôle). Les `loopRoles` stockés des versions et les confirmations d'action suivent. Preuve : le test de la migration relit chaque ligne par le contrat, et la mesure de production après le déploiement ne compte plus aucune surface `interviewer`. Piège : une sous-requête JSON enveloppée dans `json(…)`.

**Étape 4 : le SDK et les pages.** tpb-sdk monte sur les contrats publiés ; la page de l'instance n'affiche plus que « Approver ». Preuve : le test du composant, puis la page en dev. Trop tôt (avant le Worker) : la page lirait une valeur que le Worker ne sert pas encore.

**Étape 5 : la source du moteur.** Le réécrivain change « fais valider l'offre par l'interviewer » en « fais valider l'offre par l'approver », dans chaque langue, hors du code cité. La clé `interviewerEmails` devient `approverEmails` dans le contrat des réglages et dans le script de la séquence. La phrase sur l'entretien technique ne change pas. Preuve : `--check` du générateur du socle, et les tests de la source.

**Étape 6 : la version neuve.** Le moteur publie sa version neuve, après le rejeu de ses cas passés. Preuve : la version est servie et sa politique est lue.

**Étape 7 : les adoptions, avec les réglages renommés.** Chaque instance adopte la version neuve. L'adoption écrit `approverEmails` avec la valeur de `interviewerEmails`. Preuve : une ligne par instance, `adopted`, aucun skill sans consentement. Trop tôt (avant la version) : le script de l'ancienne version chercherait `interviewerEmails` et ne le trouverait plus.

**Étape 8 : la preuve de fin.** L'inventaire rejoué ne compte plus aucune occurrence du sens « approver » hors des instantanés ; la page du moteur montre toutes les instances sur la version neuve.

**Ce qui ne change pas.** Les versions publiées d'avant, les migrations déjà appliquées, et le sens « entretien » du mot `interviewer`.

## Ce qu'on retient

Le plan tient en huit étapes, et l'ordre est celui des lecteurs : l'inventaire, le contrat et sa donnée ensemble, les lecteurs du contrat, la source du moteur, sa version, ses adoptions, la preuve. Chaque étape partie trop tôt laisse un lecteur devant une forme qu'il ne connaît pas.
