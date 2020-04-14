## WordCount en Python

* Se Probaron los dos archivos **.py** tanto en la terminal de  __Jupiter__ como en la terminal local

### wordcount-local.py 

* Por la terminal local:

![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/20(wordcountLocal).png)

* Por la terminal de _Jupiter_:

![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/17(1PY).png)

### wordcount-mr.py

* Por la terminal de _Jupiter_:

![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/18(2PY).png)

## Ejercicio de MapReduce
### Se tiene un conjunto de datos, que representan el salario anual de los empleados formales en Colombia por sector económico, según la DIAN.

* Realizar un programa en Map/Reduce, con hadoop en Python o Java, que permita calcular:
( Para probar los codigos se descargo el repositorio en la terminal de Jupiter )

   * El salario promedio por Sector Económico (SE)
```
python ejercicioA.py ../bigdata/datasets/otros/dataempleados.csv

```
    
![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/22EjercicioA.png)

   * El salario promedio por Empleado
```
python ejercicioB.py ../bigdata/datasets/otros/dataempleados.csv

```

![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/23EjercicioB.png)

   * Número de SE por Empleado que ha tenido a lo largo de la estadística
```
python ejercicioC.py ../bigdata/datasets/otros/dataempleados.csv

```
![](https://github.com/catomas/BigData/blob/master/BitacoraLaboratorio/24EjercicioC.png)

