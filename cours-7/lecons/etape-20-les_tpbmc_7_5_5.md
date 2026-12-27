# Le Knowledge d'une instance : ses sources, leur ingestion, et ce que l'agent en lit

**Ce que tu sauras faire.** Dire d'où vient chaque page que l'agent d'un conteneur peut citer. Suivre une source, du moment où on la
déclare jusqu'à la réponse de l'agent. Prouver qu'un agent a vraiment lu le Knowledge complet de son instance, et repérer le cas où il
tourne avec une copie ancienne.

**Pourquoi chez un client.** Un client compare ton conteneur à l'outil qu'il quitte. Chez Gorgias, il voit son centre d'aide, son site et
ses guidances dans la page Knowledge, et il suppose que l'agent s'en sert. Si la page est pleine mais que l'agent lit autre chose, le
client croit à un défaut de l'agent, alors que c'est un défaut du chemin. Le FDE qui connaît ce chemin le prouve en quelques minutes, au
lieu de promettre une amélioration qu'aucun réglage ne donnera.

## Le Knowledge est une copie rangée, pas un lien

Le Knowledge d'une instance n'est pas un lien vers le site du client. C'est une copie de ses sources, rangée dans l'espace KMS de
l'instance. Il y a quatre sortes de sources : le site vitrine, des URLs précises, le centre d'aide (les articles du Help Center) et des
documents. Chaque source est une ligne de la page Knowledge, avec son état et sa dernière synchronisation.

Pourquoi une copie ? Parce que l'agent doit répondre même quand le site est lent, et parce qu'une réponse se rejoue. Un backtest rejoue
un cas d'il y a trois semaines : il doit pouvoir dire quelles pages l'agent avait sous la main. Un lien vivant ne le permet pas.
L'alternative, lire le site à chaque conversation, coûte une lecture web par cas et rend chaque réponse impossible à rejouer.

## Les quatre temps d'une source

1. **Déclarer.** On déclare la source sur la page Knowledge, ou le skill hub de setup d'une instance la déclare depuis l'export du modèle.
   Un centre d'aide se déclare à son adresse publique.
2. **Ingérer.** Le workflow de synchronisation de l'instance lance chaque jour son nœud `knowledge.sync`. Il lit chaque source, puis écrit
   chaque unité (une page du site, un article, un document) comme une page de l'espace KMS, sous `store/knowledge/<source>/`. Une page qui
   n'a pas changé n'est pas réécrite. Une page que la source ne porte plus part à la corbeille, et seulement après une lecture complète de
   la source : une lecture coupée ne retire jamais rien.
3. **Recopier sur la machine.** COGS recopie l'espace de l'instance dans le miroir des skills de chaque machine qui fait tourner l'agent.
4. **Lire.** Au début de chaque conversation, le runtime du moteur lit `store/knowledge/` dans ce miroir. Chaque page devient une unité de
   Knowledge.

## Les deux usages par l'agent

L'agent se sert du Knowledge de deux façons dans la même conversation. D'abord le catalogue : la détection d'intention choisit, parmi les
unités, celles qui répondent au cas, par exemple l'article sur la façon de faire un échange. Ensuite la recherche générale : l'agent cherche
d'autres pages avec les mots du client. Une organisation qui a une data stack passe par son index sémantique, qui relit chaque heure les
pages de l'instance. Une organisation sans data stack passe par un index lexical des mêmes pages. Les deux index lisent la même copie : il
n'y a jamais deux vérités.

Un cas sans procédure, et sans aucune page qui le décrit, part à une personne. L'agent n'écrit jamais une réponse à partir de rien.

## Le piège de la réplique

Un backtest ne rejoue pas les cas sur l'instance réelle : il les rejoue sur une réplique, une copie de l'instance qui ne reçoit et
n'envoie rien. La réplique a ses propres skills et ses propres guidances, car on les règle sur elle avant de les donner à l'instance
réelle. Mais son Knowledge ne doit pas être une copie à elle : il se lit dans l'espace de l'instance qu'elle rejoue.

Voici le cas réel qui a fixé cette règle. Le help desk d'une marque a été rejoué sur 210 cas jamais vus. Le score disait que l'agent faisait
aussi bien ou mieux que l'outil d'avant sur 97,5 % des cas jugés. Le score n'a pas bougé quand le Knowledge a été complété. La raison :
la réplique lisait son propre espace, qui contenait encore l'ancien export (60 réponses de FAQ et 294 extraits). Il n'y avait pas les
60 articles du centre d'aide, synchronisés six heures après le rejeu. Le score mesurait donc l'agent avec une copie ancienne.

La correction tient en une règle : une réplique lit le Knowledge de l'instance qu'elle rejoue, comme la recherche de la data stack le faisait
déjà. L'alternative, recopier le Knowledge dans la réplique à chaque rejeu, crée une seconde copie qui dérive dès la synchronisation
suivante.

## Comment le prouver

Un backtest dit ce qu'il a lu. Son rapport compte, pour chaque source de l'instance, les unités lues et leur date. Si une source déclarée
manque, le rapport échoue. Avant de comparer deux scores, compare ce que chaque rejeu a lu : deux scores identiques sur deux Knowledge
différents sont un signal, jamais une preuve de stabilité.

**Exercice.** Prends une instance de test. Déclare une URL, lance la synchronisation, puis trouve la page écrite sous
`store/knowledge/<source>/` de son espace. Ouvre ensuite le dossier de la même instance dans le miroir de ta machine. Dis en une phrase
quelle unité l'agent lira au prochain cas, et comment tu le prouverais dans le rapport d'un backtest.
