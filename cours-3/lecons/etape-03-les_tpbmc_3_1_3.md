# Les skills dans COGS

## Ce qu'est un skill

Un **skill** est un savoir-faire écrit pour un agent : comment faire une tâche précise, avec ses règles, ses pièges et ses scripts. Exemples : écrire un mail clair, créer une connexion, mener une analyse RDD.

## À quoi ressemble un skill

Un skill est un dossier. Exemple réel : le skill `excalidraw`, qui a servi à dessiner les schémas de ce cours.

```text
the-play-button-skills/marketing/content/excalidraw/
├── SKILL.md                         le savoir-faire : ce qu'il faut faire, et comment
├── excalidraw-format-reference.md   une référence que le skill demande de lire
├── DEFINITION-OF-DONE.md            la liste qui dit quand le travail est fini
└── validate.py                      un script qui vérifie le résultat
```

Le fichier `SKILL.md` commence par un en-tête de deux champs. C'est lui que l'agent lit pour choisir un skill :

```text
---
name: excalidraw
description: >
  Create, edit or repair .excalidraw diagram files for flowcharts, topology and layered architecture;
  use the DSL for simple flows and raw JSON for precise layout and bidirectional arrow bindings.
---
```

Le `name` est le nom du skill ; la `description` dit quand s'en servir. Une description floue, et l'agent ne trouve pas le bon skill.

## Comment l'agent les trouve

Par défaut, un channel cherche tout seul le skill qui correspond à ta demande, et l'**active** (il le charge et suit ses règles).

## Quand le choisir toi-même

Si tu sais ce que tu veux faire, force le bon skill : dans la partie « Skills et snippets » de COGS, tape un mot-clé, lis les descriptions, puis active celui qui correspond. Un agent qui travaille sans le bon skill refait souvent, en moins bien, ce que le skill sait déjà faire.

Si un skill attendu n'apparaît pas, regarde la barre de « Skills et snippets » : une ligne y apparaît quand la synchronisation des skills a un problème, avec son détail et un bouton « Synchroniser les skills ». Au repos, rien ne s'affiche.

Pendant la formation, ton compte n'a pas de droit sur la synchronisation des skills. La barre affiche donc une ligne qui nomme le droit qui te manque (`cogs:skills:sync:read`). C'est normal. Ne demande pas ce droit : aucun exercice du cours ne passe par cette barre.

## À retenir

- Un skill est un savoir-faire écrit pour un agent.
- L'agent cherche et active le bon skill ; tu peux le forcer toi-même.
- Au début d'une tâche, l'agent doit dire quel skill il utilise et pourquoi.
