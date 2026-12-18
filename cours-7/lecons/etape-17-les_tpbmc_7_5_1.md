# L'instance : son propriétaire, sa version, ses consentements, son identité

**Ce que tu sauras faire.** Lire la fiche d'une instance et dire à qui elle appartient, quelle version elle suit, ce que son propriétaire a consenti, sous quelle identité elle agit, et avec quelles connexions. Dire ce que l'auteur du moteur peut voir ou faire sur cette instance, et qui le décide.

**Pourquoi chez un client.** Une instance, c'est le conteneur du client. Il en est propriétaire. Il décide ce que TPB, auteur du moteur, peut y lire ou y faire. Un client qui comprend cela fait confiance : il sait que ses données restent chez lui et que chaque accès est un choix qu'il a fait. Un FDE qui ne sait pas l'expliquer laisse croire que TPB voit tout.

## L'instance : `INSTANCE`

Une instance est un moteur installé pour un propriétaire. Ses champs principaux :

| Champ | Sens |
|---|---|
| `instanceId` | l'identifiant global de l'instance |
| `organizationId` | l'organisation où elle vit |
| `instanceKey` | sa clé lisible, unique dans l'organisation : `<organisation>-<domaine>` |
| `owner` | son propriétaire : l'organisation, ou une personne de cette organisation. Il ne change jamais |
| `engineId`, `engineVersion` | le moteur et la version qu'elle suit ; la version change par une adoption |
| `revision` | la révision lue ; une écriture qui ne la cite pas est refusée |

Le propriétaire qui ne change jamais est une règle forte. Une instance d'une personne (un assistant personnel) ne devient pas l'instance de son organisation. Si le besoin change, on installe une autre instance : les traces, les consentements et les retours de la première restent à leur propriétaire.

## Ce que l'instance porte autour d'elle

**Ses consentements** (`INSTANCE_CONSENTS`, `SKILL_CONSENT`). Avant qu'un skill tourne, le propriétaire consent à ce qu'il fait. Une version neuve qui ajoute un skill peut demander un nouveau consentement : tant qu'il manque, ce skill ne tourne pas. Le dream d'une instance, qui relit ses cas, demande aussi un consentement.

**Son identité de service** (`SERVICE_IDENTITY`). L'instance agit sous sa propre identité au bastion. Une action peut agir sous cette identité, ou sous celle de la personne qui l'appelle (`ActsAs` : `service_identity` ou `calling_user`). L'identité de service rend chaque geste du conteneur attribuable : on sait que c'est le conteneur qui a créé un avoir, pas une personne.

**Ses connexions prêtées** (`CONNECTION_GRANT`). Le conteneur n'a pas de connexion à lui. Il emprunte une connexion de l'organisation (la boutique, la banque, la messagerie), avec un droit borné. Le prêt est écrit, et se retire.

**Ses limites** (`CONTAINER_POLICY`). Les limites que le moteur propose, remplies par les réglages, sont écrites au bastion comme politiques de l'instance. Exemple : « aucun remboursement au-delà de 200 € ». Le bastion les applique à chaque action, quel que soit le texte du skill.

**Sa vie** (`STORE_LIFE`). L'instance naît en `dry-run`, puis monte de phase quand ses preuves le permettent. Sa vie garde ses phases et leurs dates.

## Ce que l'auteur du moteur peut faire : `authorAccess`

L'auteur du moteur (TPB) n'a pas, par défaut, accès à l'instance d'un client. Le propriétaire règle cet accès, seul, par un champ à trois valeurs :

| Valeur | Ce que l'auteur peut faire |
|---|---|
| `none` | rien : il ne voit pas l'instance |
| `read` | lire l'instance, ses traces et ses retours, pour améliorer le moteur |
| `operate` | la faire tourner : régler, relancer, adopter une version pour le client |

Ce réglage est la frontière entre le moteur et l'instance. L'architecte de l'entreprise le règle pour son organisation. Le grand architecte, côté TPB, ne le change pas : il le demande.

À l'inverse, ce que le client voit du moteur est réglé par l'ouverture du moteur (`engineDisclosure`) : par défaut, ce que le moteur déclare dans `defaultDisclosure` (ses skills, ses agents, ses séquences…). Le client voit son instance entière ; il ne voit du moteur que ce qu'on lui ouvre.

## Un exemple réel

Pendant le retrait des mots d'avant, la production comptait 122 instances dans 5 organisations. Toutes appartenaient à des organisations clientes ou à TPB lui-même. La migration qui a retiré les surfaces `supervisor` a tourné dans la base du service, sur l'ordre de TPB, avec un accès réglé : c'est l'auteur qui a changé ses propres contrats, et la donnée a suivi. Aucune instance n'a changé de propriétaire, de version ni de consentement à cause du retrait.

## L'alternative, et son coût

On pourrait donner à TPB un accès complet et permanent à toutes les instances, pour aller plus vite. Le support serait plus simple. Mais la confiance du client tomberait, et le premier incident de sécurité toucherait toutes les organisations à la fois. Un accès réglé par le propriétaire coûte une demande quand TPB a besoin de lire. Il rapporte une frontière que le client contrôle.

## Exercice

Un client installe le moteur de comptabilité. Il veut que TPB puisse lire ses traces pour améliorer le moteur, mais pas relancer ses campagnes.

1. Quelle valeur d'accès de l'auteur règle-t-il, et qui la règle ?
2. Le conteneur doit lire la banque du client : quel objet le permet, et sous quelle identité le conteneur lit-il ?
3. La version neuve du moteur ajoute un skill de rapprochement : que faut-il avant qu'il tourne chez ce client ?
