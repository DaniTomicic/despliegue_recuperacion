# Despliegue Integral: Laravel + Vue + MySQL

### Discplaimer:
No he utilzado plantillas para los frameworks solo he creado nuevos poryectos con `npm` y `composer`.


## 1. Requisitos Previos

Antes de levantar el proyecto hay que tener las siguientes herramientas:

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)
- Node.js y npm 
- Composer

---

## 2. Estructura del Proyecto

/Proyecto
│
├── Frontend/
│ ├── Dockerfile
│ ├── package.json
│ ├── vite.config.js
│ └── (código Vue)
│
├── Backend/
│ ├── Dockerfile
│ ├── composer.json
│ ├── .env
│ └── (código Laravel)
│
├── docker-compose.yml
└── README.md

yaml

---

## 3. Configuración del Frontend (Vue)

### vite.config.js

```js
import { fileURLToPath, URL } from 'node:url'

import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import vueDevTools from 'vite-plugin-vue-devtools'

// https://vite.dev/config/
export default defineConfig({
  base: '/',
  plugins: [
    vue(),
    vueDevTools(),
  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    },
  },
})
``` 

## Dockerfile del Frontend (Frontend/Dockerfile)
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Etapa 2: Servir producción
FROM httpd:2.4
RUN rm -rf /usr/local/apache2/htdocs/
COPY --from=build /app/dist /usr/local/apache2/htdocs/
EXPOSE 80

// El frontend se sirve en producción con Apache (http://localhost:3000).

// Multi-stage build asegura que Node no se quede en la imagen final

## 4. Configuración del Backend (Laravel)
.env de Laravel
### env

APP_NAME=Laravel
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret

> “APP_KEY viene vacío por seguridad. Es obligatorio ejecutar php artisan key:generate después de levantar el contenedor.”

## Dockerfile del Backend (Backend/Dockerfile)
dockerfile
FROM php:8.2-apache

RUN apt-get update && apt-get install -y \
    libpng-dev libonig-dev libxml2-dev zip unzip curl \
    && docker-php-ext-install pdo pdo_mysql mysqli

RUN a2enmod rewrite

ENV APACHE_DOCUMENT_ROOT /var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf
RUN sed -ri -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/apache2.conf

WORKDIR /var/www/html

COPY . .

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
RUN composer install --no-dev --optimize-autoloader

RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 775 /var/www/html/storage \
    && chmod -R 775 /var/www/html/bootstrap/cache

EXPOSE 80

// Esto asegura que Laravel pueda escribir en storage y bootstrap/cache, evitando errores de permisos como:

## swift
file_put_contents(/var/www/html/storage/framework/views/...): Permission denied
# 5. Configuración de la Base de Datos (MySQL)
Imagen: mysql:8.0

Persistencia con volumen mysql_data

Usuario: laravel / Contraseña: secret

Base de datos: laravel

Permite que los datos sobrevivan a reinicios y actualizaciones de contenedor.

## 6. Docker Compose (docker-compose.yml)
yaml
services:

  db:
    image: mysql:8.0
    container_name: mysql_db
    restart: always
    environment:
      MYSQL_DATABASE: laravel
      MYSQL_ROOT_PASSWORD: root
      MYSQL_USER: laravel
      MYSQL_PASSWORD: secret
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - recu_despliegue_dani

  backend:
    build: ./Backend
    container_name: laravel_backend
    restart: always
    ports:
      - "8000:80"
    depends_on:
      - db
    networks:
      - recu_despliegue_dani

  frontend:
    build: ./Frontend
    container_name: vue_frontend
    restart: always
    ports:
      - "3000:80"
    networks:
      - recu_despliegue_dani

volumes:
  mysql_data:

networks:
  recu_despliegue_dani:

Crea una red personalizada (recu_despliegue_dani) para que el backend pueda resolver db.

El servicio backend depende de la base de datos (depends_on).

## 7. Despliegue del Proyecto
Construir y levantar todos los contenedores:

### bash

docker compose up -d --build
Generar la APP_KEY de Laravel:

### bash
docker exec -it laravel_backend php artisan key:generate
Ejecutar migraciones:

### bash
docker exec -it laravel_backend php artisan migrate

## 8. Verificación del Entorno
Frontend (Vue): http://localhost:3000

Backend (Laravel): http://localhost:8000

Base de datos MySQL:

### bash
docker exec -it mysql_db mysql -u laravel -p

# Contraseña: secret
Verificar conexión desde Laravel:

### bash

docker exec -it laravel_backend php artisan migrate:status

Si muestra las migraciones entonces está conectado a la base de datos.

## 9. Problemas que he tenido

### Permisos de Laravel

file_put_contents(...): Permission denied
Ejecuta manualmente dentro del contenedor backend:

### bash

docker exec -it laravel_backend bash
chown -R www-data:www-data storage bootstrap/cache
chmod -R 775 storage bootstrap/cache
exit

O asegúrate de que el Dockerfile contiene el bloque de chown y chmod mostrado arriba.

## 10. Imágenes Utilizadas y Justificación

Servicio	Imagen	Justificación
Frontend	node:20-alpine	Ligera para compilar Vue rápidamente
Frontend	httpd:2.4	Servir archivos estáticos optimizados en producción
Backend	php:8.2-apache	Ejecutar Laravel con Apache y PHP 8.2
Base de datos	mysql:8.0	Estable, soporta persistencia con volumen

## 11. Persistencia de Datos
Los datos de MySQL están en el volumen mysql_data.

### bash

docker compose down
docker compose up -d

# Los datos siguen intactos
## 12. Prueba de Red (Opcional)
Para verificar que el backend puede resolver db:

### bash

docker exec -it laravel_backend ping db
Debe responder con la IP interna de Docker.

## 13. Limpieza del Entorno
Para borrar contenedores y volúmenes:

### bash

docker compose down -v
Solo los contenedores y volúmenes se eliminan, no el código fuente.


## 14. Puertos utilizados

Cada servicio expone los siguientes puertos al host:

| Servicio   | Contenedor | Puerto Host | Puerto Contenedor | Uso |
|------------|------------|-------------|-----------------|-----|
| Frontend   | vue_frontend | 3000      | 80              | Servir Vue.js compilado en producción |
| Backend    | laravel_backend | 8000    | 80              | Servir Laravel |
| Base de datos | mysql_db | 3306 (opcional) | 3306        | MySQL, solo si quieres conectar externamente |

> Nota: El puerto de MySQL no es necesario exponer al host en producción; la comunicación backend → db se hace por la red interna de Docker (`recu_despliegue_dani`).

---

## 15. Pasos Post-Despliegue

Después de levantar los contenedores con:

```bash
docker compose up -d --build
```

## 15. Generar llave de laravel  + ejecutar migraciones + comprobar conexion con BD:
docker exec -it laravel_backend php artisan key:generate
docker exec -it laravel_backend php artisan migrate
docker exec -it laravel_backend php artisan migrate:status 

