# Qui décide quoi : le client, son superviseur, Matthieu

Un produit vendu à plusieurs clients a besoin de frontières claires. Qui peut changer quoi ? Le tableau ci-dessous est la recommandation de l'étude du lancement. Matthieu ne l'a pas contestée (6 décembre 2026).

## Les couches et leurs propriétaires

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur d'un conteneur et ses versions | TPB | Rien : il reçoit les versions |
| La roadmap du produit | TPB, et Matthieu seul pour son contenu | Demander une capacité, suivre sa demande |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur |
| Les skills de son organisation | Le client | Écrire, épingler, retirer ses skills |
| La phase de chaque instance | Matthieu aujourd'hui, le client demain, sur la preuve | Demander la montée |
| Ses connexions | Le client, par le bastion | Consentir, retirer |

Un **moteur** est le modèle d'un conteneur, publié par TPB en versions. Une **instance** est ce moteur installé pour une organisation, avec ses réglages. Tu verras ces mots en détail dans la partie 5.

## La demande d'un client ne décide pas du produit

Un client demande souvent une capacité que le produit n'a pas. Ce n'est pas au FDE de la coder chez lui. La demande va à la roadmap de TPB, par le conteneur Product de TPB.

Cet agent avance la demande sans Matthieu seulement si quatre conditions tiennent ensemble (recommandation R3 de l'étude) :
1. l'élément est déjà dans la roadmap ;
2. son design porte la validation de Matthieu ;
3. son coût estimé tient dans l'enveloppe ;
4. l'usine n'est pas gelée.

Sinon, il écrit une carte produit à Matthieu. Le client entend alors : « J'ai transmis ta demande à l'équipe produit. »

## La phase

Chaque instance a une **phase** : en ombre (elle travaille et n'envoie rien), en brouillon (un humain valide chaque envoi), puis en envoi. Une instance naît en ombre. Monter une phase est un geste humain, sur une preuve.

## À retenir

- TPB possède le moteur et la roadmap ; le client possède sa configuration, ses skills et ses connexions.
- Une demande de capacité va à la roadmap, jamais à un développement chez le client.
- Monter une phase est le geste d'un humain, sur la preuve.

Source : l'étude « Comment je lance mon produit », parties « Ce que nous vendons » et « La roadmap et son agent » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md)).
