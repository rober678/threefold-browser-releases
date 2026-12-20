# Threefold Browser

**Un navegador personal para Windows, rápido, privado y sin anuncios.**

Threefold Browser es un proyecto personal construido sobre Chromium. Nació con una idea sencilla: tener un navegador propio, ligero y adaptado a mi forma de navegar, sin cuenta obligatoria, sin telemetría y sin depender de extensiones para bloquear anuncios.

> Este repositorio contiene el instalador y las actualizaciones públicas. El código fuente se mantiene en un repositorio privado.

## Descargar

Descarga la versión más reciente desde la sección **Releases** de este repositorio y ejecuta el instalador para Windows.

Threefold se instala para el usuario actual, sin necesitar permisos de administrador, y puede actualizarse desde el propio navegador cuando se publica una nueva versión.

## Características

- **Bloqueador integrado de anuncios y rastreadores**, sin extensiones.
  - Reglas compatibles con EasyList, EasyPrivacy y uBlock Origin.
  - Scriptlets y cosméticos dinámicos para anuncios incrustados, incluido YouTube.
  - Pausa por sitio web y contador de elementos bloqueados.
  - Las páginas de red local quedan excluidas del bloqueo.
- **Streaming con Widevine**: Netflix, Disney+ y Prime Video funcionan en Windows.
- **Contraseñas guardadas localmente** con cifrado del sistema mediante DPAPI.
  - Autorrelleno solo con gesto del usuario.
  - Soporte para inicios de sesión en dos pasos y cuentas solo con correo.
- Pestañas, historial, descargas y buscador integrado.
- Marcadores con carpetas e importación/exportación en formato HTML.
- Apariencia de páginas web configurable: sistema, claro u oscuro.
- Actualizaciones automáticas desde GitHub Releases.
- Sin cuenta obligatoria y sin telemetría propia.

## Privacidad

Threefold guarda tus datos de navegación localmente en tu equipo. Las listas del bloqueador se descargan desde sus fuentes oficiales y se almacenan en caché localmente.

Como cualquier navegador, las páginas web que visitas pueden ver tu actividad dentro de esas páginas y utilizar sus propias cookies o sistemas de medición, salvo que el bloqueador los detenga.

## Estado del proyecto

Threefold Browser es un proyecto personal en desarrollo activo. Está pensado principalmente para mi uso diario en Windows, así que puede tener limitaciones o cambios entre versiones.

Actualmente no es un proyecto de código abierto y no se ofrece soporte oficial.

## Limitaciones conocidas

- Solo está disponible para Windows.
- El instalador todavía no tiene firma Authenticode, por lo que Windows SmartScreen puede mostrar una advertencia al instalarlo.
- El streaming protegido utiliza Widevine L3, por lo que algunos servicios pueden limitar la resolución.
- No admite extensiones de Chrome.

## Nombre

El nombre **Threefold** hace referencia al Poder de Tres y su icono combina un globo con una triquetra dorada.
