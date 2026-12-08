# Exercice : lire le coût d'un ticket

**Ce que tu sauras faire.** Calculer une marge, un coût maximal, un prix de refacturation et le coût d'une fuite, avec les chiffres de cette partie.

**Pourquoi chez un client.** Tu feras ces calculs devant le client, pour défendre un prix ou pour expliquer une facture. Une erreur de calcul devant lui coûte plus cher que la fuite elle-même. Cet exercice les rend automatiques.

Fais chaque calcul, puis lis le corrigé. Les prix sont au prix public des modèles.

## Les questions

1. Un ticket de support coûte 0,14 $ dans le container. Le client paie 0,90 $ par interaction réglée. Quelle est la marge ?
2. Quel coût maximal tient la marge visée de 85 % au même prix ?
3. Un ticket de la factory coûte 18 $. À combien le refacturer pour tenir environ 50 % de marge ?
4. Le SUPERVISOR classe 172 messages « bruit » dans la semaine, à environ 2 $ la décision. Combien coûte ce tri, et combien coûterait-il avec des règles du tri ?
5. Un ticket de la factory a subi deux compactions de contexte. Combien ont-elles coûté ?
6. WGE a 16 instances, avec un dream hebdomadaire. Quatre ont des cas fermés chaque semaine ; une passe coûte environ 2,19 $, comme la passe réelle mesurée (partie 6, leçon 2). Les douze autres n'ont aucun cas nouveau. Combien coûtent leurs dreams par mois, au plus ?

## Le corrigé

1. **Environ 84 %.** (0,90 − 0,14) ÷ 0,90 = 0,844.
2. **0,135 $.** 0,90 × (1 − 0,85) = 0,135.
3. **Environ 36 $.** Avec 50 % de marge, le prix est le double du coût.
4. **Environ 344 $ par semaine**, contre 0 $ quand une règle range le message. C'est pourquoi chaque décision du SUPERVISOR doit revenir au tri sous forme de règle (partie 6).
5. **Environ 24 $** : 12,06 $ par compaction. Un ticket court, dans un contexte court, n'en a pas.
6. **Environ 44 $ par mois, au plus.** 4 × 2,19 $ × 5 semaines = 43,80 $. Les douze instances sans cas nouveau ne lancent aucun agent : leur dream coûte 0 $. Le plafond de 5 $ par passe borne le pire cas à 4 × 5 $ × 5 = 100 $.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Un dream hebdomadaire par défaut | Un dream quotidien pour toutes les instances | La semaine suffit pour voir ce qui se répète, pour 5 fois moins cher. Le coût : une erreur répétée dure jusqu'à une semaine. |
| Une règle du tri pour chaque décision « bruit » répétée | Le SUPERVISOR classe le bruit à chaque fois | Une règle coûte zéro par message. Le coût : une règle à écrire et à tenir. |

## Ce que l'exercice doit t'apprendre

- La marge du container se gagne par centimes : chaque nœud déterministe compte.
- La factory coûte cher ; elle se justifie pour l'inconnu, et elle se refacture.
- Un geste répété dans la factory coûte à chaque fois, jusqu'à ce qu'une séquence d'un conteneur agentique le reprenne.

Source : [l'étude « Le coût d'un ticket »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md) ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La boucle de feedback et le dream ».
