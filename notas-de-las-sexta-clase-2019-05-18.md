recapitulación

datos :
* -listas
* -tuplas
* -sets
* -diccionarios

clases:
* -herencia
* -poliformismo

funciones:
* -lambdas


archivos:
* -txt
* -csu
* -pickle (serializacion de datos, convierte cualquier objeto de herarquias y comprimirlo en un solo archivo)
https://docs.python.org/2/library/pickle.html

expresiones regulares

Modulos:
para utilizar codigo de otros archivos mientras se encuentren en el mismo directorio se utiliza la palabra reservada 
from and import

********
Introduccion a lso archivos
********
para leer un archivo basta con poner la palabra reservada open
compatibilidad de archivos entre sistemas operativos
from os import path
ruta_archivo = path.join('directorio', 'archivo.txt')
archivo = open(ruta_archivo)
contenido = archivo.read()
archivo.close()
contenido








