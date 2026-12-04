# Cours 3, étape 11 : l'ERD canonique du BC payment

`d_payment.md` est l'ERD canonique du bounded context payment, écrit par la méthode RDD.

- Source : le dossier `rdd/` du dépôt privé `tpb-agentic-framework`, au commit `fa402d8e` (2026-11-11).
- C'est une copie figée pour le cours. L'original peut avoir changé depuis.

L'ERD a trois couches :

- **consumer** : la forme simple qu'un client lit, reprise des API du marché (unified.to) ;
- **producer** : la forme complète des logiciels du marché (Stripe, Square, Braintree, Recurly) ;
- **engine** : ce que TPB ajoute au-dessus (routage entre plusieurs PSP, relances, rapprochement avec la comptabilité).
