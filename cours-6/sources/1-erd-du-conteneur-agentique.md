# L'ERD du conteneur agentique, sa page et les deux mondes

## En bref

- L'ERD du conteneur agentique est rangé par l'endroit où les choses tournent (le moteur, l'instance, le planificateur, le KMS), pas par ce qu'elles sont. C'est pour cela que la page ne montre pas ton modèle : intentions, skills, guardrails, workflows, agents.
- Ton modèle est bon, et presque tout existe déjà dans le code. Il manque surtout trois choses : le guardrail rattaché au skill, le mot « workflow », et une page rangée dans l'ordre de ton modèle.
- Chaque pièce monte d'un stade, de l'agentic factory vers l'agentic container, seulement quand sa mesure le prouve sur des cas réels. Opus compense ce qui manque à chaque stade.
- Une décision du SUPERVISOR ou la tienne doit revenir au conteneur sous forme de règle, pour que le même genre de message ne remonte jamais deux fois.
- Les skills existent en deux sortes, une pour chaque monde : il faut les nommer et les garder chacune à sa place.
- Ce document te pose 20 décisions. Chacune porte ses options et ma recommandation.

## Ce que l'ERD contient aujourd'hui

J'ai relevé l'ERD le 06/12 dans le code de tpb-genai-agents et de tpb-scheduler.

| Pièce | Où elle vit aujourd'hui |
|---|---|
| Le moteur et ses versions | Une version est un document qui ne change plus. Elle porte les agents, les skills, les séquences, les campagnes, les actions et les politiques du moteur. |
| L'instance | Ses réglages, ses réglages de guardrails, ses rôles, ses consentements, son plafond de phase et son identité de service. |
| Le catalogue d'intentions | Il projette les intentions écrites dans chaque skill. Chaque intention nomme son skill. |
| Les règles | Les jeux de règles de l'instance. |
| Les traces de cas | Les skills activés, les guardrails déclenchés et les actions appelées pour chaque cas. |
| Les campagnes et les séquences | Elles vivent dans le planificateur, pas dans le conteneur. |

Ce que l'on voit en le lisant :
- **Aucune entité ne s'appelle « workflow ».** Un workflow est une campagne (le déclenchement) et sa séquence (le graphe).
- **Aucune entité ne s'appelle « agent ».** Un agent est un fichier de la version du moteur, et un run est son exécution.
- **Le guardrail est déjà un seul objet pour les deux mondes**, mais il est rattaché à l'instance. Dans l'agentic factory, c'est le skill qui arme ses guardrails.
- **Les suggestions n'ont pas d'entité.** Le brouillon d'un agent et son sort (envoyé tel quel, modifié, rejeté) en tiennent lieu.

## Ton modèle face à l'ERD

| Pièce | Ton modèle | L'écart avec l'ERD |
|---|---|---|
| Intention | Les skills ont des intentions, et l'intention mène au skill. | Le modèle est déjà là. La page cache les intentions sous « Observation ». |
| Skill | Il a des intentions et des guardrails. | Dans le conteneur, le skill n'a pas de guardrails. |
| Guardrail | Il appartient au skill. | Il appartient à l'instance. |
| Workflow | Un graphe, de type job déterministe ou job agentique. | Le mot n'existe pas. La campagne prend toute la place. |
| Flow | Un chemin qui évite le LLM. | Il existe comme sous-séquence, mais on ne le voit pas. |
| Agent | Un canal avec des skills actifs. | La question « entité ou interface » est ouverte. |
| Rules | Des règles. | Elles existent, mais leur frontière avec les guardrails et les flows n'est écrite nulle part. |
| Suggestions | Ce que l'agent propose. | Le brouillon et son sort, sans entité. |

## La page « Conteneur agentique »

Aujourd'hui, COGS a deux pages : la page « Agent » et la page d'un conteneur, avec huit onglets. Les guardrails, les workflows et les agents n'ont de place sur aucune des deux.

Je propose une seule page, rangée dans l'ordre de ton modèle :
1. **Le chemin d'un cas** : intentions, skills, guardrails, workflows (flows, jobs déterministes, jobs agentiques), agents, rules, suggestions.
2. **Ce qu'il sait** : la connaissance et les mémoires.
3. **Qui est dans la boucle** : les rôles et les passages de main.
4. **Comment il va** : les mesures, le coût, les traces des cas et les améliorations.
5. **Les réglages** : la configuration, l'accès de TPB, le poste et la version.

Chaque intention montre son skill, le nombre de fois où elle est reconnue, ses corrections, et si un flow la traite sans LLM. Les campagnes restent accessibles : elles deviennent la ligne « déclenchement » de chaque workflow. Rien ne change dans COGS avant ta décision.

## Les deux mondes, pièce par pièce

| Pièce | Agentic factory (aujourd'hui) | Agentic container | Ce qui manque |
|---|---|---|---|
| De l'intention au skill | L'agent cherche un skill par mots-clés, puis le modèle choisit. | Le catalogue d'intentions choisit, sans modèle. | La factory n'a pas d'exemples d'intention et ne mesure pas si elle trouve le bon skill. |
| Skill | Un dossier long, avec des scripts, activé à la volée. | Un skill court, épinglé à une version. | Les deux sortes ne sont pas nommées (voir plus bas). |
| Guardrail | Des hooks déterministes, armés par le skill. | Des réglages joués par le logiciel, rattachés à l'instance. | Le rattachement au skill dans le conteneur. |
| Workflow | Des playlists, des tâches, des orchestrateurs qui sont des agents. | La campagne et sa séquence. | La factory n'a pas de graphe. |
| Flow | Rien : un modèle écrit toujours la réponse. | Une sous-séquence sans LLM. | Les flows de la factory. |
| Passage de main | Le SUPERVISOR et tes cartes. | Les rôles de la boucle et le passage de main unique. | Le chemin d'un conteneur client vers l'atelier. |
| Mesure et coût | Les comptes Claude et le régime. | Le coût par trace. | Le coût d'un travail de la factory par skill. |

### Le cas d'école : trois messages du 06/12 à 18:27 UTC

Tu as donné cet exemple : « Agentic Container into supervisor into moi ».

| Le message | Le conteneur (le tri) | Le SUPERVISOR | Toi |
|---|---|---|---|
| Un SMS de Klaviyo avec un code de vérification | Il ne le range pas : la règle Klaviyo couvre l'e-mail, pas le SMS. | Il sait que tu remets à zéro ton TOTP, et il le classe en bruit. | Rien. |
| Un e-mail d'Ente avec un code de vérification | Il ne le range pas : aucune règle ne connaît Ente. | Il le classe en bruit. | Rien. |
| Un e-mail de Jérôme REYNIS (Pôle Sud) sur la reprise de MML CAPITAL | Il ne le range pas. | Il le confie à la voie d'Accounting, qui écrit un brouillon. | Tu approuves le brouillon. |

**Le retour manque.** Les deux codes ont été bien classés, mais le conteneur n'a rien appris. Le prochain code d'Ente remontera de la même façon.

## L'évolution de chaque pièce, « comme un Pokémon »

Une règle vaut pour toutes les pièces : **une pièce ne monte d'un stade que si sa mesure le prouve, sur un rejeu de cas réels.**

Le guardrail sert d'exemple :
1. **Des motifs (regex).** C'est aujourd'hui. Il monte quand ses erreurs dépassent 10 % de ses déclenchements sur 30 jours.
2. **Un jeu de 100 à 200 règles**, avec un banc qui grandit à chaque retour. Il monte quand ses erreurs ne baissent plus après 20 règles ajoutées, et que la moitié de ses erreurs demandent de comprendre le sens.
3. **Les règles, puis un petit modèle (Haiku)** appelé seulement sur ce que les règles n'ont pas tranché, d'abord en observation. Il monte quand Haiku attrape au moins la moitié des erreurs restantes sans en ajouter.
4. **Le guardrail du conteneur**, avec ses verdicts tracés et ses retours.

Haiku ne peut pas faire « tampon », comme tu le craignais : il ne voit que ce que les règles n'ont pas tranché, il commence en observation, et le stade 2 doit être mesuré avant lui.

Les autres pièces suivent la même échelle :

| Pièce | Ce qui la fait monter |
|---|---|
| De l'intention au skill | La recherche trouve le skill qu'Opus aurait choisi dans 90 % des cas, sur 30 jours. |
| Skill | Trois réponses concordantes à « qu'est-ce qui t'aurait aidé ? », puis un rejeu sous Sonnet au moins aussi bon qu'Opus. |
| Script | Deux moteurs l'appellent, ou il écrit dans un BC : il devient une action. |
| Agent | Les mêmes skills sont activés ensemble sur des travaux répétés : il devient un agent fixe. |
| Flow | La même réponse part telle quelle au moins 20 fois. |
| Règle | Le guardrail se trompe moins de 2 % du temps sur 30 jours. |
| Orchestrateur | Ses battements finissent souvent sans geste nouveau : il devient un workflow. |

### Le retour d'une décision au conteneur

Le critère est simple : **un même genre de message ne remonte pas deux fois au SUPERVISOR.**

- **Les qualifications sont branchées.** 357 décisions depuis le 01/12 deviennent des règles du tri. Aujourd'hui, deux voies les écrivent à la main ; à partir du 09/12, la séquence du tri les écrit seule.
- **Les décisions sur les conversations sans réponse ne reviennent pas.** 221 décisions depuis le 03/12, dont 172 « bruit », ferment la conversation et s'arrêtent là.
- **Un canal peut échapper à la règle**, comme le SMS de Klaviyo.
- **Un code de vérification n'est pas toujours du bruit** : un agent qui se connecte l'attend parfois.
- **Les conversations de test polluent ta liste** : 101 des 172 décisions « bruit » portent sur des données de recette. C'est un défaut à corriger à sa source.

## Deux sortes de skills

Tu l'as vu chez Gorgias : ses skills n'ont pas la même tête que les nôtres.

| | Un skill de l'agentic factory | Un skill de l'agentic container |
|---|---|---|
| Qui le lit | Opus, qui décide quoi lire et quoi lancer | Sonnet, dans un workflow, sur un cas déjà lu |
| Ce qui le déclenche | L'agent lui-même | L'intention reconnue du cas |
| Sa forme | Long, avec des scripts et des références | Court, en « SI … ALORS … », avec ses intentions |
| Son coût | 18 $ en médiane par ticket | Environ 0,14 $ par ticket |

Un skill passe de l'une à l'autre par découpage, jamais par copie : le cas répété devient des intentions, les données deviennent du contexte préparé avant l'agent, les scripts deviennent des actions du moteur, et le jugement qui reste devient un skill court. Le skill de la factory reste pour les cas inconnus.

Le support est la seule pièce entièrement passée sous Sonnet. Le mainteneur du tri, quatre agents de Lead sales et trois agents d'Accounting tournent sous Opus dans leurs conteneurs, et ils marchent. Ce n'est pas un piège : les méta-agents, ceux qui améliorent le conteneur, tournent normalement sous Opus, une fois par jour ou par semaine. Ce que l'on automatise d'abord, c'est le volume : les cas répétitifs, les centaines de messages par jour.

PXP a trois espaces de skills, et non deux. Les skills s'y répartissent selon la date d'installation, pas selon leur sorte.

## Les décisions

### La page et l'ERD

**Q1. L'agent est-il une entité ou une interface ?** (révisée en partie 8)
- Option A : une entité, avec sa table.
- Option B : une interface : une doctrine, des skills actifs et un modèle, la même dans les deux mondes.
- **Je recommande B.** Une table d'agents dupliquerait la version du moteur, et son run deviendrait une deuxième vérité.

**Q2. Dans quel ordre la page montre-t-elle les pièces ?**
- Option A : l'ordre actuel, par onglets techniques.
- Option B : l'ordre de ton modèle : intentions, skills, guardrails, workflows, agents, rules, suggestions, puis connaissance, boucle, mesures et réglages.
- **Je recommande B.**

**Q3. Le guardrail appartient-il au skill ?**
- Option A : il reste rattaché à l'instance.
- Option B : il appartient au skill, dans les deux mondes ; l'instance garde le droit de le régler.
- **Je recommande B**, comme les skills de l'agentic factory le font déjà.

**Q4. « Workflow » remplace-t-il « séquence » dans le vocabulaire du produit ?** (révisée en partie 8)
- Option A : on garde « séquence ».
- Option B : le workflow est le graphe ; son type (flow, job déterministe, job agentique) se déduit de ses nœuds, sans champ nouveau.
- **Je recommande B.**

**Q5. Quelle place pour les campagnes ?**
- Option A : elles restent au centre de la page.
- Option B : elles restent dans l'ERD et deviennent la ligne « déclenchement » de chaque workflow sur la page.
- **Je recommande B.** Elles portent l'orchestration voulue « comme LRM », sans occuper la page.

**Q6. Qu'est-ce qu'un flow ?**
- Option A : une entité à part.
- Option B : un workflow sans nœud d'agent.
- **Je recommande B**, sans entité nouvelle.

**Q7. Quelle frontière entre règles, guardrails et flows ?**
- **Je recommande trois rôles distincts** : une règle réagit à un événement, un guardrail contrôle un geste d'agent, un flow répond sans LLM.

**Q8. Les suggestions automatiques ont-elles une entité ?**
- Option A : une entité nouvelle.
- Option B : une suggestion est un brouillon proposé, et on compte son sort.
- **Je recommande B.**

**Q9. Le retour sur un guardrail suit-il un seul chemin ?**
- **Je recommande oui** : le retour d'un agent et le pouce d'une personne dans COGS écrivent le même retour, et le banc du guardrail le lit.

**Q10. Les stades d'un guardrail ?**
- **Je recommande les quatre stades décrits plus haut**, avec la règle du plateau avant tout petit modèle.

**Q11. Faut-il une séance d'ERD avant de toucher à la page ?**
- **Je recommande oui** : une séance sur l'ERD et ton modèle, puis la maquette mise à jour, puis sa carte de produit.

### Le retour d'une décision au conteneur

**H1. Un seul chemin de retour ?**
- Option A : chaque source garde son chemin.
- Option B : toute décision du SUPERVISOR sur un message, qualification ou conversation sans réponse, tous canaux, prend le chemin des qualifications du tri.
- **Je recommande B.** Un seul nœud écrit les règles du tri.

**H2. Que fait-on d'un code de vérification ?**
- **Je recommande cette règle** : un code va à l'agent qui l'attend, sinon c'est du bruit.

**H3. Quel critère mesure le retour ?**
- **Je recommande** : un même expéditeur ne remonte jamais deux fois au SUPERVISOR, compté chaque semaine.

### Les deux sortes de skills

**K1. Comment nomme-t-on les deux sortes ?**
- **Je recommande** « skill de l'agentic factory » et « skill de l'agentic container », dans le produit et dans la doctrine.

**K2. Comment reconnaît-on la sorte d'un skill ?**
- Option A : un champ nouveau dans son en-tête.
- Option B : sa forme : un fichier d'intentions fait un skill du container.
- **Je recommande B.** L'en-tête d'un skill garde seulement son nom et sa description.

**K3. Comment évite-t-on une sorte au mauvais endroit ?**
- **Je recommande un seul check de tpb-entropy** : un agent Sonnet d'un workflow lié à un skill de la factory est une erreur, et un skill du container qui porte des scripts aussi.

**K4. Que fait-on des agents Opus d'un conteneur ?**
- Option A : on les interdit.
- Option B : on les garde sous Opus, comme des agents de leur conteneur.
- **Je recommande B.** Un agent Opus dans un conteneur n'est pas un piège. Les méta-agents (le mainteneur du tri, les agents qui développent et maintiennent le workflow du dream) tournent normalement sous Opus : leur fréquence est faible et maîtrisée, une fois par jour ou par semaine, et ils marchent aujourd'hui. L'ordre de passage sous Sonnet suit le volume : d'abord les nœuds qui traitent des centaines de messages par jour et des cas répétitifs. Un agent Opus passe sous Sonnet seulement quand son volume le demande. Matthieu, le 7 décembre 2026 : « tout ce qui est méta-agent, donc les agents qui améliorent le container, c'est normal que ça tourne sous Opus, c'est pas un piège. »

**K5. Comment un skill passe-t-il d'une sorte à l'autre ?**
- **Je recommande le découpage** décrit plus haut. Le nouveau skill sert seulement après un rejeu sur des cas réels.

**K6. Combien d'espaces de skills par organisation ?**
- Option A : un espace par sorte de skill.
- Option B : un seul espace, rangé par sorte, tenu par un check.
- **Je recommande B.** Pour PXP, cela veut dire fusionner ses espaces dans « project-x-paris-skills » et retirer le doublon.

Le détail technique et les sources sont sur la forge, dans l'initiative « Les containers par organisation ».

## 8. La repasse DDD (06/12, 22:10 UTC, après la réponse de Matthieu de 21:32 UTC)

Matthieu m'a demandé de remettre en cause ses mots et les miens, avec le skill pipelined-ddd et ses patterns structurels de tier 1. Le
détail est dans `REPASSE-DDD-DE-L-ERD.md`, à la racine de l'initiative. Voici ce qui change.

**Q1 change : un agent n'est pas une entité, et « interface » était le mauvais mot.**
- Sa définition est une valeur de la version du moteur : elle n'a pas de vie propre, et elle disparaît avec sa version.
- Son exécution est un agrégat : le run.
- Le canal de l'agentic factory est un agrégat de COGS, pas du conteneur.
- Ce qui est commun aux deux mondes est un contrat publié, le profil d'agent : une doctrine, des skills actifs, un modèle.

**Q4 change : la séquence ne devient pas « le workflow ».**
- Une campagne porte de 1 à N séquences (des variantes A/B). Elle porte aussi la population, la phase, la fenêtre, le budget et la
  conversion : ce n'est pas un simple déclenchement.
- Ta doctrine dit déjà « Une campagne reçoit le message, et sa séquence le pousse dans des étapes déterministes » (§ 22).
- On garde la campagne, la séquence et l'exécution, avec les mots de LRM. « Workflow » est le mot d'une personne pour « une campagne et
  ses séquences », et le mot de la doctrine pour la forme d'un graphe. Ce n'est pas une table.

**Ce qui est juste et reste.** La phase a trois plafonds (la version, l'instance, la séquence), chacun sur son vecteur. Le planificateur
calcule une seule fois la phase qui s'applique. Toutes les évolutions venues de LRM restent : la population, les variantes, la fenêtre, le
budget, la conversion, la clé de groupe, les signaux, les sorties des nœuds.

**Les violations, et leur état réel** (relu dans le code à 22:30 UTC) :
- Les compteurs persistés d'une séquence et ses références du commerce et de la messagerie sont déjà retirés, par les migrations 115 et
  132. Ma première lecture n'avait vu que les migrations qui les ajoutaient.
- Le statut d'une séquence existe encore, sans écrivain trouvé. Un plan le mesure, puis le retire si rien ne le lit ni ne l'écrit.
- La forme d'agent n'a pas de contrat commun. Un schéma « profil d'agent » entre dans les contrats.
- Une séquence verrouillée doit changer seulement par une adoption. Un plan vérifie que la mise à jour le refuse.
