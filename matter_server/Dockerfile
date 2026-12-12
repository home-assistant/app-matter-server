# Matter Server image, updated by Renovate
ARG BUILD_FROM=ghcr.io/matter-js/matterjs-server:1.6.1@sha256:5591f9f65926ca4b13b34cfd9c9888cb9d9ee9f147fe0b04c8e025cbeeee0eb7
FROM ${BUILD_FROM} AS matter-server

# Keep the Debian release and Node.js major version in step with the Matter
# Server image: its native modules are compiled for them.
# The app runs as root, the default user of this image: s6-overlay and Bluetooth
# via Noble raw HCI access require it.
FROM node:24-trixie-slim@sha256:dba4ec110a0d6a2f5c030319586a231e634325e344b80577e25f9cbf303aa6f7

COPY --from=matter-server /app /app

# Default ENV
ENV \
    LOG_LEVEL="" \
    MATTER_LOG_FORMAT="ansi" \
    LANG="C.UTF-8" \
    DEBIAN_FRONTEND="noninteractive" \
    CURL_CA_BUNDLE="/etc/ssl/certs/ca-certificates.crt" \
    S6_BEHAVIOUR_IF_STAGE2_FAILS=2 \
    S6_CMD_WAIT_FOR_SERVICES_MAXTIME=0 \
    S6_CMD_WAIT_FOR_SERVICES=1 \
    S6_SERVICES_READYTIME=50

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Build Args
ARG \
    BASHIO_VERSION=0.20.0 \
    TEMPIO_VERSION=2026.07.0 \
    S6_OVERLAY_VERSION=3.2.3.2

# Base system
WORKDIR /usr/src
ARG TARGETARCH

RUN \
    set -x \
    && apt-get update && apt-get install -y --no-install-recommends \
        bash \
        jq \
        tzdata \
        curl \
        ca-certificates \
        xz-utils \
        iproute2 \
        iputils-ping \
    && mkdir -p /usr/share/man/man1 \
    \
    && if [ -z "${TARGETARCH}" ]; then \
        echo "TARGETARCH is not set, please use Docker BuildKit for the build." && exit 1; \
    fi \
    && case "${TARGETARCH}" in \
        amd64) \
            S6_OVERLAY_ARCH="x86_64" \
            TEMPIO_ARCH="amd64" \
            ;; \
        arm64) \
            S6_OVERLAY_ARCH="aarch64" \
            TEMPIO_ARCH="aarch64" \
            ;; \
        *) echo "Unsupported TARGETARCH: ${TARGETARCH}" && exit 1 ;; \
    esac \
    \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-${S6_OVERLAY_ARCH}.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-noarch.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-symlinks-arch.tar.xz" \
        | tar Jxvf - -C / \
    && curl -L -f -s "https://github.com/just-containers/s6-overlay/releases/download/v${S6_OVERLAY_VERSION}/s6-overlay-symlinks-noarch.tar.xz" \
        | tar Jxvf - -C / \
    && mkdir -p /etc/fix-attrs.d \
    && mkdir -p /etc/services.d \
    \
    && curl -L -f -s -o /usr/bin/tempio \
        "https://github.com/home-assistant/tempio/releases/download/${TEMPIO_VERSION}/tempio_${TEMPIO_ARCH}" \
    && chmod a+x /usr/bin/tempio \
    \
    && mkdir -p /usr/src/bashio \
    && curl -L -f -s "https://github.com/hassio-addons/bashio/archive/v${BASHIO_VERSION}.tar.gz" \
        | tar -xzf - --strip 1 -C /usr/src/bashio \
    && mv /usr/src/bashio/lib /usr/lib/bashio \
    && ln -s /usr/lib/bashio/bashio /usr/bin/bashio \
    \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/src/*

# S6-Overlay
WORKDIR /root
ENTRYPOINT ["/init"]

COPY rootfs /

HEALTHCHECK --interval=60s --timeout=10s --start-period=900s --start-interval=5s --retries=6 \
    CMD curl -fsS -o /dev/null -m 5 http://localhost:5580/health || exit 1

LABEL \
    org.opencontainers.image.title="Home Assistant App: Matter Server" \
    org.opencontainers.image.description="Matter WebSocket Server for Home Assistant Matter support." \
    org.opencontainers.image.source="https://github.com/home-assistant/app-matter-server" \
    org.opencontainers.image.licenses="Apache License 2.0"
