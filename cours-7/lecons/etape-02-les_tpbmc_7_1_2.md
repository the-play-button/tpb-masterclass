# Le legacy cristallisé : comment un mot d'avant survit dans cinq couches

**Ce que tu sauras faire.** Trouver toutes les couches où un mot du domaine vit : le contrat, la donnée, le code, le texte des skills, la page. Dire pour chaque couche ce qui casse si on change le mot ailleurs et pas là. Mesurer un legacy par des nombres, pas par une impression.

**Pourquoi chez un client.** Chez un client, un mot change souvent : une équipe qui se renomme, un rôle qui se crée, un réglage qui prend un nom plus clair. Si tu changes le mot dans la page et pas dans le réglage que lit un script, le conteneur continue de lire l'ancien nom. Il ne trouve plus rien, et un cas se perd sans erreur visible. Savoir où un mot vit, c'est savoir où un changement peut casser.

## Les cinq couches d'un mot

Prenons le mot `reviewer` du conteneur. Avant son retrait, il vivait dans cinq couches.

1. **Le contrat.** Le paquet de contrats de tpb-genai-agents déclare les valeurs fermées du domaine en Zod. La liste des rôles de la boucle contenait `reviewer` et `supervisor`. Une valeur fermée est une promesse : toute donnée qui la porte est valide, et tout code qui la lit doit savoir la traiter.
2. **La donnée.** La base D1 du service stocke les surfaces de rôle, les retours et les versions publiées des moteurs. Chaque ligne relue passe par le contrat. Si le contrat retire `reviewer` alors qu'une ligne le porte encore, la lecture de cette ligne échoue.
3. **Le code.** Le runtime, le backend, COGS, le SDK et la CLI lisent ces valeurs. Un `if (role === 'reviewer')` dans un composant, une étiquette traduite dans six langues, une fixture de test : chacun dit le mot.
4. **Le texte des skills.** Un moteur porte des skills en Markdown et des agents dont la doctrine est un texte. Un skill qui dit « passe la main au superviseur » fait agir l'agent comme si un superviseur existait. Ce texte n'est pas typé : aucun compilateur ne le voit.
5. **La page.** COGS affiche les rôles d'une instance, ses surfaces, ses retours. Le client lit ces pages. C'est la seule couche que le client voit, et c'est souvent la seule que l'on pense à corriger.

## Mesurer avant de décider

Un legacy se mesure par un script, jamais par une recherche à l'œil. L'inventaire de ce retrait a relevé **14 616 occurrences** des mots d'avant, dans cinq dépôts, dans les skills des conteneurs et dans la production. Il a aussi compté **43 076 occurrences** dans les versions publiées de 33 moteurs. Ces versions sont figées : le texte de leurs skills ne se réécrit pas, une version neuve le remplace.

Les nombres de production ont décidé de la méthode :

| Ce qu'on a compté | Valeur |
|---|---|
| Moteurs en production | 34 |
| Instances | 122, dans 5 organisations |
| Surfaces de rôle `supervisor` | 107 |
| Surfaces de rôle `reviewer` | 9 |
| Surfaces de rôle `approver` | 1 |
| Retours d'agent (`agent`) | 1 153 |
| Retours `reviewer` | 3 |

La lecture est claire. Le rôle `supervisor` était partout, et personne ne le tenait : chaque handover allait déjà à la factory. Le rôle `reviewer` était rare, et il voulait dire « la personne qui décide ». La migration pouvait donc supprimer les surfaces `supervisor` et renommer les surfaces `reviewer` en `approver`, sans perdre une personne réelle.

## Pourquoi un mot survit à sa correction

Un mot survit parce que chaque couche protège la précédente. Le code n'ose pas retirer une valeur que la donnée porte encore. La donnée garde la valeur parce que le contrat l'accepte. Le skill garde le mot parce que personne ne relit sa prose. La page garde l'étiquette parce qu'elle vient d'un fichier de traduction. Résultat : chacun attend que l'autre commence.

La règle qui casse ce cercle est simple : **tout part en un seul geste**. Le contrat ferme la valeur, la migration réécrit la donnée, le code suit, le texte des skills suit, la page suit. Rien ne garde l'ancien mot « au cas où ». La partie 8 de ce cours détaille ce geste.

## L'alternative, et son coût

L'alternative classique est la compatibilité ascendante : le contrat accepte l'ancien et le nouveau mot, le code traite les deux, et on migre « plus tard ». Elle paraît prudente. Elle coûte trois choses :

- deux chemins pour le même cas, donc une erreur qui passe par l'un sans se voir dans l'autre ;
- une dette que personne ne finit, parce qu'elle ne casse rien ;
- un mot d'avant qui revient, parce qu'un nouvel agent lit l'ancien chemin et le recopie.

Chez TPB, une seule voie existe : on change tout, on prouve que rien ne porte plus l'ancien mot, et une valeur hors de la liste est refusée à l'écriture.

## Exercice

Un moteur de recouvrement a un réglage `supervisorEmail` que son script de relance lit pour mettre une personne en copie.

1. Liste les cinq couches où ce mot peut vivre, avec un exemple concret pour chacune.
2. Dis quelle couche casse en silence si tu renommes le réglage dans la page seulement.
3. Écris le nombre que tu mesures en production avant de choisir entre « supprimer » et « renommer ».
