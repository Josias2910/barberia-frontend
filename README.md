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

## Requisitos

| Componente | Requisito |
| --- | --- |
| Node.js | 20.19 o superior (lo exige Vite 8.3.8) |
| npm | el que acompaña a Node |
| Backend | FastAPI + PostgreSQL escuchando en `127.0.0.1:8000` |
| Puertos libres | `5173` (frontend) y `8000` (backend), fijos por configuración |

Entornos comprobados:

- **Windows**: Node 24.15.0 y npm 12.0.2.
- **Linux**: Node 22.23.4 y npm 10.9.9 (verificado el 8 de diciembre de 2026).

Las versiones exactas de las dependencias están en `package.json` y
`package-lock.json`; no es necesario actualizarlas para esta separación.

Los comandos son los mismos en ambos sistemas salvo dos detalles: en Windows se
usa `npm.cmd` (para no chocar con el alias de PowerShell) y las rutas de los
ejemplos cambian. En Linux/macOS alcanza con `npm`.

## Instalación (una sola vez)

Instalá desde la carpeta del frontend. La caché local evita depender de permisos
sobre la caché global de npm.

**Windows (PowerShell)**

```powershell
npm.cmd ci --cache .cache/npm
```

**Linux / macOS (bash, zsh)**

```bash
npm ci --cache .cache/npm
```

Si no existe `.env.local`, copiá `.env.example` a `.env.local`.

**Windows (PowerShell)**

```powershell
Copy-Item .env.example .env.local
```

**Linux / macOS**

```bash
cp -n .env.example .env.local
```

Su contenido es:

```dotenv
VITE_API_URL=/api
API_PROXY_TARGET=http://127.0.0.1:8000
```

`.env.local` está ignorado por Git. Nunca pongas secretos del backend ni
credenciales en variables `VITE_*` o archivos versionados.

## Iniciar el proyecto (dos terminales)

Hacen falta dos procesos: el backend en `8000` y Vite en `5173`. Cada uno en su
propia terminal. No ejecutes migraciones ni seeds para levantar el frontend:
usá una base y un backend ya existentes. Si el puerto `8000` ya está ocupado,
probablemente el backend esté corriendo y no haga falta un segundo.

### Windows (PowerShell)

Terminal 1, backend:

```powershell
Set-Location 'C:\Users\Josias\Desktop\proytecot\python-SysReservaBarberia'
$env:PYTHONDONTWRITEBYTECODE = '1'
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Terminal 2, frontend:

```powershell
Set-Location 'C:\Users\Josias\Desktop\Proyecto-Front'
npm.cmd run dev
```

### Linux / macOS (bash, zsh)

Terminal 1, backend:

```bash
cd /media/ariel/1TB/Proyectos/python-SysReservaBarberia25deJunio
PYTHONDONTWRITEBYTECODE=1 ./.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Terminal 2, frontend:

```bash
cd /media/ariel/1TB/Proyectos/react-sysBarberia25deJunio/barberia-frontend
npm run dev
```

Abrí **http://127.0.0.1:5173**. El navegador pide `/api/...`; Vite lo envía a
`http://127.0.0.1:8000` eliminando únicamente `/api`. Los puertos son fijos
(`strictPort: true`): si `5173` u `8000` están ocupados, el proceso no arranca
en otro puerto, falla. Identificá al proceso que los ocupa antes de abrir una
instancia nueva. Las rutas de los ejemplos son las de este equipo; la aplicación
funciona desde cualquier carpeta mientras `.env.local` apunte al backend.

El backend necesita PostgreSQL disponible en la conexión configurada, el esquema
de reservas públicas (`0003_clientes_reserva_publica`) y las rutas `/publico/*`
y `/auth/me`. El envío de códigos reales requiere SMTP correctamente configurado
en el backend. Que SMTP acepte un mensaje no garantiza su recepción.

### Detener

`Ctrl+C` en cada terminal. Si un proceso quedó colgado o en segundo plano, cerrá
el que ocupa el puerto:

**Windows (PowerShell)**

```powershell
Get-NetTCPConnection -LocalPort 5173 -ErrorAction SilentlyContinue |
  Select-Object LocalPort, State, OwningProcess
Stop-Process -Id (Get-NetTCPConnection -LocalPort 5173).OwningProcess
```

**Linux / macOS**

```bash
ss -ltnp | grep -E ':(5173|8000)\b'
kill <PID>
```

## Comandos disponibles

| Objetivo | Windows (PowerShell) | Linux / macOS |
| --- | --- | --- |
| Instalar dependencias | `npm.cmd ci --cache .cache/npm` | `npm ci --cache .cache/npm` |
| Servidor de desarrollo | `npm.cmd run dev` | `npm run dev` |
| Pruebas | `npm.cmd test` | `npm test` |
| Verificar tipos | `npm.cmd run typecheck` | `npm run typecheck` |
| Compilar a `dist/` | `npm.cmd run build` | `npm run build` |
| Servir el build (4173) | `npm.cmd run preview` | `npm run preview` |

## Verificar

Con el proyecto instalado. Las pruebas no necesitan los servidores levantados.

**Windows (PowerShell)**

```powershell
npm.cmd test
npm.cmd run typecheck
npm.cmd run build
```

**Linux / macOS**

```bash
npm test
npm run typecheck
npm run build
```

Comprobaciones HTTP de lectura con ambos servidores iniciados. Las respuestas
deben provenir del backend, nunca ser el HTML de Vite.

**Windows (PowerShell)**

```powershell
Invoke-RestMethod 'http://127.0.0.1:5173/api/salud'
Invoke-RestMethod 'http://127.0.0.1:5173/api/publico/servicios'
$fecha = [TimeZoneInfo]::ConvertTimeBySystemTimeZoneId([DateTimeOffset]::UtcNow, 'Argentina Standard Time').ToString('yyyy-MM-dd')
Invoke-RestMethod "http://127.0.0.1:5173/api/publico/disponibilidad?fecha=$fecha"
```

**Linux / macOS**

```bash
curl -s http://127.0.0.1:5173/api/salud
curl -s http://127.0.0.1:5173/api/publico/servicios
fecha=$(TZ=America/Argentina/Cordoba date +%F)
curl -s "http://127.0.0.1:5173/api/publico/disponibilidad?fecha=$fecha"
```

Para ver solo el código de estado:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:5173/api/salud
```

`/api/salud` debe devolver `{"estado":"ok"}` con `200`. `/api/auth/me` responde
`401` JSON sin sesión.

Los tests existentes usan `fetch` simulado: no prueban por sí solos login real,
confirmación por correo ni gestión de turnos contra PostgreSQL. Las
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

`npm run build` (`npm.cmd run build` en Windows) genera `dist/`. El proxy de
desarrollo **no se publica** con esos archivos: el alojamiento estático necesita
un proxy equivalente para `/api` o una URL de API con CORS correctamente
configurado. `npm run preview` (`npm.cmd run preview` en Windows) es una
comprobación local en el puerto 4173 y tiene su propio proxy de Vite.

Respecto del frontend de origen, solo se amplió `.gitignore` y se agregaron
`AGENTS.md`, este `README.md` y `.env.local` (ignorado). Código, recursos, tests,
dependencias, lockfile y configuración Vite/TypeScript se conservan sin cambios.
El repositorio Git es independiente del backend, con su propio remoto
(`github.com/Josias2910/barberia-frontend`); no reutiliza el remoto ni el
historial del proyecto backend.
