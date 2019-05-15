Welcome to the mpi-tutorial wiki!

Para seguir los ejemplos de este repositorio necesitamos dos cosas: un compilador de MPI (mpicc) y una herramienta para ejecutar códigos en paralelo (mpirun).

El primer paso que debéis hacer es configurar el entorno de compilación y ejecución de MPI.
MPI es un estándar que define una serie de operaciones que permiten la ejecución de código en paralelo.
El estándar de MPI describe lo que deben hacer estas operaciones pero no la manera de llevarlas a cabo.

Existen múltiples implementaciones de MPI.
Cada una de ellas proporciona su propio "compilador" (mpicc) y su propio comando de ejecución (mpirun/mpiexec).
En la siguiente sección comprenderás por qué escribo "compilador" entre comillas.

Las implementaciones más habituales de código abierto son **OpenMPI** y **MPICH**,
aunque es frecuente utilizar implementaciones propietarias optimizadas para un hardware concreto: IntelMPI, HPMPI, etc.

# Configurar el entorno

En esta sección explicaremos como instalar MPI de la forma más sencilla.
Elegimos OpenMPI porque está disponible en los repositorios de apt y se pude instalar y configurar ejecutando un único comando:

```
$ sudo apt-get install mpi-default-bin mpi-default-dev openmpi-doc
```

Los paquetes `mpi-default-bin` y `mpi-default-dev` en realidad son "metapaquetes" que apuntan a `openmpi-bin` y a `libopenmpi-dev` respectivamente.
Adicionalmente, `openmpi-doc` instala la documentación y permite ver el manual de cualquier instrucción MPI, 
por ejemplo:

```
$ man MPI_Init
```
