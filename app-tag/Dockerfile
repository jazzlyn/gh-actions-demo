FROM nginx:1.31.11@sha256:cacb487b866d9ff19a3c0080eff3cd5279eb9fdf7cb87a8d7b2a48670c558d05

COPY index.html /usr/share/nginx/html/index.html

User nginx

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
