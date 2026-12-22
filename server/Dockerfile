FROM ghcr.io/immich-app/base-server-dev:202511261514@sha256:cbcca5851fd11042463f09797e6d6068d94adbb108749e62aa69159df59c0591 AS builder
ENV COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
  CI=1 \
  COREPACK_HOME=/tmp \
  PNPM_HOME=/buildcache/pnpm-store \
  PATH="/buildcache/pnpm-store:$PATH"

RUN npm install --global corepack@latest && \
  corepack enable pnpm && \
  pnpm config set store-dir "$PNPM_HOME"

FROM builder AS server

# fork: sharp runs with the libvips it ships, not the base image's. That one
# loads ImageMagick, which opens formats an upload shouldn't reach
# (CVE-2026-105764). sharp 0.35 only builds against it when told to, as
# upstream's newer Dockerfiles do: leave that step out when merging them.
WORKDIR /usr/src/app
COPY ./server ./server/
RUN --mount=type=cache,id=pnpm-server,target=/buildcache/pnpm-store \
  --mount=type=bind,source=package.json,target=package.json \
  --mount=type=bind,source=.pnpmfile.cjs,target=.pnpmfile.cjs \
  --mount=type=bind,source=pnpm-lock.yaml,target=pnpm-lock.yaml \
  --mount=type=bind,source=pnpm-workspace.yaml,target=pnpm-workspace.yaml \
  SHARP_IGNORE_GLOBAL_LIBVIPS=true pnpm --filter immich --frozen-lockfile build && \
  SHARP_IGNORE_GLOBAL_LIBVIPS=true pnpm --filter immich --frozen-lockfile --prod deploy /output/server-pruned

FROM builder AS web

WORKDIR /usr/src/app
COPY ./web ./web/
COPY ./i18n ./i18n/
COPY ./open-api ./open-api/
RUN --mount=type=cache,id=pnpm-web,target=/buildcache/pnpm-store \
  --mount=type=bind,source=package.json,target=package.json \
  --mount=type=bind,source=.pnpmfile.cjs,target=.pnpmfile.cjs \
  --mount=type=bind,source=pnpm-lock.yaml,target=pnpm-lock.yaml \
  --mount=type=bind,source=pnpm-workspace.yaml,target=pnpm-workspace.yaml \
  SHARP_IGNORE_GLOBAL_LIBVIPS=true pnpm --filter @immich/sdk --filter immich-web --frozen-lockfile --force install && node ./web/custom-build.js && \
  pnpm --filter @immich/sdk --filter immich-web build

FROM builder AS cli

COPY ./cli ./cli/
COPY ./open-api ./open-api/
RUN --mount=type=cache,id=pnpm-cli,target=/buildcache/pnpm-store \
  --mount=type=bind,source=package.json,target=package.json \
  --mount=type=bind,source=.pnpmfile.cjs,target=.pnpmfile.cjs \
  --mount=type=bind,source=pnpm-lock.yaml,target=pnpm-lock.yaml \
  --mount=type=bind,source=pnpm-workspace.yaml,target=pnpm-workspace.yaml \
  pnpm --filter @immich/sdk --filter @immich/cli --frozen-lockfile install && \
  pnpm --filter @immich/sdk --filter @immich/cli build && \
  pnpm --filter @immich/cli --prod deploy /output/cli-pruned

FROM builder AS plugins

ARG TARGETPLATFORM

COPY --from=ghcr.io/jdx/mise:2025.11.3@sha256:ac26f5978c0e2783f3e68e58ce75eddb83e41b89bf8747c503bac2aa9baf22c5 /usr/local/bin/mise /usr/local/bin/mise

WORKDIR /usr/src/app
COPY ./plugins/mise.toml ./plugins/
ENV MISE_TRUSTED_CONFIG_PATHS=/usr/src/app/plugins/mise.toml
ENV MISE_DATA_DIR=/buildcache/mise
RUN --mount=type=cache,id=mise-tools-${TARGETPLATFORM},target=/buildcache/mise \
  mise install --cd plugins

COPY ./plugins ./plugins/
# Build plugins
RUN --mount=type=cache,id=pnpm-plugins,target=/buildcache/pnpm-store \
  --mount=type=bind,source=package.json,target=package.json \
  --mount=type=bind,source=.pnpmfile.cjs,target=.pnpmfile.cjs \
  --mount=type=bind,source=pnpm-lock.yaml,target=pnpm-lock.yaml \
  --mount=type=bind,source=pnpm-workspace.yaml,target=pnpm-workspace.yaml \
  --mount=type=cache,id=mise-tools-${TARGETPLATFORM},target=/buildcache/mise \
  cd plugins && mise run build

FROM ghcr.io/immich-app/base-server-prod:202511261514@sha256:c04c1c38dd90e53455b180aedf93c3c63474c8d20ffe2c6d7a3a61a2181e6d29

# The base image ships Node 22.18.0. Upstream's newer base images moved to
# Node 24/26 along with a year of ffmpeg/libvips changes, so only the node
# binary is replaced here, with the 22.x security release (same ABI, 127).
# Drop this when moving to a newer base image.
COPY --from=docker.io/library/node:22.24.0-trixie-slim@sha256:1f371bcad69f2b396b3efcb17f9b577b81292947b8f6c5395f4650347065392a /usr/local/bin/node /usr/local/bin/node
ENV NODE_VERSION=22.24.0

# Debian's security and stable updates since the base image was built: 80
# packages in December 2026, OpenSSL and the image and video libraries among
# them. The base image's apt sources also list the testing suite, which would
# bring in libmimalloc3 and libpq5, so only trixie is read here. The build fails
# if a package it checks is older than the version that has the fixes. Drop this
# together with the node lines above.
RUN printf 'deb [signed-by=/usr/share/keyrings/debian-archive-keyring.gpg] http://deb.debian.org/%s main\n' \
    'debian trixie' 'debian trixie-updates' 'debian-security trixie-security' > /tmp/trixie.list && \
  apt-get update -o Dir::Etc::SourceParts=- -o Dir::Etc::SourceList=/tmp/trixie.list && \
  DEBIAN_FRONTEND=noninteractive apt-get upgrade -y --no-install-recommends \
    -o Dir::Etc::SourceParts=- -o Dir::Etc::SourceList=/tmp/trixie.list && \
  while read -r package version; do \
    dpkg --compare-versions "$(dpkg-query -W -f '${Version}' "$package")" ge "$version" || \
      { echo "$package is older than $version"; exit 1; }; \
  done <<'EOF' && rm -rf /var/lib/apt/lists/* /tmp/trixie.list
libbrotli1 1.1.0-2+deb13u1
libssl3t64 3.5.10-1~deb13u1
libpng16-16t64 1.6.48-1+deb13u6
libtiff6 4.7.0-3+deb13u3
libde265-0 1.1.3-0+deb13u1
EOF

# ffmpeg opens every uploaded video. Same 7.1 series as the base image's
# 7.1.1-6, with the fixes of FFmpeg 7.1.2 to 7.1.4.
ARG TARGETARCH
RUN case "$TARGETARCH" in \
    amd64) sha256=8e30f9f7f3958c524bec8334540e4241145ad4300b328a08a55783c619187225 ;; \
    arm64) sha256=a8fa3ec7cf8fbaf06bb4fdb768d4dd7798277fe4c4b66884c777dc7d575877fb ;; \
    *) echo "no ffmpeg for $TARGETARCH"; exit 1 ;; \
  esac && \
  curl -fsSL -o /tmp/ffmpeg.deb "https://github.com/jellyfin/jellyfin-ffmpeg/releases/download/v7.1.4-3/jellyfin-ffmpeg7_7.1.4-3-trixie_${TARGETARCH}.deb" && \
  echo "$sha256  /tmp/ffmpeg.deb" | sha256sum -c - && \
  dpkg -i /tmp/ffmpeg.deb && \
  rm /tmp/ffmpeg.deb && \
  ffmpeg -version

WORKDIR /usr/src/app
ENV NODE_ENV=production \
  NVIDIA_DRIVER_CAPABILITIES=all \
  NVIDIA_VISIBLE_DEVICES=all

COPY --from=server /output/server-pruned ./server
COPY --from=web /usr/src/app/web/build /build/www
COPY --from=cli /output/cli-pruned ./cli
COPY --from=plugins /usr/src/app/plugins/dist /build/corePlugin/dist
COPY --from=plugins /usr/src/app/plugins/manifest.json /build/corePlugin/manifest.json
RUN ln -s ../../cli/bin/immich server/bin/immich
COPY LICENSE /licenses/LICENSE.txt
COPY LICENSE /LICENSE

ENV PATH="${PATH}:/usr/src/app/server/bin"

ARG BUILD_ID
ARG BUILD_IMAGE
ARG BUILD_SOURCE_REF
ARG BUILD_SOURCE_COMMIT

ENV IMMICH_BUILD=${BUILD_ID}
ENV IMMICH_BUILD_URL=https://github.com/immich-app/immich/actions/runs/${BUILD_ID}
ENV IMMICH_BUILD_IMAGE=${BUILD_IMAGE}
ENV IMMICH_BUILD_IMAGE_URL=https://github.com/immich-app/immich/pkgs/container/immich-server
ENV IMMICH_REPOSITORY=immich-app/immich
ENV IMMICH_REPOSITORY_URL=https://github.com/immich-app/immich
ENV IMMICH_SOURCE_REF=${BUILD_SOURCE_REF}
ENV IMMICH_SOURCE_COMMIT=${BUILD_SOURCE_COMMIT}
ENV IMMICH_SOURCE_URL=https://github.com/immich-app/immich/commit/${BUILD_SOURCE_COMMIT}

VOLUME /data
EXPOSE 2283
ENTRYPOINT ["tini", "--", "/bin/bash", "-c"]
CMD ["start.sh"]

HEALTHCHECK CMD immich-healthcheck
