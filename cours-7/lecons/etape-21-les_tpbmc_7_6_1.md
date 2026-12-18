# Les rôles de la boucle et leurs valeurs fermées

**Ce que tu sauras faire.** Nommer les quatre rôles de la boucle d'un conteneur (`trigger`, `requester`, `approver`, `recipient`) et dire ce que chacun fait dans un cas. Dire pourquoi un seul d'entre eux a une surface. Expliquer comment une valeur fermée empêche un mot d'avant de revenir.

**Pourquoi chez un client.** Pendant l'installation, tu poses au client la question : « qui intervient dans un cas, et à quel moment ? ». Les rôles de la boucle donnent la grille de cette conversation. Ils évitent deux erreurs : oublier la personne qui décide, ou inventer un rôle que le conteneur n'atteindra jamais.

<!-- schéma : les-humains-de-la-boucle | Les humains de la boucle dans l'ERD : dans la boucle d'un cas, le déclencheur, la personne qui demande, l'approver (seul rôle avec une surface de rôle et un délai) et le destinataire ; autour de l'instance, l'architecte de l'entreprise (guidance d'origine architect, accès de l'auteur qu'il règle) ; au-dessus du moteur, le grand architecte et les opérateurs du moteur ; à part, la factory miroir, atteinte par la trace handover sans surface -->

## Les quatre rôles

Un cas réel du conteneur de support : une cliente demande le remboursement d'un article abîmé, d'un montant de 120 €. La règle de l'organisation veut l'accord de la responsable au-delà de 100 €. La réponse part à la cliente ; une copie part à l'équipe logistique.

| Rôle | Dans ce cas | Ce qu'il fait |
|---|---|---|
| `trigger` | le message de la cliente | ce qui lance le cas : un message, un événement, un horaire |
| `requester` | la cliente | la personne qui a demandé ; elle peut confirmer une action dans la conversation |
| `approver` | la responsable du service client | la personne qui décide avant que le travail parte ; ici, le remboursement de 120 € |
| `recipient` | la cliente, puis l'équipe logistique | qui reçoit le résultat : la réponse, la copie |

Ces quatre valeurs forment une liste fermée dans les contrats de tpb-genai-agents : `LoopRole`. Avant le retrait des mots d'avant, la liste contenait aussi `reviewer` et `supervisor`. Elle n'a plus que ces quatre.

## Un seul rôle a une surface

Une **surface de rôle** dit où et en combien de temps l'instance atteint un rôle. Elle n'existe que pour l'approver. Pourquoi les autres n'en ont pas ?

- Le `trigger` n'est pas atteint : c'est lui qui arrive.
- Le `requester` est atteint par la conversation elle-même : on lui répond là où il a écrit. Une confirmation qu'il donne (« oui, remboursez-moi sur ma carte ») passe par le même fil.
- Le `recipient` est atteint par le canal de la réponse : la messagerie de la cliente, la boîte de l'équipe logistique. Ce sont des réglages du canal, pas un rôle à joindre.
- L'`approver`, lui, doit être joint ailleurs que dans la conversation, avec un délai : une carte dans TPB Approvals, un message, un canal de COGS. Sa surface le dit.

## Et la factory miroir ?

La factory miroir n'est pas un rôle de la boucle. Elle ne fait pas partie du cas tel que le conteneur le traite : elle reçoit le cas quand le conteneur s'arrête. Elle est atteinte par la trace `handover`, par le routage commun du SUPERVISOR, sans surface et sans délai réglé par l'instance. La mettre dans la liste des rôles ferait exister deux chemins pour le même cas : une surface « factory » par instance, et la trace. C'est exactement ce qu'était le rôle `supervisor`, et c'est pourquoi il est parti.

## Comment une valeur fermée tient un mot

Une liste fermée est appliquée à chaque écriture et à chaque lecture. Le contrat Zod refuse une surface de rôle avec `role: "supervisor"`. L'API répond par une erreur 400. Le backend refuse un retour dont le producteur n'est pas dans sa liste. COGS n'affiche que les rôles que le contrat connaît. Un nouvel agent qui écrirait « supervisor » dans un réglage par habitude recevrait une erreur nommée, tout de suite.

C'est le dernier pas du retrait. Corriger les textes ne suffit pas : sans liste fermée, le mot reviendrait par le premier copier-coller. La liste fermée transforme une convention en loi du logiciel.

## L'alternative, et son coût

On aurait pu garder la liste ouverte (une chaîne libre) pour laisser chaque organisation nommer ses rôles. Plus souple. Mais chaque organisation inventerait ses noms (« manager », « valideur », « responsable »), le code ne saurait plus lequel décide, et les mesures ne se compareraient plus. Une liste fermée de quatre rôles coûte une discussion à l'installation. Elle rend chaque instance lisible par le même code.

## Exercice

Un conteneur de recrutement envoie un courrier de refus à un candidat. Le courrier doit être relu par la recruteuse avant de partir, et une copie va au manager qui a reçu le candidat.

1. Nomme chaque rôle de la boucle dans ce cas.
2. Dis lequel a une surface, et écris-la : où, qui, en combien de minutes.
3. Le client demande un rôle « superviseur RH » qui recevrait les cas difficiles : explique-lui où ces cas vont, et pourquoi ce n'est pas un rôle.
