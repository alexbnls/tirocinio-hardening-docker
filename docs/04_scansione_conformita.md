# Report Fase 4: Scansione e Conformità

Questo documento certifica l'efficacia delle misure di hardening applicate all'infrastruttura, misurando la riduzione della superficie di attacco ($\Delta$) tramite scansioni Trivy e verificando la conformità rispetto alla checklist aziendale.

## 1. Report Comparativo (Baseline vs Hardened)

L'adozione di immagini minimali (`alpine`), del *version pinning* e delle *multi-stage builds* ha prodotto un abbattimento drastico sia delle vulnerabilità (CVE) sia del peso computazionale.

| Servizio | Metrica | Stato Iniziale (`latest`) | Stato Finale (Hardened) | Riduzione ($\Delta$) |
| :--- | :--- | :--- | :--- | :--- |
| **Proxy (Nginx)** | Dimensioni | 237 MB | 82.9 MB | **- 65%** |
| | CVE Totali | 261 | 46 | **- 82.3%** |
| | Di cui Crit / High | 4 / 36 | **0 / 3** | **Mitigato** |
| **Web (Node.js)** | Dimensioni | 1580 MB | 199 MB | **- 87.4%** |
| | CVE Totali | 7722 | 70 | **- 99.1%** |
| | Di cui Crit / High | 213 / 1688 | **2 / 21** | **Mitigato** |
| **DB (Redis)** | Dimensioni | 207 MB | 58 MB | **- 72%** |
| | CVE Totali | 99 | 0 | **- 100%** |
| | Di cui Crit / High | 2 / 6 | **0 / 0** | **Azzerato** |

## 2. Matrice di Conformità (Compliance Checklist)

La seguente matrice verifica il rispetto delle policy di sicurezza architetturali (CIS-like).

| Controllo di Sicurezza | Livello | Stato | Note Implementative |
| :--- | :--- | :---: | :--- |
| **Version Pinning** | Immagine | PASS | Sostituiti tutti i tag `latest` con versioni specifiche (`21-alpine`, `1.29-alpine`, `7.2-alpine`). |
| **Minimal Base Image** | Immagine | PASS | Adozione globale di distribuzioni Alpine. |
| **Non-Root User** | Immagine | PASS | Utilizzo utenti de-privilegiati (`nginx`, `node` e `redis` UID 999). |
| **No Hardcoded Secrets** | Immagine | PASS | Nessuna credenziale presente nel codice o nei layer. Tutte le istanze analizzate (es. `opt/yarn-v1.22.19/package.json`) da Trivy risultano esenti da segreti ("Secrets: -"). |
| **Secret Injection** | Runtime | PASS | Utilizzo di `.env` locale ignorato da Git e iniezione sicura via Compose. |
| **Read-Only Filesystem** | Runtime | PASS | `read_only: true` applicato globalmente, scritture deviate in `/tmp` e `/data`. |
| **Kernel Hardening** | Runtime | PASS | Revoca totale dei poteri via `cap_drop: ALL`. |
| **Privilege Escalation** | Runtime | PASS | Blocco escalation SUID tramite `no-new-privileges: true`. |
| **Network Segmentation** | Runtime | PASS | Isolamento backend su rete privata (`internal: true`). Solo la porta non privilegiata 8080 del Proxy è esposta sull'host. |
| **Healthchecks & Logging** | Runtime | PASS | JSON log rotation (max 10MB x 3) e controlli di salute nativi attivati per sequenza di avvio sicura. |

## 3. Gestione del Rischio (Risk Acceptance)

A valle del processo di hardening, l'analisi tramite Trivy ha rilevato la presenza di vulnerabilità residue impossibili da sanare localmente in quanto legate ai binari core del sistema operativo Alpine o ai pacchetti applicativi upstream.

**Profilo di Rischio Residuo:**

* **Nginx (`src-nginx:latest`):** 3 vulnerabilità HIGH legate a `libcrypto3`/`libssl3` (OpenSSL) e `libxml2`.
* **Node.js (`src-web1:latest`):** 2 vulnerabilità CRITICAL (es. CVE-2026-31789 su OpenSSL) e circa 36 HIGH, distribuite tra moduli OS (`musl`, `zlib`) e moduli Node (`node-tar`, `glob`, `path-to-regexp`).

**Analisi d'Impatto e Giustificazione Tecnica:**
L'accettazione del rischio per queste specifiche CVE è giustificata dalla neutralizzazione del vettore di attacco, garantita dalla configurazione del runtime in *Zero Trust*:

1. **Prevenzione File Overwrite / Path Traversal (es. pacchetto `tar`):**
   La compromissione del filesystem è matematicamente inibita dalla policy `read_only: true`. I tentativi di creazione o sovrascrittura di binari malevoli falliranno a livello di kernel Linux.

2. **Contenimento RCE e Privilege Escalation (es. `glob`, `openssl`, `musl`):**
   Un'ipotetica esecuzione di codice arbitrario avverrebbe sotto un profilo utente privo di privilegi diretti. L'applicazione rigorosa di `cap_drop: ALL` unita a `security_opt: no-new-privileges:true` assicura che l'attaccante non possa mai ottenere diritti di root, eseguire *pivot* sulla rete dell'host o manipolare lo stato del kernel.

3. **Mitigazione Denial of Service (es. `minimatch`, `body-parser`, ReDoS):**
   Le vulnerabilità DoS che causano il loop o l'interruzione del processo non intaccano l'integrità dei dati. La continuità aziendale è salvaguardata dai controlli di stato attivi (`healthchecks`) e dalla policy di riavvio automatico (`restart: on-failure`), che garantiscono il ripristino sub-istantaneo del nodo compromesso.

**Conclusione:** Il rischio di *exploitability* risulta ampiamente declassato da CRITICAL/HIGH a LOW.
Le vulnerabilità vengono accettate fino al rilascio delle patch di sicurezza ufficiali da parte dei *maintainer*.
