# Exercice : lire l'ERD du conteneur

Pour chaque question, dis quel BC et quel agrégat sont concernés. Puis lis le corrigé.

## Les questions

1. Le client veut que l'agent final de son conteneur support réponde avec un ton plus formel. Où se fait ce changement ?
2. Le support doit savoir faire un remboursement partiel, qu'aucun moteur ne connaît. Qui le construit, et où arrive-t-il ?
3. Une campagne de relance ne doit toucher que 10 % des clients pendant une semaine. Où l'écrit-on ?
4. Une séquence affiche « 42 exécutions actives ». D'où vient ce nombre ?
5. Matthieu veut savoir quels skills ont servi pour un ticket précis. Où regarde-t-on ?
6. L'instance de PXP est en ombre (plafonnée en `dry-run`), sa campagne est en `draft`, et sa version permet `live`. Quelle phase s'applique ?
7. Un intégrateur propose d'ajouter l'id du produit Shopify dans la séquence. Que réponds-tu ?

## Le corrigé

1. **Dans l'instance ou dans l'espace de skills du client.** Le ton est un réglage de l'instance, ou un skill de son organisation au KMS, dans le contrat de réglages de la version. La définition de l'agent final, elle, ne change pas : elle est dans la version.
2. **TPB, dans une version nouvelle du moteur.** C'est un travail de l'agentic factory, par la roadmap (partie 3, leçon 5). L'instance du client reçoit la capacité en adoptant la version.
3. **Dans la campagne**, dans tpb-scheduler : sa population, son taux d'échantillon et sa fenêtre.
4. **Des exécutions**, comptées à la lecture. Ce compte n'est plus stocké dans la séquence (migrations 115 et 132).
5. **Dans le run** du ticket, dans tpb-genai-agents : sa trace dit les skills activés, les verdicts des guardrails et les actions appelées.
6. **`dry-run`** : la plus basse des phases s'applique, et l'ombre plafonne l'instance en `dry-run`. Rien ne part.
7. **Non.** Le produit appartient au commerce, pas à l'orchestration (le test « le voisin qui offre une surface ne possède pas le concept »). La séquence lit le produit chez le commerce, par son API, quand elle en a besoin.

## À retenir

- Avant d'écrire une donnée, nomme le BC et l'agrégat qui la possèdent.
- Une capacité nouvelle passe par une version du moteur ; un réglage passe par l'instance.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD ».
