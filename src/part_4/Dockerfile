FROM nginx:latest

COPY nginx.conf /etc/nginx/nginx.conf
COPY hello.c /

RUN apt-get update && \
    apt-get install -y libfcgi-dev spawn-fcgi gcc && \
    rm -rf /var/lib/apt/lists/*

RUN gcc hello.c -lfcgi -o hello

EXPOSE 8080

CMD ["sh", "-c", "spawn-fcgi -p 8080 ./hello && nginx -g 'daemon off;'"]