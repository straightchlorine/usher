# --- build ---
FROM --platform=$BUILDPLATFORM node:26-alpine@sha256:6bd9ab43c0ec0190ca7b2d193906cb8b7edf6e7f4afa43ddeccd6452710bffb5 AS build

# set working dir and copy the lockfile
WORKDIR /app
COPY package.json package-lock.json ./

# install the deps and copy the rest of the application
RUN npm ci
COPY . .

# VITE_* baked into the bundle at build time, not read at runtime;
# since api is behind nginx reverse proxy - url stays relative
ARG VITE_API_URL=/api
ENV VITE_API_URL=$VITE_API_URL

# build
RUN npm run build

# --- runtime (nginx) ---
FROM nginxinc/nginx-unprivileged:stable-alpine-slim@sha256:5d8bb9437d74a600ec5dbf90c035451c724dc33eac8d3a71078f6f8612c345f6

# TODO: drop once rebuilt digest ships them (musl CVE-2026-107891, zlib CVE-2026-85091)
USER root

# The base image pins nginx=<version> in /etc/apk/world, so an `apk upgrade` doesn't
# change nginx; `apk add nginx` drops the pin.
#
# The build stage is cached independently of the package index, so a cached layer
# would keep serving the old (vulnerable) apk packages. Referencing an ARG in the
# RUN makes the layer rehash when the value changes; bump it to pull patched
# packages (e.g. after a Trivy HIGH in busybox/openssl).
ARG APK_CACHE_BUST=2026-12-08
RUN echo "apk cache bust: ${APK_CACHE_BUST}" \
    && apk add --no-cache --upgrade nginx \
    && apk upgrade --no-cache
USER 101

# the build, and the config rendered by the entrypoint (envsubst) at start
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf

# USHER_API_URL: scheme://host:port
# since proxy_pass uses it as a variable, nginx resolves the host per request and
# starts before the API exists.
ENV USHER_API_URL=http://usher:8080

# since such case would lead to host being not found in upstream and using outdated
# ips, system's DNS lookup is necessary.
#
# This var makes the entrypint copy the nameservers from /etc/resolv.conf into
# NGINX_LOCAL_RESOLVERS for the template.
# NOTE: search domains are ignored - use fqdn!
ENV NGINX_ENTRYPOINT_LOCAL_RESOLVERS=1

# only these are substituted, nginx's own $variables survive
ENV NGINX_ENVSUBST_FILTER="^(USHER_API_URL|NGINX_LOCAL_RESOLVERS)$"

# expose the port (unprivileged)
EXPOSE 8080
