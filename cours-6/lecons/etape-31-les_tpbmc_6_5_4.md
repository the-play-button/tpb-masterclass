# Les frontières : ce que tpb-genai-agents possède, et ce qu'il lit chez les autres

**Ce que tu sauras faire.** Dire ce que possède chaque BC du conteneur. Appliquer les quatre tests du DDD à une donnée. Refuser un champ qui n'appartient pas au BC qu'on te demande de modifier.

**Pourquoi chez un client.** Tu recevras des demandes comme « ajoute ce champ à la séquence ». Une donnée mal placée crée deux vérités, et elles divergent ; six mois plus tard, personne ne sait laquelle croire. Le FDE qui applique les quatre tests place chaque donnée dans le BC qui la possède.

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
2. **Le voisin qui offre une surface ne possède pas le concept.** Exemple corrigé : une séquence portait un id de produit du commerce et des profils d'expéditeur de la messagerie. Ces mots n'ont rien à faire dans l'orchestration ; une migration les a retirés.
3. **L'imbrication d'une exécution n'est pas une hiérarchie d'agrégats.** Un skill de plateforme sert tous les conteneurs agentiques : il vit au KMS, dans aucune instance.
4. **Aucun état dérivé n'est persisté.** Exemple corrigé : une séquence gardait le nombre de ses exécutions actives et son pourcentage d'avancement. Ces comptes se déduisent des exécutions ; deux migrations les ont retirés, et ils se calculent à la lecture.

## Ce qui reste à corriger

- **Le statut d'une séquence.** Une séquence garde encore un statut (« en cours », « terminée ») qui décrit ses exécutions, pas son graphe. Le plan mesure ses lecteurs, puis retire la colonne.
- **Le verrou d'une séquence.** Une séquence verrouillée ne doit changer que par une adoption. Le plan vérifie que la règle est tenue, et l'ajoute si elle manque.

Le profil d'agent, qui existait en deux copies sans contrat commun, est devenu un contrat publié (partie 3, leçon 7).

## Exemple : un champ demandé par un intégrateur

Un intégrateur veut ajouter à la séquence « le nom du commercial qui suit le client ». Tu appliques les tests. Le commercial appartient au CRM (test 2 : le voisin ne possède pas le concept). Le nombre de clients suivis par commercial se déduit (test 4). Ta réponse : la séquence lit le commercial dans le CRM, par son API, au nœud qui en a besoin. Rien n'est ajouté à l'orchestration.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Chaque concept vit dans le BC qui le possède | On le stocke là où il est le plus pratique de le lire | Une seule vérité par concept, qui ne diverge pas. Le coût : une lecture par API ou par événement chez le voisin. |
| Aucun état dérivé n'est persisté | On stocke les comptes pour lire plus vite | Un compte stocké se désynchronise à la première erreur. Le coût : un calcul à chaque lecture. |
| Un skill de plateforme vit au KMS | Une copie du skill dans chaque instance | Une correction du skill sert tous les conteneurs d'un coup. Le coût : chaque instance dépend du KMS. |

## Exercice

On te demande d'ajouter à l'instance « le chiffre d'affaires du client » pour que le conteneur Lead sales priorise ses relances. Applique les quatre tests, puis écris ce que tu fais à la place.

## À retenir

- Chaque BC possède ses agrégats ; les autres les lisent par leur API ou leurs événements.
- Un concept appartient à son domaine, pas à la table qui le stocke.
- Un compte qui se déduit ne se stocke pas.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD », sections 2 et 4.
