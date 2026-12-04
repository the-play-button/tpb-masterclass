# Exercice : utiliser la CLI `tpb`

**Durée** : environ 20 minutes. **Outil** : COGS.

## Ce que tu vas faire

Faire lancer par l'agent quelques commandes `tpb`, et en lire les résultats.

## Les étapes

1. Dans un terminal, lance `tpb auth status`. Si la CLI répond que tu n'es pas connecté, lance `tpb login` et connecte-toi avec ton compte TPB (leçon « Le SDK et la CLI »).
2. Ouvre un channel dans COGS.
3. Demande à l'agent : « Lance `tpb bastion whoami` en production, et dis-moi qui je suis, dans quelle organisation. »
4. Demande-lui : « Lis `tpb --help`, et donne-moi la liste des BC qu'on peut appeler. »
5. Demande-lui : « Avec `tpb bastion scopes`, liste tous mes droits, quel qu'en soit le nombre, et explique ce que chacun permet. Explique-moi aussi deux droits de la leçon « Les organisations, les rôles et les droits » : `lms:course:write` et `fleet:command:create`. Dis-moi si je les ai. »

## Le résultat attendu

- Ton identité exacte (ton adresse et ton organisation).
- La liste des BC disponibles.
- Tous tes scopes, expliqués. Pendant la formation, ton compte en a très peu, parfois un seul : c'est normal.
- Les deux scopes de la leçon, expliqués, et la réponse de l'agent : tu ne les as pas.

## Le piège à éviter

Vérifie l'organisation affichée : si c'est celle d'un client et non TPB, tu es connecté avec le mauvais compte.
