# Les quatre couches de l'ERD et leurs racines

**Ce que tu sauras faire.** Placer chaque objet du conteneur dans sa couche : le moteur, le catalogue, la configuration d'une organisation, l'instance et ses cas. Dire qui écrit chaque racine et qui la lit.

**Pourquoi chez un client.** Un client demande où vit sa donnée, et ce que TPB peut changer chez lui. L'ERD répond : le moteur est à TPB, l'instance et sa configuration sont au client, les traces de ses cas restent chez lui.

## Les couches

| Couche | Ce qu'elle porte | Les racines |
|---|---|---|
| Le moteur | Ce que TPB construit une fois, en versions figées | `AgenticContainerEngine`, ses versions (`EngineVersion`) et leur politique (phase la plus haute, disponibilité) |
| Le catalogue | Ce que la plateforme fournit à tous | les intentions, les modèles de skills et de guidances, les recettes de règles, les limites |
| La configuration | Ce que l'organisation règle | ses réglages (jugés contre le contrat de la version suivie), ses skills, ses règles, sa connaissance |
| L'instance | Un moteur exploité pour un propriétaire, et ses cas | `AgenticContainerInstance`, ses consentements, ses surfaces de rôle, ses runs, ses traces, ses retours, ses améliorations |

## Les liens qui comptent

- Une **instance suit une version** d'un moteur ; elle change de version par une **adoption**, qui peut porter des réglages renommés.
- Une instance **atteint un rôle par une surface** : l'approver seul.
- Une **trace de cas** cite l'exécution qui l'a servie ; une trace `handover` reçoit le traitement de la factory miroir.
- Un **retour** porte sur un sujet d'une trace, par son producteur : le client, l'approver, la comparaison d'un brouillon, le juge ou l'agent.

La référence complète, entité par entité, champ par champ et lien par lien, est dans le hub du conteneur : `the-play-button-agentic-container`, fichier `references/l-erd-du-conteneur-entite-par-entite.md`.

## Exercice

Un client veut savoir si TPB peut lire les traces de ses cas. Réponds avec les couches de l'ERD et l'accès de l'auteur à son instance.
