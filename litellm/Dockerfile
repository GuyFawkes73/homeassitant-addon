ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-debian:bookworm
FROM ${BUILD_FROM}

# Installazione dipendenze di sistema e compilazione Python 3.13
RUN apt-get update && apt-get install -y --no-install-recommends \
    wget \
    build-essential \
    libssl-dev \
    zlib1g-dev \
    libbz2-dev \
    libreadline-dev \
    libsqlite3-dev \
    libffi-dev \
    liblzma-dev \
    curl \
    jq \
    bash \
    nodejs \
    npm \
    gosu \
    && rm -rf /var/lib/apt/lists/*

# Download e compilazione Python 3.13.1 dai sorgenti ufficiali
ENV PYTHON_VERSION=3.13.1
RUN wget https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tgz && \
    tar -xzf Python-${PYTHON_VERSION}.tgz && \
    cd Python-${PYTHON_VERSION} && \
    ./configure --enable-optimizations --prefix=/usr/local && \
    make -j$(nproc) && \
    make altinstall && \
    cd / && \
    rm -rf Python-${PYTHON_VERSION} Python-${PYTHON_VERSION}.tgz

# Impostazione Python 3.13 come default di sistema
RUN update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.13 100 && \
    update-alternatives --install /usr/bin/python python /usr/local/bin/python3.13 100

# Aggiornamento pip e installazione LiteLLM 1.112.2 e Prisma 0.11.0
RUN python3 -m pip install --no-cache-dir --upgrade pip && \
    python3 -m pip install --no-cache-dir --break-system-packages \
    "litellm[proxy]==1.112.2" \
    "prisma==0.11.0" \
    "pyyaml==6.0.3"

# Setup utente e directory
RUN groupadd -r litellm && useradd -r -g litellm -d /opt/prisma -s /bin/bash -m litellm
RUN mkdir -p /data /config/litellm /opt/prisma/cache && chown -R litellm:litellm /data /config /opt/prisma

# Configurazione Prisma Cache e Home per evitare sovrascritture su /data
ENV HOME="/opt/prisma"
ENV PRISMA_CACHE_DIR="/opt/prisma/cache"

# Diamo i permessi all'utente litellm sulla directory di prisma in site-packages prima della generazione
RUN mkdir -p /usr/local/lib/python3.13/site-packages/prisma && \
    chown -R litellm:litellm /usr/local/lib/python3.13/site-packages/prisma

# Generazione Prisma Client nativa come utente non-root litellm
RUN SCHEMA_PATH=$(python3 -c "import litellm; import os; print(os.path.join(os.path.dirname(litellm.__file__), 'proxy', 'schema.prisma'))") && \
    gosu litellm python3 -m prisma generate --schema=$SCHEMA_PATH

# Copia script di avvio (s6-overlay)
COPY rootfs/ /

WORKDIR /data

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:4000/health/liveliness || exit 1
