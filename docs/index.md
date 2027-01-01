# Bienvenido a Kebian OS

Kebian OS es una distribución de escritorio basada en **Debian GNU/Linux 13 (Trixie)**, con KDE Plasma y un instalador basado en Calamares. El proyecto mantiene una imagen live, paquetes Debian propios y un repositorio APT cuya suite se llama `penguin`.

- Sitio del proyecto: [kebianos.com](https://kebianos.com/)
- Código y reportes: [KebianOS Group en GitHub](https://github.com/KebianOS-Group)
- [Catálogo de paquetes y guía de APT](paquetes-deb.md)
- [Creación de un workflow de GitHub Actions y notificar a Discord](/tutos/crear-un-workflow.md)
- [Documentación del proyecto](Documentacion-de-Kebian-OS)
- [Tutoriales](/tutos/tutos.md)

## Primeros pasos

1. **Consigue una imagen de una publicación oficial.** Consulta [kebianos.com](https://kebianos.com/) y las notas de esa versión. No hay requisitos mínimos de hardware documentados en esta página; usa los que acompañen a la imagen concreta.
2. **Crea un medio de arranque** con una herramienta que escriba la ISO en una memoria USB. Comprueba que seleccionaste la unidad correcta, porque el proceso borra su contenido.
3. **Arranca en modo live** para probar el escritorio y el hardware. Cuando estés listo, abre el instalador Calamares desde el escritorio.
4. **Elige el almacenamiento y crea tu cuenta.** El instalador ofrece BTRFS como sistema de archivos predeterminado y ext4 como alternativa. Para BTRFS, la configuración publicada usa `compress=zstd:4`; también presenta opciones de swap. Revisa cuidadosamente el resumen de particiones antes de confirmar, ya que la opción de borrado elimina los datos del disco seleccionado.
5. **Conéctate a Internet durante la instalación si es posible.** La configuración actual intenta actualizar el sistema instalado antes de terminar; esto puede alargar el proceso. Si falla la conexión, revisa las actualizaciones después del primer inicio.
6. **Después de iniciar sesión**, puedes actualizar los índices y paquetes con:

   ```sh
   sudo apt update
   sudo apt upgrade
   ```

   En una instalación que incluya la configuración APT de KebianOS, la suite del proyecto es `penguin`. Para encontrar paquetes propios, consulta [Paquetes Debian y APT](paquetes-deb).

## Características documentadas

- KDE Plasma como entorno de escritorio.
- BTRFS predeterminado en Calamares, con compresión Zstandard nivel 4; ext4 también está disponible.
- Opciones de montaje BTRFS adaptadas al tipo de disco detectado por el instalador.
- `zram-tools` incluido en la selección de paquetes de la imagen.
- Una preferencia APT para paquetes del kernel de Trixie Backports. La preferencia solo tiene efecto si la fuente de backports está configurada y disponible.

Las versiones de los paquetes incluidos en una ISO pueden diferir de las versiones publicadas posteriormente en APT. Para comprobar qué versión tienes instalada, usa `apt policy nombre-del-paquete`.

## Ayuda y contribuciones

Si encuentras un problema, incluye la versión de KebianOS, el modelo del equipo y los pasos para reproducirlo. Usa [GitHub Issues](https://github.com/KebianOS-Fundation/Kebian-OS/issues) para reportes relacionados con la imagen o el instalador. Las guías detalladas y la información de versiones pueden ampliarse a medida que se publiquen nuevas versiones.
