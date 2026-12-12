---
titulo: "Funciones de primera clase y clausuras"
curso: "Lenguajes de programación"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Funciones de primera clase y clausuras

*Una función que solo se puede llamar es una subrutina. Una función que se puede pasar, devolver y guardar es un valor, y ese pequeño cambio obliga a responder una pregunta difícil: cuando una función sale del lugar donde nació, ¿qué pasa con los nombres que usaba? La respuesta, la clausura, es código más el entorno donde se escribió, y con ella Ceiba 0.3 gana funciones, recursión y listas, y puede escribir `primos.ceiba` completo con `filter`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html.

El material de Computación está en proceso de curado: puede tener errores.

## Funciones como valores: pasarlas, devolverlas y guardarlas

En el [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html) Ceiba aprendió a darle nombre a un valor. Falta lo más útil: darle nombre a un **cálculo** que todavía no se hizo, para repetirlo con otros datos. Eso es una función. La novedad de este capítulo no es que Ceiba tenga funciones (todo lenguaje las tiene), sino que sean **valores**, iguales de ciudadanos que los números.

> **Imagínalo así.** Una receta escrita en una tarjeta. Puedes guardarla en una caja con otras (una lista), prestársela a un cocinero para que la use con sus ingredientes (pasarla como argumento) o pedirle a un chef que **te escriba una tarjeta nueva** a tu medida (devolverla como resultado). Una función de primera clase es esa tarjeta: no hace falta cocinar para manipularla. En un lenguaje donde las funciones no son de primera clase, la receta está pegada a la pared de la cocina y solo se puede ir allí a seguirla.

Se dice que una construcción es de **primera clase** (*first-class*, término de Christopher Strachey, 1967) si se puede pasar como argumento, devolver como resultado, guardar en estructuras de datos y ligar a un nombre, sin restricciones. En C las funciones no cumplen del todo: se pueden pasar y guardar como **punteros a función** (*function pointers*), pero no se pueden crear nuevas en tiempo de ejecución con datos propios. En Lisp (*List Processing*, 1958), ML (*Meta Language*, 1973), JavaScript, Python, Java (desde 2014, con las lambdas), C++ (desde 2011), Go y Rust, sí.

### Ceiba 0.3

La versión 0.3 agrega a Ceiba:

| Se escribe | Significa |
|---|---|
| `fun x -> e` | una función de un parámetro (`Fun`) |
| `fun x y -> e` | azúcar de `fun x -> fun y -> e` |
| `f x y` | aplicación (`App`) por yuxtaposición, asociativa a la izquierda: `(f x) y` |
| `let f x y = e in …` | azúcar de `let f = fun x -> fun y -> e in …` |
| `let rec f x = e in …` | `f` puede llamarse a sí misma en `e` (`LetRec`) |
| `[]`, `x :: xs`, `[1, 2, 3]` | listas (`Nil`, `Cons`); el literal es azúcar de `1 :: 2 :: 3 :: []` |
| `cabeza`, `cola`, `es_vacia` | las tres primitivas de listas |

Además, un programa puede empezar con **declaraciones de nivel superior** (`let` y `let rec` sin `in`) seguidas de la expresión final, que es su valor: se traducen a `let … in` anidados, como se vio en el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html).

Toda función de Ceiba tiene **un solo parámetro**. La de dos, `fun x y -> x + y`, es en realidad una función que recibe `x` y **devuelve otra función** que recibe `y`. Esa forma se llama **currificación** (*currying*, por Haskell Curry; la idea es de Moses Schönfinkel, 1924), y tiene una ventaja inmediata: aplicar una función a menos argumentos de los que espera es válido y da otra función, la **aplicación parcial** (*partial application*):

```
let suma x y = x + y        -- suma : int -> (int -> int)
let suma5 = suma 5          -- suma5 es la función «y -> 5 + y»
suma5 10 + suma 1 2         -- 15 + 3 = 18
```

Con funciones como valores se pueden escribir cosas que antes eran imposibles: recibir una función, devolverla y guardarla en una lista.

```
let dos_veces f x = f (f x)                       -- recibe una función
dos_veces (fun n -> n * n) 3                      -- 81: aplica «elevar al cuadrado» dos veces

let componer f g = fun x -> f (g x)               -- devuelve una función
let doble = fun x -> x * 2
let mas_tres = fun x -> x + 3
componer doble mas_tres 4                         -- doble (mas_tres 4) = 14

let triple = fun x -> x * 3
map (fun f -> f 10) [doble, triple]               -- las funciones viven en una lista: [20, 30]
```

En `componer`, la función devuelta usa `f` y `g`, parámetros de `componer`, y `componer` ya terminó cuando se la llama: ¿dónde están `f` y `g` en ese momento? Es la sección siguiente. Para repasar funciones desde cero, está [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html), y la recursión, en [su capítulo 11](https://aaramirez.github.io/fundamentos-programacion/11-recursion.html).

## La clausura: código más el entorno donde nació

Cuando se **evalúa** `fun y -> x + y` no se ejecuta nada: el resultado es un valor, que debe llevar todo lo necesario para ejecutarse **más tarde**. Eso incluye el cuerpo `x + y` y el parámetro `y`, pero también el valor de `x`, que no es parámetro y viene del entorno donde la función está escrita. Peter Landin llamó **clausura** (*closure*, 1964) a este paquete, porque «cierra» la expresión abierta: le da valores a sus variables libres.

**Definición 5.1** (clausura). Una **clausura** es un par $\langle \lambda x.\, e,\, \rho \rangle$: el código de una función (parámetro $x$ y cuerpo $e$) junto con el entorno $\rho$ que estaba activo cuando se evaluó. Es un valor de Ceiba, igual que un número.

La regla de evaluación de una función es la más corta del curso, y la de aplicación es donde se usa el entorno guardado. Con alcance estático, que es el de Ceiba (capítulo 4):

$$
\dfrac{}{\rho \vdash \texttt{fun } x \to e \Downarrow \langle \lambda x.\, e,\, \rho \rangle}\;\textsf{E-Fun}
$$

$$
\dfrac{\rho \vdash e_1 \Downarrow \langle \lambda x.\, e,\, \rho' \rangle \quad \rho \vdash e_2 \Downarrow v_2 \quad \rho',\, x \mapsto v_2 \vdash e \Downarrow v}{\rho \vdash e_1\; e_2 \Downarrow v}\;\textsf{E-App}
$$

`E-Fun` **captura** el entorno $\rho$ actual. `E-App` evalúa la función y el argumento en el entorno de quien llama, y luego evalúa el cuerpo en $\rho'$ (**el entorno guardado en la clausura**), no en $\rho$, más el parámetro. Esa única diferencia con el alcance dinámico del capítulo 4 es todo el alcance estático. Con esas dos reglas, el evaluador de referencia en TypeScript gana dos casos:

```
case "Fun":
  // E-Fun: la clausura guarda el entorno donde nació la función
  return { clase: "clausura", param: e.param, cuerpo: e.cuerpo, entorno };
case "App": {
  const f = evaluar(e.fn, entorno) as Clausura;
  const arg = evaluar(e.arg, entorno);
  // E-App: el cuerpo se evalúa en el entorno de la clausura, NO en el de quien llama
  return evaluar(f.cuerpo, { nombre: f.param, valor: arg, padre: f.entorno });
}
```

Con ellas, el ejemplo del capítulo 4 queda resuelto sin adivinar: la clausura `f` captura el entorno donde `x = 1`, y al llamarla el marco `y = 10` **cuelga de ese entorno** y no del que tiene `x = 100`. Así `x + y` da $1 + 10 = 11$.

### Una clausura sobrevive a quien la creó

El contador de Ceiba es una función que construye otra. Ceiba 0.3 no tiene mutación (llega en el capítulo 12), así que este «contador» no cuenta solo: recuerda de dónde partió.

```
let crear_contador inicio = fun paso -> inicio + paso in
let desde_diez = crear_contador 10 in
desde_diez 5
```

Se evalúa a 15. Llamar `crear_contador 10` crea un marco con `inicio = 10` y evalúa `fun paso -> inicio + paso` en él: la clausura resultante **guarda** ese marco y se devuelve. La llamada termina; si los marcos vivieran solo en una pila, `inicio = 10` se destruiría. Pero `desde_diez` todavía lo necesita: al llamarla con 5, el cuerpo busca `inicio` en el entorno capturado y lo encuentra. El marco sobrevivió a la función que lo creó.

*Diagrama: **Quién sobrevive después de `crear_contador 10`.** Tres momentos, cada uno con la pila de llamadas a la izquierda y el montículo a la derecha. 1: dentro de la llamada, la pila tiene el programa y el marco `inicio = 10` encima, y el **montículo** (*heap*, la zona de memoria cuyos objetos no mueren al volver de una función) tiene ese marco. 2: la llamada ya volvió y la pila solo tiene el programa, pero el marco `inicio = 10` (en naranja) sigue en el montículo, porque la clausura `desde_diez` lo apunta con una flecha. 3: al llamar `desde_diez 5`, la pila tiene un marco `paso = 5` cuyo padre es el marco `inicio`, no el programa. En un lenguaje con solo pila, el marco habría desaparecido en el segundo momento.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-1))

> **Laboratorio interactivo: Crea un contador con una clausura y mira el entorno que captura, vivo después de que la función terminó**
>
> Pulsa «Paso siguiente» y sigue las tres columnas: marcos del entorno activo y de la pila (azul), marcos que sobreviven solo porque una clausura los captura (naranja) y marcos que nadie alcanza (punteados). Cuando `crear_contador` devuelve su clausura, su marco `inicio = 10` pasa de azul a naranja. Prueba «Dos contadores»: cada uno captura su propio `inicio`.
>
> Cada caja es un marco del entorno: su nombre, su valor y, en una clausura, la flecha ↗#k hacia el marco que capturó. Avanza hasta que `crear_contador` termine: su marco con `inicio` pasa de la columna azul a la naranja. Si el lenguaje guardara los marcos solo en una pila, ese marco ya habría desaparecido y `desde_diez 5` no podría dar 15.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-lab-1

### Práctica (en la terminal): Una clausura de Python por dentro

Vas a escribir en Python el contador de Ceiba y a mirar qué guarda la función devuelta. Necesitas Python 3 instalado; guarda el script como `clausuras.py`.

```
def crear_contador(inicio):
    def contador(paso):
        return inicio + paso
    return contador

desde_diez = crear_contador(10)
print(desde_diez(5))
print(desde_diez.__code__.co_freevars)
print(desde_diez.__closure__[0].cell_contents)

fs = [lambda: i for i in range(3)]
print([f() for f in fs])
```

```
# Windows (PowerShell)
python clausuras.py

# macOS y Linux
python3 clausuras.py
```

1. Ejecuta el comando y lee las cuatro líneas que imprime.
2. Cambia `crear_contador(10)` por `crear_contador(100)` y vuelve a ejecutar.
3. Cambia la última función a `[lambda i=i: i for i in range(3)]` y mira la lista.

**Qué observar:** `desde_diez(5)` imprime 15 aunque `crear_contador` ya terminó: la función guarda sus variables libres. `co_freevars` lista los nombres capturados, `('inicio',)`, y `__closure__` guarda una **celda** con el valor, 10. La última lista imprime `[2, 2, 2]` y no `[0, 1, 2]`: Python captura la **variable** `i`, no su valor, y las tres funciones comparten la misma celda, que al final del bucle vale 2. Con el truco `i=i`, cada función copia el valor como argumento por omisión y da `[0, 1, 2]`. En Ceiba esa diferencia no existe, porque sin mutación una variable no cambia; reaparece en el capítulo 12.

### Una clausura solo necesita lo que usa

Una clausura guarda un entorno entero, pero solo consultará los nombres libres de su cuerpo. Esa observación es la base de cómo los compiladores implementan clausuras: en vez de guardar un puntero al entorno completo (como hace nuestro intérprete), pueden copiar **solo los valores de las variables libres** de la función. Se puede demostrar que no se pierde nada. Dos entornos **concuerdan** en un conjunto de nombres $S$ si dan valores equivalentes a todos los nombres de $S$; y dos valores son **equivalentes** ($\approx$) si son iguales (números y booleanos) o si son clausuras con el mismo código cuyos entornos concuerdan en las variables libres de ese código.

**Lema 5.2** (coincidencia). Sea $e$ una expresión de Ceiba sin `let rec`, y sean $\rho$, $\rho'$ entornos que concuerdan en $\mathrm{FV}(e)$. Si $\rho \vdash e \Downarrow v$, existe $v' \approx v$ con $\rho' \vdash e \Downarrow v'$.

**Demostración · [Lema 5.2](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-lema-coincidencia).** Por inducción en la derivación de $\rho \vdash e \Downarrow v$. Constantes: $v' = v$. Variable $x$: está en $\mathrm{FV}(e)$, así que $\rho(x) \approx \rho'(x)$ y se toma $v' = \rho'(x)$. Operaciones y `if`: las subexpresiones tienen sus variables libres contenidas en $\mathrm{FV}(e)$, la hipótesis da valores equivalentes, y en números y booleanos equivalente es igual, así que el resultado es el mismo (y la rama elegida por un `if` también). `let x = e_1 in e_2`: la hipótesis para $e_1$ da $v_1' \approx v_1$; los entornos $(\rho, x \mapsto v_1)$ y $(\rho', x \mapsto v_1')$ concuerdan en $\mathrm{FV}(e_2)$, porque para $x$ valen $v_1 \approx v_1'$ y para cualquier otro nombre de $\mathrm{FV}(e_2)$, que está en $\mathrm{FV}(e)$, concuerdan $\rho$ y $\rho'$; la hipótesis para $e_2$ termina el caso. `fun x -> b`: los resultados son $\langle \lambda x.\, b,\, \rho \rangle$ y $\langle \lambda x.\, b,\, \rho' \rangle$, con el mismo código y entornos que concuerdan en $\mathrm{FV}(e)$, que es justo lo que pide la equivalencia. Aplicación $e_1\, e_2$: por hipótesis, $e_1$ da en $\rho'$ una clausura $\langle \lambda y.\, b,\, \sigma' \rangle \approx \langle \lambda y.\, b,\, \sigma \rangle$ (mismo código, con $\sigma$ y $\sigma'$ concordando en $\mathrm{FV}(\lambda y.\, b)$) y $e_2$ da $v_2' \approx v_2$. El cuerpo se evaluó en $(\sigma, y \mapsto v_2)$; esos entornos y $(\sigma', y \mapsto v_2')$ concuerdan en $\mathrm{FV}(b)$, porque $\mathrm{FV}(b) \subseteq \mathrm{FV}(\lambda y.\, b) \cup \{y\}$; la hipótesis aplicada a la derivación del cuerpo, que es más pequeña, da $v' \approx v$ con $\sigma',\, y \mapsto v_2' \vdash b \Downarrow v'$, y por `E-App` se tiene $\rho' \vdash e_1\, e_2 \Downarrow v'$. $\blacksquare$

∎

En palabras: si dos entornos se parecen en lo que el programa va a mirar, el programa no nota la diferencia. La consecuencia es la **clausura plana** (*flat closure*): guardar solo los valores de las variables libres, sin perder significado. Es lo que hacen los compiladores de OCaml y de varios Scheme en la **conversión de clausuras** (*closure conversion*), tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html), y evita retener en memoria un marco enorme del que solo se necesitaba una variable.

## Recursión: `letrec` y el entorno circular

Una función recursiva se llama a sí misma por su nombre. Probemos en Ceiba el factorial con un `let` normal:

```
let fact = fun n -> if n == 0 then 1 else n * fact (n - 1) in
fact 3
```

Con alcance estático, esto falla con `Error: variable no ligada: fact`. La razón está en las reglas: el valor `fun n -> …` se evalúa **antes** de que el `let` ligue `fact` (el `let` no es recursivo), así que la clausura captura un entorno donde `fact` aún no existe. Con alcance dinámico el mismo programa funciona (por accidente: cuando se llama a `fact`, el nombre `fact` ya está en el entorno de quien llama), y es una de las razones por las que los primeros Lisp, de alcance dinámico, sintieron menos urgencia por una construcción recursiva aparte (aun así, Lisp 1.5 traía `LABEL` para nombrar una función anónima recursiva). El laboratorio del capítulo 4 lo muestra. Con alcance estático hay que pedir la recursión de forma explícita, con `let rec`:

```
let rec fact n = if n == 0 then 1 else n * fact (n - 1) in
fact 3                        -- 6
```

La regla `E-LetRec` define un entorno $\rho'$ que se incluye a sí mismo: el marco de `fact` contiene una clausura cuyo entorno capturado **es ese mismo marco**.

$$
\dfrac{\rho' = \rho,\; f \mapsto \langle \lambda x.\, e_1,\, \rho' \rangle \qquad \rho' \vdash e_2 \Downarrow v}{\rho \vdash \texttt{let rec } f = \texttt{fun } x \to e_1 \texttt{ in } e_2 \Downarrow v}\;\textsf{E-LetRec}
$$

Fíjate en que $\rho'$ aparece a ambos lados de la primera premisa: el entorno se define en términos de sí mismo. En el intérprete no hay manera de construirlo en un solo paso con marcos inmutables, así que se hace en dos: se crea el marco con un valor provisional, se evalúa la función **dentro de ese marco** (la clausura captura el marco) y se **corrige** el marco para que apunte a la clausura. Es la única mutación del intérprete:

```
case "LetRec": {
  const marco = { nombre: e.nombre, valor: 0 as Valor, padre: entorno }; // valor provisional
  marco.valor = evaluar(e.valor, marco);   // la clausura captura el marco que la contiene
  return evaluar(e.cuerpo, marco);
}
```

Los dos objetos se apuntan entre sí: el marco guarda la clausura y la clausura guarda el marco. Es un **ciclo** en memoria: el entorno circular del título.

*Diagrama: **El entorno circular de `let rec`.** A la izquierda, el entorno de afuera, vacío. Un marco `fact` (#1) tiene como padre ese entorno; su valor es una clausura `fun n -> …` dibujada como una caja aparte. De la clausura sale una flecha de vuelta al marco #1: es su entorno capturado. La flecha del marco a la clausura y la de la clausura al marco forman un ciclo. Debajo, la comparación con `let` normal: la clausura captura el entorno de afuera, donde `fact` no existe, y no hay ciclo.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-2))

Con ese ciclo, cada llamada recursiva encuentra a `fact` en el entorno de la clausura. Un detalle que sorprende: los marcos de las llamadas recursivas **no se apilan unos sobre otros**. El marco `n = 3` y el marco `n = 2` tienen como padre el mismo marco de `fact`, porque se evalúa el cuerpo en el entorno capturado, no en el del llamador:

*Diagrama: **`fact 3`: una rama por llamada.** Del marco de `fact` (#1), con su clausura circular, cuelgan cuatro marcos hermanos: `n = 3` (#2), `n = 2` (#3), `n = 1` (#4) y `n = 0` (#5), uno por llamada. Cada uno tiene como padre el marco #1 (la flecha apunta a #1), y no al marco de la llamada anterior. A la derecha, el cálculo: $3 \cdot (2 \cdot (1 \cdot 1)) = 6$ con cuatro llamadas a `fact`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-3))

Ceiba solo admite una función a la derecha del `=` en `let rec`: `let rec x = x + 1 in x` no tiene sentido (el valor de `x` depende de sí mismo) y el intérprete lo rechaza. La alternativa sin ciclos ni mutación es calcular la recursión como un **punto fijo**, con el combinador $Y$ del [capítulo 6](https://aaramirez.github.io/lenguajes-de-programacion/06-calculo-lambda.html) y el teorema de Kleene del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html).

Un ciclo de objetos no lo libera un contador de referencias (cada objeto sigue apuntado por el otro): hace falta un **recolector de basura** (*garbage collector*) que trace ciclos, tema de [Compiladores](https://aaramirez.github.io/compiladores/temario.html).

## Funciones de orden superior: `map`, `filter` y `fold` escritas en Ceiba

Una **función de orden superior** (*higher-order function*) es una que recibe funciones como argumentos o las devuelve. Con ellas se abstrae una forma de recorrer los datos, y se deja afuera lo que cambia: qué hacer con cada elemento. Tres bastan para casi todo recorrido de una lista, y Ceiba las trae escritas en el propio lenguaje, como un **preludio** (*prelude*): no son primitivas, son el código que sigue.

```
let rec map f xs =
  if es_vacia xs then []
  else f (cabeza xs) :: map f (cola xs)

let rec filter p xs =
  if es_vacia xs then []
  else if p (cabeza xs) then cabeza xs :: filter p (cola xs)
  else filter p (cola xs)

let rec fold f acc xs =
  if es_vacia xs then acc
  else fold f (f acc (cabeza xs)) (cola xs)
```

`map f xs` aplica `f` a cada elemento y junta los resultados; `filter p xs` conserva los elementos para los que el **predicado** `p` da `true`; `fold f acc xs` (en español, **pliegue**; en otros lenguajes `reduce` o `foldl`) recorre la lista de izquierda a derecha con un **acumulador**: empieza con `acc`, y en cada elemento calcula el acumulador nuevo `f acc x`. Todo se compone con aplicación parcial:

```
map (fun x -> x * x) [1, 2, 3, 4]              -- [1, 4, 9, 16]
let suma = fold (fun a x -> a + x) 0           -- suma : lista de enteros -> entero
suma [1, 2, 3, 4]                              -- 10
let invertir = fold (fun a x -> x :: a) []
invertir [1, 2, 3]                             -- [3, 2, 1]
fold (fun a x -> a - x) 100 [1, 2, 3]          -- ((100 - 1) - 2) - 3 = 94
```

`suma` e `invertir` no mencionan la lista: son `fold` con tres de sus argumentos puestos, y la lista llega después. `fold` también explica por qué estas dos son parientes: cada una cambia solo la función y el valor inicial.

*Diagrama: **`fold` con `suma` sobre `[1, 2, 3, 4]`.** Una fila de cinco cajas con el acumulador: 0 al empezar y luego 1, 3, 6 y 10. Entre cada par, una flecha rotulada con el elemento que entra: `f 0 1`, `f 1 2`, `f 3 3` y `f 6 4`, donde `f` es `fun a x -> a + x`. Abajo, la lista que se va consumiendo: `[1, 2, 3, 4]`, `[2, 3, 4]`, `[3, 4]`, `[4]` y `[]`. La última llamada a `fold`, con la lista vacía, devuelve el acumulador, 10. En total son 5 llamadas a `fold`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-4))

Para recorrer una lista de $n$ elementos, `map`, `filter` y `fold` hacen $n + 1$ llamadas a sí mismos: una por elemento y una más para la lista vacía. Esa cuenta se usa en la sección siguiente.

Estas funciones también obedecen leyes que permiten reescribir programas sin ejecutarlos. La más conocida dice que dos `map` seguidos son un solo `map` de la composición, y se demuestra por inducción en la lista, como en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html):

**Teorema 5.3** (fusión de map). Para funciones totales `f` y `g` y toda lista finita `xs`, `map f (map g xs)` y `map (fun x -> f (g x)) xs` dan la misma lista.

**Demostración · [Teorema 5.3](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-teo-fusion).** Sea $h = $ `fun x -> f (g x)`. Por inducción en la longitud de `xs`. Si `xs` es `[]`, `map g []` es `[]` y `map f []` es `[]`; el otro lado también es `map h [] = []`. Si `xs` es `x :: resto`, por la definición de `map`, `map g (x :: resto)` es `g x :: map g resto`, y entonces `map f (g x :: map g resto)` es `f (g x) :: map f (map g resto)`. Por la hipótesis de inducción para `resto`, `map f (map g resto)` es `map h resto`. Del otro lado, `map h (x :: resto)` es `h x :: map h resto`, y `h x` es `f (g x)`. Los dos lados son `f (g x) :: map h resto`. $\blacksquare$

∎

La ley no es una curiosidad: los compiladores la usan para fusionar recorridos y evitar la lista intermedia (eliminación de estructuras intermedias, *deforestation*, en Haskell; los adaptadores perezosos de los iteradores de Rust).

### Práctica (en el navegador): `map`, `filter` y `fold` en el *playground* de OCaml

Vas a escribir las tres funciones en el *playground* público de OCaml (ocaml.org/play), sin instalar nada, y a compararlas con las de la biblioteca estándar.

```
let rec map f xs = match xs with [] -> [] | x :: resto -> f x :: map f resto;;
let rec fold f acc xs = match xs with [] -> acc | x :: resto -> fold f (f acc x) resto;;
let suma = fold (+) 0;;
suma [1; 2; 3; 4];;
List.map (fun x -> x * x) [1; 2; 3; 4];;
List.filter (fun x -> x mod 2 = 0) [1; 2; 3; 4];;
List.fold_left (fun a x -> a - x) 100 [1; 2; 3];;
```

1. Pega las líneas en el editor del *playground* y pulsa «Run». La salida muestra, para cada línea, el tipo y el valor.
2. Cambia el `0` de `suma` por `100` y vuelve a evaluar `suma [1; 2; 3; 4]`.
3. Quita `rec` de la definición de `map` y vuelve a ejecutar.

**Qué observar:** OCaml imprime los tipos que infiere: `map : ('a -> 'b) -> 'a list -> 'b list`, que dice que `map` sirve para cualquier par de tipos, y `suma : int list -> int`. Con el acumulador inicial 100, la suma da 110. `List.fold_left (fun a x -> a - x) 100 [1; 2; 3]` da 94, igual que el `fold` de Ceiba: el mismo pliegue por la izquierda. Quitar `rec` da `Unbound value map`: el mismo error que Ceiba da con `variable no ligada`. Los tipos de `map` y de `fold` son el tema del capítulo 10.

## `primos.ceiba` con `filter` y una clausura

Ahora `primos.ceiba` queda completo en su versión 0.3, la que acompañará al curso hasta el capítulo 10:

```
-- primos.ceiba, versión 0.3
let rec filter p xs =
  if es_vacia xs then []
  else if p (cabeza xs) then cabeza xs :: filter p (cola xs)
  else filter p (cola xs)

let rec rango a b =
  if a > b then [] else a :: rango (a + 1) b

let es_primo n =
  let rec sin_divisor d =
    if d * d > n then true
    else if n % d == 0 then false
    else sin_divisor (d + 1)
  in n >= 2 && sin_divisor 2

filter es_primo (rango 1 30)
```

El resultado es `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`. Hay tres clausuras que mirar. `filter` recibe como `p` la clausura de `es_primo`, cuyo entorno guardado es el de las declaraciones anteriores (`rango` y `filter`). Cada llamada a `es_primo n` crea una clausura **nueva**, `sin_divisor`, que captura el `n` de esa llamada y a sí misma (es un `let rec`): una función definida dentro de otra que usa una variable de la de afuera, el uso más común de una clausura en el código de todos los días.

*Diagrama: **Los entornos de `primos.ceiba` cuando se prueba si 29 es primo.** Una cadena de marcos del más reciente al más antiguo: `d = 2`, `sin_divisor` (que se apunta a sí mismo), `n = 29`, `rango`, `filter` y el entorno vacío. Un corchete naranja marca lo que guarda la clausura `sin_divisor`: su propio marco y todo lo que hay detrás. Uno morado marca lo que guarda la clausura `es_primo`: solo `rango` y `filter`. Al buscar `n` desde el cuerpo se saltan dos marcos, el de `d` y el de `sin_divisor`. La numeración de los marcos es esquemática: el laboratorio los numera en su propio orden de creación.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-5))

### Las cuentas

La versión del capítulo 1 cuenta cuántas llamadas hace el programa. Se justifica con una propiedad de `filter`, que es como la de `map`:

**Lema 5.4** (llamadas de filter). Si `xs` tiene $n$ elementos y `p` termina siempre, `filter p xs` hace exactamente $n + 1$ llamadas a `filter` (contando la inicial) y $n$ llamadas a `p`.

**Demostración · [Lema 5.4](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#c5-lema-filter).** Por inducción en $n$. Si $n = 0$, `es_vacia xs` es `true` y se devuelve `[]`: una llamada a `filter` y ninguna a `p`, que son $0 + 1$ y $0$. Si $n > 0$, `filter p xs` llama una vez a `p (cabeza xs)` y después, sea cual sea el resultado, hace exactamente una llamada recursiva `filter p (cola xs)` (en las dos ramas), sobre una lista de $n - 1$ elementos. Por inducción, esa llamada hace $n$ llamadas a `filter` y $n - 1$ a `p`. En total: $1 + n$ llamadas a `filter` (la actual y las de adentro) y $1 + (n - 1) = n$ a `p`. $\blacksquare$

∎

`rango 1 30` produce una lista de 30 elementos y `filter es_primo` la recorre, así que hay $30 + 1 = 31$ llamadas a `filter` y 30 a `es_primo`. `rango` hace 31 llamadas: $a = 1, \dots, 30$ producen un elemento cada una y $a = 31$ devuelve la lista vacía. Falta `sin_divisor`: por cada $n$ de 2 a 30 se prueba $d = 2, 3, \dots$ hasta encontrar un divisor o hasta que $d^2 > n$, y para $n = 1$, `n >= 2` es `false` y `&&` en cortocircuito no llama a `sin_divisor`. Las cuentas por $n$ suman 55:

| Familia | $n$ | Llamadas a `sin_divisor` por cada $n$ | Suma |
|---|---|---|---|
| `n` par (2 a 30, salvo el 2) | 4, 6, …, 30 | 1 (divide por 2) | 14 |
| el 2 y el 3 | 2, 3 | 1 y 1 (ya $2 \cdot 2 > n$) | 2 |
| compuestos impares | 9, 15, 21, 25, 27 | 2, 2, 2, 4, 2 | 12 |
| primos 5 y 7 | 5, 7 | 2 y 2 | 4 |
| primos 11 y 13 | 11, 13 | 3 y 3 | 6 |
| primos 17, 19, 23 | 17, 19, 23 | 4, 4, 4 | 12 |
| el primo 29 | 29 | 5 ($d = 2, 3, 4, 5, 6$) | 5 |
| **Total** |  |  | **55** |

La suma por familias es $14 + 2 + 12 + 4 + 6 + 12 + 5 = 55$, y el 1 no llama.

### Con una clausura que se arma a la medida

Lo que hace útil a `filter` es que el predicado es un parámetro. Se puede armar uno a la medida con una función que **devuelve** una función. Por ejemplo, para quedarse con los primos mayores que 10:

```
let mayor_que m = fun n -> n > m

filter (mayor_que 10) (filter es_primo (rango 1 30))
```

`mayor_que 10` es una clausura: su código es `n > m` y su entorno guardado tiene `m = 10`. El resultado es `[11, 13, 17, 19, 23, 29]`, con 42 llamadas a `filter` en total: 31 del filtro de primos y 11 del segundo, que recorre los 10 primos. Y con `fold` se pueden sumar los primos: `fold (fun a x -> a + x) 0 (filter es_primo (rango 1 30))` da 129, con 11 llamadas a `fold`.

> **Laboratorio interactivo: `primos.ceiba` en el intérprete: sigue cada llamada a `filter` y la clausura que recibe**
>
> Pulsa «Ejecutar programa»: el contador muestra 31 llamadas a `filter`, 31 a `rango`, 30 a `es_primo` y 55 a `sin_divisor`. Elige una llamada a `filter`: el primer dibujo es su entorno (`xs`, el `p` recibido y los nombres globales) y el segundo, la clausura `sin_divisor` que `es_primo` creó para el primer elemento. Con la variante «mayor que 10» las llamadas a `filter` suben a 42.
>
> Cada llamada a `filter` recibe el predicado `p` (aquí, una clausura) y una lista. El dibujo de arriba es el entorno que captura la clausura `p`; el de abajo es el de la clausura `sin_divisor`, que `es_primo` crea de nuevo en cada llamada y que recuerda su `n` y a sí misma. Mueve la llamada con el selector o con los botones. Edita el programa: las cuentas se recalculan.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-lab-2

## El problema de los *funarg*: por qué las clausuras obligan a guardar entornos en el montículo

Las clausuras parecen naturales hoy, pero costaron una década de trabajo. En los primeros Lisp, una función podía recibir otra (un **argumento funcional**, *funarg*) y devolverla, y la implementación no sabía qué entorno asociarle. En 1970, Joel Moses describió el problema en «The Function of FUNCTION in LISP» y distinguió dos casos:

- **Funarg hacia abajo** (*downward funarg*): una función se pasa **a** otra, como el predicado que recibe `filter`. La función pasada vive menos que quien la creó, así que el entorno que necesita todavía está en la pila cuando se la usa. Algol 60 y Pascal permitían esto, con un puntero a la cadena de marcos de la pila (el *static link*).
- **Funarg hacia arriba** (*upward funarg*): una función se **devuelve** o se guarda y sobrevive a quien la creó, como `desde_diez`. Su entorno ya no está en la pila: tiene que seguir existiendo en otro lado.

Un lenguaje con pila de llamadas, como C, no puede dar el segundo caso sin ayuda: al volver de `crear_contador`, su marco se pisa con el de la siguiente llamada, y una clausura que lo apunte lee basura. Las soluciones son tres, y los lenguajes reales usan las tres:

1. **Prohibirlo**: C no tiene funciones anidadas en el estándar, y Pascal clásico no permitía devolver funciones.
2. **Guardar el entorno en el montículo** y dejar que lo libere un recolector de basura, cuando nadie lo apunta. Es lo que hacen Scheme, ML, JavaScript, Python, Go y Haskell, y lo que hace nuestro intérprete: los marcos son objetos con puntero al padre. Los compiladores optimizan con el **análisis de escape** (*escape analysis*): si una clausura no sale de su función, el marco puede quedarse en la pila (Go lo hace así).
3. **Copiar lo que se usa**, la clausura plana de la sección 2: Java guarda **una copia** de los valores de las variables locales que la lambda usa, que por eso deben ser *efectivamente finales* (*effectively final*: no se pueden reasignar, porque la copia no vería el cambio).

En C++, `[&]` captura por referencia y, si la lambda sale de su función, **apunta a un marco muerto**; `[=]` copia. En Rust, el verificador de préstamos rechaza esa clausura, y `move` la obliga a quedarse con los valores ([Rust](https://aaramirez.github.io/rust/temario.html) lo estudia a fondo). La pila de marcos en el hardware está en [Arquitectura del computador](https://aaramirez.github.io/arquitectura-del-computador/07-funciones-y-pila.html).

*Diagrama: **Cómo captura cada lenguaje.** Una tabla con seis filas. C: puntero a función, sin entorno; no hay funarg hacia arriba. Pascal y Algol 60: funarg hacia abajo con enlace estático a la pila; no se pueden devolver funciones. Python, JavaScript, OCaml y Scheme: el entorno vive en el montículo y lo libera el recolector. Java: copia de las variables locales, que deben ser efectivamente finales. C++: elige el programador, `[=]` copia y `[&]` toma referencias, que pueden quedar colgando. Rust: `move` o préstamos, y el verificador rechaza la referencia que sobrevive al marco.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html#05-diagrama-6))

> **En la práctica.** **Dónde vive esto.** Un retorno de llamada (*callback*) de JavaScript, `onClick={() => contar(n)}` en React o un decorador de Python es una clausura. De ahí un error conocido: en React, una función capturada en un *render* viejo guarda el valor de `n` de ese momento (una **clausura rancia**, *stale closure*). También es la base de las **continuaciones** (capítulo 13) y de los **objetos como clausuras** (capítulo 14).

## Ejercicios

**Ejercicio 5.1** ★☆☆. Evalúa a mano `let componer f g = fun x -> f (g x) in let doble = fun x -> x * 2 in let mas_tres = fun x -> x + 3 in componer doble mas_tres 4`. ¿Qué entorno captura la función devuelta por `componer`?

**Pista**

`componer doble mas_tres` es una aplicación parcial: crea una clausura con el marco de `f` y `g`. Aplica esa clausura a 4.

**Solución**

`componer doble mas_tres` crea los marcos `f = doble` y `g = mas_tres`, y devuelve la clausura de `fun x -> f (g x)`, que **guarda** esos marcos. Al aplicarla a 4, se crea el marco `x = 4`, hijo del que tiene `f` y `g`. `g x` es `mas_tres 4 = 7` y `f 7` es `doble 7 = 14`. El resultado es 14.

**Ejercicio 5.2** ★☆☆. ¿Qué da `let a = 1 in let f = fun x -> x + a in let a = 2 in f 0` en Ceiba? ¿Y si el alcance fuera dinámico? Di en cuál de los dos casos `f` captura el valor 2.

**Pista.** La clausura de `f` guarda el entorno que había cuando se evaluó `fun x -> x + a`.

**Solución.** En Ceiba, 1: `f` guardó el entorno con `a = 1`, y el `a = 2` posterior no la afecta. Con alcance dinámico daría 2, porque el cuerpo se evalúa en el entorno de quien llama, donde el `a` más reciente vale 2. En ningún caso la clausura «captura» el 2: en el dinámico no captura nada.

**Ejercicio 5.3** ★★☆. Dibuja los marcos de `let suma x y = x + y in suma 3 4`. ¿Cuántas clausuras se crean y cuántos marcos?

**Pista**

`let suma x y = …` es `let suma = fun x -> fun y -> x + y`. Aplicar `suma 3` evalúa la función de afuera y devuelve la de adentro.

**Solución.** Clausuras: la de `fun x -> …` (al ligar `suma`), y la de `fun y -> …` (al llamar con `x = 3`): dos. Marcos: `suma` (hijo del entorno exterior), el de `x = 3` y el de `y = 4`: tres. El de `x = 3` **no** es hijo del de `suma`: la clausura de `fun x` se creó con un `let` no recursivo, y guardó el entorno exterior, así que ese es su padre. El de `y = 4` es hijo del de `x = 3`, porque la clausura de `fun y` guardó el marco de `x`. El cuerpo `x + y` encuentra `y` en el marco más reciente y `x` en su padre: $3 + 4 = 7$.

**Ejercicio 5.4** ★★☆. Escribe en Ceiba, usando solo `fold`, las funciones `longitud` (cuántos elementos tiene una lista) y `maximo_o_cero` (el mayor de una lista de enteros no negativos, con 0 si está vacía). Evalúa `fold (fun a x -> a - x) 100 [1, 2, 3]` y explica por qué no es `1 - (2 - (3 - 100))`.

**Pista.** La función de `fold` recibe primero el acumulador y después el elemento. El valor inicial de `maximo_o_cero` es 0.

**Solución**

`let longitud = fold (fun a x -> a + 1) 0`; `let maximo_o_cero = fold (fun a x -> if x > a then x else a) 0`. El `fold` de Ceiba plega **por la izquierda**: `fold f (f acc x) resto`. Entonces `fold (fun a x -> a - x) 100 [1, 2, 3]` es $((100 - 1) - 2) - 3 = 94$. El plegado por la derecha, `foldr`, daría $1 - (2 - (3 - 100)) = -98$.

**Ejercicio 5.5** ★★☆. Explica por qué `let fact = fun n -> if n == 0 then 1 else n * fact (n - 1) in fact 3` falla con alcance estático y funciona con dinámico. ¿Qué cambia en el entorno con `let rec`?

**Pista.** Mira qué entorno captura la clausura de `fact` en cada caso.

**Solución.** Con `let`, la clausura captura el entorno de afuera, en el que `fact` todavía no está ligado; al llamar a `fact (n - 1)`, el cuerpo se evalúa en ese entorno y no encuentra `fact`: `Error: variable no ligada: fact`. Con alcance dinámico el cuerpo se evalúa en el entorno de quien llama, donde `fact` ya está ligado, y funciona. Con `let rec`, el marco de `fact` se crea **antes** de evaluar la función y la clausura lo captura: el marco y la clausura se apuntan entre sí.

**Ejercicio 5.6** ★★★. Demuestra por inducción en `xs` que, para toda función total `f` y todo `g`, `fold f a (map g xs)` da lo mismo que `fold (fun acc x -> f acc (g x)) a xs`, para todo acumulador `a`.

**Pista.** Generaliza sobre `a`: la hipótesis de inducción debe valer para cualquier acumulador, porque la llamada recursiva cambia el acumulador.

**Solución.** Sea $h = $ `fun acc x -> f acc (g x)`. Por inducción en `xs`, para todo `a`. Si `xs = []`: `map g []` es `[]` y `fold f a []` es `a`; del otro lado, `fold h a []` también es `a`. Si `xs = x :: resto`: `map g xs` es `g x :: map g resto`, y `fold f a (g x :: map g resto)` es `fold f (f a (g x)) (map g resto)`. Por la hipótesis con el acumulador `f a (g x)`, eso es `fold h (f a (g x)) resto`. Del otro lado, `fold h a (x :: resto)` es `fold h (h a x) resto`, y `h a x` es `f a (g x)`. Los dos son iguales. $\blacksquare$

## La idea clave

Una clausura es código más entorno: así una función lleva consigo los nombres que usaba. El alcance estático se implementa en una línea, evaluando el cuerpo en el entorno guardado y no en el de quien llama; la recursión se consigue con un entorno circular, donde el marco de la función contiene una clausura que apunta al mismo marco. Las funciones de orden superior (`map`, `filter`, `fold`) abstraen recorridos y se escriben en el propio lenguaje, y `primos.ceiba` queda completo. El precio es de memoria: como una clausura puede sobrevivir a la función que creó su entorno, los marcos no pueden vivir solo en una pila.

## Pruébate

### Pruébate

- **¿Qué es una clausura?**
  Respuesta: Un par formado por el código de una función (parámetro y cuerpo) y el entorno que estaba activo cuando se evaluó. Es un valor, y le permite a la función usar después los nombres de su entorno.
- **¿En qué entorno se evalúa el cuerpo de una función al llamarla, con alcance estático?**
  Respuesta: En el entorno guardado en su clausura, extendido con el parámetro, no en el entorno de quien la llama. Con alcance dinámico se usaría el de quien llama.
- **¿Por qué `let fact = fun n -> … fact (n - 1) …` falla con alcance estático?**
  Respuesta: Porque la clausura captura el entorno anterior al `let`, donde `fact` todavía no está ligado. `let rec` crea el marco antes y la clausura lo captura, de modo que `fact` sí se encuentra.
- **¿Qué es un entorno circular?**
  Respuesta: Un marco que guarda una clausura cuyo entorno capturado es ese mismo marco: el marco y la clausura se apuntan entre sí. Es la manera de implementar `let rec` con marcos.
- **¿Qué es un funarg hacia arriba y qué problema causa?**
  Respuesta: Una función que se devuelve o se guarda y sobrevive a quien la creó. Su entorno ya no puede estar en la pila de llamadas, así que debe guardarse en el montículo o copiarse en la clausura.
- **¿Cuántas llamadas a `filter` hace `filter es_primo (rango 1 30)`?**
  Respuesta: 31: una por cada uno de los 30 elementos y una más con la lista vacía.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la conversión de clausuras (*closure conversion*) y la elevación de lambdas (*lambda lifting*)?
   Pista: busca «closure conversion lambda lifting compilers».
2. ¿Qué es la optimización de llamadas de cola (*tail call optimization*) y por qué `fold` la necesita en listas largas?
   Pista: busca «proper tail calls Scheme».
3. ¿Cómo encuentra Pascal una variable de una función que la contiene (el *static link* o el *display*) y por qué eso basta para los funarg hacia abajo?
   Pista: busca «static link display nested procedures».
4. ¿Cómo se extiende `let rec` a funciones que se llaman entre sí (`let rec f … and g …`) y cómo cambia el entorno circular?
   Pista: busca «mutual recursion letrec environment».
5. ¿Cómo libera un recolector de marcado y barrido (*mark and sweep*) los ciclos de marcos que un contador de referencias no puede liberar?
   Pista: busca «mark and sweep garbage collection cycles».

## Para saber más

### Para saber más

- [Funarg problem, Wikipedia](https://en.wikipedia.org/wiki/Funarg_problem) · los dos casos de Moses y las soluciones, en inglés
- [Structure and Interpretation of Computer Programs, sección 3.2](https://sarabander.github.io/sicp/html/3_002e2.xhtml) · el modelo de entornos del libro clásico de Abelson y Sussman, con los marcos que se dibujan en este capítulo
- [Programming Languages: Application and Interpretation](https://www.plai.org/) · «Lenguajes de programación: aplicación e interpretación», el intérprete con clausuras y entornos, libro libre de Krishnamurthi, en inglés
- [Closures, The Rust Programming Language](https://doc.rust-lang.org/book/ch13-01-closures.html) · cómo Rust captura el entorno por préstamo o por movimiento, en inglés
