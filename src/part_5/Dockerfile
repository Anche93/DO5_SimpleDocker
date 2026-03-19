FROM nginx:1.27.4

COPY nginx.conf /etc/nginx/nginx.conf
COPY hello.c /

RUN apt-get update && \
    apt-get install -y libfcgi-dev spawn-fcgi gcc && \
    gcc hello.c -lfcgi -o hello && \
    rm -rf /var/lib/apt/lists/*  

RUN chown nginx:nginx /etc/nginx/nginx.conf && \
    chown nginx:nginx /hello && \
    chown -R nginx:nginx /var/cache/nginx && \
    mkdir -p /var/run/nginx && \
    chown -R nginx:nginx /var/run/nginx && \
    chmod 755 /var/run/nginx && \
    touch /var/run/nginx.pid && \
    chown nginx:nginx /var/run/nginx.pid && \
    chmod g-s usr/sbin/unix_chkpwd && \
	chmod u-s usr/bin/newgrp && \
	chmod u-s usr/bin/passwd && \
	chmod u-s usr/bin/mount && \
	chmod u-s usr/bin/umount && \
	chmod u-s usr/bin/chfn && \
	chmod g-s usr/bin/expiry && \
	chmod u-s usr/bin/su && \
	chmod g-s usr/bin/chage && \
	chmod u-s usr/bin/gpasswd && \
	chmod u-s usr/bin/chsh

USER nginx

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD curl -f http://localhost/ || exit 1

CMD ["sh", "-c", "spawn-fcgi -p 8080 ./hello && nginx -g 'daemon off;'"]