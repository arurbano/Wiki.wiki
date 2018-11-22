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

`<p *ngIf="show"> Esto solo se ve si "show" es true </p>`

***
***

## A través de un componente padre:
Dentro de esta forma se pueden sacar otras 3 subcategorias, que serian:

### Del padre al hijo.

Este método consiste en pasar información de un componente padre, en nuestro caso a un  componente hijo, esta es la forma más común de compartir datos, y funciona usando el decorador @Input, que se usa al declarar el dato en el hijo.

`mensajedelpadre = "Mensaje desde padre"` El padre tiene el mensaje.

Lo primero será importar el @Input con este código: `import {  Input } from '@angular/core';`
`@Input() mensajedelhijo: string;` Gracias a @Input  el hijo recoge la información desde el padre.

***
### Del hijo al padre mediante ViewChild.

En este caso los datos fluyen del hijo al padre. Para ello usaremos ViewChild, que permite a un componente ser inyectado en otro, dando acceso al padre de sus atributos y funciones. Lamentablemente, el hijo solo estará disponible después de iniciar la vista, por ello debemos implementar AfterViewInit para poder recibir los datos desde el hijo.

En este caso deberemos importar en el padre tanto el componente hijo, como el ViewChild y el AfterViewInit:

`import { ViewChild, AfterViewInit } from '@angular/core';`

`import { ChildComponent } from "../child/child.component";`

A continuación, como hicimos con el input en el hijo, usaremos ViewChild en  el padre:

` @ViewChild(ChildComponent) child;`

Usaremos `mensage:string;` para recoger el mensaje del hijo.

Y también tendremos que crear el AfterViewInit:

`ngAfterViewInit() {
    this.mensage = this.child.mensage
  }`

A continuación en el hijo solo tendremos que crear el mensaje:

` mensage = 'Hola Mundo!';`

***
### Del hijo al padre mediante Output() y EventEmitter
Otra forma de compartir datos es enviar los datos desde el hijo, para que sean listados por el padre. Esta forma es ideal cuando queremos compartir cambios en los datos que ocurren en elementos como entradas en formularios.

En el padre debemos crear la función para recibir el mensaje e igualarlo a la variable mensaje.

`message:string;`

`receiveMessage($event) {
    this.message = $event
  }`

En cuanto al hijo, lo primero será importar el output y el eventemitter:

 `import { Output, EventEmitter } from '@angular/core';`

Declaramos la variable messageEvent con el output y lo igualamos al EventEmitter:

`@Output() messageEvent = new EventEmitter<string>();`

Entonces creamos la función sendMessage que llamará a emit  en este evento con el mensaje a enviar.

`sendMessage() {
    this.messageEvent.emit(this.message)
  }`

Así el padre podrá subscribirse a messageEvent y usar la función de recibir el mensaje siempre que el evento ocurra.


***

***

## Mediante servicios.

Este método suele usarse cuando tenemos varios componentes que no tienen una conexión directa. Si además queremos que siempre estén sincronizados, RxJS BehaviorSubject esmuy util gracias a que tiene una función `getValue()` que extrae el último valor de los datos en bruto y además asegura que el componente siempre reciba los datos más recientes:

Para ello debemos hacer los imports correspondientes en el servicio que vayamos a usar:

`import {Inyectable} from  '@ angular / core' ; `


`import {BehaviorSubject} from'rxjs' ;`

A continuación creamos un BehaviorSubject privado que contendrá el valor actual del mensaje y definimos la variable currentMessage para manejar este flujo de datos como un observable que será utilizado por los componentes.

`private messageSource = new BehaviorSubject('default message');`

`currentMessage = this.messageSource.asObservable();`

Por último, creamos una función que llama a continuación en BehaviorSubject para cambiar su valor.

changeMessage (message: string ) { this .messageSource.next (message)   }

En todos los componentes afectados realizaremos el mismo procedimiento:

Primero importaremos el servicio, en nuestro caso data.service:

 `import {DataService} from"../data.service" ;`

Creamos la variable message e inyectamos el DataService en el constructor:

` message:string;`

`constructor(private data: DataService) { }`

Luego nos suscribimos al currentMessage observable y establecemos su valor igual a la variable del mensaje:

` ngOnInit() {`
    `this.data.currentMessage.subscribe(message => this.message = message)`
  `}`

Así si creamos una función en cualquiera de estos componentes que cambie el valor del mensaje. cuando se ejecute esta función, los nuevos datos se transmitirán automáticamente a todos los demás componentes.

`newMessage () { este .data.changeMessage ( "Hola desde un componente hermano" )   }
    `



> Rafael Urbano Estepa
