# GK Barbería — Sistema de reservas

Aplicación para reservar turnos en una barbería: página pública de reservas y
acceso del personal a la agenda, los clientes y la administración.

## Componentes

**Backend** — API REST en Python con FastAPI y PostgreSQL. Gestiona usuarios,
disponibilidad, turnos, confirmación por correo y cancelaciones. Escucha en
`http://127.0.0.1:8000` y su documentación interactiva queda en
`http://127.0.0.1:8000/docs`.

**Frontend** — Aplicación web en React 19 + TypeScript + Vite. Consume la API a
través de `/api` y se abre en `http://127.0.0.1:5173`.

El frontend necesita el backend en ejecución. Sin él la interfaz carga, pero los
datos y las operaciones no funcionan.

## Orden de ejecución

1. Clonar los dos repositorios.
2. Instalar los requisitos del sistema operativo.
3. Crear la base de datos y configurar los archivos `.env`.
4. Instalar las dependencias del backend y del frontend.
5. Iniciar el backend (puerto `8000`).
6. Iniciar el frontend (puerto `5173`).
7. Abrir `http://127.0.0.1:5173`.

Seguí la sección de tu sistema: [Windows](#windows) o [Linux](#linux).

---

## Windows

### 1. Requisitos

| Herramienta | Versión | Para qué |
| --- | --- | --- |
| Python | 3.13 | ejecutar el backend |
| Node.js | 20.19 o superior | ejecutar el frontend |
| PostgreSQL | probado con 18.4 | base de datos |
| Git | cualquiera | clonar los repositorios |

Instalación con `winget` (incluido en Windows 10/11):

```powershell
winget install --id Python.Python.3.13 -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Git.Git -e
winget search PostgreSQL          # instalá el paquete que aparezca
```

Si `winget` no encuentra un paquete, descargalo del sitio oficial. Cerrá y volvé
a abrir la terminal después de instalar. Verificá:

```powershell
python --version      # 3.13
node -v               # 20.19 o superior
git --version
```

### 2. Clonar los repositorios

```powershell
New-Item -ItemType Directory -Force "$HOME\barberia" | Out-Null
Set-Location "$HOME\barberia"
git clone https://github.com/arielalmeida04/python-SysReservaBarberia.git
git clone https://github.com/Josias2910/barberia-frontend.git
```

Los comandos siguientes asumen que ambos quedaron en `$HOME\barberia\`.

### 3. Base de datos y variables de entorno

Con PostgreSQL instalado y en ejecución, creá la base desde el **SQL Shell
(psql)** o **pgAdmin** del menú Inicio:

```powershell
psql -U postgres -c "CREATE DATABASE sysbarberia25dejunio;"
```

Configurá el backend:

```powershell
Set-Location "$HOME\barberia\python-SysReservaBarberia"
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

En `.env` completá como mínimo (reemplazá la contraseña por la que definiste al
instalar PostgreSQL):

```dotenv
URL_BASE_DATOS=postgresql+psycopg://postgres:TU_CONTRASENA@localhost:5432/sysbarberia25dejunio
SECRETO_JWT=un-texto-largo-y-propio
PEPPER_CODIGO=otro-texto-largo-y-propio
ADMIN_EMAIL=admin@barberia.local
ADMIN_CONTRASENA=una-contrasena-segura
```

`ADMIN_EMAIL` y `ADMIN_CONTRASENA` crean la cuenta del dueño. El envío de correos
es opcional: sin las variables `SMTP_*` el sistema funciona, pero no envía los
códigos de confirmación.

Configurá el frontend:

```powershell
Set-Location "$HOME\barberia\barberia-frontend"
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
```

`.env.local` ya trae lo necesario (`VITE_API_URL=/api` y
`API_PROXY_TARGET=http://127.0.0.1:8000`).

### 4. Instalar dependencias

Backend:

```powershell
Set-Location "$HOME\barberia\python-SysReservaBarberia"
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Frontend:

```powershell
Set-Location "$HOME\barberia\barberia-frontend"
npm.cmd ci
```

### 5. Iniciar el backend

La primera vez, aplicá el esquema y cargá los datos iniciales:

```powershell
Set-Location "$HOME\barberia\python-SysReservaBarberia"
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m scripts.inicializar
```

Después, cada vez que quieras levantar el servidor:

```powershell
Set-Location "$HOME\barberia\python-SysReservaBarberia"
.\.venv\Scripts\python.exe -m uvicorn main:app --port 8000
```

`alembic upgrade head` crea las tablas. `scripts.inicializar` carga los roles, las
70 franjas horarias, el servicio inicial y la cuenta del dueño; se puede repetir
sin duplicar datos. Dejá esta terminal abierta.

### 6. Iniciar el frontend

En otra terminal:

```powershell
Set-Location "$HOME\barberia\barberia-frontend"
npm.cmd run dev
```

### 7. Acceder al sistema

Abrí **http://127.0.0.1:5173** en el navegador. La API responde en
`http://127.0.0.1:8000` y su documentación en `http://127.0.0.1:8000/docs`.

---

## Linux

### 1. Requisitos

| Herramienta | Versión | Para qué |
| --- | --- | --- |
| Python | 3.13 | ejecutar el backend |
| Node.js | 20.19 o superior | ejecutar el frontend |
| PostgreSQL | probado con 19.0 | base de datos |
| Git | cualquiera | clonar los repositorios |

**Debian / Ubuntu**

```bash
sudo apt update
sudo apt install -y git python3 python3-venv nodejs npm postgresql
sudo systemctl enable --now postgresql
```

**Fedora**

```bash
sudo dnf install -y git python3 nodejs npm postgresql-server
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

**Arch Linux**

```bash
sudo pacman -S --needed git python nodejs npm postgresql
sudo -u postgres initdb -D /var/lib/postgres/data
sudo systemctl enable --now postgresql
```

Verificá las versiones:

```bash
python3 --version     # 3.13
node -v               # 20.19 o superior
git --version
```

Si tu distribución trae un Node menor a 20.19, instalá uno más nuevo:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

### 2. Clonar los repositorios

```bash
mkdir -p ~/barberia && cd ~/barberia
git clone https://github.com/arielalmeida04/python-SysReservaBarberia.git
git clone https://github.com/Josias2910/barberia-frontend.git
```

Los comandos siguientes asumen que ambos quedaron en `~/barberia/`.

### 3. Base de datos y variables de entorno

Con PostgreSQL en ejecución, creá la base y definí una contraseña:

```bash
sudo -u postgres psql -c "CREATE DATABASE sysbarberia25dejunio;"
sudo -u postgres psql -c "ALTER USER postgres PASSWORD 'TU_CONTRASENA';"
```

Configurá el backend:

```bash
cd ~/barberia/python-SysReservaBarberia
cp -n .env.example .env
```

En `.env` completá como mínimo:

```dotenv
URL_BASE_DATOS=postgresql+psycopg://postgres:TU_CONTRASENA@localhost:5432/sysbarberia25dejunio
SECRETO_JWT=un-texto-largo-y-propio
PEPPER_CODIGO=otro-texto-largo-y-propio
ADMIN_EMAIL=admin@barberia.local
ADMIN_CONTRASENA=una-contrasena-segura
```

`ADMIN_EMAIL` y `ADMIN_CONTRASENA` crean la cuenta del dueño. El envío de correos
es opcional: sin las variables `SMTP_*` el sistema funciona, pero no envía los
códigos de confirmación.

Configurá el frontend:

```bash
cd ~/barberia/barberia-frontend
cp -n .env.example .env.local
```

`.env.local` ya trae lo necesario (`VITE_API_URL=/api` y
`API_PROXY_TARGET=http://127.0.0.1:8000`).

### 4. Instalar dependencias

Backend:

```bash
cd ~/barberia/python-SysReservaBarberia
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Frontend:

```bash
cd ~/barberia/barberia-frontend
npm ci
```

### 5. Iniciar el backend

La primera vez, aplicá el esquema y cargá los datos iniciales:

```bash
cd ~/barberia/python-SysReservaBarberia
./.venv/bin/python -m alembic upgrade head
./.venv/bin/python -m scripts.inicializar
```

Después, cada vez que quieras levantar el servidor:

```bash
cd ~/barberia/python-SysReservaBarberia
./.venv/bin/python -m uvicorn main:app --port 8000
```

`alembic upgrade head` crea las tablas. `scripts.inicializar` carga los roles, las
70 franjas horarias, el servicio inicial y la cuenta del dueño; se puede repetir
sin duplicar datos. Dejá esta terminal abierta.

### 6. Iniciar el frontend

En otra terminal:

```bash
cd ~/barberia/barberia-frontend
npm run dev
```

### 7. Acceder al sistema

Abrí **http://127.0.0.1:5173** en el navegador. La API responde en
`http://127.0.0.1:8000` y su documentación en `http://127.0.0.1:8000/docs`.

---

## Pruebas y compilación

### Windows

```powershell
# Frontend
Set-Location "$HOME\barberia\barberia-frontend"
npm.cmd test
npm.cmd run typecheck
npm.cmd run build

# Backend (requiere requirements-dev.txt)
Set-Location "$HOME\barberia\python-SysReservaBarberia"
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest
```

### Linux

```bash
# Frontend
cd ~/barberia/barberia-frontend
npm test
npm run typecheck
npm run build

# Backend (requiere requirements-dev.txt)
cd ~/barberia/python-SysReservaBarberia
./.venv/bin/python -m pip install -r requirements-dev.txt
./.venv/bin/python -m pytest
```

## Notas

- Los puertos `5173` y `8000` son fijos. Si están ocupados, el servidor no
  arranca en otro puerto: cerrá el proceso que los usa antes de iniciar.
- El navegador pide `/api/...` y Vite lo reenvía al backend quitando el prefijo
  `/api`.
- `.env` y `.env.local` no se versionan. No pongas secretos en variables
  `VITE_*`: todo lo que empieza con `VITE_` se publica en el navegador.
- `npm run build` genera `dist/`, pero el proxy de desarrollo no se publica con
  él: un alojamiento estático necesita su propio proxy para `/api` o una URL de
  API con CORS bien configurado.
