# Ce qui n'est pas un domaine : le tri et la plateforme ; et la Création, un seul conteneur

**Ce que tu sauras faire.** Reconnaître le tri et la plateforme, qui sont partout dans le produit sans être un domaine. Dire si un BC appartient à un domaine ou à la plateforme. Expliquer pourquoi la Création a un seul conteneur, et quel autre choix était possible.

**Pourquoi chez un client.** Un client demande souvent « un agent pour mes e-mails » ou « un agent pour les droits d'accès ». Ce ne sont pas des domaines : le tri lit déjà ses e-mails, et la plateforme tient déjà ses droits. Le FDE qui le sait n'installe pas un conteneur de trop, et il ne vend pas au client ce que la plateforme lui donne déjà.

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

## La Création : un seul conteneur

Le domaine Création (aujourd'hui nommé « Studio ») génère les contenus : présentations, documents, textes, vidéos, posts. Deux voies étaient possibles. Matthieu les a posées ainsi :

> « la segmentation des marchés selon les agences m'amene a penser que plusieurs contenairs peuvent etre utile. Mais c'est pas une ADR figée. Il est possible qu'on decide au cintraire que le format on l'abstrait […] un reel une video youtube un commentaire reddit au final c'est un message. Vu comme ca c'est possible qu'on fasse qu'un contenair. »

- **Plusieurs conteneurs**, un par segment de marché, comme les agences (vidéo, présentation, copywriting).
- **Un seul conteneur**, si une création devient un message de tpb-messaging, quel que soit son format.

La cible a pris la seconde voie : tpb-messaging porte tout format comme un message. La Création garde donc **un seul conteneur agentique** par organisation, l'instance du moteur studio. Les particularités de chaque plateforme (une vidéo courte, un post, une présentation) deviennent des skills de ce conteneur.

## Exemple : un salon professionnel

Un client prépare un salon. Il lui faut une présentation aux couleurs de la marque, un post pour annoncer sa présence et une courte vidéo du stand. Le tri remet les trois demandes au même conteneur studio. Ce conteneur charge un skill différent pour chaque format, et il publie le post et la vidéo comme des messages de tpb-messaging. Les droits de publication du compte du client viennent de la plateforme (tpb-bastion), pas du conteneur.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le tri est un moteur à part, pas un domaine | Chaque conteneur lit sa propre boîte mail | Une seule porte lit chaque message une fois et le remet au bon conteneur ; elle voit aussi les domaines que le client n'a pas encore. Le coût : une étape de plus avant chaque réponse, et un tri qui doit être juste. |
| Une plateforme commune à tous les conteneurs | Chaque conteneur porte ses droits, ses secrets et ses files | Les droits, les secrets et les erreurs se tiennent à un seul endroit, pour tous. Le coût : chaque conteneur dépend de la plateforme, et une panne de la plateforme les touche tous. |
| La Création en un seul conteneur | Un conteneur par format, comme les agences | Un format est un skill, pas un métier à part, parce que tpb-messaging porte tout format comme un message. Le coût : un conteneur qui charge beaucoup de skills, et qui doit bien choisir le skill de chaque demande. |

## Exercice

Un client te demande « un agent qui gère les accès de mes salariés à nos outils ». Dis si c'est un domaine, la plateforme ou les deux. Nomme le conteneur ou le BC qui porte chaque partie de la demande.

## À retenir

- Le tri est la porte de tous les domaines, pas un domaine.
- La plateforme sert tous les conteneurs agentiques : bastion, genai-agents, scheduler, kms, messaging, telemetry, approval, sdk.
- La Création a un seul conteneur agentique par organisation, parce que tpb-messaging porte tout format comme un message ; chaque format devient un skill.

Sources : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), parties 2, 4 et 5 ; [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Les domaines où le tri remet un message ».
