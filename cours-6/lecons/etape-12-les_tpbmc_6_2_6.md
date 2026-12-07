# Exercice : ranger dix messages dans leur domaine

Tu es le tri. Pour chaque message, écris le domaine qui le reçoit. Puis lis le corrigé.

Les messages 1, 2, 3, 4, 6 et 10 viennent des premiers cas réels de nos clients (TPB, WGE, PXP, KOMDAN), reformulés. Les autres sont des cas typiques.

## Les messages

1. « Peux-tu me donner le ROAS réel de nos publicités de la semaine ? » (PXP)
2. « L'échange EDI de ce matin avec un distributeur a échoué. » (WGE)
3. « Le restaurant change sa carte : il faut mettre à jour les plats et les prix. » (KOMDAN)
4. « Une ancienne salariée demande toutes les données que nous gardons sur elle. » (WGE)
5. « L'URSSAF nous a écrit au sujet d'une cotisation. » (TPB)
6. « Prépare mon compte rendu de la semaine. » (TPB)
7. « Où est ma commande ? Le suivi ne bouge plus depuis trois jours. » (un client de PXP)
8. « Ce prospect a répondu à notre e-mail : il veut une démo. » (WGE)
9. « Prépare la newsletter des soldes pour tous nos clients. » (PXP)
10. « Prépare une présentation aux couleurs de la marque pour un salon. » (WGE)

## Le corrigé

1. **Lead marketing.** La publicité payante attire des prospects, en un à plusieurs. C'est le premier cas de PXP dans ce domaine.
2. **Delivery.** Une commande échange par EDI ; une erreur se traite une par une. C'est le premier cas de WGE.
3. **Product.** La carte est le produit du restaurant. C'est le premier cas de KOMDAN.
4. **Legal.** C'est une demande DSAR. IT ops ne fera la collecte que si Legal la demande.
5. **Admin.** C'est un échange avec une administration, pas un calcul de comptes.
6. **Strategy.** Regarder les chiffres de la semaine et décider : c'est la tête de l'entreprise.
7. **Help desk.** Un client écrit au support à propos d'un problème. Le suivi de commande lui-même est du Delivery ; ici, une personne pose une question.
8. **Lead sales.** C'est une réponse à de la prospection, en un à un. Le passage de main au commercial suivra.
9. **Customer marketing.** Une campagne d'e-mails vers les clients existants, en un à plusieurs.
10. **Création** (aujourd'hui « Studio »). C'est le premier cas de WGE dans ce domaine.

## Ce que l'exercice doit t'apprendre

- Le domaine se lit dans **la personne qui écrit** (un prospect, un client, une administration) et dans **le mode** (un à un, un à plusieurs).
- Deux messages qui se ressemblent peuvent aller à deux domaines : « où est ma commande ? » va au Help desk ; « envoie au client le suivi de sa commande » va à Delivery, qui tient le suivi de commande.
- Quand tu hésites, lis les décisions du 7 décembre dans [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md).

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), parties 3 et 6.
