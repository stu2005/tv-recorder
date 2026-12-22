FROM chinachu/mirakurun:4.3.0 AS mirakurun

# Build stage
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


# Final image
FROM library/node:26.15.1-trixie-slim

# Set environment variables
ENV DISABLE_PCSCD=1
ENV DISABLE_B25_TEST=1
ENV TZ=Asia/Tokyo
ARG DEBIAN_FRONTEND=noninteractive

# Set the working directory
WORKDIR /app/

# Directories that need to be mounted to run
VOLUME /var/run/ /opt/ /app-config/ /app-data/

# Open port
EXPOSE 40772

# Set a command to be executed at startup
CMD ["./docker/container-init.sh"]

# Check if container is running
HEALTHCHECK --interval=10s --timeout=3s \
  CMD curl -fsSL http://localhost:40772/api/status || exit 1

# Copy build stage artifacts
COPY --from=build /build/ /

# Postinstall
RUN <<EOF bash -ex
    apt-get update
    apt-get install -y --no-install-recommends --no-install-suggests curl libdvbv5-0t64   
    rm -rf /var/lib/apt/lists/*
    recisdb -V
EOF