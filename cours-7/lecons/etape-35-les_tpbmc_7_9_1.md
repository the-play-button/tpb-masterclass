# Ce que le cours 6 doit changer, leçon par leçon

**Ce que tu sauras faire.** Relire le cours 6 avec les mots d'aujourd'hui. Pour chaque phrase qui porte un mot d'avant, dire si elle parle du rôle d'avant (à changer), du SUPERVISOR de la factory (à garder) ou de la personne qui décide (à renommer). Écrire la phrase juste.

**Pourquoi chez un client.** Le cours 6 forme les FDE qui parlent aux clients. Une leçon qui dit « le cas va au superviseur de l'instance » fait promettre au client une personne qui n'existe plus. Un FDE qui a suivi le cours 6 avant le retrait des mots d'avant doit savoir quelles phrases il a apprises de travers.

## Pourquoi le cours 6 n'est pas réécrit ici

Le cours 6 a son propriétaire, et un cours existant ne change pas sans son mot. Ce cours porte donc la liste de ses mises à jour, avec la phrase juste pour chacune. Le relevé complet, fait par script dans les leçons du cours 6, est dans [sources/lecons-du-cours-6-a-mettre-a-jour.md](../sources/lecons-du-cours-6-a-mettre-a-jour.md) : 19 leçons, 95 occurrences en tout. Quand le propriétaire du cours 6 donnera son accord, ces corrections s'appliqueront par le chemin ordinaire : le fichier de la leçon, son commit, puis la publication.

## Les trois sortes de phrases

**1. « Le superviseur » au sens du rôle d'avant.** C'est la sorte la plus fréquente. Le cours 6 décrit un superviseur qui reprend ce que le conteneur ne sait pas faire, et qui met à jour la configuration des instances. Aujourd'hui, ce travail est celui de **la factory miroir** de l'organisation et du domaine. La phrase juste remplace « le superviseur » par « la factory miroir », et « passe la main au superviseur » par « passe la main à la factory miroir, par une trace de handover ».

**2. « Le superviseur de l'instance » au sens de la personne qui décide.** Plusieurs phrases du cours 6 font décider une personne du client : valider une amélioration propre à l'organisation, rejeter une proposition faible du dream. Cette personne est **l'approver** quand elle décide avant que le travail parte, ou **l'architecte de l'entreprise** quand elle demande un changement du conteneur. La décision d'une amélioration de configuration revient à la factory miroir ou à l'approver.

**3. « Le SUPERVISOR » au sens de l'agent de la factory.** Écrit en capitales, il bat le rythme, route les handovers, relaie la parole de l'humain. Ces phrases restent vraies, sauf quand elles lui font **traiter** le cas lui-même : aujourd'hui, il route ; la factory miroir traite.

## Les leçons, par ordre d'importance

| Leçon du cours 6 | Ce qui change | La phrase juste |
|---|---|---|
| 6.4.4 « Le SUPERVISOR reprend ce qui lui est passé » (21 occurrences) | le titre et le corps font traiter le cas par le SUPERVISOR | « La factory miroir reprend ce qui lui est passé ; le SUPERVISOR le lui route. » Le cycle de la réponse humaine sur une carte reste juste, porté par la factory miroir |
| 6.1.2 « Le produit, c'est tout » (14) | la troisième couche du produit s'appelle « le superviseur » | « La factory miroir. Quand un conteneur n'a pas de procédure pour un cas, il passe la main à la factory miroir de son domaine, qui le traite puis améliore la configuration. » Le schéma « le produit en couches » suit |
| 6.4.7 Exercice : trois messages de bout en bout (10) | chaque passage « au SUPERVISOR » | « à la factory miroir », et le SUPERVISOR seulement pour le routage |
| 6.4.5 Le flux de l'usine, à part (7) | le builder et l'assistant passent par le SUPERVISOR | garder les phrases où le SUPERVISOR bat le rythme ; changer celles où il traite un cas |
| 6.9.1 Les choix de la cible (7) | les décisions ouvertes nomment le superviseur | la factory miroir pour le traitement, l'approver pour la décision, l'architecte pour la demande de changement |
| 6.3.1 L'agentic factory (6) | les agents polymorphiques lancés par le SUPERVISOR | inchangé quand le SUPERVISOR lance une voie ; la factory miroir quand un agent reprend un cas |
| 6.3.5 Le conteneur Product de TPB (6) | le superviseur tient la roadmap | la factory miroir de Product propose ; le grand architecte décide la roadmap |
| 6.6.2 Le dream d'un conteneur (6) | les propositions vont « au superviseur de l'instance » | une amélioration de configuration va à la factory miroir ou à l'approver ; une amélioration du moteur va aux opérateurs du moteur |
| 6.1.3 « Qui décide quoi : le client, son superviseur, Matthieu » (1) | le titre | « Qui décide quoi : le client, son approver et son architecte, le grand architecte » |
| 6.4.1, 6.4.2, 6.4.3 (2 chacune) | le passage de main | « à la factory miroir de son domaine » |
| 6.8.2 et 6.8.3, le coût d'un ticket (2 et 3) | le coût « du SUPERVISOR » | le coût du traitement de la factory miroir, que porte le champ `cost` du traitement |
| 6.1.4, 6.3.6, 6.3.7, 6.5.3, 6.6.1 (1 ou 2) | une mention isolée | la factory miroir, ou l'approver, selon le geste |

## La méthode pour chaque phrase

Pour chaque occurrence, pose la question du geste, comme dans la leçon 1.3 de ce cours :

1. La phrase décrit-elle un cas qui sort du conteneur ? → la factory miroir.
2. Décrit-elle une décision avant le départ ? → l'approver.
3. Décrit-elle une demande de changement d'une personne technique du client ? → l'architecte de l'entreprise.
4. Décrit-elle un changement du moteur ? → le grand architecte et les opérateurs.
5. Décrit-elle le rythme, le routage ou le relais de la factory ? → le SUPERVISOR, inchangé.

Une même leçon peut demander trois mots différents. C'est le cas de 6.6.2 : le dream propose, la factory miroir ou l'approver décide pour l'instance, les opérateurs décident pour le moteur.

## L'alternative, et son coût

On aurait pu réécrire le cours 6 directement. Plus rapide pour les lecteurs à venir. Mais le cours 6 a son propriétaire, et une réécriture sans son mot aurait changé un cours que des FDE ont déjà suivi, sans trace de ce qui a changé. Porter les mises à jour ici coûte une étape de plus. Elle garde la décision à son propriétaire, et chaque correction écrite avec sa raison.

## Exercice

Prends la leçon 6.4.4 du cours 6.

1. Réécris son titre et sa première phrase avec les mots d'aujourd'hui.
2. Relève trois phrases où le SUPERVISOR doit rester, et dis pourquoi.
3. Relève deux phrases où « le superviseur » est en fait l'approver, et réécris-les.
