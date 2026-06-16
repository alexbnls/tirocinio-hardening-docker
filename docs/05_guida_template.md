# Guida Operativa all'Hardening dei Container & Template Riusabili

Questa guida definisce gli standard di sicurezza aziendali per lo sviluppo e il deploy di applicazioni containerizzate. Ogni nuovo microservizio deve rispettare le seguenti direttive architetturali per superare i test di conformità (CIS-like).

## 1. Le cinque regole per il Team di Sviluppo

1. **Mai usare il tag `latest`** (Version Pinning & Minimal Base):
Usa sempre tag specifici legati alla versione esatta (es. `node:21-alpine`). Preferisci distribuzioni minimali come `alpine` per ridurre la superficie di attacco e il peso dell'immagine.

2. **Evitare l'utente `root`**:
Di default, Docker esegue i processi come amministratore. Crea e assegna sempre un utente de-privilegiato (es. `USER node` o `USER nginx`) all'interno del Dockerfile.

3. **Multi-stage Builds obbligatorie**:
L'ambiente di compilazione non deve mai finire in produzione. Usa build a più stadi per separare l'installazione delle dipendenze pesanti dall'artefatto finale pulito.

4. **I Segreti non vivono nel codice**:
Password, token e chiavi API non devono mai essere scritti nei file sorgente o nelle direttive `ENV` del Dockerfile. Usa esclusivamente file `.env` (ignorati da Git) e passali a runtime.

5. **Zero Trust a Runtime**:
I container non si fidano né di chi li esegue né degli altri container. Devono girare con un filesystem in sola lettura (`read_only: true`), senza privilegi del kernel Linux (`cap_drop: ALL`) e isolati su reti dedicate (`internal: true`).

## 2. Template Riusabili

Questi template contengono già le best practice cablate e sono pronti per essere copiati, incollati e adattati per i futuri microservizi.

### 2.1 Template: Dockerfile (Multi-stage & Non-Root)

```Dockerfile
# STAGE 1: Builder
FROM node:21-alpine AS builder

WORKDIR /usr/src/app

# Copia solo i file delle dipendenze per sfruttare la cache di Docker
COPY package*.json ./
RUN npm ci --omit=dev

# Copia il resto del codice sorgente
COPY . .

# STAGE 2: Runner
FROM node:21-alpine AS runner

# Imposta l'ambiente di produzione
ENV NODE_ENV=production
WORKDIR /usr/src/app

# Assegna la proprietà della cartella all'utente non-root nativo 'node'
RUN chown -R node:node /usr/src/app

# Copia gli artefatti dal builder
COPY --from=builder --chown=node:node /usr/src/app/node_modules ./node_modules
COPY --from=builder --chown=node:node /usr/src/app/package.json ./
COPY --from=builder --chown=node:node /usr/src/app/src ./src

# Abbassa i privilegi prima di avviare il processo
USER node

EXPOSE 8080

CMD ["node", "src/server.js"]
```

### 2.2 Template: Docker Compose (Runtime Hardening)

```YAML
# Template riusabile per limitare il disco e prevenire attacchi DoS sui log
x-logging: &default-logging
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "3"

services:
  app-service:
    build: .
    ports:
      - "8080:8080" # Solo porte > 1024
    networks:
      - app_network
    env_file:
      - .env
    logging: *default-logging
    
    # --- BLOCCO HARDENING RUNTIME ---
    read_only: true
    tmpfs:
      - /tmp # Permette scritture temporanee vitali senza compromettere il FS
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
      
    # Controllo di stato nativo
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--spider", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

networks:
  app_network:
    driver: bridge
```

## 3. Demo e Validazione

Prima di ogni merge in produzione, è mandatorio eseguire la scansione del container. Usa [Trivy](https://github.com/aquasecurity/trivy) per validare il rispetto della policy.

```Bash
# Sostituire <image-name> con l'immagine appena generata
trivy image --severity HIGH,CRITICAL <image-name>
```

**Criteri di passaggio**:

- **CRITICAL**: Devono essere 0. Qualsiasi CVE critica non legata al sistema operativo di base blocca il rilascio.
- **HIGH**: Valutazione caso per caso. Se la CVE non dispone di una patch ufficiale, va documentata nel registro di Risk Acceptance, dimostrando come l'architettura `read_only` e `cap_drop` ne neutralizzi il vettore di attacco a runtime.
