# Les frontières : ce que tpb-genai-agents possède, et ce qu'il lit chez les autres

Un bon ERD dit aussi ce qu'il ne possède pas. La repasse a appliqué quatre tests du DDD. Chacun a une conséquence concrète.

## Les BC et ce qu'ils possèdent

| BC | Ce qu'il possède |
|---|---|
| tpb-genai-agents (les moteurs et les instances) | Le moteur, sa version, l'instance, le jeu de règles, le run, le feedback et l'amélioration |
| tpb-scheduler (l'orchestration) | La campagne, la version de séquence, l'exécution |
| Le KMS | Les skills, la mémoire, la connaissance de chaque organisation |
| COGS | Le canal : un agent polymorphique de l'agentic factory |

## Les quatre tests

1. **La persistance ne décide pas du domaine.** Qu'une donnée soit stockée dans une table ne dit pas à qui elle appartient.
2. **Le voisin qui offre une surface ne possède pas le concept.** Exemple corrigé : une séquence portait un id de produit du commerce et des profils d'expéditeur de la messagerie. Ces mots n'ont rien à faire dans l'orchestration ; la migration 132 les a retirés.
3. **L'imbrication d'une exécution n'est pas une hiérarchie d'agrégats.** Un skill de plateforme sert tous les conteneurs agentiques : il vit au KMS, dans aucune instance.
4. **Aucun état dérivé n'est persisté.** Exemple corrigé : une séquence gardait le nombre de ses exécutions actives et son pourcentage d'avancement. Ces comptes se déduisent des exécutions ; les migrations 115 et 132 les ont retirés, et ils se calculent à la lecture.

## Ce qui reste à corriger

- **V2** : une séquence garde encore un statut (« en cours », « terminée ») qui décrit ses exécutions, pas son graphe. Le plan mesure ses lecteurs, puis retire la colonne.
- **V4** : la forme d'un agent existe en deux copies sans contrat commun. Le profil d'agent devient un contrat publié.
- **V5** : une séquence verrouillée ne doit changer que par une adoption. Le plan vérifie que la règle est tenue, et l'ajoute si elle manque.

## Pourquoi un FDE doit le savoir

Chez un client, tu verras des demandes du type « ajoute ce champ à la séquence ». Avant de l'écrire, pose la question : à quel BC appartient ce concept ? Une donnée mal placée crée deux vérités, et elles divergent.

## À retenir

- Chaque BC possède ses agrégats ; les autres les lisent par leur API ou leurs événements.
- Un concept appartient à son domaine, pas à la table qui le stocke.
- Un compte qui se déduit ne se stocke pas.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », sections 2 et 4.
