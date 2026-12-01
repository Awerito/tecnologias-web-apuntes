---
title: "Docker: Contenedores para el desarrollo"
author: "Diego Muñoz"
date: "01 de diciembre de 2026"
theme: "metropolis"
aspectratio: 169
colorlinks: true
---

# Docker

* Herramienta para empaquetar una aplicación con todo lo que necesita para correr.
* La usan desarrolladores web, backend, móvil, de datos y DevOps.
* **Imagen**: el paquete.
* **Contenedor**: la imagen en ejecución.
* **Compose**: varios contenedores levantados juntos.

---

# El problema

## En mi máquina funciona

* Cada computador tiene su propia versión de Node, Python o PostgreSQL.
* Instalar una base de datos cambia según el sistema operativo.
* Un proyecto pide PostgreSQL 17 y otro pide PostgreSQL 19.

**Ejemplo:** el proyecto corre en el computador de quien lo escribió, pero falla en el de su compañero y en el servidor.

---

# Contenedor

Proceso aislado que trae su propio sistema de archivos, bibliotecas y configuración.

* Comparte el kernel del sistema operativo anfitrión.
* Arranca en segundos y pesa megabytes.
* No es una máquina virtual: una máquina virtual emula un computador completo con su propio sistema operativo.

**Ejemplo:** PostgreSQL corriendo en un contenedor, sin instalarlo en el computador.

---

# Contenedor

## Contenedor y máquina virtual

\centering

![](imgs/container-vs-vm.png){ width=80% }

---

# Imagen y contenedor

* **Imagen**: plantilla de solo lectura con el sistema de archivos y el comando de inicio.
* **Contenedor**: una instancia de la imagen en ejecución.
* De una imagen salen muchos contenedores.
* Borrar un contenedor no borra la imagen.

**Ejemplo:** la imagen `postgres:19` es la receta, cada contenedor es una base de datos corriendo a partir de ella.

---

# Imagen y contenedor

## Capas

\centering

![](imgs/image-layers.png){ width=80% }

---

# Docker Hub

* Registro público de imágenes: [hub.docker.com](https://hub.docker.com).
* Imágenes oficiales: `postgres`, `nginx`, `node`, `python`, `redis`.
* El nombre lleva una etiqueta con la versión: `postgres:19`, `node:24-alpine`.
* Sin etiqueta se usa `latest`, que cambia con el tiempo.
* La página de cada imagen documenta sus variables, puertos y volúmenes.

---

# Docker Hub

## Registro, repositorio y etiqueta

\centering

![](imgs/registry-tags.png){ width=80% }

---

# Instalación

* Windows y macOS: **Docker Desktop**.
* Linux: **Docker Engine**.
* Instrucciones oficiales: [docs.docker.com/get-started/get-docker](https://docs.docker.com/get-started/get-docker/).

Probar la instalación:

```bash
docker run hello-world
```

---

# Correr PostgreSQL

```bash
docker run -d --name mi-postgres \
  -e POSTGRES_PASSWORD=secreto \
  -p 5432:5432 \
  -v datos-pg:/var/lib/postgresql \
  postgres:19
```

* Si la imagen no está en el computador, Docker la descarga de Docker Hub.

---

# Opciones de docker run

* `-d`: corre en segundo plano y devuelve el terminal.
* `--name`: nombre del contenedor para usarlo en otros comandos.
* `-e`: variable de entorno. `POSTGRES_PASSWORD` es obligatoria en la imagen `postgres`.
* `-p`: publica un puerto.
* `-v`: monta un volumen.

---

# Puertos

* El contenedor tiene su propia red.
* `-p 5432:5432` es `puerto del computador:puerto del contenedor`.
* Sin `-p` el servicio corre, pero no se alcanza desde afuera.
* Si el puerto del computador está ocupado, se cambia solo el de la izquierda: `-p 5433:5432`.

**Ejemplo:** DBeaver o pgAdmin se conectan a `localhost:5432` como a cualquier PostgreSQL.

---

# Volúmenes

* Lo que se escribe dentro de un contenedor se pierde al borrarlo.
* Un **volumen** guarda datos fuera del contenedor.
* `-v datos-pg:/var/lib/postgresql` es `nombre del volumen:carpeta del contenedor`.
* Un contenedor nuevo con el mismo volumen recupera los datos.

**Ejemplo:** borrar `mi-postgres` y crearlo de nuevo con `datos-pg` mantiene las tablas.

---

# Comandos básicos

```bash
docker ps                  # running containers
docker ps -a               # all containers, stopped included
docker logs mi-postgres    # container output
docker exec -it mi-postgres psql -U postgres
docker stop mi-postgres
docker start mi-postgres
docker rm mi-postgres      # delete a stopped container
docker images              # downloaded images
```

---

# Dockerfile

* Archivo con los pasos para construir una imagen propia.
* Parte de una imagen base con `FROM`.
* Cada instrucción agrega una capa que Docker guarda en caché.
* Va en la raíz del proyecto, sin extensión.

**Ejemplo:** empaquetar el build de Vite de la clase de despliegue en una imagen con nginx.

---

# Dockerfile de Vite

En un proyecto creado con `pnpm create vite`:

```dockerfile
FROM node:24-alpine AS build
COPY --from=ghcr.io/pnpm/pnpm:12-alpine /opt/pnpm /opt/pnpm
RUN ln -s /opt/pnpm/pnpm /usr/local/bin/pnpm
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

---

# Instrucciones del Dockerfile

* `FROM`: imagen base. `AS build` le da nombre a la etapa.
* `COPY --from`: copia archivos desde otra imagen o etapa.
* `RUN`: ejecuta un comando al construir.
* `WORKDIR`: carpeta de trabajo dentro de la imagen.
* `package.json` se copia antes que el resto para reusar la caché de `pnpm install`.

---

# Etapas

* **build**: Node y pnpm instalan dependencias y generan `dist/`.
* **final**: nginx sirve solo `dist/`.
* La imagen final no lleva Node ni `node_modules`.
* nginx sirve los archivos de `/usr/share/nginx/html` en el puerto 80.

---

# .dockerignore

* Archivos que no se envían a Docker al construir.
* Evita copiar `node_modules` del computador dentro de la imagen.

```text
node_modules
dist
```

---

# Construir y correr

```bash
docker build -t mi-app .
docker run -d --name mi-app -p 8080:80 mi-app
```

* `-t`: nombre de la imagen.
* `.`: carpeta con el `Dockerfile`.
* La app queda en [localhost:8080](http://localhost:8080).

---

# Docker Compose

* Un proyecto real usa varios servicios: app, base de datos, caché.
* Un `docker run` por servicio es largo y fácil de equivocar.
* `compose.yaml` describe todos los servicios en un archivo.
* Un comando levanta todo.

---

# compose.yaml

```yaml
services:
  web:
    build: .
    ports: ["8080:80"]
  db:
    image: postgres:19
    environment:
      POSTGRES_PASSWORD: secreto
    ports: ["5432:5432"]
    volumes: ["datos:/var/lib/postgresql"]

volumes:
  datos:
```

---

# Correr con Compose

```bash
docker compose up -d    # build and start every service
docker compose ps       # service status
docker compose logs db  # output of one service
docker compose down     # stop and delete containers
```

* `down` borra los contenedores, pero no los volúmenes.
* Los datos de `datos` siguen ahí en el siguiente `up`.

---

# Red entre servicios

* Compose crea una red para los servicios del archivo.
* Cada servicio se alcanza por su nombre.
* Un backend en la misma red se conecta a `db:5432`, no a `localhost:5432`.
* Dentro de un contenedor, `localhost` es el propio contenedor.

\centering

![](imgs/compose-network.png){ width=64% }

\par

---

# Dónde se usa

* **Desarrollo**: bases de datos y servicios sin instalarlos.
* **Proyectos en equipo**: todos corren las mismas versiones con `docker compose up`.
* **CI**: los tests corren en el mismo entorno en cada push.
* **Despliegue**: el servidor corre la misma imagen que se probó.
* **Datos y ciencia**: notebooks y modelos con sus dependencias exactas.

---

# Resumen

* Imagen: plantilla. Contenedor: imagen en ejecución.
* `docker run` con `-d`, `--name`, `-e`, `-p` y `-v`.
* Puertos: `computador:contenedor`.
* Volúmenes: los datos sobreviven al contenedor.
* `Dockerfile`: receta de una imagen propia, en etapas.
* `compose.yaml`: varios servicios con un comando.
* Entre servicios se usa el nombre del servicio, no `localhost`.

---

# Preguntas y Discusión

¿Tienes dudas? ¡Hablemos!
