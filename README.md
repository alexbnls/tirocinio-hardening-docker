# Docker Container Hardening - Progetto di Tirocinio

**Progetto di Tirocinio Universitario**:

* **Candidato:** Alessandro De Bonis
* **Tutor Accademico:** Prof. Arcangelo Castiglione

---

> ⚠️ **Nota**: Il deliverable (documento) finale risiede in `docs/05_guida_template.md`

Questo repository contiene l'intero lavoro di analisi, mitigazione e messa in sicurezza (hardening) di un'infrastruttura a microservizi basata su Docker.

Il progetto **accademico** dimostra la transizione da un'architettura di base altamente vulnerabile a un ambiente *Zero Trust Execution Environment*, applicando rigorosamente le best practice di sicurezza CIS-like sia in fase di build (immagini) che a runtime (orchestrazione).

## Struttura del Repository

Il progetto è organizzato in modo da mostrare il "prima", il "durante" e il "dopo" del processo di hardening:

> **Baseline di partenza:** L'auditing iniziale (Fase 1) è stato condotto sull'applicazione demo ufficiale [dockersamples/nginx-node-redis](https://github.com/dockersamples/nginx-node-redis).

* **`src/` (Hardened):** Contiene il codice dell'applicazione messa in sicurezza. Qui si trovano i `Dockerfile` ottimizzati (multi-stage) e il `compose.yml` blindato con le restrizioni di kernel e di rete.
* **`docs/` (Reportistica):** Contiene la documentazione dettagliata di ogni singola fase del tirocinio:
  * `00_pipeline.md`: Flusso di lavoro generale.
  * `01_baseline.md`: Analisi iniziale delle vulnerabilità.
  * `02_hardening.md`: Ottimizzazione strutturale delle immagini.
  * `03_hardening_runtime.md`: Blindatura dell'orchestrazione e isolamento di rete.
  * `04_scansione_conformita.md`: Auditing finale, calcolo del delta di sicurezza ($\Delta$) e Risk Acceptance.
  * `05_guida_template.md`: Guida operativa e template riusabili per il team.
  * `scans/`: Log grezzi generati dallo scanner di sicurezza *Trivy* (pre e post intervento).

## Risultati Raggiunti

Tramite l'utilizzo combinato di immagini minimali (`alpine`), *version pinning*, utenti non privilegiati e restrizioni a livello di demone Docker, il progetto ha ottenuto:

* Un abbattimento delle vulnerabilità (CVE) fino al **99.1%** sulle immagini applicative.
* Una riduzione del peso computazionale e dimensionale delle immagini fino all'**87%**.
* La mitigazione totale dei vettori di attacco per l'escalation dei privilegi, il *lateral movement* e la compromissione del filesystem locale.

## Come avviare l'infrastruttura

Per testare l'infrastruttura messa in sicurezza, assicurati di avere Docker e Docker Compose installati sul tuo sistema.

1. Clona il repository ed entra nella cartella sorgente sicura:

```bash
   cd src
```

2. Crea il file per l'iniezione dei segreti (ignorato da Git):

```bash
echo "REDIS_PASSWORD=passwordsicura" > .env
```

3. Costruisci le immagini ottimizzate e avvia i container in background:

```bash
docker compose up -d --build
```

4. Verifica lo stato dei servizi:

```bash
docker compose ps
```

*Nota: L'applicazione sarà accessibile in modo sicuro solo sulla porta 8080 dell'host, tramite il proxy Nginx (<http://localhost:8080>).*
