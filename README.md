# CEF Actividades — Gimnasio Kuda

Sistema de gestión para el gimnasio: actividades, clases, reservas, lista de
espera, mensualidades, vales, pagos con Mercado Pago, asistencia con QR y
reportes. Hay tres roles: **dueño**, **recepcionista** y **cliente**.

| Carpeta | Qué es | Tecnologías |
|---|---|---|
| [`back/`](back/) | API REST | Node.js, Express, Sequelize, PostgreSQL |
| [`front/`](front/) | Aplicación web | Angular 19 |

## Requisitos

- Node.js 20 o 22
- PostgreSQL (local o con Docker, ver abajo)

## Puesta en marcha

### 1. Base de datos

**Opción A — PostgreSQL local:** creá una base llamada `gimnasio_kuda`.

```bash
createdb gimnasio_kuda
```

**Opción B — Docker:** desde `back/` levantá el contenedor (usuario `postgres`,
clave `tu_clave`, base `gimnasio_kuda` ya creada).

```bash
cd back
docker compose up -d
```

### 2. Variables de entorno

Copiá el molde del back y completalo:

```bash
cp back/.env.example back/.env
```

| Variable | Qué poner |
|---|---|
| `DB_USER`, `DB_PASSWORD` | Tu usuario de Postgres (con Docker: `postgres` / `tu_clave`) |
| `DB_HOST`, `DB_NAME` | `localhost` y `gimnasio_kuda` |
| `JWT_SECRET` | Cualquier texto largo y aleatorio, por ejemplo `openssl rand -hex 32` |
| `MP_ACCESS_TOKEN` | Access token de la cuenta **vendedora** de prueba de Mercado Pago |
| `SENDGRID_API_KEY`, `EMAIL_FROM` | API key de SendGrid y el remitente verificado |

El resto de las variables ya viene con valores que sirven para desarrollo.

Los `.env` no se suben al repo. Las credenciales del usuario comprador de
prueba de Mercado Pago van en `front/.env` (`MP_TEST_USER` y
`MP_TEST_PASSWORD`): pedíselas al equipo.

### 3. Dependencias

```bash
cd back && npm install
cd ../front && npm install
```

### 4. Tablas y datos de prueba

El back crea las tablas al arrancar, así que primero levantalo una vez:

```bash
cd back
npm run dev
```

Con el back corriendo, en otra terminal cargá los datos de prueba:

```bash
cd back
npx sequelize-cli db:seed:all
```

> ⚠️ El seeder **vacía toda la base** antes de cargar los datos. Sirve también
> para volver al estado inicial después de probar.

### 5. Levantar todo

En dos terminales:

```bash
cd back && npm run dev     # API en http://localhost:3001
cd front && npm start      # App en http://localhost:4200
```

Entrá a **http://localhost:4200**. El front redirige `/api` al back, así que
no hace falta configurar nada más.

## Usuarios de prueba

Todos tienen la contraseña **`12345678`**.

| Rol | Email |
|---|---|
| Dueño | `dueno@yopmail.com` |
| Recepcionista | `recepcion@yopmail.com` |
| Clientes | `cliente1@yopmail.com` … `cliente5@yopmail.com` |

## Qué necesita claves externas

Sin estas claves, la app funciona, salvo lo siguiente:

- **Pagos:** sin `MP_ACCESS_TOKEN`, el botón de pagar devuelve error. Para
  probar un pago, abrí la app en una ventana de incógnito e iniciá sesión en
  Mercado Pago con el usuario comprador de prueba.
- **Emails:** sin SendGrid no funcionan el registro de usuarios nuevos (que
  manda un mail de confirmación) ni la recuperación de contraseña. El login con
  los usuarios de prueba no los necesita.

## Documentación

En [`back/docs/`](back/docs/) están el SRS, las historias de usuario, el plan
de sprint, el guion de la demo y la guía para probar la API.
