# Les huit domaines du parcours du client

Le funnel du cours 1 a quatre étages, et chaque étage a ses deux modes. Cela fait **huit domaines**, un par équipe du parcours du client. Voici ce que chacun porte, dans les mots de Matthieu, et ce qu'il remplace sur le marché.

## SEEQDEA : les leads

- **Lead marketing** (un à plusieurs). Matthieu : « L'idée c'est ici de definir funnel et publier publier publier en gros. Un article, des posts, des comme taires, des videos, il s'agit d'advertiser en organic ou paid. » Il porte le SEO, l'AEO, les réseaux sociaux, les pages de funnel et la publicité payante. La création des contenus n'y est pas : elle vient du domaine Création. Nos logiciels : tpb-martech, tpb-ads, tpb-forms. Le marché : Google Ads, Meta Ads, Semrush, Buffer.
- **Lead sales** (un à un). Matthieu : « cold outreach (multi canal), into auto reply (+ follow ups), puis handover a des sales ». Il porte la prospection, la réponse automatique, les relances et le passage de main à un commercial, toujours pour les gros clients. Nos logiciels : tpb-lrm pour le lead, puis tpb-crm pour le deal, tpb-dialer pour l'appel d'un humain. Le marché : HubSpot, lemlist, Aircall.

## L : livrer

- **Self-delivery** (un à plusieurs). Matthieu : « simple des articles pour faciliter l'on boarding et des sequences d'emails d'on boarding, suivi de commandes etc pour produits physique ». Nos logiciels : tpb-scheduler et tpb-email-service pour les séquences, tpb-shipping pour le statut d'un colis. Le marché : Customer.io, AfterShip.
- **Delivery** (un à un). Matthieu : « c'est le lieu de toute le logistique de livraison et suivi de commande ». Nos logiciels : tpb-wms, tpb-inventory, tpb-fulfillment, tpb-shipping, tpb-returns, et l'EDI de WGE. Le marché : les transporteurs, les WMS, les plateformes EDI.

## CARE : les clients

- **Customer marketing** (un à plusieurs). Matthieu : « on commence "simple" c'est les newsletter et email campaign (ce que PXP fait avec klaviyo en B2C, WGE commence en account based marketing) ». Nos logiciels : tpb-messaging, tpb-crm pour les segments, tpb-scheduler. Le marché : Klaviyo, Brevo.
- **Customer sales** (un à un). Matthieu : « on vit dans crm […] pousser les sales a contacter les client payant pour faire CARE ». Il porte les demandes de témoignage, le suivi des tâches du CRM et son hygiène. Nos logiciels : tpb-crm, tpb-sales, tpb-dialer. Le marché : HubSpot, Gong.

## SAVE : le support

- **Help center** (un à plusieurs). Matthieu : « un kms de support, c'est exactement ce qu'on donne a un agent de support comme gorgias en mode lien externe ». Nos logiciels : tpb-kms-public. Le marché : le centre d'aide de Gorgias, Zendesk Guide.
- **Help desk** (un à un). Matthieu : « customer support. Exactement ce que fait gorgias. » Notre moteur : support, dans tpb-genai-agents. Le marché : Gorgias, Zendesk. C'est le domaine qui a donné la règle de la leçon 1.

## Trois frontières à connaître

Ces frontières sont des recommandations, pas encore des décisions (leçon 6) :

- **Le suivi de commande** est dans Self-delivery et dans Delivery. Je recommande : Self-delivery fait le suivi pour tous (une page, un e-mail automatique) ; Delivery traite une commande (une exception de transport, un message personnel). C'est F5.
- **Les articles d'onboarding** : je recommande une seule source. Help center tient les articles ; Self-delivery tient les séquences qui y renvoient. C'est F6.
- **Quand un lead devient client** : je recommande « à l'offre acceptée », comme le dit le framework. Le lead quitte tpb-lrm, et le client vit dans tpb-crm. C'est F15.

## À retenir

- Quatre étages du funnel, deux modes par étage : huit domaines.
- Chaque domaine remplace un logiciel du marché que le client connaît déjà.
- Le mode départage deux domaines voisins : un à plusieurs, ou un à un.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3.
