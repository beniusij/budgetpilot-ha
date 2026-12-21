# syntax=docker/dockerfile:1

# ── Stage 1: Build ────────────────────────────────────────────────────────────
FROM oven/bun:1 AS builder

WORKDIR /build

COPY package.json bun.lock ./
COPY tsconfig.json ./
COPY app/package.json ./app/
COPY infra/package.json ./infra/

# Retry once: bun occasionally fails to extract a large tarball (e.g. pdfjs-dist)
# on the arm64 builder — a transient unpack hiccup that a second pass clears.
RUN bun install --frozen-lockfile || bun install --frozen-lockfile

COPY app/ ./app/

# The add-on is the alpha channel (client/lib/buildChannel.ts): it shows work in
# progress, such as sync, which the public app does not.
RUN cd app && VITE_TAUPA_CHANNEL=alpha bun run build

# ── Stage 2: Production dependencies, from the lockfile ───────────────────────
FROM oven/bun:1-alpine AS deps

WORKDIR /deps

COPY package.json bun.lock ./
COPY app/package.json ./app/
COPY infra/package.json ./infra/

RUN bun install --production --frozen-lockfile --filter ./app || bun install --production --frozen-lockfile --filter ./app

# ── Stage 3: Runtime ──────────────────────────────────────────────────────────
FROM oven/bun:1-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

# Copy built frontend assets
COPY --from=builder /build/app/dist/client ./dist/client

# Copy server source
COPY --from=builder /build/app/src/server ./src/server

# Copy shared code
COPY --from=builder /build/app/src/shared ./src/shared

# Copy shared budget helpers (runtime: valueAt, used by the routes)
COPY --from=builder /build/app/src/budget ./src/budget

# Copy shared types — needed at runtime for value exports (e.g. JOINT), not just
# the erased `import type` surface (month-close.ts imports JOINT at runtime).
COPY --from=builder /build/app/src/types ./src/types

COPY --from=builder /build/app/package.json ./package.json

COPY --from=deps /deps/node_modules ./node_modules

# Copy tsconfig files needed by bun
COPY --from=builder /build/tsconfig.json /tsconfig.json
COPY --from=builder /build/app/tsconfig.json ./tsconfig.json

COPY ha-addon/run.sh /run.sh
RUN chmod +x /run.sh

EXPOSE 3000

CMD ["/run.sh"]