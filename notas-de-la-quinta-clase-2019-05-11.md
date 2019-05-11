Introduccion a clases y objetos

la palabra reservada para crear clases es la palabra class
Class First:
 pass

como convención se utiliza la primera letra de la clase en mayúscula para normalizar la declaracion ante el ojo humano
a = First() -- crea un objeto de tipo de dato First

 def __init__(self): -- este metodo es el constructor de clase, se llama solo automaticamente cuando se construye el objeto y luego ejecuta la logica definida en la clase

el metodo self se pone por convencion por que son metodos de la misma clase

print("hola soy un {} "
      "tengo {} años".format(perro.especie, perro.edad)) 
con las llaves puedo dar formato a la cadena de texto utilizando la funcion de format

se declara la variable en el init 

if __name__ == "_main_": -- permite ejecutar el script solo si es invocada directamente 



def _repr_(self):
#retorna el nombre de la clase
return self.__class__.__name__

def__str__(self):
#retorna el nombre de la clase
return self.__class_.__name__

herencia se hace de esta manera
class lemma(misc) -- en este caso hereda la clase misc

__add__ permite redifinir la suma de los objetos
super().__init__ esta es la llamada de atributo de la clase padre


