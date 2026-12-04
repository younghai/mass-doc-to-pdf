# Build context is the repo root: docker build -f apps/api/Dockerfile .
# rhwp 0.9.1 Linux releases target Ubuntu 24.04/glibc 2.39.
FROM node:24-trixie-slim AS base
RUN apt-get update && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
RUN npm install -g pnpm@10.32.1
WORKDIR /app

FROM base AS build
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml tsconfig.base.json ./
COPY packages/shared/package.json packages/shared/
COPY apps/api/package.json apps/api/
RUN pnpm install --frozen-lockfile
COPY packages/shared packages/shared
COPY apps/api apps/api
RUN pnpm --filter @hwptopdf/shared build \
 && pnpm --filter @hwptopdf/api exec prisma generate \
 && pnpm --filter @hwptopdf/api build

FROM base AS runtime
ENV NODE_ENV=production
# HWP precision engine (rhwp) + PNG preview (poppler) + Korean fonts.
# rhwp-python is pinned for reproducible quality; bump deliberately and re-run
# the quality corpus (docs/changes/2026-06-11-hwp-quality-corpus.md).
RUN apt-get update && apt-get install -y --no-install-recommends \
      python3 python3-venv poppler-utils curl \
      libfreetype6 libfontconfig1 \
      fonts-nanum fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/* \
    && python3 -m venv /opt/rhwp \
    && /opt/rhwp/bin/pip install --no-cache-dir rhwp-python==0.8.1 \
    # rhwp-python's manylinux wheel bundles a freetype that predates
    # FT_Palette_Select, so `import rhwp` dies with `undefined symbol:
    # FT_Palette_Select`. Repoint the bundled lib at the distro freetype (2.12,
    # which exports the symbol). Without this the precision engine silently
    # never loads and every HWP job falls back to H2Orestart. 0.8.1 still ships
    # pre-symbol freetypes (x86_64: byte-identical libfreetype-c0e61f0c.so.6,
    # aarch64: libfreetype-eea08430.so.6), so this stays necessary and the glob
    # below still matches — re-verify on the next bump.
    && SYS_FT="$(ls /usr/lib/*/libfreetype.so.6 | head -1)" \
    && find /opt/rhwp -path '*/rhwp_python.libs/libfreetype-*.so.6' \
         -exec ln -sf "$SYS_FT" {} +
ENV RHWP_PYTHON=/opt/rhwp/bin/python3
COPY standalone/scripts/install-rhwp-cli.sh /tmp/install-rhwp-cli.sh
RUN RHWP_CLI_INSTALL_DIR=/opt/rhwp-cli/bin RHWP_CLI_PREBUILT_ONLY=1 \
      bash /tmp/install-rhwp-cli.sh \
    && rm /tmp/install-rhwp-cli.sh
ENV RHWP_CLI_ENABLED=1 RHWP_CLI_PATH=/opt/rhwp-cli/bin/rhwp RHWP_CLI_TIMEOUT_MS=180000
COPY --from=build /app /app
WORKDIR /app/apps/api
EXPOSE 8000
# Apply migrations, then start the server.
CMD ["sh", "-c", "pnpm exec prisma migrate deploy && node dist/server.js"]
