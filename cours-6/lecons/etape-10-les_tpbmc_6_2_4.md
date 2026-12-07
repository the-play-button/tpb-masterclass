# Les fonctions support : Admin, Legal, Accounting, People, Engineering, IT ops

En bas de la carte, des domaines ne parlent pas aux clients. Ils font tourner l'entreprise. L'atlas de TPB (la page business-map) les montre en gris, sous le funnel.

## Les six qui ont un conteneur

| Domaine | Ce qu'il porte | Nos logiciels |
|---|---|---|
| Accounting | Des comptes fiables : la comptabilité, la facturation, le recouvrement | tpb-accounting, tpb-billing, tpb-payment ; Pennylane, Qonto |
| Admin | Les échanges avec les administrations | Aucun BC dédié ; des skills |
| Legal | Les demandes DSAR, la revue de contrats, la veille réglementaire | tpb-dsar |
| People | Recruter, intégrer, accompagner | tpb-ats, tpb-lms, tpb-directory |
| Engineering | Développer et opérer les logiciels de l'entreprise | tpb-devops, tpb-entropy, tpb-git |
| IT ops | Le parc, les postes et les accès de chaque organisation | tpb-it-ops, tpb-mdm, tpb-fleet, tpb-bastion |

## Admin et Legal : les deux oubliés

Matthieu les a ajoutés le 6 décembre au soir.

- **Admin** : « l'admin (communication avec urssaf impots.gouv.fr etc., on melange souvent ca a l'accounting dans la vraie vie dou mon oubli mais en realité c'est séparé imagineons tout ce qui est certification ou demande CIR ou statut JEI tout irait la dedans tubvois ?) »
- **Legal** : « Legal aussi j'oubliais (demande dsar qu'on a eu pour wge va la dedans, mais plus couramment tout ce qui est revu de contrat, veille reglementaire etc.) »

## Deux frontières qui piègent

- **Une déclaration fiscale** touche Accounting et Admin. Je recommande : Accounting calcule (la TVA, la liasse) ; Admin échange avec l'administration (le dépôt sur impots.gouv.fr, un courrier de l'URSSAF, le CIR, le JEI). C'est F12.
- **Une demande DSAR** (une personne demande ses données) touche Legal et IT ops. Je recommande : Legal tient la demande et sa réponse ; IT ops fait la collecte technique (un portable, des boîtes mail) quand Legal la demande. C'est F13.
- **Engineering et IT ops** sont deux conteneurs, même si l'atlas les met ensemble. Engineering fait le logiciel ; IT ops tient le parc et les accès. C'est F8.

## Les fonctions support sans conteneur

L'atlas en montre dix ; la carte en garde six. Matthieu les détaillera plus tard (« Ensuite les fonctions de support je te les detaillerai aussi »). Je recommande, en attendant (F14) :

- **Finance** entre dans Accounting tant qu'elle n'a pas de cas à elle.
- **Knowledge, Training et Culture** entrent dans People.
- **Productivity** reste le COGS d'une personne : ce n'est pas un conteneur de l'entreprise.
- **Project management** reste dans Strategy (F11, leçon 3).

## À retenir

- Six fonctions support ont un conteneur : Accounting, Admin, Legal, People, Engineering, IT ops.
- Accounting calcule, Admin échange avec l'administration.
- Legal tient une DSAR, IT ops collecte.
- Les autres fonctions de l'atlas attendent les détails de Matthieu.

Source : l'étude « Un conteneur par domaine » ([le document](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/6-un-conteneur-par-domaine.md)), partie 3.
