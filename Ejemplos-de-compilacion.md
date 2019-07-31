<p align="justify">En este tutorial se presenta la compilación y posterior revisión del lenguaje ensamblador equivalente en conjunto con el lenguaje máquina de un programa que genera los diez primeros números de la secuencia de Fibonacci. El objetivo de este tutorial es revisar a profundidad tanto el ensamblador como el lenguaje máquina de RISC-V. Como parte del desarrollo de este tutorial se va a realizar la conversión de una instrucción de ensamblador de RISC-V a su equivalente en lenguaje máquina.</p>

## Requerimientos previos
<p align="justify">Para el desarrollo de este tutorial, se espera que el usuario haya realizado el proceso de <a href="">instalación</a> de los compiladores de RISC-V. Por otra parte, se espera que el usuario haya tenido experiencia en el uso de los <a href="">compiladores de GNU</a>, así como con la consola de una distribución de Linux.</p>

## Procedimiento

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

````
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
````

## Referencias