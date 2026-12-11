# [Movistar / O2 Cloud WebDAV Proxy](https://movistarcloudwebdavproxy.pages.dev) — Documentación y Herramientas

Guías en español y herramientas interactivas para conectar **Movistar Cloud** y **O2 Cloud España** mediante **WebDAV** en **Linux, Windows, macOS y NAS** (Synology, QNAP, Raspberry Pi) usando Docker, Rclone, Hyper Backup o Duplicati.

---

## 🌐 Web de Documentación y Configurador Interactivo

Accede a toda la documentación paso a paso y genera tu configuración lista para usar directamente desde el navegador (100 % local, sin enviar datos a servidores externos):

* 📖 [Guía Rápida e Inicio](https://movistarcloudwebdavproxy.pages.dev)
* 🧩 [Generador Web Interactivo (Configurador)](https://movistarcloudwebdavproxy.pages.dev/configurador/) — Crea tu `docker-compose.yml`, `docker run`, `.env` y comandos de Rclone, Synology o Duplicati a medida.


* 📖 **[Guía Rápida e Inicio (Docker y Emparejamiento OAuth2)](https://movistarcloudwebdavproxy.pages.dev/)** — Despliegue en un minuto con Docker Compose o binario nativo en Go.
* 🧩 **[Generador Web Interactivo (Configurador)](https://movistarcloudwebdavproxy.pages.dev/configurador/)** — Crea tu `docker-compose.yml`, `docker run`, `.env` y comandos de Rclone, Synology o Duplicati a medida.
* ✈️ **[Configurar y Probar Bot de Telegram](https://movistarcloudwebdavproxy.pages.dev/configurador/#telegram)** — Guía paso a paso para crear tu bot con `@BotFather`, detectar tu `Chat ID` y enviar un mensaje de prueba directo desde el navegador.


---

## 📚 Guías y Manuales Paso a Paso

* 🔧 [Configuración Avanzada y Variables de Entorno](https://movistarcloudwebdavproxy.pages.dev/configuracion) — Ajustes de concurrencia, caché, seguridad, proxy inverso (Nginx/Traefik) y galería virtual (`/_gallery`).
* 🛡 [Clientes de Copia de Seguridad (Hyper Backup, Duplicati y Rclone)](https://movistarcloudwebdavproxy.pages.dev/backup-clients) — Configura backups automáticos, cifrado (`crypt`) y subida de archivos mayores de 4 GB (`chunker`).
* 💻 [Montar como Unidad de Red](https://movistarcloudwebdavproxy.pages.dev/network-drive) — Cómo mapear tu nube como disco local en Windows (`rclone mount`), macOS (Finder), Linux (`davfs2` / GVFS) y Synology File Station.
* 🌐 [Modo Web (Sesión de Navegador)](https://movistarcloudwebdavproxy.pages.dev/web-mode) — Alternativa con navegador integrado y renovación automática cada 24 h si falla el acceso por SMS.
* 📝 [Historial de Cambios (Changelog)](https://movistarcloudwebdavproxy.pages.dev/changelog) — Novedades de cada versión del proyecto.

---

## ℹ️ Información Legal y Proyecto Original

> *Proyecto comunitario independiente para interoperabilidad y copias de seguridad personales. No está afiliado, patrocinado ni respaldado por Telefónica, S.A., Movistar ni O2.*
