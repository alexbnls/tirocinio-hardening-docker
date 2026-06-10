# Report Fase 2: Hardening delle Immagini

L'obiettivo di questa fase è stato applicare le best practice di sicurezza a livello costruttivo (Dockerfile), eliminando le variabili temporali per garantire build riproducibili e riducendo drasticamente la superficie di attacco.

**Nota**: Redis impostato su minimal image nel `compose.yml`, siccome il Dockerfile non è presente ed usa una configurazione default.

## 1. Implementazioni Tecniche

- **Version Pinning & Alpine:** Sostituiti i tag `latest` con versioni specifiche basate su Alpine Linux, garantendo la **riproducibilità della build** nel tempo.
- **Multi-stage Build (Node.js):** Separato l'ambiente di compilazione da quello di esecuzione. Le dipendenze di sviluppo e la cache di npm non vengono copiate nell'immagine finale.
- **Utente Non-Privilegiato:** I container non vengono più eseguiti come `root`. È stato assegnato l'utente preesistente `node` all'applicazione web e usato un immagine ufficiale `nginx-unpriviliged` permettendo non-root user sul proxy.

## 2. Risultati di Ottimizzazione (Delta Dimensionale)

L'applicazione delle direttive ha portato a una massiccia riduzione del peso delle immagini, rimuovendo le librerie OS non essenziali.

| Servizio | Immagine Base | Dimensioni (Pre) | Dimensioni (Post) | Riduzione ($\Delta$) |
| :--- | :--- | :--- | :--- | :--- |
| **Node.js (Web)** | `node:21-alpine` | 1.58 GB | 199 MB | **-87.4%** |
| **Nginx (Proxy)** | `nginxinc/nginx-unprivileged:1.29-alpine` | 237 MB | 82.9 MB | **-65.2%** |
| **Redis (Database)** | `redis:7.2-alpine` | 207 MB | 58 MB | **-71.98%** |

## 3. Gestione Segreti (Preparazione)

È stato definito un file `.env` esterno (inserito in `.gitignore`) per rimuovere le credenziali in chiaro dal codice, predisponendo l'infrastruttura per l'iniezione sicura delle variabili nella successiva fase di runtime.
