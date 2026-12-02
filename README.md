# 🐳 Bambu Studio en Docker

[![GitHub Stars](https://img.shields.io/github/stars/linuxserver/docker-bambustudio?style=for-the-badge&logo=github)](https://github.com/linuxserver/docker-bambustudio)
[![Docker Pulls](https://img.shields.io/docker/pulls/linuxserver/bambustudio?style=for-the-badge&logo=docker)](https://hub.docker.com/r/linuxserver/bambustudio)
[![License](https://img.shields.io/github/license/linuxserver/docker-bambustudio?style=for-the-badge)](https://github.com/linuxserver/docker-bambustudio/blob/master/LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/linuxserver/docker-bambustudio?style=for-the-badge&logo=github)](https://github.com/linuxserver/docker-bambustudio/releases)

## 📋 Descripción general

**linuxserver/docker-bambustudio** es una imagen Docker mantenida por el equipo de **LinuxServer.io** que permite ejecutar **Bambu Studio**, el software de laminado (slicer) oficial de **Bambu Lab**, dentro de un contenedor Ubuntu y acceder a su interfaz gráfica completa a través del navegador web.

El contenedor se basa en la plataforma **Selkies**, que transmite el escritorio o la aplicación mediante **WebRTC** y **WebCodecs**, ofreciendo una experiencia de uso fluida sin necesidad de instalar el software en el sistema host. La imagen descarga e instala automáticamente la última versión de Bambu Studio desde su AppImage oficial para Ubuntu 24.04, y expone la interfaz en **HTTPS en el puerto 3001**, con un puerto **HTTP adicional (3000)** pensado para situarse detrás de un proxy inverso.

## ✨ Características principales

- 🌐 **Interfaz web completa** – Acceso a la GUI de Bambu Studio mediante HTTPS en el puerto 3001, con certificado autofirmado por defecto.
- 🎮 **Aceleración GPU** – Soporte automático para Intel/AMD (`--device /dev/dri`) y Nvidia (`--runtime nvidia --gpus all`) con renderizado y codificación zero-copy.
- 💾 **Persistencia de datos** – Volumen `/config` para almacenar ajustes, perfiles y archivos del usuario, con mapeo de UID/GID (`PUID`/`PGID`) para evitar problemas de permisos.
- 🌙 **Modo oscuro** – Variable de entorno `DARK_MODE=true` para activar el tema oscuro de la aplicación.
- 🌍 **Internacionalización** – Soporte de múltiples idiomas mediante la variable `LC_ALL` (ej. `es_MX.UTF-8`, `zh_CN.UTF-8`, `ja_JP.UTF-8`, etc.).
- 🏗️ **Arquitectura multi-plataforma** – Imagen disponible para **x86-64 (amd64)**; no hay soporte para arm64 en esta versión.
- 🔧 **Basado en Selkies** – Hereda capacidades de la plataforma Selkies: transferencia de archivos, portapapeles, audio, gamepads, compartir sesión, Docker-in-Docker, y compatibilidad con SealSkin y Pelorus.
- 🔄 **Actualizaciones gestionadas** – Imagen versionada; actualización mediante pull de la nueva imagen y recreación del contenedor, con notificaciones recomendadas vía **Diun**.

## 📋 Requisitos del sistema

- ✅ **Docker Engine** y **Docker Compose (v2)** instalados
- ✅ Host con arquitectura **x86-64**
- ✅ Mínimo **1 GB de memoria compartida** (`--shm-size=1gb`)
- ✅ Para aceleración GPU:
  - **Intel/AMD**: controladores abiertos en el host (`/dev/dri`)
  - **Nvidia**: controlador propietario **= 580** instalado desde `.run` + Nvidia Container Toolkit
- ✅ Directorio en el host para el volumen `/config` con permisos de usuario `PUID`/`PGID`

## 🐳 Instalación

### Docker Compose (recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido y ejecuta `docker compose up -d`. Ajusta la ruta del volumen `/config` y la zona horaria según tu entorno.

```yaml
services:
  bambustudio:
    image: lscr.io/linuxserver/bambustudio:latest
    container_name: bambustudio
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - DARK_MODE=true
    volumes:
      - /path/to/bambustudio/config:/config
    ports:
      - 3000:3000
      - 3001:3001
    shm_size: "1gb"
    restart: unless-stopped
```

### Docker CLI

Ejecuta el contenedor directamente con `docker run`. Reemplaza `/path/to/bambustudio/config` por la ruta real en tu host.

```bash
docker run -d \
  --name=bambustudio \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Etc/UTC \
  -e DARK_MODE=true \
  -p 3000:3000 \
  -p 3001:3001 \
  -v /path/to/bambustudio/config:/config \
  --shm-size="1gb" \
  --restart unless-stopped \
  lscr.io/linuxserver/bambustudio:latest
```

### Con aceleración GPU Intel/AMD

Añade `--device /dev/dri` al comando `docker run` o `devices: ["/dev/dri:/dev/dri"]` en docker-compose para habilitar renderizado y codificación por hardware.

```bash
docker run -d \
  --name=bambustudio \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Etc/UTC \
  -p 3000:3000 \
  -p 3001:3001 \
  -v /path/to/bambustudio/config:/config \
  --shm-size="1gb" \
  --device /dev/dri \
  --restart unless-stopped \
  lscr.io/linuxserver/bambustudio:latest
```

### Con aceleración GPU Nvidia

Requiere runtime nvidia y controlador host **= 580**. Usa `--runtime nvidia --gpus all --device /dev/nvidia-modeset`.

```bash
docker run -d \
  --name=bambustudio \
  -e PUID=1000 \
  -e PGID=1000 \
  -e TZ=Etc/UTC \
  -p 3000:3000 \
  -p 3001:3001 \
  -v /path/to/bambustudio/config:/config \
  --shm-size="1gb" \
  --runtime nvidia \
  --gpus all \
  --device /dev/nvidia-modeset \
  --restart unless-stopped \
  lscr.io/linuxserver/bambustudio:latest
```

## ⚙️ Configuración

1. **PUID / PGID** – Establece el usuario y grupo propietarios de los archivos en `/config` (evita problemas de permisos).
2. **TZ** – Zona horaria del contenedor (ej. `Europe/Madrid`, `America/Mexico_City`).
3. **DARK_MODE** – `true` para activar el tema oscuro de Bambu Studio.
4. **LC_ALL** – Idioma de la sesión (ej. `es_MX.UTF-8`, `zh_CN.UTF-8`, `ja_JP.UTF-8`, `de_DE.UTF-8`, `fr_FR.UTF-8`).
5. **PIXELFLUX_WAYLAND** – `true` (por defecto) usa Wayland; `false` fuerza X11.
6. **AUTO_GPU** – `false` desactiva la detección automática de GPU y usa canalización CPU.
7. **CUSTOM_USER / PASSWORD** – Activan HTTP Basic Auth (solo red local de confianza).
8. **SELKIES_SUBFOLDER_PATH** – Sirve la aplicación bajo una subruta (ej. `/bambustudio`).
9. **Variables de bloqueo (|locked)** – Deshabilitan terminal, transferencia de archivos, portapapeles, etc., para modo kiosco.

## 🚀 Primeros pasos

1. **Clona o crea** el archivo `docker-compose.yml` con la configuración deseada.
2. **Ajusta** la ruta del volumen `/config` a un directorio existente en tu host con permisos para `PUID`/`PGID`.
3. **Ejecuta** `docker compose up -d` (o el comando `docker run` correspondiente).
4. **Abre** en el navegador: `https://IP_DEL_HOST:3001`.
5. **Acepta** la advertencia del certificado autofirmado.
6. **Configura** Bambu Studio (idioma, impresora, perfiles) – los cambios persisten en `/config`.
7. **Opcional**: Configura un proxy inverso (SWAG, Nginx Proxy Manager) en el puerto 3000 para TLS válido y autenticación robusta.

## 💡 Casos de uso

- 🖥️ **Laminado remoto** de modelos 3D desde cualquier dispositivo con navegador.
- 🏭 **Centralizar Bambu Studio** en un servidor headless con GPU para aprovechar aceleración hardware.
- 👥 **Entorno de trabajo consistente y portable** para equipos de impresión 3D.
- 🤖 **Integración en flujos CI/CD** o granjas de impresión mediante acceso programático (Pelorus).
- 🎓 **Demostraciones o formación** sin instalar software en los equipos de los alumnos.

## 🔒 Acceso remoto seguro

- **Proxy inverso obligatorio** para exposición a Internet: termina TLS válido, añade autenticación (Authelia, Authentik, OAuth2-Proxy) y limita acceso por IP/geo.
- **Puerto 3000 (HTTP)** diseñado para situarse detrás del proxy; el puerto 3001 (HTTPS autofirmado) es para acceso directo en LAN.
- **Basic Auth (CUSTOM_USER/PASSWORD)** solo recomendado en red local de confianza.
- **Selkies Security Hardening**: revisa la [guía oficial](https://docs.linuxserver.io/selkies/user-guide/security/) para bloquear terminal, transferencia de archivos, portapapeles, etc., mediante variables `|locked`.

## 🛠️ Gestión y mantenimiento

### Actualizar imagen y contenedor (Docker Compose)

```bash
docker compose pull bambustudio
docker compose up -d bambustudio
docker image prune
```

### Actualizar imagen y contenedor (Docker CLI)

```bash
docker pull lscr.io/linuxserver/bambustudio:latest
docker stop bambustudio
docker rm bambustudio
# vuelve a ejecutar el docker run original con los mismos volúmenes y variables
docker image prune
```

### Ver logs en tiempo real

```bash
docker logs -f bambustudio
```

### Acceso a shell dentro del contenedor

```bash
docker exec -it bambustudio /bin/bash
```

### Consultar versión de la imagen

```bash
docker inspect -f '{{ index .Config.Labels "build_version" }}' lscr.io/linuxserver/bambustudio:latest
```

### Consultar versión del contenedor en ejecución

```bash
docker inspect -f '{{ index .Config.Labels "build_version" }}' bambustudio
```

### Notificaciones de actualización

Se recomienda **Diun (Docker Image Update Notifier)** para recibir avisos de nuevas imágenes sin actualizar automáticamente: https://crazymax.dev/diun/

## 📝 Licencia

Este proyecto utiliza la imagen **linuxserver/bambustudio** licenciada bajo los términos del repositorio original: [LICENSE](https://github.com/linuxserver/docker-bambustudio/blob/master/LICENSE). Bambu Studio es propiedad de **Bambu Lab**.

---

> 📖 **Artículo original**: [Bambu Studio en Docker: Acceso Web a Tu Slicer 3D](https://genbyte.blogspot.com/2026/11/bambu-studio-en-docker-acceso-web-tu.html)  
> 🎥 **Vídeo tutorial**: [Canal GENBYTE en YouTube](https://www.youtube.com/@GENBYTE)  
> 💬 **Comunidad**: [Discord LinuxServer.io](https://linuxserver.io/discord) | [Diun Notifier](https://crazymax.dev/diun/)