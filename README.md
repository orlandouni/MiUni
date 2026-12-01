# MiUni

**Tu campus, a la mano.** MiUni es una aplicación web para estudiantes de la
Universidad de Sonora (campus Hermosillo): encuentra cualquier lugar del campus,
traza la ruta a pie hasta él y pregúntale a ChatMuni, un asistente que conoce el
reglamento, los trámites y tu propio horario.

**Demo:** https://34-208-39-63.sslip.io

![Inicio de MiUni](docs/capturas/inicio.png)

## Funciones

- **Mapa del campus** con 182 lugares (edificios, laboratorios, bibliotecas,
  comida, baños, estacionamientos) tomados de OpenStreetMap, filtro "Abierto ahora"
  y ficha de cada lugar con horario y menú.
- **Rutas a pie** desde tu ubicación GPS hasta el destino, calculadas con pgRouting
  sobre los caminos reales del campus.
- **ChatMuni**, asistente con RAG (servicio Python `rag-miuni`) que responde con los
  documentos de la universidad y con tu perfil académico: horario, kárdex y créditos.
- **Mi horario y kárdex** cargados desde los PDF del portal de alumnos de la UNISON,
  con enlace a las reseñas de cada profesor en BuhoRater.
- **Comunidad:** favoritos, reseñas y reportes de lugares.
- **Negocios del campus:** cualquier estudiante puede solicitar registrar un negocio;
  el administrador lo aprueba y el dueño edita su información.
- **Panel de administración:** usuarios, lugares, categorías, negocios, reseñas y reportes.
- Registro con correo `@unison.mx` y verificación por correo.

| Mapa y rutas | ChatMuni |
| --- | --- |
| ![Mapa del campus](docs/capturas/mapa.png) | ![ChatMuni](docs/capturas/chatmuni.png) |

## Manual y versiones

- [Manual de usuario](docs/manual/manual-usuario.md)
- [Historial de versiones](CHANGELOG.md). Versión actual: **v1.1**.

## Tecnologías

- **Frontend:** React + Vite, Leaflet.
- **Backend:** ASP.NET Core (.NET 10), Entity Framework Core, ASP.NET Identity con JWT.
- **Base de datos:** PostgreSQL 16 con PostGIS, pgRouting y pgvector.
- **Asistente:** servicio Python [MiUni-RAG](https://github.com/angluisb/MiUni-RAG) (FastAPI, embeddings BGE-M3 y Gemini).
- **Producción:** Docker Compose en AWS EC2 con Caddy (HTTPS).

## Equipo

orlandouni, angluisb, DiegoFrsL y Arturo Córdova.

---

# Guía para desarrollo

Backend .NET y frontend React. El chat consume el servicio Python `rag-miuni`.

## Requisitos

- [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) abierto, con WSL 2 y contenedores Linux.
- .NET SDK 10 y `dotnet-ef` 10.0.12.
- Node compatible con Vite (22.12 o superior).

Si falta WSL, ejecutar `wsl --install` como administrador y reiniciar. Si usas un
PostgreSQL externo con las extensiones del proyecto, no necesitas Docker local.

## Base de datos

Desde la raíz del repo, en PowerShell:

```powershell
powershell -NoProfile -File .\scripts\dev.ps1 -Action init
docker compose config --quiet
docker compose up -d --build --wait db
```

`init` se ejecuta solo la primera vez: crea `.env` con claves aleatorias. Si ya tienes
`.env`, conservarlo y usar `-Action check`. No subirlo a Git; `.env.example` es la plantilla.
Con un volumen existente, conservar su contraseña: editar `.env` no la cambia en PostgreSQL.

Aplicar las migraciones:

```powershell
# Solo si no tienes EF CLI instalado:
dotnet tool install --global dotnet-ef --version 10.0.12

powershell -NoProfile -File .\scripts\dev.ps1 -Action migrate
```

Si ya tienes EF CLI de otra versión, actualizarlo con `dotnet tool update --global dotnet-ef --version 10.0.12`.
La base queda en `127.0.0.1:5433` por defecto, con PostgreSQL 16, pgvector, PostGIS y pgRouting.
Las migraciones crean las tablas e índices RAG; los documentos y embeddings se cargan aparte desde `rag-miuni`.

### Lugares del mapa

La migración `LugaresCampus` carga los lugares del campus (edificios, laboratorios,
bibliotecas, comida, estacionamientos, etc.), así que llegan con el mismo `migrate` de arriba.
No borra ni duplica nada: si ya tenías lugares con el mismo nombre, los deja como están.
Para agregar o corregir lugares, ver `scripts/mapa/README.md` (no editar la migración a mano).

## Backend y frontend

Configurar en `.env` la conexión PostgreSQL, `JWT_KEY` y
`RAG_BASE_URL=http://127.0.0.1:8000/api/v1/`.

```powershell
powershell -NoProfile -File .\scripts\dev.ps1 -Action api
```

El launcher carga `.env` y arranca el backend en `http://localhost:5124`.
En otra terminal:

```powershell
cd MiUni.Web
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
npm ci
npm run dev
```

Dejar `VITE_API_URL=` vacío para usar el proxy del frontend. Para probar el chat,
iniciar también `rag-miuni` con su configuración e índice. Compose levanta únicamente
PostgreSQL; Python, backend y frontend se ejecutan por separado.

## Producción

Guía para publicar MiUni en un servidor EC2 de AWS con HTTPS: [docs/despliegue-aws.md](docs/despliegue-aws.md).

## Uso diario

```powershell
docker compose up -d --wait db
docker compose ps
docker compose logs --tail 40 db
docker compose stop db
```

Los datos persisten en el volumen. `docker compose down -v` lo elimina.

## Reportes y administración — RF-05d / RF-13

Implementados CRUD de reportes, listado administrativo con datos relacionados y
contadores, y creación/edición/baja de lugares y categorías restringidas a
Administrador. [Contratos, permisos y ejemplos](docs/administracion-api.md).
Peticiones listas para probar: `MiUni.Api/Administracion.http`.

## Login y permisos por roles

### Administrador compartido para desarrollo

El launcher `-Action api` usa el ambiente Docker y no crea la cuenta de prueba.
Para activarla en Development conservando la conexión y JWT de tu `.env`, ejecutar
desde la raíz del repo:

```powershell
& .\scripts\dev.ps1 -Action check
$env:ASPNETCORE_ENVIRONMENT = 'Development'
$env:DOTNET_ENVIRONMENT = 'Development'
cd MiUni.Api
dotnet ef database update
dotnet run --no-launch-profile --urls http://localhost:5124
```

Los comandos `dotnet` de esta sección usan esa misma terminal y configuración.

Al arrancar en **Development**, el seed crea automáticamente esta cuenta local:

- Correo: `admin.dev@miuni.mx`
- Contraseña de prueba: `MiUni.Dev2026!`
- Roles: `Estudiante` y `Administrador`

Todos usan las mismas credenciales de prueba en sus propias bases. El seed usa
Identity para generar el hash de contraseña y una transacción para crear cuenta
y permisos. Es repetible: no duplica cuentas ni restablece la contraseña o el
perfil en cada arranque. Las instancias concurrentes se coordinan con un bloqueo
transaccional PostgreSQL. No promueve otras cuentas si el correo ya está ocupado.

Los valores están versionados en `appsettings.json`, sección `DevelopmentAdmin`.
Para desactivarlo, establecer `DevelopmentAdmin__Enabled=false`. Puede configurarse
otro correo/contraseña **antes de la primera creación** usando variables de entorno
`DevelopmentAdmin__Email` y `DevelopmentAdmin__Password`. Si la cuenta ya existe,
cambiar estos valores no la modifica.

El seed nunca se ejecuta fuera de Development, aunque Enabled sea true. Estas
credenciales públicas son sólo de desarrollo; no reutilizar esa base como producción.
Para asignar administradores reales se conserva el comando local `--asignar-admin`.

Un solo login para todos. Los roles se almacenan en las tablas de ASP.NET Identity
(`AspNetRoles` y `AspNetUserRoles`), se incluyen en el JWT y se devuelven en
`roles` tanto en `/api/Auth/login` como en `/api/Auth/me`.

- `Estudiante`: usuario normal; consulta el campus y envía solicitudes de negocio.
- `Propietario`: también puede editar nombre y descripción de sus negocios aprobados.
- `Administrador`: revisa solicitudes y puede editar los negocios aprobados.

Los permisos son acumulables. El registro público asigna únicamente `Estudiante`;
no acepta roles ni identificadores de propietario enviados por el cliente. Se
conserva la restricción existente de correo `@unison.mx` (también para quien
solicite un negocio). La columna antigua `AspNetUsers.Rol` queda como dato legado;
los permisos se consultan exclusivamente en Identity. La migración conserva los
administradores legados y asigna el rol base a las cuentas existentes.

Aplicar la migración desde `MiUni.Api` antes de iniciar la versión nueva:

```powershell
dotnet ef database update
```

Para asignar el primer administrador, registrar primero su cuenta y ejecutar
localmente con el correo real (no hay endpoint público ni contraseña por defecto):

```powershell
dotnet run -- --asignar-admin "correo@unison.mx"
```

El comando termina después de asignar el permiso. Iniciar luego con `dotnet run`.
El login dirige al usuario al mapa, al propietario a `/negocios` y al administrador
a `/admin`. Desde el mapa, cualquier cuenta autenticada puede entrar a
**Mis negocios / Registrar negocio**. Las rutas protegidas consultan `/api/Auth/me`.

Flujo de negocios:

1. `POST /api/Negocio/solicitudes`: nombre, descripción, categoría y coordenadas;
   queda pendiente y oculto del mapa. El propietario se toma de la sesión.
2. `GET /api/Negocio/mios`: solicitudes y negocios propios.
3. `GET /api/Negocio/solicitudes`: pendientes, sólo administradores.
4. `POST /api/Negocio/solicitudes/{id}/aprobar` o `/rechazar`: sólo administradores.
   Aprobar publica el lugar y asigna `Propietario` en una misma transacción.
5. `PUT /api/Negocio/{id}`: edita nombre y descripción; exige rol y propiedad,
   excepto que un administrador puede editar cualquier negocio aprobado.

Cada petición autenticada vuelve a consultar los roles en la base; una aprobación
o revocación surte efecto incluso con un token anterior. Recargar la pantalla
actualiza las opciones visibles. El backend devuelve 401 sin sesión y 403 sin
permiso. Ocultar botones en el frontend no es la barrera de autorización.

El panel de administración (`/admin`) incluye resumen, usuarios, lugares, categorías,
negocios (solicitudes y aprobaciones), reseñas y reportes.

Pruebas HTTP de permisos: definir `MIUNI_AUTH_TEST_URL` con la URL de una API
actualizada y `MIUNI_ROUTING_TEST_CONNECTION` con su misma base migrada, y ejecutar
`dotnet test MiUni.Api.Tests/MiUni.Api.Tests.csproj`. Crean tres cuentas, una categoría
y negocios desechables, prueban autorización real y eliminan esos datos al terminar.
Las pruebas HTTP se omiten explícitamente si no se configuran ambas variables.
Frontend: `node --test src/services/*.test.js`, `npm run build` y `npm run lint`
desde `MiUni.Web`.

## Verificación de correo

Al registrarse, toda cuenta (estudiante con `@unison.mx` o propietario con cualquier
correo) recibe un enlace para verificar su correo. Hasta abrirlo, el login responde
403 con `codigo: "CORREO_NO_VERIFICADO"` y la pantalla ofrece reenviar el enlace.
El enlace vence en 24 horas y lleva a `/verificar-correo` en el frontend.

Endpoints: `POST /api/Auth/verificar-correo` (`{usuarioId, token}`) y
`POST /api/Auth/reenviar-verificacion` (`{email}`; responde siempre igual y admite
un reenvío por minuto). Las cuentas creadas antes de esta función se marcaron como
verificadas con la migración `VerificarCuentasExistentes`.

**Desarrollo sin SMTP:** si `Correo:Host` está vacío, la API escribe el correo con el
enlace en su consola en lugar de enviarlo. Fuera de Development es obligatorio
configurar SMTP.

**Configurar SMTP** (por ejemplo, Gmail con una contraseña de aplicación) con
user-secrets, sin guardar contraseñas en el repositorio:

```powershell
cd MiUni.Api
dotnet user-secrets set "Correo:Host" "smtp.gmail.com"
dotnet user-secrets set "Correo:Port" "587"
dotnet user-secrets set "Correo:Usuario" "tu-cuenta@gmail.com"
dotnet user-secrets set "Correo:Contrasena" "contraseña-de-aplicacion"
dotnet user-secrets set "Correo:Remitente" "tu-cuenta@gmail.com"
```

`App:FrontendUrl` define el dominio de los enlaces (por defecto `http://localhost:5173`).

## RF-03: ruta más corta

`POST /api/Ruta` recibe coordenadas WGS84:

```json
{
  "a": { "latitud": 29.0838, "longitud": -110.9610 },
  "b": { "latitud": 29.0845, "longitud": -110.9590 },
  "radioConexionMetros": 100
}
```

Requiere PostgreSQL con las extensiones `postgis` y `pgrouting`, y caminos cargados
en `public.camino` (tabla creada por la migración inicial). El usuario de conexión
necesita SELECT sobre esa tabla y permiso TEMP sobre la base de datos.

### Cargar los caminos desde OpenStreetMap

Los caminos ya no se dibujan a mano: se importan de OpenStreetMap (andadores,
banquetas, escaleras y calles del campus y sus alrededores). Después de `migrate`:

```powershell
powershell -NoProfile -File .\scripts\dev.ps1 -Action caminos
# Otra zona: -Area 'sur,oeste,norte,este', por ejemplo -Area '29.07,-110.98,29.09,-110.95'
```

Necesita salida a internet hacia `overpass-api.de`. Detalles, filtros y cómo
corregir huecos del mapa: [docs/caminos-osm.md](docs/caminos-osm.md).

### Cálculo

La API proyecta cada punto sobre el tramo transitable más cercano, hasta 100 metros
por defecto (radio permitido: 1–1000 m), y parte ese tramo ahí, así la ruta empieza
a media calle y no en la esquina más próxima. Construye una instantánea temporal del
grafo y ejecuta `pgr_dijkstra` sin dirección, con longitud geodésica en metros como
costo. Los caminos se consideran bidireccionales. Sólo conecta extremos con las
mismas coordenadas: los caminos deben estar divididos en cada intersección real
(el importador de OSM ya lo hace). La construcción por solicitud es apropiada para
una red de campus; una red grande requeriría topología persistida e índices específicos.

La respuesta 200 incluye `distanciaMetros`, `geometria` GeoJSON (coordenadas
`[longitud, latitud]`), `origenConectado`, `destinoConectado` y las distancias
de conexión A/B. La distancia de ruta sólo incluye caminos, sin sumar la
separación entre los puntos solicitados y la red; esos accesos no son rutas
peatonales verificadas. Si ambos puntos conectan al mismo lugar de la red, devuelve distancia
cero y geometría `Point`; en los demás casos devuelve `LineString` orientado de A a B.

- 400: puntos ausentes, coordenadas fuera de rango o radio inválido.
- 404: red vacía, punto fuera del radio o puntos sin conexión transitable.

Ejemplo ejecutable: `MiUni.Api/Ruta.http` (ajustar puerto y coordenadas).

Pruebas: `dotnet test MiUni.Api.Tests/MiUni.Api.Tests.csproj`. Para ejecutar también
las pruebas SQL reales, definir `MIUNI_ROUTING_TEST_CONNECTION` con una cadena
Npgsql de una base con PostGIS/pgRouting; sólo crean tablas temporales y no modifican
los caminos existentes. Sin esa variable, esas pruebas se omiten explícitamente.
