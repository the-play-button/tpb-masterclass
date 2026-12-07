# Le flux tracé : la trace d'un ticket dans l'agentic factory

## En bref

- Mis à jour le 07/12 avec ta vision du 06/12 (un conteneur par domaine) et tes corrections du 07/12 à 01:53 UTC : F1, F2, F6 et F7.
- Un ticket naît de tes boîtes, de WhatsApp ou des shared mailboxes ; il passe d'abord par le tri, qui le remet au conteneur de son domaine, et le SUPERVISOR ne reprend que ce qu'on lui passe. Ton canal SUPERVISOR est le flux de l'usine, qui contourne ce système : c'est le domaine Factory, celui du CTO, séparé de Product, celui du CPO.
- Les 20 domaines de ta liste ont chacun leur ligne : ce qu'ils font, avec tes mots, et ce que le tri leur remet. Ce que tes mots tranchent est écrit comme acquis ; le reste est une décision que j'ai prise, avec sa raison.
- Chaque étape d'un ticket laisse déjà une trace dans l'agentic factory : tes mots, les suivis du SUPERVISOR, les commits, les retours sur les guardrails, les rapports, tes cartes.
- Aucun fil ne court du début à la fin. Chaque trace a sa propre clé (l'heure de ton message, le suivi, le canal, le chantier), et on relie un ticket en lisant des textes à la main.
- Une trace complète est l'entrée de la productisation : elle montre ce qui se répète, donc ce qui peut passer dans l'agentic container.
- Le premier relevé, sur la semaine du 30/11 au 06/12, montre que la qualification est le premier candidat : 182 de tes 456 gestes en attente sont des qualifications.
- Les 9 choix de la fin sont mes recommandations pour les plans d'exécution, que tu relis avec le cours. F9 est déjà fait.

## Le flux cible d'un ticket : tout passe d'abord par le tri

Ma première version traçait un seul flux : toi qui écris au SUPERVISOR. Tu l'as relevé le 06/12 à 21:32 UTC : c'est faux à la première étape. Le flux cible est celui-ci.

1. **Un ticket naît de n'importe quel message.** Il vient de chacune de tes boîtes mail, de chaque message WhatsApp que tu reçois, des shared mailboxes, ou de tes propres messages WhatsApp.
2. **Le conteneur de tri le reçoit d'abord.** Il pose ses labels : l'organisation, le domaine et l'intention. Il n'exécute rien.
3. **Le tri remet le message au conteneur de son domaine.** Depuis le 06/12 à 17:10 UTC, 45 boîtes du tri (15 à TPB, 15 à WGE, 15 à PXP) démarrent un cas à l'entrée `case` du conteneur de leur domaine, avec le même message et la même conversation. Le support de PXP et de KOMDAB le fait depuis le 02/12. KOMDAN n'a pas encore de conteneur de tri.
4. **Le conteneur fait son travail, ou passe la main.** Au début, avec une faible maturité, il passe presque tout.
5. **Le SUPERVISOR reprend ce qui lui est passé.** C'est le chemin de la majorité des tickets.

**Ton canal SUPERVISOR est le flux de l'usine.** Quand tu écris au SUPERVISOR, tu contournes ce système : c'est ton rôle de constructeur, dans le domaine Factory, avec l'agentic programming factory. Factory est le domaine du CTO : il fabrique le produit. Product est le domaine du CPO : il tient la roadmap du produit. Ce sont deux domaines séparés, dans un SaaS comme dans toute autre entreprise. Le client, lui, aura un assistant : ses messages suivront le flux cible ci-dessus. Les deux rôles se séparent : le tableau ci-dessous trace le flux de l'usine, pas celui du produit.

**Ce qui manque pour le flux cible.** La production sert 65 conteneurs de domaine, et 29 cases de la carte sont encore vides (Admin et Legal partout, MML presque partout). Le tri ne remet donc pas encore un message à chaque domaine de chaque organisation. Tu détailleras Lead marketing et les fonctions support, comme tu l'as annoncé le 06/12 : tes mots corrigeront alors la partie suivante.

## Les domaines où le tri remet un message (07/12, avec ta vision et tes corrections)

Un conteneur par domaine et par organisation. Les noms restent ceux de ton framework, en anglais. Chaque ligne dit ce que le domaine reçoit
du tri ; les mots entre guillemets sont les tiens (06/12 à 10:24 et 23:36 UTC, 07/12 à 01:53 UTC).

| Domaine | Ce qu'il fait | Ce que le tri lui remet |
|---|---|---|
| Strategy | « l'equipe dirigeante et les architectes de l'entreprise qui regarde les chiffres (bi), qui prenne des decisions et qui lancent des projets (tpb tasks) » | Les chiffres, les décisions, les projets ; les partenaires |
| Lead marketing | Définir les funnels et publier : un article, des posts, des commentaires, des vidéos, en organique ou en payant, plateforme par plateforme (Google, réseaux sociaux et YouTube, app stores, job boards, communautés) | Ce qui touche une publication, une plateforme, une campagne d'acquisition |
| Product-led growth | « tout ce qui est gratuit et lead magnet » : un échantillon, un essai gratuit ; « le produit va chercher le client » | Une demande d'échantillon, d'essai, de ressource gratuite |
| Offer | « comment on package le produit, comment on quote on price » : les plans, les bundles, les promotions, les pages de paiement, les devis | Une demande de prix, de devis, d'offre |
| Product | Le conteneur « lié aux roadmaps produit », pour un SaaS ; le domaine du CPO | Une demande de fonctionnalité, un retour sur le produit |
| Factory | L'agentic programming factory, qui fabrique le produit ; le domaine du CTO. Il existe seulement quand le produit est un logiciel que nous faisons nous-mêmes (TPB, KOMDAN) ; « côté PXP et WGE c'est vide » | Le travail de construction ; ton canal SUPERVISOR en est le flux |
| Lead sales | L'outreach à froid multicanal, l'auto-reply et ses relances, le passage de main aux vendeurs pour closer, la banque de réponses aux objections ; on vit dans tpb-lrm, puis tpb-crm | La réponse d'un prospect, un rendez-vous, une objection |
| Self-delivery | « tout ce qui est on boarding automatisé 1:many » : « la phase de setup qu'on productise » | Une demande de mise en route qu'un parcours automatique sait servir |
| Delivery | La livraison 1:1 : toute la logistique de livraison et le suivi de commande, et ce qu'on fait en agentique, personnalisé comme si des humains le faisaient | Une commande à suivre, une livraison en défaut, un onboarding personnalisé |
| Customer marketing | Les newsletters et les campagnes d'e-mails aux clients (Klaviyo chez PXP, l'account-based marketing chez WGE) | Ce qui touche une campagne envoyée aux clients |
| Customer sales | Le CARE (check, amplify, retain, expand) des clients payants : les tâches du CRM, l'hygiène du CRM, les demandes de témoignages | Le message d'un client payant qui n'est pas du support |
| Help center | « un KMS de support » : les documents publics que l'on donne à un agent de support, la partie SAVE | Une demande sur la documentation publique |
| Help desk | Le support client, « exactement ce que fait Gorgias » | Une demande de support d'un client |
| Studio | La création : présentations, documents, copywriting, vidéos, posts, reels | Une demande de création |
| Engineering | Le logiciel qu'une organisation utilise pour elle-même ; porté par TPB pour WGE, PXP et MML | Un défaut ou une demande sur un outil interne |
| IT ops | Le parc et les accès de chaque organisation | Un poste, un compte, un accès |
| Accounting | La comptabilité et ses chiffres | Une facture, un relevé, une pièce |
| Admin | « communication avec urssaf impots.gouv.fr etc. », les certifications, le CIR, le statut JEI | Un courrier d'une administration |
| Legal | La revue de contrats, la veille réglementaire, une demande DSAR | Un contrat, une demande DSAR |
| People | Le recrutement, et la RH : l'arrivée, la mobilité (formation, connaissance, management) et le départ | Une candidature, une arrivée, un départ |

### Ce que tes mots ont décidé, écrit comme acquis

- **Un conteneur porte autant de skills qu'il en faut** (F1). Il n'y a aucune règle « un skill par plateforme ». Pour Lead marketing,
  tu hésites entre des sous-conteneurs et un seul conteneur aux campagnes préfixées : « c'est pas du tout final ». Un conteneur
  `lead-marketing` sert aujourd'hui TPB, WGE, PXP et KOMDAN ; ton détail fixera sa forme.
- **tpb-messaging porte tout format comme un message** (F2) : « un reel une video youtube un commentaire reddit au final c'est un
  message ». Studio garde donc un seul conteneur par organisation, comme la production le sert. Les spécificités de chaque plateforme
  deviennent des skills.
- **Self-delivery est l'onboarding automatisé, 1:many** (F6). C'est la phase de setup qu'on productise. On la fait d'abord en agentique,
  dans un conteneur, pour absorber les erreurs qu'on ne peut pas anticiper. Elle passe ensuite dans le logiciel, et le client se configure seul,
  « off the shelf ». C'est « une extension du produit ». Notre exemple est le skill hub d'onboarding : un sous-skill par profil
  (développeur, approbateur, lecteur de tableau de bord, opérateur IT, administrateur d'organisation, client externe, poste COGS). Chacun
  donne les accès dans le logiciel, et aucun e-mail ne part. Ce hub entre dans un domaine `self-delivery` des skills de TPB (ta demande
  du 07/12 à 01:58 UTC). La même mise en route, faite en agentique et personnalisée comme par un humain, est du 1:1 : elle vit dans
  Delivery. Les séquences d'e-mails d'onboarding personnalisées en sont l'exemple. Pour un produit physique, « y'a rien dans cette case » :
  le magasin est déjà « off the shelf ».
- **Factory et Product sont deux domaines** (F7). Factory, c'est le CTO ; Product, c'est le CPO. La « fusion factory → product » de ma
  carte du 07/12 est retirée partout : du plan 12.1, de la carte des domaines et du cours.
- **Admin et Accounting sont séparés** : « en réalité c'est séparé ». Accounting calcule (la TVA, la liasse) ; Admin échange avec
  l'administration (le dépôt, le courrier de l'URSSAF, le CIR, le JEI).
- **Une demande DSAR va dans Legal**, comme celle de WGE.
- **TPB Tasks sert Strategy** : l'équipe dirigeante y lance ses projets.
- **Le devis vit dans Offer** : les pages de paiement, les webshops et les « quoting agent » sont dans Offer.
- **PLG envoie lui-même la valeur gratuite** : dans l'exemple de GitGuardian, le produit scanne et envoie les résultats, « le produit va
  chercher le client ».
- **Les conteneurs sont les 20 domaines de ta liste** : les 18 du 06/12 à 10:24 UTC, plus Admin et Legal ajoutés à 23:36 UTC. Aucun
  autre domaine n'a de conteneur.

### Les décisions que j'ai prises, et pourquoi

- **Delivery tient toute la logistique et tout le suivi de commande des produits physiques.** Ta phrase du 06/12 s'arrête sur « suivi
  de commande pour les… » ; je la lis « pour les produits physiques (WGE, PXP) ». Le 07/12, tu écris que la case Self-delivery est vide
  pour un produit physique. Le suivi de commande, même automatique, vit donc dans Delivery.
- **Lead sales demande le devis à Offer pendant un deal.** Un seul domaine calcule un prix.
- **La réponse à un envoi de PLG va dans Lead sales.** PLG envoie la valeur ; la personne qui répond devient un lead dans tpb-lrm. Lead
  sales vit dans tpb-lrm et tient déjà l'auto-reply : un seul domaine répond aux prospects.
- **Un lead devient client à l'offre acceptée.** C'est le passage de DEAL à CARE du framework : le lead quitte tpb-lrm, et le client vit
  dans tpb-crm, où Customer sales travaille.
- **Engineering et IT ops sont deux conteneurs.** Engineering fait le logiciel interne ; IT ops tient le parc et les accès. Ta liste les
  nomme tous les deux. Engineering n'est pas Factory : Engineering sert l'organisation, Factory fabrique le produit vendu.
- **Finance entre dans Accounting** tant qu'elle n'a pas de cas à elle : elle n'est pas dans ta liste. Knowledge, Training et Management
  entrent dans People, sous la mobilité, comme tu l'as écrit.
- **Le recrutement appartient à People, et ses annonces à Lead marketing.** Tu as nommé les job boards parmi les plateformes de Lead
  marketing ; People tient la candidature, de son arrivée à l'embauche.
- **Les partenaires appartiennent à Strategy**, où le skill `strategy/partnerships` vit déjà.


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

## Mes choix pour les plans d'exécution

Ce ne sont pas des questions : ce sont mes recommandations pour les plans d'exécution. Tu les relis dans le cours et dans les plans, comme tu l'as demandé le 06/12 (« le livrable, là, c'est vraiment les plans d'exécution à la fin »). Une objection de ta part les change. L'ADR reste le tien.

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
- **C'est fait, par l'option B.** Le tri démarre un cas à l'entrée `case` du conteneur, sur le même message et dans la même conversation : 45 boîtes l'ont fait le 06/12. WhatsApp n'a pas d'adresse « + », et un renvoi coupe la conversation. L'adresse « + » reste utile pour une boîte qu'un humain lit, pas pour un conteneur.

Le détail technique, le script du relevé et ses chiffres sont sur la forge, dans l'initiative « Les containers par organisation ».
