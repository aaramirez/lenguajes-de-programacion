---
titulo: "Tipos algebraicos, coincidencia de patrones y subtipos"
curso: "Lenguajes de programación"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tipos algebraicos, coincidencia de patrones y subtipos

*Con enteros, booleanos y funciones no se modela casi nada: una forma geométrica puede ser un círculo o un rectángulo, y un resultado puede ser un valor o un fallo. Este capítulo agrega a Ceiba las dos maneras de combinar tipos, el «y» y el «o», la coincidencia de patrones con una prueba de que no se olvidó ningún caso, y la teoría de los subtipos: cuándo un tipo puede usarse donde se pide otro, y por qué una función de perros no es una función de animales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta el [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html) los datos de Ceiba eran enteros, booleanos, listas y funciones, y el verificador de tipos sabía inferir el tipo más general de cualquier programa. Falta poder describir datos propios. Este capítulo sube Ceiba a la **versión 0.7**: declaraciones `type`, constructores, tuplas, `match` y registros. A cambio de esa sintaxis, el verificador gana una capacidad nueva y valiosa: demostrar que un `match` cubre todos los casos posibles.

## Productos y sumas: por qué se llaman algebraicos

> **Imagínalo así.** Imagina dos maneras de empacar. La primera es una **bandeja con compartimientos**: un tornillo, una tuerca y una arandela, los tres a la vez. Para describir el contenido hay que decir qué hay en cada compartimiento. La segunda es una **caja con etiqueta**: dentro hay un solo objeto, y la etiqueta dice de qué clase es («paquete recogido en tienda» o «paquete enviado a domicilio»). Para describir el contenido hay que mirar la etiqueta primero y después el objeto. La bandeja es un **producto** (el «y») y la caja con etiqueta es una **suma** (el «o»). Con esas dos piezas se arma casi cualquier estructura de datos.

Un **tipo producto** (*product type*) agrupa varios valores a la vez. En Ceiba, el producto básico es la **tupla** (*tuple*): `(3, true)` tiene tipo `int * bool`, y una tupla de tres elementos tiene tipo `int * bool * string`. Un **registro** (*record*) es un producto con nombres en vez de posiciones. Un **tipo suma** (*sum type*; también *variant*, *tagged union* o «unión etiquetada») ofrece alternativas, y cada alternativa lleva una etiqueta que se llama **constructor** (*constructor*). Se declara con `type`:

```
type forma = Circulo of int | Rect of int * int
type color = Rojo | Verde | Azul
type 'a opcion = Nada | Algo of 'a
type punto = { x : int, y : int }
```

La primera línea dice: un valor de tipo `forma` es o bien `Circulo` con un entero (el radio), o bien `Rect` con un par de enteros (ancho y alto). Cada constructor lleva a lo sumo **una** carga útil (*payload*); si hay varios datos, la carga es una tupla, y `Rect of int * int` significa que `Rect` se aplica a un par: `Rect (3, 5)`. `Rojo`, `Verde` y `Azul` no llevan nada: son constantes. `'a opcion` es una suma **paramétrica**, con una variable de tipo como en el capítulo 10: puede llevar cualquier cosa o nada. El nombre de los constructores empieza con mayúscula, y el de los campos y variables con minúscula.

¿Por qué «algebraicos»? Porque los tipos se pueden **contar**, y el conteo se comporta como la aritmética. Un tipo con $n$ valores posibles tiene **cardinalidad** (*cardinality*) $n$, y se cumple lo siguiente.

**Definición 11.1** (cardinalidad de los tipos compuestos). Escribimos $|\tau|$ para el número de valores de un tipo $\tau$. Entonces $|\texttt{unit}| = 1$, $|\texttt{bool}| = 2$, y para tipos $A$ y $B$:

- el producto $A \times B$ (la tupla `A * B`) tiene $|A| \cdot |B|$ valores: hay que elegir un valor de $A$ **y** uno de $B$;
- la suma $A + B$ (dos constructores, uno con carga $A$ y otro con carga $B$) tiene $|A| + |B|$ valores: hay que elegir **uno u otro**;
- el tipo de las funciones $A \to B$ tiene $|B|^{|A|}$ valores observables: cada valor de $A$ puede ir a cualquiera de los de $B$.

Por ejemplo, `bool * bool` tiene $2 \cdot 2 = 4$ valores, `color` tiene 3, y `color * bool` tiene 6. Un tipo con dos constructores, `A of bool | B of bool * color`, tiene $2 + 6 = 8$. La función `bool -> bool` tiene $2^2 = 4$ posibilidades: la identidad, `not`, la que devuelve siempre `true` y la que devuelve siempre `false`. Y `color -> bool` tiene $2^3 = 8$. Un tipo **sin constructores** tiene 0 valores: no se puede construir ninguno, y por eso sirve para marcar lo imposible. `unit` hace de 1 en el producto: `A * unit` tiene los mismos $|A|$ valores que `A`, y la suma con el tipo vacío tampoco cambia nada. Son las leyes de la aritmética, y valen como **isomorfismos de tipos**: hay una conversión en cada dirección que no pierde información. Por ejemplo, $(A + B) \times C$ y $A \times C + B \times C$ son isomorfos, es la distributividad.

*Diagrama: **Una suma de productos.** El tipo `forma` es una suma: dos cajas con etiqueta (`Circulo` y `Rect`) de las que existe una sola a la vez. La caja `Circulo` guarda un entero. La caja `Rect` es un producto: una bandeja con dos compartimientos, ancho y alto, que existen juntos. Debajo, el conteo con un tipo pequeño: si el entero fuera un `bool`, `Circulo` tendría 2 valores, `Rect` tendría $2 \cdot 2 = 4$ y la suma tendría $2 + 4 = 6$.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-1))

La lista de Ceiba es la suma más famosa. `'a list` es `[]` **o** `x :: resto`, es decir, $L(a) = 1 + a \cdot L(a)$. Si se resuelve esa ecuación como si fuera álgebra, $L = 1/(1 - a) = 1 + a + a^2 + a^3 + \cdots$, que se lee: una lista es vacía, o tiene un elemento, o dos, o tres... Con un resultado serio: la **derivada** de un tipo (McBride) describe un recorrido con «cursor», y está en las preguntas para investigar.

Las reglas de tipos de la versión 0.7 para tuplas y constructores son las que la intuición pide. Para cada constructor $K$ declarado en `type ... T = ... | K of τ | ...`, el entorno de declaraciones $\Sigma$ recuerda que $K$ toma un $\tau$ y produce un $T$:

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \qquad \cdots \qquad \Gamma \vdash e_n : \tau_n}{\Gamma \vdash (e_1, \dots, e_n) : \tau_1 * \cdots * \tau_n}\;\textsf{T-Tupla} \qquad\qquad \dfrac{\Sigma(K) = \forall \bar\alpha.\ \tau \to T\,\bar\alpha \qquad \Gamma \vdash e : \tau[\bar\alpha := \bar\sigma]}{\Gamma \vdash K\ e : T\,\bar\sigma}\;\textsf{T-Con}
$$

La semántica de paso grande no cambia de forma: se evalúa la carga y se envuelve en el constructor, tal como se evalúan los elementos de una tupla.

$$
\dfrac{\rho \vdash e_1 \Downarrow v_1 \qquad \cdots \qquad \rho \vdash e_n \Downarrow v_n}{\rho \vdash (e_1, \dots, e_n) \Downarrow (v_1, \dots, v_n)}\;\textsf{E-Tupla} \qquad\qquad \dfrac{\rho \vdash e \Downarrow v}{\rho \vdash K\ e \Downarrow K\ v}\;\textsf{E-Con}
$$

Un valor `K v` es un valor y no se reduce más: el constructor no es una función que calcula, es una **marca**. En la sintaxis abstracta del capítulo 2 se agregan los nodos `Tupla` y `Con`, y el intérprete de TypeScript los evalúa en dos líneas (el fragmento completo está en la sección siguiente).

Un detalle de diseño: la declaración `type` es **generativa**. Si se escriben dos declaraciones con la misma forma, `type a = P | Q` y `type b = P | Q`, resultan dos tipos distintos, y el segundo oculta los constructores del primero. Un valor `P` creado después de la segunda declaración tiene tipo `b`, y pasarlo a una función que pide un `a` es un error de tipo.

## Coincidencia de patrones y la verificación de exhaustividad

Un valor de un tipo suma solo se usa **mirando su etiqueta**. La herramienta para eso es el **`match`**, la **coincidencia de patrones** (*pattern matching*): se compara un valor con una lista de **patrones**, el primero que encaja gana, y las variables del patrón quedan ligadas a las partes del valor.

```
type forma = Circulo of int | Rect of int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b

area (Rect (3, 5))
```

Como Ceiba solo tiene enteros, el área del círculo usa 3 en vez de $\pi$. `area (Rect (3, 5))` da 15. Los patrones de la versión 0.7 son estos:

$$
p \;::=\; \_ \;\mid\; x \;\mid\; n \;\mid\; \texttt{true} \;\mid\; \texttt{false} \;\mid\; \texttt{()} \;\mid\; (p, \dots, p) \;\mid\; K \;\mid\; K\ p \;\mid\; \texttt{[]} \;\mid\; p\ \texttt{::}\ p
$$

El comodín `_` encaja con todo y no liga nada; una variable $x$ encaja con todo y se liga; un literal solo encaja consigo mismo; un patrón con constructor encaja si el valor tiene ese constructor **y** la carga encaja con el subpatrón. Los patrones se anidan a la profundidad que se quiera: `Nodo (Hoja, x, Hoja)` reconoce un árbol con un solo elemento.

La semántica separa dos cosas. La primera es el juicio $v \triangleright p \rightsquigarrow \rho'$, «el valor $v$ encaja con el patrón $p$ y produce las ligaduras $\rho'$»:

$$
\dfrac{}{v \triangleright x \rightsquigarrow [x \mapsto v]}\;\textsf{M-Var} \qquad \dfrac{}{v \triangleright \_ \rightsquigarrow \emptyset}\;\textsf{M-Comodín} \qquad \dfrac{v \triangleright p \rightsquigarrow \rho'}{K\ v \triangleright K\ p \rightsquigarrow \rho'}\;\textsf{M-Con} \qquad \dfrac{v_1 \triangleright p_1 \rightsquigarrow \rho_1 \quad \cdots \quad v_n \triangleright p_n \rightsquigarrow \rho_n}{(v_1, \dots, v_n) \triangleright (p_1, \dots, p_n) \rightsquigarrow \rho_1 \cup \cdots \cup \rho_n}\;\textsf{M-Tupla}
$$

La segunda es la regla del `match`, que prueba los casos **en orden**:

$$
\dfrac{\rho \vdash e \Downarrow v \qquad v \triangleright p_i \rightsquigarrow \rho_i \qquad \forall j < i.\ v \not\triangleright p_j \qquad \rho, \rho_i \vdash e_i \Downarrow v'}{\rho \vdash \texttt{match}\ e\ \texttt{with}\ |\ p_1 \to e_1 \ |\ \cdots\ |\ p_n \to e_n \Downarrow v'}\;\textsf{E-Match}
$$

Si ningún patrón encaja, ninguna regla aplica: el programa se **atasca**, igual que `1 + true` en el capítulo 9. Los intérpretes lo muestran como un error en ejecución (en Ceiba, `Error: ningún caso del match acepta el valor …`). El fragmento de TypeScript que implementa lo anterior es corto. Hay un detalle de ingeniería: el entorno vacío es `null`, así que el fallo de la coincidencia no puede ser `null`, y se usa `undefined`.

```
// Ceiba 0.7 agrega dos clases de valor a las del capítulo 3
type Valor = number | boolean | Clausura | Lista
  | { clase: "tupla"; elems: Valor[] }
  | { clase: "con"; k: string; arg: Valor | null };

// Patrones de Ceiba 0.7
type Pat =
  | { p: "Comodin" }
  | { p: "Var"; nombre: string }
  | { p: "Num"; n: number }
  | { p: "Nil" }
  | { p: "Cons"; cabeza: Pat; cola: Pat }
  | { p: "Tupla"; elems: Pat[] }
  | { p: "Con"; k: string; arg: Pat | null };

// v ⊳ p ⇝ ρ': el entorno ampliado con las variables del patrón, o undefined si no coincide
// (el entorno vacío es null, así que el fallo no puede ser null)
function coincide(p: Pat, v: Valor, entorno: Entorno): Entorno | undefined {
  switch (p.p) {
    case "Comodin": return entorno;
    case "Var": return { nombre: p.nombre, valor: v, padre: entorno };
    case "Num": return v === p.n ? entorno : undefined;
    case "Nil": return typeof v === "object" && v.clase === "nil" ? entorno : undefined;
    case "Cons": {
      if (typeof v !== "object" || v.clase !== "cons") return undefined;
      const e1 = coincide(p.cabeza, v.cabeza, entorno);
      return e1 === undefined ? undefined : coincide(p.cola, v.cola, e1);
    }
    case "Tupla": {
      if (typeof v !== "object" || v.clase !== "tupla") return undefined;
      let e: Entorno | undefined = entorno;
      for (let i = 0; i < p.elems.length && e !== undefined; i++) e = coincide(p.elems[i], v.elems[i], e);
      return e;
    }
    case "Con":
      if (typeof v !== "object" || v.clase !== "con" || v.k !== p.k) return undefined;
      return p.arg === null ? entorno : coincide(p.arg, v.arg!, entorno);
  }
}

// en evaluar(e, entorno), los casos nuevos (los demás son los de los capítulos 3 a 5):
//   Tupla: { clase: "tupla", elems: e.elems.map(x => evaluar(x, entorno)) }
//   Con:   { clase: "con", k: e.k, arg: e.arg === null ? null : evaluar(e.arg, entorno) }
case "Match": {
  const v = evaluar(e.escrutinio, entorno);
  for (const caso of e.casos) {
    const ext = coincide(caso.pat, v, entorno);
    if (ext !== undefined) return evaluar(caso.cuerpo, ext);
  }
  throw new Error("Error: ningún caso del match acepta el valor " + mostrar(v)); // mostrar escribe un valor como texto
}
```

Con `match`, `primos.ceiba` llega a su **versión 1.0**. El único cambio es `filter`, que deja de preguntar `es_vacia`, `cabeza` y `cola` por separado y lo hace todo con un patrón:

```
-- primos.ceiba, versión 1.0
let rec filter p xs =
  match xs with
  | [] -> []
  | x :: resto -> if p x then x :: filter p resto else filter p resto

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

El resultado es el mismo, `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`: 10 primos, 31 llamadas a `filter`, 31 a `rango`, 30 a `es_primo` y 55 a `sin_divisor`. El tipo inferido de `filter` también es el mismo, `('a -> bool) -> 'a list -> 'a list`. Lo que cambió es la **seguridad**: en la versión 0.3, `cabeza xs` sobre una lista vacía era un error en ejecución que dependía de acordarse de preguntar `es_vacia` antes. Con el patrón `x :: resto`, las variables `x` y `resto` solo existen en el caso en que la lista **no** es vacía, así que el error no se puede escribir.

Queda la pregunta incómoda: ¿y si el programador olvida un caso? Si en `filter` se borrara la línea `| [] -> []`, la primera llamada con una lista vacía se atascaría, y solo en esa ejecución. Se quiere un verificador que lo avise **antes**, y eso es la **verificación de exhaustividad** (*exhaustiveness check*): un `match` es **exhaustivo** si todo valor posible de su tipo encaja con algún patrón. La versión práctica la publicó Luc Maranget en 2007 («Warnings for pattern matching») y es la que usan OCaml y, con variantes, Rust y muchos otros.

La idea es la misma que el análisis por casos. Se organizan los patrones de los casos en una **matriz** $P$, una fila por caso y una columna por componente del valor (para una tupla, una columna por elemento; para una carga con constructor, las columnas se ensanchan al «abrir» el constructor). Un vector de patrones $q$ es **útil** respecto a $P$ si existe un valor que encaja con $q$ y con **ninguna** fila de $P$. Con eso:

- el `match` es exhaustivo si y solo si el comodín $(\_)$ **no** es útil respecto a la matriz de sus casos;
- el caso $i$ es **redundante** (nunca se ejecuta) si $p_i$ **no** es útil respecto a las filas anteriores.

La función $\mathrm{util}(P, q)$ se calcula por casos sobre el primer patrón de $q$. Se necesita la **especialización** $S(c, P)$: las filas de $P$ que aplican cuando el primer valor empieza con el constructor $c$, con el constructor «abierto» (sus argumentos pasan a ser columnas) y las filas con comodín en el primer lugar expandidas con tantos comodines como argumentos tenga $c$.

1. Si $q$ no tiene columnas: $\mathrm{util}(P, ()) = (P \text{ no tiene filas})$. Un vector vacío encaja con el valor vacío, y encaja con alguna fila si hay filas.
2. Si $q_1 = c(r_1, \dots, r_a)$: $\mathrm{util}(P, q) = \mathrm{util}(S(c, P),\ (r_1, \dots, r_a, q_2, \dots))$.
3. Si $q_1 = \_$ y los constructores que aparecen en la primera columna de $P$ forman la **firma completa** del tipo (todos los constructores): $\mathrm{util}(P, q) = \bigvee_c \mathrm{util}(S(c, P),\ (\_^a, q_2, \dots))$, donde $a$ es la aridad de $c$.
4. Si $q_1 = \_$ y la firma **no** está completa: $\mathrm{util}(P, q) = \mathrm{util}(D(P),\ (q_2, \dots))$, con la **matriz por defecto** $D(P)$: las filas con comodín en la primera columna, sin esa columna.

**Teorema 11.2** (corrección de la prueba de utilidad). Para toda matriz $P$ y vector $q$ de patrones del mismo tipo, $\mathrm{util}(P, q)$ es verdadero si y solo si existe un vector de valores que encaja con $q$ y con ninguna fila de $P$. En particular, $\mathrm{util}(P, (\_))$ es falso exactamente cuando el `match` de matriz $P$ es exhaustivo.

**Demostración · [Teorema 11.2](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-util).** Por inducción sobre la medida $\mu(P, q) = (s, n)$ con el orden lexicográfico, donde $s$ es la suma de los tamaños de todos los patrones de $P$ y de $q$ (el comodín y las variables miden 0, y $c(p_1, \dots, p_a)$ mide $1 + \sum_i |p_i|$) y $n$ es el número de columnas de $q$. Es un orden bien fundado, y en cada llamada recursiva la medida decrece, como se comprueba en cada caso.

*Caso 1.* Sin llamadas recursivas. Con cero columnas hay un único vector de valores, el vacío, que encaja con $q = ()$. Encaja con alguna fila si y solo si $P$ tiene al menos una, así que existe un valor sin fila si y solo si $P$ no tiene filas.

*Caso 2.* Un vector de valores $(c(w_1, \dots, w_a), v_2, \dots)$ encaja con $q$ si y solo si $(w_1, \dots, w_a, v_2, \dots)$ encaja con $(r_1, \dots, r_a, q_2, \dots)$. Encaja con una fila $f$ de $P$ si y solo si $f$ tiene $c(s_1, \dots, s_a)$ en el primer lugar y $(w, v_2, \dots)$ encaja con $(s, f_2, \dots)$, o $f$ tiene $\_$ en el primer lugar y $(v_2, \dots)$ encaja con $(f_2, \dots)$, lo que equivale a que $(w, v_2, \dots)$ encaje con $(\_^a, f_2, \dots)$. Esas son exactamente las filas de $S(c, P)$. Un valor sin fila para $(P, q)$ es entonces un valor sin fila para $(S(c, P), q')$. La medida decrece: $q$ pierde el constructor $c$ (1 menos en $s$), y $S(c, P)$ no tiene patrones de más, porque las filas con comodín se expanden con comodines, que miden 0, y las demás pierden su $c$ o se descartan. Se aplica la hipótesis de inducción.

*Caso 3.* Un valor que encaja con $q = (\_, q_2, \dots)$ empieza con algún constructor $c$ de la firma. Por el caso 2 aplicado a cada $c$, existe un valor sin fila si y solo si existe para algún $c$. La disyunción recorre toda la firma, así que no se pierde ninguno. La medida decrece en cada llamada: $q$ no cambia de tamaño ($\_$ mide 0, igual que los $a$ comodines), pero como la firma está completa, cada constructor $c$ aparece en alguna fila de la primera columna, y esa fila pierde su $c$ al especializar; las demás filas no crecen. Así $s$ baja en 1 como mínimo.

*Caso 4.* Sea $\Sigma$ el conjunto de constructores de la primera columna de $P$, que no cubre la firma: hay un constructor $c_0 \notin \Sigma$. (Si el tipo tiene infinitos valores, como los enteros, la firma nunca está completa.) Una fila de $P$ con constructor en la primera columna no puede encajar con un valor que empiece con $c_0$; solo encajan las filas con comodín, que son las de $D(P)$. Si existe un vector $(v_2, \dots)$ sin fila de $D(P)$ que encaje con $(q_2, \dots)$, entonces $(c_0(\dots), v_2, \dots)$ encaja con $q$ y con ninguna fila de $P$. Recíprocamente, si existe un valor sin fila para $(P, q)$, sus componentes $(v_2, \dots)$ no encajan con ninguna fila de $D(P)$ (si encajaran con una, esa fila, con su comodín, habría encajado con el valor completo) y encajan con $(q_2, \dots)$. La medida decrece: $q$ pierde una columna (que medía 0), y $D(P)$ descarta filas y la primera columna, que solo tenía comodines, así que $s$ no crece y $n$ baja en 1. $\blacksquare$

∎

Un ejemplo con dos columnas. El `match` sobre un par de booleanos `match (a, b) with | (true, _) -> 1 | (_, true) -> 2` tiene la matriz $P$ de dos filas, $(\texttt{true}, \_)$ y $(\_, \texttt{true})$. Se pregunta si $q = (\_, \_)$ es útil. La primera columna de $P$ menciona solo $\texttt{true}$, que no cubre la firma $\{\texttt{true}, \texttt{false}\}$: caso 4. La matriz por defecto $D(P)$ conserva las filas con comodín en la primera columna, quitándola: queda la sola fila $(\texttt{true})$, la segunda original. Ahora se pregunta $\mathrm{util}([(\texttt{true})], (\_))$: otra vez la columna menciona solo $\texttt{true}$, firma incompleta, y la matriz por defecto no tiene filas, porque ninguna empieza con comodín. El caso 1 dice que $\mathrm{util}([\,], ())$ es verdadero: no hay filas. Así que el comodín es útil: existe un valor sin cubrir, y se lee del camino, tomando en cada columna el constructor que faltaba: $(\texttt{false}, \texttt{false})$. Un verificador real imprime justo eso: «falta `(false, false)`».

*Diagrama: **La prueba de utilidad sobre `(true, _)` y `(_, true)`.** A la izquierda, los cuatro valores posibles del par (`true,true`, `true,false`, `false,true`, `false,false`) y qué fila cubre cada uno: la primera fila cubre los dos que empiezan con `true`, la segunda cubre los dos que terminan con `true`, y el valor `false,false` queda sin cubrir (en rojo). A la derecha, el camino de la recursión: la primera columna solo menciona `true` (firma incompleta), se pasa a la matriz por defecto, que otra vez deja el caso `false` sin filas, y el vector vacío sin filas es útil.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-2))

La implementación es corta; los patrones llevan, junto a cada constructor, la **firma** de su tipo (la lista de todos los constructores con su aridad).

```
type Firma = { nombre: string; aridad: number }[]; // todos los constructores del tipo
type P = "_" | { con: string; args: P[]; firma: Firma };

const comodines = (n: number): P[] => Array.from({ length: n }, () => "_" as P);

// S(c, filas): las filas que aplican cuando el primer valor empieza con el constructor c
function especializar(filas: P[][], c: string, aridad: number): P[][] {
  const salida: P[][] = [];
  for (const [cabeza, ...resto] of filas) {
    if (cabeza === "_") salida.push([...comodines(aridad), ...resto]);
    else if (cabeza.con === c) salida.push([...cabeza.args, ...resto]);
  }
  return salida;
}

// ¿existe un valor que encaje con q y con ninguna fila?
function util(filas: P[][], q: P[]): boolean {
  if (q.length === 0) return filas.length === 0;
  const [cabeza, ...resto] = q;
  if (cabeza !== "_") return util(especializar(filas, cabeza.con, cabeza.args.length), [...cabeza.args, ...resto]);
  const vistos = filas.map(f => f[0]).filter((p): p is Exclude<P, "_"> => p !== "_");
  const firma = vistos.length > 0 ? vistos[0].firma : null;
  if (firma !== null && firma.every(s => vistos.some(p => p.con === s.nombre)))
    return firma.some(s => util(especializar(filas, s.nombre, s.aridad), [...comodines(s.aridad), ...resto]));
  const sinCabeza = filas.filter(f => f[0] === "_").map(f => f.slice(1)); // matriz por defecto
  return util(sinCabeza, resto);
}

const exhaustivo = (filas: P[][]): boolean => !util(filas, filas[0].map(() => "_" as P)); // un comodín por columna
```

Con la firma `forma` de tres constructores, un `match` que solo menciona `Circulo` y `Rect` da `exhaustivo(...) === false`, y al agregar `Triangulo` da `true`. En el peor caso es exponencial en el número de columnas, porque la rama 3 abre un camino por constructor, pero los programas reales no lo provocan.

> **Laboratorio interactivo: Agrega un caso a un tipo suma de Ceiba y mira qué `match` el verificador marca como incompletos**
>
> Elige un programa de ejemplo o escribe el tuyo: el laboratorio aplica la prueba de utilidad a cada `match` y dibuja los constructores del tipo, en verde si los casos los cubren, en ámbar si solo los cubren con una condición más fina en la carga y en rojo si faltan. Abajo salen los casos redundantes y un valor que ningún caso cubre. Empieza con `forma`, agrega un constructor `Triangulo of int * int * int` a la declaración y mira cómo `area` se marca como incompleto; después agrega el caso y vuelve a verde. Al final se ejecuta la expresión: con un caso faltante, el programa se atasca con el valor que nadie previó.
>
> El verificador aplica la prueba de utilidad de Maranget a cada `match`: si existe un valor que ningún caso cubre, el `match` es incompleto y se muestra uno. Los casos marcados «de sobra» nunca se ejecutan. Al final se ejecuta el programa de verdad: un caso que falta se convierte en un error cuando llega el valor que nadie previó.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-lab-1

### Práctica (en el navegador): Un `match` incompleto, en OCaml y en Rust

Vas a ver dos compiladores reales detectar el caso que falta, sin instalar nada.

1. Abre el *playground* de OCaml, [ocaml.org/play](https://ocaml.org/play), y pega este programa:

```
type forma = Circulo of int | Rect of int * int | Triangulo of int * int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b
```

2. Ejecútalo y lee el mensaje que aparece en la consola. Agrega la línea `| Triangulo (a, b, c) -> a + b + c` y vuelve a ejecutarlo.
3. Abre el *playground* de Rust, [play.rust-lang.org](https://play.rust-lang.org/), y pega el programa equivalente:

```
enum Forma { Circulo(i32), Rect(i32, i32), Triangulo(i32, i32, i32) }

fn area(f: Forma) -> i32 {
    match f {
        Forma::Circulo(r) => 3 * r * r,
        Forma::Rect(a, b) => a * b,
    }
}

fn main() {
    println!("{}", area(Forma::Rect(3, 5)));
}
```

4. Pulsa «Run», lee el error y agrega el caso `Forma::Triangulo(a, b, c) => a + b + c,`.

**Qué observar:** OCaml no rechaza el programa: lo acepta con una advertencia (*warning 8*, «este patrón no es exhaustivo») que además muestra un ejemplo de lo que no se cubre, algo como `Triangulo (_, _, _)`, que es el valor que construye la prueba de utilidad. Rust es más estricto: el `match` no exhaustivo es un **error** de compilación (E0004) y el programa no corre hasta cubrir el caso. En los dos, con el caso agregado el mensaje desaparece.

## Tipos recursivos: listas y árboles en Ceiba

Un tipo suma puede mencionarse a sí mismo en la carga de sus constructores. Es un **tipo recursivo** (*recursive type*). La lista es el primero que se vio; los árboles son el siguiente.

```
type 'a arbol = Hoja | Nodo of 'a arbol * 'a * 'a arbol

let maximo a b = if a > b then a else b

let rec tamano t =
  match t with
  | Hoja -> 0
  | Nodo (izq, _, der) -> 1 + tamano izq + tamano der

let rec altura t =
  match t with
  | Hoja -> 0
  | Nodo (izq, _, der) -> 1 + maximo (altura izq) (altura der)

let rec insertar x t =
  match t with
  | Hoja -> Nodo (Hoja, x, Hoja)
  | Nodo (izq, y, der) ->
      if x < y then Nodo (insertar x izq, y, der)
      else if x > y then Nodo (izq, y, insertar x der)
      else t

let rec anexar a b =
  match a with
  | [] -> b
  | x :: xs -> x :: anexar xs b

let rec en_orden t =
  match t with
  | Hoja -> []
  | Nodo (izq, x, der) -> anexar (en_orden izq) (x :: en_orden der)

en_orden (insertar 2 (insertar 3 (insertar 1 Hoja)))
```

El último programa da `[1, 2, 3]`: `insertar` mantiene el árbol ordenado (los menores a la izquierda, los mayores a la derecha) y `en_orden` lo recorre de izquierda a derecha. Fíjate en que cada función tiene **un caso por constructor**, y que el caso recursivo llama a la función sobre las partes que son del mismo tipo. Es la **recursión estructural** del capítulo 3: la forma del programa copia la forma del tipo. Los tipos que infiere el capítulo 10 son `tamano : 'a arbol -> int`, `altura : 'a arbol -> int`, `en_orden : 'a arbol -> 'a list` e `insertar : int -> int arbol -> int arbol`, porque `<` compara enteros.

*Diagrama: **Un árbol de Ceiba y su tipo.** A la izquierda, el valor `Nodo (Nodo (Hoja, 1, Hoja), 2, Nodo (Hoja, 3, Hoja))` dibujado como árbol: los constructores `Nodo` son círculos con su valor y las `Hoja` son cuadritos. Debajo, sus medidas: `tamano` = 3, `altura` = 2. A la derecha, el tipo como ecuación: $T(a) = 1 + T(a) \cdot a \cdot T(a)$, con los tres factores del producto marcados en el mismo color que las tres ramas del nodo.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-3))

¿Qué hace posible que el tipo se mencione a sí mismo, si en el capítulo 10 el verificador rechazaba `'a = 'a list` con «tipo infinito»? La diferencia es el **constructor**. Un tipo sin constructor que fuera igual a una lista de sí mismo sería un tipo infinito: $\alpha = \alpha\ \texttt{list}$ no tiene solución finita, y la comprobación de ocurrencia lo detecta. Pero en `type 'a arbol = Hoja | Nodo of ...`, la ecuación se resuelve **con una marca**: un valor de tipo `arbol` es siempre un `Hoja` o un `Nodo`, y para ver su contenido hay que «abrirlo» con `match`. La teoría llama **isorecursivos** (*iso-recursive*) a los tipos en que el paso entre $\mu\alpha.\,T$ y su despliegue $T[\alpha := \mu\alpha.\,T]$ es una operación explícita (el constructor *dobla* y el `match` *desdobla*), y **equirrecursivos** (*equi-recursive*) a los que consideran los dos iguales sin marca. ML (*Meta Language*, la familia de OCaml y Standard ML), Haskell y Rust usan la primera, porque se infiere y se verifica sin complicaciones; los tipos estructurales de TypeScript se acercan más a la segunda.

Como los valores se construyen por una cantidad finita de constructores, se razona sobre ellos por **inducción estructural** (el capítulo 3 la usó sobre expresiones, y la [inducción y recursión de Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/01-induccion-y-recursion.html) la presenta en general): para probar algo de todo árbol, basta probarlo para `Hoja` y, suponiendo que vale para los dos subárboles, probarlo para `Nodo`. Con eso se prueba una propiedad útil, la que dice que un árbol de altura $h$ no puede tener más de $2^h - 1$ elementos.

**Teorema 11.3** (el tamaño de un árbol está acotado por su altura). Para todo árbol $t$, $\texttt{tamano}(t) \le 2^{\texttt{altura}(t)} - 1$.

**Demostración · [Teorema 11.3](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-arbol).** Por inducción estructural sobre $t$. Para `Hoja`: $\texttt{tamano} = 0$ y $2^0 - 1 = 0$, así que $0 \le 0$. Para $t = \texttt{Nodo}(l, x, r)$ suponemos, por hipótesis de inducción, que $\texttt{tamano}(l) \le 2^{h_l} - 1$ y $\texttt{tamano}(r) \le 2^{h_r} - 1$, donde $h_l$ y $h_r$ son las alturas. Sea $m = \max(h_l, h_r)$, de modo que $\texttt{altura}(t) = 1 + m$ y $2^{h_l}, 2^{h_r} \le 2^m$. Entonces

$$
\texttt{tamano}(t) = 1 + \texttt{tamano}(l) + \texttt{tamano}(r) \le 1 + (2^{h_l} - 1) + (2^{h_r} - 1) \le 1 + 2 \cdot 2^m - 2 = 2^{m+1} - 1 = 2^{\texttt{altura}(t)} - 1. \qquad \blacksquare
$$

∎

La cota es exacta en un árbol completo, y por eso un árbol de búsqueda balanceado con $n$ elementos tiene altura del orden de $\log_2 n$.

## Registros y subtipos por anchura y por profundidad

Un **registro** es un producto con nombres. En Ceiba 0.7 se declara con `type` y se usa con llaves y punto:

```
type punto = { x : int, y : int }

let origen = { x = 0, y = 0 }
let a = { x = 3, y = 4 }

a.x * a.x + a.y * a.y
```

Eso da 25, el cuadrado de la distancia de `a` al origen. Las reglas son las de la tupla con nombres. En Ceiba cada nombre de campo pertenece a **un solo** tipo registro (como en OCaml), de modo que `a.x` le dice a la inferencia del capítulo 10 que `a` es un `punto`, sin necesidad de más maquinaria. A cambio, Ceiba **no tiene subtipos**: un registro con un campo `z` de más no tiene tipo `punto`, y Ceiba no lo acepta donde se pide uno. Eso es una decisión de diseño, y para entender lo que Ceiba renuncia hay que mirar los lenguajes que sí tienen subtipos: Java, C#, TypeScript, Go, Kotlin o Scala.

Un tipo $S$ es **subtipo** (*subtype*) de $T$, escrito $S <: T$, si todo valor de $S$ puede usarse en cualquier lugar donde se espera un $T$. Es el **principio de sustitución de Liskov** (Barbara Liskov, 1987): si $S$ es subtipo de $T$, un programa que funciona con $T$ debe seguir funcionando cuando recibe un $S$. En las reglas de tipos aparece como una sola regla, la **subsunción** (*subsumption*):

$$
\dfrac{\Gamma \vdash e : S \qquad S <: T}{\Gamma \vdash e : T}\;\textsf{T-Sub}
$$

Esa regla no mira la forma de la expresión: se puede aplicar en cualquier lugar, y por eso la verificación se hace «dirigida por la sintaxis», con la subsunción incorporada en las reglas de aplicación. La relación $<:$ misma se define con sus reglas. Las primeras dos hacen que sea un **preorden** (*preorder*: reflexivo y transitivo, con lo que se vio en [órdenes parciales](https://aaramirez.github.io/matematicas-discretas/07-ordenes-parciales.html)):

$$
\dfrac{}{S <: S}\;\textsf{S-Refl} \qquad\qquad \dfrac{S <: U \qquad U <: T}{S <: T}\;\textsf{S-Trans}
$$

Para los registros hay tres maneras de ser más específico. Con un ejemplo que usa los nombres `animal`, `perro` y `gato` como tipos base, con `perro <: animal` y `gato <: animal` declarados de antemano:

- **Anchura** (*width*): un registro con más campos es subtipo del que tiene menos. `{ nombre : string, edad : int, ciudad : string } <: { nombre : string, edad : int }`. Quien espera un registro con `nombre` y `edad` no se queja de que haya un campo de más.
- **Profundidad** (*depth*): si cada campo del primero es subtipo del campo correspondiente del segundo, el registro es subtipo. `{ mascota : perro } <: { mascota : animal }`.
- **Permutación**: el orden de los campos no importa.

$$
\dfrac{\{l_i\}_{i \in 1..n} \subseteq \{k_j\}_{j \in 1..m} \qquad k_j = l_i \Rightarrow S_j <: T_i}{\{k_j : S_j\}_{j \in 1..m} <: \{l_i : T_i\}_{i \in 1..n}}\;\textsf{S-Reg}
$$

Las tres juntas caben en una sola regla: el supertipo $\{l_i : T_i\}$ pide ciertos campos, el subtipo tiene al menos esos (anchura, en cualquier orden) y cada campo compartido es subtipo del pedido (profundidad). Hay un extremo: el registro **vacío** `{ }` es supertipo de todos los registros (es el tipo `Top` de los registros), y muchos lenguajes tienen un `Top` general (`Object` en Java, `unknown` en TypeScript). Y el extremo opuesto, el tipo **vacío** `Bottom`, que es subtipo de todo, tiene su propia historia (está en las preguntas para investigar).

*Diagrama: **Subtipos de registros por anchura y por profundidad.** Tres rectángulos anidados como en una muñeca rusa: `{nombre, edad, ciudad}` dentro de `{nombre, edad}` dentro de `{nombre}`; las flechas de subtipo apuntan hacia afuera, hacia el tipo con menos exigencias (anchura). A la derecha, la profundidad: `{mascota: perro}` es subtipo de `{mascota: animal}` porque `perro <: animal`. Abajo, un contraejemplo marcado con una cruz roja: `{mascota: animal}` **no** es subtipo de `{mascota: perro}`, porque un animal cualquiera no es un perro.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-4))

Todas estas reglas parecen razonables mientras solo se **lee** de los registros. La profundidad es correcta solo porque los campos son inmutables: si se pudiera escribir en `mascota`, un registro `{ mascota : perro }` usado como `{ mascota : animal }` aceptaría un gato. Es el mismo problema de las referencias de la siguiente sección.

Las reglas de subtipos se pueden leer también con conjuntos. Si un tipo describe un conjunto de valores, $S <: T$ pide $\llbracket S \rrbracket \subseteq \llbracket T \rrbracket$, y de esa idea se obtiene la regla para las funciones, la más interesante de todas.

## Varianza: covarianza, contravarianza y el problema de los arreglos de Java

Si $S <: T$, ¿qué relación hay entre los tipos construidos con ellos, como `S list` y `T list`, o `S -> int` y `T -> int`? La **varianza** (*variance*) de un constructor de tipos describe cómo se propaga el subtipado:

- $F$ es **covariante** (*covariant*) si $S <: T$ implica $F\,S <: F\,T$: el orden se conserva.
- $F$ es **contravariante** (*contravariant*) si $S <: T$ implica $F\,T <: F\,S$: el orden se invierte.
- $F$ es **invariante** (*invariant*) si no implica ninguna de las dos: solo $F\,S$ y $F\,T$ iguales son compatibles.

Las listas inmutables son covariantes: una lista de perros se puede usar como una lista de animales, porque solo se leen elementos. Las funciones son las que sorprenden. Para que `f : S1 -> S2` se pueda usar donde se pide `T1 -> T2`, lo que `f` **recibe** debe poder aceptar todo lo que se le va a dar, y lo que `f` **devuelve** debe servir para todo lo que se espera:

$$
\dfrac{T_1 <: S_1 \qquad S_2 <: T_2}{S_1 \to S_2 <: T_1 \to T_2}\;\textsf{S-Flecha}
$$

El tipo del argumento se invierte (contravariante) y el del resultado se conserva (covariante). Por ejemplo, una función `animal -> perro`, que acepta cualquier animal y siempre devuelve un perro, **sirve** donde se pide `perro -> animal`: se le dará un perro (que es un animal, y ella lo acepta) y su resultado, un perro, es un animal. La inversa no funciona: una función `perro -> animal` no sirve donde se pide `animal -> perro`, porque se le podría dar un gato y no sabría qué hacer con él, y además devuelve un animal cuando se esperaba un perro.

**Teorema 11.4** (la regla S-Flecha es correcta). Si cada tipo denota el conjunto de sus valores, con $\llbracket A \to B \rrbracket = \{ f \mid \forall v \in \llbracket A \rrbracket.\ f\,v \in \llbracket B \rrbracket \}$, entonces $T_1 <: S_1$ y $S_2 <: T_2$ implican $\llbracket S_1 \to S_2 \rrbracket \subseteq \llbracket T_1 \to T_2 \rrbracket$.

**Demostración · [Teorema 11.4](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#c11-teo-flecha).** Sea $f \in \llbracket S_1 \to S_2 \rrbracket$ y sea $v \in \llbracket T_1 \rrbracket$. Como $T_1 <: S_1$, $\llbracket T_1 \rrbracket \subseteq \llbracket S_1 \rrbracket$, así que $v \in \llbracket S_1 \rrbracket$. Por la definición de $f$, $f\,v \in \llbracket S_2 \rrbracket$. Como $S_2 <: T_2$, $f\,v \in \llbracket T_2 \rrbracket$. Como $v$ era cualquiera, $f \in \llbracket T_1 \to T_2 \rrbracket$. $\blacksquare$

∎

Hay una manera mecánica de calcular la varianza: contar **polaridades** (*polarities*). Un tipo $A$ aparece en posición positiva (covariante) o negativa (contravariante) dentro de un tipo mayor, y la polaridad se multiplica como los signos: cada vez que $A$ pasa al lado izquierdo de una flecha, la polaridad se invierte. En `A -> B`, $A$ es negativo. En `B -> A`, es positivo. En `(A -> B) -> C`, $A$ está a la izquierda de una flecha que a su vez está a la izquierda de otra: $(-)(-) = +$, covariante. Es lo que muestra la figura.

*Diagrama: **La polaridad de `A` en cuatro tipos.** Cuatro tipos en fila con la posición de `A` resaltada y su signo: `A list` (+, covariante), `A -> int` (−, contravariante), `int -> A` (+, covariante) y `(A -> int) -> int` (+, porque dos inversiones se cancelan). Debajo, un quinto caso en rojo: `A ref` (una celda en la que se puede leer y escribir) aparece con los dos signos a la vez, así que es **invariante**.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-5))

Ahora el caso de la celda mutable. Una referencia `A ref` se puede **leer** (produce un `A`, posición positiva) y **escribir** (recibe un `A`, posición negativa): tiene las dos polaridades y por tanto debe ser **invariante**. Si no, se rompe la seguridad. Java 1.0 (1996) hizo covariantes sus arreglos, y el costo es este:

```
String[] cs = new String[1];
Object[] os = cs;     // permitido: String[] <: Object[]
os[0] = 42;           // compila; falla al ejecutar con ArrayStoreException
```

El verificador acepta todo el programa. La seguridad se recupera con una **comprobación en ejecución** en cada escritura en un arreglo: el arreglo recuerda su tipo real (`String`) y rechaza el entero. En vez de un error de tipos antes de correr, hay una excepción durante la ejecución, y un costo constante en cada escritura. Los genéricos de Java (versión 5, 2004) son **invariantes**: una `List<String>` no es una `List<Object>`, y se recupera algo de flexibilidad con comodines (*wildcards*): `List<? extends Animal>` es covariante en el sitio de uso (se puede leer, no escribir) y `List<? super Perro>` es contravariante (se puede escribir, no leer). C#, Kotlin y Scala prefieren declarar la varianza en el **sitio de definición**: `out T` y `in T` en C# y Kotlin, `+T` y `-T` en Scala. TypeScript hace covariantes sus arreglos como Java (el mismo hueco, que se ve en la práctica) y desde la versión 4.7 permite escribir `in` y `out` en un tipo genérico; el capítulo de [genéricos de TypeScript](https://aaramirez.github.io/typescript/06-genericos.html) lo muestra en uso.

> **Laboratorio interactivo: El juego de la varianza: decide si un tipo de función es subtipo de otro y comprueba la respuesta con un contraejemplo**
>
> Elige un reto: ¿es `S` subtipo de `T`? Contesta sí o no y el laboratorio muestra la derivación con las reglas `S-Flecha`, `S-Reg` y las demás, nodo por nodo. También puedes escribir tus propios tipos con `animal`, `perro`, `gato`, `cachorro`, registros, `list`, `ref` y flechas. Con las casillas se prueban reglas equivocadas a propósito (los arreglos covariantes de Java, los parámetros covariantes): cuando una regla falsa dice «sí» donde la correcta dice «no», sale el programa corto que se rompe en ejecución.
>
> Se escriben tipos con `animal`, `perro`, `gato`, `cachorro`, `int`, `string`, `bool`, flechas `->`, registros `{ nombre : string, edad : int }`, `list` y `ref` (una celda mutable), con paréntesis. La derivación usa las reglas S-Refl, S-Reg, S-Flecha y las de `list` y `ref`. Marca una regla falsa y el verificador aceptará programas que se rompen: mira el contraejemplo.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-lab-2

### Práctica (en el navegador): Los arreglos covariantes de TypeScript y el parámetro que sí es contravariante

Vas a ver en el *playground* público de TypeScript un hueco de seguridad y una regla que sí se respeta.

1. Abre [typescriptlang.org/play](https://www.typescriptlang.org/play) y pega:

```
const textos: string[] = ["hola"];
const mezcla: (string | number)[] = textos;
mezcla.push(42);
console.log(textos[0].toUpperCase());
console.log(textos[1].toUpperCase());
```

2. Mira que no haya errores subrayados y pulsa «Run» (o «Ejecutar») para ver la consola.
3. Borra todo y pega este segundo programa, con la opción `strict` activada (en «TS Config»):

```
type Animal = { nombre: string };
type Perro = { nombre: string; ladra: () => void };

const f: (p: Perro) => void = (p) => p.ladra();
const g: (a: Animal) => void = f;
```

4. Cambia `f` y `g` por una versión con la sintaxis de método, `type Caja = { m(a: Animal): void }`, y asigna `const h: Caja = { m(p: Perro) { p.ladra(); } };`.

**Qué observar:** en el primer programa TypeScript no marca ningún error y la segunda línea de salida falla con un `TypeError`, porque `textos[1]` es el número 42: el mismo hueco que `ArrayStoreException` en Java, sin siquiera la comprobación en ejecución. En el segundo programa, con `strict`, el verificador rechaza la asignación de `g` («Property 'ladra' is missing in type 'Animal'»): los parámetros de las funciones son contravariantes, como dice `S-Flecha`. Con la sintaxis de método del paso 4 el error **desaparece**: TypeScript trata los métodos de forma bivariante, por compatibilidad con código antiguo.

## Nominal o estructural, en teoría (la práctica está en TypeScript)

Queda por decidir **cuándo** $S <: T$ es verdadero a partir de los tipos, y hay dos respuestas.

En el **subtipado nominal** (*nominal subtyping*), $S <: T$ es verdadero solo si el programador lo **declaró**: `class Perro extends Animal`, `impl Trait for Tipo`, `struct S: Protocolo`. La relación es un grafo (normalmente un árbol o un **DAG**, *directed acyclic graph*: grafo dirigido sin ciclos) de nombres, y decidir $S <: T$ es buscar un camino en ese grafo. En el **subtipado estructural** (*structural subtyping*), $S <: T$ se decide mirando la **forma** de los dos tipos con reglas como `S-Reg` y `S-Flecha`, sin que nadie lo haya declarado. TypeScript, Go (con sus interfaces), OCaml (en sus objetos) y los registros de la teoría de esta sección son estructurales.

El ejemplo clásico de la desventaja estructural son las unidades: `{ valor : number }` sirve igual para centímetros que para pulgadas, y si un programa confunde unas con otras, el verificador de tipos no se queja. Nominalmente, `Centimetros` y `Pulgadas` son tipos distintos aunque ambos envuelvan un número. Muchos lenguajes estructurales ofrecen una salida, los tipos «de marca» (*branded types*) de TypeScript, que añaden un campo falso para volver nominal lo que se quiera.

La declaración `type` de Ceiba es nominal en la práctica: el programa `type a = P | Q` seguido de `type b = P | Q` define dos tipos distintos, aunque tengan los mismos constructores. Lo que Ceiba tiene de estructural son las **tuplas**: `int * bool` es el mismo tipo en cualquier parte del programa, sin necesidad de declararlo. La comparación completa, con código, está en el capítulo de [tipado estructural de TypeScript](https://aaramirez.github.io/typescript/04-tipado-estructural.html).

## Tipos abstractos y existenciales

En este capítulo «tipo de datos algebraico» y «tipo abstracto de datos» (*abstract data type*) son cosas distintas, y conviene separarlas bien. El tipo **algebraico** deja la representación **a la vista**: quien recibe un `forma` puede mirar adentro con `match`. Un **tipo abstracto** (*abstract type*) la **esconde**: quien recibe un contador no sabe si por dentro es un entero, una lista de marcas o una celda mutable, y solo puede usarlo con las operaciones que el autor ofrece.

Hay una manera de decirlo con tipos: la interfaz de un contador es un registro de operaciones sobre un tipo $\alpha$ que **alguien** eligió pero que nadie más ve.

$$
\exists \alpha.\ \{\ \texttt{nuevo} : \alpha,\ \ \texttt{incrementar} : \alpha \to \alpha,\ \ \texttt{valor} : \alpha \to \texttt{int}\ \}
$$

Es un **tipo existencial** (*existential type*): «existe un tipo $\alpha$ tal que se tienen estas operaciones sobre él». Se crea un valor del tipo existencial **empacando** una representación concreta con sus operaciones, y se usa **desempacando** el paquete, con un nombre fresco para $\alpha$ que no se puede igualar a ningún tipo conocido:

$$
\dfrac{\Gamma \vdash e : \tau[\alpha := \sigma]}{\Gamma \vdash \mathsf{pack}\ \langle \sigma, e \rangle\ \mathsf{as}\ \exists\alpha.\tau\ :\ \exists\alpha.\tau}\;\textsf{T-Empacar} \qquad\quad \dfrac{\Gamma \vdash e_1 : \exists\alpha.\tau \qquad \Gamma,\ \alpha,\ x{:}\tau \vdash e_2 : \rho \qquad \alpha \notin \mathrm{FV}(\rho)}{\Gamma \vdash \mathsf{unpack}\ \langle \alpha, x \rangle = e_1\ \mathsf{in}\ e_2 : \rho}\;\textsf{T-Desempacar}
$$

La condición $\alpha \notin \mathrm{FV}(\rho)$ es la que **impide que la representación se escape**: el tipo del resultado no puede mencionar $\alpha$. Quien desempaca un contador puede incrementarlo tres veces y pedir su `valor`, que es un `int`; no puede sacar el $\alpha$ y tratarlo como un entero, porque el verificador no sabe que lo es. La consecuencia es poderosa: se puede cambiar la representación del contador (de un entero a una lista de marcas) y ningún programa cliente deja de funcionar. Es la **independencia de la representación** (*representation independence*), formulada por John Reynolds en 1983 con su teorema de parametricidad, y que explica por qué los tipos abstractos son la base de la modularidad. La observación de que los tipos abstractos **son** tipos existenciales es de John Mitchell y Gordon Plotkin (1988).

*Diagrama: **Un paquete existencial.** A la izquierda, el autor del contador: dos implementaciones distintas, una con un `int` y otra con una lista de marcas, cada una con sus tres operaciones. En el centro, la interfaz que las dos exponen, $\exists\alpha.\{\texttt{nuevo}, \texttt{incrementar}, \texttt{valor}\}$, dibujada como una caja opaca con tres perillas. A la derecha, el cliente: solo ve las perillas, no el contenido de la caja. Las flechas del cliente hacia la caja son las únicas que existen; la representación interna no se puede nombrar desde afuera.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html#11-diagrama-6))

Los existenciales aparecen con otros nombres en todas partes. Los módulos de ML (la familia de OCaml) con tipos abstractos (`module type CONTADOR = sig type t ... end`), que Ceiba 1.0 tendrá en el [capítulo 14](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html), son existenciales: `type t` sin definición es el $\alpha$. Los objetos y las interfaces de Java y C# lo son (el tipo de la clase concreta se oculta tras la interfaz), igual que los `dyn Trait` de Rust y los tipos `impl Trait` en la posición de retorno. Y, como en la correspondencia de Curry-Howard del capítulo 9, el tipo existencial es el $\exists$ de las proposiciones.

> **Un caso real.** Un equipo de una tienda en línea modelaba el estado de un pedido con una cadena de texto: `"pendiente"`, `"pagado"`, `"enviado"`. Cada función que miraba el estado comparaba cadenas, y una errata como `"pagdo"` pasaba el verificador y solo se descubría cuando un pedido quedaba atascado. Lo reescribieron como una suma, `Pendiente | Pagado | Enviado of guia | Cancelado of motivo`. La primera vez que se agregó un estado nuevo, `Devuelto`, el compilador marcó todos los `match` que no lo cubrían: una lista de lugares que revisar, entregada antes de ejecutar nada.

> **En la práctica.** **Dónde vive esto.** Las sumas con exhaustividad están en los `enum` de Rust y Swift (con carga asociada), en las clases `sealed` de Kotlin y Scala, en las interfaces `sealed` con `switch` por patrones de Java (finalizado en Java 21) y en las uniones discriminadas de TypeScript, donde se logra el mismo efecto con un caso final que asigna el valor a `never`. Python tiene `match` desde la 3.10, pero no comprueba la exhaustividad. La varianza se declara en el sitio de definición en C#, Kotlin y Scala, y en el sitio de uso con los comodines de Java.

## Ejercicios

**Ejercicio 11.1** ★☆☆. Cuenta los valores del tipo `type t = A | B of bool | C of bool * bool`, y los de la función `t -> bool`.

**Pista.** Cada constructor aporta la cardinalidad de su carga: 1 si no lleva carga, 2 si lleva un `bool`, el producto si lleva una tupla. La función tiene $|B|^{|A|}$ posibilidades.

**Solución.** $|t| = 1 + 2 + 2 \cdot 2 = 7$. La función `t -> bool` tiene $2^7 = 128$ posibilidades.

**Ejercicio 11.2** ★☆☆. Dado `type 'a opcion = Nada | Algo of 'a`, el programa `match (o, b) with | (Algo _, true) -> 1 | (Nada, _) -> 2` para `o : int opcion` y `b : bool`, ¿es exhaustivo? Si no, da un valor que no cubre.

**Pista.** Arma la matriz con dos filas y dos columnas, y aplica la prueba de utilidad empezando por la primera columna.

**Solución.** No lo es. La primera columna menciona `Algo` y `Nada`, la firma completa, así que se prueba cada constructor. Con `Nada` la segunda fila cubre todo. Con `Algo`, la especialización conserva solo la primera fila, que queda como $(\_, \texttt{true})$, y a la segunda columna le falta `false`: no se cubre `(Algo 0, false)`, ni ningún `(Algo _, false)`.

**Ejercicio 11.3** ★★☆. Demuestra por inducción estructural que $\texttt{altura}(t) \le \texttt{tamano}(t)$ para todo árbol $t$.

**Pista.** En el caso `Nodo`, la altura usa el máximo de las alturas de los subárboles; compara el máximo con la suma de los tamaños.

**Solución.** Para `Hoja`: $0 \le 0$. Para $\texttt{Nodo}(l, x, r)$, por hipótesis $h_l \le \texttt{tamano}(l)$ y $h_r \le \texttt{tamano}(r)$. Entonces $\max(h_l, h_r) \le \max(\texttt{tamano}(l), \texttt{tamano}(r)) \le \texttt{tamano}(l) + \texttt{tamano}(r)$, y por tanto $\texttt{altura} = 1 + \max(h_l, h_r) \le 1 + \texttt{tamano}(l) + \texttt{tamano}(r) = \texttt{tamano}$.

**Ejercicio 11.4** ★★☆. Con `perro <: animal`, decide cuáles de estos son verdaderos: (a) `animal -> perro <: perro -> animal`; (b) `perro -> animal <: animal -> perro`; (c) `{ a : perro, b : int } <: { a : animal }`; (d) `(perro -> int) -> int <: (animal -> int) -> int`.

**Pista.** Aplica `S-Flecha` de afuera hacia adentro, invirtiendo el orden del dominio cada vez que bajes por la izquierda de una flecha.

**Solución.** (a) Verdadero: `S-Flecha` pide `perro <: animal` en el dominio (invertido) y `perro <: animal` en el resultado. (b) Falso: pediría `animal <: perro`. (c) Verdadero: anchura (sobra `b`) y profundidad (`perro <: animal`). (d) Verdadero: `S-Flecha` pide `animal -> int <: perro -> int` en el dominio (invertido), y eso a su vez pide `perro <: animal` (otra inversión). Dos inversiones se cancelan: `perro` está en posición positiva, y el tipo es covariante en él.

**Ejercicio 11.5** ★★☆. Explica por qué `A ref` no puede ser covariante: escribe, en Ceiba 0.8 y con una regla `S-Ref` covariante imaginaria, un programa que el verificador aceptaría y que se atasca.

**Pista.** Usa un `perro ref`, tómalo como un `animal ref`, escribe un `gato` y luego lee como si fuera un perro.

**Solución.** Con `perro <: animal`, `gato <: animal` y la regla falsa `perro ref <: animal ref`: `let r = ref un_perro in let a = r in a := un_gato; ladrar !r`. El verificador acepta `a := un_gato` porque `a : animal ref` y `un_gato : animal`, y acepta `ladrar !r` porque `r : perro ref`. En ejecución, `!r` es ahora un gato y `ladrar` se atasca. La escritura necesita $\text{animal} <: \text{perro}$ y la lectura necesita $\text{perro} <: \text{animal}$: solo la igualdad sirve.

**Ejercicio 11.6** ★★★. Modifica la función `util` para que, cuando el `match` no sea exhaustivo, devuelva un valor concreto que no cubre. Muestra el cambio en los casos 1, 3 y 4 del algoritmo.

**Pista.** El resultado ya no es un booleano: es un vector de patrones o «ninguno». En el caso 4, el valor que falta empieza con un constructor que no está en la columna.

**Solución.** La función devuelve `P[] | null`. Caso 1: con $q$ vacío, devuelve `[]` si no hay filas, y `null` si las hay. Caso 3: para cada constructor $c$ de la firma, si la llamada sobre $S(c, P)$ devuelve un vector $r$, el resultado es $c(r_1, \dots, r_a)$ seguido del resto de $r$; si ninguna devuelve algo, `null`. Caso 4: si la llamada sobre $D(P)$ devuelve $r$, el resultado es un constructor que no está en la columna (con comodines en sus argumentos), o el comodín si la columna está vacía, seguido de $r$. Con eso la prueba de utilidad produce los mensajes de los compiladores («falta `Triangulo _`»).

## La idea clave

Un tipo algebraico combina datos con dos operaciones: el producto (tuplas y registros, todos los campos a la vez) y la suma (constructores, una alternativa a la vez). Se llaman algebraicos porque sus cardinalidades se suman y se multiplican, y porque los tipos recursivos, como las listas y los árboles, son soluciones de ecuaciones entre ellos. El `match` los consume, y la prueba de utilidad de Maranget garantiza, antes de ejecutar, que no se olvidó ningún caso. Los subtipos agregan una relación de sustitución: los registros son subtipos por anchura y profundidad, las funciones invierten el orden en el argumento, y las celdas mutables solo toleran la igualdad. La estructura de un tipo dice qué se puede hacer con sus valores, y el verificador la hace valer.

## Pruébate

### Pruébate

- **¿Por qué se llaman «algebraicos» los productos y las sumas?**
  Respuesta: Porque el número de valores de un producto es el producto de los de sus componentes y el de una suma es la suma de los de sus alternativas.
- **¿Cuándo es exhaustivo un `match`?**
  Respuesta: Cuando todo valor del tipo encaja con algún caso. Es equivalente a que el patrón comodín no sea útil respecto a la matriz de los casos: no existe un valor que ninguna fila cubra.
- **¿Qué pasa con un `match` no exhaustivo cuando llega un valor sin caso?**
  Respuesta: Ninguna regla de la semántica aplica y el programa se atasca (un error en ejecución).
- **¿Por qué `String[]` es subtipo de `Object[]` en Java y por qué es un problema?**
  Respuesta: Por la covarianza de los arreglos. Es un problema porque un arreglo se lee y se escribe: se puede escribir un `Integer` por una referencia `Object[]` en un arreglo que en realidad es de `String`, y Java lo detecta solo en ejecución, con `ArrayStoreException`.
- **¿Cómo es la varianza de `A -> B`?**
  Respuesta: Contravariante en `A` (el argumento) y covariante en `B` (el resultado): `S1 -> S2 <: T1 -> T2` cuando `T1 <: S1` y `S2 <: T2`.
- **¿Cuál es la diferencia entre subtipado nominal y estructural?**
  Respuesta: En el nominal, $S <: T$ vale solo si se declaró; en el estructural, vale si la forma de $S$ cumple la de $T$, sin declaración.
- **¿Por qué un tipo existencial garantiza la independencia de la representación?**
  Respuesta: Porque quien lo desempaca recibe un tipo fresco que no puede igualar a ninguno, y el tipo del resultado no puede mencionarlo. La representación se puede cambiar sin romper al cliente.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la derivada de un tipo algebraico y qué tiene que ver con el *zipper* de Huet?
   Pista: busca «The Derivative of a Regular Type is its Type of One-Hole Contexts McBride».
2. ¿Qué es un tipo de datos algebraico generalizado (GADT) y qué agrega a las sumas que se vieron aquí?
   Pista: busca «GADT OCaml Haskell tipos indexados».
3. ¿Qué son los tipos `Top` y `Bottom` de un lenguaje y por qué `Bottom` (`never` en TypeScript, `Nothing` en Scala) es subtipo de todos los tipos?
   Pista: busca «bottom type never TypeScript subtype of every type».
4. ¿Por qué el subtipado con cuantificación acotada (Sistema F-sub) es indecidible?
   Pista: busca «Bounded quantification is undecidable Pierce 1994».
5. ¿Qué son los tipos unión e intersección y cómo se relacionan con la suma y el producto de este capítulo?
   Pista: busca «union types intersection types TypeScript Ceylon».

## Para saber más

### Para saber más

- [Warnings for pattern matching, de Luc Maranget](http://moscova.inria.fr/~maranget/papers/warn/index.html) · el algoritmo de utilidad, en inglés
- [Types and Programming Languages, de Benjamin Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · los capítulos de subtipos, tipos recursivos y existenciales, en inglés
- [Practical Foundations for Programming Languages, de Robert Harper](https://www.cs.cmu.edu/~rwh/pfpl.html) · tipos y subtipos, en inglés
- [Programming Languages: Application and Interpretation, de Shriram Krishnamurthi](https://www.plai.org/) · tipos y subtipos con intérpretes, libro libre en inglés
- [Enums and Pattern Matching, en The Rust Book](https://doc.rust-lang.org/book/ch06-00-enums.html) · sumas, en inglés
- [Subtyping and generics, en el tutorial de Java](https://docs.oracle.com/javase/tutorial/java/generics/subtyping.html) · genéricos y subtipos, en inglés
- [Variance Annotations, en el manual de TypeScript](https://www.typescriptlang.org/docs/handbook/2/generics.html#variance-annotations) · in y out en tipos genéricos, en inglés
