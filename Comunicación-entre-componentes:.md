Existen tres formas de pasar información entre componentes:


## Pasar la referencia entre dos componentes.
Este caso suele usarse cuando existe dependencia entre un componente y otro, por ejemplo, un botón que muestre un mensaje. 

Esta forma es la mas directa, ya que consiste en llamar al componente en el constructor del otro.Veamos un ejemplo:

Tenemos el componente boton, al que le pasaremos mensaje por referencia:

` constructor(private mensaje: MensajeComponent) { }`

Mientras tanto en mensaje:

Usaremos el siguiente código para hacer que el componente mensaje sea inyectable:

`@Injectable( {
  providedIn: 'root'
 })`

Tendremos la variable show, y un método toogle para cambiar su valor.

`show = true;`

  `toogle() {
    this.show = !this.show;
  }`


***

Para que al pulsar el botón muestre o esconda el mensaje debemos de llamar a toogle dentro de boton:

` ngOnInit() { this.mensaje.toogle(); }`

Ya solo tendremos que usar *ngIf en el html para que solo se muestre cuando el valor de show sea true.

`<p *ngIf="show">
  Esto solo se ve si "show" es true
</p>`

***
***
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






