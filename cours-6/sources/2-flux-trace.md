# Le flux tracé : la trace d'un ticket dans l'agentic factory

## En bref

- Un ticket naît de tes boîtes, de WhatsApp ou des shared mailboxes ; il passe d'abord par le tri, qui le remet au conteneur de son domaine, et le SUPERVISOR ne reprend que ce qu'on lui passe. Ton canal SUPERVISOR est le flux de l'usine, qui contourne ce système.
- Chaque étape d'un ticket laisse déjà une trace dans l'agentic factory : tes mots, les suivis du SUPERVISOR, les commits, les retours sur les guardrails, les rapports, tes cartes.
- Aucun fil ne court du début à la fin. Chaque trace a sa propre clé (l'heure de ton message, le suivi, le canal, le chantier), et on relie un ticket en lisant des textes à la main.
- Une trace complète est l'entrée de la productisation : elle montre ce qui se répète, donc ce qui peut passer dans l'agentic container.
- Le premier relevé, sur la semaine du 30/11 au 06/12, montre que la qualification est le premier candidat : 182 de tes 456 gestes en attente sont des qualifications.
- Ce document te pose 9 décisions. Chacune porte ses options et ma recommandation.

## Le flux cible d'un ticket : tout passe d'abord par le tri

Ma première version traçait un seul flux : toi qui écris au SUPERVISOR. Tu l'as relevé le 06/12 à 21:32 UTC : c'est faux à la première étape. Le flux cible est celui-ci.

1. **Un ticket naît de n'importe quel message.** Il vient de chacune de tes boîtes mail, de chaque message WhatsApp que tu reçois, des shared mailboxes, ou de tes propres messages WhatsApp.
2. **Le conteneur de tri le reçoit d'abord.** Il pose ses labels : l'organisation, le domaine et l'intention. Il n'exécute rien.
3. **Le tri remet le message au conteneur de son domaine.** Aujourd'hui, il le renvoie à l'adresse « + » que lit ce conteneur. Le support de PXP et de KOMDAB, lui, démarre déjà sur l'événement « message reconnu » du tri, avec le même message et la même conversation.
4. **Le conteneur fait son travail, ou passe la main.** Au début, avec une faible maturité, il passe presque tout.
5. **Le SUPERVISOR reprend ce qui lui est passé.** C'est le chemin de la majorité des tickets.

**Ton canal SUPERVISOR est le flux de l'usine.** Quand tu écris au SUPERVISOR, tu contournes ce système : c'est ton rôle de constructeur, dans le domaine Factory, avec l'agentic programming factory. Le client, lui, aura un assistant : ses messages suivront le flux cible ci-dessus. Les deux rôles se séparent : le tableau ci-dessous trace le flux de l'usine, pas celui du produit.

**Ce qui manque pour le flux cible.** Les 18 conteneurs ne sont pas installés pour toutes les organisations, donc le tri ne sait pas encore tout router. Les responsabilités de chaque domaine viennent de toi : je te les ai demandées en carte.

## Le parcours d'un ticket de l'usine aujourd'hui

Le périmètre est le tien : le SUPERVISOR, les orchestrateurs et les opérateurs, sans les superagents.

| Étape | La trace qui existe | Cette semaine | Ce qui la relie au ticket |
|---|---|---|---|
| 1. La demande entre | Ton message, ta boîte, une réponse à une carte | — | Rien : aucun identifiant de ticket n'est créé. |
| 2. Tes mots sont capturés | Le journal de tes mots | 99 messages, depuis le 04/12 seulement | L'heure de ton message. |
| 3. Le SUPERVISOR confie le travail | Un suivi par voie | 578 suivis, dont 269 fermés ; 62 sans chantier | L'id du suivi. Une demande donne plusieurs suivis. |
| 4. La voie travaille et commite | La transcription du canal ; le canal dans chaque commit | Dans tpb-cogs, 2 590 commits, et aucun ne cite un ticket | Le canal, pas le ticket. |
| 5. Un guardrail parle | Les retours sur les guardrails | 1 757 retours | Le canal, pas le ticket. |
| 6. La voie rend compte | Le rapport au SUPERVISOR | 2 453 rapports | Le suivi, cité dans le texte. |
| 7. Un geste t'attend | Ta carte dans tpb-approval | 456 gestes ouverts | Le chantier. |

## Ce qui manque pour relire un ticket

1. **Un identifiant de ticket**, né à l'entrée et porté partout.
2. **L'intention de la demande**, écrite à l'entrée. Mon étiquetage de la semaine laisse 47 suivis dans « Autre ».
3. **Les gestes de la voie, rangés** : la commande lancée, l'écriture faite, le skill activé. Dans le conteneur, la trace de cas a déjà cette forme.
4. **Le coût par ticket.** Le document « Le coût d'un ticket » le mesure pour la première fois.
5. **Tes messages d'avant le 04/12**, qui n'ont pas été capturés.
6. **Un seul magasin**, lisible par le conteneur et par le dream. Les suivis vivent dans un fichier local du SUPERVISOR.

## Pourquoi la trace compte

Une trace propre permet de dire « ceci aurait pu être déterministe », puis de définir une intention, puis un workflow. Elle alimente quatre pièces :
- les tickets d'une même famille donnent les exemples d'intention d'un skill ;
- les mêmes recherches, refaites ticket après ticket, deviennent du contexte préparé avant l'agent ;
- la même réponse, envoyée plusieurs fois, devient un flow sans LLM ;
- les mêmes skills activés ensemble deviennent un agent fixe.

La forme cible existe déjà : c'est la trace de cas du conteneur. Si l'agentic factory écrit la même trace, une seule source sert les deux mondes.

## Le workflow de capitalisation

Il vit à côté du dream. Il relit les tickets des deux mondes et propose ce qui mérite d'être productisé :
1. il lit les traces de la période ;
2. il les regroupe par intention ;
3. il compte les occurrences, sur la semaine et sur 30 jours ;
4. il applique le critère ;
5. il propose une intention, un contexte préparé, un flow ou un workflow, avec des tickets d'exemple ;
6. il t'écrit une carte. Le design et l'ADR restent à toi.

Le critère reprend tes mots (« 2 fois, 3 fois, 4 fois, ou alors si c'est fait une fois, mais qu'on anticipe une certaine fréquence ») :

| Occurrences | Ce qui se passe |
|---|---|
| 1 fois | Rien : la demande reste dans l'agentic factory. |
| 2 fois sur 30 jours | L'intention entre en observation, avec ses tickets d'exemple. |
| 3 fois ou plus sur 30 jours | La proposition part. |
| 1 fois, avec une fréquence attendue | La proposition part tout de suite (une clôture mensuelle, un rapport hebdomadaire). |

## Qui écrit la trace

| Option | Comment | Pour | Contre |
|---|---|---|---|
| A. Les hooks | Le canal déclare son ticket une fois ; chaque commit, retour et carte le reprend ; un script extrait les gestes à la fermeture. | Déterministe, gratuit, complet. | Il faut ajouter le ticket aux hooks et aux outils du SUPERVISOR. |
| B. Un guardrail de fin de travail | Il bloque la fin d'un ticket tant que la trace n'est pas écrite. | Simple à armer. | Il coûte des jetons, et l'agent écrit de mémoire. |
| C. Le battement de l'orchestrateur | L'orchestrateur écrit la trace des tickets fermés de ses voies. | Un seul écrivain. | Tardif, lourd, et le SUPERVISOR n'a pas d'orchestrateur au-dessus de lui. |

## Ce que montre la semaine du 30/11 au 06/12

| Famille | Suivis | Les plus fréquents |
|---|---|---|
| Capacité et accès de la flotte | 95 | Les comptes Claude (35), tes codes TOTP (17), ton mot de passe Google TPB (13) |
| Outiller le SUPERVISOR | 90 | Son outillage (19), le battement et le rattrapage (10) |
| Réparer un défaut de production | 62 | Les erreurs de COGS en production (30), l'incident Spendesk de WGE (10) |
| Les opérations de WGE | 47 | Le CRM du Royaume-Uni (15) |
| Tes surfaces | 45 | tpb-approval qui se lit comme un brouillon (25) |
| Le conteneur agentique | 37 | Les skills en ligues (8), ton assistant productisé (6) |
| Les data stacks et la BI | 27 | La data stack de WGE (18) |
| Accounting | 27 | La clôture de novembre de MML CAPITAL (14) |

Ce que j'en tire :
1. **La qualification est le premier candidat.** Une qualification répétée est une intention qui manque au tri.
2. **La capacité de la flotte revient sans cesse.** Les comptes Claude ont déjà leur skill ; les codes TOTP et les mots de passe suivent le même chemin.
3. **La réparation d'une erreur de COGS est un workflow qui s'ignore** : lire l'erreur, trouver la cause, corriger, prouver.
4. **La clôture comptable a une fréquence connue**, et elle est déjà dans le conteneur Accounting.
5. **Les guardrails disent où les agents tombent** : les quatre retours les plus fréquents parlent d'un arrêt ou d'une fin de tour. C'est une classe, à traiter en une fois.

## Les décisions

**F1. Quel identifiant porte un ticket ?**
- Option A : l'id du suivi du SUPERVISOR, créé quand il confie le travail.
- Option B : un identifiant né à l'entrée : la clé de ton message pour tes demandes, la conversation pour un client.
- **Je recommande B.** Une demande donne plusieurs suivis ; seul un identifiant né à l'entrée les relie tous.

**F2. Où vit la trace ?**
- Option A : le fichier des suivis du SUPERVISOR, élargi.
- Option B : une trace recalculée chaque semaine à partir des sources.
- Option C : la trace de cas du conteneur, pour les deux mondes.
- **Je recommande C.** Une seule forme de trace sert le dream et la capitalisation des deux mondes.

**F3. Qui écrit la trace ?**
- **Je recommande A, les hooks**, et un guardrail seulement pour ce que les hooks ne voient pas (une voie qui finit sans commit).

**F4. Qui pose l'intention d'un ticket ?**
- **Je recommande le tri, à l'entrée**, par des règles d'abord ; le relevé de la semaine la corrige.

**F5. Comment mesure-t-on le coût d'un ticket ?**
- **Je recommande l'usage mesuré par canal, additionné par ticket.** Le document « Le coût d'un ticket » en donne la première mesure.

**F6. Quel critère déclenche la capitalisation ?**
- **Je recommande** : 2 occurrences sur 30 jours, l'intention en observation ; 3 occurrences, la proposition ; 1 occurrence avec une fréquence attendue, la proposition tout de suite.

**F7. À quelle fréquence la revue ?**
- **Je recommande chaque lundi**, sur la semaine passée, avec une carte pour toi.

**F8. Quel périmètre ?**
- **Je recommande le SUPERVISOR, les orchestrateurs et les opérateurs**, sans les superagents, comme tu l'as dit.

**F9. Comment le tri remet-il un message à son conteneur ?**
- Option A : il renvoie le message à l'adresse « + » que lit le conteneur, comme aujourd'hui pour tes boîtes.
- Option B : il publie l'événement « message reconnu », et le conteneur démarre sur le même message, dans la même conversation. Le support le fait déjà depuis le 02/12.
- **Je recommande B.** WhatsApp n'a pas d'adresse « + ». Un renvoi crée une copie du message et coupe la conversation : la réponse du conteneur ne part plus dans le fil d'origine. L'adresse « + » reste utile pour une boîte qu'un humain lit, pas pour un conteneur.

Le détail technique, le script du relevé et ses chiffres sont sur la forge, dans l'initiative « Les containers par organisation ».
