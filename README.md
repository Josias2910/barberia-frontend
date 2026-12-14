# GK Barbería — Frontend independiente

Frontend existente de reservas públicas sin cuenta y acceso separado del
personal. Conserva React, TypeScript, Vite, CSS, `fetch` y los temas Crema,
Blanco y Negro. Separar los repositorios no exige reescribir las APIs.

## Origen

- Repositorio: https://github.com/arielalmeida04/python-SysReservaBarberia.git
- Rama: `frontend-reservas-publicas`.
- SHA extraído: `9fa8f5f8dc31a45c723c2b93a65cc7f1ae6d2222`.
- Consulta remota del 7 de diciembre de 2026: coincide con el commit de referencia.
- Se extrajeron únicamente los 39 archivos versionados de `frontend/` a esta
  raíz, sin copiar el historial Git ni archivos del backend.

## Requisitos comunes

Hay dos escenarios: correr **solo el frontend**, o correr el **sistema completo**
(con el backend FastAPI + PostgreSQL).

| Qué | Para qué | ¿Obligatorio? | Cómo comprobarlo |
| --- | --- | --- | --- |
| Git | clonar y versionar el repo | solo si clonás | `git --version` |
| Node.js 20.19+ | Vite, React, TypeScript y los tests; incluye `npm` | **sí** | `node -v` |
| npm | instalar dependencias (`npm ci`) | **sí**, viene con Node | `npm -v` |
| Python 3.11+ | backend FastAPI | solo si levantás el backend | `python3 --version` (Linux) / `python --version` (Windows) |
| PostgreSQL | base de datos del backend | solo si levantás el backend | `psql --version` |

**No hay que descargar** React, React DOM, Vite, TypeScript, Vitest ni Testing
Library: los instala `npm ci` desde `package-lock.json`. Tampoco hace falta
Docker, un servidor web aparte (el servidor de desarrollo es Vite) ni Python para
trabajar solo con el frontend.

Los puertos son fijos por configuración: `5173` para el frontend y `8000` para el
backend. Tienen que estar libres; Vite no busca otro puerto si `5173` está
ocupado.

Entornos ya probados:

- **Linux (Debian 13)**: Node 22.23.4 y npm 10.9.9.
- **Windows**: Node 24.15.0 y npm 12.0.2.

---

## Linux

Todos los comandos de esta sección son para Linux (bash/zsh). Para Windows, ver
la sección [Windows](#windows).

### 1. Instalar herramientas

**Debian 13 / Ubuntu 24.04**

```bash
sudo apt update
sudo apt install -y git curl nodejs npm
# Solo si vas a levantar el backend:
sudo apt install -y python3 python3-venv postgresql
```

En Debian 13 el paquete `nodejs` ya es 20.19.2. Si tu distro trae una versión
menor a 20.19, instalá una más nueva:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

**Fedora**

```bash
sudo dnf install -y git nodejs npm
# Solo si vas a levantar el backend:
sudo dnf install -y python3 postgresql-server
```

**Arch Linux**

```bash
sudo pacman -S --needed git nodejs npm
# Solo si vas a levantar el backend:
sudo pacman -S --needed python postgresql
```

Verificá las herramientas:

```bash
node -v        # debe ser 20.19.0 o superior
npm -v
git --version
```

### 2. Instalar el proyecto

Desde la carpeta del frontend. Si ya existe `node_modules/` podés saltear el
`npm ci`; si borraste o actualizaste dependencias, repetilo.

```bash
cd /media/ariel/1TB/Proyectos/react-sysBarberia25deJunio/barberia-frontend
npm ci --cache .cache/npm
```

Si no existe `.env.local`, copiá `.env.example`:

```bash
cp -n .env.example .env.local
```

Contenido de `.env.local`:

```dotenv
VITE_API_URL=/api
API_PROXY_TARGET=http://127.0.0.1:8000
```

`.env.local` está ignorado por Git. Nunca pongas secretos del backend ni
credenciales en variables `VITE_*` o archivos versionados.

### 3. Preparar el backend (solo si no lo tenés levantado)

El backend es otro repositorio. Si nunca lo corriste:

```bash
cd /media/ariel/1TB/Proyectos/python-SysReservaBarberia25deJunio
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Además necesita PostgreSQL iniciado, un archivo `.env` con `URL_BASE_DATOS`
(ver `.env.example` del backend) y el esquema migrado:

```bash
cd /media/ariel/1TB/Proyectos/python-SysReservaBarberia25deJunio
./.venv/bin/python -m alembic upgrade head
```

El detalle de la base y el seed está en el README del backend.

### 4. Iniciar

Si el backend ya está corriendo, o solo querés ver la interfaz sin datos reales,
alcanza con la Terminal 2. Si el puerto `8000` ya está ocupado probablemente el
backend esté corriendo y no haga falta un segundo.

Terminal 1 — backend:

```bash
cd /media/ariel/1TB/Proyectos/python-SysReservaBarberia25deJunio
PYTHONDONTWRITEBYTECODE=1 ./.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Terminal 2 — frontend:

```bash
cd /media/ariel/1TB/Proyectos/react-sysBarberia25deJunio/barberia-frontend
npm run dev
```

Abrí **http://127.0.0.1:5173** en el navegador.

### 5. Detener

`Ctrl+C` en cada terminal. Si un proceso quedó colgado o en segundo plano, buscá
quién ocupa el puerto y cerralo:

```bash
ss -ltnp | grep -E ':(5173|8000)\b'
kill <PID>
```

### 6. Verificar

Pruebas, tipos y build (no necesitan los servidores levantados):

```bash
cd /media/ariel/1TB/Proyectos/react-sysBarberia25deJunio/barberia-frontend
npm test
npm run typecheck
npm run build
```

Comprobaciones HTTP de lectura con ambos servidores iniciados:

```bash
curl -s http://127.0.0.1:5173/api/salud
curl -s http://127.0.0.1:5173/api/publico/servicios
fecha=$(TZ=America/Argentina/Cordoba date +%F)
curl -s "http://127.0.0.1:5173/api/publico/disponibilidad?fecha=$fecha"
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5173/api/salud
```

Las respuestas deben venir del backend, nunca ser el HTML de Vite. `/api/salud`
debe devolver `{"estado":"ok"}` con `200`; `/api/auth/me` responde `401` JSON sin
sesión. Para servir el build en el puerto 4173:

```bash
npm run preview
```

### Comandos frecuentes (Linux)

```bash
npm ci --cache .cache/npm    # instalar dependencias
npm run dev                  # servidor de desarrollo en 5173
npm test                     # pruebas
npm run typecheck            # verificar tipos
npm run build                # compilar a dist/
npm run preview              # servir dist/ en 4173
```

---

## Windows

Todos los comandos de esta sección son para Windows con PowerShell. En Windows
se usa `npm.cmd` para no chocar con el alias de PowerShell. Para Linux, ver la
sección [Linux](#linux).

### 1. Instalar herramientas

`winget` viene incluido en Windows 10/11. Si algún ID no existe en tu versión,
buscá el paquete con `winget search <nombre>` o usá el instalador oficial del
sitio.

```powershell
winget install --id Git.Git -e
winget install --id OpenJS.NodeJS.LTS -e
# Solo si vas a levantar el backend:
winget install --id Python.Python.3.13 -e
winget search PostgreSQL          # elegí el paquete de tu versión
```

Cerrá y volvé a abrir la terminal después de instalar, para que tome el `PATH`.
Verificá las herramientas:

```powershell
node -v        # debe ser 20.19.0 o superior
npm.cmd -v
git --version
```

### 2. Instalar el proyecto

Desde la carpeta del frontend. Si ya existe `node_modules/` podés saltear el
`npm.cmd ci`; si borraste o actualizaste dependencias, repetilo.

```powershell
Set-Location 'C:\Users\Josias\Desktop\Proyecto-Front'
npm.cmd ci --cache .cache/npm
```

Si no existe `.env.local`, copiá `.env.example`:

```powershell
if (-not (Test-Path .env.local)) { Copy-Item .env.example .env.local }
```

Contenido de `.env.local`:

```dotenv
VITE_API_URL=/api
API_PROXY_TARGET=http://127.0.0.1:8000
```

`.env.local` está ignorado por Git. Nunca pongas secretos del backend ni
credenciales en variables `VITE_*` o archivos versionados.

### 3. Preparar el backend (solo si no lo tenés levantado)

El backend es otro repositorio. Si nunca lo corriste:

```powershell
Set-Location 'C:\Users\Josias\Desktop\proytecot\python-SysReservaBarberia'
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Además necesita PostgreSQL iniciado, un archivo `.env` con `URL_BASE_DATOS`
(ver `.env.example` del backend) y el esquema migrado:

```powershell
Set-Location 'C:\Users\Josias\Desktop\proytecot\python-SysReservaBarberia'
.\.venv\Scripts\python.exe -m alembic upgrade head
```

El detalle de la base y el seed está en el README del backend.

### 4. Iniciar

Si el backend ya está corriendo, o solo querés ver la interfaz sin datos reales,
alcanza con la Terminal 2. Si el puerto `8000` ya está ocupado probablemente el
backend esté corriendo y no haga falta un segundo.

Terminal 1 — backend:

```powershell
Set-Location 'C:\Users\Josias\Desktop\proytecot\python-SysReservaBarberia'
$env:PYTHONDONTWRITEBYTECODE = '1'
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Terminal 2 — frontend:

```powershell
Set-Location 'C:\Users\Josias\Desktop\Proyecto-Front'
npm.cmd run dev
```

Abrí **http://127.0.0.1:5173** en el navegador.

### 5. Detener

`Ctrl+C` en cada terminal. Si un proceso quedó colgado o en segundo plano, buscá
quién ocupa el puerto y cerralo:

```powershell
Get-NetTCPConnection -LocalPort 5173 -ErrorAction SilentlyContinue |
  Select-Object LocalPort, State, OwningProcess
Stop-Process -Id (Get-NetTCPConnection -LocalPort 5173).OwningProcess
```

### 6. Verificar

Pruebas, tipos y build (no necesitan los servidores levantados):

```powershell
Set-Location 'C:\Users\Josias\Desktop\Proyecto-Front'
npm.cmd test
npm.cmd run typecheck
npm.cmd run build
```

Comprobaciones HTTP de lectura con ambos servidores iniciados:

```powershell
Invoke-RestMethod 'http://127.0.0.1:5173/api/salud'
Invoke-RestMethod 'http://127.0.0.1:5173/api/publico/servicios'
$fecha = [TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTimeOffset]::UtcNow, 'Argentina Standard Time').ToString('yyyy-MM-dd')
Invoke-RestMethod "http://127.0.0.1:5173/api/publico/disponibilidad?fecha=$fecha"
```

Las respuestas deben venir del backend, nunca ser el HTML de Vite. `/api/salud`
debe devolver `{"estado":"ok"}` con `200`; `/api/auth/me` responde `401` JSON sin
sesión. Para servir el build en el puerto 4173:

```powershell
npm.cmd run preview
```

### Comandos frecuentes (Windows)

```powershell
npm.cmd ci --cache .cache/npm    # instalar dependencias
npm.cmd run dev                  # servidor de desarrollo en 5173
npm.cmd test                     # pruebas
npm.cmd run typecheck            # verificar tipos
npm.cmd run build                # compilar a dist/
npm.cmd run preview              # servir dist/ en 4173
```

---

## Notas comunes

- El navegador pide `/api/...`; Vite lo reenvía a `http://127.0.0.1:8000`
  eliminando únicamente `/api`. En `vite.config.ts` el proxy usa
  `API_PROXY_TARGET` o, si falta, `http://127.0.0.1:8000`.
- Sin el backend levantado el frontend igual abre en `http://127.0.0.1:5173`,
  pero las llamadas a `/api/...` fallan con `ECONNREFUSED`.
- Los puertos `5173` y `8000` son fijos (`strictPort: true`): si están ocupados,
  el proceso no arranca en otro puerto, falla. Identificá al proceso que los
  ocupa antes de abrir una instancia nueva.
- Las rutas de los ejemplos (`C:\Users\Josias\...`,
  `/media/ariel/1TB/Proyectos/...`) son las de este equipo; la aplicación
  funciona desde cualquier carpeta mientras `.env.local` apunte al backend.
- El backend necesita PostgreSQL disponible en la conexión configurada, el
  esquema de reservas públicas (`0003_clientes_reserva_publica`) y las rutas
  `/publico/*` y `/auth/me`. El envío de códigos reales requiere SMTP
  correctamente configurado en el backend; que SMTP acepte un mensaje no
  garantiza su recepción.
- Los tests existentes usan `fetch` simulado: no prueban por sí solos login
  real, confirmación por correo ni gestión de turnos contra PostgreSQL. Las
  comprobaciones que modifican datos requieren un entorno de pruebas identificado
  y datos sintéticos; no enviar correos reales sin autorización.

## Resultado de esta separación (7 de diciembre de 2026)

- `npm.cmd ci --cache .cache/npm --no-audit --no-fund`: instalación correcta;
  `package-lock.json` quedó idéntico al origen.
- `npm.cmd test`: **46 tests aprobados en 3 archivos**.
- `npm.cmd run typecheck` y `npm.cmd run build`: correctos.
- Comparación SHA-256: 38 de los 39 archivos importados siguen idénticos al
  origen; la única diferencia es `.gitignore`. No se cambiaron tests ni código.
- Frontend `/`: HTTP 200. A través de Vite, `/api/salud` devuelve 200 y JSON
  `{"estado":"ok"}` de Uvicorn; `/api/auth/me` devuelve 401 JSON sin sesión.
  El OpenAPI del backend en ejecución contiene `/auth/me` y las rutas públicas.
- Tras iniciar el usuario la instancia existente, se verificó PostgreSQL 18.4
  en `127.0.0.1:55432`, base `barberia_prueba_8b948bff`, directorio de datos
  `C:\Users\Josias\Desktop\Pegatuna-CRM\.local\pgdata`. La migración aplicada
  `0003_clientes_reserva_publica` coincide con la última del backend. Estas
  comprobaciones se hicieron con `transaction_read_only=on`, sin migraciones.
- Por Vite, `/api/publico/servicios` devuelve 200 JSON con los 2 servicios reales.
  `/api/publico/disponibilidad?fecha=2026-12-07` devuelve 200 JSON sin franjas
  (lunes); para `2026-12-08` devuelve 200 JSON con 13 horarios disponibles.
  Las respuestas coinciden con la consulta directa de los servicios del backend
  sobre PostgreSQL en modo lectura; no son el HTML de Vite ni datos simulados.
- Las rutas GET públicas actualizan los contadores de abuso de `limite_publico`.
  El usuario autorizó exclusivamente esas escrituras para esta comprobación;
  no son endpoints estrictamente de solo lectura a nivel de base de datos.
- `SMTP_HOST` está definido, pero no se comprobó autenticación SMTP ni envío.
  No se crearon reservas, modificaron datos ni enviaron correos.
- Revisión visual pendiente: el conector de navegador no estaba disponible y
  Computer Use no pudo capturar el estado de Opera. No se comprobaron visualmente
  los temas, el catálogo, la disponibilidad ni la apertura del login.
  Login autenticado, confirmación real y gestión de turnos siguen sin validar.

No se modificó el checkout del backend ni su configuración, y no se ejecutaron
migraciones ni seeds. Los servidores iniciados durante la comprobación usan
los puertos 8000 y 5173; verificá si siguen activos antes de volver a iniciarlos.

## Verificación en Linux (8 de diciembre de 2026)

Entorno: Linux, Node 22.23.4 y npm 10.9.9, con el backend FastAPI ya en
ejecución sobre PostgreSQL en `127.0.0.1:8000`.

- `npm ci --cache .cache/npm --no-audit --no-fund`: 115 paquetes instalados.
- `npm test`: **46 tests aprobados en 3 archivos**.
- `npm run typecheck`: sin errores.
- `npm run build`: correcto; 38 módulos transformados y `dist/` generado
  (unos 294 kB de JS antes de gzip).
- `npm run dev`: Vite 8.3.8 en `http://127.0.0.1:5173`; `GET /` responde 200.
- A través del proxy de Vite: `/api/salud` devuelve 200 con
  `{"estado":"ok"}` y `/api/publico/servicios` devuelve 200 con el JSON del
  backend real.
- No se crearon reservas, no se modificaron datos y no se enviaron correos.

## Publicación y diferencias

`npm run build` (con `npm.cmd` en Windows) genera `dist/`. El proxy de desarrollo
**no se publica** con esos archivos: el alojamiento estático necesita un proxy
equivalente para `/api` o una URL de API con CORS correctamente configurado.
`npm run preview` (con `npm.cmd` en Windows) es una comprobación local en el
puerto 4173 y tiene su propio proxy de Vite.

Respecto del frontend de origen, solo se amplió `.gitignore` y se agregaron
`AGENTS.md`, este `README.md` y `.env.local` (ignorado). Código, recursos, tests,
dependencias, lockfile y configuración Vite/TypeScript se conservan sin cambios.
El repositorio Git es independiente del backend, con su propio remoto
(`github.com/Josias2910/barberia-frontend`); no reutiliza el remoto ni el
historial del proyecto backend.
