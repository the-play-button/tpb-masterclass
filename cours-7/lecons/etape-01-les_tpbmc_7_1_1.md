# Supervisor, Reviewer, Architect : d'où viennent ces mots, et pourquoi ils partent

**Ce que tu sauras faire.** Dire ce que nommaient « Supervisor », « Reviewer » et « Architect » dans le conteneur agentique, et les mots qui les remplacent. Reconnaître le SUPERVISOR d'aujourd'hui, qui garde son nom, et ne pas le confondre avec le rôle d'avant.

**Pourquoi chez un client.** Un client lit les pages de son conteneur. S'il y voit « Supervisor », il croit qu'une personne de chez lui doit surveiller l'agent. S'il y voit « Reviewer », il croit que chaque réponse attend une relecture. Les deux idées sont fausses aujourd'hui. Un mot faux sur un écran devient une attente fausse chez le client, puis une demande de support.

## Des mots nés avant l'ERD du conteneur

Au début, TPB construisait **un agent pour une personne**. L'agent avait un « reviewer », la personne qui relisait ses brouillons, et un « supervisor », la personne qui répondait pour l'agent : elle reprenait ce qu'il ne savait pas faire, puis l'améliorait. Ces mots sont restés dans le code, dans les contrats et dans les pages, même quand le modèle a changé.

Le modèle d'aujourd'hui a deux côtés : le **conteneur agentique** d'une organisation et d'un domaine, et la **factory**, l'usine d'agents de TPB, hiérarchisée. Chaque conteneur a sa **factory miroir** derrière lui. Les rôles d'avant y ont trouvé leur vraie place.

## Les quatre mots d'aujourd'hui

| Mot d'avant | Mot d'aujourd'hui | Ce qu'il fait |
|---|---|---|
| Supervisor (derrière un conteneur) | **la factory miroir** | Elle prend chaque cas que le conteneur passe (le handover), puis améliore le conteneur pour qu'il le traite seul la fois suivante. |
| Reviewer | **l'approver** | La personne qui décide avant que le travail parte. Elle reçoit les cartes dans TPB Approvals. |
| (absent) | **l'architecte d'une entreprise** | Une personne technique du client, qui demande des changements sur son conteneur. Elle ne voit jamais le moteur. |
| (absent) | **le grand architecte** | Matthieu : il change les moteurs et les instances. |

## Le SUPERVISOR d'aujourd'hui n'est pas le rôle d'avant

Le SUPERVISOR, écrit en capitales, est le superagent de la factory : il bat le rythme des orchestrateurs, il route chaque handover vers la bonne factory miroir, il porte le travail de supervision de la flotte. Il garde son nom. Il ne traite pas les cas d'un conteneur : la factory miroir le fait.

## Exercice

Une page affiche « Rôle supervisor : messagerie, 60 min ». Écris en deux phrases ce qu'elle devrait afficher aujourd'hui, et pourquoi la factory miroir n'a pas de surface.
