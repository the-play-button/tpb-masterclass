# Le centre et la tête : Offer, Product, Factory, PLG, Strategy

**Ce que tu sauras faire.** Dire ce que portent les cinq domaines qui ne sont ni un étage du funnel ni une fonction support. Séparer Product de Factory, et PLG de Lead sales. Dire chez quel client un de ces domaines reste vide.

**Pourquoi chez un client.** Ces domaines touchent le cœur de l'entreprise : son prix, son produit, ses décisions. Un client qui vend un produit physique n'a pas de Factory ; un éditeur de logiciel en a une grosse. Si tu installes le même jeu de conteneurs partout sans comprendre ces domaines, tu installes des conteneurs vides, ou tu oublies celui qui porte le cœur de son métier.

## Offer : comment on vend

Dans les mots de Matthieu : « c'est les offres, comment on package le produit, comment on quote on price, les plans en tiers, les bundles dd produits, les offres promotionnelles, c'est souvent le coeur de l'entreprise […] 100% ce que Hormozi ecrit dans Offers. »

- Il porte le package, le devis, le prix, les paliers, les bundles et les promotions ; et leurs logiciels : les pages de paiement, les boutiques en ligne, les outils de devis.
- Nos logiciels : tpb-commerce (son BC Pricing calcule les devis), tpb-pim (le catalogue), tpb-payment, tpb-billing.
- Le marché : Shopify, Stripe Checkout, PandaDoc.
- Le devis vit dans Offer ; Lead sales le lui demande pendant un deal.

## Product : ce qu'on vend

Matthieu : « pas grand chose ici a part pour les SaaS ou on y place le container lié aux roadmaps produit (ne pas confondre product et la FACTORY qui genere le produit. […] cote TPB qui est un SaaS c'est une grosse partie, c'est la que vit notre agentic programming factory »

- Pour un client qui vend un produit physique, Product porte peu de choses.
- Pour TPB, qui vend un logiciel, Product porte la roadmap. C'est le domaine du CPO.

## Factory : qui fabrique le produit

Matthieu : « Factory = CTO Product = CPO ca n'a absolument rien a voir. SaaS ou tout autre entreprise y'a aucun moyen que ca soit la meme chose. »

- Factory est le domaine du CTO : l'agentic programming factory, qui fabrique le produit (la partie 3 la détaille).
- Il existe seulement quand le produit est un logiciel que l'organisation fait elle-même : TPB et KOMDAN. Chez PXP et WGE, la case est vide.
- Factory n'est pas Engineering : Engineering fait le logiciel qu'une organisation utilise pour elle-même.

## PLG : le produit qui va chercher son client

Matthieu : « c'est tout ce qui est gratuit et lead magnet (samples pour produits physique, free trial pour SaaS) mais pas que. […] Le vrai PLG c'est par exemple une boite comme git gardian qui scan les vuln publiques de repo github et qui envoie les rrsultats en cold aux entreprises ou y'a un probleme : le produit va chercher le client en gros »

- PLG veut dire product-led growth : la croissance tirée par le produit.
- Il porte la valeur gratuite : un échantillon, un essai gratuit, un lead magnet, un scan offert.
- PLG envoie lui-même cette valeur : dans l'exemple de GitGuardian, le produit scanne et envoie les résultats. La réponse d'un prospect devient un lead dans tpb-lrm, et elle va à Lead sales.

## Strategy : la tête

Matthieu : « l'equipe dirigeante et les architectes de l'entreprise qui regarde les chiffres (bi), qui prenne des decisions et qui lancent des projets (tpb tasks) »

- Il porte trois gestes : regarder les chiffres, décider, lancer les projets.
- Nos logiciels : tpb-business-intelligence (la BI), tpb-tasks (les projets), tpb-approval (une décision d'une personne).
- Le premier cas de TPB dans ce domaine est le compte rendu de la semaine de Matthieu.
- tpb-tasks sert Strategy, et « Project management » n'est pas un conteneur à part.

## Exemple : une boutique de vêtements et TPB

Une boutique de vêtements a un Offer chargé (ses prix, ses soldes, ses bundles), un Product léger (sa collection), aucune Factory, et un PLG qui envoie des échantillons. TPB a un Offer (ses plans), un Product chargé (sa roadmap), une Factory très chargée (l'usine qui code le produit), et un PLG qui reste à construire. Même carte, deux profils très différents.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Factory et Product, deux domaines | Un seul domaine « produit » | Le CPO décide quoi faire ; le CTO le fabrique. Leurs décisions, leurs outils et leurs coûts n'ont rien en commun. Le coût : deux conteneurs chez un éditeur de logiciel. |
| PLG à part de Lead sales | PLG dans Lead sales | PLG fabrique une valeur gratuite et l'envoie à beaucoup ; Lead sales parle à un prospect. Le coût : une frontière à tenir au moment où le prospect répond. |
| Project management dans Strategy | Un conteneur de gestion de projet | Lancer un projet est un geste de la tête de l'entreprise, pas un métier à part. Le coût : Strategy porte un outil de plus, tpb-tasks. |

## Exercice

Pour un éditeur de logiciel B2B de vingt personnes, dis lesquels des cinq domaines sont chargés, lesquels sont légers, et lequel tu installes en premier. Justifie chaque choix en une phrase.

## À retenir

- Offer dit comment on vend ; Product dit ce qu'on vend ; Factory le fabrique.
- Factory, c'est le CTO ; Product, c'est le CPO. Ce sont deux domaines.
- PLG fabrique la valeur gratuite et l'envoie ; Lead sales répond au prospect.
- Strategy regarde les chiffres, décide et lance les projets.

Sources : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3 ; les frontières décidées, dans [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md).
