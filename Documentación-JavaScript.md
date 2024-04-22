# ¿Qué tipos de bucles hay en JavaScript?

En JavaScript, hay varios tipos de bucles que se utilizan para repetir una serie de instrucciones varias veces. Estos bucles son útiles para simplificar el código y ejecutar tareas de manera eficiente. Los bucles más comunes en JavaScript son los siguientes:

## Declaración `for`

Un ciclo `for` se repite hasta que una condición especificada se evalúe como `false`. El bucle for de JavaScript es similar al bucle `for` de Java y C.

Una declaración `for` tiene el siguiente aspecto:

![Declaración for](https://github.com/Dashazem/Images-for-wiki/blob/main/img1.jpg)

Cuando se ejecuta un bucle `for`, ocurre lo siguiente:

1. Se ejecuta la expresión de iniciación `expresiónInicial`, si existe. Esta expresión normalmente inicia uno o más contadores de bucle, pero la sintaxis permite una expresión de cualquier grado de complejidad. Esta expresión también puede declarar variables.

1. Se evalúa la expresión `expresiónCondicional`. Si el valor de `expresiónCondicional` es verdadero, se ejecutan las instrucciones del bucle. Si el valor de `condición` es falso, el bucle `for` termina. (Si la expresión `condición` se omite por completo, se supone que la condición es verdadera).

1. Se ejecuta la `instrucción`. Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones.

1. Si está presente, se ejecuta la expresión de actualización `expresiónDeActualización`.

1. El control regresa al paso 2.

### Ejemplo
En el siguiente ejemplo, la función contiene una instrucción `for` que cuenta el número de opciones seleccionadas en una lista de desplazamiento (el elemento `<select>` de HTML representa un control que proporciona un menú de opciones que permite múltiples selecciones). La instrucción `for` declara la variable `i` y la inicia a `0`. Comprueba que `i` es menor que el número de opciones en el elemento `<select>`, realiza la siguiente instrucción `if` e incrementa `i` después de cada pasada por el bucle.

### HTML
![documento HTML](https://github.com/Dashazem/Images-for-wiki/blob/main/img2.png)

## Declaración `do...while`

La instrucción `do...while` se repite hasta que una condición especificada se evalúe como falsa.

Una declaración `do...while` tiene el siguiente aspecto:

![Declaración do...while](https://github.com/Dashazem/Images-for-wiki/blob/main/img3.jpg)

`exposición` siempre se ejecuta una vez antes de que se verifique la condición. (Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones).

Si `condición` es `true`, la declaración se ejecuta de nuevo. Al final de cada ejecución, se comprueba la condición. Cuando la condición es `false`, la ejecución se detiene y el control pasa a la declaración que sigue a `do...while`.

### Ejemplo

En el siguiente ejemplo, el bucle `do` itera al menos una vez y se repite hasta que `i` ya no sea menor que `5`.

![Ejemplo bucle do...while](https://github.com/Dashazem/Images-for-wiki/blob/main/img4.jpg)

## Declaración `while`

Una declaración `while` ejecuta sus instrucciones siempre que una condición especificada se evalúe como `true`. Una instrucción `while` tiene el siguiente aspecto:

![Declaración while](https://github.com/Dashazem/Images-for-wiki/blob/main/img5.jpg)

Si la `condición` se vuelve `false`, la instrucción dentro del bucle se deja de ejecutar y el control pasa a la `instrucción` que sigue al bucle.

La prueba de condición ocurre antes de que se ejecute la `expresión` en el bucle. Si la condición devuelve `true`, se ejecuta la `expresión` y la `condición` se prueba de nuevo. Si la condición devuelve `false`, la ejecución se detiene y el control se pasa a la instrucción que sigue a `while`.

Para ejecutar varias instrucciones, usa una declaración de bloque (`{ ... }`) para agrupar esas declaraciones.

### Ejemplo 1

El siguiente ciclo del `while` se repite siempre que `n` sea menor que `3`:

![Ejemplo1 ciclo while](https://github.com/Dashazem/Images-for-wiki/blob/main/img6.jpg)

Con cada iteración, el bucle incrementa `n` y agrega ese valor a `x`. Por lo tanto, `x` y `n` toman los siguientes valores:
* 	Después de la primera pasada: `n = 1` y `x = 1`
* 	Después de la segunda pasada: `n = 2` y `x = 3`
* 	Después de la tercera pasada: `n = 3` y `x = 6`

Después de completar la tercera pasada, la condición `n < 3` ya no es `true`, por lo que el bucle termina.

### Ejemplo 2

Evita los bucles infinitos. Asegúrate de que la condición en un bucle eventualmente se convierta en `false`; de lo contrario, el bucle nunca terminará. Las declaraciones en el siguiente bucle `while` se ejecutan indefinidamente porque la condición nunca se vuelve `false`:

![Evita los bucles infinitos](https://github.com/Dashazem/Images-for-wiki/blob/main/img7.jpg)

## Declaración `label`

Una `label` proporciona una instrucción con un identificador que te permite hacer referencia a ella en otra parte de tu programa. Por ejemplo, puedes usar una etiqueta para identificar un bucle y luego usar las declaraciones `break` o `continue` para indicar si un programa debe interrumpir el bucle o continuar su ejecución. La sintaxis de la instrucción etiquetada es similar a la siguiente:  `label : instrucción`

El valor de `label` puede ser cualquier identificador de JavaScript que no sea una palabra reservada. 
La `declaración` que identifica a una etiqueta puede ser cualquier enunciado.

### Ejemplo

En este ejemplo, la etiqueta `markLoop` identifica un bucle `while`.

`markLoop: while (theMark === true) { doSomething(); }`

## Declaración `break`

Usa la instrucción `break` para terminar un bucle, `switch` o junto con una declaración etiquetada.

* 	Cuando usas `break` sin una etiqueta, inmediatamente termina el `while`, `do-while`, `for` o `switch` y transfiere el control a la siguiente declaración.
* 	Cuando usas `break` con una etiqueta, termina la declaración etiquetada especificada.

La sintaxis de la instrucción `break` se ve así:

![la instrucción break](https://github.com/Dashazem/Images-for-wiki/blob/main/img8.jpg)

1. 	La primera forma de la sintaxis termina el bucle envolvente más interno o el `switch`.
1. 	La segunda forma de la sintaxis termina la instrucción etiquetada específica.

### Ejemplo 1

El siguiente ejemplo recorre en iteración los elementos de un arreglo hasta que encuentra el índice de un elemento cuyo valor es `theValue`:

![ejemplo1](https://github.com/Dashazem/Images-for-wiki/blob/main/img9.jpg)

### Ejemplo 2: romper una etiqueta

![ejemplo2](https://github.com/Dashazem/Images-for-wiki/blob/main/img10.jpg)

## Declaración `continue`

La instrucción `continue` se puede usar para reiniciar un `while`, `do-while`, `for`, o declaración `label`.

*	Cuando utilizas `continue` sin una etiqueta, finaliza la iteración actual del `while`, `do-while` o `for` y continúa la ejecución del bucle con la siguiente iteración. A diferencia de la instrucción `break`, `continue` no termina la ejecución del bucle por completo. En un bucle `while`, vuelve a la condición. En un bucle `for`, salta a la `expresión-incremento`.
*	Cuando usas `continue` con una etiqueta, se aplica a la declaración de bucle identificada con esa etiqueta.

La sintaxis de la instrucción `continue` se parece a la siguiente:

`continue [label];`

### Ejemplo 1

El siguiente ejemplo muestra un bucle `while` con una instrucción `continue` que se ejecuta cuando el valor de `i` es `3`. Por lo tanto, `n` toma los valores `1`, `3`, `7` y `12`.

![bucle while con una instrucción continue](https://github.com/Dashazem/Images-for-wiki/blob/main/img11.jpg)

### Ejemplo 2

Una declaración etiquetada `checkiandj` contiene una declaración etiquetada `checkj`. Si se encuentra `continue`, el programa termina la iteración actual de `checkj` y comienza la siguiente iteración. Cada vez que se encuentra `continue`, `checkj` reitera hasta que su condición devuelve `false`. Cuando se devuelve `false`, el resto de la instrucción `checkiandj` se completa y `checkiandj` reitera hasta que su condición devuelve `false`. Cuando se devuelve `false`, el programa continúa en la declaración que sigue a `checkiandj`.

Si `continue` tuviera una etiqueta de `checkiandj`, el programa continuaría en la parte superior de la declaración `checkiandj`.

![ejemplo2 declaración etiquetada](https://github.com/Dashazem/Images-for-wiki/blob/main/img12.jpg)

## Declaración `for...in`

La instrucción `for...in` itera una variable especificada sobre todas las propiedades enumerables de un objeto. Para cada propiedad distinta, JavaScript ejecuta las instrucciones especificadas. Una declaración for...in tiene el siguiente aspecto:

![instrucción for...in](https://github.com/Dashazem/Images-for-wiki/blob/main/img13.jpg)

### Ejemplo

La siguiente función toma como argumento un objeto y el nombre del objeto. Luego itera sobre todas las propiedades del objeto y devuelve una cadena que enumera los nombres de las propiedades y sus valores.

![función](https://github.com/Dashazem/Images-for-wiki/blob/main/img14.jpg)

Para un objeto `car` con propiedades `make` y `model`, `result` sería:

![result](https://github.com/Dashazem/Images-for-wiki/blob/main/img15.jpg)

### Arrays
Aunque puede ser tentador usar esto como una forma de iterar sobre los elementos `Array`, la instrucción `for...in` devolverá el nombre de sus propiedades definidas por el usuario además de los índices numéricos.

Por lo tanto, es mejor usar un bucle `for` tradicional con un índice numérico cuando se itera sobre arreglos, porque la instrucción `for...in` itera sobre las propiedades definidas por el usuario además de los elementos del arreglo, si modificas el objeto `Array` (tal como agregar propiedades o métodos personalizados).

## Declaración `for...of`

La declaración `for...of` crea un bucle que se repite sobre **objetos iterables** (incluidos `Array`, `Map` (en-US), `Set`, objetos `arguments` y así sucesivamente), invocando un bucle de iteración personalizado con declaraciones que se ejecutarán para el valor de cada distinta propiedad.

![declaración for...of](https://github.com/Dashazem/Images-for-wiki/blob/main/img16.jpg)

El siguiente **ejemplo** muestra la diferencia entre un bucle `for...of` y un bucle `for...in`. Mientras que `for...in` itera sobre los nombres de propiedad, `for...of` itera sobre los valores de propiedad:

![la diferencia entre un bucle for...of y un bucle for...in](https://github.com/Dashazem/Images-for-wiki/blob/main/img17.jpg)

Los bucles en JavaScript se utilizan para ejecutar código repetidamente, automatizando tareas que requieren iteraciones. Por ejemplo, recorrer elementos de un array, imprimir números en secuencia, comprobar condiciones en un formulario, entre otros. Son herramientas fundamentales para la programación, permitiendo repetir tareas de forma eficiente y controlada. 