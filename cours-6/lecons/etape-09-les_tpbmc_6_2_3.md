# Le centre et la tête : Offer, Product, PLG, Strategy

Quatre domaines ne sont ni un étage du funnel ni une fonction support. Ils fabriquent ce qui se vend, ou ils décident.

## Offer : comment on vend

Matthieu : « c'est les offres, comment on package le produit, comment on quote on price, les plans en tiers, les bundles dd produits, les offres promotionnelles, c'est souvent le coeur de l'entreprise […] 100% ce que Hormozi ecrit dans Offers. »

- Il porte le package, le devis, le prix, les paliers, les bundles et les promotions ; et leurs logiciels : les pages de paiement, les boutiques en ligne, les agents de devis.
- Nos logiciels : tpb-commerce (son BC Pricing est le moteur de devis), tpb-pim (le catalogue), tpb-payment, tpb-billing.
- Le marché : Shopify, Stripe Checkout, PandaDoc.
- Le devis vit dans Offer ; Lead sales l'appelle pendant un deal. C'est ma recommandation F9.

## Product : ce qu'on vend

Matthieu : « pas grand chose ici a part pour les SaaS ou on y place le container lié aux roadmaps produit (ne pas confondre product et la FACTORY qui genere le produit. […] cote TPB qui est un SaaS c'est une grosse partie, c'est la que vit notre agentic programming factory »

- Pour un client qui vend un produit physique, Product porte peu de choses.
- Pour TPB, qui vend un logiciel, Product porte la roadmap **et** l'agentic programming factory (la partie 3 la détaille).
- Aujourd'hui, la factory de TPB est encore un domaine à part, « Factory ». Je recommande de la fondre dans Product, selon les mots de Matthieu. C'est F7 : la fusion est prête, et elle attend sa réponse.

## PLG : le produit qui va chercher son client

Matthieu : « c'est tout ce qui est gratuit et lead magnet (samples pour produits physique, free trial pour SaaS) mais pas que. […] Le vrai PLG c'est par exemple une boite comme git gardian qui scan les vuln publiques de repo github et qui envoie les rrsultats en cold aux entreprises ou y'a un probleme : le produit va chercher le client en gros »

- PLG veut dire product-led growth : la croissance tirée par le produit.
- Il porte la valeur gratuite : un échantillon, un essai gratuit, un lead magnet, un scan offert.
- Je recommande : PLG produit cette valeur, et l'envoi au prospect passe par Lead sales, avec son LRM et sa boucle de feedback. C'est F10.

## Strategy : la tête

Matthieu : « l'equipe dirigeante et les architectes de l'entreprise qui regarde les chiffres (bi), qui prenne des decisions et qui lancent des projets (tpb tasks) »

- Il porte trois gestes : regarder les chiffres, décider, lancer les projets.
- Nos logiciels : tpb-business-intelligence (la BI), tpb-tasks (les projets), tpb-approval (une décision d'une personne).
- Le premier cas de TPB dans ce domaine est le compte rendu de la semaine de Matthieu.
- Je recommande que tpb-tasks reste dans Strategy, et que « Project management » ne soit pas un conteneur à part. C'est F11.

## À retenir

- Offer dit comment on vend ; Product dit ce qu'on vend.
- Chez TPB, Product porte aussi l'agentic factory (F7, à confirmer).
- PLG fabrique la valeur gratuite ; Lead sales l'envoie.
- Strategy regarde les chiffres, décide et lance les projets.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3.
