#Revision del Layer 2 en fermat-dmp-android-core

Revision y sugerencias para la implementacion del FileSystem

##Archivos Evaluados

+ AndroidPlatformFileSystem.java
+ AndroidPlatformTextFile.java
+ AndroidPluginBinaryFile.java
+ AndroidPluginFileSystem.java
+ AndroidPluginTextFile.java

##Recomendaciones Generales
+ Se recomienda la creacion de pruebas unitarias y de integracion para validar apropiadamente el funcionamiento esperado de las clases
+ Se recomienda la implementacion de un framework de pruebas funcionales (selendroid, robotium u otro)

##Recomendaciones especificas del API
+ Se recomienda especificar el scope de las variables y los elementos de las clases de forma explicita (private, protected o public)
+ Deberia existir un objeto que provea la informacion de bajo nivel del file system (tamaño, espacio libre, particionamiento, formato de particiones, etc)
+ Los metodos de construccion deberian persistir los archivos al momento de la creacion y disparar excepciones si no es posible crear el archivo en el lugar especificado; de esta maneralLa excepcion CantCreateFileException deberia ser un throws de los constructore de las clases de tipo File y a su vez entregado a FileSystem para decidir si pasa la misma excepcion o la enmascara en otra
+ Reemplazar las implementaciones de valores literales por constantes del API, por ejemplo: "/" por algo como **FOLDER_SEPARATOR** y valores como el 16384 en el metodo loadFromMedia del AndroidPluginBinaryFile reemplazado por **MAX_BYTE_FILE_SIZE**
+ Algunos metodos privados pueden extraerse de los metodos, de esta manera se mantiene la idea del Single Responsability Principle y mejora la legibilidad; por ejemplo uun metodo privado *getStartingPath(FilePrivacy privacy)* que retorne la direccion publica o la privada del contexto tal como se hace de forma duplicada en los metodos *persistToMedia* y *loadFromMedia*
+ En el metodo *persistToMedia* se hace un chequeo *if (!file.exists())*, deberia existir una gestion de tipo *else* o una refactorizacion del *if* que defina que hacer en caso de que el archivo ya exista, podria disparar una excepcion o eliminar el archivo segun sea su *FileLifeSpan* para luego realizar la escritura. Es mi experiencia que comunmente los chequeos de tipo negacion pueden refactorizarse en controles de la version positiva, en este caso algo como
```java
if(file.exists()){ 
 //intentar solventar la situacion o soltar excepcion 
}
// escribir datos en el archivo ya que sabemos que es posible
```
---
Jorge Gonzalez jorgeejgonzalez@gmail.com