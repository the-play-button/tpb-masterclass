# Le backtest et le shadow

Deux outils prouvent un conteneur à grande échelle : le backtest rejoue le passé, le shadow suit le présent.

## Le backtest : rejouer l'historique

Le backtest rejoue les cas passés de l'existant dans le conteneur, puis compare les réponses.

Il commence par une **projection**, écrite une fois :

- **ce que le banc teste** : par exemple, le choix du skill, le contenu de la réponse, le passage de main ;
- **ce qu'il ne teste pas** : par exemple, le délai de réponse ou une action réelle chez un transporteur ;
- **le contexte du passé, source par source** : les commandes du client, son historique, les photos jointes. Une source qu'on ne sait pas reconstruire se dit, au lieu de se taire.

Sans ce contexte, le conteneur répond sans les données qu'avait l'existant, et le banc mesure ce manque au lieu de la qualité de la réponse. La preuve Gorgias l'a appris : le banc rejouait sans les photos des clients, et 71 des 89 cas avec photo étaient touchés.

## Le jury

Les réponses sont jugées par un **jury de deux familles de modèles** (pour Gorgias : Opus 5.5 et GPT-6.2 Astra). Le jury juge ; il ne répond jamais.

Pour chaque cas, chaque juré dit si notre réponse est meilleure, égale ou moins bonne, et si un fait est inventé. Un **désaccord** du jury se compte à part, et il reçoit une cause comme une perte.

## Le shadow : tourner en direct, sans rien envoyer

Le shadow branche le conteneur sur les vrais messages, au moment où ils arrivent. Le conteneur écrit sa réponse ; l'existant continue de servir le client. On compare les deux.

L'envoi est **prouvé à zéro** : le plafond de phase de l'instance, un guardrail et un contrôle à chaque montée le tiennent. L'ombre ne tient jamais par convention.

## L'ordre

Le rejeu de masse et le shadow ne viennent **qu'après** la distillation sur de petits échantillons (leçon 3). Un rejeu de masse lancé trop tôt rejoue des milliers de cas avec les mêmes trous. Matthieu l'a fait arrêter le 6 décembre 2026 : 29 exécutions arrêtées, aucune étape lancée, rien détruit.

## À retenir

- Le backtest rejoue le passé, après une projection : ce qu'il teste, ce qu'il ne teste pas, le contexte source par source.
- Un jury de deux familles de modèles juge ; il ne répond pas.
- Le shadow suit le présent, avec un envoi prouvé à zéro.
- Les deux viennent après la distillation.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; le skill « backtest and shadow an agent ».
