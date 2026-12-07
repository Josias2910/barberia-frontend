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

## Requisitos e instalación

Verificado con **Node 24.15.0 y npm 12.0.2** en Windows. Node 24.15.0 satisface
los requisitos declarados por Vite 8.3.8, Vitest 4.1.12 y jsdom 27.4.0.
Las versiones exactas están en `package.json` y `package-lock.json`; no es
necesario actualizarlas para esta separación.

Desde la carpeta del frontend:

```powershell
npm.cmd ci --cache .cache/npm
```

La caché local evita depender de permisos sobre la caché global de npm.
Si no existe `.env.local`, copiá `.env.example` a `.env.local`. Su contenido es:

```dotenv
VITE_API_URL=/api
API_PROXY_TARGET=http://127.0.0.1:8000
```

`.env.local` está ignorado por Git. Nunca pongas secretos del backend ni
credenciales en variables `VITE_*` o archivos versionados.

## Iniciar en dos terminales

Backend local existente, sin modificar su configuración ni ejecutar migraciones
o seeds (solo si el puerto 8000 no está ocupado por una instancia existente):

```powershell
Set-Location 'C:\Users\Josias\Desktop\proytecot\python-SysReservaBarberia'
$env:PYTHONDONTWRITEBYTECODE = '1'
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Frontend, en otra terminal:

```powershell
Set-Location 'C:\Users\Josias\Desktop\Proyecto-Front'
npm.cmd run dev
```

Abrí **http://127.0.0.1:5173**. El navegador pide `/api/...`; Vite lo envía a
`http://127.0.0.1:8000` eliminando únicamente `/api`. Los puertos son fijos:
identificá al proceso que los ocupa antes de abrir otra instancia.
Las rutas de los comandos son ejemplos de este equipo; la aplicación puede
ejecutarse desde otra carpeta con la misma configuración de API.

El backend necesita PostgreSQL disponible en la conexión configurada, el esquema
de reservas públicas (`0003_clientes_reserva_publica`) y las rutas `/publico/*`
y `/auth/me`. El envío de códigos reales requiere SMTP correctamente configurado
en el backend. Que SMTP acepte un mensaje no garantiza su recepción.

## Verificar

```powershell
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

Las respuestas deben provenir del backend, nunca ser el HTML de Vite. Los tests
existentes usan `fetch` simulado: no prueban por sí solos login real, confirmación
por correo ni gestión de turnos contra PostgreSQL. Las comprobaciones que
modifican datos requieren un entorno de pruebas identificado y datos sintéticos;
no enviar correos reales sin autorización.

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

## Publicación y diferencias

`npm.cmd run build` genera `dist/`. El proxy de desarrollo **no se publica** con
esos archivos: el alojamiento estático necesita un proxy equivalente para `/api`
o una URL de API con CORS correctamente configurado. `npm.cmd run preview` es
una comprobación local en el puerto 4173 y tiene su propio proxy de Vite.

Respecto del frontend de origen, solo se amplió `.gitignore` y se agregaron
`AGENTS.md`, este `README.md` y `.env.local` (ignorado). Código, recursos, tests,
dependencias, lockfile y configuración Vite/TypeScript se conservan sin cambios.
El repositorio Git es independiente, sin commits ni remotos configurados.
