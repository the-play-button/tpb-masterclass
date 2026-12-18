# Les quatre couches de l'ERD, et qui écrit chacune

**Ce que tu sauras faire.** Placer chacune des 67 entités de l'ERD du conteneur dans sa couche : le moteur, le catalogue de la plateforme, la configuration d'une organisation, l'instance et ses cas. Dire pour chaque couche qui l'écrit, qui la lit, et où elle est stockée. Savoir où trouver l'explication d'un champ précis.

**Pourquoi chez un client.** Un client demande trois choses : où vit sa donnée, ce que TPB peut changer chez lui, et ce qu'il peut changer lui-même. L'ERD répond aux trois. Le moteur est à TPB et ne change que par une version neuve. Le catalogue est commun. La configuration et l'instance sont au client. Les traces de ses cas restent dans son organisation. Le FDE qui sait lire l'ERD répond sans hésiter, et sans promettre ce que l'ERD interdit.

<!-- schéma : les-quatre-couches-de-l-erd | Les quatre couches de l'ERD du conteneur : le moteur (moteur, version figée, politique, manifeste, contrat des réglages), le catalogue de la plateforme (intentions, recettes de règles, limites, comptes de runtime), la configuration d'une organisation (réglages, skills, liens d'intention, actions, règles, guidances, connaissance), l'instance et ses cas (instance, consentements, surface de rôle de l'approver, trace de cas et son traitement, retours, améliorations) -->

## D'où vient l'ERD

L'ERD du conteneur n'est pas un dessin fait à la main. Il est généré par la commande `pnpm erd` du dossier `agents-v2` de tpb-agentic-framework. Le générateur lit les contrats Zod de tpb-genai-agents (les formes exactes des objets) et les migrations de sa base (les tables et leurs colonnes). Il écrit `agents-v2/structure/ERD.md` : 67 entités, 86 liens, chaque champ avec son type.

Ce point compte. Un ERD dessiné à la main dérive : le code change, le dessin reste. Un ERD généré dit ce que le code accepte vraiment. Quand le retrait des mots d'avant a fermé la liste des rôles sur `approver`, l'ERD généré a changé tout seul, à la régénération suivante.

L'explication de chaque entité, champ par champ et lien par lien, en français, vit dans le hub du conteneur : `the-play-button-agentic-container`, fichier `references/l-erd-du-conteneur-entite-par-entite.md`. Elle est écrite par un script depuis l'ERD généré. Elle refuse de s'écrire si l'ERD a été généré sur des contrats d'avant.

## Couche 1 : le moteur

Ce que TPB construit une fois par domaine.

- `ENGINE` : le moteur, avec son organisation auteur, son statut, le groupe de ses opérateurs, ce qu'il ouvre par défaut aux instances et les organisations qui peuvent l'installer.
- `ENGINE_VERSION` : une version publiée, figée, avec son contenu entier.
- `ENGINE_VERSION_POLICY` : ce que TPB décide d'une version après sa publication (sa phase la plus haute, sa disponibilité).
- Les objets de la source : le manifeste (`TEMPLATE_MANIFEST`), ses agents, ses campagnes et leurs déclencheurs, ses séquences, ses skills, le contrat des réglages et ses valeurs par défaut, ses limites proposées.

Qui écrit : TPB, par la publication. Où : la base de tpb-genai-agents pour les versions, le KMS pour les sources.

## Couche 2 : le catalogue de la plateforme

Ce que la plateforme fournit à tous les conteneurs.

- `INTENT` : une intention du catalogue (`order::refund`), avec son domaine, sa définition et ses exemples.
- `PLATFORM_RECORD` : les recettes de règles, les limites, les langues, les applications du catalogue.
- Les modèles de skills, de guidances et d'articles.
- Les comptes de runtime (Claude, Codex) et leurs relevés d'usage.

Qui écrit : TPB. Qui lit : chaque instance, au moment de reconnaître un message ou de choisir un modèle.

## Couche 3 : la configuration d'une organisation

Ce que l'organisation règle pour son instance.

- `STORE_CONFIGURATION` : les réglages de l'instance (le périmètre, le ton, le handover, les canaux, la phase), jugés contre le contrat des réglages de la version suivie. Le nom vient de Gorgias, qui appelle « store » la boutique servie.
- `SKILL`, `INTENT_LINK` : les skills de l'organisation et ce qu'elle fait de chaque intention (`linked`, `not_linked`, `handover`).
- `ACTION`, `RULE`, `GUARDRAIL`, `FLOW` : ses actions (l'usage d'un outil), ses règles, ses garde-fous, ses flows sans modèle.
- `GUIDANCE`, `KNOWLEDGE_SOURCE` : ses consignes « quand, si, alors » et ses sources de connaissance.

Qui écrit : l'organisation, par son architecte ou sa factory miroir. Qui lit : le conteneur, à chaque cas.

## Couche 4 : l'instance et ses cas

Le moteur installé pour un propriétaire, et tout ce qu'il vit.

- `INSTANCE` : la version suivie, le propriétaire, la révision.
- `INSTANCE_CONSENTS`, `SKILL_CONSENT`, `CONNECTION_GRANT` : ce que le propriétaire a consenti, les connexions prêtées.
- `ROLE_SURFACE` : la surface de l'approver.
- `RUN` (la trace de cas), ses éléments, ses ressources, ses appels d'outils, ses verdicts de garde-fous.
- `FEEDBACK`, `CASE_DIAGNOSIS`, `IMPROVEMENT` : les retours, leurs diagnostics, les améliorations.

Qui écrit : le conteneur pour ses traces, la factory miroir pour ses traitements, les personnes pour leurs retours.

## L'alternative, et son coût

On pourrait tout mettre dans une seule table « agent » avec une grande colonne JSON. Le premier modèle faisait presque cela. C'est rapide à écrire. Mais on ne sait plus qui écrit quoi, on ne peut plus distinguer ce que TPB publie de ce que le client règle, et un changement du moteur écrase la configuration d'un client. Quatre couches coûtent plus de tables. Elles rendent chaque changement local et chaque droit lisible.

## Exercice

Place chaque objet dans sa couche, et dis qui l'écrit :

1. La phrase « quand un client demande un retour après 30 jours, propose un avoir ».
2. La phase la plus haute que peut atteindre la version 12 du moteur de support.
3. L'intention `subscription::cancel`.
4. Le traitement d'un handover par la factory miroir.
5. Le contrat qui dit qu'une instance de recouvrement a un réglage `approverLanguage`.
