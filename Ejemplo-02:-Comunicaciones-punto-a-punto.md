El ejemplo 2 introduce las comunicaciones punto a punto. Aprenderemos lo siguiente:

* Conceptos básicos de interacción entre procesos.
* Envío y recepción de mensajes entre un par de procesos (funciones `MPI_Send` y `MPI_Recv`).

A partir de este ejemplo debemos conocer bien lo que es un puntero.
Es decir, diferenciar si una variable contiene un dato (por ejemplo aquellas variables que hemos declarado como `int var;`, `float var;`, etc.) o si contiene una dirección de memoria (por ejemplo `float * vector;` o `int matrix[M][N];`).

Para compilar el ejemplo, lo haremos con la siguiente instrucción:

```mpicc -Wall -o bin/02_point-to-point src/02_point-to-point.c```

## Ejercicios


## Explicación
