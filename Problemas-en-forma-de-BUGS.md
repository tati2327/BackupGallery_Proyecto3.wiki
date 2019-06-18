## Conexion cliente servidor

La conexion con el cliente en c++ y el servidor en java genero muchos problemas ya que al principio no se podian enviar correctamente los mensajes, luego los mensajes llegaban pero no en el momento adecuado o no se podian leer correctamente los datos que se enviaban

## Pasar de imagen a byte array

Se dudo mucho que se tenia que hacer para hacer la conversion ya que se tenia que tener un formato que permitiera hacer el XOR a los objetos, por lo cual se tuvo que implementar funciones que convertian la imagen al byte array, la partian y luego la volvian a convertir a imagen para que fuera guardad en cada disco

## XOR, recosntruir la imagen 

Al intentar convertir la imagen recuperada fue complicado a que no siempre se obtenia el mismo pedazo perdido, hubo que implementar diferentes metodos de conversion de byte array a png, ademas que de ya funcionales surgio el error de un byte que se convertia mal por lo que se tuvo que debuggear hasta encontrar el error