# Exercice : lire une trace handover et son traitement

**Ce que tu sauras faire.** Lire une trace complète, du message au traitement de la factory miroir, et en tirer quatre réponses : ce qui manquait, ce qui a été fait, ce que cela a coûté, et ce qui évitera le prochain cas. Repérer un traitement mal écrit.

**Pourquoi chez un client.** Pendant une revue mensuelle, tu lis avec le client ses handovers les plus coûteux. Chaque trace bien lue donne une décision : une amélioration à faire, un accès à donner, une règle à écrire. Une trace mal lue donne une discussion sans fin.

## La trace

Voici une trace d'un conteneur de comptabilité, simplifiée. Les identifiants sont remplacés par des noms lisibles.

```json
{
  "detectedIntent": "invoice::supplier_new",
  "intentResolutionState": "linked",
  "responseKind": "handover",
  "outcomeStates": ["handed_over"],
  "handoverClass": "out_of_policy",
  "handoverReason": "Facture d'un nouveau fournisseur d'hébergement, 1 240 € HT, en euros, TVA intracommunautaire autoliquidée ; aucun fournisseur à ce nom ; la règle de l'organisation interdit de créer un fournisseur sans validation.",
  "resources": ["la facture", "la liste des fournisseurs", "le plan de comptes"],
  "actionCalls": [{"action": "lire les fournisseurs", "result": "aucun"}],
  "treatment": {
    "issue": "handed_to_person",
    "gestures": [
      {"kind": "draft", "reference": "le brouillon de l'écriture"},
      {"kind": "approval_card", "reference": "la carte de création du fournisseur"}
    ],
    "personRequest": {
      "kind": "approval_card",
      "reference": "la carte de création du fournisseur",
      "answer": "Oui, compte 613200, et autoliquidation."
    },
    "cost": {"tokens": 184000, "minutes": 6},
    "closedAt": "fermé",
    "improvement": {"improvementId": "la règle des fournisseurs d'hébergement", "level": "configuration"},
    "noImprovementReason": null
  }
}
```

## Les questions

1. **Ce qui manquait.** Pourquoi le conteneur a-t-il passé la main ? Était-ce la bonne classe ? Aurait-il pu traiter le cas seul ?
2. **Ce qui a été fait.** Quels gestes la factory miroir a-t-elle faits ? Pourquoi l'issue n'est-elle pas `done_alone` ?
3. **Ce que cela a coûté.** Que disent 184 000 tokens et 6 minutes ? Compare au coût d'un cas du conteneur.
4. **Ce qui évitera le prochain cas.** L'amélioration est de niveau `configuration` : pourquoi pas `engine` ? Que dira la règle ?
5. **Un défaut d'écriture.** Le traitement contient une valeur qui ne respecte pas son contrat. Laquelle ?

## Corrigé

**1.** La classe `out_of_policy` est juste : l'outil pouvait créer le fournisseur, la règle l'interdit sans validation. La phrase est bonne : elle dit le montant, la devise, le régime de TVA, ce que le conteneur a cherché (aucun fournisseur à ce nom) et la règle qui bloque. La factory n'a rien eu à rechercher. Le conteneur ne pouvait pas traiter seul : c'est la règle de l'organisation qui veut une personne.

**2.** La factory a préparé l'écriture en brouillon et posé une carte. L'issue est `handed_to_person` parce qu'une personne devait valider la création du fournisseur : la factory n'a pas le droit de contourner une règle de l'organisation, même si elle sait faire le geste. `personRequest` garde la question et la réponse de l'approver : le compte 613200 et l'autoliquidation.

**3.** 184 000 tokens et 6 minutes, c'est un traitement de factory typique : un agent Opus qui lit la facture, la liste des fournisseurs, le plan de comptes, puis rédige. C'est de l'ordre de cent fois le coût d'un cas du conteneur. Ce coût est acceptable une fois ; il ne l'est pas chaque mois pour le même genre de fournisseur.

**4.** Le compte d'un fournisseur d'hébergement et la règle de création dépendent du plan de comptes et des choix de cette organisation : c'est sa configuration. La règle dira : un fournisseur d'hébergement se propose avec le compte 613200 et l'autoliquidation quand la TVA est intracommunautaire ; sa création demande toujours la validation de l'approver, mais la carte arrive complète, sans passer par la factory. Le prochain cas reste dans le conteneur jusqu'à la carte, et coûte le prix du conteneur.

**5.** `closedAt` doit être un horodatage, et il vaut « fermé ». Le contrat (`HandoverTreatment`) refuserait cette écriture. Une autre règle du contrat est respectée : le traitement renvoie une amélioration et `noImprovementReason` est nul. Les deux ensemble, ou aucun des deux, seraient refusés.

## Ce qu'on retient

Une trace bien écrite se lit dans l'ordre : la phrase, la classe, les gestes, la personne, le coût, l'amélioration. Si l'une de ces six réponses manque, c'est l'étape qui l'a écrite qu'il faut corriger, pas la lecture qu'il faut compléter.
