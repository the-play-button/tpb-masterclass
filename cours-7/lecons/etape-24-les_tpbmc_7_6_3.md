# L'architecte d'une entreprise : ce qu'il change, ce qu'il ne voit pas

**Ce que tu sauras faire.** Dire qui est l'architecte d'une entreprise cliente, ce qu'il peut demander et ce qu'il ne voit pas. Transformer sa demande en un objet de l'ERD : une guidance d'origine `architect`, un réglage, une règle, un accès de l'auteur. Lui expliquer pourquoi le moteur lui reste fermé.

**Pourquoi chez un client.** Chez chaque client, une personne technique prend en main le conteneur : un responsable informatique, une responsable des opérations, un directeur financier qui aime régler ses outils. C'est l'architecte de l'entreprise. Si tu ne lui donnes pas un chemin clair, il contourne : il écrit des consignes dans des documents que le conteneur ne lit pas, ou il demande des changements du moteur que tu ne peux pas promettre. Avec le bon chemin, chacune de ses demandes devient un changement tracé.

## Qui est l'architecte d'une entreprise

L'architecte d'une entreprise est **une personne technique du propriétaire de l'instance**. Il connaît le métier de son organisation et ses outils. Il peut demander des changements sur **son conteneur** : ses réglages, ses règles, ses consignes, ses connexions, ce que TPB peut y faire. Il ne change **jamais le moteur**. Il ne le voit même pas, sauf ce que le moteur lui ouvre.

Il ne faut pas le confondre avec deux autres personnes :

- l'**approver** décide, cas par cas, avant que le travail parte. L'architecte, lui, change les règles qui s'appliquent à tous les cas. Une même personne peut tenir les deux rôles, mais ce sont deux gestes ;
- le **grand architecte**, côté TPB, change les moteurs et les instances. L'architecte d'une entreprise ne touche qu'à l'instance de son organisation.

## Ce que ses mots deviennent

Quand l'architecte demande un changement de comportement, ses mots deviennent une **guidance** dont l'origine est `architect`. Le contrat garde deux champs avec cette origine :

- `verbatim` : ses mots exacts, tels qu'il les a dits ou écrits ;
- `date` : le jour où il les a dits.

Exemple de recouvrement. L'architecte, directeur financier du client, écrit : « On ne relance jamais un client grand compte par téléphone sans prévenir son commercial. » La factory miroir écrit une guidance :

| Champ | Valeur |
|---|---|
| Quand | une relance de niveau 2 ou plus vise un client classé grand compte |
| Si | le canal prévu est le téléphone |
| Alors | prévenir d'abord le commercial du compte par la messagerie interne, et attendre son accord |
| Origine | `architect`, avec les mots exacts et leur date |

Garder ses mots mot pour mot a deux usages. Le premier : on peut toujours relire ce qu'il a demandé, et vérifier que la guidance le dit bien. Le second : si la guidance pose un problème plus tard, on sait d'où elle vient, et on lui en parle au lieu de la retirer en silence.

Les deux autres origines d'une guidance sont `author` (écrite par l'auteur du moteur, livrée avec la version) et `learned` (apprise par le dream, avec sa provenance).

## Ce qu'il règle d'autre

**L'accès de l'auteur** (`authorAccess`). L'architecte décide si TPB peut lire son instance (`read`), la faire tourner (`operate`) ou rien (`none`). C'est sa décision seule.

**Les réglages et les règles.** Les plafonds, les horaires, les canaux, le ton, les équipes. Il les règle dans les limites que le contrat des réglages permet ; les réglages verrouillés par le moteur restent fermés.

**Les connexions prêtées.** Il connecte les outils de son organisation et les prête au conteneur.

## Ce qu'il ne voit pas : l'ouverture du moteur

Le moteur appartient à TPB. Ses skills, ses agents, ses séquences, ses politiques et ses mesures d'évaluation sont le travail de TPB, partagé entre tous les clients du domaine. L'architecte n'en voit que ce que le moteur lui ouvre : l'ouverture par défaut (`defaultDisclosure`), ou l'ouverture propre à une instance (`engineDisclosure`).

Pourquoi ne pas tout ouvrir ? Pour trois raisons. Le moteur porte ce que TPB a appris sur tous les clients ; l'ouvrir serait donner ce travail. Un architecte qui voit le moteur demanderait des changements que seul le grand architecte peut décider, pour tous les clients. Et la page de l'instance resterait plus simple : elle montre ce qui concerne l'organisation.

## Une demande que l'architecte ne peut pas obtenir seul

Parfois l'architecte demande un vrai changement du moteur : une intention nouvelle, une action nouvelle. Le FDE ne la refuse pas et ne la promet pas. Il l'écrit comme une amélioration proposée de niveau `engine`, avec la demande de l'architecte comme source. Les opérateurs du moteur la décident. Si elle est retenue, elle arrive chez le client par une version neuve.

## L'alternative, et son coût

On pourrait laisser l'architecte écrire ses consignes directement dans les skills de son instance, en texte libre. Il irait vite. Mais ses mots seraient mélangés à ceux de l'auteur, sans date ni origine. Au premier problème, personne ne saurait qui a écrit quoi. La guidance d'origine `architect` coûte un objet de plus. Elle garde chaque demande traçable et réversible.

## Exercice

L'architecte d'un client du support écrit : « Je veux que l'agent tutoie nos clients, et qu'il ne propose jamais de code promo. Et je veux voir comment l'agent choisit ses réponses. »

1. Écris la ou les guidances nées de ce message : quand, si, alors, origine.
2. Dis ce qui relève d'un réglage plutôt que d'une guidance.
3. Réponds à sa dernière phrase : qu'est-ce qui lui est ouvert, et qu'est-ce qui reste fermé ?
