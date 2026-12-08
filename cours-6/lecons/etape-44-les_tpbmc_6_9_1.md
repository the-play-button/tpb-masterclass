# Les choix de la cible, et ce qui reste ouvert

**Ce que tu sauras faire.** Séparer ce que Matthieu a décidé de ce qui reste une recommandation. Donner, pour chaque grand choix de la cible, son alternative et son coût. Challenger une recommandation, et savoir où ton objection va.

**Pourquoi chez un client.** Un client te demandera « pourquoi comme ça, et pas autrement ? ». Si tu ne connais que le choix, tu le défends mal ; si tu connais l'alternative et son coût, tu expliques, et tu sais quand le cas du client mérite l'autre voie. Le FDE qui sait ce qui est encore ouvert ne promet pas ce qui peut changer.

Ce cours décrit une cible. Une partie est décidée par Matthieu ; une autre reste une recommandation, à challenger. Cette leçon rassemble les grands choix des parties 1 à 8, avec leur alternative, puis elle sépare ce qui est ouvert.

## Ce que Matthieu a décidé

- **Le produit, c'est tout** : l'agentic container, l'agentic factory, le SUPERVISOR et chaque surface où un humain décide (partie 1).
- **Un moteur par domaine** du framework The Perfect Business, et un conteneur agentique par domaine dans chaque organisation qui le prend (partie 2). Les noms du framework restent en anglais : delivery reste delivery. « Je veux juste 17 engines. »
- **Les frontières des domaines** : un conteneur porte autant de skills qu'il en faut ; tpb-messaging porte tout format comme un message, et la Création garde un seul conteneur ; Self-delivery est l'onboarding automatisé, un à plusieurs ; Factory (le CTO) et Product (le CPO) sont deux domaines (partie 2).
- **La factory est le miroir de l'agentic container.** « En fait, faut voir ça comme un miroir. Tu vois, la factory doit être le miroir de l'agentic container. » (partie 3)
- **Un skill du container éclate un skill Opus en petits skills Sonnet.** « des skills de container, c'est pas juste un mapping direct, c'est un éclatement, en fait, de skills à la Opus. » Le skill hub Opus du domaine reste celui qui tourne quand le conteneur passe la main. Créer et mettre à jour un skill sont des skills Opus (partie 3).
- **Un conteneur sans procédure passe la main.** « la vraie chose que doit bien faire le conteneur agentique, c'est savoir dire, en gros, ça c'est pas dans mes process, ça part en handover. » (partie 4)
- **Tout message passe d'abord par le tri**, qui le remet au conteneur de son domaine par l'événement « message reconnu ». Le canal du SUPERVISOR est le flux de l'usine, pas celui du produit (partie 4).
- **Tout conteneur a sa boucle de feedback et son dream**, un par moteur (partie 6). Le dream est hebdomadaire, plafonné à 5 $ par passe.
- **La reproduction de Gorgias pour PXP est le prérequis de tous les conteneurs : same d'abord, puis better.** Elle avance par petits échantillons, et le reste avance en parallèle (partie 7).
- **Les marges visées** : 85 % sur l'agentic container, environ 50 % sur l'agentic factory (partie 8).
- **Le développement reste dans la factory**, et les tâches de fond vont à des agents permanents qui ont un backlog.

Ces décisions sont des portes à double sens : un retour de Matthieu les change, même une fois les choses en place.

## Les grands choix, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Deux mondes : la factory pour l'inconnu, le container pour le répété | Un seul monde d'agents polymorphiques | Le répété coûte cent fois moins dans le container. Le coût : faire descendre chaque cas répété, par découpage (partie 3). |
| Un moteur par domaine, le même pour toute organisation | Un agent sur mesure par client | Les feedbacks de tous les clients améliorent le même moteur. Le coût : un client règle son instance, il ne dessine pas le moteur (partie 2). |
| Un workflow avant tout LLM | Un agent qui lit chaque message et décide seul | Le travail répétitif se fait sans modèle, et l'agent reçoit un cas préparé. Le coût : chaque intention demande un travail de construction (partie 3). |
| L'agent final sous Sonnet, les méta-agents sous Opus | Tout sous Opus, ou tout sous Sonnet | Le volume fait le coût ; un méta-agent peu fréquent juge mieux sous Opus. Le coût : deux sortes de skills à tenir (partie 3). |
| Le tri remet par un événement, sur le même message | Un renvoi vers une adresse « + » | La réponse reste dans la conversation d'origine. Le coût : chaque conteneur démarre un cas sur un événement (partie 4). |
| La phase a trois plafonds, et la plus basse s'applique | Une seule phase, sur l'instance | Chacun borne son vecteur. Le coût : trois valeurs à lire (partie 5). |
| Un feedback est un fait posé pendant le travail | Un avis demandé après le cas | Exact et gratuit. Le coût : chaque surface enregistre son fait (partie 6). |
| Prouver par petits échantillons neufs, puis rejouer en masse | Le rejeu de masse tout de suite | Les trous se trouvent en une heure, pour quelques dollars. Le coût : plusieurs itérations avant la mesure de masse (partie 7). |
| Un prix par interaction réglée, ancré sur Gorgias | Un abonnement mensuel fixe | Le client compare ligne à ligne. Le coût : le revenu suit le volume (partie 8). |

## Ce qui reste ouvert

Une recommandation n'est pas une décision. Chacune ci-dessous a son alternative, et une objection de Matthieu la change.

| Question | Recommandation | Alternative à challenger |
|---|---|---|
| Une entité « workflow » ? | Garder campagne, séquence et exécution ; « workflow » nomme la forme | Une entité « workflow », le mot du marché. Matthieu : « Le fait qu'on n'ait pas d'entité workflow, honnêtement, ça me dérange aussi. » |
| Combien d'espaces de skills par organisation ? | Un seul, rangé par sorte, tenu par un check | Garder les espaces existants, rangés par date d'installation. Matthieu a demandé un bilan des espaces de PXP avant de choisir. |
| Le guardrail appartient-il à son skill ? | Oui, rattaché au skill qui l'arme, avec des stades jusqu'au petit modèle | Des guardrails à part, réglés sur l'instance |
| Le passage de main | Un seul chemin de retour vers le tri ; un code de vérification remis seulement à l'agent qui l'attend ; un même expéditeur ne remonte jamais deux fois | Un retour au cas par cas, décidé par le SUPERVISOR |
| La trace d'un ticket | Un identifiant né à l'entrée, une même trace de cas pour les deux mondes, une revue chaque lundi | Une trace par monde, rapprochée à la main |
| La roadmap | Dans le BC tasks ; un agent de roadmap qui avance seul sous quatre conditions ; une adoption automatique des versions après un rejeu | Matthieu valide chaque demande et chaque adoption |
| Le premier client et la phase | Julien (WGE) en premier ; Matthieu monte la phase tant que TPB a moins de trois clients, puis le superviseur du client | Le superviseur du client monte la phase dès le premier client |
| La sécurité | Un environnement d'exécution par organisation ; l'audit du bastion visible par le client ; l'expéditeur vérifié devient l'appelant, au tri | Une machine par personne ; un audit interne seulement |
| Le suivi du coût | Le ticket posé sur chaque exécution ; une route de lecture des coûts ; un relevé chaque lundi ; le coût sur la carte | Un relevé à la main, sur demande |
| Le budget d'une passe | Le budget se vérifie entre les nœuds, et le coût d'un run remonte à l'exécution | Un plafond dans le modèle lui-même ; il n'existe pas en mode interactif |

## Les études, et où répondre

Chaque décision et chaque recommandation de ce cours vient d'une de ces études. Le fil des échanges qui les ont faites y reste.

| Étude | Ce qu'elle porte |
|---|---|
| [L'ERD du conteneur agentique](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md) | L'agent, le workflow, le passage de main, les deux sortes de skills |
| [Le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md) | La trace d'un ticket, et les domaines où le tri remet un message |
| [La preuve Gorgias](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) | Le rejeu de l'historique de PXP et la marge face à Gorgias |
| [Comment je lance mon produit](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md) | La roadmap, le produit, le prix, la sécurité, le dream |
| [Le coût d'un ticket](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md) | L'agentic factory face à l'agentic container |
| [Un conteneur par domaine](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md) | Les domaines et leurs frontières |
| [Le miroir factory ↔ container](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/7-le-miroir-factory-container.md) | L'état de chaque pièce des deux mondes |

## Comment challenger

- Lis la recommandation, puis sa source. Cherche le cas qu'elle ne couvre pas.
- Écris ton objection au SUPERVISOR dans COGS, en nommant la question et l'étude. Il relaie tes mots, mot pour mot, à la voie qui porte l'étude.
- Ta réponse change l'étude, puis le cours, puis les plans d'exécution. Le livrable final, ce sont ces plans.

## Exercice

Choisis une ligne du tableau « Ce qui reste ouvert ». Écris un cas réel de client où l'alternative serait meilleure que la recommandation, puis le coût qu'elle aurait pour TPB.

## À retenir

- Une décision de Matthieu se distingue d'une recommandation, et les deux peuvent changer sur son retour.
- Chaque grand choix de la cible a une alternative et un coût : connais les trois.
- Une objection va au SUPERVISOR, avec la question et son étude ; elle change l'étude, puis le cours, puis les plans.

Ce cours vient après le cours 5, le projet guidé. Les cours 0 à 5 t'apprennent à travailler chez TPB aujourd'hui. Ce cours 6 décrit la cible : ce que TPB construit et vend. Il change à chaque décision de Matthieu.
