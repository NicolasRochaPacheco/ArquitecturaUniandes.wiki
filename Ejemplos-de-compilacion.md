<p align="justify">En este tutorial se presenta la compilación y posterior revisión del lenguaje ensamblador equivalente en conjunto con el lenguaje máquina de un programa que genera los diez primeros números de la secuencia de Fibonacci. El objetivo de este tutorial es revisar a profundidad tanto el ensamblador como el lenguaje máquina de RISC-V. Como parte del desarrollo de este tutorial se va a realizar la conversión de una instrucción de ensamblador de RISC-V a su equivalente en lenguaje máquina.</p>

## Requerimientos previos
<p align="justify">Para el desarrollo de este tutorial, se espera que el usuario haya realizado el proceso de <a href="">instalación</a> de los compiladores de RISC-V. Por otra parte, se espera que el usuario haya tenido experiencia en el uso de los <a href="">compiladores de GNU</a> debido a que a lo largo del tutorial se van a obviar los comandos de consola dedicados a compilar u obtener lenguaje ensamblador. Finalmente, se espera que el usuario conozca cómo utilizar la consola de una distribución de Linux.</p>

## Procedimiento
<p align="justify">En primer lugar, para este tutorial se va a usar el siguiente programa, en el cual se generan los diez primeros números de la secuencia de Fibonacci. La versión que se indica a continuación permite que al ser compilada se impriman dichos números en la consola:</p>

````
    #include <stdio.h>

    int main()
    {
        int x0, x1, x2;

        x0 = 0;
        x1 = 1;
    
        printf("%d \n", x0);
        printf("%d \n", x1);
    
        for(int i=0; i<8; i++){
            x2 = x0 + x1;
            x0 = x1;
            x1 = x2;

            printf("%d \n", x2);
        }

        return 0;
    }
````
<p align="justify">Cuando se compila el programa indicado anteriormente, se obtiene la siguiente salida en la consola:</p>

```
    0 
    1 
    1 
    2 
    3 
    5 
    8 
    13 
    21 
    34 
```
<p align="justify">Sin embargo, debido a que para imprimir en consola se requiere enlazar una librería de C (stdio), el algoritmo será utilizado sin ninguna clase de impresión. A continuación se presenta el programa que se va a trabajar:</p>

```
    int main()
    {
        int x0, x1, x2;

        x0 = 0;
        x1 = 1;

        for(int i=0; i<8; i++){
            x2 = x0 + x1;
            x0 = x1;
            x1 = x2;
        }

        return 0;
    }
```
<p align="justify">En primer lugar, se va a generar el lenguaje en código ensamblador del programa. El lenguaje ensamblador del programa que genera la secuencia de Fibonacci es adjuntado a continuación:</p>

```
        .file	"main.c"
        .option nopic
        .text
        .align	2
        .globl	main
        .type	main, @function
    main:
        addi	sp,sp,-32
        sw	s0,28(sp)
        addi	s0,sp,32
        sw	zero,-20(s0)
        li	a5,1
        sw	a5,-24(s0)
        sw	zero,-28(s0)
        j	.L2
    .L3:
        lw	a4,-20(s0)
        lw	a5,-24(s0)
        add	a5,a4,a5
        sw	a5,-32(s0)
        lw	a5,-24(s0)
        sw	a5,-20(s0)
        lw	a5,-32(s0)
        sw	a5,-24(s0)
        lw	a5,-28(s0)
        addi	a5,a5,1
        sw	a5,-28(s0)
    .L2:
        lw	a4,-28(s0)
        li	a5,7
        ble	a4,a5,.L3
        li	a5,0
        mv	a0,a5
        lw	s0,28(sp)
        addi	sp,sp,32
        jr	ra
        .size	main, .-main
        .ident	"GCC: (GNU) 8.2.0"
```
<p align="justify">Una de las instrucciones que llaman la atención después de analizar el código ensamblador obtenido del compilador corresponde a la instrucción <i>mv</i>. La instrucción <i>mv</i> no corresponde directamente a una de las instrucciones de RISC-V, sino que es una pseudoinstrucción. Con el fin de obtener el código ensamblador en instrucciones puras de RISC-V es necesario obtener el ensamblador del archivo de objetos:</p>

```
    $ riscv32-unknown-elf-objdump -d -M no-aliases build/RV32I/hello
```
<p align="justify">En el comando de consola anterior se incluye la opción <i>-M no-aliases</i>, la cual convierte las pseudoinstrucciones en instrucciones. Si se analiza la salida de este comando, que puede ser direccionado a un archivo de texto, se puede revisar la etiqueta <i><main></i>. La etiqueta <i>main</i> corresponde a las instrucciones del programa que genera la secuencia de Fibonacci:</p>

```
    0001019c <main>:
       1019c:	fe010113          	addi	sp,sp,-32
       101a0:	00812e23          	sw	s0,28(sp)
       101a4:	02010413          	addi	s0,sp,32
       101a8:	fe042623          	sw	zero,-20(s0)
       101ac:	00100793          	addi	a5,zero,1
       101b0:	fef42423          	sw	a5,-24(s0)
       101b4:	fe042223          	sw	zero,-28(s0)
       101b8:	0300006f          	jal	zero,101e8 <main+0x4c>
       101bc:	fec42703          	lw	a4,-20(s0)
       101c0:	fe842783          	lw	a5,-24(s0)
       101c4:	00f707b3          	add	a5,a4,a5
       101c8:	fef42023          	sw	a5,-32(s0)
       101cc:	fe842783          	lw	a5,-24(s0)
       101d0:	fef42623          	sw	a5,-20(s0)
       101d4:	fe042783          	lw	a5,-32(s0)
       101d8:	fef42423          	sw	a5,-24(s0)
       101dc:	fe442783          	lw	a5,-28(s0)
       101e0:	00178793          	addi	a5,a5,1
       101e4:	fef42223          	sw	a5,-28(s0)
       101e8:	fe442703          	lw	a4,-28(s0)
       101ec:	00700793          	addi	a5,zero,7
       101f0:	fce7d6e3          	bge	a5,a4,101bc <main+0x20>
       101f4:	00000793          	addi	a5,zero,0
       101f8:	00078513          	addi	a0,a5,0
       101fc:	01c12403          	lw	s0,28(sp)
       10200:	02010113          	addi	sp,sp,32
       10204:	00008067          	jalr	zero,0(ra) # 10188 <frame_dummy+0x20>
```

<p align="justify">Del fragmento de código anterior es importante resaltar tres condiciones: el uso de direcciones absolutas en los saltos, el incremento de las direcciones de las instrucciones en cuatro unidades, y la traducción del lenguaje ensamblador al lenguaje máquina. En primer lugar, vale la pena notar como las etiquetas <i></i> y <i></i> fueron reemplazadas por las direcciones de las instrucciones de entrada de los saltos. En segundo lugar, cabe resaltar como las direcciones de las instrucciones aumentan para apuntar a conjuntos de cuatro bytes. Esta es una característica de RISC-V en la que todas las instrucciones utilizan 32 bits. Finalmente, dentro del formato de código que se obtuvo, se relaciona el lenguaje máquina con cada instrucción de ensamblador.</p>

## Referencias
Referencias adicionales se listan a continuación:
* <p align="justify"><a href="https://github.com/riscv/riscv-opcodes/blob/master/opcodes">Archivo</a> en el cual se indica cómo traducir instrucciones de ensamblador de RISC-V a lenguaje máquina.</p>