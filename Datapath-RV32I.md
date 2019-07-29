En esta página se presenta el enunciado del primer proyecto del curso de Arquitectura de Sistemas Digitales de la Universidad de Los Andes. Todos los detalles relacionados con el proyecto están incluidos en esta página, y esta constituye la única fuente oficial del proyecto.

## Objetivo
Desarrollar un datapath compatible con el conjunto de instrucciones RISC-V e implementarlo en la FPGA DE0-NANO de Intel.

## Especificaciones
El datapath desarrollado debe cumplir con las siguientes especificaciones:

* El datapath debe soportar la especificación I del conjunto de instrucción RISC-V. No hay una preferencia sobre si se trabaja con la versión de 64 bits o de 32 bits. Los estudiantes deben revisar la especificación, y son responsables de la compatibilidad de su datapath con el conjunto de instrucción.

* El datapath deberá ejecutar un algoritmo que genere los números de la secuencia de Fibonacci y ser visualizado en los LEDs de la FPGA. Para ello, los estudiantes estarán encargados de seleccionar qué instrucciones de la especificación I estarán soportadas por su datapath. Por otra parte, los estudiantes son responsables del desarrollo del algoritmo y su conversión al lenguaje máquina correspondiente.

* El datapath debe ser presentado en conjunto con la evidencia de un proceso de diseño. Los estudiantes son responsables de justificar las decisiones de diseño del datapath. Para el proceso de diseño e implementación se cuenta con cuatro semanas contadas a partir de la asignación del proyecto. La matriz de evaluación será presentada una semana antes de la fecha de entrega.

## Entregables
Los entregables para este proyecto son los siguientes:

* Informe de diseño en el cual se evidencie el planteamiento de la microarquitectura del datapath. Dentro del informe se debe realizar la justificación de las decisiones de diseño. Adicionalmente, se debe presentar el algoritmo con el cual se van a generar los números de la secuencia de Fibonacci y su respectiva conversión a lenguaje máquina.

* Implementación del datapath en el lenguaje de descripción de hardware Verilog. La implementación debe realizarse sobre la FPGA DE0-NANO y los números deben ser visualizados en los LEDs de la tarjeta.

## Información relevante
Algunas fuentes que pueden ser útiles para el desarrollo de este proyecto son listadas a continuación:

* Capítulo 4 de [Computer Organization and Design RISC-V Edition: The Hardware Software Interface](https://riscv.org/risc-v-books/)

* Capítulo 2 y Apéndice A de [Guía Práctica de RISC-V: El Atlas de una Arquitectura Abierta](http://www.riscvbook.com/spanish/guia-practica-de-risc-v-1.0.5.pdf)

* Capítulo 2 de [The RISC-V Instruction Set Manual Volume I: Unprivileged ISA](https://riscv.org/specifications/)

## Referencias 
Referencias adicionales pueden ser consultadas en las siguientes fuentes:

* Capítulo 1 de [RI5CY User Manual](https://www.pulp-platform.org/docs/ri5cy_user_manual.pdf)

* [Berkeley Out of Order Machine (BOOM) Pipeline](https://docs.boom-core.org/en/latest/sections/intro-overview/boom-pipeline.html)
