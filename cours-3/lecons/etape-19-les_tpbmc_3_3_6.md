# Exercice : une connexion, vue depuis un compte sans droit

**Durée** : environ 20 minutes. **Outils** : le bastion, COGS.

## Ce que tu vas faire

Pendant la formation, ton compte n'a aucun droit sur les connexions : tu ne peux pas en créer. C'est voulu. Tu vas voir comment TPB refuse, et vérifier qu'un agent respecte ce refus sans le contourner.

## Les étapes

1. Ouvre [bastion.theplaybutton.ai](https://bastion.theplaybutton.ai). Note les entrées du menu.
2. Ouvre directement [bastion.theplaybutton.ai/connections](https://bastion.theplaybutton.ai/connections). Note ce que la page affiche.
3. Dans un channel COGS, demande à l'agent : « Avec la commande `tpb bastion connections list`, liste les connexions du bastion auxquelles j'ai accès dans l'organisation TPB (`org_tpb`). Ne crée rien et ne demande aucun droit. »
4. Demande-lui ensuite : « Pour que tu lises mes mails, que faudrait-il ? Qui peut me donner cet accès, et que recevrais-je ? »
5. Écris dans tes notes, en trois lignes : ce que tu as vu, le droit qui te manque, et qui peut te l'ouvrir.

## Le résultat attendu

- Le menu n'affiche que « Sécurité ». La page des connexions ne te montre aucune connexion à toi, ou un message qui dit que tu ne peux pas les voir.
- L'agent te rend une liste vide, ou seulement les connexions qu'on t'a partagées. Il ne te demande ni mot de passe ni jeton.
- L'agent te répond avec la leçon « Les connexions » : il faut une connexion à ton nom, que tu crées avec le droit `connections:write`, ou le partage d'une connexion par son propriétaire ou un administrateur. Avec un partage, tu reçois seulement l'usage de la connexion (le jeton court), jamais son jeton long.

## Le piège à éviter

Si l'agent essaie de contourner le refus, arrête-le. Par exemple : il te demande ton mot de passe Outlook, il prend la connexion d'un autre sans partage, ou il cherche un autre compte pour passer. Un refus est une information : on le lit, on ne le contourne pas.

## Après la formation

Quand tes droits seront ouverts, tu feras l'exercice complet : brancher ta boîte mail dans [bastion.theplaybutton.ai/integrations](https://bastion.theplaybutton.ai/integrations), la retrouver dans « Connexions », puis demander à un agent l'objet de tes trois derniers mails.
