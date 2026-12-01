# Seguridad de GoldMetals

Todo lo de aquí es **opcional o automático**: sin configurar nada, el sistema funciona igual que antes (más las protecciones que no necesitan configuración).

## Qué hay y cómo se maneja

| Protección | Cómo funciona | Qué haces tú |
|---|---|---|
| **Bloqueo por IP** | Lista negra en el `.env` (`IPS_BLOQUEADAS`), tope de 300 peticiones/min por IP y bloqueo automático de 30 min a quien abusa o escanea rutas. | Con el backend detrás de un proxy (Render, Railway, Nginx): `TRUST_PROXY=1`. |
| **Anti-spam de correos** | Máx. 10 correos por hora a una misma cuenta (olvidé contraseña / reenviar código), aunque lleguen desde varias IP. | Nada. |
| **Bloqueo de cuenta** | 10 intentos fallidos seguidos bloquean la cuenta 15 min. Queda en la base (sobrevive a reinicios). Recuperar la contraseña la desbloquea. | Nada. Ajustable: `CUENTA_MAX_INTENTOS`, `CUENTA_BLOQUEO_MIN`. |
| **Registro de seguridad** | Tabla `eventos_seguridad`: ingresos, fallos, bloqueos, cambios de contraseña, 2FA, cierre de sesiones, usuarios y roles. Se borra a los 365 días. | Verlo (solo Administrador): `GET /api/seguridad/eventos?tipo=&correo=&ip=&desde=&limite=`. |
| **Aviso de dispositivo nuevo** | Si alguien entra con una IP **y** navegador que esa persona nunca usó, le llega un correo. El primer ingreso no avisa. | Nada. |
| **Verificación en dos pasos (2FA)** | Opcional. Cada persona la activa en *Mi perfil → Seguridad de la cuenta* con Google/Microsoft Authenticator. Trae 8 códigos de respaldo. | Define `CLAVE_CIFRADO` en el `.env` **una vez** y no la cambies. Si alguien pierde el teléfono: `npm run quitar-2fa -- correo@empresa.com` (o un Administrador: `POST /api/seguridad/usuarios/:id/quitar-2fa`). |
| **Cerrar todas las sesiones** | Botón en *Mi perfil*; un administrador también puede cerrar las de otro (`POST /api/seguridad/usuarios/:id/cerrar-sesiones`). | Nada. |
| **CAPTCHA** (Cloudflare Turnstile) | En login y "olvidé mi contraseña". Apagado por defecto. | Crea el sitio gratis en Cloudflare → `TURNSTILE_SECRET` (backend) y `VITE_TURNSTILE_SITE_KEY` (web). |
| **Contraseñas comunes** | Se rechazan las más usadas (`Password123`, `Colombia2026`...) al crear o cambiar contraseñas. | Nada. |
| **Archivos subidos** | Solo PDF reales (se comprueba el contenido, no la extensión), máx. 5 MB. | Ya estaba. |
| **Cabeceras / CSP de la web** | `web/public/_headers` (Netlify y Cloudflare Pages lo leen solo). | En otro hosting, copia esas mismas cabeceras en su panel. |
| **Dependencias** | `.github/dependabot.yml` abre avisos semanales en GitHub. | Revisar y aceptar sus solicitudes. |
| **Respaldos** | `npm run respaldo` y `npm run respaldo -- --verificar archivo`. | Ver abajo. |

## Base de datos
Al arrancar, la API agrega sola las columnas y la tabla nuevas (solo agrega, nunca borra). Si prefieres hacerlo a mano: `backend/db/23_seguridad.sql` en el SQL Editor de Supabase (se puede repetir).

## Respaldos
1. `npm run respaldo` (en `backend/`) crea `respaldos/goldmetals-FECHA.json.gz` con **todos los datos**. Solo lee la base.
2. `npm run respaldo -- --verificar respaldos/ARCHIVO` comprueba que el archivo se lee completo y compara las filas con la base de hoy.
3. Guarda el archivo **fuera del computador** y en un lugar privado: contiene hashes de contraseñas y documentos.
4. Para reconstruir: crear las tablas con los archivos de `backend/db` y cargar los datos. **Practica ese ensayo una vez en un proyecto de Supabase de prueba** antes de necesitarlo. Además, activa los respaldos automáticos de tu plan de Supabase.

## Secretos
- Los `.env` están en `.gitignore` (raíz, backend y web). Confirma con `git ls-files | grep .env` que ninguno esté subido.
- Para rotar `JWT_SECRET`: cámbialo y reinicia; todos tendrán que iniciar sesión de nuevo. **No** cambies `CLAVE_CIFRADO`.
- Genera claves largas con: `node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"`.

## Qué NO se hizo (a propósito)
- **Cambio periódico obligatorio de contraseña del administrador:** obliga a pantallas y flujos nuevos y puede dejar a alguien fuera; la 2FA protege más.
- **2FA obligatoria:** hoy es voluntaria para no bloquear a nadie por sorpresa. Se puede exigir más adelante a los administradores.
