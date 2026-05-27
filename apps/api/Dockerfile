FROM node:20-slim AS base

WORKDIR /app

# Copiar archivos de configuración del monorepo
COPY package*.json ./
COPY apps/api/package*.json ./apps/api/
COPY packages/sign-engine/package*.json ./packages/sign-engine/

# Instalar dependencias usando workspaces de npm
RUN npm install

# Copiar el código fuente
COPY apps/api/ ./apps/api/
COPY packages/sign-engine/ ./packages/sign-engine/

WORKDIR /app/apps/api

EXPOSE 3001

CMD ["npm", "run", "start"]
