# Inventaire, puis un seul geste : la donnée part avec son code

**Ce que tu sauras faire.** Changer un mot qui traverse les contrats, le code, les données, les moteurs et les pages, sans compatibilité gardée et sans casser une instance qui tourne.

**Pourquoi chez un client.** Un mot change souvent chez un client : un rôle, un réglage, un nom d'équipe. Si tu le changes à moitié, son conteneur lit un réglage qui n'existe plus, et un cas se perd. La méthode qui suit est celle qui a retiré « Supervisor » et « Reviewer » du conteneur.

## 1. L'inventaire, par un script

On relève chaque occurrence, dans chaque dépôt, chaque source de moteur et chaque donnée de production. Chaque occurrence reçoit une **classe** par une règle écrite : un mot d'avant (avec son mot cible), un autre sens (la supervision d'un processus, une revue de code), ou un instantané qui ne change pas (une version publiée, une migration déjà appliquée). Une occurrence qu'aucune règle ne classe fait échouer le script. On mesure aussi les données : combien de surfaces, de retours, de réglages portent le mot.

## 2. Un seul geste

- Les **contrats** ferment leurs valeurs sur les mots cibles, sans garder l'ancien.
- Une **migration** réécrit les données que ces contrats relisent, servie avec le code qui les lit.
- Les **sources des moteurs** changent par un réécrivain, dans chaque langue ; les copies d'un skill restent égales à leur socle.
- Une **version neuve** de chaque moteur se publie, puis chaque instance l'**adopte avec ses réglages renommés**, quand un script du moteur lit ce réglage par son nom.
- Les **pages** et les **SDK** suivent dans le même mouvement.

## 3. L'ordre de la livraison

Le service sert d'abord le contrat et la migration, puis le SDK, puis les consommateurs, puis les adoptions. Une adoption faite avant que le service lise le nouveau réglage laisserait une instance sans lecteur.

## Exercice

Un réglage `teamLead` devient `approverRole` dans un moteur. Écris les quatre endroits qui changent et l'ordre dans lequel ils partent.
