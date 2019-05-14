## Consideraciones generales

Existen múltiples implementaciones de MPI.
Cada una de ellas proporciona su propio "compilador" (mpicc) y su propio comando de ejecución (mpirun/mpiexec).
En la siguiente sección comprenderás por qué escribo "compilador" entre comillas.

Las implementaciones más habituales de código abierto son **OpenMPI** y **MPICH**,
aunque es frecuente utilizar implementaciones propietarias optimizadas para un hardware concreto: IntelMPI, HPMPI, etc.

Para este tutorial nos servirá cualquier implementación,
pero es **muy importante** que tanto `mpicc` como `mpirun` pertenezcan a la misma implementación.
Aunque esto pueda parecer obvio, es relativamente frecuente que si se instalan 2 implementaciones de MPI (por ejemplo, MPICH y OpenMPI), `mpicc` se enlace con una de ellas mientras que `mpirun` lo hace con la otra.
En este caso, muchas veces no producirá un error explícito a la hora de ejecutar,
pero sí que observaremos un comportamiento anómalo.
Por ejemplo, que al ejecutar un Hello World se ejecuten tantos procesos como hemos solicitado,
pero todos ellos indiquen que tienen rango 0.

En Linux, cada implementación de MPI instala sus comandos con el nombre propio de la implementación.
Por ejemplo, MPICH crea los comandos `mpicc.mpich` y `mpirun.mpich`.
`mpicc` y `mpirun` en el fondo solo son enlaces simbólicos a una de las implementaciones.
Podemos verlo ejecutando:

```
$ namei /usr/bin/mpicc
$ namei /usr/bin/mpirun
```

## Compilación

Para compilar un programa MPI lo haremos con la siguiente instrucción:

```$ mpicc -Wall -o fichero_ejecutable fichero_fuente.c```

`mpicc` no es un compilador en sí, sino que es un script o wrapper que por debajo utiliza un compilador de c.
Típicamente, `gcc` en linux y `clang` en OS X.
Podemos ver el contenido de este script ejecutando:

```$ more /usr/bin/mpicc```

Dentro de ese script, la variable `CC` es la que contiene el compilador de C utilizado (por ejemplo, `CC=gcc`).
Por lo tanto, los argumentos que podremos utilizar al compilar con `mpicc` son los mismos que podemos utilizar con `gcc`, `clang`, o el compilador subyacente que corresponda.

Como recomendación, compilaremos siempre utilizando el flag `-Wall` para activar los warnings.
De este modo podremos corregir pequeños errores potenciales que nos podrían dar algún que otro dolor de cabeza.
Si queremos ser más puristas, podemos incluso utilizar los flags `-Wpedantic` o `-Weverything` (este último sólo si por debajo de `mpicc` estamos utilizando `clang`.

## Ejecución

Para ejecutar utilizaremos `mpirun` de la siguiente forma:

```$ mpirun [ARGUMENTOS_DE_MPIRUN] ./fichero_binario [ARGUMENTOS_DEL_PROGRAMA]```

Como véis, tenemos por un lado los argumentos de `mpirun`, y por otro los argumentos de nuestro programa.
la lista de argumentos admitidos por `mpirun` se pueden ver en su página de manual, ejecutando `man mpirun`,
pero el único que nos interesa por ahora es `-n` (o `-np` ya que son sinónimos).
`-n` sirve para especificar el número de procesos que queremos ejecutar en paralelo.

Los argumentos del programa son aquellos a los que accedemos desde nuestro código usando las variables que normalmente
denominamos `argc` y `argv`.

Entonces, ejecutaremos un programa paralelo de la siguiente forma:

```$ mpirun -n NUM_PROCESOS ./fichero_binario [ARGUMENTOS]```

Para obtener un buen rendimiento paralelo,
el número de procesos a ejecutar en paralelo debería ser igual o menos al número de núcleos de computación en nuestra computadora (como norma general, aunque existen excepciones).
Si ejecutamos un número mayor de procesos,
éstos se pelearán por conseguir tiempo de CPU y al final el tiempo total de ejecución se resentirá,
pudiendo incluso tardar más tiempo que la versión secuencial.
No obstante, sí puede ser interesante ejecutar más procesos que núcleos en momentos puntuales para comprobar que el resultado de la paralelización es correcto.

Además de `-n`, cada implementación de MPI puede tener distintos argumentos! Por ejemplo, OpenMPI admite un argumento `-stdin RANK` con el que podemos redirigir la entrada estandar a cualquier proceso en lugar del 0 (por defecto). MPICH admiete un argumento `-l`, con el que cada línea mostrada por pantalla proveniente de `stdout` o `stderr` vendrá etiquetada con el rango del proceso que la ha generado.
