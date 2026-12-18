# Exercice : lire le manifeste d'un moteur réel

**Ce que tu sauras faire.** Ouvrir la source d'un moteur au KMS et lire son manifeste : son identité, sa phase de départ, ses agents, ses séquences, ses campagnes, ses rôles de la boucle. Dire ce qu'une instance installée sur ce moteur fera, et ce qu'il faudra régler chez le client.

**Pourquoi chez un client.** Avant d'installer un conteneur chez un client, tu lis le moteur que tu installes. Le manifeste te dit ce que le conteneur fera, ce qu'il demandera au client (ses réglages, son approver), et jusqu'où il pourra aller seul au départ. Un FDE qui n'a pas lu le manifeste découvre ces choses devant le client.

## Où se trouve la source

La source d'un moteur vit au KMS, dans l'espace `the-play-button-skills`, sous `<domaine>/templates/<moteur>/source`. Le moteur de recouvrement client, par exemple, vit dans le domaine de la comptabilité. Sa source contient :

- `manifest.json` : la carte d'identité du moteur ;
- `agents/` : un fichier par agent, sa configuration en tête et sa doctrine en corps ;
- `skills/` : les skills que le moteur porte ;
- `sequences/` : les séquences, dans le langage du séquenceur ;
- `settings-contract/` : le contrat des réglages, ses valeurs par défaut et ses variables ;
- `CASES.md`, `STATUS.md`, `README.md` : les cas qui ont servi à le construire, son état et sa présentation.

## Le manifeste du recouvrement, lu champ par champ

Voici ce que dit le manifeste du moteur de recouvrement client :

| Champ | Valeur | Ce qu'on en tire |
|---|---|---|
| `id` | `receivable-collections` | le nom stable du moteur |
| `displayLabel` | « Recouvrement client » | le nom affiché aux organisations |
| `initialMaxPhase` | `draft` | la première version ne peut pas dépasser `draft` : le conteneur prépare des brouillons, une personne les envoie |
| `agents` | 2 | deux agents configurés |
| `sequences` | 3 | `reconciliation`, `hunt`, `feedback` |
| `campaigns` | 3 | « Reconciliation of the customer payments », « Hunt of what is still due », « Fate of the drafts » |
| `loopRoles` | 1 | l'approver seul |

Le rôle de la boucle dit, mot pour mot : l'approver lit chaque brouillon de relance dans sa boîte avant qu'il parte. Il nomme aussi les trois réglages qui le servent : `draftMailbox` (la boîte où les brouillons attendent), `approverRoles` (qui tient ce rôle) et `approverLanguage` (la langue de ses brouillons). Sa surface est `messaging`.

## Ce que fait une instance de ce moteur

1. **Le rapprochement** (`reconciliation`) lit les paiements reçus en banque et les rapproche des factures ouvertes. C'est un travail déterministe : une règle de montant, de date et de référence.
2. **La chasse** (`hunt`) cherche ce qui reste dû, et prépare une relance par débiteur, selon son retard.
3. **Le sort des brouillons** (`feedback`) lit ce que l'approver a fait de chaque brouillon : envoyé tel quel, corrigé ou supprimé. Chaque sort est un retour, et chaque correction un écart qui nourrit l'amélioration.

La phase de départ (`draft`) explique tout le reste. Aucune relance ne part seule. L'approver reçoit des brouillons, et c'est sa lecture qui fait apprendre le conteneur. Une version ultérieure pourra monter en `live`, pour les relances que la répétition aura prouvées.

## La consigne

Ouvre la source d'un autre moteur, celui du support (`help-desk/templates/help-desk/source`), et réponds :

1. Quelle est sa phase de départ, et qu'est-ce qu'elle interdit au conteneur ?
2. Combien a-t-il de campagnes ? Lesquelles portent le handover vers la factory miroir, et lesquelles reçoivent les cas que la factory miroir confie ?
3. Quel rôle de la boucle demande-t-il ? Avec quels réglages ?
4. Quel réglage de son contrat porte l'équipe qui reçoit un cas passé ? Quel était son nom avant le retrait des mots d'avant ?
5. Écris les trois questions que tu poseras au client avant d'installer ce moteur chez lui.

## Corrigé des points de méthode

La correction exacte dépend de la version du moteur que tu lis. La méthode, elle, ne change pas :

- La phase de départ se lit dans `initialMaxPhase`. Elle borne la première version ; la politique de chaque version la borne ensuite.
- Les campagnes se lisent dans `campaigns`, avec leurs déclencheurs. Les campagnes du socle ont des noms communs à tous les moteurs : celle des handovers vers la factory miroir, et celle des cas que la factory miroir confie au conteneur.
- Le rôle de la boucle se lit dans `loopRoles` : depuis le retrait des mots d'avant, c'est l'approver seul. Si tu lis encore `reviewer` ou `supervisor` dans une source, c'est un défaut à signaler : la source a manqué au réécrivain.
- Le réglage du handover vit dans le contrat des réglages. Il s'appelle `recipientRole` ; il s'appelait `reviewerRole`.
- Les trois questions au client viennent des réglages requis sans valeur par défaut : qui est l'approver, sur quelle surface, avec quel délai ; quelle boîte ou quel canal sert ; quelle équipe reçoit un cas passé.

## Ce qu'on retient

Le manifeste est court, mais il dit l'essentiel : ce que le conteneur fera, ce qu'il demandera, et jusqu'où il pourra aller seul. Lis-le avant chaque installation, et avant chaque promesse.
