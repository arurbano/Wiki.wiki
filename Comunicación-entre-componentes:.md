Existen tres formas de pasar información entre componentes:


## Pasar la referencia entre dos componentes.
Este caso suele usarse cuando existe dependencia entre un componente y otro, por ejemplo, un botón que abra o cierre un elemento. 

De esta forma tendremos un componente que tendrá el otro como un input(lo explicaremos al usarlo), y con eso podremos actuar en ese otro.
Veamos un ejemplo:

Lo primero será importar el input en el el componente al que se le pasará el input, esto es como cualquier otro:

`import { Input } from '@angular/core';`


## A través de un componente padre:
Este método consiste en pasar información de un componente padre, en nuestro caso `listadousuario` a un  componente hijo, que en nuestro ejemplo será `usuario`:
***


Empezaremos mostrando el código inicial:
>usuario.component.html:


`<p>¡Hola {{nombre}}</p>`
>usuario.component.ts:
`import { Component, OnInit } from '@angular/core';`

`@Component({

  selector: 'app-usuario',`
  `templateUrl: './usuario.component.html',`
  `styleUrls: ['./usuario.component.css']`
`})`
`export class UsuarioComponent implements OnInit {`
  `nombre: string;`
`constructor() {`
  `this.nombre = 'usuario';`
`}`

`ngOnInit() {`
`}`

`}`








