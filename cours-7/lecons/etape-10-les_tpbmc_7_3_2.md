# Ce qui descend : une amélioration, sa cible et sa décision

**Ce que tu sauras faire.** Écrire une amélioration du conteneur : sa source, sa cible, son niveau, sa décision. Dire qui décide une amélioration de l'instance et qui décide une amélioration du moteur. Suivre une amélioration du moteur jusqu'à l'instance qui l'adopte.

**Pourquoi chez un client.** Un client veut savoir ce que TPB change dans son conteneur, et qui l'a décidé. Une amélioration de son instance le concerne seul : sa factory miroir ou son approver la décide. Une amélioration du moteur change tous les conteneurs du domaine : seuls les opérateurs du moteur la décident, et elle arrive chez lui par une adoption. Le FDE qui confond les deux promet un changement qui n'arrivera pas, ou change à la main ce que la prochaine adoption écrasera.

## L'objet `Improvement`

Dans l'ERD, une amélioration est un objet de l'instance : `Improvement`. Elle a une vie simple, en quatre états :

1. `proposed` : quelqu'un la propose, avec sa source ;
2. `kept` : elle est décidée, une fois ;
3. `applied` : sa cible l'a appliquée, et `appliedReference` dit où (une version de moteur, un réglage, une guidance) ;
4. `retired` : on y renonce, ou elle n'a plus d'objet.

Sa **source** dit d'où elle vient : `dream` (le rêve du conteneur, qui relit les cas fermés), `review` (une correction d'un approver), `judge` (un juge automatique qui compare), ou `handover` (le traitement d'un handover par la factory miroir). Une amélioration née d'un handover est aussi liée à la trace : le traitement porte son identifiant et son niveau.

## Deux niveaux, deux cibles

| Niveau | Ce qui change | Qui décide | Comment ça arrive |
|---|---|---|---|
| `configuration` | l'instance seule : un réglage, une règle de l'organisation, une guidance, un lien d'intention, une connexion | la factory miroir ou l'approver de l'organisation | écrit directement sur l'instance, par son API |
| `engine` | le moteur : une intention, un skill, une séquence, une action, une limite | les opérateurs du moteur (le grand architecte et ceux qu'il désigne) | publié dans une version neuve du moteur, puis adopté par chaque instance |

Une règle pratique aide à choisir. Si l'amélioration vaut pour toutes les organisations du domaine, c'est le moteur. Si elle dépend d'un choix propre à une organisation (son ton, ses plafonds, ses comptes, ses équipes), c'est sa configuration.

## Le chemin d'une amélioration du moteur

Une amélioration du moteur ne s'écrit jamais sur une instance. Elle suit un chemin en cinq pas :

1. **La source du moteur** change dans le KMS : les fichiers de `<domaine>/templates/<moteur>/source` (manifeste, skills, séquences, réglages). Le socle commun à tous les moteurs vit à part et se projette dans chacun par un générateur.
2. **Le rejeu.** La version candidate rejoue les cas passés (le backtest), puis tourne en ombre sur les cas du jour : elle répond à blanc, sans rien envoyer. On compare ses réponses à celles de la version suivie. Elle doit faire aussi bien ou mieux.
3. **La publication.** Le moteur publie une **version neuve**, figée : son contenu entier (agents, skills, séquences, campagnes, rôles, actions). Une version publiée ne change plus. Sa politique dit sa phase la plus haute et sa disponibilité.
4. **L'adoption.** Chaque instance passe à la version neuve par une adoption. L'adoption peut porter des réglages renommés : si la version neuve lit `approverRoles` là où l'ancienne lisait `reviewerRoles`, l'adoption écrit le nouveau réglage avec sa valeur.
5. **Le consentement.** Ce que la version neuve ajoute (un skill, un accès) peut demander le consentement du propriétaire de l'instance avant de tourner.

## Pourquoi une version figée

On pourrait corriger un moteur en place : changer un skill, et toutes les instances le liraient tout de suite. C'est rapide. C'est aussi dangereux : une correction mauvaise casse tous les clients en même temps, sans retour possible, et personne ne sait quelle instance tournait sur quel texte au moment d'un incident. Une version figée donne trois garanties : on sait ce que chaque instance exécute ; on peut rejouer une version sur des cas passés ; une instance peut rester sur sa version pendant que la neuve fait ses preuves.

## Un exemple réel : le skill renommé

Le retrait des mots d'avant a suivi ce chemin. Le skill `hand-over-to-the-supervisor` du socle est devenu `hand-over-to-the-factory-mirror`. Ce changement vaut pour tous les domaines : c'est le niveau `engine`. Il a changé dans les sources des 33 moteurs par un réécrivain. Il entre en service par une version neuve de chaque moteur, publiée, puis adoptée par chaque instance avec ses réglages renommés. Tant qu'une instance n'a pas adopté, elle suit sa version, avec l'ancien nom : c'est normal, et c'est mesuré.

## Exercice

L'approver d'un conteneur de recouvrement corrige toujours la formule finale des relances : il remplace « Cordialement » par « Bien à vous, l'équipe comptable ».

1. Écris l'amélioration : sa source, son niveau, sa cible.
2. Dis qui la décide.
3. Dis pourquoi ce n'est pas une amélioration du moteur, et ce qui changerait si toutes les organisations du domaine faisaient la même correction.
