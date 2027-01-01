# Creacion de paquetes .DEB
En esta guia aprendera como usar las herramienta disponibles en debian y derivados para crear paquetes deb de forma facil y sencilla, tambien tendra un pequeño ejemplo de como compilar una app de [Kirigami](https://develop.kde.org/es/docs/getting-started/kirigami/) como paquete deb. Al final de esta guia podra crear sus propios paquetes y entender como se crea un paquete deb correctamente. 

## Herramientas y dependencias
Para la creacion de paquetes DEB tendra que ocupar las herramientas `dh_make` para la creacion de la estructura de el paquete, en conjunto con los paquetes de compilacion estandar que se usan para crear sus paquetes, a continuacion puede usar este comando para instalar todas las herramientas nesesarias de una sola ves.

```
sudo apt install devscripts build-essential dh-make
```

Esos son los paquetes estandar para crear sus DEBs de forma comoda y replicable. ¿Pero, que son cada una de estas herramientas y para que sirven? Bueno, para explicar brevemente su funcionamiento y papel en la creacion de paquetes tendra los siguientes puntos:

- [devscripts](https://manpages.debian.org/testing/devscripts/devscripts.1.en.html): Proporciona una colección de utilidades que facilitan el mantenimiento y la construcción diaria de paquetes .deb. Incluye comandos clave como debuild (para compilar y validar automáticamente con lintian), dch (para editar el changelog) y uscan (para buscar nuevas versiones de un programa).
- [build-essential](https://packages.debian.org/es/sid/build-essential): Es un metapaquete indispensable que instala las herramientas básicas para compilar software desde el código fuente (incluye los compiladores gcc/g++, make, las librerías estándar de C y dpkg-dev para crear paquetes Debian).
- [dh_make](https://manpages-debian-org.translate.goog/testing/dh-make/dh_make.1.en.html?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc): Automatiza el inicio del empaquetado. Toma una carpeta con código fuente tradicional y genera la plantilla base del directorio debian/ (archivos como control, rules, changelog y copyright) lista para personalizar.

## Configuracion inicial
Tenga en cuenta que antes que nada, debera hacer una configuracion inicial para las herramientas de compilacion, por ejemplo establecer variables de entorno con su nombre y correo, seras guiado paso a paso para la creacion de estos mismos

**Nombre y correo para dh_make**
Esta variable se establece en su `~/.bashrc` y en este mismo tambien se establece su editor de codigo preferido.

Escriba lo siguiente **AL FINAL DE EL ARCHIVO** `~/.bashrc`. Puede editarlo escribiendo en su terminal `nano ~/.bashrc`
```
export DEBEMAIL="su.correo@gmail.com"
export DEBFULLNAME="Su Nombre"
export EDITOR="su editor de codigo"

```

**Configuracion preferencial para `devscripts`**

Esta configuracion es opcional y es estetica pero queda bajo su preferencia el aplicarlas o no, las configuraciones a continuacion son unicamente para que al compilar el paquete las letras tengan sus colores respectivos y no quede sin color como normalmente es, se configura en `~/.devscripts` y su contenido generalmente esta vacio, pero se puede poner algo como esto:

Puede editarlo con `nano ~/.devscripts`

```
DEBUILD_SET_ENVVAR_DPKG_COLORS=always
DEBUILD_LINTIAN_OPTS="-i -I --color=always"
DEBUILD_SET_ENVVAR_GCC_COLORS=always
DEBUILD_SET_ENVVAR_CLICOLOR_FORCE=1
DEBUILD_SET_ENVVAR_FORCE_COLOR=1
```


## Creas la estructura
Antes que nada debera saver que para el uso de `dh_make` debe de crear una carpeta con <nombre-proyecto-tan-largo-como-quiera><vercion> `dh_make` reconoce automaticamente el nombre y la vercion, dicho esto empezemos con la creacion de la estructura, se usara el nombre de paquete `ejemplo-1.0` para la creacion de el paquete de ejemplo

**Uso de dh_make**
Cree la carpeta `ejemplo-1.0` y abra una terminal dentro de ella, luego escriba lo siguiente `dh_make -c gpl3 -n -e <su.correo@gmail.com>` luego dh_make le hara unas preguntas, responda a la primera tecleando la `s` y en la segunda pregunta le mostrara los datos que se escribiran en el paquete, si con correctos responda `y`. quedara algo asi:

```
~/ejemplo-1.0$ dh_make -c gpl3 -e su.correo@gmail.com -n
Type of package: (single, indep, library, python)
[s/i/l/p]?
Maintainer Name     : Danny
Email-Address       : su.correo@gmail.com
Date                : Thu, 31 Dec 2026 19:37:36 -0500
Package Name        : ejemplo
Version             : 1.0
License             : gpl3
Package Type        : single
Are the details correct? [Y/n/q]
Currently there is not top level Makefile. This may require additional tuning
Done. Please edit the files in the debian/ subdirectory now.
```
esto creara una carpeta `debian` en la raiz de su proyecto, abra esa carpeta con su editor de codigo preferido, en mi caso es `kate`. antes que nada, debera escribir lo siguiente en su terminal parado en la raiz de el proyecto de ejemplo `rm -rf debian/*.ex` esto eliminara los archivos de plantilla que en este caso no usaremos, su carpete deberia de tener la siguiente estructura:

```
~/ejemplo-1.0$ tree
.
└── debian
    ├── changelog
    ├── control
    ├── copyright
    ├── rules
    └── source
        └── format

3 directories, 5 files
```

En proyecto con archivos a compilar, estos mismos van en la raiz de la carpeta, y se agrega un `Makefile` o un `CMakeLists.txt` segun corresponda, mas adelante en el tutorial usaremos un `CMakeLists.txt` para la compilacion de la app con framework Kirigami.

## Configuracion de los archivos
Ahora mismo podemos compilar, pero dh_make no se ocupa de absolutamente todo lo que tenemos que hacer y puede que nos de algun error de compilacion, ademas, crearemos un paquete totalmente vacio lo cual no es ideal a menos que sea un [metapaquete](https://wiki.debian.org/metapackage?pow_referer=https%3A%2F%2Fwww.google.com%2F). Vamos a configurar los archivos y a crear un simple scritp que imprima `hola mundo` en la terminal. Procederemos creando el archivo `Makefile` para este caso en concreto con el siguiente contenido:

```
DESTDIR ?= # Define la raiz temporal donde se empaqueta el programa
ETC ?= /usr/bin # Define el directorio de destino dentro del sistema para que se pueda cambiar con facilidad
BIN_NAME = hola # Guarda el nombre del archivo o binario que vas a empaquetar

all: # Es la regla por defecto que se ejecuta cuando escribes `make` a secas
	# Paquete de ejemplo

install: hola # Define la regla `install` e indica que depende de que el archivo `hola` exista en la misma carpeta para ejecutarse
	install -d $(DESTDIR)$(ETC)/ # Crea el directorio de destino
	install -m 755 $(BIN_NAME) $(DESTDIR)$(ETC)/$(BIN_NAME) # Copia el archivo `hola` hacia el destino y aplica permisos 755 (lectura y ejecucion)

.PHONY: all install # Le indica a make que `all y install` son nombres de acciones "Comandos" y no archivos reales

```
**LAS LINEAS CON # NO SE PONEN EN EL ARCHIVO YA QUE PUEDEN JENERAR ERRORES**
Luego creamos el archivo `hola` este es solamente un scritp simple que printea hola, le ponemos el siguiente contenido

```
#!/bin/bash
# Indica al sistema que use Bash para ejecutar este archivo

# Imprime la palabra "hola" en la terminal
echo "hola"
```
De esta forma tendremos configurado una parte de el contenido, ahora vamos a configurar los archivos dentro de la carpeta `debian`, primero el `control`, modificalo para que tenga algo como esto:

```
Source: ejemplo
Section: misc
Priority: optional
Maintainer: Danny <su.correo@gmail.com>
Rules-Requires-Root: no
Build-Depends:
 debhelper-compat (= 13),
Standards-Version: 4.7.2

Package: ejemplo
Architecture: all
Depends:
 ${shlibs:Depends},
 ${misc:Depends},
Recommends:
Suggests:
Description: Hola mundo
 Hola mundo
```

Esto declara como es nuestro paquete y que dependencias tiene, como unicamente usaremos un pequeño scritp, podemos borrar las lineas Depends, Recommends, Suggests, las puse de ejemplo ya que tienen diferentes funciones, el primero declara dependencias, el segundo declara paquetes que se instalan junto al paquete pero que no son dependencias asi que se pueden desistalar y el tercero declara paquetes que no se instalan pero son opcionales, los sugiere. Luego vamos a modificar nuestro `copyright`, en el vamos a remplazar los campos `Upstream-Contact: <preferred name and address to reach the upstream project>` con tu nombre y tu correo, luego el campo `Source: <url://example.com>` con una url de la cual este su codigo fuente, ejemplo Git, si no existe puede dejar una url `https://null`. Luego editaremos los campos `<years> <put author's name and email here>` y el de abajo con el siguiente formato `2026-present Su Nombre` ya que son los campos que se usan para declarar quien es el creador de todo el codigo, deberia quedar algo asi:

```
Format: https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/
Source: https://null
Upstream-Name: ejemplo
Upstream-Contact: KebianOS Group <soporte.kebianos@gmail.com>

Files:
 *
Copyright:
 2026-present KebianOS Group
License: GPL-3.0+

Files:
 debian/*
Copyright:
 2026 Danny <su.correo@gmail.com>
License: GPL-3.0+

License: GPL-3.0+
 This package is free software: you can redistribute it and/or modify
 it under the terms of the GNU General Public License as published by
 the Free Software Foundation, either version 3 of the License, or
 (at your option) any later version.
 .
 This package is distributed in the hope that it will be useful,
 but WITHOUT ANY WARRANTY; without even the implied warranty of
 MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 GNU General Public License for more details.
 .
 You should have received a copy of the GNU General Public License
 along with this package. If not, see <https://www.gnu.org/licenses/>.
Comment:
 On Debian systems, the complete text of the GNU General
 Public License version 3 can be found in "/usr/share/common-licenses/GPL-3".
```

Borrando las lineas que estan con `#`. 

¿Y el changelog? A eso vamos, y para esto usaremos la herramienta `dch` que nos ayudara a meter las lineas de una forma facil y rapida, usaremos los siquientes comandos:

```
dch -v x.x "Mensage de cambio"      # Crea una entrada de vercion y un mensage para el registro de cambios
dch -a "Cambio 1"
dch -a "Cambio 2"       #Añade entradas de cambios automaticamente en la vercion actual o recien creada.
dch -r "" -D <stable/testing/unstable>        # Define la rama a la cual pertenece la vercion de el paquete y se define con -D
```

ejecute los comandos con la vercion actual de el paquete y si es de su preferencia subir a una vercion para probar el funcionamiento de la herramienta dch, al final deberiamos tener algo parecido a esto:

```
~/ejemplo-1.0$ dch -v 1.0 "Pruevas"
~/ejemplo-1.0$ dch -a "Entrada de pruevas"
~/ejemplo-1.0$ dch -r "" -D stable

# Archivo changelog

ejemplo (1.0) unstable; urgency=medium

  * Initial release.
  * Pruevas
  * Entrada de pruevas

 -- Danny <danny.mg302@gmail.com>  Thu, 31 Dec 2026 20:20:34 -0500
```

Ahora si podremos compilar y esta es mi parte favorita, abramos una terminal en la raiz de la carpeta de el proyecto y escribiremos el siguiente comando tal cual

```
debuild -us -uc
```

## Compilacion

Si lo hicimos bien, deberiamos de tener una salida como esta:

```
~/ejemplo-1.0$ debuild -us -uc
 dpkg-buildpackage -us -uc -ui
dpkg-buildpackage: información: paquete fuente ejemplo
dpkg-buildpackage: información: versión de las fuentes 1.0
dpkg-buildpackage: información: distribución de las fuentes unstable
dpkg-buildpackage: información: fuentes modificadas por Danny <danny.mg302@gmail.com>
 dpkg-source --before-build .
dpkg-buildpackage: información: arquitectura del sistema amd64
 debian/rules clean
dh clean
   dh_auto_clean
   dh_clean
 dpkg-source -b .
dpkg-source: información: usando el formato de fuente «3.0 (native)»
dpkg-source: información: construyendo ejemplo en ejemplo_1.0.tar.xz
dpkg-source: información: construyendo ejemplo en ejemplo_1.0.dsc
 debian/rules binary
dh binary
   dh_update_autotools_config
   dh_autoreconf
   dh_auto_configure
   dh_auto_build
        make -j4 "INSTALL=install --strip-program=true"
make[1]: se entra en el directorio '/home/danny/ejemplo-1.0'
# Paquete de ejemplo
make[1]: se sale del directorio '/home/danny/ejemplo-1.0'
   dh_auto_test
   create-stamp debian/debhelper-build-stamp
   dh_prep
   dh_auto_install --destdir=debian/ejemplo/
   dh_installdocs
   dh_installchangelogs
   dh_perl
   dh_link
   dh_strip_nondeterminism
   dh_compress
   dh_fixperms
   dh_missing
   dh_dwz -a
   dh_strip -a
   dh_makeshlibs -a
   dh_shlibdeps -a
   dh_installdeb
   dh_gencontrol
dpkg-gencontrol: aviso: campo «Depends» del paquete ejemplo:substitution variable ${shlibs:Depends} used, but is not defined
   dh_md5sums
   dh_builddeb
dpkg-deb: construyendo el paquete `ejemplo' en `../ejemplo_1.0_amd64.deb'.
 dpkg-genbuildinfo -O../ejemplo_1.0_amd64.buildinfo
 dpkg-genchanges -O../ejemplo_1.0_amd64.changes
dpkg-genchanges: información: incluyendo el código fuente completo en la subida
 dpkg-source --after-build .
dpkg-buildpackage: información: subida completa; paquete nativo de Debian (se incluye la fuente completa)
Now running lintian -i -I --color=always ejemplo_1.0_amd64.changes ...
``` 

Al final litian examinara el paquete en busca de que siga con el formato estandar, no se preocupe si le aparecen cosas como estas:

```
dpkg-buildpackage: información: subida completa; paquete nativo de Debian (se incluye la fuente completa)
Now running lintian -i -I --color=always ejemplo_1.0_amd64.changes ...
N:
E: ejemplo: description-synopsis-is-duplicated line 1
N: 
N:   The first line of the extended Description: should not repeat the synopsis
N:   exactly. This indicates that either the synopsis is badly formed or that
N:   the extended description has been wrongly copied and pasted.
N: 
N:   Please refer to The extended description (Section 3.4.2) in the Debian
N:   Policy Manual for details.
N: 
N:   Visibility: error
N:   Show-Always: no
N:   Check: fields/description
N: 
N:
W: ejemplo: no-manual-page [usr/bin/hola]
N: 
N:   Each binary in /usr/bin, /usr/sbin, /bin, /sbin or /usr/games should have
N:   a manual page
N:   
N:   Note that though the man program has the capability to check for several
N:   program names in the NAMES section, each of these programs should have its
N:   own manual page (a symbolic link to the appropriate manual page is
N:   sufficient) because other manual page viewers such as xman or tkman don't
N:   support this.
N:   
N:   If the name of the manual page differs from the binary by case, man may be
N:   able to find it anyway; however, it is still best practice to match the
N:   exact capitalization of the executable in the manual page.
N:   
N:   If the manual pages are provided by another package on which this package
N:   depends, Lintian may not be able to determine that manual pages are
N:   available. In this case, after confirming that all binaries do have manual
N:   pages after this package and its dependencies are installed, please add a
N:   Lintian override.
N: 
N:   Please refer to Manual pages (Section 12.1) in the Debian Policy Manual
N:   for details.
N: 
N:   Visibility: warning
N:   Show-Always: no
N:   Check: documentation/manual
N:   Renamed from: binary-without-manpage
N: 
N:
W: ejemplo source: no-nmu-in-changelog [debian/changelog:1]
N: 
N:   When you NMU a package, that fact should be mentioned on the first line in
N:   the changelog entry. Use the words "NMU" or "Non-maintainer upload" (case
N:   insensitive).
N:   
N:   Maybe you didn't intend this upload to be a NMU, in that case, please
N:   double-check that the most recent entry in the changelog is byte-for-byte
N:   identical to the maintainer or one of the uploaders. If this is a local
N:   package (not intended for Debian), you can suppress this warning by
N:   putting "local" in the version number or "local package" on the first line
N:   of the changelog entry.
N: 
N:   Please refer to Using the DELAYED/ queue (Section 5.11.3) in the Debian
N:   Developer's Reference for details.
N: 
N:   Visibility: warning
N:   Show-Always: no
N:   Check: nmu
N:   Renamed from: changelog-should-mention-nmu
N: 
N:
W: ejemplo source: source-nmu-has-incorrect-version-number 1.0 [debian/changelog:1]
N: 
N:   A source NMU should have a Debian revision of "-x.x" (or "+nmuX" for a
N:   native package). This is to prevent stealing version numbers from the
N:   maintainer.
N:   
N:   Maybe you didn't intend this upload to be a NMU, in that case, please
N:   double-check that the most recent entry in the changelog is byte-for-byte
N:   identical to the maintainer or one of the uploaders. If this is a local
N:   package (not intended for Debian), you can suppress this warning by
N:   putting "local" in the version number or "local package" on the first line
N:   of the changelog entry.
N: 
N:   Please refer to NMUs and debian/changelog (Section 5.11.2) in the Debian
N:   Developer's Reference for details.
N: 
N:   Visibility: warning
N:   Show-Always: no
N:   Check: nmu
N: 
N:
I: ejemplo: extended-description-is-probably-too-short
N: 
N:   The extended description (the lines after the first line of the
N:   "Description:" field) is only one or two lines long. The extended
N:   description should provide a user with enough information to decide
N:   whether they want to install this package, what it contains, and how it
N:   compares to similar packages. One or two lines is normally not enough to
N:   do this.
N: 
N:   Please refer to General guidelines for package descriptions (Section
N:   6.2.1) in the Debian Developer's Reference and The long description
N:   (Section 6.2.3) in the Debian Developer's Reference for details.
N: 
N:   Visibility: info
N:   Show-Always: no
N:   Check: fields/description
N: 
Finished running lintian.

```

Ya que es normal y son advertencias de litian, estas advertencias podemos ignorarlas por el momento pero si lo desea puede tratar de arreglarlas por usted mismo, hay describe que problema es y puede revisar como arreglarlo. Ejecutado el comanod, el paquete .deb estara en la carpeta anterior a la carpeta en la que tenemos el proyecto:

```
~/ejemplo-1.0$ ls ..
Descargas   ejemplo-1.0              ejemplo_1.0_amd64.buildinfo  ejemplo_1.0_amd64.deb  ejemplo_1.0.tar.xz  Imágenes  Plantillas  Vídeos
Documentos  ejemplo_1.0_amd64.build  ejemplo_1.0_amd64.changes    ejemplo_1.0.dsc        Escritorio          Música    Público
```

Esto en mi caso, **PERO ESPERE AUN NO INSTALE EL .DEB** antes que nada hagamos una simulacion, esto es una practica buena de tomar a la hora de crear paquetes .deb, usaremos el siguiente comando 

```
~/ejemplo-1.0$ cd ..
~$ apt install -s ./ejemplo_1.0_amd64.deb
NOTA: ¡Esto es sólo una simulación!
      apt necesita privilegios de administrador para la ejecución real.
      Tenga también en cuenta que se han desactivado los bloqueos,
      ¡no dependa la situación real actual de la relevancia de esto!

Nota, seleccionando «ejemplo» en lugar de «./ejemplo_1.0_amd64.deb»
Installing:
  ejemplo

Summary:
  Upgrading: 0, Installing: 1, Removing: 0, Not Upgrading: 0
Inst ejemplo (1.0 local-deb [amd64])
Conf ejemplo (1.0 local-deb [amd64])
```

Una ves echo esto y viendo que no hay ningun error o problema, ahora si procederemos a instalar el paquete con `sudo apt install ./ejemplo_1.0_all.deb` y ejecutamos `hola` en la terminal, nos deberia aparecer algo asi:

```
~$ hola
hola
```

Y listo tenemos nuestro primer paquete deb que imprime hola, ahora para seguir la otra parte de el tutorial vamos a [La creacion de un proyecto Kirigami y compilacion como DEB](tutos/kirigami)
