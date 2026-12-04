# Cours 3, étape 28 : lire les erreurs d'un projet

`releve-tpb-lms-client.md` est un vrai relevé des erreurs du projet LMS (`tpb-lms-client`), tel que le rend `tpb telemetry`.

- Source : la télémétrie de production de TPB, lue le 2026-12-04 par `tpb telemetry issues list -p tpb-lms-client`, puis
  `tpb telemetry error-events list -p tpb-lms-client --issue <id>`.
- C'est une copie figée pour le cours. Les noms internes (canaux d'agents, identifiants d'alerte) sont retirés ; les dates, les
  nombres, la route et la cause sont ceux de la production.

L'exercice le fait lire quand ton compte n'a pas encore le droit de lire la télémétrie : pendant la formation, `tpb telemetry`
te répond que tu n'es pas connecté (`NotLoggedIn`), ou qu'un droit te manque. C'est normal, et ce relevé le remplace.
