# ¿Qué es una función de flecha?

Una expresión de **función flecha** es una alternativa compacta a una **expresión de función** tradicional, pero es limitada y no se puede utilizar en todas las situaciones.

Diferencias y limitaciones:

* No tiene sus propios enlaces a `this` o `super` y no se debe usar como métodos.
* No tiene `argumentos` o palabras clave `new.target`.
* No apta para los métodos `call`, `apply` y `bind`, que generalmente se basan en establecer un ámbito o alcance.
* No se puede utilizar como constructor.
* No se puede utilizar `yield` dentro de su cuerpo.

## Comparación de funciones tradicionales con funciones flecha

Observa, paso a paso, la descomposición de una "función tradicional" hasta la "función flecha" más simple: **Nota**: Cada paso a lo largo del camino es una "función flecha" válida.

![de funcion tradicional a funcion flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img1.jpg)

**Nota**: Como se muestra arriba, los { corchetes }, ( paréntesis ) y "return" son opcionales, pero pueden ser obligatorios.

Por ejemplo, si tienes **varios argumentos** o **ningún argumento**, deberás volver a introducir paréntesis alrededor de los argumentos:

![funcion sin argumentos y con varios](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img2.jpg)

Del mismo modo, si el cuerpo requiere **líneas de procesamiento adicionales**, deberás volver a introducir los corchetes más el **"return"** (las funciones flecha no adivinan mágicamente qué o cuándo quieres "volver"):

![lineas de procesamiento adicionales](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img3.jpg)

Y finalmente, en las **funciones con nombre** tratamos las expresiones de flecha como variables

![funciones con nombre](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img4.jpg)

## Sintaxis
### Sintaxis básica

**Un parámetro**. Con una expresión simple no se necesita `return`:

![funcion con un parametro](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img5.jpg)

**Varios parámetros** requieren paréntesis. Con una expresión simple no se necesita `return`:

![funcion con varios parametros](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img6.jpg)

Las declaraciones de **varias líneas** requieren corchetes y `return`:

![funciones de varias lineas](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img7.jpg)

**Varios parámetros** requieren paréntesis. Las declaraciones de **varias líneas** requieren corchetes y `return`:

![funcion varios parametros y lineas](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img8.jpg)

### Sintaxis avanzada

Para devolver una expresión de objeto literal, se requieren paréntesis alrededor de la expresión:

![ejemplo sintaxis avanzada](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img9.jpg)

Los **parámetros rest** son compatibles:

![parámetros rest](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img10.jpg)

Se admiten los **parámetros predeterminados**:

![parámetros predeterminados](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img11.jpg)

**Desestructuración** dentro de los parámetros admitidos:

![Desestructuración](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img12.jpg)

## Descripción
### `this` y funciones flecha

Una de las razones por las que se introdujeron las funciones flecha fue para eliminar complejidades del ámbito (`this`) y hacer que la ejecución de funciones sea mucho más intuitiva.

**Nota**: `this` se refiere a la instancia. Las instancias se crean cuando se invoca la palabra clave `new`. De lo contrario, `this` se establecerá —de forma predeterminada— en el ámbito o alcance de window.

En las **funciones tradicionales** de manera predeterminada `this` está en el ámbito de `window`:

![this funciones tradicionales](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img13.jpg)

Las **funciones flecha** no predeterminan this al ámbito o alcance de window, más bien se ejecutan en el ámbito o alcance en que se crean:

![this funciones flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img14.jpg)

En el ejemplo anterior, la función flecha no tiene su propio `this`. Se utiliza el valor `this` del ámbito léxico adjunto; las funciones flecha siguen las reglas normales de búsqueda de variables. Entonces, mientras busca `this` que no está presente en el ámbito actual, una función flecha termina encontrando el `this` de su ámbito adjunto.

### Relación con el modo estricto

Dado que `this` proviene del contexto léxico circundante, en el **modo estricto** se ignoran las reglas con respecto a `this`.

![modo estricto](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img15.jpg)

Todas las demás reglas del modo estricto se aplican normalmente.

### Funciones flecha utilizadas como métodos

Como se indicó anteriormente, las expresiones de función flecha son más adecuadas para funciones que no son métodos. Observa qué sucede cuando intentas usarlas como métodos:

![las expreciones de flecha usadas como metodo](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img16.jpg)

Las funciones flecha no tienen su propio `this`. Otro ejemplo que involucra `Object.defineProperty()`:

![ejemplo de funcion flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img17.jpg)

### `call`, `apply` y `bind`

Los métodos `call`, `apply` y `bind` **NO son adecuados** para las funciones flecha, ya que fueron diseñados para permitir que los métodos se ejecuten dentro de diferentes ámbitos, porque **las funciones flecha establecen `this` según el ámbito dentro del cual se define la función flecha**.

Por ejemplo, `call`, `apply` y `bind` funcionan como se esperaba con las funciones tradicionales, porque establecen el ámbito para cada uno de los métodos:

![call](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img18.jpg)

![apply, bind](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img19.jpg)

Con las funciones flecha, dado que la función `add` esencialmente se crea en el ámbito del `window`(global), asumirá que `this` es window.

![ejemplo de flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img20.jpg)

Quizás el mayor beneficio de usar las funciones flecha es con los métodos a nivel del DOM (`setTimeout`, `setInterval`, `addEventListener`) que generalmente requieren algún tipo de cierre, llamada, aplicación o vinculación para garantizar que la función se ejecute en el ámbito adecuado.

**Ejemplo tradicional:**

![ejemplo tradicional](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img21.jpg)

**Ejemplo de flecha:**

![ejemplo de flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img22.jpg)

### Sin enlace de `arguments`

Las funciones flecha no tienen su propio objeto `arguments`. Por tanto, en este ejemplo, `arguments` simplemente es una referencia a los argumentos del ámbito adjunto:

![arguments de flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img23.jpg)

En la mayoría de los casos, usar `parámetros rest` es una buena alternativa a usar un objeto `arguments`.

![parámetros rest de flecha](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img24.jpg)

### Uso del operador `new`

Las funciones flecha no se pueden usar como constructores y arrojarán un error cuando se usen con `new`.

![error con new](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img25.jpg)

### Uso de la propiedad `prototype`

Las funciones flecha no tienen una propiedad `prototype`.

![error con prototype](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img26.jpg)

### Uso de la palabra clave `yield`

La palabra clave `yield` no se puede utilizar en el cuerpo de una función flecha (excepto cuando está permitido dentro de las funciones anidadas dentro de ella). Como consecuencia, las funciones flecha no se pueden utilizar como generadores.

## Cuerpo de función
Las funciones flecha pueden tener un "cuerpo conciso" o el "cuerpo de bloque" habitual.

En un cuerpo conciso, solo se especifica una expresión, que se convierte en el valor de retorno implícito. En el cuerpo de un bloque, debes utilizar una instrucción `return` explícita.

![Cuerpo de función](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img27.jpg)

### Devolver objetos literales

Ten en cuenta que devolver objetos literales utilizando la sintaxis de cuerpo conciso `params => {object: literal}` no funcionará como se esperaba.

![devolver objetos literales](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img28.jpg)

Esto se debe a que el código entre llaves ({}) se procesa como una secuencia de declaraciones (es decir, `foo` se trata como una etiqueta, no como una clave en un objeto literal).

Debes envolver el objeto literal entre paréntesis:

![envolver el objeto literal](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img29.jpg)

### Saltos de línea

Una función flecha no puede contener un salto de línea entre sus parámetros y su flecha.

![Saltos de línea](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img30.jpg)

Sin embargo, esto se puede modificar colocando el salto de línea después de la flecha o usando paréntesis/llaves como se ve a continuación para garantizar que el código se mantenga bonito y esponjoso. También puedes poner saltos de línea entre argumentos.

![Saltos de línea entre argumentos](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img31.jpg)

## Orden de procesamiento

Aunque la flecha en una función flecha no es un operador, las funciones flecha tienen reglas de procesamiento especiales que interactúan de manera diferente con **prioridad de operadores** en comparación con las funciones regulares.

![Orden de procesamiento](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img32.jpg)

## Ejemplos
### Uso básico

![ejemplo de uso básico](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img33.jpg)

![ejemplo de uso básico](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/flecha-img34.jpg)