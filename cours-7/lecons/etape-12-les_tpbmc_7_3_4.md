# Exercice : décider où vit un travail, et ce qui descend

**Ce que tu sauras faire.** Placer un travail réel dans l'écosystème : dans le conteneur, dans la factory miroir, ou chez une personne. Pour un travail qui descend, choisir son niveau (configuration ou moteur) et sa forme (procédure, action, guidance, workflow). Justifier chaque choix par la répétition, le coût et le risque.

**Pourquoi chez un client.** Pendant l'installation et pendant chaque revue, le client te demande : « est-ce que l'agent peut faire ça ? ». La bonne réponse n'est ni oui ni non. C'est : « aujourd'hui, ça vit à tel endroit ; voici quand et comment ça descendra ». Cet exercice t'entraîne à donner cette réponse avec des faits.

## La grille de décision

Pour chaque travail, pose quatre questions dans l'ordre.

1. **Est-ce que le travail demande une personne par nature ?** Une menace juridique, une décision de direction, un geste sans précédent qui engage l'organisation. Si oui, il monte jusqu'à l'approver, quelle que soit sa fréquence.
2. **Est-ce qu'il se répète ?** Compte dans les traces : combien de fois par semaine, avec la même intention et la même classe. Un cas rare reste dans la factory.
3. **Est-ce que l'erreur se reprend ?** Une réponse de suivi de commande fausse se corrige par un second message. Un virement fait au mauvais compte ne se reprend pas. Plus l'erreur coûte, plus la preuve doit être longue avant la descente.
4. **Pour qui vaut-il ?** Pour toutes les organisations du domaine : le moteur. Pour une seule : sa configuration.

## Les situations

**A.** Un conteneur de support reçoit chaque jour une dizaine de demandes de copie de facture. La factory miroir les traite toutes seule (`done_alone`) : elle lit la commande, télécharge la facture dans la boutique et la renvoie.

**B.** Un conteneur de comptabilité voit arriver chaque mois la même facture d'électricité. L'approver corrige chaque fois le compte proposé : 606100 au lieu de 606300.

**C.** Un conteneur de recouvrement doit, une fois par an, préparer le dossier d'un débiteur pour un huissier.

**D.** Dans tous les conteneurs de support des marques de mode, la factory traite chaque semaine des demandes « je n'ai reçu qu'une partie de ma commande ». Elle lit le suivi de chaque colis, voit qu'un colis est encore en transit, et l'explique.

**E.** Une organisation demande que son conteneur réponde aux avis négatifs publiés sur les plateformes d'avis, en son nom, sans validation.

## Corrigé

**A.** Répété, sans risque, et la factory le fait seule : il descend. Si la boutique est la même plateforme pour plusieurs organisations, c'est le niveau `engine` : une action « envoyer une copie de facture » et une procédure liée à l'intention `order::invoice_copy`. Sinon, `configuration`. Forme : une procédure servie par un agent Sonnet, ou un flow sans modèle si la réponse est toujours la même.

**B.** Répété, une seule organisation, une correction de l'approver : c'est une amélioration de `configuration`, sous forme de règle de l'organisation (« ce fournisseur prend le compte 606100 »). Ce n'est pas le moteur : le plan de comptes est propre à l'organisation.

**C.** Rare, lourd, et qui engage l'organisation : il reste dans la factory, et l'envoi passe par l'approver. Écrire une procédure pour un cas annuel coûterait plus que le cas. La factory peut utiliser une playlist pour assembler le dossier pièce par pièce.

**D.** Répété dans plusieurs organisations du même domaine : niveau `engine`. La forme est une procédure « commande partielle » liée à une intention neuve du catalogue, avec l'action de lecture du suivi par colis. Elle passe par le rejeu sur les cas passés de chaque organisation, puis par une version neuve du moteur, puis par l'adoption.

**E.** Le volume peut être grand, mais une réponse publique au nom de l'organisation engage sa réputation, et l'erreur ne se reprend pas vraiment : une capture d'écran reste. Le conteneur peut préparer les réponses et les classer ; l'envoi passe par l'approver tant que la répétition n'a pas prouvé la sûreté sur des centaines de cas. Une demande « sans validation » se discute avec le client : tu lui montres le chemin, avec la mesure qui permettra plus tard de lever la validation sur une partie des avis (par exemple les avis à quatre étoiles).

## Ce qu'on retient

Le même mot « automatiser » recouvre cinq décisions différentes. La grille les sépare : la nature du cas, sa répétition, le coût de l'erreur, son périmètre. Un FDE qui applique la grille ne promet jamais trop, et ne laisse jamais dans la factory un travail qui pourrait descendre.
