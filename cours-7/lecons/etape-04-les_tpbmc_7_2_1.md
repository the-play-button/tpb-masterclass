# Ce que le conteneur fait seul : le tri, l'intention, la procédure

**Ce que tu sauras faire.** Suivre un message depuis son arrivée dans un conteneur jusqu'à sa réponse, quand le conteneur sait le traiter. Nommer chaque étape, ce qu'elle lit, ce qu'elle écrit, et si elle appelle un modèle. Dire à quel moment le conteneur décide qu'il ne sait pas, et ce qui déclenche alors le handover.

**Pourquoi chez un client.** Le client paie un conteneur pour qu'il traite seul la plus grande part de ses cas. Il veut savoir ce qui se passe à l'intérieur, et pourquoi un cas sort. Un FDE qui sait dérouler le chemin d'un message montre où le conteneur gagne du temps, où il coûte, et où il passe la main. Il peut aussi lire une trace de cas et dire à quelle étape un défaut est né.

<!-- schéma : le-traitement-monte | Le traitement monte : un message entre dans le conteneur (tri, intention, séquence, agent Sonnet) ; ce que le conteneur ne sait pas faire part en trace handover vers la factory miroir de son organisation et de son domaine, que le SUPERVISOR route ; ce qu'une personne doit décider part en carte vers l'approver dans TPB Approvals -->

## Le chemin d'un message, étape par étape

Prenons un message réel du support d'une marque de mode : une cliente écrit que sa commande n'est pas arrivée et demande où elle en est.

**1. L'entrée.** Le message arrive par une boîte de messagerie (un e-mail, une conversation, un formulaire). La campagne de l'instance a un déclencheur sur cet événement. Le déclencheur porte une clé de dédoublonnage : un même message reçu deux fois ne lance qu'une exécution.

**2. Le tri, sans modèle.** La séquence commence par des étapes déterministes. Elles filtrent ce qui n'est pas un cas (une réponse automatique, une publicité, un accusé de lecture). Elles retrouvent la cliente et ses commandes dans les données du client. Elles regroupent un message avec la conversation à laquelle il répond. Aucune de ces étapes n'appelle un grand modèle : ce sont des règles et des lectures.

**3. L'intention.** Le conteneur reconnaît ce que demande le message dans le catalogue d'intentions du domaine : ici `order::where_is_my_order`. Un petit modèle peut aider à classer, mais la liste des intentions est fermée et connue. Le résultat est écrit sur la trace : `detectedIntent`.

**4. Le lien de l'intention.** L'organisation a décidé, pour chaque intention, ce qu'elle en fait. Ce choix vit dans un `IntentLink` : `linked` (un skill de l'instance la sert), `not_linked` (aucun choix encore) ou `handover` (cette intention part toujours à la factory miroir). Ici, l'intention est liée au skill « suivre une commande ».

**5. La procédure.** Le skill tourne sous un modèle non frontière (Sonnet). Il est fin : il lit la commande que le tri a déjà trouvée, appelle l'action « lire le suivi du transporteur », et rédige la réponse avec le ton de la marque. Une action peut demander une confirmation avant de partir (par exemple un remboursement au-dessus d'un montant) : on le verra en partie 6.

**6. La réponse et la trace.** La réponse part, ou attend en brouillon selon la phase de l'instance (`dry-run`, `draft` ou `live`). Le conteneur écrit une **trace de cas**, une seule fois : l'intention, les étapes, les ressources lues, les actions appelées, le coût, et l'issue (`answered`, `executed_action`, `closed`…).

## Le coût de ce chemin

Le cours 6 a mesuré le coût d'un ticket des deux côtés. Un ticket traité dans le conteneur coûte de l'ordre de 0,14 $ : des étapes sans modèle, puis un agent Sonnet court. Le même ticket traité par la factory coûte une médiane de l'ordre de 18 $ : un agent Opus qui lit, cherche, essaie et écrit. C'est un rapport de plus de cent. Chaque cas que le conteneur sait faire seul est donc un cas que le client paie cent fois moins cher.

## Le moment où le conteneur ne sait pas

Le conteneur ne force jamais un cas qu'il ne sait pas traiter. Il passe la main dès qu'une de ces situations arrive :

| Classe | Ce qui manque | Exemple |
|---|---|---|
| `no_procedure` | aucun skill de l'instance ne sert l'intention | une demande de privatisation dans un conteneur de restauration qui ne sert que les réservations |
| `missing_capability` | l'action existe, mais pas l'outil qui la fait | annuler une expédition chez un transporteur sans API d'annulation |
| `missing_access` | l'outil existe, mais l'instance n'a pas la connexion ou le droit | lire une facture dans un logiciel de comptabilité non connecté |
| `out_of_policy` | une règle de l'organisation interdit le geste | un remboursement au-delà du plafond fixé |
| `low_confidence` | le conteneur doute de sa lecture | deux commandes possibles pour la même cliente |
| `human_only` | le cas demande une personne, par nature | une plainte qui menace d'une action en justice |

La classe est écrite sur la trace avec une phrase libre qui dit pourquoi. C'est le début du handover, la leçon suivante.

## L'alternative, et son coût

On pourrait laisser l'agent du conteneur « essayer quand même » avec un grand modèle quand il ne sait pas. Le cas serait parfois résolu. Mais on paierait le prix de la factory dans le conteneur, sans la factory qui apprend : le même cas reviendrait demain, au même prix. Passer la main, c'est accepter de payer une fois le prix fort pour ne plus le payer ensuite.

## Exercice

Une cliente écrit : « Je veux échanger ma veste contre la taille au-dessus, et je l'ai déjà portée une fois. » Le conteneur a un skill d'échange, et l'organisation interdit l'échange d'un article porté.

1. Écris les étapes du chemin jusqu'à la décision.
2. Dis si le conteneur répond seul ou passe la main, et avec quelle classe.
3. Écris la phrase que porte la trace.
