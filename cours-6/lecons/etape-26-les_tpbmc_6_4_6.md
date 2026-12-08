# La sécurité du flux : qui est l'appelant

**Ce que tu sauras faire.** Dire qui est l'appelant d'un appel à un BC, et pour qui une exécution agit. Dire à quel nœud se décide l'identité. Expliquer l'isolation entre organisations, l'audit que voit le client et les consentements.

**Pourquoi chez un client.** Un conteneur lit les boîtes du client, écrit dans son CRM et prépare ses paiements. La première question d'un client sérieux est « avec quels droits ? ». Le FDE qui connaît l'appelant, l'isolation et l'audit répond avec des faits, et il sait quoi montrer au responsable de la sécurité du client.

Une question décide de tout : **pour qui le conteneur agit-il ?**

## L'appelant

Chaque appel à un BC nomme son **appelant** : une identité au bastion, avec ses droits. Une instance a une identité de service. Une exécution peut aussi agir **pour une personne** : le runtime sait déjà le faire, et le ticket d'instance du bastion est en production.

## L'expéditeur devient la personne

Dans la cible, l'expéditeur vérifié d'un message devient la personne pour qui l'exécution agit. Cela se fait à l'étape du tri, qui reconnaît déjà l'auteur, et nulle part ailleurs.

Un seul nœud tient donc l'identité. Les étapes suivantes lisent ce qu'il a écrit, et ne le revérifient pas (doctrine § 21).

## L'isolation entre organisations

Chaque organisation a son environnement d'exécution, sur un nœud Linux, sans accès à l'agentic factory, avant le premier client externe. Il ferme la fuite d'une organisation vers une autre.

## Ce que voit le client

Le client voit l'audit du bastion sur son organisation : chaque geste de TPB chez lui y est écrit.

## Les consentements

Un conteneur agentique n'utilise une connexion que si son titulaire y a consenti. Une connexion qui manque n'est pas une erreur : c'est une demande de consentement à la personne qui la possède (partie 3, leçon 5).

## Exemple : une relance au nom d'une commerciale

Une commerciale du client écrit à son assistant : « Relance ce prospect. » Le tri vérifie qu'elle est bien l'expéditrice, et l'exécution agit pour elle. Le conteneur Lead sales prépare la relance dans sa boîte à elle, avec ses droits à elle. Il ne peut pas écrire depuis la boîte du dirigeant. Si sa boîte n'est pas branchée, le conteneur lui demande son consentement. Le geste est écrit dans l'audit du bastion de l'organisation.

## Les choix de la cible, et leurs alternatives

| Choix | Alternative | Pourquoi ce choix, et ce qu'il coûte |
|---|---|---|
| L'expéditeur vérifié devient la personne, au tri seulement | Chaque étape vérifie l'identité à nouveau | Un seul nœud décide ; deux contrôles divergent, et personne ne sait lequel croire. Le coût : le tri doit vérifier l'expéditeur sans erreur. |
| Un environnement d'exécution par organisation | Une machine par personne | Il ferme la fuite entre organisations, pour un coût bien plus bas. Le coût : deux personnes d'une même organisation partagent le même environnement. |
| Un environnement par organisation | Toutes les organisations sur les machines de l'usine | Un client n'atteint jamais l'outillage de TPB. Le coût : un nœud Linux à tenir par organisation. |
| Le client voit l'audit du bastion | L'audit reste interne à TPB | Le client vérifie lui-même ce que TPB a fait chez lui. Le coût : un audit lisible par le client, donc propre. |
| Une connexion manquante devient une demande de consentement | Le conteneur échoue | Le titulaire décide de ses connexions, et le cas reprend dès son accord. Le coût : un cas attend une personne. |

## Exercice

Le responsable de la sécurité d'un client demande : « Votre agent peut-il lire la boîte de notre DAF ? » Écris ta réponse : qui est l'appelant, ce qu'il faut pour lire cette boîte, et où il verra chaque lecture.

## À retenir

- Chaque appel nomme son appelant, et l'appelant a ses droits au bastion.
- L'identité se décide à un seul nœud : le tri.
- Chaque organisation tourne isolée, sans accès à l'usine, et voit l'audit des gestes de TPB chez elle.

Source : [l'étude du lancement](https://github.com/the-play-button/tpb-masterclass/blob/main/cours-6/sources/4-comment-je-lance-mon-produit.md), partie « La sécurité ».
