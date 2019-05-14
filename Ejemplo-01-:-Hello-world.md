El primer ejemplo es un Hello World hecho con MPI. Aprenderemos lo siguiente:

* La estructura básica de cualquier programa MPI.
* Compilar y ejecutar aplicaciones paralelas con MPI.
* De forma básica, cómo se comportan los procesos al ejecutarse en paralelo.

Para compilar el ejemplo, lo haremos con la siguiente instrucción:

```mpicc -Wall -o bin/01_hello-world src/01_hello-world.c```

`mpicc` es un script que por debajo utiliza un compilador de c.
Típicamente, `gcc` en linux y `clang` en OS X.
Podemos ver el contenido de este script ejecutando:

```more /usr/bin/mpicc```

Dentro de ese script, la variable `CC` es la que contiene el compilador de C utilizado (por ejemplo, `CC=gcc`).
Por lo tanto, los argumentos que podremos utilizar al compilar con `mpicc` son los mismos que podemos utilizar con `gcc`, `clang`, o el compilador subyacente.

Como recomendación, compilaremos siempre utilizando el flag `-Wall` para activar los warnings.
De este modo podremos corregir pequeños errores potenciales que nos podrían dar algún que otro dolor de cabeza.
Si queremos ser más puristas, podemos incluso utilizar los flags `-Wpedantic` o `-Weverything` (este último sólo si por debajo de `mpicc` estamos utilizando `clang`.