## Compilación

Para compilar un programa MPI lo haremos con la siguiente instrucción:

```mpicc -Wall -o fichero_ejecutable fichero_fuente.c```

`mpicc` es un script que por debajo utiliza un compilador de c.
Típicamente, `gcc` en linux y `clang` en OS X.
Podemos ver el contenido de este script ejecutando:

```more /usr/bin/mpicc```

Dentro de ese script, la variable `CC` es la que contiene el compilador de C utilizado (por ejemplo, `CC=gcc`).
Por lo tanto, los argumentos que podremos utilizar al compilar con `mpicc` son los mismos que podemos utilizar con `gcc`, `clang`, o el compilador subyacente.

Como recomendación, compilaremos siempre utilizando el flag `-Wall` para activar los warnings.
De este modo podremos corregir pequeños errores potenciales que nos podrían dar algún que otro dolor de cabeza.
Si queremos ser más puristas, podemos incluso utilizar los flags `-Wpedantic` o `-Weverything` (este último sólo si por debajo de `mpicc` estamos utilizando `clang`.

## Ejecución

Para ejecutar utilizaremos `mpirun` de la siguiente forma:

```mpirun [ARGUMENTOS_DE_MPIRUN] ./fichero_binario [ARGUMENTOS_DEL_PROGRAMA]```

Como véis, tenemos por un lado los argumentos de `mpirun`, y por otro los argumentos de nuestro programa.
la lista de argumentos admitidos por `mpirun` se pueden ver en su página de manual, ejecutando `man mpirun`,
pero el único que nos interesa por ahora es `-n` (o `-np` ya que son sinónimos).
`-n` sirve para especificar el número de procesos que queremos ejecutar en paralelo.

Los argumentos del programa son aquellos a los que accedemos desde nuestro código usando las variables que normalmente
denominamos `argc` y `argv`.

Entonces, típicamente ejecutaremos un programa paralelo de la siguiente forma:

```mpirun -n NUM_PROCESOS ./fichero_binario [ARGUMENTOS]

