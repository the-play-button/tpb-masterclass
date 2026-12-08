# Exercice : lire le coût d'un ticket

Fais chaque calcul, puis lis le corrigé. Les prix sont au prix public des modèles.

## Les questions

1. Un ticket de support coûte 0,14 $ dans le container. Le client paie 0,90 $ par interaction réglée. Quelle est la marge ?
2. Quel coût maximal tient la marge visée de 85 % au même prix ?
3. Un ticket de la factory coûte 18 $. À combien le refacturer pour tenir environ 50 % de marge ?
4. Le SUPERVISOR classe 172 messages « bruit » dans la semaine, à environ 2 $ la décision. Combien coûte ce tri, et combien coûterait-il avec des règles du tri ?
5. Un ticket de la factory a subi deux compactions de contexte. Combien ont-elles coûté ?
6. WGE a 16 instances. Leurs dreams coûtent chacun entre 0,10 $ et 0,50 $ la passe, une fois par semaine. Le total mensuel dépasse-t-il 60 $ ?

## Le corrigé

1. **Environ 84 %.** (0,90 − 0,14) ÷ 0,90 = 0,844.
2. **0,135 $.** 0,90 × (1 − 0,85) = 0,135.
3. **Environ 36 $.** Avec 50 % de marge, le prix est le double du coût.
4. **Environ 344 $ par semaine**, contre 0 $ quand une règle range le message. C'est pourquoi chaque décision du SUPERVISOR doit revenir au tri sous forme de règle (partie 6).
5. **Environ 24 $** : 12,06 $ par compaction. Un ticket court, dans un contexte court, n'en a pas.
6. **Non.** Au plus 16 × 0,50 $ × 5 semaines = 40 $ par mois. L'étude du lancement estime le total sous 60 $ par mois, toutes cadences comprises.

## Ce que l'exercice doit t'apprendre

- La marge du container se gagne par centimes : chaque nœud déterministe compte.
- La factory coûte cher ; elle se justifie pour l'inconnu, et elle se refacture.
- Un geste répété dans la factory coûte à chaque fois, jusqu'à ce qu'une séquence d'un conteneur agentique le reprenne.

Source : [l'étude « Le coût d'un ticket »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/5-cout-d-un-ticket.md) ; [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La boucle de feedback et le dream ».
