FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY robots.txt /usr/share/nginx/html/robots.txt
COPY sitemap.xml /usr/share/nginx/html/sitemap.xml
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Копируем сертификаты в контейнер
RUN mkdir -p /etc/nginx/certs
COPY gamesave.localhost.pem /etc/nginx/certs/
COPY gamesave.localhost-key.pem /etc/nginx/certs/

EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]