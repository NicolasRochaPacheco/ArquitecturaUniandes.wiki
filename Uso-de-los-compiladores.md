<p align="justify">En este tutorial se presenta el uso de los compiladores de GNU para RISC-V. El objetivo de este tutorial es ilustrar el proceso de compilación de un programa escrito en lenguaje C. El tutorial abarca la generación de los archivos de objetos y el proceso para obtener el lenguaje máquina correspondiente al programa.</p>

## Requerimientos previos
<p align="justify">Para el desarrollo de este tutorial es necesario tener instalado el toolchain de RISC-V en el computador que sea utilizado. El proceso de instalación corresponde al anterior <a href="https://github.com/NicolasRochaPacheco/ArquitecturaUniandes/wiki/Instalaci%C3%B3n-de-compiladores-de-RISC%E2%80%90V">tutorial</a>.

## Procedimiento
<p align="justify">Con el fin de ilustrar el proceso de compilación, todos los pasos indicados a continuación van a ser desarrollados para las arquitecturas <b>x86</b> y <b>RISC-V</b>. De esta manera, se pretende hacer énfasis en el correcto funcionamiento de las herramientas a la vez que se señalan diferencias entre las dos arquitecturas. Ahora, el programa que será compilado corresponde a <i>"Hola mundo!"</i>. Para generar el archivo fuente del programa se deben ejecutar los siguientes comandos en la consola del sistema operativo:</p>

```
    $ mkdir ~/arqUniandes
    $ cd ~/arqUniandes
    $ mkdir build
    $ cd build
    $ mkdir x86
    $ mkdir RV32I
    $ cd ..
    $ mkdir source
    $ cd source
    $ touch main.c
```

<p align="justify">Los pasos anteriores crean una carpeta en el home del sistema operativo con el nombre <i>arqUniandes</i> dentro de la cual se crean dos carpetas adicionales: <i>source</i> y <i>build</i>. La primera carpeta estará destinada a almacenar los archivos fuentes de los programas. Por otra parte, la segunda carpeta tendrá como objetivo almacenar los archivos generados durante la compilación. De hecho, como se va a compilar el programa a dos arquitecturas distintas, la carpeta <i>build</i> tiene dos subcarpetas: <i>x86</i> y <i>RV32I</i>. Finalmente, en la carpeta <i>source</i> se crea un archivo fuente para el programa en C.</p>

## Referencias