# La trace d'un cas, de bout en bout

**Ce que tu sauras faire.** Lire une trace de cas (`CaseTrace`, l'entité `RUN` de l'ERD) et dire ce que le conteneur a reconnu, lu, appelé et répondu. Lire ses éléments, ses ressources, ses appels d'outils et ses verdicts de garde-fous. Retrouver dans une trace l'étape où un défaut est né.

**Pourquoi chez un client.** Quand un client se plaint d'une réponse, tu ouvres sa trace. Elle dit tout : ce que le message demandait, ce que le conteneur a compris, ce qu'il a lu, ce qu'il a fait, combien cela a coûté. Sans trace, on débat ; avec la trace, on constate. Un FDE qui lit une trace en deux minutes répond au client avec un fait, et sait où corriger.

<!-- schéma : la-vie-d-un-cas | La vie d'un cas dans l'ERD : un message ouvre une tâche et une session ; le conteneur écrit une trace de cas avec ses éléments, ses ressources, ses appels d'outils et ses verdicts de garde-fous ; une trace handover reçoit le traitement de la factory miroir ; les retours portent sur la trace et reçoivent un diagnostic ; une amélioration naît du traitement ou du dream -->

## Une trace, écrite une fois

La trace d'un cas est écrite une fois, par le conteneur, à la fin du cas. Elle ne se réécrit pas. Deux choses seulement s'y ajoutent ensuite : le **traitement** de la factory miroir sur un handover, et les **retours** qui portent sur elle. Cette règle donne à la trace sa valeur : c'est le témoin de ce qui s'est passé, pas un résumé corrigé après coup.

## Ce que porte la trace

| Champ | Ce qu'il dit |
|---|---|
| `taskId` | la tâche que le message a ouverte |
| `detectedIntent` | l'intention reconnue, ou rien |
| `intentResolutionState` | ce que l'organisation fait de cette intention : `linked`, `not_linked`, `handover` |
| `responseKind` | la forme de la réponse : `response`, `response_and_close`, `handover`, `close`, `none` |
| `outcomeStates` | les issues du cas : `answered`, `handed_over`, `closed`, `executed_action`, `failed_action`, `snoozed`, `ignored`… |
| `handoverReason`, `handoverClass` | sur un handover : la phrase et la classe |
| `reasoning` | les étapes du raisonnement de l'agent, en bref |
| `servedBy` | la version du moteur et l'agent qui ont servi le cas |
| `startedAt`, `endedAt` | la durée du cas |
| `resources` | ce que le conteneur a lu : la commande, la cliente, la facture, l'article de FAQ |
| `items` | chaque élément du cas, dans l'ordre |
| `actionCalls` | chaque action appelée, avec ses entrées et son résultat |
| `activations` | chaque skill activé |
| `conversation` | la conversation, quand elle est gardée |
| `treatment` | sur un handover : le traitement de la factory miroir |

Autour de la trace, l'ERD range ses détails : `RUN_ITEM` (un élément), `RUN_RESOURCE` (une ressource lue), `TOOL_EXECUTION` (un appel d'outil, avec son identité d'exécution), `GUARDRAIL_VERDICT` (le verdict d'un garde-fou sur la réponse). Une `SESSION` regroupe les traces d'un même fil : une trace par message.

## Lire une trace pour trouver un défaut

Prenons un cas réel de support. Une cliente demande le remboursement d'un article retourné. Le conteneur répond : « Votre retour n'a pas encore été reçu. » La cliente répond, furieuse, avec la preuve de dépôt. Où est le défaut ?

1. `detectedIntent` : `order::refund_status`. Juste.
2. `intentResolutionState` : `linked`. Un skill sert l'intention.
3. `resources` : la commande, et le statut du retour lu chez le logisticien : « non reçu ». La lecture est juste au moment du cas.
4. `actionCalls` : aucune lecture du suivi du colis de retour.
5. `reasoning` : « le statut du retour dit non reçu ; je réponds que le retour n'est pas arrivé ».

Le défaut est dans la procédure : elle lit le statut du logisticien, qui a deux jours de retard, et ne lit pas le suivi du transporteur, qui montre le dépôt. La trace le montre sans débat. L'amélioration est claire : la procédure lit aussi le suivi du colis de retour, et répond « votre colis est en route vers notre entrepôt » quand il est déposé et pas encore reçu.

## Le diagnostic d'un retour

Quand une personne signale un défaut, le retour peut recevoir un **diagnostic** (`CASE_DIAGNOSIS`) qui classe la cause : `procedure` (la procédure est fausse), `data_misread` (l'agent a mal lu une donnée juste), `instruction_not_followed` (il n'a pas suivi sa consigne), `handover` (il aurait dû passer la main), `tone_or_format`, `action`, `fabrication` (il a inventé), ou `acceptable` (pas de défaut). Ici, la cause est `procedure`. Le compte de ces classes, sur un mois, dit où le conteneur doit progresser.

## L'alternative, et son coût

On pourrait garder seulement la réponse envoyée et la conversation, comme le fait une messagerie. C'est plus léger. Mais on ne saurait jamais pourquoi l'agent a répondu cela : quelle donnée il a lue, quelle action il n'a pas appelée, quel skill il a suivi. On corrigerait à l'aveugle. La trace complète coûte un peu de stockage par cas. Elle rend chaque défaut diagnosticable.

## Exercice

Une trace porte : `detectedIntent` vide, `responseKind: handover`, `handoverClass: low_confidence`, `handoverReason` : « le message mélange une question de taille et une réclamation de livraison ».

1. Dis à quelle étape le conteneur s'est arrêté, et si c'était le bon choix.
2. Dis ce que la factory miroir doit regarder en premier.
3. Propose une amélioration, et son niveau, si ce mélange revient souvent.
