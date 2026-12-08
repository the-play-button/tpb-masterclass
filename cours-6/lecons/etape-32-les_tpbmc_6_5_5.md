# Exercice : lire l'ERD du conteneur

**Ce que tu sauras faire.** Placer une demande réelle dans le bon BC et le bon agrégat : la version, l'instance, la campagne, l'exécution ou le run.

**Pourquoi chez un client.** Chaque demande d'un client finit par un changement dans un de ces objets. Le bon objet donne un changement qui dure ; le mauvais donne un changement écrasé à la prochaine adoption, ou une deuxième vérité. Cet exercice entraîne ce tri.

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
4. **Des exécutions**, comptées à la lecture. Ce compte n'est plus stocké dans la séquence : il se déduit.
5. **Dans le run** du ticket, dans tpb-genai-agents : sa trace dit les skills activés, les verdicts des guardrails et les actions appelées.
6. **`dry-run`** : la plus basse des phases s'applique, et l'ombre plafonne l'instance en `dry-run`. Rien ne part.
7. **Non.** Le produit appartient au commerce, pas à l'orchestration (le test « le voisin qui offre une surface ne possède pas le concept »). La séquence lit le produit chez le commerce, par son API, quand elle en a besoin.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un réglage passe par l'instance ; une capacité, par une version | Le client ajoute lui-même une capacité dans son instance | La capacité est testée une fois par TPB, puis sert tous les clients. Le coût : le client attend la roadmap. |
| La séquence lit un concept voisin par son API | La séquence copie le concept dans ses champs | Une seule vérité par concept. Le coût : un appel au voisin, au nœud qui en a besoin. |

## À retenir

- Avant d'écrire une donnée, nomme le BC et l'agrégat qui la possèdent.
- Une capacité nouvelle passe par une version du moteur ; un réglage passe par l'instance.

Source : [l'étude de l'ERD du conteneur](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/1-erd-du-conteneur-agentique.md), partie 8 « La repasse DDD ».
