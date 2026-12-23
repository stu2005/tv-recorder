# syntax=docker/dockerfile:1
FROM debian:13.8-slim

WORKDIR /app/

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    apt-get update
    apt-get install -y --no-install-recommends curl ca-certificates libusb-1.0-0

    ARCH=$(dpkg --print-architecture)

    # 1. grep -oE で確実に .deb のダウンロード URL だけを抽出 (1行JSON対策 + プレリリース除外)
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

    # 2. isdb-scanner バイナリの直接取得
    UNAME_M=$(uname -m)
    case "$UNAME_M" in
        x86_64)          BIN_NAME="isdb-scanner" ;;
        aarch64|armv7l)  BIN_NAME="isdb-scanner-arm" ;;
        *) echo "Unsupported arch: $UNAME_M" && exit 1 ;;
    esac

    curl -fsSL "https://github.com/tsukumijima/ISDBScanner/releases/latest/download/${BIN_NAME}" -o /usr/local/bin/isdb-scanner
    chmod +x /usr/local/bin/isdb-scanner

    # 動作テスト
    recisdb -V
    isdb-scanner --version

    rm -rf /var/lib/apt/lists/*
EOF

ENTRYPOINT ["isdb-scanner"]