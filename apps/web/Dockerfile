# Etapa 1: Construcción
FROM node:20-slim AS build

WORKDIR /app

# Copiar configuración del monorepo
COPY package*.json ./
COPY apps/web/package*.json ./apps/web/
COPY packages/sign-engine/package*.json ./packages/sign-engine/

# Instalar dependencias
RUN npm install

# Copiar código fuente necesario para el build
COPY apps/web/ ./apps/web/
COPY packages/sign-engine/ ./packages/sign-engine/

# Definir variables de entorno para el build (Vite las inyecta)
ARG VITE_SERVER_URL
ENV VITE_SERVER_URL=$VITE_SERVER_URL

# Construir la aplicación
RUN npm run build --workspace=apps/web

# Etapa 2: Servidor de producción
FROM nginx:stable-alpine

# Copiar los archivos estáticos desde la etapa de construcción
COPY --from=build /app/apps/web/dist /usr/share/nginx/html

# Copiar una configuración básica de Nginx para manejar SPA (Single Page Application)
RUN echo 'server { \
    listen 80; \
    location / { \
        root /usr/share/nginx/html; \
        index index.html; \
        try_files $uri $uri/ /index.html; \
    } \
}' > /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
