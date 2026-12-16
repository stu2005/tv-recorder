# syntax=docker/dockerfile:1

# ==========================================
# Stage 1: recisdb (libsobacas / libyakisoba) ビルド
# ==========================================
FROM library/rust:1.100.1 AS build

ARG DEBIAN_FRONTEND=noninteractive
ARG RUSTFLAGS="-L /usr/local/lib"

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    mkdir -p /usr/local/lib/pkgconfig/ /build/usr/local/lib/pkgconfig/

    tee /usr/local/lib/pkgconfig/libsobacas.pc \
      /build/usr/local/lib/pkgconfig/libsobacas.pc <<'SOBACAS'
prefix=/usr/local
includedir=${prefix}/include
libdir=${prefix}/lib

Name: libsobacas
Description: ECM decoding library compatible with the pcsclite
Version: 1.7.4
Libs: -L${libdir} -lsobacas
Libs.private: -pthread
Cflags: -I${includedir}/PCSC
SOBACAS

    apt-get update
    apt-get install -y --no-install-recommends \
      libdvbv5-dev \
      cmake \
      libpcsclite-dev \
      libclang-dev
EOF

# Build libyakisoba
RUN <<'EOF' bash -ex
    git clone --depth 1 https://github.com/tsunoda14/libyakisoba /src/libyakisoba
    cd /src/libyakisoba
    autoreconf -i
    mkdir build && cd build
    ../configure --prefix=/usr/local
    make -j$(nproc)
    make install DESTDIR=/build
    make install
    ldconfig
EOF

# Build libsobacas
RUN <<'EOF' bash -ex
    git clone --depth 1 https://github.com/tsunoda14/libsobacas /src/libsobacas
    cd /src/libsobacas
    autoreconf -i
    mkdir build && cd build
    ../configure --prefix=/usr/local
    make -j$(nproc)
    make install DESTDIR=/build
    make install
    ldconfig
EOF

# Build recisdb
RUN <<'EOF' bash -ex
    git clone --depth 1 --recursive https://github.com/kazuki0824/recisdb-rs /src/recisdb
    cd /src/recisdb
    sed -i -e 's/libpcsclite/libsobacas/g' b25-sys/build.rs
    cargo build -F dvb --release
    mkdir -p /build/usr/local/bin/
    cp -a target/release/recisdb /build/usr/local/bin/
EOF


# ==========================================
# Stage 2: 最終実行イメージ (mirakc 公式 Debian ベース)
# ==========================================
FROM mirakc/mirakc:3.4.96-debian

ENV TZ="Asia/Tokyo"
ARG DEBIAN_FRONTEND=noninteractive

# libyakisoba, libsobacas, recisdb を配置
COPY --from=build /build/ /

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    <<'EOF' bash -ex
    rm -f /etc/apt/apt.conf.d/docker-clean
    echo 'Acquire::ForceIPv4 "true";' > /etc/apt/apt.conf.d/99force-ipv4

    apt-get update

    # Debian Bookworm (libdvbv5-0) と Trixie (libdvbv5-0t64) の両方に対応
    if apt-cache show libdvbv5-0t64 >/dev/null 2>&1; then
        LIBDVBV5_PKG="libdvbv5-0t64"
    else
        LIBDVBV5_PKG="libdvbv5-0"
    fi

    apt-get install -y --no-install-recommends \
      curl ca-certificates "${LIBDVBV5_PKG}"

    ldconfig
    recisdb -V
    mirakc --version

    rm -rf /var/lib/apt/lists/*
EOF

HEALTHCHECK --interval=10s --timeout=3s \
  CMD curl -fsSL http://localhost:40772/api/version || exit 1