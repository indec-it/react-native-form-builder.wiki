# Bienvenidos al tutorial de react-native-form-builder!

En esta sección, explicaremos cómo puede crear formularios de una forma muy simple, ¡sin la necesidad de saber de programación!. Detallaremos rigurosamente todo lo que abarca el archivo de desarollo, en su caso ".js". Nuesta intención, es manifestarnos de forma vulgar, sin entrar en términos técnicos, para que todo aquel interesado pueda entender facilmente y que la falta conocimientos infomáticos no sea un inpedimento para su aprendizaje (¡Por lo que no hay escusa que valga!).

Nuestra intensión es que al finalizar este artículo pueda codificar los formularios que necesita para sus proyectos, comunicándose fluidamente con react-native-form-builder. Le enseñaremos las estructuras que interpreta este paquete, con ejemplos, aunque para aquellos que busquen algo mas detallado pueden encontrar en la sección de Ejemplos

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