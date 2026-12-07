# Le conteneur agentique Product de TPB tient la roadmap

Un client ne décide pas du produit. Il peut demander une capacité, et cette demande a un chemin précis.

## Qui possède quoi

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur et ses versions | TPB | Rien : une version nouvelle atteint son instance par adoption (décision R5) |
| La roadmap | TPB, et Matthieu seul pour son contenu | Demander une capacité, voir l'état de sa demande |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur |
| L'espace de skills de son organisation | Le client | Écrire, épingler, retirer ses skills |

## L'agent de roadmap

Le conteneur agentique **Product** de TPB (l'instance du moteur product dans l'organisation TPB) porte un agent final dédié : l'**agent de roadmap**. Cet agent reçoit chaque demande de capacité d'un client. L'instance existe déjà, en `dry-run`.

Je recommande (décision R3) qu'il avance un élément sans Matthieu seulement quand quatre conditions tiennent ensemble :

1. l'élément est déjà dans la roadmap ;
2. son design porte la validation de Matthieu ;
3. son coût estimé tient dans l'enveloppe (sous 50 $) ;
4. le gel de l'usine n'est pas posé.

Alors il écrit sa décision et passe la main au SUPERVISOR, qui ouvre la voie de développement. Le client entend : « C'est prévu. Nous l'avançons pour toi. » Sinon, l'agent écrit une carte produit à Matthieu, et le client entend : « J'ai transmis ta demande à l'équipe produit. »

L'agent ne lance jamais lui-même le développement : le logiciel ne lance jamais l'agentique (doctrine § 13).

## Où vit la roadmap

Je recommande le BC tasks (décision R1) : un projet de roadmap et ses livrables, déjà sur l'ERD du RDD. Le marché a ses éditeurs (Linear, Productboard) derrière la même API.

## Un passage de main va où sa cause le dit

Je recommande une destination par cause (décision R2) :

| Cause | Où il va |
|---|---|
| Le moteur ne sait pas faire | L'agent de roadmap, dans le conteneur Product de TPB |
| L'instance n'a pas la procédure | Une amélioration de sa configuration, décidée par le client |
| Une connexion ou un droit manque | Une demande de consentement à son titulaire |
| Hors de la politique, ou réservé à un humain | Le rôle superviseur de l'instance |
| L'agent n'est pas sûr de lui | Le SUPERVISOR, puis Matthieu |

## Factory et Product, deux domaines

Matthieu, le 7 décembre 2026 : « Factory = CTO Product = CPO ca n'a absolument rien a voir. SaaS ou tout autre entreprise y'a aucun moyen que ca soit la meme chose. »

- Product tient la roadmap : c'est là que vit l'agent de roadmap.
- Factory fabrique le produit : c'est là que vit l'agentic programming factory, et le canal de Matthieu au SUPERVISOR en est le flux.

## À retenir

- Le client règle ses instances et ses skills. TPB seul décide des moteurs et de la roadmap.
- L'agent de roadmap, un agent final du conteneur agentique Product de TPB, reçoit chaque demande de capacité.
- Un passage de main va où sa cause le dit.

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), parties « Ce que nous vendons » et « La roadmap et son agent » ; [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), les décisions du 7 décembre.
