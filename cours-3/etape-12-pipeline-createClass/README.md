# Cours 3, étape 12 : le pipeline en 9 étapes de `createClass`

Ces fichiers sont le cas d'usage `createClass` du LMS de TPB : la création d'une leçon (une « class ») dans un cours.

- Les 12 fichiers sont dans [createClass.md](createClass.md) : une section par fichier, avec son nom exact et son contenu exact.
- Source : `backend/lms/application/classes/createClass/` du dépôt privé `tpb-lms`, au commit `99deac6` (2026-12-02).
- C'est une copie figée pour le cours. Les fichiers qu'ils importent (`Result`, `AuthoringContext`, les repositories) ne sont pas copiés : l'exercice lit le pipeline, il ne le compile pas.
- Les fichiers `*.types.ts` portent les types d'une étape. `index.ts` exporte le Controller.

Commence par la section `createClassHandle.ts` : ce fichier appelle les autres, dans l'ordre du pipeline.
