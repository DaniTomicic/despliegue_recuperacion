FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM httpd:2.4

RUN rm -rf /usr/local/apache2/htdocs/*

COPY --from=build /app/dist /usr/local/apache2/htdocs/

EXPOSE 80
