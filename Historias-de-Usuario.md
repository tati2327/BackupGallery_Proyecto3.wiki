
### Historia de Usuario 1 
                     
***

> * Como usuario quiero un sistema de almacenamiento de archivos para guardar mis imágenes. 

### Historia de Usuario 2

***

> * Como usuario quiero tener un sistema de seguridad para poder recuperar mis imágenes en caso de fallos.

### Historia de Usuario 3

***

> * Como usuario quiero recuperar mi imagen aún si la perdiera para ver en funcionamiento el sistema de seguridad.

### Historia de Usuario 4

***

> * Como usuario quiero tener un sistema de almacenamiento para la información de mis imágenes

 ### Historia de Usuario 5 

***

> * Como usuario quiero gestionar la información mis imágenes para actualizar la información a mi gusto

### Historia de Usuario 6 

***

> * Como usuario quiero gestionar mis imágenes desde una aplicación para facilitarme la interacción con mis programas.


### Tareas por Historia de Usuario
 * Historia de Usuario 1:
> 1. Crear los 4 discos virtuales, para implementar un RAID 5.
> 2. Crear una función de **write**
> 3. Crear una función de **read**
> 4. Crear una función de **seek**
* Historia de Usuario 2:
> 1. Implementar un controlador para el RAID 5
> 2. Serializar la imagen a bianiario
> 3. Didivirla en 3 porciones
> 4. Crear una función para calcular la paridad de un archivo
> 5. Guardar cada porcion en un disco como jpg y en el disco sobrante guardar la paridad como un txt
* Historia de Usuario 3:
> 1. Identificar si un disco fue eliminado
> 2. Hacer un XOR que reconstruya la sección de la imagen del disco eliminado
> 3. Hacer una función que muestre al usuario, solo cuando lo solicite, la imagen que el XOR reconstruyó
* Historia de Usuario 4:
> 1. Implementar un base de datos noSQL, a través de una matriz 6xN 
> 2. En la matriz los datos se deben almacenar por filas, cada fila contiene todos los datos de una imagen
> 3. Los datos a almacenar son: ID, nombre de la imagen, autor, año de creación, tamaño y descripción
* Historia de Usuario 5:
> 1. Implementar una interfaz gráfica 
> 2. Crear función agregar metadata.
> 3. Crear consultar metadata.
> 4. Eliminar metadata.
> 5. Modificar metadata.
* Historia de Usuario 6:
> 1. Hacer un IDE donde el usuario interactue con la aplicación por medio de comandos
> 2. Hacer un botón CARGAR IMAGEN para que el usuario pueda subir imágenes a la aplicación
> 3. Mostrar la imagen seleccionada en la aplicación
> 4. Hacer una tabla donde se muestren los datos que el usuario vaya a solicitar
