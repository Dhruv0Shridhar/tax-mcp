# ── Build stage ────────────────────────────────────────────
FROM 371284422618.dkr.ecr.ap-south-1.amazonaws.com/node-base:20-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# ── Production stage ───────────────────────────────────────
FROM 371284422618.dkr.ecr.ap-south-1.amazonaws.com/node-base:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY --from=builder /app/dist ./dist

EXPOSE 9000

CMD ["node", "dist/index.js"]
