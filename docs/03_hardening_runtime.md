# Report Fase 3: Hardening Runtime e Compose

Questo documento descrive le contromisure di sicurezza applicate a livello di orchestrazione (`compose.yml`) per isolare i servizi a runtime, ridurre i privilegi operativi del kernel e garantire la resilienza dell'intera infrastruttura.

## 1. Segmentazione della Rete e Limitazione delle Porte

Per impostazione predefinita, Docker inserisce tutti i container in un'unica rete nativa esposta. Per mitigare il rischio di movimento laterale (lateral movement) in caso di compromissione, l'architettura è stata divisa in due canali isolati:

- `frontend`: Rete condivisa esclusivamente tra il proxy Nginx e i nodi applicativi Node.js (`web1`, `web2`).
- `backend`: Rete isolata con direttiva `internal: true`. Collega le app Node.js al database Redis. Il proxy Nginx è escluso da questa rete, rendendo il database totalmente invisibile e irraggiungibile dall'esterno.

Inoltre, sono state rimosse tutte le mappature delle porte sull'host per i servizi `web1`, `web2` e `redis`. L'unico punto di ingresso esposto verso il sistema ospitante è la porta **8080** di Nginx.

## 2. Restrizioni del Filesystem e Hardening del Kernel

Il runtime di ogni container è stato vincolato al principio del privilegio minimo attraverso quattro direttive chiave:

- `read_only: true`: Il file system principale di tutti i container è montato in sola lettura. Un eventuale utente malintenzionato non può modificare i file binari esistenti né scaricare script malevoli sul disco virtuale.

- `tmpfs`: Per consentire il corretto funzionamento dei servizi senza compromettere il blocco del filesystem, sono stati montati piccoli spazi di archiviazione temporanei direttamente in memoria RAM (`/tmp` per Nginx e Node, `/data` per Redis). Questi dati vengono eliminati allo spegnimento del container.

- `cap_drop: - ALL`: Sono state revocati tutti i privilegi del kernel. I processi nei container non possono manipolare le tabelle di rete, l'orologio di sistema o i processi degli altri utenti.

- `security_opt: - no-new-privileges:true`: Impedisce ai processi del container di acquisire nuovi privilegi a runtime tramite binari SUID (ad esempio tentativi di escalation tramite `sudo` o `su`).

## 3. Gestione Sicura dei Segreti (Iniezione Dinamica)

Le credenziali in chiaro sono state completamente rimosse dal codice sorgente (`server.js`) e dal file Compose.

I segreti vengono definiti nel file locale ed esterno `.env` (ovviamente escluso dal versioning Git tramite `.gitignore`).

A runtime, Docker Compose inietta la variabile `${REDIS_PASSWORD}` sia nel database (tramite il comando di avvio `--requirepass`) sia nei nodi web tramite le variabili d'ambiente protette, garantendo un'autenticazione sicura senza persistenza nei layer delle immagini.

## 4. Monitoraggio dello Stato (Healthcheck) e Log Rotation

Per evitare l'esaurimento delle risorse e monitorare lo stato reale dei servizi, sono stati introdotti meccanismi di controllo e limitazione:

- **Healthcheck Nativi**:
  - `redis`: Verifica la stabilità del database tramite il comando interno `redis-cli ping`.
  - `nginx`: Interroga localmente il proxy tramite `wget` per assicurarsi che risponda correttamente alle richieste HTTP.
  - `condition: service_healthy` applicata ai nodi `depends_on` garantisce che l'ordine di avvio sia sequenziale e che nessun servizio riceva traffico prima di essere effettivamente pronto.

- **Log Rotation Coerente**: Attraverso gli YAML Anchors (`&default-logging`), è stata imposta una policy di tracciamento per tutti i servizi basata sul driver `json-file`. La dimensione massima di ogni file è limitata a 10MB con una rotazione massima di 3 file, prevenendo i tentativi di attacco Denial of Service (DoS) basati sul riempimento del disco tramite log bombing.
