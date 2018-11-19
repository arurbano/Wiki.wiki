Map Y Pipe (Rxjs)

-Qué es y para que sirve map:

Un mapeo, es la transformación de un elemento en otro, aplicando una regla, por ejemplo, si 	tenemos el número 2 y queremos obtener el número cuatro, debemos transformar el número 	original duplicandolo, y si tenemos la letra “z” y queremos obtener la letra “Z” tendremos que 
	convertirla en mayúscula, la función map nos va a ayudar a hacer esto mismo pero con un 
	conjunto de elementos, para poder usar map primero tendremos que importar la librería de esta 	forma,

	“import{map} from’rxjs/operators’”

 	La sintaxis de map es la siguiente:
		
	“array.map(funciónAllamar);”
	
	Si queremos doblar el valor de todos los elementos que tenemos en un array, lo 	haríamos de 	la siguiente forma:
	
	“
	function doblar(e){
		
		return e*2;
		
	}
	var arrayDeEnteros [4, 3, 8, 1, 9, 3 ];
	var resultado = arrayDeEnteros.map(doblar);
	“
	El código anterior recorrerá el array, elemento a elemento, doblando su valor y almacenándolo 
	en resultado.
	
-Pipe:
	El método pipe se aplica a un observable, y su finalidad es canalizar los operadores que 	manejan los estados del mismo, estos se le pasan por parámetro y los ejecutará en el orden en el 	que estén dispuestos, de izquierda a derecha, uno de estos operadores puede ser por ejemplo, la 	función map descrita mas arriba,
	
	“,pipe(map(data => data * 2), switchMap(...), throttle(...))”
	
	Ese es el ejemplo de un metodo pipe encadenando operadores para ejecutarlos.