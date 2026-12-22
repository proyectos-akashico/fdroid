# Repositorio F-Droid de Proyectos Akashico

Repositorio F-Droid con las apps de Android de Proyectos Akashico. GitHub Actions regenera y firma el
índice y lo publica en GitHub Pages cada vez que llega un APK nuevo.

**Dirección para agregar en F-Droid / Droid-ify / Neo Store:**
`https://proyectos-akashico.github.io/fdroid/repo` (la página https://proyectos-akashico.github.io/fdroid/ tiene un código QR).

## Apps
| App | Paquete | Código |
|-----|---------|--------|
| Biblioteca Akashico | `org.egregor.lector` | privado |
| Sistema Akashico | `org.egregor.akashico` | privado |
| Mi Jornada | `org.egregor.mijornada` | privado |

## Cómo llega una versión nueva
1. En el proyecto de la app se crea una etiqueta `vX.Y.Z` y se sube a GitHub.
2. El flujo de la app compila el APK de producción, lo firma con la clave de la app y lo sube a
   `repo/` de este repositorio.
3. El flujo `publicar.yml` de aquí ejecuta `fdroid update`, firma el índice con la clave del
   repositorio y publica todo en GitHub Pages. Las apps instaladas ven la actualización.

Se guardan las 3 últimas versiones de cada app; las anteriores se borran de `repo/`.

## Agregar otra app
1. Crear `metadata/<paquete>.yml` (ver `metadata/org.egregor.lector.yml`).
2. Copiar al proyecto de la app el flujo de ejemplo `ejemplo-app-publicar.yml` y crear sus
   secretos (clave de firma de la app y `FDROID_DEPLOY_KEY`, ver abajo).
3. Agregar la llave de despliegue de la app a este repositorio con permiso de escritura.

## Secretos
- Este repositorio: `FDROID_KEYSTORE` (keystore PKCS12 en base64) y `FDROID_KEY_PASS`.
- Cada app: `APP_KEYSTORE`, `APP_KEY_PASS`, `APP_KEY_ALIAS` y `FDROID_DEPLOY_KEY` (llave SSH privada
  cuya parte pública está en *Deploy keys* de este repositorio, con escritura).

Las claves originales están solo en el PC, en `~/.local/share/claves-android/`. **Si se pierde la
clave de una app no se pueden publicar actualizaciones de esa app**: hay que respaldarla.
