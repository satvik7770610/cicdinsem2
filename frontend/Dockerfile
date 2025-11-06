# --- Stage 1: Build the frontend ---
FROM node:20-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build   # Vite outputs to /dist

# --- Stage 2: Serve using NGINX ---
FROM nginx:1.27-alpine
COPY --from=build /app/dist/ /usr/share/nginx/html

# SPA Routing Support
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
