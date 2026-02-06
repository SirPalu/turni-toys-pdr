# Dockerfile per frontend React - PRODUCTION
# Build multi-stage: compila React poi serve con Nginx

# ========== STAGE 1: BUILD ==========
FROM node:18-alpine AS builder

# Installa dipendenze per build
RUN apk add --no-cache python3 make g++

WORKDIR /app

# Copia package files
COPY package*.json ./

# Installa dipendenze (incluse devDependencies per il build)
RUN npm ci && npm cache clean --force

# Copia codice sorgente
COPY . .

# Build produzione React (crea /app/build)
RUN npm run build

# ========== STAGE 2: PRODUCTION ==========
FROM nginx:alpine

# ✅ Installa curl per healthcheck
RUN apk add --no-cache curl

# Copia build da stage precedente
COPY --from=builder /app/build /usr/share/nginx/html

# Copia configurazione Nginx custom
COPY nginx-frontend.conf /etc/nginx/conf.d/default.conf

# Espone porta 80
EXPOSE 80

# ✅ Healthcheck con curl invece di wget
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s \
  CMD curl -f http://localhost:80/health || exit 1

# Avvia Nginx
CMD ["nginx", "-g", "daemon off;"]