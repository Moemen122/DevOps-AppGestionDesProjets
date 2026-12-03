# Étape 1 : build Angular
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# Les services appellent http://localhost:8080 : on passe en URLs relatives,
# Nginx redirige ensuite ces appels vers le conteneur backend
RUN sed -i 's#http://localhost:8080##g' src/app/services/*.ts
RUN npx ng build --configuration production

# Étape 2 : servir les fichiers statiques avec Nginx
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
