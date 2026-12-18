# Le retour et l'amélioration : comment un cas apprend au conteneur

**Ce que tu sauras faire.** Lire un retour (`Feedback`) : son sujet, son producteur, son écart. Dire quel producteur est fiable pour quoi. Suivre un retour jusqu'à l'amélioration qu'il nourrit, par le traitement d'un handover, la correction d'un approver ou le dream.

**Pourquoi chez un client.** Le client veut un conteneur qui progresse. Il progresse par ses retours. Si le client ne comprend pas d'où viennent les retours et ce qu'ils deviennent, il ne corrige pas ses brouillons dans l'outil (il les réécrit ailleurs), et le conteneur n'apprend rien. Le FDE explique le chemin : chaque correction faite au bon endroit devient une amélioration.

## Le retour : un signal sur un sujet d'une trace

Un retour porte toujours sur une trace (`caseTraceId`), et sur un sujet de cette trace : le sort d'un brouillon, le verdict d'un garde-fou, la réponse entière. Il a un **producteur**, une valeur fermée :

| Producteur | Qui donne le signal | Ce qu'il vaut |
|---|---|---|
| `client` | le client final du client (la cliente du support, le débiteur) | ce que ressent la personne servie ; bruité, mais réel |
| `approver` | une personne du propriétaire, qui décide | la source la plus fiable : elle connaît le métier et la règle |
| `comparison` | la comparaison automatique entre un brouillon et le texte envoyé | un écart exact, mesuré, sans jugement |
| `judge` | un juge automatique qui note une réponse contre une grille | rapide et constant, mais limité à sa grille |
| `agent` | l'agent lui-même, quand il signale un doute | utile pour repérer, jamais pour décider |

Avant le retrait des mots d'avant, la production comptait 1 153 retours `agent` et 3 retours `reviewer`. Les 3 retours d'une personne sont devenus `approver`. Le nombre dit une chose : les retours de personnes sont rares et précieux. Chacun mérite d'être lu.

Un retour d'un brouillon (`draft_outcome`) se révise jusqu'à son état final : le brouillon a été envoyé tel quel, corrigé, ou supprimé. Quand il est corrigé, `editDifference` garde l'écart entre le brouillon et le texte envoyé. Cet écart est la matière la plus fine de l'apprentissage : il dit exactement ce qu'une personne a changé.

## Trois chemins vers une amélioration

**1. Par le handover.** La factory miroir traite un cas sorti, puis renvoie une amélioration, ou nomme pourquoi il n'y en a pas. Source : `handover`.

**2. Par la correction d'un approver.** Un approver corrige un brouillon. Le retour `approver` garde l'écart. Quand le même écart revient, une amélioration est proposée. Source : `review`.

**3. Par le dream.** Le dream relit, par lots, les cas fermés d'une instance. Il cherche ce qui se répète : les mêmes écarts, les mêmes handovers, les mêmes doutes. Il propose des guidances apprises (`DREAMED_GUIDANCE`), qui deviennent des améliorations. Source : `dream`. Le dream tourne côté factory, sous Opus, avec le consentement du propriétaire de l'instance.

Un juge automatique peut aussi proposer (source `judge`), quand il voit une classe de défaut récurrente.

## Pourquoi on ne copie pas chaque correction

Le premier modèle apprenait directement des corrections du Reviewer : chaque correction devenait une règle. C'était juste pour un agent personnel. Pour un conteneur qui sert une organisation, c'est dangereux : une personne peut corriger par goût, par fatigue, ou pour un cas unique. Copier chaque correction ferait apprendre au conteneur des exceptions comme des règles.

Aujourd'hui, une correction est un signal. Elle devient une amélioration seulement quand elle se répète, et seulement après une décision : par la factory miroir ou l'approver pour la configuration, par les opérateurs du moteur pour le moteur. Le conteneur apprend des personnes, mais il n'apprend pas bêtement.

## Le cycle complet, sur un exemple

Un conteneur de recouvrement prépare des relances. L'approver les relit chaque matin.

1. Lundi, il corrige « nous vous prions de régler » en « merci de régler ». Retour `approver`, écart gardé.
2. Mardi et mercredi, la même correction revient sur huit relances.
3. Le dream de la semaine voit l'écart répété et propose une guidance apprise : « dans une relance de premier niveau, écrire merci de régler ». Amélioration `proposed`, source `dream`, niveau `configuration`.
4. La factory miroir la décide (`kept`), puis l'écrit sur l'instance (`applied`, avec la référence de la guidance).
5. La semaine suivante, les brouillons arrivent avec la bonne formule. L'approver ne corrige plus. Le nombre d'écarts baisse : c'est la preuve.

## L'alternative, et son coût

On pourrait laisser le client écrire lui-même ses consignes, sans passer par les retours. Il le peut, par l'architecte de son entreprise. Mais il ne voit pas ce qui se répète : il écrit des consignes pour les cas qui l'agacent, pas pour ceux qui coûtent. Les retours mesurés montrent la réalité. Les deux chemins coexistent ; seul le second se mesure.

## Exercice

Un approver supprime chaque brouillon de relance adressé à un même débiteur, sans le corriger.

1. Écris le retour : son producteur, son sort, son écart.
2. Dis pourquoi cette suppression répétée ne doit pas devenir « ne jamais relancer ce débiteur » sans décision.
3. Propose ce que la factory miroir doit demander à l'approver, et par quelle surface.
