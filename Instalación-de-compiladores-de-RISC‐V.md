<p align=justify>A continuación se detalla el proceso de instalación de los compiladores para RISC-V. Los compiladores consisten en la cadena de herramientas de GNU (GNU Toolchain) con arquitectura objetivo RISC-V. Con el fin de orientar la cadena de desarrollo a la implementación de PicoRV32, únicamente se va a utilizar la cadena de desarrollo para la arquitectura RV32I. No obstante, el proceso de instalación para otras arquitecturas es similar.</p>

## Requerimientos previos

<p align=justify>Para instalar los compiladores es necesario un computador con alguna distribución de Linux (preferiblemente Ubuntu 16.04) y al menos 10GB de espacio libre en el disco duro. Si el computador se va a usar en conjunto con Windows, la mejor opción es instalar Ubuntu 16.04 en una partición del disco duro.</p>

## Procedimiento

<p align=justify>En primer lugar, se van a instalar los prerrequisitos de las herramientas. Para instalar los prerrequisitos, se debe ejecutar la siguiente línea en la consola: </p>

 ```
    $ sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev
```

<p align=justify>Posteriormente se clona el <a href="https://github.com/riscv/riscv-gnu-toolchain">repositorio</a> de las herramientas de RISC-V. Para clonar el repositorio, escribir la siguiente línea:</p>

```
    $ git clone https://github.com/riscv/riscv-gnu-toolchain.git riscv-gnu-toolchain-rv32i
    $ cd riscv-gnu-toolchain-rv32i
    $ git checkout 411d134
    $ git submodule update --init --recursive
```
<p align=justify>Una vez se haya completado la descarga del repositorio (la cual puede tomar unos minutos), se procede a instalar las herramientas de RISC-V en el computador. Dado que en el curso usaremos un sistema que corre las especificaciones RV32I de RISC-V, debemos instalar las herramientas destinadas a dicha arquitectura.</p>
 
```
    $ mkdir build
    $ cd build
    $ ../configure --with-arch=rv32i --prefix=/opt/riscv32i
    $ make -j$(nproc)
```
<p align=justify>Finalmente, para poder hacer uso de las herramientas de RISC-V es necesario agregar la carpeta con los archivos binarios a la variable de entorno PATH del sistema operativo. De esta manera, se podrá ejecutar cualquier binario sin necesidad de acceder a la carpeta. Para agregar la carpeta a la variable de entorno, se debe ejecutar:</p>

```
    $ export PATH=$PATH:/opt/riscv32i/bin
```

<p align=justify>Con el proceso realizado anteriormente ya se dispone de los compiladores de RISC-V instalados en el sistema operativo.</p>

## Referencias
Referencias adicionales se listan a continuación:
* <a href="https://github.com/riscv/riscv-gnu-toolchain">Repositorio</a> con la cadena de herramientas de GNU para RISC-V. Dentro del archivo README del repositorio se indica cómo instalar el toolchain con otras arquitecturas objetivo.