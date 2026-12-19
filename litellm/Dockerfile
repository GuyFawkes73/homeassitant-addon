ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-debian:trixie
FROM ${BUILD_FROM}

# Installazione dipendenze di sistema e compilazione Python 3.13

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    jq \
    bash \
    nodejs \
    npm \
    gosu \
    python3 \
    python3-pip \
    python3-venv \
    && rm -rf /var/lib/apt/lists/*

#Crea un venv e installa dentro quello
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Aggiornamento pip e installazione LiteLLM 1.112.2 e Prisma 0.11.0
RUN python3 -m pip install --no-cache-dir --upgrade pip && \
    python3 -m pip install --no-cache-dir \
    "litellm[proxy]==1.112.7" \
    "prisma==0.11.0" \
    "pyyaml==6.0.3"

# Setup utente e directory
RUN groupadd -r litellm && useradd -r -g litellm -d /opt/prisma -s /bin/bash -m litellm
RUN mkdir -p /data /config/litellm /opt/prisma/cache && chown -R litellm:litellm /data /config /opt/prisma

# Configurazione Prisma Cache e Home per evitare sovrascritture su /data
ENV HOME="/opt/prisma"
ENV PRISMA_CACHE_DIR="/opt/prisma/cache"

# Diamo i permessi all'utente litellm sulla directory di prisma in site-packages prima della generazione
RUN chown -R litellm:litellm /opt/venv/lib/python*/site-packages/prisma

# Generazione Prisma Client nativa come utente non-root litellm
RUN SCHEMA_PATH=$(python3 -c "import litellm; import os; print(os.path.join(os.path.dirname(litellm.__file__), 'proxy', 'schema.prisma'))") && \
    gosu litellm python3 -m prisma generate --schema=$SCHEMA_PATH

# Copia script di avvio (s6-overlay)
COPY rootfs/ /

WORKDIR /data

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:4000/health/liveliness || exit 1
