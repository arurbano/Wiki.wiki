# Que es un observable
Son una de las principales novedades del framework. Los observables representan también una de las mejores formas de optimizar una aplicación, aumentando su rendimiento.
En Angular se usan mucho, dada su utilidad y versatilidad, aunque hemos de admitir que no es una tarea sencilla de aprender inicialmente.
Permiten una actualización automática de las fuentes de información. Es decir, en Angular somos capaces de usar un almacén de datos y, cuando se modifica ese almacén, recibir automáticamente sus cambios, sin que tengamos que programar a mano ese tránsito de la información.

![observable](https://cdn-images-1.medium.com/max/1600/1*q-dcW2ShfaUKxxuzPhS_sQ.png)

# Trabajar con observables en Angular
vamos a trabajar utilizando la reactive programming en particular la especificación para javascript rxjs.

# Paso 1: Iniciando el proyecto e incluir semantic-ui

ng new angular-observable 

Abrimos nuestra carpeta de angular-observable.

En el index.html incluir las dependencias de semantic-ui para darle algún estilo al componente.

 <link type="text/css" rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.2.2/semantic.min.css">
 <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>
 <script src="https://cdnjs.cloudflare.com/ajax/libs/semantic-ui/2.2.2/semantic.min.js"></script>

# Paso 2: Crear un componente y el Servicio que se utilizará como contenedor de los datos

ng generate component user-list
ng generate service user

# Paso 3: Componente UserList

En user-list-component.html copiamos el siguiente código:

<table class="ui compact celled definition table">
        <thead>
          <tr>
            <th></th>
            <th>Name</th>
            <th>Registration Date</th>
            <th>E-mail address</th>
            <th>Premium Plan</th>
          </tr>
        </thead>
        <tbody>
          <tr *ngFor="let user of users">
            <td class="collapsing">
              <div class="ui fitted slider checkbox">
                <input type="checkbox" [checked]="user.isPremium"> <label></label>
              </div>
            </td>
            <td>{{ user.name }}</td>
            <td>{{ user.registration }}</td>
            <td>{{ user.email }}</td>
            <td>{{ user.isPremium }}</td>
          </tr>
        </tbody>
        <tfoot class="full-width">
          <tr>
            <th></th>
            <th colspan="4">
              <div class="ui right floated small primary labeled icon button" (click)="createUser($event)">
                <i class="user icon" ></i> Add User
              </div>
              <div class="ui small button" (click)="approveAll($event)">
                Approve All
              </div>
            </th>
          </tr>
        </tfoot>
      </table>

