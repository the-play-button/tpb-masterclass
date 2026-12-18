# Le handover : la trace, sa phrase et sa classe

**Ce que tu sauras faire.** Lire une trace `handover` et dire ce qui manquait au conteneur. Écrire une bonne phrase de handover : celle qui permet à la factory miroir de traiter le cas sans relire toute la conversation. Dire pourquoi le handover est une trace et non un message à une personne.

**Pourquoi chez un client.** Le client mesure la qualité de son conteneur par deux nombres : la part des cas qu'il traite seul, et le délai des autres. Un handover mal écrit (« je ne sais pas ») fait perdre du temps à la factory, puis au client. Un handover bien écrit dit exactement ce qui manque, et devient la matière de l'amélioration suivante. Le FDE qui lit les handovers d'un client voit en dix minutes ce que son conteneur doit apprendre.

## Le mot

« Handover » est le terme technique. Il veut dire : passer un cas, avec son contexte, à quelqu'un qui le finira. Dans l'écosystème de TPB, le handover va dans un seul sens à chaque étage : du conteneur vers sa factory miroir, puis de la factory vers une personne quand une personne doit décider. On garde le mot anglais, parce qu'une traduction (« passage de main ») perd ce sens précis.

À ne pas confondre : un **handoff** est le fichier Markdown qu'un agent écrit pour passer son travail à un autre agent de la factory. Le handover concerne un cas d'un client ; le handoff concerne une session de travail.

## Ce que porte la trace

Quand le conteneur passe la main, il n'envoie pas de message à quelqu'un. Il écrit sa **trace de cas** avec une issue `handed_over`, et deux champs de plus :

- `handoverReason` : une phrase libre, écrite par le conteneur, qui dit pourquoi il passe la main ;
- `handoverClass` : une des six classes de la leçon précédente (`no_procedure`, `missing_capability`, `missing_access`, `out_of_policy`, `low_confidence`, `human_only`).

La trace garde aussi tout ce que le conteneur a fait avant de s'arrêter : l'intention reconnue, les ressources lues (la commande, la cliente, la conversation), les actions appelées et leur résultat. La factory miroir n'a donc rien à rechercher : elle reprend là où le conteneur s'est arrêté.

Le skill qui écrit cette trace vit dans le socle commun de tous les moteurs : `hand-over-to-the-factory-mirror`. Chaque moteur le porte, avec la même forme de trace. Ce point est important : un seul format de handover pour tous les domaines veut dire un seul routage, un seul tableau de bord, et une seule façon de mesurer.

## Une bonne phrase, une mauvaise phrase

La phrase est le champ le plus utile, et le plus mal écrit. Voici deux phrases pour le même cas, dans un conteneur de recouvrement :

- Mauvaise : « Le client conteste, je passe la main. »
- Bonne : « Le client conteste la facture de septembre : il dit avoir payé par virement le 3 et joint une preuve ; aucun encaissement de ce montant n'apparaît dans la banque connectée ; il manque l'accès au second compte bancaire de l'organisation. »

La bonne phrase dit le fait, ce que le conteneur a vérifié, et ce qui lui manque. Sa classe est évidente : `missing_access`. La factory miroir sait par où commencer : obtenir l'accès au second compte, vérifier, répondre. Et l'amélioration est déjà visible : connecter ce compte à l'instance.

Une règle simple aide : la phrase doit permettre à quelqu'un qui n'a pas lu la conversation de commencer le travail.

## Pourquoi une trace et pas un message

Le premier modèle envoyait un message au « Supervisor ». Une trace est meilleure pour trois raisons.

1. **Un seul chemin.** Le message dépendait d'une surface par instance (une adresse, un canal) et d'une personne qui la lisait. La trace va toujours au même endroit, et le routage est le même pour tous les conteneurs. Un message perdu ne se voyait pas ; une trace non traitée se compte.
2. **Une mesure.** Chaque trace porte sa classe. On compte les handovers par classe, par intention, par instance. On voit ce qui revient, donc ce qui doit descendre dans le conteneur.
3. **Un traitement écrit au même endroit.** La factory miroir écrit son traitement sur la trace elle-même (la leçon suivante). Le cas, sa cause, son traitement et son amélioration tiennent dans un seul objet.

## L'alternative, et son coût

On pourrait faire du handover un rôle de la boucle : une surface `factory` sur chaque instance, avec un délai de réponse. C'est ce qu'était le rôle `supervisor`. Le coût est double : chaque instance doit régler une surface qui est la même pour tous, et le cas existe à deux endroits (le message envoyé et la trace). Deux endroits pour la même vérité divergent toujours. La trace seule suffit.

## Exercice

Dans un conteneur de comptabilité, une pièce justificative arrive : une facture d'un fournisseur inconnu, en devise étrangère, sans numéro de TVA.

1. Écris la phrase de handover qui permet à la factory de commencer sans relire la pièce.
2. Choisis la classe, et dis pourquoi ce n'est pas `human_only`.
3. Dis quelle amélioration cette trace laisse déjà deviner.
