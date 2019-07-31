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
    $ cd ..
```

<p align="justify">Los pasos anteriores crean una carpeta en el home del sistema operativo con el nombre <i>arqUniandes</i> dentro de la cual se crean dos carpetas adicionales: <i>source</i> y <i>build</i>. La primera carpeta estará destinada a almacenar los archivos fuentes de los programas. Por otra parte, la segunda carpeta tendrá como objetivo almacenar los archivos generados durante la compilación. De hecho, como se va a compilar el programa a dos arquitecturas distintas, la carpeta <i>build</i> tiene dos subcarpetas: <i>x86</i> y <i>RV32I</i>. Finalmente, en la carpeta <i>source</i> se crea un archivo fuente para el programa en C. Para escribir el código fuente es necesario ejecutar:</p>

```
    $ gedit source/main.c
```

Con el anterior comando se abrirá un editor de texto en el cual se debe copiar y pegar el siguiente código:

```
    #include <stdio.h>

    int main(){
        printf("Hola mundo!\n");
        return 0;
    }
```

<p align="justify">Tras efectuar las anteriores instrucciones ya se debe disponer de un archivo con el código fuente del programa <i>"Hola mundo!</i> en lenguaje C, dentro de la carpeta <i>source</i>. Con el archivo fuente se procede a realizar la compilación para las dos arquitecturas, siendo la primera arquitectura <b>x86</b>:</p>

```
    $ gcc -o build/x86/hello source/main.c
```

<p align="justify">Con el comando anterior, se obtiene un archivo de objetos (<i>hello</i>) en la carpeta <i>build/x86</i>. Este archivo de objetos es ejecutable debido a que fue compilado para la misma arquitectura en la cual se está ejecutando el sistema operativo. Para ejecutar el programa se debe ingresar lo siguiente:</p>

```
    $ ./build/x86/hello
```

La consola debería imprimir:

```
    Hola mundo!
```

<p align="justify">Ahora se va a realizar el proceso de compilación para la arquitectura <b>RV32I</b>, es decir, para RISC-V de 32 bits, con soporte de la especificación I únicamente. El proceso es el siguiente:</p>

```
    $ riscv32-unknown-elf-gcc -o build/RV32I/hello source/main.c
```

<p align="justify">Al igual que en <b>x86</b>, se ha creado un archivo de objetos en la carpeta de <i>RV32I</i>. Sin embargo, al ser lenguaje máquina diferente al soportado por el sistema operativo, el programa no podrá ser ejecutado. Para revisar las diferencias entre los dos archivos de objetos se procede a extraer el lenguaje ensamblador de estos. En primer lugar se extrae el de <b>x86</b>:</p>

```
    $ touch build/x86/hello_d.txt
    $ objdump -d build/x86/hello > build/x86/hello_d.txt
```

<p align="justify">Tras ejecutar el comando, el equivalente en lenguaje ensamblador quedará almacenado en el archivo de texto <i>hello_d.txt</i>. Para revisar el contenido del archivo se debe ejecutar el siguiente comando:</p>

```
    $ nano build/x86/hello_d.txt
```

El mismo proceso puede ser llevado a cabo para <i>RV32I</i>:

```
    $ touch build/RV32I/hello_d.txt
    $ riscv32-unknown-elf-objdump -d build/RV32I/hello > build/RV32I/hello_d.txt
```

Tan solo basta con revisar el archivo de texto dentro de la carpeta correspondiente:

```
    $ nano build/RV32I/hello_d.txt
```

<p align="justify">El anterior procedimiento permite revisar el lenguaje ensamblador de todo el programa ya compilado. En otras palabras, el código ensamblador que se obtuvo no corresponde al programa únicamente, sino que incluye las librerías que son utilizadas. Si se busca obtener el código ensamblador únicamente del programa se debe realizar el siguiente procedimiento. Para <b>x86</b> es:</p>

```
    $ touch build/x86/main.asm
    $ gcc -S build/x86/main.asm source/main.c
```

<p align="justify">Dentro del archivo <i>main.asm</i> se podrá revisar el código ensamblador únicamente del programa. De igual modo, se puede generar el código ensamblador de <i>RV32I</i>:</p>

```
    $ touch build/RV32I/main.asm
    $ riscv32-unknown-elf-gcc -S build/RV32I/main.asm source/main.c
```

<p align="justify">El archivo <i>main.asm</i> tendrá el código en ensamblador equivalente al <i>"Hola mundo!</i> escrito en lenguaje C.</p>

## Referencias
Referencias adicionales se listan a continuación:
* <p align="justify">Manual de uso de GCC. El documento puede ser revisado en el siguiente <a href="https://gcc.gnu.org/onlinedocs/gcc-9.1.0/gcc.pdf">enlace</a>.</p>