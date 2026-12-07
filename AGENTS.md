# AGENTS.md — Frontend de GK Barbería

## Alcance

Este repositorio contiene exclusivamente el frontend de reservas y gestión de
GK Barbería, extraído del directorio `frontend/` del backend. Conservá el código,
la organización y el diseño existentes. El backend FastAPI/PostgreSQL es un
proyecto independiente: no lo modifiques desde esta tarea.

## Herramientas y estructura reales

- React y React DOM 19.3.1, TypeScript 7.0.2 y Vite 8.3.8 con
  `@vitejs/plugin-react` 6.3.0. CSS normal y `fetch`, sin otro framework.
- Vitest 4.1.12, jsdom 27.4.0, Testing Library React 16.3.3 y user-event 14.6.9.
- Usá las versiones de `package.json` y `package-lock.json`. Entorno comprobado:
  Node 24.15.0 y npm 12.0.2. Instalá con `npm.cmd ci --cache .cache/npm`.
- `src/main.tsx`: entrada de React e importación de estilos.
- `src/App.tsx`: navegación mediante estado, sesión en memoria, identidad,
  permisos y selección de tema. No hay un router externo.
- `src/api/http.ts`: cliente HTTP común (`peticion` y `listarTodo`).
  `autenticacion.ts`, `turnos.ts` y `administracion.ts` agrupan las llamadas y
  validan las respuestas correspondientes. Usá ese cliente para las llamadas.
- `src/componentes/`: reserva y confirmación, login, cabecera y selectores,
  agenda, clientes, turnos presenciales y pantallas de administración.
  Conservá también los componentes privados anteriores, incluido `Registro`.
- `src/types.ts`: contratos de datos, acceso, pantallas y temas.
  `src/error.ts`: interpretación de errores HTTP y cancelaciones.
- `src/estilos.css`: presentación y adaptación móvil;
  `src/temas.css`: variables de los temas Crema, Blanco y Negro.
- `src/fuentes/AlfaSlabOne-Regular.ttf` y `public/AlfaSlabOne-OFL.txt`: fuente
  local y licencia. Conservá los recursos binarios sin reconstruirlos como texto.
- Pruebas existentes: `src/App.test.tsx`, `src/api/http.test.ts` y
  `src/componentes/ReservarTurno.test.tsx`. Preparación en `src/test-setup.ts`;
  configuración de Vitest y del proxy en `vite.config.ts`.

## Conexión y seguridad

La configuración local es `VITE_API_URL=/api` y
`API_PROXY_TARGET=http://127.0.0.1:8000`, documentada en `.env.example`.
Los ajustes privados van en `.env.local`, ignorado por Git.
Vite escucha en `127.0.0.1:5173` con puerto fijo. El navegador pide `/api/...`
y el proxy elimina únicamente ese prefijo: el backend recibe `/publico/...`,
`/auth/...`, `/admin/...`, etc. `preview` usa el puerto 4173 y el mismo proxy.
No agregues CORS abierto ni rutas dependientes de la carpeta del backend.
Un despliegue estático de `dist/` necesita su propio proxy o una URL de API con
CORS correctamente configurado; la configuración de Vite no se publica con él.

Nunca incluyas secretos JWT, SMTP, PostgreSQL ni credenciales en variables
`VITE_*`, código del navegador o archivos versionados. `API_PROXY_TARGET` es
configuración del servidor de Vite, no un lugar para credenciales.
Conservá `Authorization: Bearer` para operaciones autenticadas y
`X-Reserva-Token` para la reserva pública. La sesión y la referencia de reserva
permanecen en memoria; no las guardes en URL, localStorage ni sessionStorage.
Solo la preferencia de tema (`gk-tema`) se persiste en localStorage.

## Comportamiento que debe conservarse

- Reserva pública sin cuenta: servicio, fecha y horario reales; después nombre,
  celular y correo obligatorios. Confirmación por código, reenvío y recuperación
  explícita de una solicitud cuyo resultado sea incierto.
- Acceso separado del personal mediante login y consulta de `/auth/me`.
  Agenda, clientes, turnos presenciales, servicios y administración respetan los
  permisos efectivos y la condición de dueño devueltos por el backend.
- No restaures el registro obligatorio por descripciones antiguas del backend.
  Los contratos actuales y su documentación de reservas públicas son la fuente
  de verdad. No inventes horarios, precios, estados, permisos ni respuestas.
- No reintentes automáticamente escrituras. Ante una respuesta perdida,
  conservá la referencia y permití consultar el estado; el reintento de la misma
  solicitud pública requiere una acción explícita.
- Preservá cargas, operaciones pendientes, sesión vencida, cancelación de
  consultas antiguas y distinción de errores, incluidos 401, 403, 409, 422 y 429.
- Conservá los tres temas, el diseño móvil, etiquetas de formularios, foco,
  navegación por teclado, enlace para saltar al contenido y mensajes accesibles.
  No agregues fotografías de servicios ni otras funcionalidades fuera del pedido.

## Trabajo y verificación

Desde la raíz, en PowerShell:

```powershell
npm.cmd ci --cache .cache/npm
npm.cmd run dev
npm.cmd test
npm.cmd run typecheck
npm.cmd run build
```

Ejecutá las pruebas existentes sin cambiar sus expectativas para ocultar fallos.
Consultá antes de crear nuevos tests o cambiar reglas de negocio. No reorganices
la arquitectura ni agregues dependencias sin autorización.
Vitest usa `fetch` simulado: sus resultados no demuestran login, correo o gestión
de turnos reales. Comprobá por separado HTTP a través de Vite y la interfaz.
Las pruebas que crean, cancelan o modifican datos solo se permiten en un entorno
de pruebas identificado y con datos sintéticos; si falta esa identificación,
consultá antes de escribir. No uses correos reales ni envíes mensajes sin permiso.

Identificá los procesos que ocupan los puertos antes de reutilizarlos. No cierres
procesos ajenos ni abras instancias duplicadas. No cambies archivos del backend,
su `.env`, base, migraciones o seeds para resolver problemas de esta separación.
Informá el requisito exacto si la integración está bloqueada.
No hagas commit, push, merge ni despliegue sin pedido expreso. No agregues un
remoto inventado ni reutilices el remoto del backend para publicar este frontend.
