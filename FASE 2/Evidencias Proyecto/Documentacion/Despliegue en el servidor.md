# Despliegue en Hostinger (VPS)

Guía paso a paso para publicar AgroSense en internet con HTTPS y mantenerlo actualizado.

**Producción actual:** https://agrosense.tech, VPS KVM de Hostinger con Ubuntu 24.04 + Docker, código en
`/opt/agrosense`.

```
Internet ──HTTPS──► Caddy (certificado automático)
                      ├── /      → frontend React
                      └── /api   → API .NET ──► PostgreSQL (no expuesto)
                                       │  ▲
                                       │  └── Firebase RTDB ◄── ESP32
                                       ├──► BigQuery (histórico y ML)
                                       ├──► Telegram (alertas y comandos)
                                       └──► Groq / Anthropic (asistente IA)
```

Todo corre en Docker con un solo archivo (`docker-compose.prod.yml`). El ESP32 no cambia: escribe en Firebase.

---

## Fase 0 – Qué comprar

### VPS
En Hostinger: **VPS → KVM 1** (1 vCPU, 4 GB RAM, 50 GB) alcanza. Durante la configuración inicial:
- **Sistema operativo:** *Ubuntu 24.04 with Docker*. Si no aparece, *Ubuntu 24.04* y Docker se instala en la fase 2.
- **Ubicación:** la más cercana a Chile (por ejemplo Brasil).
- **Contraseña root** fuerte y **clave SSH** (fase 1).

### Dominio
Sin dominio no hay HTTPS. `agrosense.tech` se obtuvo gratis por un año con el plan de Hostinger: **revisar la
fecha de renovación**, porque después tiene costo.

---

## Fase 1 – Conectarte al servidor desde Windows

En **PowerShell**:

```powershell
ssh-keygen -t ed25519 -C "tu-correo@duocuc.cl"     # Enter a todo
type $env:USERPROFILE\.ssh\id_ed25519.pub            # copiar la línea
```

Pega la clave en **hPanel → VPS → Configuración → Claves SSH → Agregar** y conéctate con `ssh root@IP_DEL_VPS`.
El servidor de producción tiene **deshabilitado el acceso por contraseña**: solo entra quien tenga una clave
registrada. Para sumar a un compañero, agrega su clave pública en hPanel (o en `/root/.ssh/authorized_keys`).
Si pierdes el acceso, hPanel tiene una terminal en el navegador.

---

## Fase 2 – Preparar el servidor

```bash
apt update && apt upgrade -y
curl -fsSL https://get.docker.com | sh      # solo si el SO no trae Docker
ufw allow OpenSSH && ufw allow 80/tcp && ufw allow 443 && ufw --force enable
```

Si en hPanel está activo el **Firewall del VPS**, abre ahí también 22, 80 y 443.

---

## Fase 3 – DNS

En el panel DNS del dominio, registros **A** de `@` y `www` hacia la IP del VPS (borra los de "parking").
Comprueba con `nslookup tudominio` antes de seguir.

---

## Fase 4 – Instalar AgroSense

### 4.1 Subir el código

El repositorio es **privado** y el servidor no tiene credenciales de GitHub, así que el código se sube desde el
PC como un archivo comprimido de la rama `main` (sin `node_modules`, secretos ni archivos locales):

```powershell
# En el PC, dentro del repositorio
git fetch origin
git archive --format=tar -o agrosense.tar origin/main
scp agrosense.tar root@IP_DEL_VPS:/tmp/agrosense.tar
ssh root@IP_DEL_VPS "mkdir -p /opt/agrosense && cd /opt/agrosense && tar -xf /tmp/agrosense.tar && rm /tmp/agrosense.tar"
```

> Enviar el tar por una tubería (`git archive | ssh ... tar -x`) falló en Windows ("not a tar archive"): usa
> siempre el archivo intermedio.

### 4.2 Configuración de producción (`.env.prod`)

```bash
cd /opt/agrosense
cp deploy/env.prod.example .env.prod
openssl rand -hex 24    # → POSTGRES_PASSWORD
openssl rand -hex 48    # → JWT_SIGNING_KEY
nano .env.prod
chmod 600 .env.prod
```

`.env.prod` **solo existe en el servidor** y nunca se sube a git.

| Variable | Obligatoria | Para qué |
|---|---|---|
| `SITE_ADDRESS` | Sí | Dominio(s) para Caddy, ej. `agrosense.tech, www.agrosense.tech` (o `:80` sin dominio) |
| `PUBLIC_URL` | Sí | URL pública, para los enlaces de los correos |
| `POSTGRES_PASSWORD`, `JWT_SIGNING_KEY` | Sí | Generadas con `openssl` |
| `REGISTRATION_CODE` | Sí | Código de invitación para crear cuentas (compartir solo con el equipo) |
| `FIREBASE_DATABASE_URL` | Sí | URL de Realtime Database |
| `FIREBASE_POLL_SECONDS` | No (2) | Cada cuántos segundos se leen lecturas de Firebase |
| `RAW_RETENTION_DAYS` | No | Días de lecturas crudas en PostgreSQL. **Producción usa `0` = conservar todo** (datos del estudio) |
| `BACKUP_TELEGRAM_ENABLED` | No (true) | Respaldo semanal en .zip por Telegram (domingo 20:00) |
| `BIGQUERY_ENABLED`, `BIGQUERY_PROJECT_ID` | No | Exportación a BigQuery y modelos de ML (ver `docs/bigquery.md`) |
| `TELEGRAM_BOT_TOKEN` | No | Bot de alertas y comandos (@BotFather) |
| `AI_API_KEY`, `AI_MODEL`, `AI_PROVIDER` | No | Asistente IA. Una clave `gsk_` usa Groq; `sk-ant-` usa Anthropic (ver `docs/asistente-ia.md`) |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | No | Correo saliente: recuperar contraseña y alertas por correo |
| `DEVICE_KEY` | No | Clave de la ingesta HTTP directa y del simulador |

### 4.3 Cuenta de servicio de Firebase (también sirve para BigQuery)

Desde PowerShell en el PC:

```powershell
ssh root@IP_DEL_VPS "mkdir -p /opt/agrosense/secrets"
scp C:\ruta\a\la\cuenta-de-servicio.json root@IP_DEL_VPS:/opt/agrosense/secrets/firebase.json
ssh root@IP_DEL_VPS "chmod 600 /opt/agrosense/secrets/firebase.json"
```

### 4.4 Levantar y comprobar

```bash
cd /opt/agrosense
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
docker compose -f docker-compose.prod.yml --env-file .env.prod ps
docker compose -f docker-compose.prod.yml --env-file .env.prod logs -f api     # Ctrl+C para salir
```

- `https://tudominio/api/health` → `{"status":"ok","database":true,"firebase":true}`
- `https://tudominio` → pantalla de login.

Servicios: `postgres` (sin puertos expuestos), `api`, `web` (Caddy, 80/443), `backup` (pg_dump diario) y
`simulator` (solo con `--profile simulator`).

---

## Fase 5 – Primer uso

1. En la web, **Regístrate aquí** con el código de invitación.
2. Deja vacío el *ID de estación* para quedar en `agrosense-01` (el ESP32). La primera persona de una estación
   queda como **admin**; las siguientes como **viewer** (el admin puede cambiar roles en Configuración).
3. En **Configuración → Notificaciones**, vincula Telegram con el código que entrega el panel.

> No corras una API local conectada al mismo Firebase que producción: habría dos backends publicando la
> configuración de riego.

---

## Mantenimiento

### Actualizar a una nueva versión

Primero un respaldo, luego subir el código y reconstruir solo lo que cambió:

```powershell
# PC
git fetch origin
git archive --format=tar -o agrosense.tar origin/main
scp agrosense.tar root@IP_DEL_VPS:/tmp/agrosense.tar
```

```bash
# Servidor
cd /opt/agrosense
C="docker compose -f docker-compose.prod.yml --env-file .env.prod"
$C exec -T postgres pg_dump -U agrosense -d agrosense -Fc > backups/pre-$(date +%Y%m%d-%H%M%S).dump
tar -xf /tmp/agrosense.tar && rm /tmp/agrosense.tar
nohup $C up -d --build api web > /tmp/deploy.log 2>&1 &     # api, web o ambos
tail -f /tmp/deploy.log
curl -s https://agrosense.tech/api/health
```

- **No borres la carpeta** `/opt/agrosense`: ahí viven `.env.prod`, `secrets/` y `backups/`. El tar solo
  sobrescribe el código.
- Las migraciones de base de datos se aplican solas al arrancar la API.
- `nohup` evita que el build se corte si se cae la conexión SSH.
- **No uses `--profile simulator`** al desplegar: encendería el simulador.
- Antes de desplegar, el PR debe tener el CI en verde (GitHub Actions corre los tests y el build).

### Simulador (datos de prueba)

Escribe lecturas en la estación `simulador-01` (nunca en `agrosense-01`). Su estado normal es **detenido**.

```bash
C="docker compose -f docker-compose.prod.yml --env-file .env.prod"
$C --profile simulator up -d --no-build simulator     # encender
$C --profile simulator stop simulator                 # detener
```

### Respaldos

| Respaldo | Dónde | Cuándo |
|---|---|---|
| Base de datos completa (`agrosense-*.dump`) | `/opt/agrosense/backups` (se guardan 14 días) | Diario |
| Antes de cada despliegue (`pre-*.dump`) | `/opt/agrosense/backups` (no se borran solos) | Manual |
| Lecturas y riegos en .zip | Telegram, chat vinculado a la estación | Domingo 20:00 y con `/respaldo` |

Los dos primeros están **en el mismo servidor**: descárgalos de vez en cuando al PC.

```powershell
scp -r root@IP_DEL_VPS:/opt/agrosense/backups .
```

Restaurar (reemplaza los datos actuales):

```bash
$C exec -T postgres pg_restore -U agrosense -d agrosense --clean --if-exists < backups/ARCHIVO.dump
```

### Consultas directas a la base

```bash
$C exec postgres psql -U agrosense -d agrosense
```

Las tablas usan nombres de columna con mayúsculas (convención de EF Core): `SELECT "Code", "LastSeenAt" FROM stations;`.

### Recuperación de contraseña

Con `SMTP_*` configurado se envía el correo. Si no, el enlace aparece en los logs de la API y el administrador
se lo pasa a la persona:

```bash
$C logs api | grep restablecer
```

---

## Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Certificado no válido | El DNS no apunta al VPS o los puertos 80/443 están cerrados | `nslookup`, revisar ufw y hPanel, `$C restart web` |
| Error 502 en `/api` | La API no arrancó | `$C logs api` |
| `firebase: false` en `/api/health` | Falta `FIREBASE_DATABASE_URL` | Completar `.env.prod` y `up -d` |
| Error de credenciales de Firebase o BigQuery | `secrets/firebase.json` falta o no tiene permisos | Repetir 4.3; en BigQuery, roles *Data Editor* y *Job User* |
| "Falta X en .env.prod" | Variable obligatoria vacía | Completar `.env.prod` |
| El build se corta a la mitad | Se cayó la conexión SSH | Usar `nohup` (ver "Actualizar") |
| `git archive \| ssh` da "not a tar archive" | Tubería binaria en Windows | Usar el archivo intermedio con `scp` |
