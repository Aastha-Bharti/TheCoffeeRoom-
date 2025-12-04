# ------------------------
# 1. Base Image
# ------------------------
FROM node:23-alpine AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"

RUN corepack enable

# ------------------------
# 2. Prune Turborepo (only backend needed)
# ------------------------
FROM base AS builder

WORKDIR /app

RUN apk update && apk add --no-cache libc6-compat

COPY package.json pnpm-lock.yaml turbo.json ./

# 2️⃣ install turbo
RUN pnpm add turbo --global

COPY . .

RUN pnpm dlx turbo prune --scope=backend --docker

# ------------------------
# 3. Install Dependencies (cached layer)
# ------------------------
FROM base AS installer

WORKDIR /app

COPY --from=builder /app/out/json/ .
RUN pnpm install --frozen-lockfile

COPY --from=builder /app/out/full/ .

RUN pnpm turbo build --filter=backend...

# ------------------------
# 4. Production Runner
# ------------------------
FROM base AS runner

WORKDIR /app

# Create non-root user
RUN addgroup -S backend && adduser -S -G backend backend

USER backend

COPY --from=installer /app/apps/backend/dist ./dist
COPY --from=installer /app/apps/backend/package.json ./
COPY --from=installer /app/node_modules ./node_modules

EXPOSE 4000

CMD ["node", "dist/app.js"]
