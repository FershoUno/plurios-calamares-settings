# plurios-calamares-settings

Configuración, branding y recursos de Calamares para PluriOS, empaquetados como
paquete Debian (`.deb`). Este repositorio **solo empaqueta** archivos existentes;
**no compila Calamares**, no instala dependencias de desarrollo y no modifica el
sistema anfitrión.

## Contenido del paquete

- `DEBIAN/` — metadatos del paquete (`control`, `conffiles`).
- `etc/calamares/` — `settings.conf`, módulos y branding `plurios`.
- `usr/bin/` y `usr/libexec/` — lanzadores y scripts auxiliares.
- `usr/share/` — entrada `.desktop` e iconos.

Los metadatos (nombre, versión, arquitectura) se leen de `DEBIAN/control`.

## Requisitos

- Docker o Podman con acceso rootless (sin `sudo` ni `--privileged`).

No se necesita `dpkg-deb`, Python, Calamares ni herramientas de compilación en
el anfitrión. La imagen `ubuntu:24.04` ya incluye `dpkg-deb`.

## Uso

```bash
./build --engine docker
./build --engine podman
./build                 # Docker por defecto; si no está disponible, usa Podman
./build --no-cache      # reconstruye la imagen sin caché de capas
./build --help
```

Puede ejecutarse desde cualquier directorio:

```bash
/path/al/repositorio/build --engine podman
```

## Qué hace `build`

1. Comprueba el motor seleccionado (Docker/Podman) y los archivos del repositorio.
2. Construye la imagen mínima `plurios-calamares-settings-builder:noble` (solo `ubuntu:24.04`, sin `apt-get`).
3. Ejecuta el contenedor como UID/GID del usuario anfitrión (`--userns=keep-id` en Podman), sin red y sin privilegios.
4. Copia `DEBIAN/`, `etc/` y `usr/` a un staging temporal, sustituye los marcadores `CHANGE_*` con metadatos de `DEBIAN/control` y ejecuta `dpkg-deb --build --root-owner-group`.
5. Valida el paquete con `dpkg-deb --info` y `dpkg-deb --contents`.
6. Deja el `.deb` **directamente en la raíz del repositorio** (reemplazo atómico del mismo nombre).

No se ejecuta `apt-get`/`apt install`, no se descargan dependencias y no se
compila software.

## Resultado

```text
plurios-calamares-settings/
├── build
├── Dockerfile
├── DEBIAN/
├── etc/
├── usr/
├── README.md
└── plurios-calamares-settings_1.0.3_all.deb
```

El nombre del archivo se deriva de `DEBIAN/control` (por ejemplo
`plurios-calamares-settings_1.0.3_all.deb`). Permisos `0644`, propietario del
usuario anfitrión.

Instalación en el sistema destino:

```bash
sudo apt install ./plurios-calamares-settings_1.0.3_all.deb
```

## Correcciones preexistentes conservadas

- `etc/calamares/modules/welcome.conf`: se reemplazó un TAB en `internetCheckUrl` por espacios (YAML inválido).
- `etc/calamares/settings.conf`: se declaró la instancia `contextualprocess@before_bootloader` (faltaba en `instances`).

Problemas preexistentes no modificados (fuera del alcance del empaquetado):
`calamares-launch-oem` referencia branding/usuario de Ubuntu Unity, `calamares-oemprep.sh`
espera `oemconfig.tar.gz` ausente, `automirror.conf` conserva `distribution: Lubuntu`,
y el branding no incluye traducciones/`stylesheet.qss`.

## Limpieza

```bash
rm -f plurios-calamares-settings_*_all.deb
docker rmi plurios-calamares-settings-builder:noble   # o podman rmi ...
```
