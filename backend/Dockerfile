# Dockerfile per backend Node.js - PRODUCTION

# Usa immagine Node.js 18 Alpine (leggera)
FROM node:18-alpine

# Installa dipendenze per compilazione moduli nativi
RUN apk add --no-cache python3 make g++ dumb-init

# Crea user non-root
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001

# Imposta directory di lavoro
WORKDIR /app

# Copia package files con ownership corretto
COPY --chown=nodejs:nodejs package*.json ./

# Installa SOLO dipendenze di produzione (più veloce e sicuro)
RUN npm ci --only=production && npm cache clean --force

# Copia il resto del codice
COPY --chown=nodejs:nodejs . .

# Cambia a user non-root
USER nodejs

# Espone porta 5000
EXPOSE 5000

# Healthcheck per Docker
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD node -e "require('http').get('http://localhost:5000/api/health', (r) => {process.exit(r.statusCode === 200 ? 0 : 1)})" || exit 1

# Usa dumb-init per gestire segnali correttamente
ENTRYPOINT ["dumb-init", "--"]

# Comando di avvio
CMD ["node", "server.js"]