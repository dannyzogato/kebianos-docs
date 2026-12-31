# Paquetes Debian y repositorio APT

KebianOS mantiene paquetes Debian para configurar el sistema, instalar el escritorio y distribuir algunas aplicaciones. El repositorio APT del proyecto utiliza la dirección `https://apt.kebianos.com`, la suite `penguin` y el componente `main`. La configuración cliente y su clave se distribuyen mediante el paquete `kebianos-apt-repo`; los paquetes deben verificarse con APT y su firma, no instalando archivos de fuentes desconocidas.

La ISO, el archivo APT y los repositorios fuente pueden actualizarse en momentos distintos. La disponibilidad y versión actuales se comprueban en el propio sistema con `apt policy`.

## Usar APT

En un sistema con la fuente APT de KebianOS configurada:

```sh
sudo apt update
apt search kebianos
apt policy kebianos-desktop-common
```

Para instalar un paquete opcional, por ejemplo el metapaquete de codecs:

```sh
sudo apt install kebianos-meta-codecs
```

Si la fuente del proyecto no está configurada, instala primero el paquete oficial `kebianos-apt-repo` obtenido desde una fuente confiable de KebianOS. No agregues claves de firma manualmente ni uses `apt-key`. El paquete también configura la fuente de ONLYOFFICE Desktop Editors; esa fuente pertenece a un proveedor externo.

## Catálogo de componentes

| Paquete | Tipo | Función |
| --- | --- | --- |
| [`kebianos-apt-repo`](https://github.com/KebianOS-Fundation/kebianos-apt-repo-deb) | Configuración APT | Configura la fuente `penguin`, instala su keyring y define preferencias APT para el kernel. |
| [`calamares-settings-kebianos`](https://github.com/KebianOS-Fundation/calamares-settings-kebianos) | Configuración del instalador | Ajustes y scripts de Calamares, incluidos BTRFS predeterminado, `compress=zstd:4` y opciones de montaje. |
| [`kebianos-defaults`](https://github.com/KebianOS-Fundation/kebianos-defaults) | Configuración del sistema | Valores iniciales de KDE/GRUB y configuración del repositorio Microsoft para Debian 13 usada por dependencias .NET. |
| [`kebianos-desktop-common`](https://github.com/KebianOS-Fundation/kebianos-desktop-common) | Metapaquete | Instala KDE Plasma, utilidades del escritorio y una selección de aplicaciones. |
| [`kebianos-meta-codecs`](https://github.com/KebianOS-Fundation/kebianos-meta-codecs) | Metapaquete | Instala dependencias de codecs multimedia y herramientas de compatibilidad. |
| [`kebianos-dev-tools`](https://github.com/KebianOS-Fundation/kebianos-dev-tools) | Metapaquete | Instala herramientas para compilar paquetes y trabajar con `live-build`. |
| [`metrolist`](https://github.com/KebianOS-Fundation/metrolist) | Aplicación empaquetada | Distribuye Metrolist como `.deb` para `amd64`, usando el AppImage upstream. |
| [`godot-engine-dotnet`](https://github.com/KebianOS-Fundation/Godot-Engine-4.8) | Empaquetado de aplicación | Godot Engine 4.8 con .NET/C#; requiere `dotnet-sdk-10.0`. Consulta el estado del contenido fuente antes de compilarlo. |
| [`kcloud`](https://github.com/KebianOS-Fundation/KCloud) | Aplicación en desarrollo | Esqueleto inicial de una aplicación KDE/Qt; aún no implementa funciones de nube. |

Estos componentes se mantienen en repositorios separados; la tabla describe su propósito, no garantiza que cada paquete esté presente en todas las imágenes o publicado actualmente en el archivo APT.

## Construir desde el código fuente

Cada repositorio documenta sus herramientas y receta de empaquetado. Como patrón general, los paquetes Debian usan `debuild` o un `Makefile` que lo invoca; instala las dependencias de construcción declaradas antes de compilar. Para la ISO completa, consulta el [README del repositorio Kebian-OS](https://github.com/KebianOS-Fundation/Kebian-OS#compilar-la-imagen).

## Componentes aún no disponibles

`kebianos-archive-keyring` está reservado para un keyring separado, pero actualmente no contiene un paquete publicable. La configuración APT que se mantiene hoy incluye la clave junto con `kebianos-apt-repo`. `devtols-kebianos` tampoco contiene un paquete; el metapaquete de herramientas disponible está en `kebianos-dev-tools`.
