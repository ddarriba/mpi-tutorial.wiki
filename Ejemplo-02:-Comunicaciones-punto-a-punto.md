El ejemplo 2 introduce las comunicaciones punto a punto. Aprenderemos lo siguiente:

* Conceptos básicos de interacción entre procesos.
* Envío y recepción de mensajes entre un par de procesos (funciones `MPI_Send` y `MPI_Recv`).

A partir de este ejemplo debemos conocer bien lo que es un puntero en lenguaje C.
Es importante diferenciar si una variable contiene un dato (por ejemplo aquellas variables que hemos declarado como `int var;`, `float var;`, etc.) o si contiene una dirección de memoria (por ejemplo `float * vector;` o `int matrix[M][N];`).

Las funciones introducidas en este ejemplo son las siguientes:

```
int MPI_Send(const void *buf, int count, MPI_Datatype datatype, int dest, int tag, MPI_Comm comm)
int MPI_Recv(void *buf, int count, MPI_Datatype datatype, int source, int tag, MPI_Comm comm, MPI_Status *status)
```

Los parámetros que encontramos en los mensajes punto a punto son los siguientes:
* **void * buffer** (de entrada o salida). Es un puntero al origen del buffer que contiene los datos que se enviarán, en el caso de `MPI_Send`, o del buffer en el que se almacenarán los datos en el caso de `MPI_Recv`.
* **int count**. Es el número de elementos que se van a enviar o recibir.
* **MPI_Datatype datatype**. Es el tipo de dato de los elementos que se envían/reciben. Los tipos de datos MPI que utilizaremos son análogos a los tipos básicos (`MPI_INT`, `MPI_FLOAT`, `MPI_DOUBLE`, etc).
* **int source/dest**. Es el proceso al que se le manda o del que se recibe un mensaje. Es decir, el otro punto de la comunicación.
* **int tag**. Es un identificador arbitrario del mensaje. Cuando se envía un mensaje indicando un _tag_ concreto, el proceso receptor debe indicar el mismo _tag_ para recibir el mensaje correctamente.
* **MPI_Status * status**. Es un parámetro de salida. `MPI_Status` es una estructura que contiene información sobre el mensaje recibido: quién lo ha enviado y cuál es el tag entre otra información.

Observad que tanto `MPI_Send` como `MPI_Recv` devuelven un número entero (`int`).
En general todas las funciones de MPI devuelven un `int`, que tendrá el valor `MPI_SUCCESS` si la función se ha ejecutado correctamente. 
En caso contrario, devolverá un código de error específico para lo que ha ocurrido, como por ejemplo `MPI_ERR_ROOT`, `MPI_ERR_TYPE`, etc.
Por eso, en un código bien construido deberíamos realizar las llamadas a MPI de la siguiente forma:
```
if ((retval = MPI_Send(...)) != MPI_SUCCESS)
{
  // gestionar el error en función de retval
}
```
Para compilar el ejemplo, lo haremos con la siguiente instrucción:

```mpicc -Wall -o bin/02_point-to-point src/02_point-to-point.c```

## Ejercicios


## Explicación
