# Report di Baseline: Stato Iniziale dei Servizi

Grazie al tool [Trivy](https://github.com/aquasecurity/trivy), ho analizzato una semplice applicazione ([nginx-node-redis](https://github.com/dockersamples/nginx-node-redis)) composta da tre servizi: Node come server web, Redis come DB (NoSQL) e NGINX come reverse proxy per le richieste HTTP.

## 1. Analisi Immagine Proxy (Nginx)

- **Immagine Base Utilizzata:** `nginx:latest` (Basata su Debian 13.4)
- **Dimensione Totale:** 237 MB
- **Utente a Runtime:** `root`
- **Vulnerabilità Rilevate (Trivy):**
  - CRITICAL: 4
  - HIGH: 36
  - MEDIUM: 98
  - LOW: 123

**Note:** L'immagine contiene pacchetti OS non necessari a runtime (es. `bash`, `curl`, `apt`, `tar`) che aumentano drasticamente la superficie di attacco.

## 2. Analisi Immagine Web App (Node.js)

- **Immagine Base Utilizzata:** `node:latest` (Basata su Debian 12.5)
- **Dimensione Totale:** 1.58 GB
- **Utente a Runtime:** `root`
- **Vulnerabilità Rilevate (Trivy):**
  - CRITICAL: 213
  - HIGH: 1688
  - MEDIUM: 4469
  - LOW: 1352

**Note:** La dimensione spropositata (1.58 GB) e l'enorme numero di vulnerabilità sono causati dall'uso del tag `latest`. L'immagine contiene l'intero stack di sviluppo e compilazione di Node.js, oltre a librerie di sistema non necessarie per l'esecuzione in produzione.

## 3. Analisi Immagine Database (Redis)

- **Immagine Base Utilizzata:** `redis:latest` (Basata su Debian 13.5)
- **Dimensione Totale:** 207 MB
- **Utente a Runtime:** `root`
- **Vulnerabilità Rilevate (Trivy):**
  - CRITICAL: 2
  - HIGH: 6
  - MEDIUM: 29
  - LOW: 62

**Note:** Utilizzo del tag generico `latest` privo di pinning della versione.

## 4. Criticità di Configurazione (Compose)

- I segreti (password del database) sono assenti o esposti in chiaro.
- I container hanno permessi di scrittura completi sul proprio filesystem (`read_only` non attivo).
- Non esiste segmentazione di rete (tutti i container possono comunicare tra loro senza restrizioni).

## 5. Checklist di Hardening (CIS-like)

In base alle analisi effettuate tramite [Trivy](https://github.com/aquasecurity/trivy) delle immagini di cui è composta l'applicazione, e alla rilevazione di misconfigurations nel Compose, ho ricavato una checklist di hardening.
Quest'ultima definisce delle pratiche mirate a ridurre la superficie di attacco delle immagini, oltre a fornire anche best-practices sulla definizione e messa in sicurezza del Compose.

### Livello Immagine (Dockerfile)

- [1] **Minimal Base Image:** Sostituzione di `latest` con immagini leggere (es. `alpine`).
- [2] **Version Pinning:** Utilizzo di tag specifici e immutabili.
- [3] **Pacchetti minimi:** Rimozione di strumenti di sistema inutili al runtime (es. `curl`, `bash`).
- [3] **Utente Non-Privilegiato:** Creazione e utilizzo di un utente `non-root` con permessi ristretti (direttiva `USER`).
- [4] **Nessun Segreto:** Nessuna password o chiave API hardcoded nei layer dell'immagine.

### Livello Runtime (Docker Compose)

- [5] **Gestione Segreti:** Password iniettate tramite file `.env` o secret store esterni.
- [6] **Isolamento Filesystem:** Container avviati in modalità sola lettura (`read_only: true`).
- [7] **Riduzione Privilegi (Capabilities):** Rimozione dei poteri del kernel superflui (`cap_drop: - ALL`).
- [8] **Blocco Escalation:** Prevenzione dell'acquisizione di nuovi diritti (`security_opt: - no-new-privileges:true`).
- [9] **Segmentazione Rete:** Creazione di reti isolate (es. il proxy Nginx non deve stare sulla stessa rete interna tra Node e Redis).
- [10] **Resilienza:** Healthcheck configurati per monitorare lo stato di salute reale dei servizi.
