# Ce qui n'est pas un domaine : le tri et la plateforme ; et la Création, tranchée le 7 décembre

Deux choses apparaissent partout dans le produit sans être un domaine : le tri et la plateforme. Un FDE doit savoir les reconnaître. La Création, elle, est un domaine transverse, tranché le 7 décembre.

## Le tri : la porte d'entrée

Chaque message d'un client entre d'abord dans le **tri** (le moteur mailbox-message-routing). Le tri lit le message, reconnaît son domaine et le remet au conteneur agentique de ce domaine, dans l'organisation du message. Si l'organisation n'a pas ce conteneur, il répond par une proposition (l'upsell de la partie 1, leçon 5).

Le tri est une instance du moteur mailbox-message-routing ; il n'est pas un domaine. C'est la porte de tous les domaines. La partie 4 suit un message de cette porte jusqu'à sa réponse.

## La plateforme : ce que tous les conteneurs agentiques utilisent

Certains BC ne sont à aucun domaine, parce que tous s'en servent :

- tpb-bastion : l'identité, les droits, le coffre des secrets, les connexions ;
- tpb-genai-agents : les moteurs, leurs versions et leurs instances ;
- tpb-scheduler : les campagnes, les séquences, les exécutions ;
- tpb-kms : les skills, la mémoire, la connaissance ;
- tpb-messaging : les messages entrants et sortants ;
- tpb-telemetry : les erreurs ;
- tpb-approval : la décision d'une personne ;
- tpb-sdk et tpb-cli : le seul chemin vers un BC.

Quand tu cherches « qui utilise quoi », commence par cette liste. Un BC qui n'y est pas appartient à un domaine.

## La Création : un seul conteneur, tranché le 7 décembre

Le domaine Création (aujourd'hui nommé « Studio ») génère les contenus : présentations, documents, textes, vidéos, posts. Le 6 décembre, Matthieu hésitait :

> « la segmentation des marchés selon les agences m'amene a penser que plusieurs contenairs peuvent etre utile. Mais c'est pas une ADR figée. Il est possible qu'on decide au cintraire que le format on l'abstrait […] un reel une video youtube un commentaire reddit au final c'est un message. Vu comme ca c'est possible qu'on fasse qu'un contenair. »

Il y avait deux voies : plusieurs conteneurs, un par segment de marché comme les agences (vidéo, présentation, copywriting) ; ou un seul conteneur, si une création devient un « message » de tpb-messaging, quel que soit son format.

Le 7 décembre à 01:53 UTC, Matthieu a tranché (F2) : tpb-messaging porte tout format comme un message. La Création garde donc **un seul conteneur agentique** par organisation, l'instance du moteur studio. Les particularités de chaque plateforme deviennent des skills de ce conteneur. Source : [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Les domaines où le tri remet un message ».

## À retenir

- Le tri est la porte de tous les domaines, pas un domaine.
- La plateforme sert tous les conteneurs agentiques : bastion, genai-agents, scheduler, kms, messaging, telemetry, approval, sdk.
- La Création a un seul conteneur agentique par organisation (F2, tranché le 7 décembre), parce que tpb-messaging porte tout format comme un message.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), parties 2, 4 et 5.
