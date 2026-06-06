# Hardening di container Docker e immagini: checklist CIS-like e test di conformità

| Problema concreto                              | Un team usa Docker senza hardening: immagini con root, pacchetti inutili, segreti in layer, permessi eccessivi.      |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Obiettivo generale                             | Definire una checklist di hardening e applicarla a 2-3 servizi containerizzati, misurando miglioramenti con scanner. |
| Competenze richieste                           | Docker, Linux, concetti base di permessi e filesystem.                                                               |
| Tecnologie/strumenti suggeriti                 | Docker/Compose; Trivy o Grype; Dockle; Hadolint; opzionale: Cosign per firma immagini (demo).                        |
| Perimetro e vincoli (semplice implementazione) | 2-3 microservizi demo (web+db) in Compose; pipeline di build e scanning.                                             |
| Risultati attesi (sintesi)                     | Set di servizi containerizzati hardenizzati con riduzione CVE e privilegi; checklist e template pronti per riuso.    |

## Fasi di lavoro (con attività e deliverable)

### Fase 1 - Definizione checklist e baseline

Attività:

- Raccogliere best practice: user non-root, minimal base image, no secrets in image, read only FS.
- Selezionare immagini target e documentare stato iniziale (tag, size, CVE).
- Stabilire metriche: numero CVE high/critical, size, privilegi runtime.

Deliverable:

- Checklist hardening + report baseline.

### Fase 2 - Implementazione hardening immagini

Attività:

- Modificare Dockerfile: multi-stage build, rimozione pacchetti, pin version.
- Aggiungere utente non-root e permessi minimi.
- Gestire segreti via env/secret store (almeno con docker secrets o file esterno).

Deliverable:

- Dockerfile migliorati + build riproducibile.

### Fase 3 - Hardening runtime e Compose

Attività:

- Impostare read_only, cap_drop, no-new-privileges.
- Limitare network e porte; segmentare in reti diverse.
- Aggiungere healthcheck e logging coerente.

Deliverable:

- docker-compose hardenizzato + note di configurazione.

### Fase 4 - Scansione e conformità

Attività:

- Eseguire scanner pre/post e confrontare risultati.
- Creare un report di conformità alla checklist (pass/fail).
- Gestire vulnerabilità non risolvibili (risk acceptance motivata).

Deliverable:

- Report comparativo e matrice conformità.

### Fase 5 - Documentazione e template

Attività:

- Produrre una guida per il team (un certo numero di regole pratiche).
- Creare un template Dockerfile/Compose riusabile.
- Preparare demo con output scanner e best practice.

Deliverable:

- Template riusabile + guida.
