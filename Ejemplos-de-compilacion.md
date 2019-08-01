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
     	    .text
 	    .align	2
	    .globl	main
	    .type	main, @function
    main:
	    add	sp,sp,-32
   	    sw	s0,28(sp)
	    add	s0,sp,32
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
	    add	a5,a5,1
	    sw	a5,-28(s0)
     .L2:
	    lw	a4,-28(s0)
	    li	a5,7
	    ble	a4,a5,.L3
	    li	a5,0
	    mv	a0,a5
	    lw	s0,28(sp)
	    add	sp,sp,32
	    jr	ra
	    .size	main, .-main
	    .ident	"GCC: (GNU) 5.2.0"

```

## Referencias