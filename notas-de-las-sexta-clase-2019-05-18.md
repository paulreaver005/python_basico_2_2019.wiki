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

* Escritura 
sea abre el archivo para escritura con el modo 'w' (write)
archivo = open('texto.txt,'w')
archivo.write('primera linea\n')
se cierra el archivo
archivo.close()

se recomienda usar el contexto with para administrar los archivos de mejor manera, el contexto para el metodo open permite gestionar la apertura y el cierra automaticamente para evitar especificarlo explicitamente
with open('data.txt', 'w')as f
f.write('Hello\n')


* Lectura
with open('data.txt', 'r') as f
text = f.read()
se crea una variable con el contenido del archivo
para escribir varias lineas f.writelines(['primera\n', 'segunda\n']
para leer todas la lineas al mismo tiempo f.readlines()

clinica.agregarPaciente(**juanito) su se agregan los ** descomponen todo el diccionario y aplica los parametros para agregarlos









