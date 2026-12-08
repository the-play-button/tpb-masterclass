# D'un skill à un workflow : la répétition décide

**Ce que tu sauras faire.** Dire ce que fait le workflow de capitalisation, et sur quelle entrée il travaille. Appliquer son critère : combien de fois un travail doit revenir avant qu'on propose un workflow.

**Pourquoi chez un client.** Les premières semaines, beaucoup de demandes d'un client passent par la factory, au prix fort. La capitalisation repère celles qui reviennent et les transforme en workflows du conteneur. Le FDE qui la comprend sait quoi montrer au client : ce qui se répète, et ce qui va devenir moins cher.

Le dream améliore un conteneur qui existe. Une autre boucle fait naître des workflows nouveaux : la **capitalisation**. Elle regarde ce que l'agentic factory refait.

## La vision de Matthieu

Doctrine § 22 : « Un skill commence comme aujourd'hui (un .md, une CLI, des scripts). On lui ajoute des intentions et du context priming à mesure que ses cas se répètent. À la fin, il devient un workflow sous Sonnet, meilleur que le skill d'aujourd'hui sous Opus. Le LLM garde l'inconnu ; ce qui se répète passe au déterminisme. »

Matthieu : « il faut un espèce de mécanisme où le skill se renforce à tel point qu'à la fin, ça devient un workflow qui tourne avec Sonnet et qui marche encore mieux que ce qui se passait avec Opus. […] Et ça dépend aussi de la répétition. »

## Le workflow de capitalisation

Il vit à côté du dream. Il relit les tickets des deux mondes :

1. il lit les traces de la période ;
2. il les regroupe par intention ;
3. il compte les occurrences, sur la semaine et sur 30 jours ;
4. il applique le critère ;
5. il propose une intention, un contexte préparé, un flow ou un workflow, avec des tickets d'exemple ;
6. il écrit une carte à Matthieu. Le design reste à lui.

## Le critère

Le critère reprend les mots de Matthieu : « 2 fois, 3 fois, 4 fois, ou alors si c'est fait une fois, mais qu'on anticipe une certaine fréquence ».

| Occurrences | Ce qui se passe |
|---|---|
| 1 fois | Rien : la demande reste dans l'agentic factory |
| 2 fois sur 30 jours | L'intention entre en observation, avec ses tickets d'exemple |
| 3 fois ou plus sur 30 jours | La proposition part |
| 1 fois, avec une fréquence attendue | La proposition part tout de suite (une clôture mensuelle, un rapport hebdomadaire) |

## La trace est l'entrée

Sans trace, rien ne se compte. Une trace propre de chaque ticket permet de dire « ceci aurait pu être déterministe ». Une semaine de mesure l'a montré : 182 des 456 gestes en attente de Matthieu étaient des qualifications. Une qualification répétée est une intention qui manque au tri.

## Exemple : les qualifications de leads

La factory qualifie à la main, chaque jour, des leads arrivés par le site d'un client : elle lit la société, cherche sa taille, et décide si le lead va aux commerciaux. Le compte sur 30 jours dit : 40 fois. La capitalisation propose une intention « qualifier un lead entrant », un contexte préparé (la société et sa taille, lues avant l'agent) et un skill court pour Sonnet. Matthieu valide le design ; la qualification descend dans le conteneur Lead sales.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le critère compte les occurrences sur 30 jours | Une personne repère à l'œil ce qui se répète | Le compte ne rate rien et ne se fatigue pas. Le coût : il faut une trace propre de chaque ticket. |
| Une seule occurrence suffit si une fréquence est attendue | On attend toujours trois occurrences | Une clôture mensuelle ne revient que douze fois par an : attendre trois mois coûte trois passages par la factory. Le coût : il faut savoir quelles demandes ont une fréquence connue. |
| La capitalisation propose ; Matthieu garde le design | Elle crée le workflow seule | Un workflow change la façon dont un client est servi : c'est une décision produit. Le coût : chaque proposition attend une carte. |

## Exercice

Sur 30 jours, la factory a fait chez un client : 1 export de données, 2 corrections d'adresse de livraison, 5 rapprochements bancaires, et 1 déclaration de TVA. Applique le critère à chacun, et dis ce qui se passe.

## À retenir

- La capitalisation compte ce que la factory refait, par intention.
- Deux fois : on observe. Trois fois, ou une fréquence connue : on propose un workflow.
- Le skill finit en workflow sous Sonnet ; le LLM garde l'inconnu.

Source : la doctrine de TPB, § 22 ; [l'étude du flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), parties « Le workflow de capitalisation » et « Ce que montre la semaine ».
