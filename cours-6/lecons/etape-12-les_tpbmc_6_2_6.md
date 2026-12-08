# Exercice : ranger dix messages dans leur domaine

**Ce que tu sauras faire.** Lire un message et dire quel domaine le reçoit, comme le fait le tri. Séparer deux messages qui se ressemblent mais vont à deux domaines.

**Pourquoi chez un client.** Le premier jour chez un client, tu lis ses messages et tu dis quels conteneurs il lui faut. Si tu ranges mal un message, tu installes le mauvais conteneur, ou le tri remet le message à un conteneur qui ne sait pas y répondre. Cet exercice entraîne le geste que tu feras sur sa boîte mail.

## La méthode

Pour chaque message, pose deux questions :

- **Qui écrit ?** Un prospect, un client, un salarié, une administration, la direction.
- **Quel est le mode ?** Un à un (une personne, une réponse) ou un à plusieurs (une campagne, une publication).

Puis cherche le domaine sur la carte de la leçon 1 de cette partie.

## Les messages

Tu es le tri. Pour chaque message, écris le domaine qui le reçoit. Puis lis le corrigé.

Les messages 1, 2, 3, 4, 6 et 10 viennent des premiers cas réels de nos clients (TPB, WGE, PXP, KOMDAN), reformulés. Les autres sont des cas typiques.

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

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Le domaine se lit dans la personne qui écrit et dans le mode | Le domaine se lit dans le sujet du message (« commande », « prix ») | Le même sujet traverse plusieurs domaines : une commande touche Delivery, Help desk et Accounting. La personne et le mode, eux, séparent les domaines. Le coût : le tri doit savoir qui écrit, donc lire le CRM ou l'annuaire avant de trier. |
| Un message va à un seul domaine | Un message est copié à tous les domaines qu'il touche | Un seul conteneur répond, et la personne reçoit une seule réponse. Le coût : ce conteneur demande lui-même aux autres ce qui lui manque (une passation). |

## Ce que l'exercice doit t'apprendre

- Le domaine se lit dans **la personne qui écrit** et dans **le mode** (un à un, un à plusieurs).
- Deux messages qui se ressemblent peuvent aller à deux domaines : « où est ma commande ? » va au Help desk ; « envoie au client le suivi de sa commande » va à Delivery, qui tient le suivi de commande.
- Quand tu hésites, lis les frontières décidées dans [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md).

## À retenir

- Deux questions rangent un message : qui écrit, et dans quel mode.
- Un message va à un seul domaine ; les autres aident par une passation.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), parties 3 et 6.
