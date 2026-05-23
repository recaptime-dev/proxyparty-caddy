# syntax=docker/dockerfile:1
FROM caddy:2-builder-alpine as builder

# always build the latest Caddy version with plugins
ARG CADDY_VERSION=latest

RUN xcaddy build ${CADDY_VERSION} \
      --with github.com/caddy-dns/cloudflare \
      #--with github.com/caddy-dns/vercel \
      --with github.com/caddy-dns/netlify \
      --with github.com/ss098/certmagic-s3 \
      --with github.com/caddy-dns/digitalocean \
      --with github.com/caddy-dns/desec \
      --with github.com/caddy-dns/hetzner \
      --output /go/bin/caddy

FROM caddy:alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

# image metadata stuff
LABEL org.opencontainers.image.title='Caddy-based proxyparty server for Recap Time Squad HQ' \
    org.opencontainers.image.description="Caddy with DNS plugins for different DNS providers we support plus S3 support for certmagic" \
    org.opencontainers.image.source=https://gitlab.com/recaptime-dev/infra/proxyparty-caddy \
    org.opencontainers.image.url='https://proxyparty.recaptime.dev' \
    org.opencontainers.image.vendor='Recap Time Squad' \
    org.opencontainers.image.authors="Andrei Jiroh Halili <ajhalili2006@crew.recaptime.dev>" \
    org.opencontainers.image.licenses='MPL-2.0' \
    org.opencontainers.image.documentation='ttps://gitlab.com/recaptime-dev/infra/proxyparty-caddy/blob/main/README.md'

WORKDIR /var/lib/caddy
COPY pages /var/lib/caddy/pages

EXPOSE 80 443
ENTRYPOINT [ "caddy" ]
CMD [ "run", "--config", "/etc/caddy/Caddyfile", "--watch", "--resume" ]
