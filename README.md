# Actividad 3.2 · Despliegue de WordPress con Docker y Docker Compose

**Implantación de Aplicaciones Web · 2º DAW · Curso 2026/2027**
**Alumno:** Francisco López Lobanova · GitHub: [Frxnker](https://github.com/Frxnker)

**Repositorio:** [https://github.com/Frxnker/practica-3.2-DAW](https://github.com/Frxnker/practica-3.2-DAW)
**Sitio web con HTTPS:** [https://fran-https.ddns.net](https://fran-https.ddns.net)

En esta práctica se despliega **WordPress** en una instancia EC2 de AWS usando contenedores Docker orquestados con **Docker Compose**. Se usan las **Docker Hardened Images (DHI)** de WordPress, MariaDB y phpMyAdmin, y el sitio se sirve por **HTTPS** con un certificado de Let's Encrypt obtenido por **HTTPS-PORTAL**.

---

## Índice

- [Actividad 3.2 · Despliegue de WordPress con Docker y Docker Compose](#actividad-32--despliegue-de-wordpress-con-docker-y-docker-compose)
  - [Índice](#índice)
  - [1. Arquitectura](#1-arquitectura)
  - [2. Creación de la instancia EC2](#2-creación-de-la-instancia-ec2)
    - [Grupo de seguridad](#grupo-de-seguridad)
    - [IP elástica y dominio](#ip-elástica-y-dominio)
  - [3. Instalación de Docker y Docker Compose](#3-instalación-de-docker-y-docker-compose)
  - [4. Docker Hardened Images](#4-docker-hardened-images)
    - [4.1. Inicio de sesión](#41-inicio-de-sesión)
    - [4.2. Elección de etiquetas](#42-elección-de-etiquetas)
    - [4.3. Inspección de las imágenes](#43-inspección-de-las-imágenes)
  - [5. Estructura del repositorio](#5-estructura-del-repositorio)
  - [6. Configuración del compose.yaml](#6-configuración-del-composeyaml)
    - [6.1. Imágenes](#61-imágenes)
    - [6.2. Redes](#62-redes)
    - [6.3. Políticas de reinicio](#63-políticas-de-reinicio)
    - [6.4. Orden de arranque y healthcheck](#64-orden-de-arranque-y-healthcheck)
    - [6.5. Volúmenes](#65-volúmenes)
    - [6.6. HTTPS-PORTAL](#66-https-portal)
  - [7. Configuración de nginx](#7-configuración-de-nginx)
  - [8. Variables de entorno (.env)](#8-variables-de-entorno-env)
  - [9. Puesta en producción](#9-puesta-en-producción)
  - [10. Problema encontrado: MariaDB no creaba la base de datos](#10-problema-encontrado-mariadb-no-creaba-la-base-de-datos)
  - [11. Certificado de producción e instalación de WordPress](#11-certificado-de-producción-e-instalación-de-wordpress)
  - [12. Comprobaciones finales](#12-comprobaciones-finales)
    - [12.1. Enlaces permanentes](#121-enlaces-permanentes)
    - [12.2. phpMyAdmin](#122-phpmyadmin)
    - [12.3. Estado de los servicios y redirección a HTTPS](#123-estado-de-los-servicios-y-redirección-a-https)
  - [Referencias](#referencias)

---

## 1. Arquitectura

```
                         Internet
              443 (HTTPS)  │            8080 (HTTP)
                           ▼                 │
                 ┌──────────────────┐        │
                 │   https-portal   │        │
                 └────────┬─────────┘        │
  frontend-network        │ :8080            │ :8081
                 ┌────────▼──────────────────▼──┐
                 │             nginx             │
                 └────────┬──────────────┬───────┘
                FastCGI   │ :9000        │ :9000  FastCGI
                 ┌────────▼───────┐ ┌────▼─────────┐
                 │   wordpress    │ │  phpmyadmin  │
                 └────────┬───────┘ └────┬─────────┘
  backend-network         │ :3306        │ :3306
                 ┌────────▼──────────────▼───────┐
                 │            mariadb            │◄── db-init (crea BD y usuario)
                 └───────────────────────────────┘
```

| Servicio | Imagen | Función |
|---|---|---|
| `mariadb` | `dhi.io/mariadb:11.8` | Base de datos de WordPress |
| `db-init` | `dhi.io/mariadb:11.8` | Tarea de un solo uso que crea la base de datos y el usuario de WordPress |
| `wordpress` | `dhi.io/wordpress:7.0.9-alpine3.23-php8.4-fpm` | WordPress ejecutado con PHP-FPM |
| `phpmyadmin` | `dhi.io/phpmyadmin:5.2.3-debian13-php-fpm` | phpMyAdmin ejecutado con PHP-FPM |
| `nginx` | `dhi.io/nginx:1.30.8-debian13` | Servidor web que recibe las peticiones HTTP y las pasa a PHP-FPM |
| `https-portal` | `steveltn/https-portal:1` | Proxy inverso con HTTPS y certificado de Let's Encrypt |

---

## 2. Creación de la instancia EC2

| Parámetro | Valor |
|---|---|
| Nombre | `Practica-WordPress-Docker` |
| AMI | Ubuntu Server |
| Tipo de instancia | `t3.small` |
| Almacenamiento | 20 GB |
| Par de claves | `vockey` |
| IP elástica | `52.70.117.247` |
| Dominio | `fran-https.ddns.net` (No-IP) |

![Instancia en ejecución](img/01-instancia.png)

### Grupo de seguridad

| Puerto | Protocolo | Uso |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | Reto de Let's Encrypt y redirección a HTTPS |
| 443 | TCP | WordPress por HTTPS |
| 8080 | TCP | phpMyAdmin |

![Reglas de entrada](img/02-grupo-seguridad.png)

### IP elástica y dominio

Se asocia a la instancia la IP elástica `52.70.117.247`, a la que ya apunta el dominio `fran-https.ddns.net` mediante un registro A en No-IP. La cuenta gratuita de No-IP solo permite un dominio y no admite el registro `www`, así que se usa solo `fran-https.ddns.net`.

![IP elástica asociada](img/03-ip-elastica.png)

---

## 3. Instalación de Docker y Docker Compose

```bash
ssh -i vockey.pem ubuntu@52.70.117.247

sudo apt update
sudo apt install -y docker.io docker-compose-v2 docker-buildx
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
exit
```

| Comando | Función |
|---|---|
| `apt install docker.io docker-compose-v2 docker-buildx` | Instala Docker, el plugin `docker compose` y BuildKit |
| `systemctl enable --now docker` | Arranca Docker y hace que se inicie con el sistema |
| `usermod -aG docker ubuntu` | Permite usar Docker sin `sudo`. Se aplica al volver a iniciar sesión |

![Docker instalado y disco de 20 GB](img/04-docker-version.png)

---

## 4. Docker Hardened Images

Las **Docker Hardened Images (DHI)** son imágenes mínimas que mantiene Docker, con casi ninguna vulnerabilidad conocida. Respecto a las imágenes oficiales:

- Las variantes de ejecución (*runtime*) se ejecutan con un usuario sin privilegios (`nonroot`, UID 65532) y no incluyen gestor de paquetes.
- Las etiquetas que terminan en `-dev` incluyen shell y se ejecutan como root. Están pensadas para construir imágenes, no para producción, así que **no se usan**.
- Las variantes `fips` son de pago y tampoco se usan.

### 4.1. Inicio de sesión

Las imágenes están en el registro `dhi.io`. Se accede con el usuario de Docker Hub y un token de acceso personal:

```bash
docker login dhi.io
```

![Inicio de sesión en dhi.io](img/05-dhi-login.png)

### 4.2. Elección de etiquetas

Cada imagen se referencia con una etiqueta explícita. Para ver las disponibles sin descargar la imagen se usa **skopeo**:

```bash
sudo apt install -y skopeo
skopeo list-tags docker://dhi.io/phpmyadmin | grep -v -e '-dev' -e 'fips'
```

![Etiquetas disponibles](img/06-skopeo-tags.png)

### 4.3. Inspección de las imágenes

Antes de escribir el `compose.yaml` se inspecciona cada imagen para conocer su usuario, su puerto y su comando de arranque:

```bash
docker image inspect --format '{{json .Config}}' dhi.io/mariadb:11.8
```

![Inspección de las imágenes](img/07-inspect-imagenes.png)

| Imagen | Usuario | Puerto | Comando |
|---|---|---|---|
| `mariadb:11.8` | 65532 | 3306 | `mariadbd` |
| `wordpress:7.0.9-alpine3.23-php8.4-fpm` | 65532 | 9000 | `php-fpm` |
| `phpmyadmin:5.2.3-debian13-php-fpm` | 65532 | 9000 | `php-fpm` |
| `nginx:1.30.8-debian13` | 65532 | 8080 | `nginx -g "daemon off;"` |

De la inspección salen dos conclusiones importantes:

1. **WordPress y phpMyAdmin no son servidores web.** Solo ejecutan PHP-FPM en el puerto 9000, que habla el protocolo FastCGI y no HTTP. Por eso se añade un servicio **nginx** que recibe las peticiones HTTP y las pasa a PHP-FPM.
2. **nginx escucha en el 8080**, no en el 80, porque no se ejecuta como root y en Linux los puertos por debajo del 1024 están reservados para root.

---

## 5. Estructura del repositorio

```
.
├── README.md
├── .gitattributes
├── .gitignore
├── .env.example
├── compose.yaml
├── nginx
│   └── default.conf
└── img
```

| Archivo | Función |
|---|---|
| `compose.yaml` | Define los servicios, los volúmenes y las redes |
| `nginx/default.conf` | Configuración de nginx para WordPress y phpMyAdmin |
| `.env.example` | Plantilla de las variables de entorno. El `.env` real no se sube porque contiene contraseñas |
| `.gitattributes` | Fuerza saltos de línea LF aunque los archivos se editen en Windows |

![Repositorio en GitHub](img/08-github.png)

---

## 6. Configuración del compose.yaml

```yaml
services:
  mariadb:
    image: dhi.io/mariadb:11.8
    environment:
      - MARIADB_ROOT_PASSWORD=${MARIADB_ROOT_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - backend-network
    restart: always
    healthcheck:
      test: ["CMD", "mariadb-admin", "ping", "-h", "127.0.0.1", "--silent"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  db-init:
    image: dhi.io/mariadb:11.8
    entrypoint:
      - mariadb
      - --host=mariadb
      - --user=root
      - --password=${MARIADB_ROOT_PASSWORD}
      - --execute
      - >-
        CREATE DATABASE IF NOT EXISTS ${MARIADB_DATABASE};
        CREATE USER IF NOT EXISTS '${MARIADB_USER}'@'%' IDENTIFIED BY '${MARIADB_PASSWORD}';
        GRANT ALL PRIVILEGES ON ${MARIADB_DATABASE}.* TO '${MARIADB_USER}'@'%';
        FLUSH PRIVILEGES;
    networks:
      - backend-network
    restart: "no"
    depends_on:
      mariadb:
        condition: service_healthy

  wordpress:
    image: dhi.io/wordpress:7.0.9-alpine3.23-php8.4-fpm
    environment:
      - WORDPRESS_DB_HOST=mariadb
      - WORDPRESS_DB_NAME=${MARIADB_DATABASE}
      - WORDPRESS_DB_USER=${MARIADB_USER}
      - WORDPRESS_DB_PASSWORD=${MARIADB_PASSWORD}
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - frontend-network
      - backend-network
    restart: always
    depends_on:
      mariadb:
        condition: service_healthy
      db-init:
        condition: service_completed_successfully

  phpmyadmin:
    image: dhi.io/phpmyadmin:5.2.3-debian13-php-fpm
    environment:
      - PMA_HOST=mariadb
    volumes:
      - phpmyadmin_data:/var/www/html
    networks:
      - frontend-network
      - backend-network
    restart: always
    depends_on:
      mariadb:
        condition: service_healthy

  nginx:
    image: dhi.io/nginx:1.30.8-debian13
    ports:
      - 8080:8081
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - wordpress_data:/var/www/wordpress:ro
      - phpmyadmin_data:/var/www/phpmyadmin:ro
    networks:
      - frontend-network
    restart: always
    depends_on:
      - wordpress
      - phpmyadmin

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    environment:
      DOMAINS: "${DOMAIN} -> http://nginx:8080"
      STAGE: ${STAGE}
    volumes:
      - https_portal_data:/var/lib/https-portal
    networks:
      - frontend-network
    restart: always
    depends_on:
      - nginx

volumes:
  mariadb_data:
  wordpress_data:
  phpmyadmin_data:
  https_portal_data:

networks:
  frontend-network:
  backend-network:
```

### 6.1. Imágenes

Todas llevan una **etiqueta explícita**. Si se usara `latest`, cada vez que se descargara la imagen podría cambiar la versión sin avisar. Con la etiqueta fija, el despliegue siempre es igual.

### 6.2. Redes

| Red | Servicios |
|---|---|
| `frontend-network` | `https-portal`, `nginx`, `wordpress`, `phpmyadmin` |
| `backend-network` | `mariadb`, `db-init`, `wordpress`, `phpmyadmin` |

- **MariaDB solo está en `backend-network` y no publica ningún puerto**, así que no es accesible desde el host ni desde Internet.
- **Solo los servicios de `frontend-network` publican puertos**: `https-portal` (80 y 443) y `nginx` (8080 para phpMyAdmin).
- `wordpress` y `phpmyadmin` están **en las dos redes**: en `frontend-network` para recibir las peticiones de nginx y en `backend-network` para conectarse a MariaDB. Si solo estuvieran en `frontend-network` no compartirían ninguna red con MariaDB y no podrían conectarse.
- Dentro de cada red, los contenedores se encuentran por el nombre del servicio (`mariadb`, `wordpress`, `nginx`).

### 6.3. Políticas de reinicio

| Servicio | Política | Motivo |
|---|---|---|
| Todos excepto `db-init` | `restart: always` | Si el contenedor se detiene por un error, o se reinicia la instancia, Docker lo vuelve a arrancar |
| `db-init` | `restart: "no"` | Es una tarea de una sola vez: cuando termina bien, no debe volver a ejecutarse |

### 6.4. Orden de arranque y healthcheck

```yaml
healthcheck:
  test: ["CMD", "mariadb-admin", "ping", "-h", "127.0.0.1", "--silent"]
  interval: 10s
  timeout: 5s
  retries: 5
  start_period: 30s
```

| Opción | Significado |
|---|---|
| `test` | Comando que comprueba si MariaDB responde. `mariadb-admin` viene incluido en la imagen |
| `-h 127.0.0.1` | Durante la inicialización, MariaDB arranca un servidor temporal que no escucha por red. Al comprobar por TCP, el healthcheck solo da OK cuando el servidor definitivo ya acepta conexiones |
| `interval` / `timeout` / `retries` | Se comprueba cada 10 s, con 5 s de margen y hasta 5 fallos seguidos antes de marcarlo como `unhealthy` |
| `start_period` | Los fallos de los primeros 30 s no cuentan, mientras MariaDB se inicializa |

El orden de arranque con `depends_on` queda así:

```
mariadb (healthy) ──► db-init (completed) ──► wordpress ──► nginx ──► https-portal
        └─────────────────────────────────► phpmyadmin ──┘
```

| Condición | Significado |
|---|---|
| `service_healthy` | Espera a que el healthcheck del servicio dé OK |
| `service_completed_successfully` | Espera a que el servicio termine con código de salida 0 |
| Sin condición (`- nginx`) | Solo espera a que el contenedor se haya creado |

### 6.5. Volúmenes

| Volumen | Usado por | Contenido |
|---|---|---|
| `mariadb_data` | `mariadb` | Datos de la base de datos |
| `wordpress_data` | `wordpress` (lectura y escritura) y `nginx` (solo lectura) | Archivos de WordPress, temas, plugins e imágenes subidas |
| `phpmyadmin_data` | `phpmyadmin` y `nginx` (solo lectura) | Archivos de phpMyAdmin |
| `https_portal_data` | `https-portal` | Certificados de Let's Encrypt |

nginx necesita los archivos de WordPress y phpMyAdmin para servir directamente los archivos estáticos (CSS, JavaScript, imágenes). Por eso comparte sus volúmenes, en modo solo lectura (`:ro`), y les pasa a PHP-FPM únicamente los archivos `.php`.

### 6.6. HTTPS-PORTAL

| Variable | Valor | Significado |
|---|---|---|
| `DOMAINS` | `fran-https.ddns.net -> http://nginx:8080` | Dominio del certificado y servicio interno al que se reenvían las peticiones |
| `STAGE` | `staging` → `production` | Primero un certificado de prueba y, cuando todo funciona, el real |

HTTPS-PORTAL también redirige HTTP a HTTPS y renueva el certificado automáticamente antes de que caduque.

---

## 7. Configuración de nginx

`nginx/default.conf` define dos servidores:

```nginx
# WordPress: recibe las peticiones de https-portal
server {
    listen 8080;
    server_name _;

    root /var/www/wordpress;
    index index.php;
    client_max_body_size 64M;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
        fastcgi_param HTTPS on;
        fastcgi_param HTTP_AUTHORIZATION $http_authorization;
        fastcgi_pass wordpress:9000;
    }

    location ~ /\.ht {
        deny all;
    }
}

# phpMyAdmin: publicado en el puerto 8080 de la máquina
server {
    listen 8081;
    server_name _;

    root /var/www/phpmyadmin;
    index index.php;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
        fastcgi_pass phpmyadmin:9000;
    }
}
```

| Directiva | Función |
|---|---|
| `try_files $uri $uri/ /index.php?$args` | Enlaces permanentes de WordPress: si la URL no es un archivo ni una carpeta, la resuelve `index.php`. Sustituye al `.htaccess` de Apache |
| `fastcgi_pass wordpress:9000` | Envía los `.php` a PHP-FPM, en el contenedor de WordPress |
| `SCRIPT_FILENAME /var/www/html...` | Ruta del archivo **dentro del contenedor de PHP**. nginx tiene los archivos en `/var/www/wordpress`, pero PHP-FPM en `/var/www/html` |
| `fastcgi_param HTTPS on` | El visitante entra por HTTPS, pero a WordPress la petición le llega por HTTP desde nginx. Sin esto, WordPress no sabría que la conexión es segura y entraría en un bucle de redirecciones |
| `client_max_body_size 64M` | Permite subir archivos de hasta 64 MB a la biblioteca de medios |
| `location ~ /\.ht { deny all; }` | Bloquea el acceso a archivos `.htaccess` u `.htpasswd` |

---

## 8. Variables de entorno (.env)

Todas las variables están en el archivo `.env`, que Docker Compose lee automáticamente y sustituye en las referencias `${...}` del `compose.yaml`:

```
MARIADB_ROOT_PASSWORD=********
MARIADB_DATABASE=wordpress
MARIADB_USER=wp_user
MARIADB_PASSWORD=********
DOMAIN=fran-https.ddns.net
STAGE=staging
```

| Variable | Usada en | Para qué |
|---|---|---|
| `MARIADB_ROOT_PASSWORD` | `mariadb`, `db-init` | Contraseña de root de MariaDB |
| `MARIADB_DATABASE` | `db-init`, `wordpress` (como `WORDPRESS_DB_NAME`) | Base de datos de WordPress |
| `MARIADB_USER` | `db-init`, `wordpress` (como `WORDPRESS_DB_USER`) | Usuario de WordPress en MariaDB |
| `MARIADB_PASSWORD` | `db-init`, `wordpress` (como `WORDPRESS_DB_PASSWORD`) | Contraseña de ese usuario |
| `DOMAIN` | `https-portal` | Dominio del sitio y del certificado |
| `STAGE` | `https-portal` | Tipo de certificado: `staging` o `production` |

Las variables de WordPress (`WORDPRESS_DB_*`) toman su valor de las de MariaDB, así cada dato solo se escribe una vez. `WORDPRESS_DB_HOST` vale `mariadb` y `PMA_HOST` también, porque es el nombre del servicio de la base de datos.

![Archivo .env](img/09-env.png)

---

## 9. Puesta en producción

```bash
git clone https://github.com/Frxnker/practica-3.2-DAW.git
cd practica-3.2-DAW
cp .env.example .env
nano .env
docker compose up -d
docker compose ps
```

Docker Compose crea las redes y los volúmenes, espera a que MariaDB esté `healthy` y después arranca el resto de servicios:

![Primer despliegue](img/10-compose-ps-inicial.png)

---

## 10. Problema encontrado: MariaDB no creaba la base de datos

En el primer despliegue, WordPress respondía con un **error 500** y el mensaje *"Database Error"*.

Al revisar los usuarios y las bases de datos de MariaDB, se vio que no existían ni `wp_user` ni `wordpress`:

```bash
docker compose exec mariadb mariadb -u root -p -e "SELECT user, host FROM mysql.user; SHOW DATABASES;"
```

La causa estaba en el script de arranque de la imagen DHI. A diferencia de la imagen oficial de MariaDB, solo usa `MARIADB_ROOT_PASSWORD` e **ignora `MARIADB_DATABASE`, `MARIADB_USER` y `MARIADB_PASSWORD`**:

```bash
docker run --rm --entrypoint cat dhi.io/mariadb:11.8 /usr/local/bin/docker-entrypoint.sh \
  | grep -n -o -E '(MARIADB|MYSQL)_[A-Z_]+' | sort -t: -k2 -u
```

![Diagnóstico de MariaDB](img/11-diagnostico-mariadb.png)

**Solución:** se añade el servicio `db-init`, siguiendo el mismo enfoque que el ejemplo oficial de Docker para WordPress con imágenes endurecidas. Usa la propia imagen de MariaDB, pero en lugar del servidor ejecuta el cliente `mariadb`, que se conecta como root y crea la base de datos y el usuario con los valores del `.env`:

```sql
CREATE DATABASE IF NOT EXISTS wordpress;
CREATE USER IF NOT EXISTS 'wp_user'@'%' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'%';
FLUSH PRIVILEGES;
```

- `IF NOT EXISTS` permite ejecutarlo todas las veces que haga falta sin errores.
- `'wp_user'@'%'` permite al usuario conectarse desde cualquier contenedor de la red, no solo desde el de MariaDB.
- WordPress espera a que `db-init` termine bien (`service_completed_successfully`) antes de arrancar.

Tras el cambio, `db-init` termina con `Exited (0)` y WordPress redirige al instalador:

![db-init y WordPress funcionando](img/12-db-init.png)

---

## 11. Certificado de producción e instalación de WordPress

Primero se despliega con `STAGE=staging`, para comprobar que HTTPS-PORTAL obtiene el certificado sin gastar los intentos de certificados reales de Let's Encrypt. Cuando funciona, se cambia el `.env`:

```
STAGE=production
```

```bash
docker compose up -d
```

Docker Compose solo vuelve a crear `https-portal`. El navegador ya acepta el certificado, emitido por **Let's Encrypt** para `fran-https.ddns.net`:

![Certificado de Let's Encrypt](img/13-certificado.png)

Después se completa el instalador de WordPress: idioma, título del sitio y usuario administrador. No pide los datos de la base de datos, porque la imagen genera el `wp-config.php` a partir de las variables `WORDPRESS_DB_*`.

![Instalador de WordPress](img/14-wp-instalacion.png)

![Escritorio de WordPress](img/15-wp-escritorio.png)

---

## 12. Comprobaciones finales

### 12.1. Enlaces permanentes

En **Ajustes → Enlaces permanentes** se elige **Nombre de la entrada**. La entrada de ejemplo carga en `/hola-mundo/`, lo que confirma que el `try_files` de nginx funciona:

![Entrada con enlace permanente](img/16-wp-hola-mundo.png)

### 12.2. phpMyAdmin

En `http://52.70.117.247:8080`, con el usuario `wp_user`, se ve la base de datos `wordpress` con las tablas que ha creado WordPress:

![phpMyAdmin](img/17-phpmyadmin.png)

### 12.3. Estado de los servicios y redirección a HTTPS

```bash
docker compose ps -a
curl -I http://fran-https.ddns.net
```

Todos los servicios están en ejecución, MariaDB y HTTPS-PORTAL aparecen como `healthy`, `db-init` terminó con `Exited (0)` y las peticiones HTTP se redirigen a HTTPS con un `301`:

![Estado final](img/18-compose-ps-final.png)

---

## Referencias

- [Enunciado de la práctica](https://josejuansanchez.org/iaw/practica-wordpress-docker/index.html)
- [Docker Hardened Images](https://docs.docker.com/dhi/)
- [Catálogo DHI: WordPress](https://hub.docker.com/hardened-images/catalog/dhi/wordpress)
- [Catálogo DHI: MariaDB](https://hub.docker.com/hardened-images/catalog/dhi/mariadb)
- [Catálogo DHI: phpMyAdmin](https://hub.docker.com/hardened-images/catalog/dhi/phpmyadmin)
- [Control del orden de arranque en Compose](https://docs.docker.com/compose/how-tos/startup-order/)
- [Referencia del archivo Compose](https://docs.docker.com/reference/compose-file/)
- [HTTPS-PORTAL](https://github.com/SteveLTN/https-portal)