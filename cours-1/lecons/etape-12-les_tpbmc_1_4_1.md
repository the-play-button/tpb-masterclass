# Pourquoi coder comme un FDE

## Qu'est-ce qu'un FDE

**FDE** veut dire forward deployed engineer, « ingénieur déployé chez le client ». Le terme vient de Palantir, une entreprise américaine qui branche toutes les données d'une organisation sur sa plateforme, puis construit des outils au-dessus. Dans le principe, c'est ce que fait TPB. Mais TPB a sa propre méthode pour modéliser les données, le RDD (reality driven design), que tu découvriras dans le cours 2.

Un FDE est capable de :
- comprendre un problème métier complexe ;
- concevoir une solution technique de A à Z ;
- développer le logiciel, avec son architecture et son infrastructure ;
- déployer en production et résoudre les problèmes ;
- travailler directement avec les clients, avec beaucoup d'autonomie.

## Pourquoi c'est la cible chez TPB

- **Chaque client est différent.** Ses outils, ses process, son vocabulaire changent. Il faut quelqu'un qui comprenne son métier, pas seulement le code.
- **Il n'y a pas d'équipe de spécialistes derrière toi.** Pas de chef de projet, pas d'architecte, pas d'administrateur système : les agents font le travail, et toi, tu mènes le sujet du problème du client jusqu'à la production. L'architecte et le chef d'équipe, c'est toi : ton équipe, ce sont tes agents.
- **Les agents rendent ce rôle possible.** Autrefois, un FDE devait tout savoir écrire lui-même. Aujourd'hui, l'agent écrit. Ce qui compte, c'est de comprendre, de cadrer et de juger.

## Pourquoi maintenant : le trou laissé par l'IA

Avec l'IA, un développeur qui a moins de deux ans d'expérience est remplacé. Chez TPB, on pense que c'est vrai, selon les profils, jusqu'à huit ou dix ans d'expérience. Ce qui n'est pas remplacé, c'est le senior qui dirige une équipe.

Hier, il fallait trois ou quatre ans pour devenir senior. On ne peut plus attendre aussi longtemps. Il faut passer tout de suite architecte, chef d'équipe, et surtout **détecteur d'anti-patterns** : celui qui voit quand l'agent fait une erreur de conception (voir « La bibliothèque d'anti-patterns », cours 4).

Le raisonnement se suit pas à pas :
- pour détecter un anti-pattern, il faut connaître les bons patterns ;
- pour connaître les patterns, il faut avoir les bases ;
- pour avoir les bases, il faut comprendre comment tout fonctionne, à la racine.

C'est pour ça que cette masterclass existe, et qu'elle prend le temps d'expliquer.

## Cette masterclass forme un FDE

Cette masterclass forme un FDE, pas un développeur. Tu ne vas pas écrire le code : tu vas comprendre le métier du client, cadrer les agents qui écrivent, juger leur travail et livrer jusqu'en production. COGS existe pour ça : il donne à chaque FDE une équipe d'agents.

## Savoir juger, plus que savoir coder

Le niveau technique utile, ce n'est pas de savoir écrire le code. C'est de savoir **où regarder** et **quoi exiger**. Exemple : quand un agent dit « c'est corrigé », un FDE de TPB demande la preuve, regarde si l'erreur remonte encore, et vérifie que les contrôles automatiques passent. Le cours 4 t'apprend comment.

## À retenir

- Un FDE comprend le métier du client et mène une solution de bout en bout, en autonomie.
- C'est la cible chez TPB, parce que chaque client est différent et qu'il n'y a pas d'équipe de spécialistes derrière toi.
- Les agents écrivent : ton travail, c'est de comprendre, de cadrer et de juger.
