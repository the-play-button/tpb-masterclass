# Le container Product de TPB tient la roadmap

Un client ne décide pas du produit. Il peut demander une capacité, et cette demande a un chemin précis.

## Qui possède quoi

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur et ses versions | TPB | Rien : il reçoit les versions |
| La roadmap | TPB, et Matthieu seul pour son contenu | Demander une capacité, voir l'état de sa demande |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur |
| L'espace de skills de son organisation | Le client | Écrire, épingler, retirer ses skills |

## L'agent de roadmap

Le conteneur **Product** de TPB a un agent dédié. Il reçoit chaque demande de capacité d'un client. Ce conteneur existe déjà, en dry-run.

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

## La factory vit dans Product

Matthieu, le 6 décembre 2026 : « cote TPB qui est un SaaS c'est une grosse partie, c'est la que vit notre agentic programming factory ». Aujourd'hui, la factory de TPB est encore un domaine à part. Je recommande de la fondre dans le conteneur Product (F7). La fusion est prête et attend sa réponse.

## À retenir

- Le client règle ses instances et ses skills. TPB seul décide des moteurs et de la roadmap.
- L'agent de roadmap du conteneur Product reçoit chaque demande de capacité.
- Un passage de main va où sa cause le dit.

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), parties « Ce que nous vendons » et « La roadmap et son agent » ; [l'étude « Un conteneur par domaine »](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md), F7.
