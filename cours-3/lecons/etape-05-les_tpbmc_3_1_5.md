# La doctrine : les règles de travail des agents

La doctrine est la première pièce du harnais : les règles que TPB donne à chaque agent dès le départ. Les voici en mots simples, avec leur raison d'être.

**Pourquoi le mot « doctrine ».** Chaque fournisseur d'IA a son nom de fichier : `CLAUDE.md` chez Anthropic, `AGENTS.md` chez OpenAI. TPB dit « doctrine » exprès, pour ne dépendre d'aucun des deux : COGS fait travailler des agents Claude comme des agents Codex. Le vrai fichier s'appelle `AGENT_DOCTRINE.md`, à la racine du workspace ; `CLAUDE.md` et `AGENTS.md` ne sont que des liens vers lui, pour que chaque moteur le trouve sous le nom qu'il attend.

Pourquoi tu dois les connaître :
- elles expliquent **pourquoi l'agent agit ainsi** (il décide seul, il va au bout, il refuse un raccourci) ;
- ce sont elles que tu lui **rappelles** quand il s'en écarte ;
- elles sont aussi la façon de travailler de TPB : un FDE les applique comme ses agents.

Un agent arrive avec des réflexes par défaut : faire le minimum, proposer des options au lieu de choisir, s'arrêter pour demander. La doctrine les corrige. Elle est plus longue que ces neuf règles : elle vit dans `AGENT_DOCTRINE.md`, et les agents la relisent à chaque session. Tu n'as pas à l'apprendre par cœur : les neuf règles ci-dessous sont celles qui te servent, et les guardrails et les checks font respecter les autres.

## 1. Aller au bout

Un travail commencé se finit, sans s'arrêter pour demander « je continue ? ». On ne s'arrête que pour ce que seul un humain peut trancher : une décision produit ou business, une connexion qui demande un mot de passe, un accès physique.
**Pourquoi** : chaque question évitable transfère la charge à un humain, et ralentit tout.

## 2. Décider soi-même, et le dire

Face à un choix, on ne présente pas « option A ou option B » : on choisit la meilleure, on l'applique, puis on dit « j'ai décidé X parce que Y ».
**Pourquoi** : le temps de l'humain est réservé à ce que lui seul peut trancher.

## 3. Une seule source de vérité

Une information existe à un seul endroit. On ne la recopie pas ailleurs : on la relit à sa source.
**Pourquoi** : deux copies finissent toujours par se contredire, et personne ne sait laquelle croire.

## 4. Ce qui peut être un script doit l'être

Une tâche qui se répète devient un **script** : un petit programme qui fait toujours la même chose, de la même façon. L'agent décide ; le script exécute.
**Pourquoi** : un script ne se trompe pas d'une fois sur l'autre, et il coûte bien moins cher qu'un agent qui refait le travail à chaque fois.

## 5. Fail hard : une erreur se voit

**Fail hard** veut dire « échouer franchement » : quand quelque chose ne marche pas, le programme s'arrête et dit pourquoi. On ne cache jamais une erreur derrière une valeur par défaut. Un problème doit apparaître, clairement, au moment où il arrive.

Exemple : l'IA adore écrire « si ça ne marche pas, je passe par un autre chemin » : c'est un **fallback**, un plan B. Chez TPB, c'est non : il y a **un seul chemin**, et s'il casse, on le voit tout de suite.
**Pourquoi** : une erreur cachée revient plus tard, plus grave, à un endroit où personne ne la comprend.

## 6. Toujours vers l'avant : le big bang refacto

On ne jette jamais un travail fait : on le corrige en place. Et on ne garde pas « l'ancienne version au cas où » : quand on change une chose, on la change partout, en une fois. C'est le **big bang refacto** : on modifie le code et tous ses usages d'un coup, et l'ancienne version disparaît.

Exemple : l'IA adore les **feature flags**, un réglage qui garde l'ancien et le nouveau code côte à côte, « au cas où ». Chez TPB, c'est non : on fait le big bang refacto.
**Pourquoi** : deux façons de faire la même chose, c'est du désordre qui s'accumule.

## 7. Le travail en équipe

Tout le monde travaille sur la même copie du code, en direct. Un problème vu en passant est le tien, quel qu'en soit l'auteur : personne ne viendra le corriger à ta place.
**Pourquoi** : c'est ce qui donne à TPB sa vitesse.
**Exemple** : deux agents modifient le même fichier. Chacun commite seulement ses propres fichiers, juste après son étape. Des guardrails refusent ce qui ferait perdre le travail de l'autre : `git add -A` sans nommer ses fichiers, ou `git stash`, qui le mettrait de côté. Si l'autre agent modifie ce fichier à cet instant, on lui demande son intention, puis on fait le reste. Et celui qui livre vérifie le tout, quel qu'en soit l'auteur.

## 8. La sécurité n'est jamais « en trop »

Chaque barrière de sécurité ferme une porte différente. Un secret (un mot de passe, une clé) ne vit qu'à un seul endroit sûr : le **vault** (le coffre-fort de TPB).
**Pourquoi** : TPB a les droits super admin de ses clients. Une fuite chez nous serait une fuite chez eux.

## 9. Penser au coût

Avant de lancer quelque chose qui tourne tout seul et souvent, on calcule ce qu'il coûtera sur un mois.
**Pourquoi** : une automatisation mal pensée peut coûter des milliers de dollars en quelques jours. C'est déjà arrivé (tu le verras dans le cours 3).

## À retenir

Neuf règles : aller au bout, décider soi-même, une seule source de vérité, des scripts pour ce qui se répète, des erreurs visibles (fail hard), toujours vers l'avant (big bang refacto), le travail en équipe, la sécurité, le coût. Chacun a une raison concrète.

## Pour réfléchir

Laquelle de ces règles te paraît le plus éloigné de ce que tu as appris jusqu'ici ? Pourquoi TPB l'a-t-elle adoptée, d'après sa raison d'être ?
