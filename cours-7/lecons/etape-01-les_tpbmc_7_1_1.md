# Un agent pour une personne : d'où viennent Supervisor, Reviewer et Architect

**Ce que tu sauras faire.** Dire ce que nommaient « Supervisor », « Reviewer » et « Architect » dans le conteneur agentique. Dire pourquoi ces mots étaient justes au moment où ils sont nés, et pourquoi ils sont devenus faux. Reconnaître une page, un contrat ou un texte de skill qui les porte encore.

**Pourquoi chez un client.** Un client lit les pages de son conteneur et les messages de ses agents. S'il y voit « Supervisor », il croit qu'une personne de son équipe doit surveiller ses agents à plein temps. S'il y voit « Reviewer », il croit que chaque réponse attend une relecture humaine. Ces deux idées sont fausses aujourd'hui. Un mot faux sur un écran devient une attente fausse chez le client, puis une demande de support, puis un doute sur tout le produit. Le FDE qui connaît l'histoire de ces mots sait les corriger avant qu'ils fassent ce dégât.

<!-- schéma : les-mots-d-avant | Les mots d'avant et leurs mots d'aujourd'hui : un agent pour une personne avec son Reviewer et son Supervisor à gauche ; à droite le conteneur d'une organisation et d'un domaine, sa factory miroir, l'approver, l'architecte d'une entreprise et le grand architecte -->

## Le premier modèle : un agent, une personne

Au début, TPB construisait un agent pour une personne. Le cas d'école était un assistant de messagerie. Il lisait les messages d'une personne, il préparait des brouillons de réponse, et cette personne les relisait. Dans ce modèle, trois rôles suffisaient.

- Le **Reviewer** relisait les brouillons de l'agent. C'était la personne servie elle-même. Elle acceptait, corrigeait ou refusait chaque brouillon. Chaque correction était une leçon pour l'agent : l'écart entre le brouillon et le message envoyé montrait ce que l'agent n'avait pas compris.
- Le **Supervisor** reprenait ce que l'agent ne savait pas faire. Quand l'agent bloquait (un cas inconnu, un accès manquant, une question qu'il ne devait pas trancher), il passait la main au Supervisor. Le Supervisor faisait le travail, puis améliorait l'agent pour la fois suivante.
- L'**Architect** était le nom libre de la personne qui réglait l'agent : ses consignes, ses limites, ses outils.

Ce modèle marchait pour un agent unique. Une personne, un agent, un relecteur, un repreneur. Les mots nommaient des personnes réelles et des gestes réels.

## Ce qui a changé : des conteneurs pour des organisations

Le modèle d'aujourd'hui n'a plus rien d'un agent pour une personne. TPB construit un **moteur** par domaine (le support, la comptabilité, le recouvrement, les RH, le recrutement…). Il le publie en versions figées. Chaque organisation installe une **instance** de ce moteur : c'est son **conteneur agentique** pour ce domaine. Un conteneur contient des agents, des séquences, des skills, des règles ; il sert toute une organisation, pas une personne.

Derrière les conteneurs, il y a l'**agentic factory** : l'usine d'agents de TPB, hiérarchisée. Le SUPERVISOR y bat le rythme des orchestrateurs. Les orchestrateurs lancent des voies. Les voies codent, testent, livrent. Et pour chaque conteneur, il existe une **factory miroir** : la part de l'usine qui porte le même domaine pour la même organisation.

Dans ce modèle, les trois rôles d'avant ont trouvé une autre place :

1. Le travail du Supervisor (reprendre un cas, puis améliorer l'agent) est maintenant le travail de la **factory miroir**. Ce n'est plus une personne du client. C'est une partie de l'usine de TPB, sous un grand modèle, qui traite le cas puis fait descendre l'amélioration dans le conteneur.
2. Le Reviewer était un cas particulier : un agent pour une personne apprenait de cette personne. Un conteneur sert une organisation entière. On refuse d'apprendre en copiant sans filtre ce que chaque personne écrit. Ce qui reste du Reviewer, c'est la personne qui **décide avant que le travail parte** : l'**approver**. Elle reçoit des cartes dans TPB Approvals.
3. Le mot « architecte » a reçu deux sens précis. Le **grand architecte** est la personne qui change les moteurs et les instances. L'**architecte d'une entreprise** est une personne technique du client qui demande des changements sur son conteneur, jamais sur le moteur.

## Pourquoi on dit « legacy cristallisé »

Un mot d'avant ne reste pas dans un seul fichier. Il entre dans un contrat (une valeur d'une liste fermée), puis dans les données que ce contrat accepte, puis dans le texte d'un skill qu'un agent lit, puis dans une page qu'un client voit. Chaque couche s'appuie sur la précédente. Le mot devient une structure. C'est ce qu'on appelle un legacy cristallisé : on ne le retire plus en corrigeant une ligne, parce que dix autres lignes le relisent.

Avant son retrait, la production portait 107 surfaces de rôle `supervisor` et 9 surfaces `reviewer`, pour une seule surface `approver`. Ces surfaces disaient à 122 instances, dans 5 organisations, de joindre une personne « superviseur » par messagerie. Personne ne tenait vraiment ce rôle chez le client : chaque handover allait déjà à la factory. Le mot décrivait un chemin qui n'existait plus.

## L'alternative, et son coût

On aurait pu garder les mots et changer leur définition dans la documentation. C'est moins cher le premier jour. C'est plus cher chaque jour suivant : chaque nouvel agent lit « supervisor » dans un prompt et agit comme si une personne surveillait ; chaque nouveau FDE promet au client un superviseur ; chaque nouvelle page affiche un rôle vide. Un mot qui ment coûte à chaque lecture. Un mot juste ne coûte qu'une fois, au moment où on le change.

## Exercice

Une page de COGS affiche « Rôle supervisor : messagerie, réponse sous 60 min » sur l'instance d'un client.

1. Écris en une phrase ce que ce rôle faisait dans le premier modèle.
2. Écris en une phrase qui fait ce travail aujourd'hui.
3. Dis pourquoi cette page ne doit plus afficher de surface pour ce travail.
