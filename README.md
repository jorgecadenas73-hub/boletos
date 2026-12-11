# Posada Navideña 2026 — Registro, boletos con QR y control de acceso

- **Registro público** (`/`): la persona se registra y elige 0, 1, 2 o 3 acompañantes. Se genera un boleto con QR por cada persona.
- **Boletos** (`/boleto.html?k=…`): cada boleto se puede descargar como imagen PNG.
- **Administración** (`/admin.html`): solo con contraseña. Lista, búsqueda, estadísticas, exportar CSV, cerrar registro.
- **Escáner** (`/scan.html`): abre la cámara del celular y responde **ACEPTADO**, **YA INGRESÓ** o **NO VÁLIDO**.

## Probar en tu computadora

```bash
npm install
cp .env.example .env      # en Windows: copy .env.example .env
# edita .env y cambia ADMIN_PASSWORD
npm start
```

Abre http://localhost:3000. Requiere Node.js 18 o superior.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Registro Posada 2026"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/posada-2026.git
git push -u origin main
```

`.env` y la carpeta `data/` (la base de datos) están en `.gitignore`: nunca se suben.
Usa un repositorio **privado** si no quieres que sea público.

## Publicarlo (para que la gente entre por un link)

GitHub solo guarda el código; el programa necesita un servidor encendido el día del evento y **HTTPS** (el celular lo exige para abrir la cámara).

**Opción A — En tu propio equipo/servidor + Cloudflare Tunnel (gratis, recomendada).**
Corres `npm start` y `cloudflared tunnel --url http://localhost:3000` te da un link `https://…` público. La base de datos queda en tu equipo (`data/posada.db`).

**Opción B — Hosting en la nube** (Railway, Render, Fly.io). Configura las variables de `.env.example` en el panel del servicio y **monta un disco/volumen persistente**; apunta `DB_PATH` a ese volumen (por ejemplo `/data/posada.db`). Sin disco persistente, la base se borra en cada reinicio.

## Variables de entorno

| Variable | Para qué sirve |
|---|---|
| `ADMIN_PASSWORD` | Contraseña de administrador (mínimo 8 caracteres). Obligatoria. |
| `SESSION_SECRET` | Cadena larga aleatoria para firmar sesiones. |
| `EVENT_NAME`, `EVENT_DATE`, `EVENT_PLACE` | Textos que aparecen en el registro y en el boleto. |
| `MAX_CAPACITY` | Máximo de boletos (0 = sin límite). |
| `DB_PATH` | Ubicación de la base de datos SQLite. |
| `PORT` | Puerto (por defecto 3000). |

## Seguridad

- Los registros solo se leen con sesión de administrador (token firmado, dura 12 h).
- El código del QR es aleatorio (no se puede adivinar) y se marca como usado de forma atómica: dos escaneos simultáneos no pueden aceptar el mismo boleto.
- Un teléfono solo puede registrarse una vez. Límite de intentos en registro y login.
- Respalda el archivo `data/posada.db` antes del evento.
