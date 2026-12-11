# Pin een vaste Pixi-versie (zie beschikbare tags op github.com/prefix-dev/pixi-docker)
ARG PIXI_VERSION=0.86.0
FROM ghcr.io/prefix-dev/pixi:${PIXI_VERSION}-jammy

# curl is nodig voor de healthcheck (zit niet in het pixi-image)
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Eerst alleen de dependency-bestanden kopiëren, zodat deze laag gecachet wordt
COPY pixi.toml pixi.lock /app/
RUN pixi install --locked

# Daarna pas de rest van het project
COPY LICENSE README.md /app/
COPY src/ /app/src/
COPY env/ /app/env/
COPY data/ /app/data/
COPY scripts/ /app/scripts/

RUN mkdir -p /app/logs

# TODO: Download schemas, zie https://github.com/delta-agents/talk-with-fews/issues/55
# RUN pixi run download-schemas

EXPOSE 8000

HEALTHCHECK CMD curl --fail http://localhost:8000/docs || exit 1

ENTRYPOINT ["/bin/sh", "-c", "pixi run init-fews-connections & pixi run start"]
