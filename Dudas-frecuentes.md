### En las operaciones que tienen un buffer de entrada y otro de salida, ¿pueden solaparse?

En MPI existen varias operaciones colectivas que tienen buffers de entrada y salida. Por ejemplo, `MPI_Scatter(void * sendbuf, ..., void * recvbuf, ...)`. ¿Qué ocurre si usamos el mismo buffer para ambas?
```
int vector[nprocs * 4];
MPI_Scatter(vector, 4, MPI_INT, vector, 4, MPI_INT, 0, MPI_COMM_WORLD);
```
Si pensamos en como funciona el Scatter, podríamos repartir el vector sin problemas.
El vector del proceso 0 no se vería modificado, y el resto tendrían los 4 elementos que les corresponden al comienzo del vector.
Sin embargo, el estándar MPI nos indica que los buffers de entrada y salida **no deben solaparse**.
Alguna implementación de MPI podría permitir realizar esta operación, pero otras producirán el siguiente error:
```
PMPI_Scatter(722): Buffers must not be aliased
```
Por lo tanto, aunque nuestra implementación (e.g., OpenMPI) nos permita realizarlo, cabría la posibilidad de que el mismo código se compile y ejecute en un sistema con otra implementación (e.g., MPICH) y el programa no funcione.
Lo mejor en todo caso es ceñirse al estándar de MPI y no a las peculiaridades de una implementación concreta.
Lo correcto sería utilizar buffers diferentes para entrada y salida, o utilizar la constante `MPI_IN_PLACE` del siguiente modo:
```
int vector[nprocs * 4];
if (rank == 0)
  MPI_Scatter(vector, 4, MPI_INT, MPI_IN_PLACE, 4, MPI_INT, 0, MPI_COMM_WORLD);
else
  MPI_Scatter(0,      4, MPI_INT, vector, 4, MPI_INT, 0, MPI_COMM_WORLD);
```