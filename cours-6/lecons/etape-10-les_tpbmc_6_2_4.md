# Les fonctions support : Admin, Legal, Accounting, People, Engineering, IT ops

**Ce que tu sauras faire.** Nommer les six fonctions support qui ont un moteur, et ce que chacune porte. Trancher les trois frontières qui piègent : la déclaration fiscale, la demande DSAR, Engineering face à IT ops. Dire où vont les fonctions support qui n'ont pas de moteur.

**Pourquoi chez un client.** Les fonctions support ne parlent pas aux clients, mais elles portent les risques : une déclaration fiscale en retard, une demande de données personnelle sans réponse, un poste qui reste ouvert après un départ. Un client attend d'un conteneur de fonction support qu'il ne laisse rien tomber entre deux domaines. Le FDE qui connaît ces frontières sait quel conteneur porte chaque échéance.

## Les six qui ont un moteur

En bas de la carte, des domaines ne parlent pas aux clients. Ils font tourner l'entreprise. L'atlas de TPB (la page business-map) les montre en gris, sous le funnel.

| Domaine | Ce qu'il porte | Nos logiciels |
|---|---|---|
| Accounting | Des comptes fiables : la comptabilité, la facturation, le recouvrement | tpb-accounting, tpb-billing, tpb-payment ; Pennylane, Qonto |
| Admin | Les échanges avec les administrations : URSSAF, impots.gouv.fr, une certification, le CIR, le statut JEI | Aucun BC dédié ; des skills |
| Legal | Les demandes DSAR, la revue de contrats, la veille réglementaire | tpb-dsar |
| People | Recruter, intégrer, accompagner | tpb-ats, tpb-lms, tpb-directory |
| Engineering | Développer et opérer les logiciels de l'entreprise | tpb-devops, tpb-entropy, tpb-git |
| IT ops | Le parc, les postes et les accès de chaque organisation | tpb-it-ops, tpb-mdm, tpb-fleet ; les accès passent par tpb-bastion, de la plateforme (leçon 5) |

## Deux règles de fonctionnement

- **People : un départ démarre sur la demande écrite du responsable.** Le message du responsable arrive au tri, classé People. Le conteneur prépare en brouillon la liste des accès à fermer, puis passe la main ; il ne coupe rien et n'envoie rien.
- **IT ops : le conteneur agit sur les postes par le RMM, sans validation une à une.** Les agences sont autonomes : une personne qui valide chaque commande annulerait le gain du conteneur. Un petit skill de prudence évite de gêner une personne qui utilise son poste.

## Trois frontières qui piègent

- **Une déclaration fiscale** touche Accounting et Admin. Accounting calcule (la TVA, la liasse) ; Admin échange avec l'administration (le dépôt sur impots.gouv.fr, un courrier de l'URSSAF, le CIR, le JEI).
- **Une demande DSAR** (une personne demande ses données) touche Legal et IT ops. Legal tient la demande et sa réponse ; IT ops fait la collecte technique (un portable, des boîtes mail) quand Legal la demande.
- **Engineering et IT ops** sont deux domaines, chacun avec son moteur, même si l'atlas les met ensemble. Engineering fait le logiciel ; IT ops tient le parc et les accès.

## Les fonctions support sans moteur

L'atlas en montre dix ; la carte en garde six. En attendant leurs détails :

- **Finance** entre dans Accounting tant qu'elle n'a pas de cas à elle.
- **Knowledge, Training et Culture** entrent dans People.
- **Productivity** reste le COGS d'une personne : ce n'est pas un domaine de l'entreprise.
- **Project management** reste dans Strategy (leçon 3).

## Exemple : la TVA du trimestre

Le conteneur Accounting rapproche les factures du trimestre et calcule la TVA due. Il passe le montant à Admin. Le conteneur Admin prépare le dépôt sur impots.gouv.fr en brouillon, et une personne le valide dans tpb-approval. Si l'administration écrit ensuite pour une question, le tri remet son courrier à Admin, pas à Accounting.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| Admin séparé d'Accounting | L'administration dans Accounting, comme souvent dans la vie | Calculer et échanger avec une administration sont deux métiers : l'un exige des chiffres justes, l'autre des échéances et des formulaires. Le coût : une passation entre deux conteneurs pour chaque déclaration. |
| IT ops agit sans validation une à une | Une personne valide chaque commande sur un poste | La validation une à une rend le conteneur aussi lent qu'un humain. Le coût : un skill de prudence, et une confiance donnée au conteneur. |
| Un départ préparé en brouillon, jamais exécuté seul | Le conteneur coupe les accès lui-même | Une coupure à tort bloque une personne qui travaille encore. Le coût : une personne valide chaque départ. |
| Les fonctions sans moteur entrent dans un domaine voisin | Un moteur pour chacune des dix | Un moteur sans cas ne s'améliore pas et coûte à tenir. Le coût : un domaine voisin porte un travail qui n'est pas tout à fait le sien. |

## Exercice

Un salarié quitte l'entreprise, et il demande en même temps une copie de toutes ses données personnelles. Liste les conteneurs qui interviennent, dans l'ordre, et ce que chacun fait.

## À retenir

- Six fonctions support ont un moteur : Accounting, Admin, Legal, People, Engineering, IT ops.
- Accounting calcule, Admin échange avec l'administration.
- Legal tient une DSAR, IT ops collecte.
- Les quatre autres fonctions de l'atlas entrent dans Accounting, People ou Strategy ; Productivity reste le COGS d'une personne.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3.
