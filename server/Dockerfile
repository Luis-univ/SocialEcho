# Backend: Node.js + Express (multi-stage)
# --- Dependencias de producción ---
FROM node:18-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --no-audit --no-fund

# --- Test: comprobar la sintaxis de todo el código (el repo no trae tests) ---
FROM deps AS test
COPY . .
RUN find . -name '*.js' -not -path './node_modules/*' -print0 | xargs -0 -n1 node --check \
 && echo "Sintaxis OK"

# --- Runtime ---
FROM node:18-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production PORT=4000
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN mkdir -p assets/userFiles assets/userAvatars && chown -R node:node assets
USER node
EXPOSE 4000
CMD ["node", "app.js"]
