# Exercice : lire les erreurs d'un projet

**Durée** : environ 30 minutes. **Outil** : COGS.

## Ce que tu vas faire

Faire lire par un agent les erreurs récentes d'un projet de TPB, et les comprendre.

## Les étapes

1. Ouvre un channel dans COGS.
2. Demande à l'agent : « Avec `tpb telemetry issues list -p tpb-lms-client`, donne-moi les erreurs du projet LMS en production. Pour chacune : le message, l'endroit (le fichier, ou à défaut la route de la requête), combien de fois elle est arrivée, et son état. Ne corrige rien. »
3. Si l'agent te répond que tu n'es pas connecté (`NotLoggedIn`) ou qu'un droit te manque, c'est normal : pendant la formation, ton compte ne lit pas la télémétrie. Demande-lui alors : « Clone le dépôt public https://github.com/the-play-button/tpb-masterclass, et lis `cours-3/etape-28-lire-les-erreurs-d-un-projet/releve-tpb-lms-client.md` : c'est un vrai relevé de ce projet. Réponds à ma question avec ce relevé. »
4. Choisis une erreur, et demande-lui d'expliquer sa cause probable en trois phrases simples.

## Le résultat attendu

- Une liste d'erreurs réelles, avec leur endroit (fichier ou route), leur nombre et leur état.
- L'explication d'une erreur, que tu sais redire avec tes mots.

## Le piège à éviter

Si l'agent répond « il n'y a pas d'erreur » sans avoir lancé la commande, exige qu'il la lance et qu'il te montre le résultat.

Si l'agent te demande un droit, un mot de passe ou un jeton pour lire la télémétrie, arrête-le : le relevé du dépôt public suffit pour l'exercice.
