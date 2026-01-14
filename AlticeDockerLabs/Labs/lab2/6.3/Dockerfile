FROM alpine AS stage1
LABEL maintainer="Altice"
RUN echo "Welcome to Altice Labs. Made with stages in the Dockerfile" > /opt/index.html

FROM nginx:alpine
LABEL maintainer="Altice"
COPY --from=stage1 /opt/index.html /usr/share/nginx/html/
ENTRYPOINT ["nginx", "-g", "daemon off;"]

