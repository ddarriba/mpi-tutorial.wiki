El primer ejemplo es un Hello World hecho con MPI. Aprenderemos lo siguiente:

* La estructura básica de cualquier programa MPI.
* Compilar y ejecutar aplicaciones paralelas con MPI.
* De forma básica, cómo se comportan los procesos al ejecutarse en paralelo.

Para compilar el ejemplo, lo haremos con la siguiente instrucción:

```mpicc -Wall -o bin/01_hello-world src/01_hello-world.c```

## Ejercicios

1. Ejecuta el programa varias veces con 10 procesos. 
   Observarás que el orden en que cada proceso imprime su saludo es diferente cada vez. 
   ¿Por qué crees que ocurre esto?
2. Comenta la llamada a `MPI_Init`. ¿Qué ocurre?
3. Sobre el código original, comenta la llamada a `MPI_Finalize`. ¿Qué ocurre?
4. Descomenta nuevamente la llamada a `MPI_Finalize` pero sitúala **por encima** del `printf`.
   ¿Qué comportamiento esperarías? ¿Qué ha ocurrido?


## Explicaciones

1. Los procesos se ejecutan totalmente en paralelo e independientes entre sí.
   Por lo tanto, cada uno imprimirá su saludo cuando ejecute esa línea,
   y no podemos determinar el orden en que lo harán.
2. Como no hemos iniciado el entorno MPI que permite conectar a los procesos entre sí,
   cualquier llamada a una función de MPI fallará.
3. En cuanto un proceso termina la ejecución, al no haber salido del entorno MPI, matará al resto.
   Por tanto, aquellos procesos que no hayan llegado a ejecutar el `printf` terminarán la ejecución sin mostrar nada por pantalla.
4. Una vez que se ejecuta la llamada a `MPI_Finalize` los procesos dejan de estar conectados entre sí.
   Cada uno mantiene los valores de su rango y número de procesos porque no los hemos cambiado en ningún momento
   pero podrán terminar la ejecución sin que ello influya para nada en el resto.
   Eso sí, si una vez ejecutado `MPI_Finalize` intentamos realizar una llamada a otra función de MPI,
   se producirá un error similar al del caso 2.