#Usiamo immagine non privilegiata
FROM nginxinc/nginx-unprivileged:1.29-alpine

#Rimuoviamo la configurazione default
RUN rm /etc/nginx/conf.d/default.conf

#Copiamo configurazione personalizzata
COPY nginx.conf /etc/nginx/conf.d/default.conf