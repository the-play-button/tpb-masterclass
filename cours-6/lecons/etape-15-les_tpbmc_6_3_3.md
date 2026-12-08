# Deux sortes de skills : pour Opus, pour Sonnet

**Ce que tu sauras faire.** Distinguer un skill de l'agentic factory d'un skill de l'agentic container : qui le lit, ce qui le déclenche, sa forme, son coût. Dire quand un agent sous Opus a sa place dans un conteneur.

**Pourquoi chez un client.** Chez un client, tu vas écrire et ranger des skills. Un skill long, écrit pour Opus, et donné à l'agent final d'un conteneur sous Sonnet, donne de mauvaises réponses ; le même skill lu sous Opus ruine la marge. Le FDE qui sait la sorte d'un skill choisit le bon modèle et la bonne forme du premier coup.

## La règle

Un skill est un dossier d'instructions (un `SKILL.md`, souvent avec des scripts ou des actions) qu'un agent lit pour faire un travail. Les deux mondes n'utilisent pas les mêmes. Matthieu :

> « nos skills, d'une façon générale, sont des skills un peu opus pour Opus, alors que dans les containers, c'est plutôt des skills pour sonner. Donc t'es plus fin, plus travaillé, et en général plutôt déclenché par des workflows. »

> « Cette distinction-là, personne ne l'a jamais faite. »

Cette règle est dans la doctrine de TPB (§ 22). Une sorte de skill ne s'utilise pas à la place de l'autre.

## Les deux sortes

| | Un skill de l'agentic factory | Un skill de l'agentic container |
|---|---|---|
| Qui le lit | Un agent polymorphique sous Opus, qui décide quoi lire et quoi lancer | L'agent final d'un conteneur, sous Sonnet, dans une séquence, sur un cas déjà lu |
| Ce qui le déclenche | L'agent lui-même | L'intention reconnue du cas |
| Sa forme | Long, avec des scripts et des références | Court, en « SI … ALORS … », avec ses intentions |
| Son coût par ticket | Environ 18 $ en médiane | Environ 0,14 $ |

Sur les procédures d'un help desk, Matthieu dit : « Les procédures côté skill Gordias, c'est plutôt des `if`, `then`, `else`, `when`, etc. » ; « dans le container, il faut des skills de procédure, vraiment. »

## Un agent Opus dans un conteneur n'est pas un piège

Un conteneur agentique peut faire tourner des agents sous Opus. C'est normal pour ses **méta-agents**, les agents qui améliorent le conteneur : le mainteneur du tri, ou les agents qui développent et maintiennent le workflow du dream. Ils tournent une fois par jour ou une fois par semaine, et cette fréquence se maîtrise.

Ce que l'on automatise d'abord, c'est le **volume** : les cas répétitifs, les centaines de messages par jour. C'est là qu'un agent final sous Sonnet fait la marge du conteneur. Matthieu :

> « il faut automatiser ce qui a beaucoup de volume. Tu vois, alors des centaines de messages par jour, des trucs répétitifs, faut l'automatiser. Mais tout ce qui est méta-agent, donc les agents qui améliorent le container, c'est normal que ça tourne sous Opus, c'est pas un piège. J'ai jamais dit qu'il fallait pas de Opus dans un container. »

Aujourd'hui, le mainteneur du tri, quatre agents de Lead sales et trois d'Accounting tournent sous Opus dans leurs conteneurs. Un agent Opus passe sous Sonnet seulement quand son volume le demande.

## Exemple : le help desk d'un restaurant

Le skill de la factory « répondre au support » fait trente pages : il explique comment lire une commande, chercher un remboursement, écrire au client. Dans le conteneur Help desk, il devient une dizaine de petits skills, un par cas : « commande en retard », « plat manquant », « demande de remboursement ». Chacun dit « SI la commande a plus de trente minutes de retard ALORS propose un geste commercial ». L'agent final sous Sonnet n'en lit qu'un, celui de l'intention reconnue.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Deux sortes de skills | Un seul skill, lu par les deux mondes | Un skill pour Opus est trop long et trop ouvert pour Sonnet ; un skill pour Sonnet est trop étroit pour l'inconnu. Le coût : deux textes à tenir pour un même savoir. |
| La sorte se lit dans la forme du dossier : un fichier d'intentions et aucun code font un skill du container | Un champ « sorte » dans l'en-tête du skill | La forme ne ment pas : un champ peut dire « container » sur un skill plein de scripts. Le coût : un check doit lire chaque dossier (leçon 6). |
| Sous Sonnet d'abord les nœuds qui portent le volume | Tout le conteneur sous Sonnet, méta-agents compris | Le volume fait le coût ; un méta-agent qui tourne une fois par semaine coûte peu sous Opus et juge mieux. Le coût : quelques agents Opus restent dans les conteneurs, et il faut suivre leur volume. |
| Un seul espace de skills par organisation, rangé par sorte | Des espaces rangés par date d'installation, comme PXP en a trois aujourd'hui | Un agent cherche à un seul endroit, et un check tient le rangement. Le coût : un déménagement des skills déjà installés. |

## Exercice

Un client a un skill « préparer une Shipment Request » de vingt pages, avec deux scripts Python. Il veut que son conteneur Delivery le fasse cent fois par jour. Dis ce que devient chaque partie du skill dans le conteneur, et sous quel modèle tourne l'agent final.

## À retenir

- Les skills de la factory sont pour Opus ; ceux du container, pour Sonnet, déclenchés par une séquence.
- Une sorte ne remplace pas l'autre : un skill du container éclate un skill Opus en petits skills d'un seul cas.
- Un agent Opus dans un conteneur n'est pas un piège : ses méta-agents tournent sous Opus. On automatise d'abord le volume.

Source : la doctrine de TPB, § 22 ; [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Deux sortes de skills ».
