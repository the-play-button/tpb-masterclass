# Les erreurs du projet `tpb-lms-client`, relevé du 2026-12-04

Le projet `tpb-lms-client` réunit les erreurs du LMS, la plateforme des cours.

## 1. La liste des erreurs : `tpb telemetry issues list -p tpb-lms-client`

Une ligne par **issue** : un groupe d'erreurs de même empreinte (`fingerprint`). Le 2026-12-04, le projet en compte une.

```json
{
  "items": [
    {
      "id": "796bcc1f-0064-415c-8dd0-e40964fb6286",
      "title": "[tpb-lms] controller returned 500 (no throw): INTERNAL_SERVER_ERROR",
      "culprit": null,
      "fingerprint": "y2q4n5",
      "level": "ERROR",
      "status": "RESOLVED",
      "platform": "cf-worker",
      "first_seen": "2026-12-03T07:47:45.639Z",
      "last_seen": "2026-12-03T08:29:44.075Z",
      "count": 7,
      "status_reason": "Les 7 erreurs 500 de GET /api/gold/courses venaient d'un agent qui branchait le lecteur des cours (tpb-lms 0276c55, ff41495), et qui l'a réparé : la route répond 200 depuis 08:31 UTC. Le rapporteur des erreurs 5xx a été corrigé pour nommer l'agent qui les cause : tpb-lms a34e263, servi en production.",
      "status_changed_at": "2026-12-03T09:34:30.793Z"
    }
  ],
  "total": 1
}
```

## 2. Une erreur de ce groupe : `tpb telemetry error-events list -p tpb-lms-client --issue 796bcc1f-0064-415c-8dd0-e40964fb6286`

Le groupe contient 7 événements. Voici le dernier :

```json
{
  "id": "0b273608-0c25-4ede-ad82-f8213c7f06d5",
  "timestamp": "2026-12-03T08:29:44.075Z",
  "message": "[tpb-lms] controller returned 500 (no throw): INTERNAL_SERVER_ERROR",
  "stack_trace": null,
  "tags": {
    "install_id": "worker:tpb-lms",
    "http_method": "GET",
    "http_path": "/api/gold/courses",
    "http_status": "500",
    "error_code": "INTERNAL_SERVER_ERROR",
    "level": "ERROR"
  }
}
```

## Comment le lire

- **Le message** dit que le contrôleur de l'API a répondu 500 (une erreur du serveur) sans lever d'exception.
- **Où** : il n'y a pas de fichier (`culprit` et `stack_trace` sont vides), car l'erreur n'a pas levé d'exception. La route le
  remplace : `GET /api/gold/courses`, la lecture de la liste des cours.
- **Combien** : 7 fois, entre 07:47 et 08:29 UTC le 2026-12-03.
- **L'état** : `RESOLVED`, avec sa raison écrite (`status_reason`). Une erreur résolue reste dans le relevé : on sait ainsi ce qui
  est arrivé, et on voit si elle revient (`regressed_at`).
