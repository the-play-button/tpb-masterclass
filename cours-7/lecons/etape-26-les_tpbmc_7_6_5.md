# Exercice : installer les humains d'une instance

**Ce que tu sauras faire.** Mener la partie humaine d'une installation : trouver l'approver, sa surface et son délai ; trouver l'architecte et l'accès de l'auteur qu'il choisit ; écrire les confirmations des actions sensibles ; écrire la ligne de la remise pour un rôle qui reste vide. Faire tout cela sans jamais créer un rôle que l'ERD ne connaît pas.

**Pourquoi chez un client.** L'installation est le moment où le client nomme les personnes de la boucle. Une erreur ici dure des mois : un approver qui ne lit pas sa surface bloque chaque confirmation ; un rôle inventé reste vide et fait croire que quelqu'un surveille. Cet exercice reproduit une installation réelle, de la première question à la remise.

## La situation

Une marque de cosmétiques vendue en ligne installe le moteur de support. Voici ce que tu sais après le premier appel :

- l'équipe service client a quatre personnes, dont une responsable, Claire ;
- les remboursements de plus de 40 € passent aujourd'hui par Claire, qui les valide dans sa messagerie le jour même ;
- la directrice des opérations, Inès, a choisi l'outil et veut « garder la main sur ce que fait l'agent » ;
- le fondateur demande « un superviseur qui regarde tout ce que l'agent fait » ;
- la marque ne veut pas que TPB voie les conversations de ses clientes, mais accepte que TPB lise les mesures pour améliorer le moteur ;
- l'équipe utilise TPB Approvals depuis une semaine, sur téléphone.

## La consigne

1. Écris la surface de rôle de l'approver : rôle, surface, titulaire, délai.
2. Écris la confirmation de l'action « rembourser ».
3. Nomme l'architecte de l'entreprise, et la valeur de l'accès de l'auteur qu'il choisit. Justifie.
4. Réponds au fondateur sur son « superviseur » : ce qui existe déjà et ce qu'il recevra.
5. Écris la remise : les questions de la version, les réponses, les rôles sans titulaire, la phase.

## Corrigé

**1. La surface de l'approver.**

| Champ | Valeur | Pourquoi |
|---|---|---|
| `role` | `approver` | le seul rôle qui a une surface |
| `surface` | `approval` | l'équipe utilise TPB Approvals sur téléphone ; une carte garde la décision et son historique |
| `holder` | Claire, une personne, par son identité au bastion | elle valide déjà ces gestes aujourd'hui |
| `answerWithinMinutes` | 240 | elle valide le jour même ; quatre heures laissent une demi-journée de travail |

On ne choisit pas `messaging` parce qu'elle valide aujourd'hui dans sa messagerie : la surface sert la décision, pas l'habitude. Une carte porte le contexte, la recommandation et les boutons ; un message perd tout cela.

**2. La confirmation du remboursement.** `role: approver`, condition `parameters.amount > 40`. En dessous de 40 €, l'action part sans confirmation, comme aujourd'hui. On reprend le seuil réel de l'organisation, pas un seuil plus prudent : un seuil plus bas noierait Claire.

**3. L'architecte.** Inès, la directrice des opérations : elle a choisi l'outil et veut régler le comportement. Ses demandes deviendront des guidances d'origine `architect`. L'accès de l'auteur vaut `read` si la lecture des mesures suffit à TPB. Mais attention : `read` ouvre aussi la lecture des traces, donc des conversations. La marque refuse cela. Il faut donc `none`, et les améliorations du moteur viendront des mesures agrégées et des handovers que la factory miroir traite, sans lecture directe des conversations par TPB. Écris ce choix et sa raison dans la remise : c'est ce que le grand architecte lira avant de demander un accès plus large.

**4. Le « superviseur » du fondateur.** Il n'y a pas de rôle superviseur, et il ne faut pas en créer un. Ce que le fondateur veut est déjà couvert par trois choses :

- chaque cas que le conteneur ne sait pas traiter part à la factory miroir de leur support, qui le traite et améliore le conteneur ;
- chaque geste sensible attend Claire, l'approver ;
- chaque semaine, la page de l'instance montre les mesures : la part des cas traités seuls, les handovers par classe, les corrections de Claire.

Ce que le fondateur recevra, c'est un rapport, pas un rôle. Un rôle « superviseur » sans geste réel serait une surface que personne ne lit : exactement le défaut que le retrait des mots d'avant a supprimé.

**5. La remise.**

```json
{
  "templateId": "help-desk",
  "questions": { "settings": ["knowledge", "serviceLevels"], "loopRoles": ["approver"] },
  "answers": { "settings": ["knowledge", "serviceLevels"], "roleSurfaces": ["approver"] },
  "rolesWithoutSurface": [],
  "excluded": [],
  "consentsPending": [],
  "authorAccess": { "value": "none", "why": "la marque refuse la lecture des conversations par TPB" },
  "phase": "dry-run"
}
```

Le champ `templateId` garde son nom de contrat, même si le cours dit « moteur ». La phase reste `dry-run` : l'instance tourne à blanc, et la montée en `draft` puis en `live` reste la décision de la marque, sur preuves.

## Ce qu'on retient

L'installation humaine tient en trois personnes et une valeur : l'approver et sa surface, l'architecte et l'accès de l'auteur, la factory miroir derrière tout cela, sans réglage. Toute demande d'un rôle de plus se ramène à l'une de ces trois places, ou à un rapport.
