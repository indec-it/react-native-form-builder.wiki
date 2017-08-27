# Bienvenidos al tutorial de react-native-form-builder!

En esta sección le enseñaremos a crear la estructura, desde cero, necesaria para dibujar las pantallas que necesitamos para nuestros proyectos. También tenemos la intención, de que al terminar este artículo, logre adquirir el "pensamiento" necesario para codificar una pantalla lo más fiel posible a su mockup (diseño de página).

Sin más introducción, póngase cómodo, que ya comenzamos!

### ¿Necesito algo?

Por supuesto. Para que react-native-form-builder interprete que tipo de pregunta necesitamos en cada caso, debemos hablarle en un lenguaje que él interprete. Para ello, dentro del paquete están incluidos esos "tipos". Para importarlos debemos escribir la siguiente linea de código en su archivo js.

```javascript
import {types} from 'react-native-form-builder';
```

### Primeros pasos

Una vez que tengamos los tipos importados. Ya podemos plantearnos en que "lugar" se va a guardar nuestra estructura. Para ello javascript nos brinda las "constantes", que debe pensarlas como "un lugar donde se guardan cosas que NUNCA cambian".

En este caso necesitamos que este "lugar" pueda almacenar muchas estructuras, por lo que la declaramos como una colección (Array) de la siguiente manera:

```javascript
const myConstant = [];
```

Esta línea de código nos dice, "myConstant es una constate que almacena muchas cosas", y analizada detalladamente sería:

* "const" un palabra reservada de javascript para la declaración de constantes.
* "myConstant" el nombre de mi constante.
* "=" el símbolo para decirle qué guardo en mi constante.
* "[" el inicio de la colección y "]" el fin de la misma.

Lo único que nos falta es decirle a javascript, la estructura que queremos exportar de nuestro archivo js. Esto lo hacemos de la siguiente manera: 

 ```javascript
export default myConstant;
```

### Ahora si, comencemos

Una vez planteado el ambiente de desarrollo en nuestro archivo, ya podemos comenzar con 