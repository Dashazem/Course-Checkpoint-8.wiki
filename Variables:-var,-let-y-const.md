# ¿Cuáles son las diferencias entre const, let y var?

JavaScript ES6 trajo como una de sus más grandes actualizaciones nuevas formas de declarar variables: let y const; veamos junto a var, cuales son sus diferencias y cuando utilizar cada una de ellas.

## Básicos de variables `var`

Antes de ES6 la única forma de crear variables en JavaScript era con la palabra `var`

![variable var](https://github.com/Dashazem/Images-for-wiki/blob/main/img18.jpg)

JavaScript es lo que se conoce como un lenguaje dinámico, eso quiere decir (entre otras cosas) que las variables se crean conforme el programa se ejecuta y el tipo de dato de la variable es almacenada en el valor y no en la variable como tal, por lo tanto puedes crear variables que almacenen diferentes tipos de datos sin tener que declararlos de alguna forma en especial como en otros lenguajes tales como Java o C.

Algunos **ejemplos**, NOTA: _el texto después de // es un comentario_

![ejemplos variable var](https://github.com/Dashazem/Images-for-wiki/blob/main/img19.jpg)

Puedes notar como utilizamos siempre la palabra `var`, seguida de un nombre y finalmente asignamos un valor, a diferencia de otros lenguajes no es necesario especificar un tipo de dato en JavaScript.

Con `var` también puedes crear una variable sin asignarle un valor al momento de crearla.

![var sin valor](https://github.com/Dashazem/Images-for-wiki/blob/main/img20.jpg)

Y asignar el valor después basado en alguna condición o asignar el valor dependiendo del resultado de una función.

![asignación valor var](https://github.com/Dashazem/Images-for-wiki/blob/main/img21.jpg)

También en `var` es posible asignar el valor a una variable y después re-escribirlo:

![re-escribir valor var](https://github.com/Dashazem/Images-for-wiki/blob/main/img22.jpg)

De esta forma la variable `edad` fue creada con el valor `18`, pero en algún otro lugar del código puede ser re-escrita o un valor nuevo asignado.

### El problema de `var` (Scope)

Uno de los grandes problemas de las variables con `var` es lo que en JavaScript se conoce como `Scope`, el scope es básicamente en que parte de nuestro programa una variable y su valor son accesibles por otro código.

Veamos un **ejemplo**, si escribes el siguiente código en tu terminal:

![código para terminal](https://github.com/Dashazem/Images-for-wiki/blob/main/img23.jpg)

Notarás que en ambos casos se imprime el valor de `'Pedro'`, si bien da la impresión de que estamos reescribiendo la variable `nombre` ( o creando una nueva variable) puedes notar que la que esta fuera del `if` (considerado un Scope Global) también muestra el valor de la que esta dentro, esto hacia que muchos desarrolladores que venian de otros lenguajes como C#, Java o C, consideraran a JavaScript un lenguaje mal diseñado.

## Variables con `let`

Las diferencias entre `var` y `let` son mínimas. Ambas pueden guardar cualquier tipo de dato sin declarar que tipo de dato guardarán, el mismo código que utilizamos anteriormente puede ser utilizado con `let`:

![variable let](https://github.com/Dashazem/Images-for-wiki/blob/main/img24.jpg)

También en `let`, una variable puede ser creada sin tener un valor de inicio.

![variable let sin valor](https://github.com/Dashazem/Images-for-wiki/blob/main/img25.jpg)

y asignarlo más delante:

![asignación valor let](https://github.com/Dashazem/Images-for-wiki/blob/main/img26.jpg)

Al igual que en `var`, se puede re-asignar un valor a a pesar de crear la variable con un valor previo.

![reasignación de valor let](https://github.com/Dashazem/Images-for-wiki/blob/main/img27.jpg)

Entonces, si `var` y `let` son muy similares ¿En qué se diferencían? `El Scope`.

### Las variables `let` y el Scope

Utilizando `let` el Scope de las variables está definido por las llaves `{ }` de un `if` o una función, utilizando el mismo código anterior pero ahora con `let` dentro del bloque:

![diferencia entre var y let](https://github.com/Dashazem/Images-for-wiki/blob/main/img28.jpg)

Notarás que el resultado es: `Pedro dentro del IF` y `Juan fuera del IF`, por lo tanto puedes ver que a diferencia de `var`, cuando utilizas `let` el valor no se reescribe y se preserva el valor del bloque de código ( o `función`), lo cual es mucho mejor resultado y lo esperado.

Si en ambos casos utilizas `let` nombre tendrás un error, ya que estarás creando 2 variables con el mismo nombre – que también puede llegar a ser confuso y se puede considerar una contradicción – pero es normal tener un error si creas una variable global con un nombre y otra dentro de un bloque con el mismo nombre.

## Variables con `const`

Finalmente tenemos las variables con `const`, hay diferencias muy claras con `let`.

El primero es: una variable con `const` debe tener un valor al ser creada:

![variable const](https://github.com/Dashazem/Images-for-wiki/blob/main/img29.jpg)

Si creas una variable con `const` sin valor asignado, tendrás un **error**:

![variable const sin valor](https://github.com/Dashazem/Images-for-wiki/blob/main/img30.jpg)

La segunda diferencia es: No se pueden re-asignar los valores.

![reasignación valor const](https://github.com/Dashazem/Images-for-wiki/blob/main/img31.jpg)

Si ejecutas el código anterior en la consola de tu navegador, notarás que tienes un error: `Uncaught TypeError: Assignment to constant variable`, esto es debido a que una variable con `const` no se puede re-asignar.

### Las variables `const` y el Scope
En cuanto al scope, `const` funciona igual que `let`, el scope esta definido por las llaves `{ }` y su valor estará únicamente disponible dentro de un bloque de código (`if` o `función`).

## Conclusión
Ya hoy en día se recomienda utilizar `let` y `const` únicamente, pudiste notar que prácticamente `let` y `var` son iguales, pero `let` tiene como gran ventaja tener un Scope y evitar mezclar los valores.

Sin embargo, si estas creando un proyecto que deberá funcionar en IE9 o un navegador anterior, debes tener en cuenta que `let` y `const` no son soportados por este navegador (y nunca lo serán), para ello es recomendado utilizar un transpiler que te permitirá escribir código moderno de JavaScript pero será “compilado” a una versión que sea soportada por un navegador anterior, de esta forma ya podrás utilizar la nueva sintaxis en tus proyectos.