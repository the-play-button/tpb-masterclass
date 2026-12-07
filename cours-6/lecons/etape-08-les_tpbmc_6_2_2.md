# Les huit domaines du parcours du client

Le funnel du cours 1 a quatre étages, et chaque étage a ses deux modes. Cela fait **huit domaines**, un par équipe du parcours du client. Voici ce que chacun porte, dans les mots de Matthieu, et ce qu'il remplace sur le marché.

## SEEQDEA : les leads

- **Lead marketing** (un à plusieurs). Matthieu : « L'idée c'est ici de definir funnel et publier publier publier en gros. Un article, des posts, des comme taires, des videos, il s'agit d'advertiser en organic ou paid. » Il porte le SEO, l'AEO, les réseaux sociaux, les pages de funnel et la publicité payante. La création des contenus n'y est pas : elle vient du domaine Création. Nos logiciels : tpb-martech, tpb-ads, tpb-forms. Le marché : Google Ads, Meta Ads, Semrush, Buffer.
- **Lead sales** (un à un). Matthieu : « cold outreach (multi canal), into auto reply (+ follow ups), puis handover a des sales ». Il porte la prospection, la réponse automatique, les relances et le passage de main à un commercial, toujours pour les gros clients. Nos logiciels : tpb-lrm pour le lead, puis tpb-crm pour le deal, tpb-dialer pour l'appel d'un humain. Le marché : HubSpot, lemlist, Aircall.

## L : livrer

- **Self-delivery** (un à plusieurs). Matthieu, le 7 décembre : « tout ce qui est on boarding automatisé 1:many » ; « En gros c'est la phase de setup qu'on productise ». On la fait d'abord en agentique, dans le conteneur agentique Self-delivery, pour absorber les erreurs qu'on ne peut pas anticiper. Elle passe ensuite dans le logiciel, et le client se configure seul. L'exemple de TPB est son skill hub d'onboarding : un sous-skill par profil, qui donne les accès sans envoyer aucun e-mail. Pour un produit physique, Matthieu a écrit le 7 décembre que la case est vide.
- **Delivery** (un à un). Matthieu : « c'est le lieu de toute le logistique de livraison et suivi de commande ». Il porte aussi la mise en route faite en agentique et personnalisée, comme le ferait un humain : une séquence d'e-mails d'onboarding personnalisée, par exemple. Nos logiciels : tpb-wms, tpb-inventory, tpb-fulfillment, tpb-shipping, tpb-returns, et l'EDI de WGE. Le marché : les transporteurs, les WMS, les plateformes EDI.

## CARE : les clients

- **Customer marketing** (un à plusieurs). Matthieu : « on commence "simple" c'est les newsletter et email campaign (ce que PXP fait avec klaviyo en B2C, WGE commence en account based marketing) ». Nos logiciels : tpb-messaging, tpb-crm pour les segments, tpb-scheduler. Le marché : Klaviyo, Brevo.
- **Customer sales** (un à un). Matthieu : « on vit dans crm […] pousser les sales a contacter les client payant pour faire CARE ». Il porte les demandes de témoignage, le suivi des tâches du CRM et son hygiène. Nos logiciels : tpb-crm, tpb-sales, tpb-dialer. Le marché : HubSpot, Gong.

## SAVE : le support

- **Help center** (un à plusieurs). Matthieu : « un kms de support, c'est exactement ce qu'on donne a un agent de support comme gorgias en mode lien externe ». Nos logiciels : tpb-kms-public. Le marché : le centre d'aide de Gorgias, Zendesk Guide.
- **Help desk** (un à un). Matthieu : « customer support. Exactement ce que fait gorgias. » Notre moteur : support, dans tpb-genai-agents. Le marché : Gorgias, Zendesk. C'est le domaine qui a donné la règle de la leçon 1.

## Trois frontières à connaître

Ces frontières sont décidées depuis le 7 décembre 2026 ([le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), partie « Les domaines où le tri remet un message ») :

- **Le suivi de commande** vit dans Delivery, même quand il est automatique : pour un produit physique, Matthieu dit que la case Self-delivery est vide.
- **Self-delivery ou Delivery** : un parcours automatique pour tous les clients est du Self-delivery ; une mise en route personnalisée, client par client, est du Delivery.
- **Quand un lead devient client** : à l'offre acceptée, comme le dit le framework. Le lead quitte tpb-lrm, et le client vit dans tpb-crm.

## À retenir

- Quatre étages du funnel, deux modes par étage : huit domaines.
- Le conteneur agentique de chaque domaine remplace un logiciel du marché que le client connaît déjà.
- Le mode départage deux domaines voisins : un à plusieurs, ou un à un.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3.
