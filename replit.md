# Lemon Talent OS — contexto para el agente

Sistema interno de Lemon Talent, consultora de recruiting en Argentina. Reemplaza las planillas de búsquedas, weekly, facturación, clientes, economics y objetivos. Lo usan los socios (Pau, Matías) y las recruiters (Maga, Sabrina, Paula, Agustina).

**Idioma:** toda la interfaz y los mensajes van en español rioplatense ("vos", "cargá", "guardá").

## Ejecución en Replit

- Workflow: `Start application`, comando `npm run start`, puerto `5000`.
- PostgreSQL usa `DATABASE_URL`, administrada por Replit. Las tablas se preparan con `npm run db:push`.
- Para esta puesta en marcha no ejecutar `npm run setup` ni `npm run db:seed`: los datos importados no se cargan.
- El usuario cargará `ADMIN_PASSWORD` por su cuenta. Con `ADMIN_EMAIL`, `ADMIN_NOMBRE` y `ADMIN_PASSWORD` en Secrets, reiniciar el workflow para crear el primer admin si no hay usuarios.
- No se modificó código de la aplicación para esta puesta en marcha.

## Arquitectura

- `server/index.js`: Express. Login con sesión (tabla `session` en Postgres) y API REST.
- `server/db.js`: conexión a PostgreSQL con Drizzle (`DATABASE_URL`). `clean()` filtra columnas y convierte `""` en `null` para fechas y números.
- `shared/schema.js`: **fuente de verdad del modelo de datos**. Tras cambiarlo, correr `npm run db:push`.
- `public/index.html` + `public/app.js`: frontend en JavaScript sin framework ni build. `render()` dibuja la vista activa a partir del estado `S`, y cada vista es una función `vNombre()`.
  - Los formularios abren en un panel lateral (`openDrawer`).
  - Las escrituras pasan por `write("coleccion/id", data, "set"|"update"|"delete")`.
  - Los datos se refrescan cada 20 segundos y después de cada escritura.
- `scripts/seed.js`: carga inicial desde `data/*.json` (migración de las planillas). No pisa datos existentes.

## Roles y permisos (no romper)

Dos roles (constante `RANK` en `server/index.js`): `recruiter` < `admin`. En oct-2026 se unificaron Socio y Administradora en `admin` con acceso total (Pau, Matías y Maga); al arrancar, el servidor pasa cualquier usuario `socio` a `admin`.

- `admin`: ve y edita todo (finanzas, gastos, resultados, usuarios y roles, papelera y respaldo, borrar registros).
- `recruiter`: ve y edita `busquedas`, `candidatos`, `postulaciones` y `feedback`. **No puede leer** `facturas`, `busquedasFin`, `clientes`, `leads`, `meses` ni `config/objetivos`.
- Los permisos se aplican **en el servidor** (objeto `R` en `server/index.js`: `min` = rol mínimo para leer/escribir, `write` = rol mínimo para escribir si es más alto). Ocultar algo en el frontend no alcanza. Toda colección nueva con plata o datos comerciales lleva `min: "admin"`.
- En el frontend: `isAdmin` = `canFin` = admin (`isAdm` quedó siempre en false).
- Borrar búsquedas, candidatos y pedidos de mejora es solo para admins.

## Modelo de datos

| Tabla | Para qué sirve |
|---|---|
| `busquedas` | Cada proceso: puesto, cliente, recruiter, estado (Activa / En pausa / Cerrada / Cancelada), fechas, candidato final, garantía, `bitacora` (actualizaciones semanales) y `minutas` (links de Granola). |
| `busquedas_fin` | Sueldo, fee y comisión de cada búsqueda. Solo admins. |
| `candidatos` | Base de talento reutilizable. `tags` y `minutas` en jsonb. |
| `postulaciones` | Candidato × búsqueda. Etapas: Sourcing → Contactado → Entrevista LT → Presentado → Entrevista cliente → Oferta → Contratado / Descartado. `etapas` (jsonb) es el historial de cambios de etapa y lo arma **solo el servidor** (`conEtapas` en `server/seguimiento.js`). Al descartar se pide `motivo` (lista fija) y `motivoDetalle`. |
| `links_cliente` | Link privado de solo lectura por búsqueda (`/c/<token>`), con textos revisados para el cliente. |
| `facturas` | Monto, moneda (ARS/USD), emisor (MATI / PAU / Invoice), tipo (Inicio y avance / Cierre / 50% anticipo / Cancelación), cobrada, comisión de la recruiter y si ya se pagó. `historico=true` son montos pre-dic-2024 tomados de la planilla. |
| `clientes`, `leads` | CRM. Cuando un lead pasa a "Ganado", el frontend crea el cliente. |
| `meses` | P&L. `historico=true` (ene-2023 a sep-2026) trae ingresos fijos de la planilla Economics. Desde oct-2026 los ingresos salen de `facturas` por fecha de emisión y las comisiones se suman solas como gasto. Acá solo se cargan el TC y los gastos fijos. |
| `gastos`, `gastos_recurrentes` | Gastos del negocio desde el primer mes que no viene de la planilla. Los recurrentes se cargan solos cada mes (fila `gr-<recurrente>-<mes>`, editable o "no corresponde este mes"); cada gasto tiene categoría, moneda y estado de pago. Ver `server/gastos.js`. Las líneas que antes se cargaban en `meses.gastos` se migraron solas a esta tabla. Un mes de planilla sin gastos (sep-26) se carga acá. Los conceptos de la planilla se categorizan con `catGasto` (solo para mostrar). "Sugerir desde la planilla" (socios) propone como recurrentes los gastos que se repiten en los últimos 4 meses de la planilla. |
| `config` | `equipo` (recruiters, capacidad, % comisión, ICPs) y `objetivos` (facturación mensual, ticket, time to fill, etc.). |
| `feedback` | Pedidos de mejora del equipo, con estado y respuesta. |

## Seguimiento de búsquedas (`server/seguimiento.js`)

- **Ficha de búsqueda** (`#busqueda/<id>`, `vFicha`): KPIs, funnel, estado y bitácora, pipeline, tiempo por etapa y descartes por motivo. "Editar" abre el panel lateral de siempre.
- **Funnel real**: cuenta cuántos candidatos *llegaron* a cada etapa según su historial (`alcance`), incluidos los descartados hasta donde llegaron.
- **Semáforo** (`salud`): en riesgo si no hay movimiento hace más de 7 días, no hay terna a los 21 días o no quedan candidatos vivos; atención si no hay movimiento hace más de 4 días o quedan menos de 3 vivos. Las reglas de cantidad de candidatos esperan 7 días desde el inicio. Las tarjetas de Búsquedas muestran semáforo, funnel chico, vivos y presentados, y se ordenan por riesgo (por defecto), días abierta, último movimiento, cliente o más recientes. La vista Tabla queda para el historial.
- **Link para el cliente**: `GET/POST/DELETE /api/links/:busquedaId` (cualquier usuario logueado; `alcance` = `busqueda` o `cliente`) y la página pública `/c/:token`, sin login. Un link de cliente (`links_cliente.cliente`, sin `busqueda_id`) muestra todas sus búsquedas abiertas. Muestra estado, funnel, candidatos presentados en tarjetas con el `comentarioCliente` de cada postulación (opción de ocultar descartados) y los textos del link. Nunca montos, notas internas, contactos ni semáforo.
- **Opinión del cliente**: en cada candidato el cliente elige "Me interesa" o "No avanzar" (con comentario). `POST /c/:token/opinion` crea una propuesta (fuente "Cliente") que actualiza la postulación al aprobarla (Entrevista cliente o Descartado "Rechazado por el cliente"); nada cambia hasta que alguien la aprueba en la Bandeja.
- Las columnas y tablas nuevas se crean solas al arrancar (`migrarSeguimiento`), sin `db:push`.

## Claude (MCP, `server/mcp.js`)

- Cada usuario genera su URL en Configuración › Conexiones › Claude (`POST /api/mcp/tokens`; se guarda solo el hash en `tokens_mcp`, se puede revocar). En Claude Desktop / claude.ai: Conectores → Agregar conector personalizado → pegar `https://lemontalent-os.replit.app/mcp/<token>`.
- Endpoint MCP sin estado por POST (`/mcp/:token` o `/mcp` con `Authorization: Bearer`). Las herramientas (`describir_datos`, `listar`, `obtener`, `ficha_busqueda`, `crear`, `actualizar`, `sumar_a_bitacora`, `ver_config`) usan las mismas `ops` que la API genérica de `server/index.js`: mismos permisos por rol, historial a nombre del usuario y vínculos normalizados. No hay herramienta de borrar.

## Menú

- **Día a día:** **Inicio** (`#panel`, pestañas Hoy · Números · Búsquedas · Comercial: une el ex Panel y el Weekly; recruiters ven Hoy y Búsquedas), Bandeja de propuestas.
- **Operación:** Búsquedas, Candidatos (base de talento; el pipeline está en la ficha de cada búsqueda), Equipo (resumen de recruiters + "Editar equipo").
- **Negocio:** Clientes y leads, **Finanzas** (`#cobros`, pestañas Por cobrar · Cobradas · Comisiones · Gastos · Resultados · Todas las facturas; Resultados es el ex Unit economics).
- **Sistema:** Configuración (Usuarios y accesos, Objetivos, Conexiones, Historial, Calidad de datos, Papelera y respaldo, Pedidos de mejora; cada rol ve las suyas).
- Rutas viejas que siguen andando: `#weekly` y `#scorecard` → Inicio en la pestaña del weekly; `#economics` → Finanzas › Resultados; `#ajustes`, `#historial`, `#calidad`, `#conexiones`, `#mejoras` → su pestaña de Configuración.

## Vista de recruiter (`#recruiters`, `#recruiter/<nombre>`)

- Los admins ven el resumen del equipo y el detalle de cualquier recruiter; una recruiter ve solo su panel ("Mi panel").
- Indicadores por período (12 meses, año o todo): activas vs. capacidad, iniciadas, cerradas, éxito (cerradas / cerradas + canceladas), time to fill vs. equipo, días a la primera terna, presentados por búsqueda, tendencia mensual, funnel, clientes y comisiones.
- Comisiones de una recruiter: `GET /api/recruiter/comisiones` (`server/recruiters.js`) devuelve solo las suyas, sin montos de facturas. El nombre se resuelve contra Equipo (igual o mismo primer nombre).

## Convenciones de negocio

- Los montos se guardan en su moneda original. Para comparar, se convierte a dólares con el TC del mes de emisión (`tcFor`).
- Time to fill = días entre la fecha de inicio y la fecha de cierre.
- Las alertas del panel salen en tres casos: búsqueda activa sin actualizar hace más de 7 días, búsqueda abierta hace más de 60 días, y factura sin cobrar hace más de 30 días.

## Cómo trabajar los pedidos de mejora

Los pedidos están en la pantalla "Pedidos de mejora" (tabla `feedback`). Al terminar uno, marcalo "Hecho" y escribí una respuesta corta en lenguaje simple.

## Digest automático y Bandeja de propuestas

- `server/digest.js`: endpoints `/api/ingest/*` (protegidos con el secreto `INGEST_TOKEN`, para procesos automáticos) y `/api/propuestas` (admins).
  - `GET /api/ingest/contexto`: búsquedas, candidatos, clientes, leads y facturas pendientes en formato compacto.
  - `GET /api/ingest/google?desde=ISO`: mails y eventos nuevos de las cuentas @lemontalent.com (cuenta de servicio con delegación de dominio; secreto `GOOGLE_SA_JSON`).
  - `POST /api/ingest/propuestas`: carga propuestas. Cada una: `{ref, fuente, cuenta, fecha, resumen, evidencia, link, coleccion, registroId, op, datos}`. `op`: crear | actualizar | bitacora | minuta. Se deduplica por `ref`.
  - `PUT /api/ingest/cursor`: guarda la marca de la última lectura (config `digest`).
- Las propuestas **nunca** escriben solas: se aplican al aprobarlas en la pantalla "Bandeja de propuestas", con los permisos del usuario que aprueba.

## WhatsApp y LinkedIn (Unipile)

- `server/unipile.js`: secretos `UNIPILE_DSN` y `UNIPILE_API_KEY`. Cada usuario conecta sus cuentas desde la pantalla "Conexiones" (link de Unipile). El dueño de cada cuenta queda guardado en config `unipile`.
- `GET /api/ingest/mensajes?desde=ISO` (con `INGEST_TOKEN`): mensajes nuevos agrupados por chat. Nunca devuelve grupos. Con filtro "base", solo devuelve chats con teléfonos o nombres de candidatos y clientes del sistema.
- Es solo lectura: no se envían mensajes.

## Backup diario en Google Drive

- `server/backup.js` arma el backup (todas las tablas, sin `session`, sin hash de contraseñas ni contenido de los CV), lo sube comprimido (`lemon-talent-backup-AAAA-MM-DD.json.gz`) y borra los de más de 30 días. Además copia los archivos adjuntos (CV, contratos) que todavía no estén en Drive a la subcarpeta "Archivos adjuntos" (hasta 200 por corrida; `archivos.drive_id` marca los ya copiados). El resultado queda en config `backupDrive` y se ve en Ajustes → Papelera y respaldo.
- Lo corre un **Scheduled Deployment** de Replit: `node scripts/backup-drive.js`, todos los días a las 3:00 (Buenos Aires). También: botón "Subir a Drive ahora" (admins) y `POST /api/ingest/backup-drive` (con `INGEST_TOKEN`).
- Secretos: `GOOGLE_SA_JSON`, `BACKUP_DRIVE_FOLDER_ID` (ID de la carpeta) y `BACKUP_DRIVE_USER` (usuario @lemontalent.com dueño de la carpeta; la cuenta de servicio lo impersona con el scope `https://www.googleapis.com/auth/drive`). Si la carpeta está en una unidad compartida donde la cuenta de servicio es miembro, `BACKUP_DRIVE_USER` no hace falta.

## Pedidos del equipo (oct-2026)

- Etapa **Ejercicio técnico** entre *Entrevista cliente* y *Oferta* (`ETAPAS` en `public/app.js` y `server/seguimiento.js`; `FUNNEL_E`/`FUNNEL` = todas menos Descartado). No usar índices fijos de etapas: comparar con `ETAPAS.indexOf`.
- Búsquedas: `jobDescription` (texto) y archivos adjuntos; `fechaReapertura` al pasar una búsqueda Cancelada/Cerrada a Activa (se limpia `fechaCierre` y queda en la bitácora). `inicioEf(b)` = reapertura o inicio: lo usan días en curso, TTF (`ttf`) y el semáforo. La lista muestra "días abierta" o "días de TTF" (`tiempoB`).
- Pipeline: **Carga masiva** (pegar una lista de LinkedIn o columnas de Excel: nombre, rol, empresa, contacto); no duplica candidatos (LinkedIn, email o nombre).
- Candidatos: campo `informe` (queda fijo; Granola gratis borra las minutas a los 30 días), autocompletar el nombre desde el link de LinkedIn, "Crear y cargar otro". Filtros por búsqueda, etapa, área y seniority en la lista.
- Link del cliente: el mensaje y los próximos pasos ya no se copian de la weekly; el cliente puede dejar su nombre al opinar (`_autor`). Al aprobar la opinión en la Bandeja queda escrita en `postulaciones.feedbackCliente` (se ve en la ficha del candidato y en el pipeline).
- Facturas: se puede adjuntar el PDF (archivos, colección `facturas`, solo admins).
- Inicio › Hoy: grupo **Ingresos** con los candidatos que empiezan en los próximos 14 días (`fechaIngreso`).
- Clientes = empresas con al menos una búsqueda, en segmentos: búsquedas abiertas, activos (búsqueda en los últimos 6 meses) e inactivos. Los inactivos llevan `motivoInactivo` (lista fija `MOTIVOS_INACTIVO`), `detalleInactivo` y `ultimoContacto`.
- Oportunidades abiertas de los clientes se ven en Búsquedas y en Inicio › Comercial.
- El digest recibe `reglas.instrucciones` para completar email/teléfono de candidatos desde Calendar o chats, armar el `informe` desde Granola y detectar ejercicios técnicos.

## Seguridad del acceso (`server/seguridad.js`)

- Login: 5 intentos fallidos con el mismo email desde la misma IP en 15 minutos bloquean ese par 15 minutos (respuesta 429). Al entrar, la sesión se regenera.
- Cada intento (exitoso o no) queda en la tabla `accesos` (180 días). Los admins ven los últimos en Configuración › Usuarios y accesos.
- Sesiones de 7 días que se renuevan con el uso (`rolling`). Cambiar la contraseña cierra las demás sesiones; desactivar a alguien o resetearle la contraseña lo saca de todas. "Mi contraseña" tiene "Cerrar sesión en los demás dispositivos".
- Sin `SESSION_SECRET` el servidor usa uno al azar por arranque (avisa en el log); nunca uno fijo.
- Headers: `X-Content-Type-Options`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: same-origin` (el token del link del cliente no sale a terceros).

## Integridad de vínculos (`server/integridad.js`)

- Recruiter y cliente siguen guardados por nombre, pero al escribir búsquedas y facturas el servidor los reemplaza por el nombre exacto existente (Equipo / Clientes), así "maga" o "andes foods" no parten métricas ni comisiones.
- Cada recruiter de `config.equipo` tiene `usuarioId` (se liga sola al arrancar si el nombre coincide sin dudas, y se edita en Equipo › Editar equipo). "Mi panel" y los avisos usan ese vínculo antes que el nombre.
- Renombrar un cliente o una recruiter propaga el cambio (`server/consistencia.js`), incluidos los links de cliente.
- Calidad de datos marca facturas con comisión de alguien que no está en Equipo y recruiters sin usuario ligado.

## Avisos por mail (`server/mail.js`)

- Cuando un cliente opina en su link, se manda un mail a la recruiter de la búsqueda (vía `usuarioId`) y a los admins, sin frenar la respuesta al cliente.
- Usa la cuenta de servicio de Google (`GOOGLE_SA_JSON`) impersonando `MAIL_REMITENTE`. Requiere sumar el scope `https://www.googleapis.com/auth/gmail.send` a la delegación de dominio en Google Admin. Sin eso, no se envía y queda un aviso en el log.
- Configuración › Conexiones muestra el estado y permite "Mandarme un mail de prueba".

## Sitio público y búsquedas abiertas (`server/sitio.js`, `public/sitio/`)

- El sitio de Lemon (estilo editorial, design system "Lemon Talent") vive en `public/sitio/` y se ve en `/sitio/`. En los hosts de `SITE_HOSTS` (por defecto `lemontalent.com,www.lemontalent.com`) `/` y `/assets/*` sirven el sitio; en cualquier otro host `/` sigue siendo el OS.
- Búsquedas: bloque "Publicación en la web" en el panel de edición (`publicarWeb`, `mostrarClienteWeb`, `rubroWeb`, `ubicacionWeb`, `descripcionWeb`). Solo las **Activas** con `publicarWeb` aparecen. La lista marca "en la web".
- `GET /api/publico/busquedas` (sin login, cache 60 s): id, puesto, empresa (cliente o rubro), área, seniority, ubicación y descripción pública. Nunca recruiter, montos, notas, bitácora ni job description interna.
- `POST /api/publico/postular` (sin login, JSON; CV en base64, PDF ≤5 MB): honeypot `web`, 5 por IP por hora, consentimiento obligatorio. Ciudad y país de residencia (`ubicacion`) obligatorio: se guarda en el candidato si no tenía y va en la nota y en el mail. En el formulario, la búsqueda se elige de una lista (o "perfil general"). Busca el candidato por LinkedIn normalizado y después por email (no pisa datos existentes); si no existe lo crea con fuente "Postulación" y estado "No contactado". Guarda el CV en `archivos` y, si eligió búsqueda, crea la postulación en Sourcing. El historial queda a nombre de "web". Avisa por mail a la recruiter y a los admins.
- Columnas nuevas (`busquedas.*_web`, `candidatos.consentimiento_web`) se crean solas al arrancar (`migrarSitio`).
- Tests: `test/sitio.test.js`.

## Cambios en la web pedidos por el equipo (Pau, Maga)

Cuando te pidan un cambio en la web (lemontalent.com):

- Tocá solo `public/sitio/index.html` y, si hace falta, `public/sitio/assets/`. No cambies nada del sistema (`server/`, `public/app.js`, `shared/`) salvo que lo pidan explícitamente.
- Es un solo archivo HTML, con los estilos y el JavaScript adentro. No agregues frameworks, librerías ni archivos nuevos de build.
- Look elegido (nov-2026): títulos en Fraunces, textos en DM Sans, violeta `#48129E`, lima `#D7DF26` y fondos lavanda. No cambies tipografías ni colores si no lo piden.
- Los textos se traducen: cada texto en español tiene `data-i18n="clave"` y su versión en inglés en el objeto `EN` del script. Si cambiás un texto en español, actualizá también el inglés, reescrito para que suene natural y no traducido literal.
- Voz de Lemon: voseo ("contanos", "sumate"), frases cortas, sin signos de exclamación.
- El equipo se arma desde la lista `EQUIPO` del archivo: para sumar a alguien, subí la foto a `public/sitio/assets/` y agregá una línea.
- Las búsquedas abiertas no se editan en el HTML: salen del sistema (bloque "Publicación en la web" de cada búsqueda).
- Antes de publicar, revisá en Preview `/sitio/` en desktop y en mobile.
- **Al terminar, recordale a la persona que corra en el Shell** `bash scripts/subir-a-github.sh "qué cambió"` **después del Republish.** Si no, el próximo sync desde GitHub pisa el cambio.

## Tests

- `npm test` corre `test/api.test.js` contra `TEST_DATABASE_URL` (una base de prueba que se vacía; si no es local, no corre salvo en CI). Cubre permisos por rol, link del cliente, opinión, login con bloqueo, sesiones y normalización de vínculos.
- GitHub Actions (`.github/workflows/ci.yml`) levanta Postgres, crea las tablas con `drizzle-kit push` en esa base de prueba y corre los tests en cada push. **En producción sigue sin usarse `db:push`.**

## Próximos pasos previstos

1. Digest diario de mails (Gmail API) que proponga actualizaciones de búsquedas, candidatos y facturas, para que un socio las apruebe.
2. Integración con Granola (API) para vincular minutas automáticamente por nombre de candidato o cliente.
3. WhatsApp: exportación semanal de chats o WhatsApp Business API.
4. Adjuntar CV a candidatos (Replit Object Storage).
