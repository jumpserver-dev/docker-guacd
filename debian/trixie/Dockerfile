# The target architecture of the build. Valid values are "ARM" and "X86". By
# default, this is detected automatically.
ARG BUILD_ARCHITECTURE

# Number of concurrent compiler jobs per dependency.
ARG BUILD_JOBS=2

# The directory that will house the guacamole-server source during the build 
ARG BUILD_DIR=/tmp/guacamole-server

# The final install location for guacamole-server and all dependencies. NOTE:
# This value is hard-coded in the entrypoint. Any change to this value must be
# propagated there.
ARG PREFIX_DIR=/opt/guacamole

# Upstream release tags for the protocol libraries.
ARG WITH_LIBSSH2=libssh2-1.11.1
ARG WITH_LIBTELNET=0.23
ARG WITH_LIBVNCCLIENT=LibVNCServer-0.9.15
ARG WITH_LIBWEBSOCKETS=v4.4.1

#
# Default build options for each core protocol support library, as well as
# guacamole-server itself (these can be overridden at build time if different
# options are needed)
#

ARG GUACAMOLE_SERVER_ARM_OPTS=""

ARG GUACAMOLE_SERVER_OPTS="\
    --disable-guaclog \
    CPPFLAGS=-Wno-error=deprecated-declarations"

ARG GUACAMOLE_SERVER_X86_OPTS=""

ARG LIBSSH2_ARM_OPTS=""

ARG LIBSSH2_OPTS="\
    -DBUILD_EXAMPLES=OFF \
    -DBUILD_SHARED_LIBS=ON"

ARG LIBSSH2_X86_OPTS=""

ARG LIBTELNET_ARM_OPTS=""

ARG LIBTELNET_OPTS="\
    --disable-static \
    --disable-util"

ARG LIBTELNET_X86_OPTS=""

ARG LIBVNCCLIENT_ARM_OPTS=""

ARG LIBVNCCLIENT_OPTS=""

ARG LIBVNCCLIENT_X86_OPTS=""

ARG LIBWEBSOCKETS_ARM_OPTS=""

ARG LIBWEBSOCKETS_OPTS="\
    -DDISABLE_WERROR=ON \
    -DLWS_WITHOUT_SERVER=ON \
    -DLWS_WITHOUT_TESTAPPS=ON \
    -DLWS_WITHOUT_TEST_CLIENT=ON \
    -DLWS_WITHOUT_TEST_PING=ON \
    -DLWS_WITHOUT_TEST_SERVER=ON \
    -DLWS_WITHOUT_TEST_SERVER_EXTPOLL=ON \
    -DLWS_WITH_STATIC=OFF"

ARG LIBWEBSOCKETS_X86_OPTS=""

# Optional path to the build scripts within the context.
ARG BUILD_CONTEXT_PREFIX=""

# Base builder image that will be used by subsequent build stages, including
# for building dependencies of guacamole-server.
#

FROM debian:trixie AS builder
ARG BUILD_JOBS
ARG BUILD_CONTEXT_PREFIX

ARG BUILD_DEPENDENCIES="          \
        autoconf                  \
        automake                  \
        build-essential           \
        cmake                     \
        freerdp3-dev              \
        gcc                       \
        g++                       \
        libcairo2-dev             \
        libcunit1-dev             \
        libjpeg62-turbo-dev       \
        libjson-c-dev             \
        libkrb5-dev               \
        libsdl2-dev               \
        libsdl2-ttf-dev           \
        libssl-dev                \
        libtool                   \
        libwebkit2gtk-4.1-dev     \
        libwebp-dev               \
        make"

ARG TOOLS="                       \
        ca-certificates           \
        ccache                    \
        curl                      \
        git                       \
        wget"

ARG DEBIAN_FRONTEND=noninteractive

ENV USE_CCACHE=1 \
    PATH=/usr/lib/ccache:${PATH}

RUN set -ex \
    && rm -f /etc/apt/apt.conf.d/docker-clean \
    && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' >/etc/apt/apt.conf.d/keep-cache \
    && apt-get update \
    && apt-get install -y --no-install-recommends $BUILD_DEPENDENCIES \
    && apt-get install -y --no-install-recommends $TOOLS \
    && echo "no" | dpkg-reconfigure dash

# Both the repository root and debian/trixie are supported build contexts.
RUN --mount=type=bind,target=/context \
    set -eu; \
    scripts="/context/${BUILD_CONTEXT_PREFIX}"; \
    if [ -z "$BUILD_CONTEXT_PREFIX" ] && [ -d /context/debian/trixie ]; then \
        scripts=/context/debian/trixie; \
    fi; \
    install -m 755 "$scripts/autobuild.sh" "$scripts/entrypoint.sh" \
        "$scripts/list-dependencies_trixie.sh" /usr/local/bin/

#
# Build dependency: libssh2
#
FROM builder AS libssh2
ARG LIBSSH2_ARM_OPTS
ARG LIBSSH2_OPTS
ARG LIBSSH2_X86_OPTS
ARG PREFIX_DIR
ARG WITH_LIBSSH2

RUN /usr/local/bin/autobuild.sh "LIBSSH2" \
    "https://github.com/libssh2/libssh2"

#
# Build dependency: libtelnet
#

FROM builder AS libtelnet
ARG LIBTELNET_ARM_OPTS
ARG LIBTELNET_OPTS
ARG LIBTELNET_X86_OPTS
ARG PREFIX_DIR
ARG WITH_LIBTELNET

RUN /usr/local/bin/autobuild.sh "LIBTELNET" \
    "https://github.com/seanmiddleditch/libtelnet"

#
# Build dependency: libvncclient
#

FROM builder AS libvncclient
ARG LIBVNCCLIENT_ARM_OPTS
ARG LIBVNCCLIENT_OPTS
ARG LIBVNCCLIENT_X86_OPTS
ARG PREFIX_DIR
ARG WITH_LIBVNCCLIENT

RUN /usr/local/bin/autobuild.sh "LIBVNCCLIENT" \
    "https://github.com/LibVNC/libvncserver"

#
# Build dependency: libwebsockets
#

FROM builder AS libwebsockets
ARG LIBWEBSOCKETS_ARM_OPTS
ARG LIBWEBSOCKETS_OPTS
ARG LIBWEBSOCKETS_X86_OPTS
ARG PREFIX_DIR
ARG WITH_LIBWEBSOCKETS

RUN /usr/local/bin/autobuild.sh "LIBWEBSOCKETS" \
    "https://github.com/warmcat/libwebsockets"

#
# Collect the pinned protocol libraries and build guacamole-server.
#
FROM builder AS guacamole-server
ARG BUILD_DIR
ARG GUACAMOLE_SERVER_ARM_OPTS
ARG GUACAMOLE_SERVER_OPTS
ARG GUACAMOLE_SERVER_X86_OPTS
ARG PREFIX_DIR

# Copy dependencies built in previous stages
COPY --from=libssh2 ${PREFIX_DIR} ${PREFIX_DIR}
COPY --from=libtelnet ${PREFIX_DIR} ${PREFIX_DIR}
COPY --from=libvncclient ${PREFIX_DIR} ${PREFIX_DIR}
COPY --from=libwebsockets ${PREFIX_DIR} ${PREFIX_DIR}

# BuildKit resolves the Git ref for each build, including when using a layer cache.
ARG GUACD_REF=main
ADD https://github.com/apache/guacamole-server.git#${GUACD_REF} ${BUILD_DIR}/

RUN /usr/local/bin/autobuild.sh "GUACAMOLE_SERVER" "${BUILD_DIR}"

# FreeRDP loads Guacamole's channel add-ins from its system multiarch directory.
RUN set -eu; \
    plugins="$(realpath "$(pkg-config --variable=libdir freerdp3)/freerdp3")"; \
    mkdir /rdp-plugins; \
    cp --parents "$plugins/libguac-common-svc-client.so" "$plugins/libguacai-client.so" /rdp-plugins/; \
    for protocol in rdp vnc ssh telnet kubernetes; do \
        test -f "${PREFIX_DIR}/lib/libguac-client-$protocol.so"; \
    done; \
    /usr/local/bin/list-dependencies_trixie.sh \
        "${PREFIX_DIR}/sbin/guacd" \
        "${PREFIX_DIR}"/lib/libguac-client-*.so \
        "$plugins"/*guac*.so > "${PREFIX_DIR}/DEPENDENCIES"; \
    install -m 755 /usr/local/bin/entrypoint.sh "${PREFIX_DIR}/entrypoint.sh"

FROM debian:trixie
ARG PREFIX_DIR

# Copy build artifacts into this stage
COPY --from=guacamole-server ${PREFIX_DIR} ${PREFIX_DIR}
COPY --from=guacamole-server /rdp-plugins/ /

# Runtime environment
ENV LC_ALL=C.UTF-8
ENV LANG="en_US.UTF-8"
ENV LD_LIBRARY_PATH=${PREFIX_DIR}/lib
ENV GUACD_LOG_LEVEL=info

ARG DEBIAN_FRONTEND=noninteractive

# Bring runtime environment up to date and install runtime dependencies
ARG RUNTIME_DEPENDENCIES="\
    ca-certificates       \
    fonts-dejavu          \
    fonts-liberation      \
    ghostscript           \
    libcairo2             \
    libjpeg62-turbo       \
    netcat-openbsd        \
    xfonts-terminus"

RUN set -ex \
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && apt-get update \
    && apt-get install -y --no-install-recommends $RUNTIME_DEPENDENCIES \
    && apt-get install -y --no-install-recommends $(cat "${PREFIX_DIR}"/DEPENDENCIES) \
    && rm -rf /var/lib/apt/lists/*

# Checks the operating status every 5 minutes with a timeout of 5 seconds
HEALTHCHECK --interval=5m --timeout=5s CMD nc -z 127.0.0.1 4822 || exit 1

# Create a new user guacd
ARG UID=1000
ARG GID=1000
RUN groupadd --gid $GID guacd
RUN useradd --system --create-home --shell /sbin/nologin --uid $UID --gid $GID guacd

# Run with user guacd
USER guacd

# Expose the default listener port
EXPOSE 4822

# Start guacd, listening on port 0.0.0.0:4822
#
# Note the path here MUST correspond to the value specified in the 
# PREFIX_DIR build argument.
#
CMD [ "/opt/guacamole/entrypoint.sh" ]

