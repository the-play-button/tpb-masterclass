# Le contrat d'abord : fermer une valeur, et tout ce qui monte avec lui

**Ce que tu sauras faire.** Changer une valeur fermée dans le paquet de contrats d'un BC, sans compatibilité gardée. Dire pourquoi c'est une rupture, ce que devient le numéro de version, et quels paquets montent avec lui. Livrer dans l'ordre des lecteurs, pour qu'aucun consommateur ne lise une forme qu'il ne connaît pas.

**Pourquoi chez un client.** Le contrat est la loi du conteneur : tout ce qu'il accepte est valide, tout ce qu'il refuse est bloqué. Un contrat changé dans le mauvais ordre fait tomber un consommateur : une page qui ne s'affiche plus, un script de moteur qui refuse une donnée. Pour le client, c'est une panne. Le bon ordre rend le changement invisible.

## Fermer une valeur, c'est une rupture

Les contrats de tpb-genai-agents déclarent les valeurs fermées en Zod. Avant le retrait :

```ts
LoopRoleSchema = z.enum(['trigger', 'requester', 'reviewer', 'supervisor', 'approver', 'recipient'])
```

Après :

```ts
LoopRoleSchema = z.enum(['trigger', 'requester', 'approver', 'recipient'])
RoleSurfaceRole = LoopRoleSchema.extract(['approver'])
FeedbackProducerKind = z.enum(['client', 'approver', 'comparison', 'judge', 'agent'])
GuidanceOrigin = author | architect (verbatim, date) | learned (provenance)
```

Retirer une valeur d'une liste fermée est une **rupture** : toute donnée qui porte l'ancienne valeur devient illisible, et tout code qui l'écrit est refusé. Le paquet de contrats monte donc d'une version majeure (de 24 à 25). C'est voulu : le numéro dit à chaque consommateur qu'il doit changer.

On ne garde pas l'ancienne valeur « en lecture seule » ou « dépréciée ». Une valeur gardée reste écrite par quelqu'un, quelque part, et le mot revient. La règle de TPB est le big bang : une seule forme, et tout le monde passe dessus dans le même geste.

## Ce qui monte avec le contrat

Le contrat a des consommateurs, et chacun déclare la version qu'il accepte.

- **Le backend du BC** lit les contrats à la source : il change dans le même commit.
- **Le runtime** (`@the-play-button/tpb-genai-agents-runtime`) est un paquet publié à part. Il déclare les contrats comme dépendance paire (`peerDependencies`). Ce pair doit monter dans le même commit que le contrat.
- **tpb-sdk** lit les contrats pour ses clients ; son lecteur retire les clés qu'il ne connaît pas.
- **COGS** lit les contrats pour ses pages.
- **agents-v2** génère l'ERD depuis les contrats.

Un défaut réel l'illustre. Le runtime 22.0.0 est parti avec un pair `^24.9.0` alors qu'il portait déjà les rôles des contrats 25. L'outil de montée des paquets a refusé ses consommateurs : aucune version du runtime n'acceptait les contrats 25. Il a fallu corriger le pair et publier le runtime 22.0.1. La règle tirée de ce défaut est simple : un contrat qui ferme une valeur fait monter le pair du runtime dans le même commit.

## L'ordre des lecteurs

Un champ ou une valeur se livre dans l'ordre de ses lecteurs, jamais dans l'ordre où on l'a écrit :

1. **Le Worker du BC** d'abord, avec la migration qui réécrit sa donnée. C'est lui qui écrit et lit la base : il doit connaître la nouvelle forme avant tout autre.
2. **Le paquet de contrats** et **le runtime**, publiés.
3. **tpb-sdk**, monté sur les contrats publiés, puis publié : la CLI et les clients Python lisent par lui.
4. **Les consommateurs** : COGS, les scripts, agents-v2 et son ERD régénéré.
5. **Les moteurs** : une version neuve publiée, puis adoptée.

Pourquoi le Worker d'abord ? Parce qu'un contrat publié avant ses lecteurs fige leurs copies. Une page de COGS qui reçoit une valeur qu'elle ne connaît pas casse ; un Worker qui reçoit une ancienne valeur après la migration la refuse proprement, par une erreur 400 nommée.

## Le refus est une preuve

Une fois la valeur fermée, l'écrire est refusé. Le test d'intégration du retrait le prouve : une écriture d'une surface de rôle `supervisor` reçoit une erreur 400. Une version de moteur publiée avec un rôle non déclaré est refusée. Ce refus n'est pas un effet de bord : c'est la garantie que le mot ne reviendra pas par un copier-coller.

## Les catalogues générés

Certains fichiers ne s'écrivent pas à la main : le catalogue des opérations de la CLI, ses projections dans tpb-sdk, les JSON Schemas tirés des contrats. Ils se **régénèrent** après la montée des contrats. Les éditer à la main crée une divergence que le prochain générateur efface. Après une rupture, on relance chaque générateur, puis on compare le résultat : seules les valeurs changées doivent bouger.

## L'alternative, et son coût

L'alternative est la compatibilité ascendante : accepter `reviewer` et `approver` pendant six mois, et traduire l'un en l'autre à la lecture. Pas de rupture, pas de version majeure. Mais deux chemins pour la même valeur, un code de traduction que personne ne retire, et un mot d'avant qu'un nouvel agent recopie parce qu'il le voit encore accepté. La rupture coûte un jour de livraison ordonnée. La compatibilité coûte une dette sans fin.

## Exercice

Le contrat d'un moteur de RH ferme le rôle `manager` en `approver`.

1. Écris l'ancienne et la nouvelle liste, et le numéro de version du paquet de contrats après le changement.
2. Liste les consommateurs qui montent dans le même geste, et le fichier où le pair du runtime change.
3. Écris l'ordre de la livraison, et ce qui casserait si COGS était publié avant le Worker.
