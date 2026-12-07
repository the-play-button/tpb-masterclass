# Deux sortes de skills : pour Opus, pour Sonnet

Un skill est un dossier d'instructions (un `SKILL.md`, souvent avec des scripts ou des actions) qu'un agent lit pour faire un travail. Les deux mondes n'utilisent pas les mêmes.

## La règle de Matthieu

Matthieu, le 6 décembre 2026 :

> « nos skills, d'une façon générale, sont des skills un peu opus pour Opus, alors que dans les containers, c'est plutôt des skills pour sonner. Donc t'es plus fin, plus travaillé, et en général plutôt déclenché par des workflows. »

> « Cette distinction-là, personne ne l'a jamais faite. »

Cette règle est dans la doctrine de TPB depuis le 6 décembre. Une sorte de skill ne s'utilise pas à la place de l'autre.

## Les deux sortes

| | Un skill de l'agentic factory | Un skill de l'agentic container |
|---|---|---|
| Qui le lit | Un agent polymorphique sous Opus, qui décide quoi lire et quoi lancer | L'agent final d'un conteneur, sous Sonnet, dans une séquence, sur un cas déjà lu |
| Ce qui le déclenche | L'agent lui-même | L'intention reconnue du cas |
| Sa forme | Long, avec des scripts et des références | Court, en « SI … ALORS … », avec ses intentions |
| Son coût par ticket | Environ 18 $ en médiane | Environ 0,14 $ |

Matthieu, le 6 décembre 2026, sur le help desk de KOMDAB : « Les procédures côté skill Gordias, c'est plutôt des `if`, `then`, `else`, `when`, etc. » ; « dans le container, il faut des skills de procédure, vraiment. »

## Les pièges que tu verras chez un client

- **Un agent Opus logé dans un conteneur.** C'est déjà le cas : le mainteneur du tri, quatre agents de Lead sales et trois d'Accounting tournent sous Opus avec des skills de la factory. Je recommande de les garder, de les nommer comme des voies de la factory, et de les compter à son coût (décision K4).
- **Un skill copié d'une sorte à l'autre.** Un skill ne se copie pas. Il se découpe (leçon 4).
- **Des espaces de skills rangés par date.** PXP a trois espaces de skills, rangés selon la date d'installation, pas selon leur sorte. Je recommande un seul espace par organisation, rangé par sorte et tenu par un check (décision K6).

## Comment reconnaître la sorte d'un skill

Je recommande de la lire dans sa forme (décision K2) : un skill qui porte un fichier d'intentions est un skill du container. Son en-tête garde seulement son nom et sa description.

## À retenir

- Les skills de la factory sont pour Opus ; ceux du container, pour Sonnet, déclenchés par une séquence.
- Une sorte ne remplace pas l'autre.
- Matthieu a décidé le 7 décembre qu'un skill du container éclate un skill Opus en petits skills Sonnet (partie 9). K1 à K6 restent des recommandations.

Source : la doctrine de TPB, § 22 ; [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie « Deux sortes de skills ».
