# ---------- Stage 1: build Angular (Node + npm live only here) ----------
FROM node:24-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
# The services hard-code http://localhost:8080. Make them relative so the
# browser calls nginx (same origin), which proxies to the backend container.
RUN sed -i "s#http://localhost:8080##g" src/app/services/*.service.ts \
 && npx ng build --configuration production

# ---------- Stage 2: serve static files with nginx ----------
FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
