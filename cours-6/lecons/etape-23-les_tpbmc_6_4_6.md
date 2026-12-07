# La sécurité du flux : qui est l'appelant

Un conteneur agentique agit dans les outils d'un client : il lit ses boîtes, écrit dans son CRM, prépare ses paiements. Une question décide de tout : **pour qui agit-il ?**

## L'appelant

Chaque appel à un BC nomme son **appelant** : une identité au bastion, avec ses droits. Une instance a une identité de service. Une exécution peut aussi agir **pour une personne** : le runtime sait déjà le faire, et le ticket d'instance du bastion est en production.

## L'expéditeur devient la personne

Je recommande (décision S5 de l'étude du lancement) que l'expéditeur vérifié d'un message devienne la personne pour qui l'exécution agit. Cela se fait à l'étape du tri, qui reconnaît déjà l'auteur, et nulle part ailleurs.

Un seul nœud tient donc l'identité. Les étapes suivantes lisent ce qu'il a écrit, et ne le revérifient pas (doctrine § 21).

## L'isolation entre organisations

Je recommande (décision S1) un environnement d'exécution par organisation, sur un nœud Linux, sans accès à l'agentic factory, avant le premier client externe. Il ferme la fuite d'une organisation vers une autre, pour un coût bien plus bas qu'une machine par personne.

## Ce que voit le client

Je recommande (décision S2) que le client voie l'audit du bastion sur son organisation : chaque geste de TPB chez lui y est écrit.

## Les consentements

Un conteneur agentique n'utilise une connexion que si son titulaire y a consenti. Une connexion qui manque n'est pas une erreur : c'est une demande de consentement à la personne qui la possède (partie 3, leçon 5).

## À retenir

- Chaque appel nomme son appelant, et l'appelant a ses droits au bastion.
- L'identité se décide à un seul nœud : le tri.
- Chaque organisation tourne isolée, sans accès à l'usine.
- S1, S2 et S5 sont des recommandations : Matthieu a fermé leur carte le 6 décembre, et elles entrent dans les plans d'exécution (partie 9).

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La sécurité », décisions S1 à S5.
