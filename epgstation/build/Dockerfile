# syntax=docker/dockerfile:1

# ==========================================
# Stage 1: 公式 EPGStation (Debian Trixie ARM64)
# ==========================================
FROM --platform=linux/arm64 l3tnun/epgstation:v3.0.0-beta4-debian AS epgstation-bin


# ==========================================
# Stage 2: JLS / delogo ビルド
# ==========================================
FROM --platform=linux/arm64 buildpack-deps:trixie AS jls-builder
ARG DEBIAN_FRONTEND=noninteractive
WORKDIR /src/

# deb-multimedia 公式 DEB822 形式から avisynth+-dev を導入
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    apt-get update
    apt-get install -y --no-install-recommends gpgv

    curl -fsSL https://www.deb-multimedia.org/pool/main/d/deb-multimedia-keyring/deb-multimedia-keyring_2024.9.1_all.deb -o /tmp/keyring.deb
    apt-get install -y --no-install-recommends /tmp/keyring.deb
    rm -f /tmp/keyring.deb

    cat <<'SOURCES' > /etc/apt/sources.list.d/deb-multimedia.sources
Types: deb
URIs: https://www.deb-multimedia.org
Suites: trixie
Components: main non-free
Signed-By: /usr/share/keyrings/deb-multimedia-keyring.pgp
Enabled: yes
SOURCES

    apt-get update
    apt-get install -y --no-install-recommends \
      avisynth+-dev \
      ninja-build cmake libboost-all-dev unzip
EOF

# JLS セットのビルド
RUN <<'EOF' bash -ex
    # 成果物の退避先ディレクトリを確実に作成
    mkdir -p /build

    git clone --depth 1 --recursive https://github.com/stu2005/JoinLogoScpTrialSetLinux /src/jls

    # パッケージ版 (/usr/include/avisynth) を直接参照するように書き換え
    find /src/jls/modules/ -name "Makefile" -exec sed -i 's@/usr/local/include/avisynth@/usr/include/avisynth@g' {} +

    # バイナリの格納先（絶対パスで固定）
    TARGET_DIR="/src/jls/modules/join_logo_scp_trial"
    mkdir -p "${TARGET_DIR}/bin"

    # chapter_exe
    cd /src/jls/modules/chapter_exe/src/
    sed -i '3i#include <cstdint>' compat.h
    make -j$(nproc)
    mv chapter_exe "${TARGET_DIR}/bin/"

    # logoframe
    cd /src/jls/modules/logoframe/src/
    make -j$(nproc)
    mv logoframe "${TARGET_DIR}/bin/"

    # join_logo_scp
    cd /src/jls/modules/join_logo_scp/src/
    make -j$(nproc)
    mv join_logo_scp "${TARGET_DIR}/bin/"

    # tsdivider
    cd /src/jls/modules/tsdivider/
    cmake . -GNinja -DCMAKE_BUILD_TYPE=Release
    ninja -j$(nproc)
    mv tsdivider "${TARGET_DIR}/bin/"

    # まとめたディレクトリを /build に移動
    mv "${TARGET_DIR}" /build/join_logo_scp_trial
EOF

# delogo のビルド (AviSynth+ プラグイン)
RUN <<'EOF' bash -ex
    curl -Lso /delogo.zip https://github.com/tobitti0/delogo-AviSynthPlus-Linux/archive/refs/heads/master.zip
    unzip -qq /delogo.zip -d /src/
    cd /src/delogo-AviSynthPlus-Linux-master/src/
    sed -i 's@/usr/local/include/avisynth@/usr/include/avisynth@g' Makefile
    make -j$(nproc)
    mkdir -p /build/usr/local/lib/avisynth/
    cp libdelogo.so /build/usr/local/lib/avisynth/
EOF


# ==========================================
# Stage 3: 成果物集約 (rootfs)
# ==========================================
FROM scratch AS rootfs

# EPGStation
COPY --from=epgstation-bin /app/ /app/
# AviSynth プラグイン
COPY --from=jls-builder /build/usr/local/ /usr/local/
# バイナリが最初から bin/ に揃っている join_logo_scp_trial
COPY --from=jls-builder /build/join_logo_scp_trial/ /join_logo_scp_trial/


# ==========================================
# Stage 4: 最終実行イメージ (Debian Trixie ARM64)
# ==========================================
FROM --platform=linux/arm64 node:26.14.0-trixie-slim

WORKDIR /app/
EXPOSE 8888
ENV TZ="Asia/Tokyo"
ARG DEBIAN_FRONTEND=noninteractive
VOLUME /app/data/ /app/thumbnail/ /app/recorded/

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    apt-get update
    apt-get install -y --no-install-recommends \
      curl ca-certificates gpgv gnupg procps ffmpeg \
      libboost-program-options1.83.0 libboost-filesystem1.83.0

    # deb-multimedia 公式 DEB822 から avisynth+ ランタイムをインストール
    curl -fsSL https://www.deb-multimedia.org/pool/main/d/deb-multimedia-keyring/deb-multimedia-keyring_2024.9.1_all.deb -o /tmp/keyring.deb
    apt-get install -y --no-install-recommends /tmp/keyring.deb
    rm -f /tmp/keyring.deb

    cat <<'SOURCES' > /etc/apt/sources.list.d/deb-multimedia.sources
Types: deb
URIs: https://www.deb-multimedia.org
Suites: trixie
Components: main non-free
Signed-By: /usr/share/keyrings/deb-multimedia-keyring.pgp
Enabled: yes
SOURCES

    apt-get update
    apt-get install -y --no-install-recommends avisynth+

    # Rockchip / rkmppenc パッケージ群の動的取得・インストール
    get_deb() {
      curl -s "https://api.github.com/repos/$1/releases/latest" \
        | grep "browser_download_url" | grep -E "$2" | cut -d '"' -f 4 | head -n 1
    }

    mkdir -p /tmp/rk
    curl -Ls "$(get_deb tsukumijima/mpp-rockchip 'librockchip-mpp1_.*_arm64\.deb')" -o /tmp/rk/mpp.deb
    curl -Ls "$(get_deb tsukumijima/librga-rockchip 'librga2_.*_arm64\.deb')" -o /tmp/rk/rga.deb
    curl -Ls "$(get_deb rigaya/rkmppenc 'rkmppenc_.*_arm64\.deb')" -o /tmp/rk/rkmppenc.deb

    apt-get install -y --no-install-recommends /tmp/rk/*.deb
    rm -rf /tmp/rk

    rm -rf /var/lib/apt/lists/*
EOF

# 成果物の一括配置 (たった 1 レイヤー)
COPY --from=rootfs / /

# 公式手順: npm link で jlse コマンドを登録し、動作検証
RUN <<'EOF' bash -ex
    ldconfig

    # 公式準拠: /join_logo_scp_trial 内で npm 依存解決とグローバルリンクを実行
    cd /join_logo_scp_trial
    npm install --omit=dev
    npm link

    # 動作確認 (手動リンクは一切不要！)
    node -v
    ffprobe -version
    rkmppenc --version
    jlse --version
EOF

HEALTHCHECK --interval=10s --timeout=3s \
  CMD curl -fsSL http://localhost:8888/api/version || exit 1

ENTRYPOINT ["npm"]
CMD ["start"]