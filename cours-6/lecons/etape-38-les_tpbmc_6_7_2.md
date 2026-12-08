# Le backtest et le shadow

**Ce que tu sauras faire.** Préparer un backtest par sa projection : ce qu'il teste, ce qu'il ne teste pas, le contexte du passé source par source. Dire comment juge le jury. Dire ce que le shadow prouve, et ce qui tient son envoi à zéro.

**Pourquoi chez un client.** Un backtest mal préparé mesure ce qui manque au banc, pas la qualité du conteneur : il fait perdre un client sur de faux chiffres. Le FDE qui écrit la projection avant de rejouer montre au client des chiffres qui tiennent.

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

Le rejeu de masse et le shadow ne viennent **qu'après** la distillation sur de petits échantillons (leçon 3). Un rejeu de masse lancé trop tôt rejoue des milliers de cas avec les mêmes trous. Matthieu a fait arrêter un rejeu lancé trop tôt : 29 exécutions arrêtées, aucune étape lancée, rien détruit.

## Exemple : un banc sans les photos

Le banc du support de PXP rejouait les tickets sans les photos que les clients avaient jointes. Sur 89 cas avec photo, 71 étaient touchés : le conteneur répondait « pouvez-vous m'envoyer une photo ? » à un client qui l'avait déjà envoyée. Le jury jugeait ces réponses moins bonnes. Le défaut n'était pas dans le conteneur, mais dans le banc : le rejeu télécharge maintenant les photos avant de rejouer.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Une projection écrite avant le backtest | On rejoue, puis on lit les chiffres | Sans projection, le banc mesure ce qui lui manque au lieu de la qualité. Le coût : un document à écrire, source par source, avant tout rejeu. |
| Un jury de deux familles de modèles | Un seul modèle juge | Un modèle seul a ses biais, et il préfère souvent son propre style. Le coût : deux appels par cas, et des désaccords à analyser. |
| Le jury juge et ne répond jamais | Le meilleur modèle juge et écrit la réponse de référence | Un juge qui répond juge sa propre réponse. Le coût : la référence reste celle de l'existant, avec ses défauts. |
| Le shadow avec un envoi prouvé à zéro | Le shadow tient par le réglage de phase seul | Trois barrières indépendantes : le plafond de phase, un guardrail, un contrôle à chaque montée. Le coût : trois choses à tenir. |

## Exercice

Tu prépares le backtest du conteneur Delivery d'un client, qui répond aux questions sur les livraisons. Écris sa projection : deux choses qu'il teste, deux qu'il ne teste pas, et trois sources du passé, avec pour chacune si tu sais la reconstruire.

## À retenir

- Le backtest rejoue le passé, après une projection : ce qu'il teste, ce qu'il ne teste pas, le contexte source par source.
- Un jury de deux familles de modèles juge ; il ne répond pas.
- Le shadow suit le présent, avec un envoi prouvé à zéro.
- Les deux viennent après la distillation.

Source : [l'étude « La preuve Gorgias »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/3-preuve-gorgias.md) ; le skill « backtest and shadow an agent ».
