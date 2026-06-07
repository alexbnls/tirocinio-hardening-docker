# BUILD STAGE
FROM node:21-alpine AS builder

WORKDIR /usr/src/app

#Copiamo i manifesti per sfruttare la cache
COPY package.json package-lock.json ./

#Installiamo le dipendenze
RUN npm ci

#Copiamo il source code
COPY ./server.js ./

# PRODUCTION STAGE
FROM node:21-alpine AS runner

#Per ottimizzare prestazioni in produzione
ENV NODE_ENV=production

WORKDIR /usr/src/app

#Assegniamo owner alla cartella di lavoro usando utente preconfigurato
RUN chown -R node:node /usr/src/app

#Copia dal builder solo il necessario, cambiando owner
COPY --from=builder --chown=node:node /usr/src/app/package.json ./
COPY --from=builder --chown=node:node /usr/src/app/node_modules/ ./node_modules/
COPY --from=builder --chown=node:node /usr/src/app/server.js ./

#Usiamo node come user togliendo root
USER node

#Esponiamo la porta corretta, maggiore di 1024 per non-root users
EXPOSE 3000

CMD ["npm","start"]
