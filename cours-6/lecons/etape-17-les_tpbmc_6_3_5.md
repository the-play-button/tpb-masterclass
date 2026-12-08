# Le conteneur agentique Product de TPB tient la roadmap

**Ce que tu sauras faire.** Dire ce qu'un client règle lui-même et ce que TPB seul décide. Suivre une demande de capacité jusqu'à l'agent de roadmap. Envoyer un passage de main à la destination de sa cause.

**Pourquoi chez un client.** Un client te dira : « il me faut cette fonction ». Tu dois savoir si tu peux la lui donner tout de suite (un réglage, un skill de son espace), ou si elle passe par la roadmap de TPB. Une promesse faite sans ce chemin est une promesse que personne ne tient.

## Qui possède quoi

| Couche | Qui la possède | Ce que le client peut faire |
|---|---|---|
| Le moteur et ses versions | TPB | Rien : une version nouvelle atteint son instance par adoption |
| La roadmap | TPB, et Matthieu seul pour son contenu | Demander une capacité, voir l'état de sa demande |
| La configuration de son instance | Le client | Tout, dans le contrat de réglages du moteur |
| L'espace de skills de son organisation | Le client | Écrire, épingler, retirer ses skills |

## L'agent de roadmap

Le conteneur agentique **Product** de TPB (l'instance du moteur product dans l'organisation TPB) porte un agent final dédié : l'**agent de roadmap**. Cet agent reçoit chaque demande de capacité d'un client. L'instance existe déjà, en `dry-run`.

Dans la cible, il avance un élément sans Matthieu seulement quand quatre conditions tiennent ensemble :

1. l'élément est déjà dans la roadmap ;
2. son design porte la validation de Matthieu ;
3. son coût estimé tient dans l'enveloppe (sous 50 $) ;
4. le gel de l'usine n'est pas posé.

Alors il écrit sa décision et passe la main au SUPERVISOR, qui ouvre la voie de développement. Le client entend : « C'est prévu. Nous l'avançons pour toi. » Sinon, l'agent écrit une carte produit à Matthieu, et le client entend : « J'ai transmis ta demande à l'équipe produit. »

L'agent ne lance jamais lui-même le développement : le logiciel ne lance jamais l'agentique (doctrine § 13).

## Où vit la roadmap

La roadmap vit dans le BC tasks : un projet de roadmap et ses livrables, déjà sur l'ERD du RDD. Le marché a ses éditeurs (Linear, Productboard) derrière la même API.

## Un passage de main va où sa cause le dit

| Cause | Où il va |
|---|---|
| Le moteur ne sait pas faire | L'agent de roadmap, dans le conteneur Product de TPB |
| L'instance n'a pas la procédure | Une amélioration de sa configuration, décidée par le client |
| Une connexion ou un droit manque | Une demande de consentement à son titulaire |
| Hors de la politique, ou réservé à un humain | Le rôle superviseur de l'instance |
| L'agent n'est pas sûr de lui | Le SUPERVISOR, puis Matthieu |

## Factory et Product, deux domaines

Matthieu : « Factory = CTO Product = CPO ca n'a absolument rien a voir. SaaS ou tout autre entreprise y'a aucun moyen que ca soit la meme chose. »

- Product tient la roadmap : c'est là que vit l'agent de roadmap.
- Factory fabrique le produit : c'est là que vit l'agentic programming factory, et le canal de Matthieu au SUPERVISOR en est le flux.

## Exemple : une demande de Julien

Julien demande le suivi des retards de ses fournisseurs chaque lundi. Son conteneur Delivery n'a pas de séquence pour cela : le moteur ne sait pas faire. Le passage de main va à l'agent de roadmap. L'élément n'est pas dans la roadmap : l'agent écrit une carte produit à Matthieu, et Julien entend « J'ai transmis ta demande à l'équipe produit. » Si Julien avait seulement voulu changer l'heure d'envoi d'un rapport qui existe, c'était un réglage de son instance, sans roadmap.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| TPB seul possède les moteurs ; une version atteint l'instance par adoption | Chaque client modifie le moteur de son instance | Un moteur commun s'améliore pour tous, et une adoption se fait quand le client est prêt. Le coût : un client attend la roadmap pour une capacité nouvelle. |
| L'agent de roadmap avance seul sous quatre conditions | Matthieu valide chaque demande | Les cas déjà décidés et peu chers avancent sans attendre. Le coût : quatre conditions à vérifier, et une enveloppe de 50 $ à tenir. |
| La roadmap dans le BC tasks | Un outil à part, ou un document | La roadmap vit sur l'ERD du RDD, et un éditeur du marché peut la porter demain. Le coût : le BC tasks doit savoir porter un projet de roadmap. |
| Une destination par cause de passage de main | Tout passage de main va au SUPERVISOR | Chaque cause a déjà son titulaire ; le SUPERVISOR ne garde que le doute. Le coût : l'agent doit nommer la cause de son passage de main. |

## Exercice

Pour chacun de ces passages de main, dis où il va : « je n'ai pas le droit de lire la boîte comptable » ; « le client demande un remboursement au-delà de la politique » ; « aucun moteur ne sait importer ce format de fichier ».

## À retenir

- Le client règle ses instances et ses skills. TPB seul décide des moteurs et de la roadmap.
- L'agent de roadmap, un agent final du conteneur agentique Product de TPB, reçoit chaque demande de capacité.
- Un passage de main va où sa cause le dit.

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), parties « Ce que nous vendons » et « La roadmap et son agent » ; [le flux tracé](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/2-flux-trace.md), les frontières décidées.
