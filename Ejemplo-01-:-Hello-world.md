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
1. Comenta la llamada a `MPI_Init`. ¿Qué ocurre?
1. Sobre el código original, comenta la llamada a `MPI_Finalize`. ¿Qué ocurre?