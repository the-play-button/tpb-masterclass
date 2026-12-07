# Ce qui n'est pas un domaine : le tri, la plateforme, et la Création encore ouverte

Trois choses apparaissent partout dans le produit sans être un domaine du funnel. Un FDE doit savoir les reconnaître.

## Le tri : la porte d'entrée

Chaque message d'un client entre d'abord dans le **tri** (le moteur mailbox-message-routing). Le tri lit le message, reconnaît son domaine et le remet au conteneur qui le tient. Si aucun conteneur ne le tient, il répond par une proposition (l'upsell de la partie 1, leçon 5).

Le tri n'est donc pas un domaine. C'est la porte de tous les domaines. La partie 4 suit un message de cette porte jusqu'à sa réponse.

## La plateforme : ce que tous les conteneurs utilisent

Certains BC ne sont à aucun domaine, parce que tous s'en servent :

- tpb-bastion : l'identité, les droits, le coffre des secrets, les connexions ;
- tpb-genai-agents : le conteneur lui-même ;
- tpb-scheduler : les campagnes, les séquences, les exécutions ;
- tpb-kms : les skills, la mémoire, la connaissance ;
- tpb-messaging : les messages entrants et sortants ;
- tpb-telemetry : les erreurs ;
- tpb-approval : la décision d'une personne ;
- tpb-sdk et tpb-cli : le seul chemin vers un BC.

Quand tu cherches « qui utilise quoi », commence par cette liste. Un BC qui n'y est pas appartient à un domaine.

## La Création : une question ouverte

Le domaine Création (aujourd'hui nommé « Studio ») génère les contenus : présentations, documents, textes, vidéos, posts. Matthieu ne l'a pas tranché :

> « la segmentation des marchés selon les agences m'amene a penser que plusieurs contenairs peuvent etre utile. Mais c'est pas une ADR figée. Il est possible qu'on decide au cintraire que le format on l'abstrait […] un reel une video youtube un commentaire reddit au final c'est un message. Vu comme ca c'est possible qu'on fasse qu'un contenair. »

Il y a donc deux voies :

- **plusieurs conteneurs**, un par segment de marché, comme les agences (vidéo, présentation, copywriting) ;
- **un seul conteneur**, si une création devient un « message » de tpb-messaging, quel que soit son format.

Le premier critère est simple : tpb-messaging saura-t-il porter un reel ou une vidéo comme un message ? C'est F2. Tant que ce n'est pas tranché, n'enseigne aucune des deux voies comme une décision.

## À retenir

- Le tri est la porte de tous les domaines, pas un domaine.
- La plateforme sert tous les conteneurs : bastion, genai-agents, scheduler, kms, messaging, telemetry, approval, sdk.
- La Création est une question ouverte (F2) : un conteneur ou plusieurs.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), parties 2, 4 et 5.
