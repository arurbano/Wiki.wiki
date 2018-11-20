Existen tres formas de pasar información entre componentes:


## Pasar la referencia entre dos componentes.
Este caso suele usarse cuando existe dependencia entre un componente y otro, por ejemplo, un botón que muestre un mensaje. 

Esta forma es la mas directa, ya que consiste en llamar al componente en el constructor del otro.Veamos un ejemplo:

Tenemos la clase  


## A través de un componente padre:
Este método consiste en pasar información de un componente padre, en nuestro caso `listadousuario` a un  componente hijo, que en nuestro ejemplo será `usuario`:

En este caso el input lo tendrá el componente hijo, para que pueda recibir la información del componente padre.


Empezaremos mostrando el código inicial del hijo:

>usuario.component.ts:

Tenemos la variable:

`nombre: string;`

y el constructor:

`constructor() { this.nombre = 'usuario'; }`

En cuanto al padre tenemos:


La variable que será un array

`nombres: string[];`






