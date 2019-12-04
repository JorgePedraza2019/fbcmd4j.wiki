--------------------------------------------------------------------------------------------------------------------------

**Descarga de Visual Studio Code**

* Se ingresa a la página **www.code.visualstudio.com/docs/?dv=win** y se descarga el archivo de instalación para Windows.
* Una vez terminado de descargarse el archivo de instalación, este se abrirá para continuar con la instalación del IDE.
* Se les da clic a las opciones “siguiente” hasta que se termine de instalar.

--------------------------------------------------------------------------------------------------------------------------

**Descarga de Git Bash**

* Se ingresa a la liga **https://git-scm.com/downloads/win**
* Se abre el instalador y se da “next” a todos los pasos.
* Se espera a que termine su instalación.
* Se le da clic a la opción “Finish”.

--------------------------------------------------------------------------------------------------------------------------

**Descarga de Gradle**

* Se ingresa a la página **https://gradle.org/install/**
* Se le da clic en Binary Only y se descarga en automático el archivo.

Antes de usar el comando “gradle build” y “gradle run”, se tuvo que seguir el siguiente procedimiento para configurar bien los archivos instalados:

* En el explorador de archivos ingresamos a “este equipo” y se crea una carpeta en el disco local (en muchas ocasiones es el C:) cuyo nombre es Gradle.
* Después se ubica el archivo comprimido descargado en “descargas” y se extrae el archivo.
* Entramos dentro de la carpeta extraída y copiamos todas las carpetas internas y cortamos los archivos. 
* Pegamos los archivos en la carpeta creada “Gradle” del disco local C:
* Después ingresamos a “Este equipo”, “propiedades”.
* Ingresamos a “Configuración avanzada del sistema”.
* Ingresamos a “Variables de entorno”.
* Damos doble clic a “Path” dentro de “variables de usuario” para informática.
* Copiamos la ubicación “C:\Gradle\bin”, puede depender de la variable del disco local (en mi ocasión es el C:).
* Creamos una variable con dicha ubicación y damos en aceptar.
* Ahora ingresamos a la variable “Path” dentro de las “variables del sistema” y se crea otra variable con la ubicación de “C:\Gradle\bin”. 
* Se abre Git Bash y se ingresa el comando Gradle -v para confirmar que la instalación haya sido exitosa.
* Finalmente, ya se podrá utilizar los comando “gradle build” para compilar y “gradle run” para ejecutar.

-----------------------------------------------------------------------------------------------------------------------

**Descarga de Postman**

* Se ingresa a la página **https://www.getpostman.com/** y se le da clic al botón descargar.
* En la instalación se le da clic a “siguiente” hasta que se instale correctamente el programa.

------------------------------------------------------------------------------------------------------------------------
