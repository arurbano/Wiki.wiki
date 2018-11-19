## ¿Qué son las promesas?
Una promesa en Angular es un tipo de objeto que utilizamos para manejar tareas asíncronas. Una promesa tiene 3 etapas:
1. Pendiente: el resultado de la promesa no ha sido determinado.
2. Cumplido: la tarea asíncrona se ha completado y tiene un valor.
3. Rechazada: la tarea ha fallado y también tiene un valor, pero este valor es la razón por la cual falló esta 
tarea.

Las promesas son buenas para resolver operaciones asíncronas, donde el comportamiento esperado es un valor.
Usando las promesas tenemos la capacidad de realizar una acción mientras esperamos la respuesta de, por ejemplo, una base de datos. Y si esa respuesta no llegase u ocurriese algún error podríamos realizar otra acción.

***

## Ejemplo de promesas
A continuación se muestra un ejemplo de utilización de las promesas para realizar una conexión con la base de datos de Firebase.

Primero debemos de importar lo siguiente en nuestro app.module.ts:

`import { HttpModule } from '@angular/http';`

Y esto en nuestro servicio o componente:

`import { Http } from '@angular/http';`

El siguiente fragmento es el código en si encargado de insertar en la base de datos:
   
     `postPresupuesto( presupuesto: any) {`
     `const newpres = JSON.stringify(presupuesto);`
     `const headers = new Headers({`
     `'Content-Type': 'application/json'`
      `});`
	
     `return this.http.post( this.presURL, newpres, {headers})`
     `.map( res => {`
     `console.log(res.json());`
 
     `return res.json();`
     `})`


Donde presURL es la dirección URL de nuestra base de datos Firebase. Así, de esta manera, nuestra página no se quedará bloqueada esperando la respuesta del servicio, sino que seguirá con su ejecución hasta que este responda. Esto permite que los usuarios sigan interactuando con ella mientras se realiza la conexión.


***
