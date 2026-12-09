# Margin container image for a self-hosted server (see README, "Run on a home server").
# Not at the repo root on purpose: Railway builds from a root Dockerfile and ignores the RAILPACK builder setting.
FROM node:24-slim

ENV NODE_ENV=production
WORKDIR /app

# patch-lezer-markdown.js runs as the postinstall hook, so copy it before npm ci.
COPY package.json package-lock.json ./
COPY scripts ./scripts
RUN npm ci --omit=dev

COPY server ./server
COPY shared ./shared
COPY web ./web
COPY margin-brand ./margin-brand
RUN npm run build

# The data folder is a mounted volume. UID 1000 is the built-in "node" user.
RUN mkdir -p /data && chown node:node /data
ENV DATA_DIR=/data PORT=3000
USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/healthz').then(r=>process.exit(r.ok?0:1),()=>process.exit(1))"]

# Start Node directly (not npm) so SIGTERM reaches the shutdown handler that closes the database.
CMD ["node", "server/src/index.js"]
