# Bienvenidos al tutorial de react-native-form-builder!

En esta sección, explicaremos cómo puede crear formularios de una forma muy simple, ¡sin la necesidad de saber de programación!. Detallaremos rigurosamente todo lo que abarca el archivo de desarollo, en su caso ".js". Nuesta intención, es manifestarnos de forma vulgar, sin entrar en términos técnicos, para que todo aquel interesado pueda entender facilmente y que la falta conocimientos infomáticos no sea un inpedimento para su aprendizaje (¡Por lo que no hay escusa que valga!).

Nuestra intensión es que al finalizar este artículo pueda codificar los formularios que necesita para sus proyectos, comunicándose fluidamente con react-native-form-builder. Le enseñaremos las estructuras que interpreta este paquete, con ejemplos, aunque para aquellos que busquen algo más complejo pueden encontrar en la sección de [Ejemplos](https://github.com/indec-it/react-native-form-builder/wiki/Ejemplos), otros casos. Para finalizar, si logramos, que al terminar este capítulo, usted pueda previsualizar rápidamente sus mockups (diseño de páginas) en las estructuras que entiende react-native-form-builder, vamos a sentirnos más que realizados.

Sin más introducción, póngase cómodo, que ya comenzamos!

### Tengo un documento en blanco ¿Qué hago?

Para comenzar, react-native-form-builder necesita interpretar que tipo de pregunta necesita en cada caso, por lo que debe hablarle en un lenguaje que él interprete. Para ello, dentro del paquete están incluidos esos "tipos". Para importarlos debe escribir la siguiente linea de código en su archivo js.

```javascript
import {types} from 'react-native-form-builder';
```

Una vez que tenga los tipos importados. Debemos buscar un "lugar" donde se va a guardar su estructura. Para ello javascript le brinda las "constantes", que puede entenderlas como "un lugar donde se guardan cosas que NUNCA cambian".

En este caso necesita que este "lugar" pueda almacenar muchas estructuras, por lo que la declara como una colección de estructuras (o Array de estructuras) de la siguiente manera:

```javascript
const myConstant = [];
```

Esta línea de código le dice, "myConstant es una constate que almacena muchas cosas", y analizada detalladamente sería:

* "const" un palabra reservada de javascript para la declaración de constantes.
* "myConstant" el nombre de su constante.
* "=" el símbolo para decirle qué esta guardando en su constante.
* "[" el inicio de la colección y "]" el fin de la misma.

Lo único que le falta es decirle a javascript, la constante (que contiene nuesta estructura de formulario) que quiere exportar de su archivo js. Esto lo hace de la siguiente manera: 

 ```javascript
export default myConstant;
```

### ¿Ya puedo comenzar con mi formulario?

Una vez planteado el ambiente de desarrollo en su archivo, ya puede enfocarse en lo que va a ser la creación de su formulario. Para eso le recomendamos que se olvide de lo que sucede mas allá de los "[]", que envolveran su estructura de formulario, porque no hace falta nada más allí.

