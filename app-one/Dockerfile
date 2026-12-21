FROM nginx:1.31.11@sha256:b7045cf4e8f06ed868be035be6769cf74868104a44c0f137edb65385c9ebbae1

COPY index.html /usr/share/nginx/html/index.html

User nginx

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
