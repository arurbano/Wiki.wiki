# Que es un observable

Es aquello que queremos observar, que será implementado mediante una colección de eventos o valores futuros. Un observable puede ser creado a partir de eventos de usuario derivados del uso de un formulario, una llamada HTTP, un almacén de datos, etc. Mediante el observable nos podemos suscribir a eventos que nos permiten hacer cosas cuando cambia lo que se esté observando.

Es una de las principales novedades del framework. Los observables representan también una de las mejores formas de optimizar una aplicación, aumentando su rendimiento.
En Angular se usan mucho, dada su utilidad y versatilidad, aunque hemos de admitir que no es una tarea sencilla de aprender inicialmente.
Permiten una actualización automática de las fuentes de información. Es decir, en Angular somos capaces de usar un almacén de datos y, cuando se modifica ese almacén, recibir automáticamente sus cambios, sin que tengamos que programar a mano ese tránsito de la información.

![observable](https://cdn-images-1.medium.com/max/1600/1*q-dcW2ShfaUKxxuzPhS_sQ.png)
![observable](https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwiw15HG9OLeAhVBgxoKHRufDJMQjRx6BAgBEAU&url=http%3A%2F%2Fcsharp-video-tutorials.blogspot.com%2F2017%2F08%2Fangular-2-http-service-tutorial.html&psig=AOvVaw01rWeokwwf0zfLWAVUiZ1S&ust=1542801085065386)

# Trabajar con observables en Angular
vamos a trabajar utilizando la reactive programming en particular la especificación para javascript rxjs.

# Paso 1: Iniciando el proyecto e incluir semantic-ui

ng new angular-observable 

Abrimos nuestra carpeta de angular-observable.

En el index.html incluir las dependencias de semantic-ui para darle algún estilo al componente.

 `<link type="text/css" rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.2.2/semantic.min.css">`
 `<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>`
 `<script src="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.2.2/semantic.min.js"></script>`

# Paso 2: Crear un componente y el Servicio que se utilizará como contenedor de los datos

ng generate component user-list
ng generate service user

# Paso 3: Componente UserList

En user-list-component.html copiamos el siguiente código:

`<table class="ui compact celled definition table">`
        `<thead>`
          `<tr>`
            `<th></th>`
            `<th>Name</th>`
            `<th>Registration Date</th>`
            `<th>E-mail address</th>`
            `<th>Premium Plan</th>`
          `</tr>`
        `</thead>`
        `<tbody>`
          `<tr *ngFor="let user of users">`
            `<td class="collapsing">`
              `<div class="ui fitted slider checkbox">`
                `<input type="checkbox" [checked]="user.isPremium"> <label></label>`
              `</div>`
            `</td>`
            `<td>{{ user.name }}</td>`
            `<td>{{ user.registration }}</td>`
            `<td>{{ user.email }}</td>`
            `<td>{{ user.isPremium }}</td>`
          `</tr>`
        `</tbody>`
        `<tfoot class="full-width">`
          `<tr>`
            `<th></th>`
            `<th colspan="4">`
              `<div class="ui right floated small primary labeled icon button" (click)="createUser($event)">`
                `<i class="user icon" ></i> Add User`
              `</div>`
              `<div class="ui small button" (click)="approveAll($event)">`
                `Approve All`
              `</div>`
            `</th>`
          `</tr>`
        `</tfoot>`
      `</table>`
El componente tiene como entrada la lista de los users y tiene dos eventos de salida uno para crear un nuevo usuario y otro para aprobar que todos los usuarios tengan una cuenta Premium.
En user-list-component.ts

 `import { Component, OnInit, Input, Output, EventEmitter, ChangeDetectionStrategy } from '@angular/core';`

     `@Component({`
       `selector: 'user-list',`
       `templateUrl: './user-list.component.html',`
       `styleUrls: ['./user-list.component.css'],`
       `changeDetection: ChangeDetectionStrategy.OnPush`
     `})`
     `export class UserListComponent implements OnInit {`
       `@Input() users;`
       `@Output() onCreateUser: EventEmitter<any> = new EventEmitter();`
       `@Output() onApproveAll: EventEmitter<any> = new EventEmitter();`

       `constructor() { }`

       `ngOnInit() {`
       `}`

       `createUser() {`
         `this.onCreateUser.emit({`
           `name: 'Prueba',`
           `email: 'prueba@gmail.com',`
           `registration: 'May 11, 2016',`
           `isPremium: false`
         `});`
       `}`

       `approveAll() {`
         `this.onApproveAll.emit();`
       `}`
     `}`
# Paso 4: User Service

En el servicio utilizaremos BehaviorSubject que representara el mecanismo mediante el cual se va a mantener sincronizado los datos.

    import { BehaviorSubject, Observable } from 'rxjs/Rx';
    import { Injectable } from '@angular/core';

    interface IUser {
      name: string;
      registration: string;
      email: string;
      isPremium: boolean;
    }

    export const DUMMY_DATA = [
      {
        name: 'John Lilki',
        registration: 'September 14, 2013',
        email: 'jhlilk22@yahoo.com',
        isPremium: true
      },
      {
        name: 'Jamie Harington',
        registration: 'January 11, 2014',
        email: 'jamieharingonton@yahoo.com',
        isPremium: true
      },
      {
        name: 'Jill Lewis',
        registration: 'May 11, 2014',
        email: 'jilsewris22@yahoo.com',
        isPremium: true
      }
    ];

    @Injectable()
    export class UserService {
      private usersSubject = new BehaviorSubject([]);
      private users: IUser[];

      constructor() { }

      getUsers(): Observable<IUser[]> {
        return this.usersSubject.asObservable();
      }

      private refresh() {
        // Emitir los nuevos valores para que todos los que dependan se actualicen.
        this.usersSubject.next(this.users);
      }

      createNewUser(user: IUser) {
        /**
        * Evitar hacer this.user.push() pues estaríamos modificando los valores directamente,
        * se debe generar un nuevo array !!!!.
        */
        this.users = [...this.users, user];
        this.refresh();
      }

      loadDummyData() {
        this.users = DUMMY_DATA;
        this.refresh();
      }

      approveAll() {
        /**
        * Evitar hacer un forEach e ir modificando cada property !!! this.users.forEach(user => user.isPremium = true);
        * 
        * Pudieramos Utilizar el .map pues siempre nos retorna un nuevo array pero si olvidamos el Object.assign( {}, ... )
        * siempre estariamos tomando la referencia del objeto en memoria y estariamos modificando nuevamente el valor
        * original en vez de crear una nueva copia o version del dato.
        * 
        */
        
        this.users = this.users.map(user => Object.assign({}, user, { isPremium: true }));
        this.refresh();
      }
    }

# Paso 4: App Component

En app.component.html:

 `<div class="ui container" style="margin-top: 5%">`
      `<user-list [users]="users$ | async" (onCreateUser)="createUser($event)" (onApproveAll)="approveAll($event)"></user-list>`
    `</div>`

En app.component.ts:

`import { Observable } from 'rxjs/Rx';`
    `import { UserService } from './providers/user.service';`
    `import { Component, ChangeDetectionStrategy } from '@angular/core';`

    `@Component({`
      `selector: 'app-root',`
      `templateUrl: './app.component.html',`
      `styleUrls: ['./app.component.css'],`
      `changeDetection: ChangeDetectionStrategy.OnPush`
    `})`
    `export class AppComponent {`
      `private users$: Observable<any[]>;`

      `constructor(private userService: UserService) { }`

      `ngOnInit() {`
        `this.users$ = this.userService.getUsers();`
        `this.userService.loadDummyData();`
      `}`

      `createUser(user) {`
        `this.userService.createNewUser(user);`
      `}`

      `approveAll() {`
        `this.userService.approveAll();`
      `}`
    `}`

De esta forma no solo creamos un mecanismo que nos ayuda a mantener los datos de la aplicación de forma consistente, también desacoplamos la dependencia de los componentes y aumentamos el performace de la aplicación pues podemos desactivar el ChangeDetectionStrategy Cambiándolo a OnPush.
   
   





