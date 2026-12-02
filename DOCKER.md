# events en Docker

Imagen de **events** (cartelera, sectores, cupos y fotos), puerto **3002**. Todavía sin Docker Compose: un contenedor a la vez, que usa lo que corre en tu PC.

Necesita: PostgreSQL (`events_db`) en tu PC.

## 1. Construir la imagen

```powershell
docker build -t entradasya-events .
```

El `Dockerfile` tiene dos etapas: **build** instala todas las dependencias y compila TypeScript; la imagen final copia solo `dist/`, `node_modules`, `prisma/` y corre con el usuario `node` (sin privilegios). El `.dockerignore` deja fuera `node_modules`, `.env`, llaves y `dist` de tu PC.

## 2. Variables de entorno

```powershell
Copy-Item docker.env.example docker.env
```

`docker.env` es igual que `.env.example`, pero con `host.docker.internal` en lugar de `localhost` (dentro del contenedor, `localhost` es el propio contenedor) y las rutas de las llaves y carpetas dentro de la imagen. `docker.env` no se sube a git.

## 3. Ejecutar

Detén antes el events que corre con `dev.ps1` (o con `npm run start:dev`): usan el mismo puerto.

```powershell
docker run -d --name events -p 3002:3002 --env-file docker.env -v "D:\Diplomado-2026\tickect-ya\keys:/app/keys:ro" -v entradasya-events-fotos:/app/storage entradasya-events
```

- `-d`: en segundo plano · `--name events`: nombre del contenedor · `-p 3002:3002`: publica el puerto en tu PC.
- `--env-file docker.env`: las variables del paso 2.
- `-v …\keys:/app/keys:ro`: monta las llaves JWT de tu PC (la carpeta `keys` del monorepo) dentro del contenedor, solo lectura. Nunca se copian a la imagen.
- `-v entradasya-events-fotos:/app/storage`: volumen de Docker para las fotos de los eventos (sobreviven si borras el contenedor).

Al arrancar, el contenedor aplica las migraciones pendientes (`prisma migrate deploy`) y después inicia el servicio. Si la base ya está migrada no hace nada. Para saltarlo: `-e MIGRAR=false`.

## 4. Comprobar

```powershell
docker ps                                  # STATUS: Up … (healthy)
docker logs -f events                         # logs del servicio (Ctrl+C para salir)
curl.exe http://localhost:3002/health
```

## 5. Detener y borrar

```powershell
docker stop events
docker rm events
```

> En Linux (sin Docker Desktop) agrega `--add-host=host.docker.internal:host-gateway` al `docker run`.
