ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-debian:bookworm
FROM ${BUILD_FROM}

# Installazione dipendenze di sistema
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3-pip \
    python3-dev \
    build-essential \
    curl \
    jq \
    bash \
    nodejs \
    npm \
    gosu \
    && rm -rf /var/lib/apt/lists/*

# Installazione LiteLLM e Prisma (versione 0.11.0 come richiesto da LiteLLM 1.72+)
RUN pip3 install --no-cache-dir --break-system-packages \
    "litellm[proxy]==1.72.6" \
    "prisma==0.11.0" \
    "pyyaml==6.0.2"

# Setup utente e directory
RUN groupadd -r litellm && useradd -r -g litellm -d /data -s /bin/bash -m litellm
RUN mkdir -p /data /config/litellm  && chown -R litellm:litellm /data /config

# Generazione Prisma Client in una directory scrivibile dall'utente
RUN SCHEMA_PATH=$(python3 -c "import litellm; import os; print(os.path.join(os.path.dirname(litellm.__file__), 'proxy', 'schema.prisma'))") && \
    python3 -m prisma generate --schema=$SCHEMA_PATH && \
    chown -R litellm:litellm /usr/local/lib/python3.11/dist-packages/prisma

# Copia script di avvio (s6-overlay)
COPY rootfs/ /

WORKDIR /data

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:4000/health/liveliness || exit 1
