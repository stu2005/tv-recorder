# syntax=docker/dockerfile:1

# ==========================================
# Stage 1: stz2012/epgdump のビルド
# ==========================================
FROM buildpack-deps:trixie AS epgdump-builder

WORKDIR /src
RUN <<'EOF' bash -ex
    git clone --depth 1 https://github.com/stz2012/epgdump.git .
    make -j$(nproc)
    mkdir -p /build/usr/local/bin
    cp epgdump /build/usr/local/bin/
EOF


# ==========================================
# Stage 2: 最終実行イメージ (Debian Trixie)
# ==========================================
FROM debian:13.8-slim
ARG DEBIAN_FRONTEND=noninteractive
ENV TZ="Asia/Tokyo"

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    apt-get update
    apt-get install -y --no-install-recommends \
      curl ca-certificates libxml2-utils procps

    ARCH=$(dpkg --print-architecture)

    # grep -oE で確実に .deb のダウンロード URL だけを抽出 (1行JSON対策 + プレリリース除外)
    RECISDB_URL=$(curl -fsSL -H "User-Agent: DockerBuild" "https://api.github.com/repos/kazuki0824/recisdb-rs/releases" \
      | grep -oE "https://github\.com/kazuki0824/recisdb-rs/releases/download/[^\"]+_${ARCH}\.deb" \
      | grep -vE "rc|alpha|beta" \
      | head -n 1)

    if [ -z "$RECISDB_URL" ]; then
        echo "エラー: recisdb の deb パッケージが見つかりませんでした" >&2
        exit 1
    fi

    curl -fsSL "$RECISDB_URL" -o /tmp/recisdb.deb
    apt-get install -y --no-install-recommends /tmp/recisdb.deb
    rm -f /tmp/recisdb.deb

    rm -rf /var/lib/apt/lists/*
EOF

# ビルドした epgdump を配置
COPY --from=epgdump-builder /build/usr/local/ /usr/local/

WORKDIR /opt/tvchannels-scan/

# 動作テスト
RUN <<'EOF' bash -ex
    recisdb -V
    epgdump -v || true
    which xmllint
EOF

ENTRYPOINT ["/bin/sh", "-c", "if [ -f /opt/tvchannels-scan/scanner ]; then exec /opt/tvchannels-scan/scanner; else echo 'scanner not found' && exit 1; fi"]