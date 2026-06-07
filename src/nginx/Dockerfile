FROM nginx:1.29-alpine

#Rimuoviamo la configurazione default
RUN rm /etc/nginx/conf.d/default.conf

#Copiamo configurazione personalizzata
COPY nginx.conf /etc/nginx/conf.d/default.conf

#Cambiamo owner delle cartelle necessarie, per permettere all'utente non root di accedervi
RUN chown -R nginx:nginx /var/cache/nginx /var/run /var/log/nginx

#Incluso di default nell'immagine
USER nginx

EXPOSE 8080
