# Un conteneur par domaine : ta vision du 6 décembre, nos logiciels par domaine, et les frontières à trancher

Matthieu, le 2026-12-06 à 23:36 UTC (fil matthieu-a-repondu-a-ta-question-sur-les-2338-da8e7cc9, clé
tes-details-sur-les-18-conteneurs-du-framework). Ton message entier est gardé mot pour mot sur la forge, dans le dossier de l'initiative. Les citations ci-dessous le reprennent avec ses fautes de frappe.

**Mis à jour le 07/12 après ta réponse de 01:53 UTC.** Tu as répondu sur F1, F2, F6 et F7, et ce document ne repart pas en carte. Les frontières sont tranchées dans [le flux tracé](https://github.com/the-play-button/tpb-plans/blob/main/cross-repo/2026-12-06_les-containers-par-organisation-container-supervisor-humain/for_user/2026-12-06_le-flux-trace-la-trace-d-un-ticket-chez-les-agents-polymorphes-et-la-capitalisation-progressive.md), partie « Les domaines où le tri remet un message » : tes mots y sont écrits comme acquis, et le reste comme une décision prise, avec sa raison.

## En bref

- **J'ai lu les trois surfaces que tu as pointées** : le framework The Perfect Business, l'atlas business-map-v2 (par sa source, son mot
  de passe est réparé par une autre voie), et le hub cold email agency.
- **Ta vision tient en une règle** : un conteneur par domaine, parce qu'un Gorgias prend à lui seul tout le help desk. Lead marketing
  pourra en avoir plusieurs. Création garde un seul conteneur : tpb-messaging porte tout format comme un message (F2).
- **J'ai posé tes mots domaine par domaine** (partie 3), avec ce que chaque conteneur porte, nos BC et nos logiciels, et ceux du marché.
- **J'ai ajouté Admin et Legal**, les deux domaines que tu avais oubliés. Ils entrent dans la carte des conteneurs.
- **Le tableau de la partie 5 dit qui utilise quoi** : chaque BC de TPB et chaque logiciel du marché, avec son domaine.
- **Les dix-sept frontières sont tranchées le 07/12** (partie 6) : tes mots pour F1, F2, F6 et F7, mes décisions avec leur raison
  pour les autres, dans le flux tracé.
- **La carte « conteneurs-par-domaine-dix-sept-frontieres-a-trancher » est fermée** par ta réponse du 07/12 à 01:53 UTC.
- **Rien n'est construit ni acheté** : c'est une étude. Aucune instance n'est créée, aucune phase ne change.

## 1. Ce que j'ai lu, et ce que chaque surface apporte

| Surface | Où | Ce qu'elle apporte |
|---|---|---|
| Le framework The Perfect Business | La masterclass (cours 1, les leçons du framework) ; le fichier FRAMEWORK du hub cold email agency ; la note de désambiguïsation des domaines EOM du KMS | Les couches (architecture en haut, funnel au milieu, offre et produit au centre, opérations et production en bas), le funnel universel SEEQDEA, L, CARE, SAVE, les deux modes (un à plusieurs, un à un), les huit équipes, les cinq cibles, les niveaux 0 à 3 du support |
| L'atlas business-map-v2 | Sa source dans tpb-martech : les blocs, le catalogue des missions, et le contenu chiffré de chaque client (PXP, WGE) | 12 blocs « business » (le funnel, plus Lead product, Offer, Product et Strategy) et **10 blocs gris en bas** : Productivity, People, Culture, Project management, Engineering, Knowledge, Training, Legal, Accounting, Finance. Chaque mission vendue a son bloc (53 missions) |
| Le hub cold email agency | Le KMS de TPB (sales, lead sales) ; la version de WGE dans l'espace de WGE | Une entreprise rangée en 22 dossiers, un par domaine : les 12 blocs du funnel et les fonctions support. Tu l'as arrêté parce que « les skills ne suffisent pas pour créer une entreprise agentique il faut des contenaires ». Ses dossiers sont l'inventaire d'où chaque conteneur partira |

**Le point clé de l'atlas** : ses blocs gris sont les fonctions support. Admin n'y est pas, et Legal n'y porte que « Contrats » et
« Obligations ». Ta liste d'hier les complète.

**Un écart entre le framework et ta vision** : le framework (§ 4 du hub) dit que le travail réel de livraison vit dans Product, et que
Delivery et Self-delivery sont seulement les communications autour. Ton message met « toute la logistique de livraison » dans Delivery.
C'est la question F3 de la partie 6.

## 2. La carte : 20 domaines au lieu de 18

Les 18 domaines du 06/12 au matin, plus Admin et Legal, moins rien. Factory reste un domaine à part, celui du CTO (F7). Studio garde un seul conteneur (F2).

| Couche | Un à plusieurs | Un à un | Hors des deux modes |
|---|---|---|---|
| Architecture | | | **Strategy** |
| SEEQDEA (les leads) | **Lead marketing** (un ou plusieurs, F1) | **Lead sales** | **PLG** (le bloc « Lead product » de l'atlas) |
| Centre | | | **Offer**, **Product** |
| L (livrer) | **Self-delivery** | **Delivery** | |
| CARE (les clients) | **Customer marketing** | **Customer sales** | |
| SAVE (le support) | **Help center** | **Help desk** | |
| Fonctions support | | | **Admin** (nouveau), **Legal** (nouveau), **Accounting**, **People**, **Engineering**, **IT ops** ; et, selon F14 : Finance, Knowledge, Training, Culture, Project management, Productivity |
| Transverse | | | **Création** (aujourd'hui « Studio » ; question ouverte, partie 4) |

Le tri (mailbox-message-routing) reste la porte d'entrée de tous les conteneurs. Ce n'est pas un domaine.

## 3. Un conteneur par domaine, avec tes mots

Chaque fiche dit : tes mots, ce que le conteneur porte, nos BC et nos logiciels, ceux du marché, et ce qui tourne aujourd'hui (la carte du
06/12).

### Strategy

> « l'equipe dirigeante et les architectes de l'entreprise qui regarde les chiffres (bi), qui prenne des decisions et qui lancent des
> projets (tpb tasks) »

- **Ce qu'il porte** : regarder les chiffres, décider, lancer les projets. Le framework y met aussi le savoir, la performance, le
  reporting et les programmes.
- **Nos BC et logiciels** : tpb-business-intelligence (la BI), tpb-tasks (les projets), tpb-megarag (le moteur de l'assistant-dirigeant),
  tpb-etl et les data stacks de chaque client (ils nourrissent la BI), tpb-approval (les décisions d'une personne), tpb-standup (le daily).
- **Le marché** : Tableau, Power BI, Looker ; Asana, Linear, Notion.
- **Aujourd'hui** : le moteur assistant-dirigeant ; le conteneur strategy v2 dans les cinq organisations ; le premier cas de TPB est
  ton CR de la semaine, celui de WGE son CR hebdomadaire.

### Lead marketing

> « certainement le plus fourni […] pour chaque plateforme (Google, socials et youtube, app store, job boards, communities, etc.) On va
> avoir des specificités. On aura soit des sous contenairs soit on reste flat on prefix lead-marketing mais on aura donc seo, aeo, socials
> (publication de contenu, calendrier etc. La crea n'est pas la dedans), funnels etc. C'est pas du tout final […] L'idée c'est ici de
> definir funnel et publier publier publier en gros. Un article, des posts, des comme taires, des videos, il s'agit d'advertiser en organic
> ou paid. »

- **Ce qu'il porte** : définir les funnels, puis publier, en organique ou en payant : SEO, AEO, réseaux sociaux (publication,
  calendrier), funnels (pages, quiz, lead magnets), publicité payante. La création n'y est pas : elle vient du conteneur Création.
- **Nos BC et logiciels** : tpb-martech (les landing pages, l'atlas), tpb-marktech, tpb-ads (la publicité payante), tpb-forms (les
  formulaires et les quiz d'un funnel), tpb-enrichment (l'enrichissement des visiteurs chauds), tpb-scheduler (le calendrier de
  publication, en campagnes).
- **Les missions de l'atlas** : SEO 360°, AEO, Community management, Paid Ads (allocation budgétaire), Veille de niche, Content engine
  strategist, Landing page generator agent, Martech SaaS, Revenue tracking (aussi Strategy).
- **Le marché** : Google Ads, Meta Ads, TikTok Ads ; Semrush, Ahrefs ; Buffer, Hootsuite ; Webflow, Unbounce ; les app stores et les job
  boards comme plateformes.
- **Aujourd'hui** : le conteneur lead-marketing v2 dans quatre organisations ; le skill marketing/paid-ads ; le premier cas de PXP
  est le ROAS réel de la semaine.

### PLG (Product-led growth)

> « c'est tout ce qui est gratuit et lead magnet (samples pour produits physique, free trial pour SaaS) mais pas que. Exemple une agence
> de cold email qui travaille se partie PLG prendrait l'autoGTM de explee […] en free trial pour generer des leads. Le vrai PLG c'est par
> exemple une boite comme git gardian qui scan les vuln publiques de repo github et qui envoie les rrsultats en cold aux entreprises ou y'a
> un probleme : le produit va chercher le client en gros »

- **Ce qu'il porte** : la valeur gratuite (échantillons, essai gratuit, lead magnets), et le produit qui va chercher son client.
- **Nos BC et logiciels** : le moteur autogtm (la version agentique de l'autoGTM d'Explee), COGS en essai gratuit pour TPB,
  tpb-genai-agents pour un conteneur en essai. L'atlas range ce bloc sous « Lead product » : Free trial, Samples, Guides & lead magnets.
- **Le marché** : Explee autoGTM, GitGuardian (l'exemple que tu donnes), les programmes d'échantillons.
- **Aujourd'hui** : le conteneur plg v2 chez TPB et KOMDAN, sans premier cas.

### Offer

> « c'est les offres, comment on package le produit, comment on quote on price, les plans en tiers, les bundles dd produits, les offres
> promotionnelles, c'est souvent le coeur de l'entreprise pour l'offre principal. 100% ce que Hormozi ecrit dans Offers. En terme de
> logiciel ici c'est les checkout page, les webshops, les quoting agent, la creation d'offres asur demande user etc. »

- **Ce qu'il porte** : le package, le devis, le prix, les paliers, les bundles, les promotions ; les pages de paiement, les boutiques en
  ligne, les agents de devis, les offres créées à la demande.
- **Nos BC et logiciels** : tpb-commerce (le BC Pricing, le moteur de devis canonique), tpb-pim (le catalogue produit), tpb-payment (le
  paiement), tpb-billing (la facture qui suit), le générateur de propositions de l'atlas (aussi Lead sales).
- **Le marché** : Shopify (la boutique de PXP), Stripe Checkout, PandaDoc, Qwilr.
- **Aujourd'hui** : le conteneur offer v2 dans quatre organisations ; le skill product/offering.

### Product

> « pas grand chose ici a part pour les SaaS ou on y place le container lié aux roadmaps produit (ne pas confondre product et la FACTORY
> qui genere le produit. Pour un produit physique on va pas forcement trop s'y interessé. Mais cote TPB qui est un SaaS c'est une grosse
> partie, c'est la que vit notre agentic programming factory (le terme factory n'etait pas la au hasard) »

- **Ce qu'il porte** : la roadmap du produit. C'est le domaine du CPO. Le 07/12 : « Factory = CTO Product = CPO ca n'a absolument rien a voir. SaaS ou tout autre entreprise y'a aucun moyen que ca soit la meme chose. »
- **Nos BC et logiciels, chez TPB** : tpb-cogs et tpb-genai-agents (le produit lui-même) ; tpb-telemetry (la santé du produit).
- **Le marché** : Linear, Jira, Productboard.
- **Aujourd'hui** : le conteneur product v2 dans quatre organisations. Le premier cas de
  KOMDAN est le changement de carte d'un restaurant.

### Factory

> Factory = CTO Product = CPO ca n'a absolument rien a voir. SaaS ou tout autre entreprise y'a aucun moyen que ca soit la meme chose.

- **Ce qu'il porte** : l'agentic programming factory, qui fabrique le produit. C'est le domaine du CTO. Il existe quand le produit
  est un logiciel que l'organisation fait elle-même : TPB et KOMDAN ; chez PXP et WGE, la case est vide.
- **Nos BC et logiciels, chez TPB** : tpb-devops, tpb-entropy, tpb-git, tpb-plans et les lignes de l'usine SAST, DAST, AUAT, AVAT, DELIVERY.
- **Aujourd'hui** : le conteneur factory v2 chez TPB et KOMDAN. Le canal de Matthieu au SUPERVISOR est le flux de ce domaine.

### Lead sales

> « cold outreach (multi canal), into auto reply (+ follow ups), puis handover a des sales (ou des agents qui appellent en sdr ou en ae
> pour closer si on est vraiment 100% agentique) mais dans tous les cas y'aura du handover pour closer les gros clients. […] Les feedback
> loops avec la banque de rebuttals etc. […] On vit dans lrm puis crm ici. Dialer aussi quand les humains appellent »

- **Ce qu'il porte** : la prospection multicanale, la réponse automatique et les relances, le passage de main aux commerciaux (toujours
  pour les gros clients), les agents SDR et AE, la boucle de feedback et sa banque d'objections.
- **Nos BC et logiciels** : tpb-lrm (le lead), puis tpb-crm (le deal), tpb-dialer (l'appel d'un humain), tpb-sales (l'option CRM pour un
  client sans HubSpot ni Pipedrive), tpb-enrichment, tpb-mailinfra et tpb-email-service (l'infrastructure d'envoi), tpb-calendar (le
  rendez-vous).
- **Les missions de l'atlas** : Cold outbound agency, LRM SaaS, Assistant SDR, Assistant AE, Dialer, CRM hygiene (aussi Customer sales).
- **Le marché** : HubSpot (WGE), Pipedrive, lemlist, Instantly, Aircall ; Flowd, l'agence de cold email de WGE.
- **Aujourd'hui** : les moteurs autogtm, lrm-assistant et auto-reply ; wonder-grip-europe-auto-reply v12 ; les skills
  sales/lead-sales, leads-engine, cold-email-agency.

### Self-delivery

> « simple des articles pour faciliter l'on boarding et des sequences d'emails d'on boarding, suivi de commandes etc pour produits
> physique (wge et pxp) »

> 07/12 : « oui self delivery j'ai manqué de dire que c'est tout ce qui est on boarding automatisé 1:many […] En gros c'est la phase
> de setup qu'on productise. »

- **Ce qu'il porte** : l'onboarding automatisé, en un à plusieurs : la phase de setup qu'on productise. On le fait d'abord en
  agentique, dans un conteneur, puis dans le logiciel, où le client se configure seul. L'exemple est le skill hub d'onboarding de TPB.
  La mise en route personnalisée, client par client, et le suivi de commande vivent dans Delivery. Pour un produit physique, la case
  est presque vide.
- **Nos BC et logiciels** : tpb-kms-public (les articles), tpb-scheduler et tpb-email-service (les séquences), tpb-shipping (le statut
  d'un colis).
- **Le marché** : Customer.io, AfterShip, les e-mails de suivi de Shopify.
- **Aujourd'hui** : le conteneur self-delivery v2 dans quatre organisations, sans skill ni premier cas.

### Delivery

> « c'est le lieu de toute le logistique de livraison et suivi de commande pour les » (ta phrase s'arrête là : question F4)

- **Ce qu'il porte** : la logistique de livraison et le suivi de chaque commande, en un à un.
- **Nos BC et logiciels** : tpb-wms, tpb-wms2 et tpb-wms-master-data (l'entrepôt), tpb-inventory, tpb-receiving, tpb-fulfillment,
  tpb-shipping, tpb-returns ; l'EDI de WGE.
- **Les missions de l'atlas** : Logistic manager agent, Stock tracker (et sa version agentique), WMS.
- **Le marché** : les transporteurs (GLS, Geodis pour Guyard), les WMS du marché, les plateformes EDI.
- **Aujourd'hui** : le conteneur delivery v3 dans quatre organisations ; le premier cas de WGE est un échange EDI en échec, vu par
  edi-health-monitor.

### Customer marketing

> « on commence "simple" c'est les newsletter et email campaign (ce que PXP fait avec klaviyo en B2C, WGE commence en account based
> marketing) »

- **Ce qu'il porte** : les newsletters et les campagnes d'e-mails vers les clients ; l'account-based marketing de WGE.
- **Nos BC et logiciels** : tpb-messaging et tpb-email-service (l'envoi), tpb-crm (les segments), tpb-scheduler (les campagnes).
- **Les missions de l'atlas** : Martech CRM manager agency, CRM SaaS.
- **Le marché** : Klaviyo (PXP), HubSpot Marketing (WGE), Brevo, Mailchimp.
- **Aujourd'hui** : le conteneur customer-marketing v2 dans quatre organisations, sans skill ni premier cas.

### Customer sales

> « on vit dans crm et cote agentique c'est un peu comme auto reply l'idée ici et de bien caler des agents pour faire des emails ou
> pousser les sales a contacter les client payant pour faire CARE (check amplify retain expand)..c'est la ou les demandes de temoignages
> sont clés par exemple. Les agents ici suivent les taches du crm et on a des workflow de crm hygiene a caler ici par exemple. »

- **Ce qu'il porte** : CARE en un à un (Check, Retain, Amplify, Expand), les demandes de témoignage, le suivi des tâches du CRM,
  l'hygiène du CRM.
- **Nos BC et logiciels** : tpb-crm, tpb-sales, tpb-dialer, tpb-calendar.
- **Les missions de l'atlas** : Assistant Customer Sales, CRM hygiene & sales automation.
- **Le marché** : HubSpot (WGE), Pipedrive, Gong.
- **Aujourd'hui** : le moteur crm-hygiene (wondergrip-crm-hygiene v32) ; les skills customer-sales, crm-hygiene,
  reassign-account-owners, crm-data-cleanup, hubspot-admin.

### Help center

> « un kms de support, c'est exactement ce qu'on donne a un agent de support comme gorgias en mode lien externe, ca contient des docs
> publiques (partie save) »

- **Ce qu'il porte** : la base de connaissance publique du support, celle qu'on donne en lien externe à un agent de support.
- **Nos BC et logiciels** : tpb-kms-public, tpb-kms.
- **Le marché** : le centre d'aide de Gorgias, Zendesk Guide, Intercom Articles, Notion.
- **Aujourd'hui** : le conteneur help-center v2 dans quatre organisations ; les pages de la boutique de PXP sont déjà dans l'espace de
  son instance support.

### Help desk

> « customer support. Exactement ce que fait gorgias. »

- **Ce qu'il porte** : le support un à un, niveaux 1 à 3 (une question, un problème, un risque de départ).
- **Nos BC et logiciels** : le moteur support de tpb-genai-agents, tpb-messaging (les boîtes, WhatsApp), tpb-commerce et tpb-shipping
  (les actions d'un ticket), tpb-kms (ses guidances). tpb-ticketing est abandonné.
- **Le marché** : Gorgias (PXP), Zendesk, Freshdesk.
- **Aujourd'hui** : project-x-paris-shop en ombre de Gorgias, komdab-help-desk v12 sur WhatsApp ; TPB et WGE n'ont pas d'instance.

### Admin (nouveau)

> « l'admin (communication avec urssaf impots.gouv.fr etc., on melange souvent ca a l'accounting dans la vraie vie dou mon oubli mais en
> realité c'est séparé imagineons tout ce qui est certification ou demande CIR ou statut JEI tout irait la dedans tubvois ?) »

- **Ce qu'il porte** : les échanges avec les administrations (URSSAF, impots.gouv.fr), les certifications, les demandes de CIR, le statut
  JEI.
- **Nos BC et logiciels** : aucun BC dédié. Les skills existants : matthieu-ml-skills/accounting/administratif/handle-administrative-correspondence (ses
  organismes, ses cas) et matthieu-ml-skills/accounting/administratif/follow-companies-accounting-administration (aujourd'hui rangé sous Accounting dans
  la carte).
- **Le marché** : les portails des administrations ; les cabinets de CIR et de JEI.
- **Aujourd'hui** : aucun conteneur.

### Legal (nouveau)

> « Legal aussi j'oubliais (demande dsar qu'on a eu pour wge va la dedans, mais plus couramment tout ce qui est revu de contrat, veille
> reglementaire etc.) »

- **Ce qu'il porte** : les demandes DSAR, la revue de contrats, la veille réglementaire.
- **Nos BC et logiciels** : tpb-dsar (le BC des demandes d'accès aux données). Les skills existants :
  wonder-grip-europe-skills/it-ops/dsar-claim et dsar-laptop-collection (aujourd'hui sous IT ops), les skills de contrat
  des SME (sme-anthropic-skills/knowledge-work-plugins/legal/contracts, sme-alireza-rezvani-skills/risk/regulatory-affairs-head).
- **Le marché** : Ironclad, Juro, Docusign CLM ; les outils de veille réglementaire.
- **Aujourd'hui** : aucun conteneur. La mission DSAR de l'atlas est déjà rangée sous Legal.

### Les fonctions support que tu détailleras

> « Ensuite les fonctions de support je te les detaillerai aussi. »

| Domaine | L'atlas en dit | Nos BC et logiciels | Aujourd'hui |
|---|---|---|---|
| Accounting | « Des comptes fiables pour décider » : comptabilité, recouvrement | tpb-accounting, tpb-billing, tpb-payment ; Pennylane, Qonto | moteur accounting, dans les cinq organisations |
| Finance | « Allouer les moyens. Maîtriser les coûts » : coûts, trésorerie | (pas de BC) ; Agicap | pas de domaine (F14) |
| People | « Recruter. Intégrer. Accompagner » | tpb-ats, tpb-lms, tpb-directory, tpb-scim ; Staff&Go (PXP) | conteneur people v2 |
| Engineering | « Développer et opérer les systèmes » : development, IT ops | tpb-devops, tpb-entropy, tpb-git ; porté par TPB pour WGE, PXP et MML | conteneur engineering v2 chez TPB et KOMDAN |
| IT ops | (dans Engineering pour l'atlas) | tpb-it-ops, tpb-mdm, tpb-fleet (l'accès à distance), tpb-bastion | moteur it-ops v5 |
| Knowledge | « Former, partager, retrouver » | tpb-kms, tpb-lms, tpb-bos-rag | pas de domaine (F14) |
| Training | Formation IA | tpb-lms | pas de domaine (F14) |
| Culture | Identité, progression | (aucun) | pas de domaine (F14) |
| Project management | Suivi des projets, cadrage | tpb-tasks | pas de domaine (F11) |
| Productivity | Assistants personnels, notes | tpb-cogs (le poste d'une personne), tpb-speech-intelligence, tpb-calendar, tpb-standup | le COGS d'une personne est hors domaine |

## 4. Le conteneur Création : une question ouverte

> « Le conteneur crea sera un gros trucs a faire qu'on a commencé (generation de ... tout : presentation, doc, copywriting, video, posts
> reels etc. Les specificités de chaque plateforme feront des skills specifique et la segmentation des marchés selon les agences m'amene a
> penser que plusieurs contenairs peuvent etre utile. Mais c'est pas une ADR figée. Il est possible qu'on decide au cintraire que le format
> on l'abstrait, qu'il s'agit de poster des "ads" dans tous les cas et que ces ads sont des "message". […] un reel une video youtube un
> commentaire reddit au final c'est un message. Vu comme ca c'est possible qu'on fasse qu'un contenair. »

Tranché le 07/12 : tu as répondu « oui » à la question de F2, tpb-messaging portera un reel ou une vidéo comme un message. Création
garde donc un seul conteneur, comme la production le sert. Le tableau garde les deux voies telles que je les avais posées.

| | Plusieurs conteneurs | Un seul conteneur |
|---|---|---|
| L'idée | Un conteneur par segment de marché, comme les agences (vidéo, présentation, copywriting) | Le format est abstrait : une création est une « ad », et une ad est un « message » de tpb-messaging |
| Les spécificités d'une plateforme | Autant de skills qu'il en faut, dans chaque conteneur | Autant de skills qu'il en faut, dans le seul conteneur |
| Ce qui doit exister d'abord | Rien de plus | tpb-messaging doit porter d'autres canaux que l'e-mail et la messagerie instantanée (un reel, une vidéo YouTube, un commentaire Reddit) |
| Le risque | Des étapes en double entre conteneurs (le brief, la charte, la validation) | Un message trop générique pour un montage vidéo |

- **Nos BC et logiciels** : tpb-ai-creative-studio, tpb-slider (les présentations), tpb-showcase ; les skills
  creative-studio/ai-creative-studio, copywriting, founder-content-system, wge-presentation-layouts.
- **Aujourd'hui** : le conteneur studio v2 dans quatre organisations ; le premier cas de WGE est une présentation à sa charte.
- **Ce que je fais en attendant** : rien ne change. Le domaine garde son nom « studio » dans la carte jusqu'à ta décision (F2).

## 5. Qui utilise quoi : nos BC et nos logiciels, par domaine

### Les BC de la plateforme, communs à tous les conteneurs

tpb-bastion (identité, droits, coffre, connexions), tpb-genai-agents (le conteneur lui-même), tpb-scheduler (les campagnes, les séquences,
les exécutions), tpb-kms (les skills, la mémoire, la connaissance), tpb-messaging (les messages entrants et sortants), tpb-telemetry (les
erreurs), tpb-storage (les fichiers), tpb-approval (une décision d'une personne), tpb-sdk et tpb-cli (le seul chemin vers un BC).

### Les BC et les logiciels propres à un domaine

| BC ou logiciel | Domaine principal | Autres domaines qui l'utilisent |
|---|---|---|
| tpb-business-intelligence | Strategy | tous (lecture) |
| tpb-tasks | Strategy | Project management (F11) |
| tpb-megarag (l'assistant-dirigeant) | Strategy | |
| tpb-etl et les data stacks | Strategy | |
| tpb-standup | Productivity | Strategy |
| tpb-martech, tpb-marktech | Lead marketing | |
| tpb-ads | Lead marketing | |
| tpb-forms | Lead marketing | Self-delivery (un questionnaire d'onboarding) |
| tpb-enrichment | Lead sales | Lead marketing |
| tpb-lrm | Lead sales | |
| tpb-crm | Lead sales, Customer sales | Customer marketing |
| tpb-sales | Lead sales, Customer sales | |
| tpb-dialer | Lead sales | Customer sales, People (l'atlas) |
| tpb-mailinfra, tpb-email-service | Lead sales | Customer marketing, Self-delivery |
| tpb-calendar | Productivity | Lead sales, Customer sales |
| tpb-commerce (le BC Pricing) | Offer | Help desk (une commande) |
| tpb-pim | Offer | Delivery |
| tpb-payment | Offer | Accounting |
| tpb-billing | Accounting | Offer |
| tpb-wms, tpb-wms2, tpb-wms-master-data | Delivery | |
| tpb-inventory, tpb-receiving, tpb-fulfillment | Delivery | |
| tpb-shipping | Delivery | Self-delivery, Help desk |
| tpb-returns | Delivery | Help desk |
| tpb-kms-public | Help center | Self-delivery |
| tpb-cogs | Product (le produit de TPB) | Productivity (le poste d'une personne) |
| tpb-devops, tpb-entropy, tpb-git, tpb-plans | Factory | Engineering |
| tpb-accounting | Accounting | |
| tpb-ats | People | |
| tpb-lms | People, Knowledge | Training |
| tpb-directory, tpb-scim | People | IT ops |
| tpb-it-ops, tpb-mdm, tpb-fleet | IT ops | |
| tpb-dsar | Legal | IT ops |
| tpb-speech-intelligence | Productivity | Strategy (les CR) |
| tpb-ai-creative-studio, tpb-slider, tpb-showcase | Création | Lead marketing |
| tpb-bos-rag | Knowledge | |
| Gorgias | Help desk | Help center |
| Klaviyo | Customer marketing | |
| HubSpot | Customer sales, Lead sales | Customer marketing |
| Shopify | Offer | Delivery, Help desk |
| Pennylane, Qonto | Accounting | Finance |
| Agicap | Finance | |
| Explee autoGTM | PLG, Lead sales | |

Sept dépôts n'avaient pas de rôle clair au premier coup d'œil. Je les ai lus (README, CLAUDE.md, MEMORY.md, code d'entrée) :

| Dépôt | Ce qu'il est | Domaine |
|---|---|---|
| tpb-sphere-grid | La roadmap de TPB en « sphere grid » : des projets par zone et par funnel, chacun avec ses skills, outcomes et milestones | Strategy |
| tpb-roadmap-fiches | Les fiches projets de The Perfect Business, priorisées pour Wonder Grip (PA00 à PA08) | Strategy (WGE) |
| tpb-repository | Le BC repository : une abstraction des dépôts git de plusieurs fournisseurs, en passthrough vers UnifiedTo, sans stockage | Engineering (et la factory de TPB) |
| tpb-bos | Les scripts qui créent, tiennent et synchronisent le workspace BOS de plusieurs organisations | Plateforme (le poste de l'agentic factory) |
| tpb-os-automations | L'implémentation macOS de tpb-computer-use (AX, Quartz) et le MCP macOS des menus et des fenêtres | Plateforme (les mains d'un agent sur un poste) |
| tpb-labs | Une bibliothèque de commandes et des recherches d'architecture archivées (_archive, tpb-core) | Plateforme, en archive |
| tpb-api-broker | Un Worker squelette : chaque route répond 501 (/oauth, /passthrough, /token sont prévues, aucun contrôleur n'existe) | Plateforme (aujourd'hui, les connexions vivent au bastion) |

Aucun de ces sept dépôts n'est le logiciel propre d'un domaine du funnel. Deux nourrissent Strategy, un Engineering ; les quatre autres
sont la plateforme.

## 6. Les frontières et les funnels, tranchés le 07/12

Ta réponse du 07/12 à 01:53 UTC tranche F1, F2, F6 et F7. F3 à F5 étaient ma compréhension, pas des questions. Les autres sont
tranchées avec tes mots et le framework, dans [le flux tracé](https://github.com/the-play-button/tpb-plans/blob/main/cross-repo/2026-12-06_les-containers-par-organisation-container-supervisor-humain/for_user/2026-12-06_le-flux-trace-la-trace-d-un-ticket-chez-les-agents-polymorphes-et-la-capitalisation-progressive.md). La colonne de droite dit ce qui est décidé.

| # | La question | Ma recommandation |
|---|---|---|
| F1 | **Lead marketing : un conteneur, ou un par plateforme ?** | Tes mots : un conteneur porte autant de skills qu'il en faut, sans règle « un skill par plateforme ». Lead marketing garde un conteneur par organisation ; ton détail fixera sa forme |
| F2 | **Création : un conteneur ou plusieurs ?** (partie 4) | Tes mots : oui, tpb-messaging porte tout format comme un message. Création garde un seul conteneur |
| F3 | **Où vit le travail de livraison : Delivery ou Product ?** Le framework dit Product (Delivery = les communications) ; ton message dit Delivery | Ton message : toute la logistique vit dans Delivery, et Product reste la roadmap. Le framework se corrige sur ce point si tu confirmes |
| F4 | **Ta phrase sur Delivery s'arrête** : « suivi de commande pour les… » | Je lis « pour les produits physiques (WGE, PXP) », comme pour Self-delivery |
| F5 | **Le suivi de commande est dans Self-delivery et dans Delivery** | Self-delivery = le suivi en un à plusieurs (une page, un e-mail automatique) ; Delivery = le suivi en un à un (un message personnel à chaque étape, une exception de transport) |
| F6 | **Les articles d'onboarding : Self-delivery ou Help center ?** | Tes mots : Self-delivery est l'onboarding automatisé 1:many, la phase de setup qu'on productise ; la mise en route personnalisée est du Delivery |
| F7 | **Product et Factory chez TPB** : le domaine factory existe à part (the-play-button-factory, komdan-factory) | Tes mots : Factory, c'est le CTO ; Product, c'est le CPO. Deux domaines séparés : aucune fusion |
| F8 | **Engineering et IT ops** : l'atlas met IT ops dans Engineering ; la carte en fait deux domaines | Deux conteneurs : Engineering fait le logiciel (porté par TPB pour WGE, PXP et MML) ; IT ops tient le parc et les accès de chaque organisation |
| F9 | **Le devis : Offer ou Lead sales ?** (l'atlas range le générateur de propositions dans les deux) | Le moteur de devis vit dans Offer (tpb-commerce) ; Lead sales l'appelle pendant un deal |
| F10 | **PLG qui va chercher son client** (l'exemple de GitGuardian) : qui envoie le cold ? | PLG produit la valeur gratuite (le scan, l'échantillon, l'essai) ; l'envoi passe par Lead sales, son LRM et sa boucle de feedback |
| F11 | **TPB Tasks : Strategy ou Project management ?** | Strategy, selon tes mots ; Project management n'est pas un conteneur à part |
| F12 | **Admin et Accounting : où va une déclaration fiscale ?** | Accounting calcule (la TVA, la liasse) ; Admin échange avec l'administration (le dépôt sur impots.gouv.fr, un courrier de l'URSSAF, le CIR, le JEI) |
| F13 | **Legal et IT ops : la DSAR de WGE** (ses skills sont rangés sous IT ops) | Legal tient la demande et sa réponse ; IT ops fait la collecte technique (le portable, les boîtes) quand Legal la demande |
| F14 | **Quelles fonctions support deviennent des conteneurs ?** L'atlas en a dix ; la carte en a cinq | Un conteneur pour Accounting, Admin, Legal, People, Engineering, IT ops. Finance entre dans Accounting tant qu'il n'a pas de cas à lui. Knowledge, Training et Culture entrent dans People. Productivity reste le COGS d'une personne |
| F15 | **Lead sales vers Customer sales : quand un lead devient-il client ?** | À l'offre acceptée, comme le dit le framework : le lead quitte tpb-lrm, le client vit dans tpb-crm |
| F16 | **Les cinq cibles** : un candidat (Workers) ou un partenaire a-t-il son propre funnel de conteneurs ? | People tient tout le funnel des Workers (le recrutement est son « lead sales ») ; Strategy tient les Partners (le skill strategy/partnerships y est déjà) ; les Externs vont à la fonction qui les achète |
| F17 | **Sept dépôts sans rôle clair** (partie 5) | Tranchée par lecture le 06/12 à 23:55 UTC : le tableau de la partie 5 dit le rôle et le domaine de chacun. Une seule question reste : tpb-api-broker, squelette sans contrôleur, doit-il vivre, ou les connexions restent-elles au bastion ? |

## 7. Ce qui change dans la carte des conteneurs

- **La carte des conteneurs reçoit Admin et Legal**, avec leurs skills existants. Leurs conteneurs sont vides : aucune instance n'est
  créée. La carte est régénérée depuis la production.
- **Le skill follow-companies-accounting-administration passe d'Accounting à Admin**, selon tes mots (« en realité c'est séparé »).
- **Les skills DSAR de WGE sont aussi cités par Legal** ; ils restent dans le dossier IT ops de WGE (F13).
- **Factory, Studio et les fonctions support gardent leur place** : ta réponse du 07/12 le confirme (F2, F7), et F14 suit ta liste.
- **Le chapitre de la masterclass (partie 2 : le framework et ses domaines) part de ce document.** Il enseigne tes mots et les
  décisions du 07/12.
