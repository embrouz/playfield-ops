FROM nginx:alpine

COPY --chmod=0644 nginx.conf /etc/nginx/nginx.conf
COPY --chmod=0644 index.html /usr/share/nginx/html/index.html

USER nginx
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
    CMD wget -qO- http://127.0.0.1:8080/ | grep -q "Deployment check" && \
        wget -qO- http://127.0.0.1:8080/healthz | grep -qx ok
ENTRYPOINT ["nginx", "-g", "daemon off;"]
