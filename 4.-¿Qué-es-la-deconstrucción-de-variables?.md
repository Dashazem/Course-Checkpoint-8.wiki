**La deconstrucción** de variable es un concepto más amplio que incluye l**a desestructuración**. **La deconstrucción** de variable se refiere a la técnica en la que se descompone una expresión compleja en partes más simples, como por ejemplo, una lista o un objeto.

**La desestructuración**, por otro lado, es una forma específica de **deconstrucción de variable** que se utiliza en lenguajes de programación como JavaScript o Python para extraer valores de objetos o arreglos de manera más sencilla.

# Sintaxis

La sintaxis de desestructuración es una expresión de JavaScript que permite desempacar valores de arreglos o propiedades de objetos en distintas variables.

![sintaxis de desestructuracion](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img1.jpg)

# Descripción

Las expresiones de objetos y arreglos literales proporcionan una manera fácil de crear paquetes de datos _ad hoc_.

![sintaxis de desestructuracion2](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img2.jpg)

La desestructuración utiliza una sintaxis similar, pero en el lado izquierdo de la asignación para definir qué valores desempacar de la variable origen.

![sintaxis de desestructuracion3](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img3.jpg)

Esta capacidad es similar a las características presentes en lenguajes como Perl y Python.

# Ejemplos
## Desestructuración de arreglos
### Asignación básica de variables

![Asignación básica de variables](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img4.jpg)

### Asignación separada de la declaración

A una variable se le puede asignar su valor mediante una desestructuración separada de la declaración de la variable.

![Asignación separada de la declaración](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img5.jpg)

### Valores predeterminados

A una variable se le puede asignar un valor predeterminado, en el caso de que el valor desempacado del arreglo sea `undefined`.

![Valores predeterminados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img6.jpg)

### Intercambio de variables

Los valores de dos variables se pueden intercambiar en una expresión de desestructuración.

Sin desestructurar la asignación, intercambiar dos valores requiere una variable temporal (o, en algunos lenguajes de bajo nivel, el algoritmo del truco XOR-swap).

![Intercambio de variables](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img7.jpg)

### Analizar un arreglo devuelto por una función

Siempre ha sido posible devolver un arreglo desde una función. La desestructuración puede hacer que trabajar con un valor de retorno de arreglo sea más conciso.

En este ejemplo, `f()` devuelve los valores `[1, 2]` como su salida, que se puede procesar en una sola línea con desestructuración.

![Analizar un arreglo devuelto por una función](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img8.jpg)

### Ignorar algunos valores devueltos

Puedes ignorar los valores de retorno que no te interesan:

![Ignorar algunos valores devueltos](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img9.jpg)

También puedes ignorar todos los valores devueltos:

![Ignorar todos valores devueltos](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img10.jpg)

### Asignar el resto de un arreglo a una variable

Al desestructurar un arreglo, puedes desempacar y asignar la parte restante a una variable usando el patrón `rest` o:

![Asignar el resto de un arreglo a una variable](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img11.jpg)

Ten en cuenta que se lanzará un `SyntaxError` si se usa una coma final en el lado derecho con un elemento `rest` o:

![SyntaxError](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img12.jpg)

### Desempacar valores coincidentes con una expresión regular

Cuando el método de expresión regular `exec()` encuentra una coincidencia, devuelve un arreglo que contiene primero toda la parte coincidente de la cadena y luego las partes de la cadena que coinciden con cada grupo entre paréntesis en la expresión regular. La desestructuración te permite desempacar fácilmente las partes de este arreglo, ignorando la coincidencia completa si no es necesaria.

![Desempacar valores coincidentes](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img13.jpg)

## Desestructuración de objetos
### Asignación básica

![Asignación básica](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img14.jpg)

### Asignación sin declaración

A una variable se le puede asignar su valor con desestructuración separada de su declaración.

![Asignación sin declaración](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img15.jpg)

**Nota**: Los paréntesis `(...)` alrededor de la declaración de asignación son obligatorios cuando se usa la desestructuración de un objeto literal sin una declaración.

`{a, b} = {a: 1, b: 2}` no es una sintaxis independiente válida, debido a que `{a, b}` en el lado izquierdo se considera un bloque y no un objeto literal.

Sin embargo, `({a, b} = {a: 1, b: 2})` es válido, al igual que `const {a, b} = {a: 1, b: 2}`

tu expresión `( ... )` debe estar precedida por un punto y coma o se puede usar para ejecutar una función en la línea anterior.

### Asignar a nuevos nombres de variable

Una propiedad se puede desempacar de un objeto y asignar a una variable con un nombre diferente al de la propiedad del objeto.

![Asignar a nuevos nombres de variable](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img16.jpg)

Aquí, por ejemplo, `const {p: foo} = o` toma del objeto `o` la propiedad llamada `p` y la asigna a una variable local llamada `foo`.

### Valores predeterminados

A una variable se le puede asignar un valor predeterminado, en el caso de que el valor desempacado del objeto sea `undefined`.

![Valores predeterminados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img17.jpg)

### Asignar nombres a nuevas variables y proporcionar valores predeterminados

Una propiedad puede ser ambas

* Desempacada de un objeto y asignada a una variable con un nombre diferente.
* Se le asigna un valor predeterminado en caso de que el valor desempacado sea `undefined`.

![asignar nombres y valores predeterminados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img18.jpg)

### Desempacar campos de objetos pasados como parámetro de función

![Desempacar campos de objetos pasados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img19.jpg)

Esto desempaca el `id`, `displayName` y `firstName` del objeto `user` y los imprime.

### Establecer el valor predeterminado de un parámetro de función

![Establecer el valor predeterminado](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img20.jpg)

**Nota**: En la firma de la función para **`drawChart`** anterior, el lado izquierdo desestructurado se asigna a un objeto literal vacío en el lado derecho: `{size = 'big', coords = {x: 0, y: 0}, radius = 25} = {}`. También podrías haber escrito la función sin la asignación del lado derecho. Sin embargo, si omites la asignación del lado derecho, la función buscará al menos un argumento para ser proporcionado cuando se invoca, mientras que en su forma actual, simplemente puedes llamar a **`drawChart()`** sin proporcionar ningún parámetro. El diseño actual es útil si deseas poder llamar a la función sin proporcionar ningún parámetro, el otro puede ser útil cuando deseas asegurarte de que se pase un objeto a la función.

### Desestructuración de arreglos y objetos anidados

![Desestructuración de arreglos y objetos anidados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img21.jpg)

### Iteración `for...of` y desestructuración

![Iteración for...of y desestructuración1](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img22.jpg)
![Iteración for...of y desestructuración2](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img23.jpg)

### Nombres de propiedades de objetos calculados y desestructuración

Los nombres de propiedad calculados, como en un **Objeto literal**, se pueden usar con la desestructuración.

![Los nombres de propiedad calculados](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img24.jpg)

### Rest en la desestructuración de objetos

La propuesta **Propiedades rest/propagación para ECMAScript** (etapa 4) agrega la sintaxis `rest` para desestructurar. Las propiedades de `rest` recopilan las claves de propiedades enumerables restantes que aún no han sido seleccionadas por el patrón de desestructuración.

![Rest en la desestructuración de objetos](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img25.jpg)

### Identificador de JavaScript no válido como nombre de propiedad

La desestructuración se puede utilizar con nombres de propiedad que no son identificadores válidos en JavaScript proporcionando un identificador alternativo que sea válido.

![Identificador de JavaScript no válido](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img26.jpg)

### Desestructuración combinada de arreglos y objetos

La desestructuración de arreglos y objetos se puede combinar. Supongamos que deseas manipular el tercer elemento del siguiente arreglo `props`, y luego deseas la propiedad `name` en el objeto, puedes hacer lo siguiente:

![Desestructuración combinada de arreglos y objetos](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img27.jpg)

### Se busca la cadena de prototipos al desestructurar el objeto

Al deconstruir un objeto, si no se accede a una propiedad en sí misma, continuará buscando a lo largo de la cadena de prototipos.

![la cadena de prototipos al desestructurar el objeto](https://github.com/Dashazem/Images-for-wiki/blob/main/destruc-img28.jpg)
