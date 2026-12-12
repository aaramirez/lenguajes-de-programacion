---
titulo: "Estado mutable y efectos"
curso: "Lenguajes de programación"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Estado mutable y efectos

*Hasta ahora Ceiba era pura: la misma expresión daba siempre el mismo valor, y se podía reemplazar un nombre por su definición sin cambiar nada. Este capítulo rompe esa promesa a propósito, con celdas que se leen y se escriben, y mide el precio: hay que agregar un almacén a las reglas de la semántica, aparecen los alias, el polimorfismo de `let` deja de ser seguro y el orden de evaluación pasa a importar. Después muestra las dos salidas que ofrece la teoría: llevar los efectos en los tipos con mónadas, o tratarlos como peticiones que un manejador atiende.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html.

El material de Computación está en proceso de curado: puede tener errores.

Hasta el [capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html) cada expresión de Ceiba valía lo mismo cada vez que se evaluaba. Esa propiedad se llama **transparencia referencial** (*referential transparency*): se puede reemplazar cualquier expresión por su valor sin cambiar el programa. Gracias a ella, el entorno del capítulo 4 nunca se modificaba y el verificador del capítulo 10 generalizaba cualquier `let`. Los programas reales no viven así: un contador cuenta, una caché recuerda. Un **efecto** (*effect*) es todo lo que una expresión hace además de calcular su valor: escribir en memoria, imprimir, fallar, leer de un archivo. Este capítulo sube Ceiba a la **versión 0.8** y estudia qué cuesta cada efecto en la semántica y en los tipos.

## Referencias y asignación: el almacén en las reglas de la semántica

> **Imagínalo así.** Imagina una consigna de casilleros. Un **nombre** es una etiqueta pegada a una llave; la etiqueta no cambia nunca (es una ligadura del `let`). Un **casillero** es una celda: hay un número finito de ellos y cada uno guarda una cosa a la vez. `ref 0` alquila un casillero nuevo, guarda un 0 y entrega la **llave**. `!llave` abre el casillero y mira lo que hay. `llave := 5` lo abre y cambia el contenido. Dos personas con copias de la misma llave comparten el casillero. Lo que no cambia es qué llave tiene cada etiqueta; lo que cambia es lo que hay dentro.

Ceiba 0.8 agrega seis piezas de sintaxis, y cada una tiene su tipo:

| Forma | Se lee | Tipo | Qué hace |
|---|---|---|---|
| `()` | «unit» | `unit` | el único valor de `unit`; es el resultado de lo que solo tiene efectos |
| `ref e` | «una celda con `e`» | `t ref` si `e : t` | alquila una celda nueva con el valor de `e` y devuelve su dirección |
| `!e` | «el contenido de `e`» | `t` si `e : t ref` | lee la celda |
| `e1 := e2` | «asigna» | `unit` | escribe el valor de `e2` en la celda `e1` |
| `e1; e2` | «luego» | el de `e2` | evalúa `e1`, descarta su valor, evalúa `e2` |
| `"…"`, `^`, `imprimir e` | cadenas | `string`, `unit` | texto, concatenación, salida |

Con eso, el contador del capítulo 5, que antes era una función disfrazada, se convierte en un contador con memoria:

```
let crear_contador () =
  let c = ref 0 in
  fun () -> c := !c + 1; !c

let a = crear_contador ()
let b = crear_contador ()

a (); a (); b (); a ()
```

El programa da 3: `a` cuenta 1, 2; `b` cuenta su propio 1, y `a` sigue en 3. Cada llamada a `crear_contador` alquila **su** celda, y la clausura que devuelve captura la llave de esa celda. En `fun () -> c := !c + 1; !c`, el cuerpo es toda la secuencia, y `()` es el parámetro de tipo `unit`: una función que no recibe nada.

Para dar semántica formal a esto, el juicio de paso grande ya no alcanza. El resultado de una expresión depende del contenido de las celdas, y evaluarla puede cambiarlo, así que el estado de la memoria tiene que entrar y salir del juicio. Los **valores** ahora incluyen **direcciones** (*locations*) $\ell \in \mathrm{Loc}$, y el **almacén** (*store*) $\sigma$ es una función parcial de direcciones a valores. El juicio queda:

$$
\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle
$$

«En el entorno $\rho$ y con la memoria $\sigma$, la expresión $e$ evalúa al valor $v$ y deja la memoria $\sigma'$». El entorno $\rho$ sigue siendo inmutable: liga nombres a valores, y esos valores pueden ser direcciones. Lo mutable vive solo en $\sigma$. Las reglas de las que se compone el cálculo ya no son independientes: **hilan** el almacén de izquierda a derecha, como un testigo en una carrera de relevos.

$$
\dfrac{}{\rho \vdash \langle n, \sigma \rangle \Downarrow \langle n, \sigma \rangle}\;\textsf{E-Num} \qquad \dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle v_1, \sigma_1 \rangle \qquad \rho, x{:}v_1 \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v_2, \sigma_2 \rangle}{\rho \vdash \langle \texttt{let}\ x = e_1\ \texttt{in}\ e_2, \sigma \rangle \Downarrow \langle v_2, \sigma_2 \rangle}\;\textsf{E-Let}
$$

$$
\dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle \langle \lambda x.\,e, \rho' \rangle, \sigma_1 \rangle \quad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v, \sigma_2 \rangle \quad \rho', x{:}v \vdash \langle e, \sigma_2 \rangle \Downarrow \langle v', \sigma_3 \rangle}{\rho \vdash \langle e_1\ e_2, \sigma \rangle \Downarrow \langle v', \sigma_3 \rangle}\;\textsf{E-App}
$$

Las reglas que **tocan** el almacén son las cuatro nuevas:

$$
\dfrac{\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle \qquad \ell \notin \mathrm{dom}(\sigma')}{\rho \vdash \langle \texttt{ref}\ e, \sigma \rangle \Downarrow \langle \ell,\ \sigma'[\ell \mapsto v] \rangle}\;\textsf{E-Ref} \qquad \dfrac{\rho \vdash \langle e, \sigma \rangle \Downarrow \langle \ell, \sigma' \rangle}{\rho \vdash \langle {!}e, \sigma \rangle \Downarrow \langle \sigma'(\ell), \sigma' \rangle}\;\textsf{E-Deref}
$$

$$
\dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle \ell, \sigma_1 \rangle \qquad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v, \sigma_2 \rangle}{\rho \vdash \langle e_1 := e_2, \sigma \rangle \Downarrow \langle \texttt{()},\ \sigma_2[\ell \mapsto v] \rangle}\;\textsf{E-Asig} \qquad \dfrac{\rho \vdash \langle e_1, \sigma \rangle \Downarrow \langle v_1, \sigma_1 \rangle \qquad \rho \vdash \langle e_2, \sigma_1 \rangle \Downarrow \langle v_2, \sigma_2 \rangle}{\rho \vdash \langle e_1; e_2, \sigma \rangle \Downarrow \langle v_2, \sigma_2 \rangle}\;\textsf{E-Seq}
$$

Hay tres consecuencias. La primera: **el orden de evaluación entra en el significado**. En la regla `E-Seq` se evalúa $e_1$ antes que $e_2$ porque $\sigma_1$, lo que $e_1$ dejó, es lo que recibe $e_2$. El programa `let r = ref 0 in (r := !r + 1; !r) - (r := !r * 10; !r)` da $1 - 10 = -9$ evaluando de izquierda a derecha, como hace Ceiba, y daría $1 - 0 = 1$ si se evaluara el operando derecho primero. La segunda: `E-Ref` pide una dirección **fresca**, así que el determinismo del capítulo 3 se debilita a «determinista salvo renombrar direcciones». La tercera es un hecho útil.

**Lema 12.1** (el almacén solo crece). Si $\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle$, entonces $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma')$.

**Demostración · [Lema 12.1](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#c12-lema-crece).** Por inducción sobre la derivación. En `E-Num` y `E-Var` el almacén no cambia. En `E-Let`, `E-App` y `E-Seq` los almacenes se encadenan: por hipótesis de inducción $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma_1) \subseteq \mathrm{dom}(\sigma_2)$ (y $\sigma_3$ en la aplicación), y la inclusión es transitiva. En `E-Deref` no cambia. En `E-Asig`, el resultado es $\sigma_2[\ell \mapsto v]$, cuyo dominio es $\mathrm{dom}(\sigma_2) \cup \{\ell\}$, así que $\mathrm{dom}(\sigma_2[\ell \mapsto v]) \supseteq \mathrm{dom}(\sigma_2)$; por hipótesis de inducción $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma_1) \subseteq \mathrm{dom}(\sigma_2)$, y se encadena la inclusión. En `E-Ref`, el dominio de $\sigma'[\ell \mapsto v]$ es $\mathrm{dom}(\sigma') \cup \{\ell\}$, que contiene a $\mathrm{dom}(\sigma')$, y por hipótesis $\mathrm{dom}(\sigma) \subseteq \mathrm{dom}(\sigma')$. $\blacksquare$

∎

Que el almacén nunca se encoja es una decisión del modelo. Un recolector de basura decide después qué celdas ya nadie alcanza ([Compiladores](https://aaramirez.github.io/compiladores/temario.html)). La máquina CEK del capítulo 7 gana una pieza: pasa de $\langle c, \rho, \kappa \rangle$ a $\langle c, \rho, \sigma, \kappa \rangle$, y el almacén **no** forma parte de la continuación: capturar una continuación no deshace lo que el programa ya escribió.

El intérprete de TypeScript lleva el almacén como un `Map` que se pasa a todas las llamadas. No hace falta devolverlo, porque se muta:

```
// Ceiba 0.8 agrega direcciones y unit a los valores
type Loc = { clase: "loc"; l: number };
type Valor = number | boolean | string | Clausura | Lista | Loc | { clase: "unit" }
  | { clase: "tupla"; elems: Valor[] } | { clase: "con"; k: string; arg: Valor | null };
// y cuatro nodos a Expr: Ref { e }, Deref { e }, Asig { ref, valor } y Seq { a, b }

type Almacen = Map<number, Valor>;

function evaluar(e: Expr, entorno: Entorno, almacen: Almacen): Valor {
  switch (e.nodo) {
    // ... los casos de los capítulos 3 a 5, ahora pasando `almacen` a cada llamada
    case "Ref": {                                  // E-Ref
      const v = evaluar(e.e, entorno, almacen);
      const l = almacen.size;                      // una dirección fresca: el almacén nunca se encoge
      almacen.set(l, v);
      return { clase: "loc", l };
    }
    case "Deref": {                                // E-Deref
      const r = evaluar(e.e, entorno, almacen) as Loc;
      return almacen.get(r.l)!;
    }
    case "Asig": {                                 // E-Asig
      const r = evaluar(e.ref, entorno, almacen) as Loc;
      const v = evaluar(e.valor, entorno, almacen);
      almacen.set(r.l, v);
      return { clase: "unit" };
    }
    case "Seq":                                    // E-Seq
      evaluar(e.a, entorno, almacen);
      return evaluar(e.b, entorno, almacen);
  }
}
```

La regla de tipos de cada pieza es la esperada: `ref e : t ref` si `e : t`, `!e : t` si `e : t ref`, y `e1 := e2 : unit` si `e1 : t ref` y `e2 : t`. Para demostrar que los programas bien tipados no se atascan con almacén, el capítulo 9 necesita una pieza más: un **tipado del almacén** (*store typing*) $\Sigma$ que dice qué tipo guarda cada dirección, con la regla $\Gamma \mid \Sigma \vdash \ell : \Sigma(\ell)\ \texttt{ref}$. La preservación pasa a decir que, si un paso crea o modifica celdas, existe un $\Sigma' \supseteq \Sigma$ con el que el programa resultante sigue bien tipado. Que el almacén solo crezca es lo que hace posible ese $\Sigma'$ (Pierce, *Types and Programming Languages*, capítulo 13).

*Diagrama: **Entorno y almacén.** A la izquierda, el entorno $\rho$ del programa del contador, con los nombres `crear_contador`, `a` y `b`. A la derecha, el almacén $\sigma$ con dos celdas: $\ell_0$ contiene 3 y $\ell_1$ contiene 1. Las flechas salen de las clausuras `a` y `b`, que guardan en su entorno capturado la dirección de su celda (`c`). Cada clausura apunta a una celda distinta, así que los contadores son independientes. Los nombres son inmutables; las celdas cambian de contenido.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-1))

> **Laboratorio interactivo: El almacén a la vista: ejecuta un programa con referencias y mira las celdas y los nombres que apuntan a cada una**
>
> Elige un programa de ejemplo o escribe el tuyo, y avanza operación por operación con el deslizador o con los botones. A la izquierda se dibujan los nombres del entorno, y a la derecha las celdas del almacén; la celda que acaba de leerse o escribirse se resalta. Prueba el ejemplo «alias» y cuenta cuántas flechas llegan a la celda de `a`. Después cambia `let b = a` por `let b = ref !a` y vuelve a mirar: la copia tiene su propia celda. Con «la misma celda dos veces» y «dos celdas distintas» la misma función da 4 y 2.
>
> A la izquierda, el entorno ρ: nombres que no cambian de significado. A la derecha, el almacén σ: celdas ℓ0, ℓ1… que sí cambian. Cada flecha dice «este nombre, o esta clausura, guarda la dirección de esa celda». Dos flechas a la misma celda son un alias. Prueba cambiar el programa: agrega un `let c = ref !a in` y mira cómo la copia tiene su propia celda.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-lab-1

## Aliasing: dos nombres para la misma celda

Cuando dos expresiones del programa pueden referirse a la misma celda hay un **alias** (*aliasing*). Pasa en cuanto una dirección se copia: `let b = a` copia la **llave**, no el casillero.

```
let a = ref 1
let b = a
let c = ref !a

b := 5;
  (!a, !b, !c)
```

El resultado es `(5, 5, 1)`. `a` y `b` son dos nombres de la celda $\ell_0$; `c` tiene su propia celda $\ell_1$, con una copia del **contenido** de `a`. Copiar la llave y copiar el contenido son operaciones distintas, y confundirlas es un error muy común.

El alias rompe algo valioso: la posibilidad de razonar sobre una función mirando solo su texto. Esta función incrementa dos celdas y devuelve la suma de sus contenidos:

```
let f x y =
  x := !x + 1;
  y := !y + 1;
  !x + !y
```

Con dos celdas distintas, `r` y `s`, ambas en 0, `f r s` devuelve 2. Con la misma celda dos veces, `f r r` devuelve **4**: el primer incremento deja un 1, el segundo un 2, y se suma $2 + 2$. La función es la misma y el texto de la llamada es casi el mismo; lo que cambia es una propiedad del almacén, si las dos llaves coinciden, que no se ve en ninguna parte. Por eso optimizar código con punteros es difícil.

Las defensas son tres: **Copiar** al recibir (copia defensiva, *defensive copy*), que cuesta tiempo y memoria; la **inmutabilidad**, porque si nadie escribe un alias es inofensivo; y que el lenguaje **prohíba** los alias que escriben, el camino de Rust.

## Paso por referencia, por valor y por compartición

Los alias nacen en la llamada a una función, y los lenguajes los resuelven de maneras distintas que se describen con el modelo del almacén. Llamemos «variable» a un nombre ligado a una celda que se puede cambiar (en Ceiba, una `ref`), y veamos qué recibe la función `f` cuando se la llama con un argumento `x`.

- **Por valor** (*call by value*): se evalúa `x` y se pasa **una copia** del valor, en una celda nueva del almacén para el parámetro. Lo que `f` haga con el parámetro no cambia la celda de `x` en quien llamó. Es el modo de C (siempre), de Go y, con las matizaciones de abajo, de Java.
- **Por referencia** (*call by reference*): el parámetro es un **alias de la variable** de quien llama: ambos nombres designan la misma celda. Lo que `f` escriba lo ve quien llamó. Es el modo de Fortran, de `var` en Pascal y de `&` en C++.
- **Por compartición** (*call by sharing*, o «por objeto»): los valores compuestos viven en una zona común (el montículo, *heap*), y las variables guardan referencias a ellos. Se pasa **una copia de la referencia**: `f` puede modificar el objeto, y lo ve quien llamó, pero si reasigna su parámetro a otro objeto, solo cambia el nombre local. Es el modo de Python, JavaScript, Ruby y de los objetos en Java.

En Ceiba, como las variables no se pueden reasignar, lo único que se pasa es un **valor**, y ese valor puede ser una dirección. Para obtener un efecto como el de la referencia, se pasa la `ref`.

```
let intercambiar a b =
  let t = !a in
  a := !b;
  b := t

let x = ref 1
let y = ref 2

intercambiar x y;
  (!x, !y)
```

Da `(2, 1)`. Sin referencias, una función con dos enteros solo puede devolver el par al revés.

*Diagrama: **Tres maneras de pasar un argumento.** Tres paneles que ejecutan la misma llamada `f(x)` con `x` en la celda $\ell_0$. Por valor: la función recibe una celda nueva $\ell_1$ con copia del valor; escribir en ella no toca $\ell_0$. Por referencia: el parámetro y `x` apuntan a la misma celda $\ell_0$; escribir cambia a `x`. Por compartición: la variable `x` guarda la dirección de un objeto $\ell_0$ en el montículo y la función recibe una copia de esa dirección; puede mutar el objeto (se ve desde `x`), pero reasignar el parámetro a otro objeto no cambia a `x`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-2))

### Práctica (en la terminal): Paso por compartición en Python

Vas a comprobar con Python que una función puede mutar el objeto que recibe pero no cambiar a qué objeto apunta el nombre de quien llama. Necesitas Python 3, que ya trae el sistema o se instala desde python.org.

1. Guarda este programa como `comparticion.py`:

```
def f(lista, n):
    lista.append(99)   # muta el objeto compartido
    lista = [0]        # solo cambia el nombre local
    n = n + 1          # los enteros no se pueden mutar

a = [1]
m = 10
f(a, m)
print(a, m)

x = [1]
y = x
y.append(2)
print(x, x is y)

z = list(x)
z.append(3)
print(x, z)
```

2. Ejecútalo con el comando de tu sistema.

```
# Windows (PowerShell)
python comparticion.py

# macOS y Linux
python3 comparticion.py
```

3. Cambia `lista.append(99)` por `lista += [99]` y vuelve a correrlo. Después deja `lista.append(99)` y cambia `lista = [0]` por `lista[:] = [0]`.

**Qué observar:** la primera línea es `[1, 99] 10`: la lista cambió (por compartición, `f` la mutó) y el entero no. La segunda, `[1, 2] True`: `x` e `y` son el mismo objeto, un alias; `is` pregunta si son la misma celda. La tercera, `[1, 2] [1, 2, 3]`: `list(x)` es una copia. En el paso 3, `+=` muta el objeto y nada cambia; con `lista[:] = [0]` la primera línea pasa a `[0] 10`.

## Referencias y polimorfismo: la restricción de valores de ML

La familia **ML** (*Meta Language*, de la que vienen Standard ML y OCaml) fue la primera en toparse con este problema. En el capítulo 10 la regla del `let` generaliza: si `e1` tiene tipo $\tau$, el nombre se liga al esquema $\forall \bar\alpha.\,\tau$ con las variables que no aparecen en el entorno, y cada uso del nombre puede instanciarlas distinto. Con celdas eso se vuelve inseguro. Considera esta secuencia:

```
let r = ref []
r := [1];
cabeza !r ^ "!"
```

`ref []` tiene tipo `'a list ref`, con `'a` libre. Si el `let` generaliza, `r` recibe el esquema $\forall \alpha.\ \alpha\ \texttt{list ref}$ y cada uso instancia $\alpha$ por separado. En `r := [1]` es `int`: se guarda una lista de enteros. En `cabeza !r ^ "!"` es `string`: se lee la **misma celda** como una lista de cadenas y se concatena. El verificador aceptaría el programa y la ejecución sumaría un entero como texto: la seguridad de tipos del capítulo 9 se rompe. Una variable de tipo libre promete que el valor sirve para cualquier tipo, y una celda mutable no puede cumplirlo.

La solución clásica es la **restricción de valores** (*value restriction*, Wright 1995; antes Tofte 1990 con variables «imperativas»). Solo se generaliza el `let` cuando el lado derecho es un **valor sintáctico** (*syntactic value*), una expresión que no puede crear celdas ni ejecutar efectos al evaluarse: constantes, variables, funciones (`fun x -> e`), constructores y tuplas aplicados a valores, `[]` y `v :: vs`. La aplicación de función y `ref e` **no** son valores sintácticos (podrían hacer cualquier cosa). La regla de `let` se parte en dos:

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \quad e_1\ \text{es un valor sintáctico} \quad \Gamma,\ x : \mathrm{gen}(\Gamma, \tau_1) \vdash e_2 : \tau_2}{\Gamma \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 : \tau_2}\;\textsf{T-LetGen}
$$

$$
\dfrac{\Gamma \vdash e_1 : \tau_1 \quad e_1\ \text{no es un valor sintáctico} \quad \Gamma,\ x : \tau_1 \vdash e_2 : \tau_2}{\Gamma \vdash \texttt{let}\ x = e_1\ \texttt{in}\ e_2 : \tau_2}\;\textsf{T-LetMono}
$$

Con `T-LetMono`, las variables de $\tau_1$ no se cuantifican: quedan **débiles** (*weak type variables*), y el primer uso las fija. `let r = ref []` da `r : '_weak1 list ref` en OCaml (en Standard ML, `'_a`), y tras `r := [1]` la variable queda fijada en `int`: leer la celda como lista de cadenas ya es un error de tipo. A cambio rechaza algunos programas buenos, sobre todo las **aplicaciones parciales**: `let f = map (fun x -> x)` no se generaliza. La salida habitual es **expandir η** (*eta-expansion*): `fun xs -> map (fun x -> x) xs` es una función y sí se generaliza.

**Teorema 12.2** (la restricción de valores es segura). En Ceiba 0.8, con `T-LetGen` solo para valores sintácticos y `T-LetMono` en los demás casos, todo programa cerrado bien tipado nunca se atasca: cada configuración alcanzable es un valor, es `error` (una división por cero, `cabeza []`, un `perform` sin manejador o un `match` incompleto, como en el [capítulo 9](https://aaramirez.github.io/lenguajes-de-programacion/09-sistemas-de-tipos.html)) o puede dar un paso.

La demostración completa es la de progreso y preservación con tipado del almacén (Wright y Felleisen, 1994). El esquema de los dos casos que importan es este:

- **`let x = e1 in e2` con `T-LetGen`.** Como $e_1$ es un valor sintáctico, evaluarlo no toca el almacén ni crea celdas. Entonces el lema de sustitución polimórfica vale: cada uso de `x` en $e_2$ se reemplaza por una copia de $e_1$ con el tipo que ese uso instancia, y las copias no comparten nada, porque ninguna contiene una celda.
- **`let x = e1 in e2` con `T-LetMono`.** Aquí $\tau_1$ no se generaliza, así que `x` tiene **un solo** tipo en todo $e_2$. Si $e_1$ se evalúa a una dirección $\ell$, la preservación da un $\Sigma'$ con $\Sigma'(\ell) = \tau$ (el tipado del almacén es monomórfico: una celda, un tipo), y todos los usos de `x` ven $\ell : \tau\ \texttt{ref}$. Escribir por un uso y leer por otro siempre coincide en $\tau$: el caso de `ref []` del principio no tiene derivación.

El progreso sale de que un valor bien tipado de tipo `t ref` es una dirección del dominio de $\Sigma$.

OCaml usa una restricción **relajada** (Garrigue, 2004) que generaliza las variables que aparecen solo en posiciones covariantes, la varianza del capítulo 11. Haskell no tiene este problema porque las celdas viven en `IO`: el siguiente tema.

*Diagrama: **Por qué `ref []` no se puede generalizar.** Arriba, el programa en tres pasos. Debajo, dos columnas. A la izquierda, el `let` generalizando (en rojo): la celda $\ell_0$ está única, pero el nombre `r` tiene tipo $\forall\alpha.\,\alpha\ \texttt{list}\ \texttt{ref}$, y dos usos lo ven como `int list ref` y `string list ref` a la vez: las dos flechas llegan a la misma celda con tipos incompatibles. A la derecha, la restricción de valores (en verde): `r` conserva un solo tipo débil, el primer uso fija `int`, y el segundo uso, que pide `string`, es un error de tipo antes de ejecutar.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-3))

### Práctica (en el navegador): Variables de tipo débiles en OCaml

Vas a ver el verificador de OCaml aplicar la restricción de valores. No necesitas instalar nada.

1. Abre el *playground* de OCaml, [ocaml.org/play](https://ocaml.org/play).
2. Ejecuta `let r = ref []` y mira el tipo que muestra.
3. Ejecuta `r := [1]` y vuelve a pedir el tipo con `r` en otra línea.
4. Ejecuta `let id = fun x -> x`, `let id2 = id id` y `let id3 = fun x -> id id x`, y compara los tres tipos.
5. Prueba `"a" :: !r` y mira el error.

**Qué observar:** en el paso 2, `r : '_weak1 list ref`: la variable débil es la señal de que el verificador no generalizó, y en el paso 3 el tipo cambió a `int list ref`: el primer uso fijó la variable. En el paso 4, `id : 'a -> 'a` se generaliza por ser una función; `id id` es una aplicación, así que `id2` queda con una variable débil; y `id3`, expandida en η, vuelve a ser polimórfica. El paso 5 da un error de tipo: la lista de enteros y la de cadenas ya no se pueden mezclar, que es la protección que no existiría sin la restricción.

## Efectos como tipos: mónadas en una sección

Hay una segunda manera de convivir con los efectos: **no tenerlos** en el lenguaje, y representarlos como datos. Un efecto es un **cómputo** (*computation*) que, cuando se ejecute, hace cosas; el tipo del cómputo lo dice. Así Haskell es puro: una acción que imprime tiene otro tipo, `IO a`, «un programa que, al ejecutarse, produce un `a`». La estructura matemática detrás es la **mónada** (*monad*), que Eugenio Moggi (1991) propuso como modelo de los efectos y Philip Wadler (década de 1990) llevó a la programación.

Una mónada es un constructor de tipos $M$ con dos operaciones:

- $\mathrm{retornar} : a \to M\,a$, que convierte un valor puro en un cómputo que no hace nada y lo devuelve;
- $\mathrm{ligar} : M\,a \to (a \to M\,b) \to M\,b$ (en Haskell, `>>=`, *bind*), que **encadena** un cómputo con lo que sigue, pasándole su resultado.

Que cumplan tres leyes: $\mathrm{ligar}\ (\mathrm{retornar}\ x)\ f = f\ x$ (identidad por la izquierda), $\mathrm{ligar}\ m\ \mathrm{retornar} = m$ (identidad por la derecha) y $\mathrm{ligar}\ (\mathrm{ligar}\ m\ f)\ g = \mathrm{ligar}\ m\ (\lambda x.\,\mathrm{ligar}\ (f\ x)\ g)$ (asociatividad). Con Ceiba 0.8 se puede escribir la mónada de **estado**: un cómputo con estado es una función que recibe el estado y devuelve el par (valor, estado nuevo).

```
let retornar x = fun s -> (x, s)

let ligar m f = fun s ->
  match m s with
  | (a, s1) -> f a s1

let obtener = fun s -> (s, s)
let poner n = fun s -> ((), n)

let incrementar = ligar obtener (fun n -> poner (n + 1))
let dos_veces = ligar incrementar (fun u -> incrementar)

match dos_veces 5 with
  | (v, s) -> s
```

Da 7: `dos_veces` es un cómputo que, aplicado al estado inicial 5, lo incrementa dos veces. No hay celdas ni asignaciones: el estado es el segundo componente del par, y `ligar` lo hila de un cómputo al siguiente, que es exactamente lo que las reglas `E-Seq` y `E-Let` hacían con $\sigma$. La identidad por la derecha es el ejercicio 4.

El precio es la comodidad: todo código con estado se escribe en esa forma, o con una notación que la disfraza (`do` en Haskell). Y los efectos distintos se componen mal: combinar estado, fallos y registro exige apilar mónadas con **transformadores de mónadas** (*monad transformers*).

## Efectos algebraicos y manejadores: excepciones, estado y generadores con una sola idea

Las mónadas tienen un inconveniente: ligan el **significado** del efecto a la forma en que se encadena. Los **efectos algebraicos** (Plotkin y Power, 2001-2003) separan las dos cosas: el programa solo **pide** el efecto (una *operación*), y otro código, el **manejador** (*handler*, Plotkin y Pretnar, 2009), decide qué significa. Es como lanzar una excepción, pero el que atiende puede **devolver una respuesta** y dejar que el programa siga donde se quedó.

> **Imagínalo así.** Un empleado necesita una firma. En vez de salir a buscarla, deja una nota en la bandeja y espera. Un asistente (el manejador) la recoge y decide: trae la firma (y el empleado sigue desde el mismo punto), dice «la gerente no está» y cancela el trámite, o prueba con tres firmantes distintos. El empleado solo sabe que pidió algo. La nota es el **efecto**; lo que hace el asistente es el **manejador**.

Ceiba 0.8 agrega tres formas, con esta sintaxis exacta (el [capítulo 13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html) la reutiliza para los generadores):

```
effect Leer : unit -> int                  -- declara un efecto: nombre, tipo del argumento y del resultado

perform Leer ()                            -- pide el efecto Leer con el argumento (): el programa se suspende aquí

handle e with
| return x -> e1                           -- si e termina con el valor x, el resultado es e1
| Leer () k -> e2                          -- si e pide Leer (), corre e2 con k = «el resto de e»; k v reanuda con v
```

Un efecto se declara con `effect` y un nombre que empieza con mayúscula, como un constructor, y con un tipo `a -> b`: recibe un `a` y su respuesta es un `b`. `perform Op v` es una expresión de tipo `b`. `handle e with …` evalúa `e`; si `e` termina con un valor, entra la cláusula `return x ->`. Si `e` hace `perform Op v` para una operación que el manejador conoce, se **interrumpe** `e`, y se corre la cláusula `Op patrón k -> …`, donde `k` es la **continuación**: una función que representa «lo que le faltaba hacer a `e` desde el `perform` hasta el final del `handle`». Llamar `k w` **reanuda** a `e`, y el `perform` que lo suspendió vale `w`. Las reglas de tipos no llevan anotaciones de efectos:

$$
\dfrac{\texttt{effect}\ \mathsf{Op} : \tau_1 \to \tau_2 \qquad \Gamma \vdash e : \tau_1}{\Gamma \vdash \texttt{perform}\ \mathsf{Op}\ e : \tau_2}\;\textsf{T-Perform}
$$

$$
\dfrac{\Gamma \vdash e : \tau \qquad \Gamma,\ x{:}\tau \vdash e_r : \sigma \qquad \forall i.\ \texttt{effect}\ \mathsf{Op}_i : \tau_i \to \tau_i' \quad \Gamma,\ p_i{:}\tau_i,\ k{:}\tau_i' \to \sigma \vdash e_i : \sigma}{\Gamma \vdash \texttt{handle}\ e\ \texttt{with}\ |\ \texttt{return}\ x \to e_r\ |\ \mathsf{Op}_i\ p_i\ k \to e_i : \sigma}\;\textsf{T-Handle}
$$

Fíjate en el tipo de `k`: va de `τ'` (lo que responde el `perform`) a `σ`, el tipo del **resultado de toda la expresión** `handle`. La semántica de paso pequeño usa **contextos de evaluación** (*evaluation contexts*) $E$ (el «hueco» donde ocurre el siguiente paso, como en el capítulo 7). Con $h$ el manejador completo:

$$
\texttt{handle}\ v\ \texttt{with}\ h \;\to\; e_r[x := v] \qquad\textsf{P-Return}
$$

$$
\texttt{handle}\ E[\texttt{perform}\ \mathsf{Op}\ v]\ \texttt{with}\ h \;\to\; e_{\mathsf{Op}}[p := v,\ k := \lambda y.\ \texttt{handle}\ E[y]\ \texttt{with}\ h] \qquad\textsf{P-Op}
$$

La segunda regla vale cuando $E$ no contiene otro `handle` que maneje $\mathsf{Op}$ (el más cercano gana). Dice todo: se corta el programa en el punto del `perform`, y **lo que quedaba**, $E$, se convierte en la función $\lambda y.\ \texttt{handle}\ E[y]\ \texttt{with}\ h$, que vuelve a envolver el trozo reanudado en el mismo manejador (un manejador «profundo», *deep handler*). En la máquina CEK, $E$ es el trozo de $\kappa$ entre el marco del `perform` y el del `handle` que lo maneja: capturar es cortar la lista de marcos, y reanudar es volver a ponerlos donde se llama a `k`.

```
type Marco = { f: string; next: Marco | null; [campo: string]: unknown };
type Continuacion = { trozo: Marco[]; manejador: Marco }; // los marcos entre el perform y el handle, y el handle

// k v: pone el trozo, otra vez con su manejador, sobre la continuación del lugar donde se llama a k
function reanudar(k: Continuacion, actual: Marco | null): Marco | null {
  let kont: Marco | null = { ...k.manejador, next: actual };
  for (let i = k.trozo.length - 1; i >= 0; i--) kont = { ...k.trozo[i], next: kont };
  return kont;
}
```

Con esa sola idea se escriben, como bibliotecas, cosas que otros lenguajes tienen como características separadas. Los tres usos clásicos se distinguen por **cuántas veces se llama a `k`**.

**Cero veces: una excepción.** Si la cláusula no llama a `k`, el programa suspendido no se reanuda nunca: se descarta, y el resultado del `handle` es lo que diga la cláusula.

```
effect Fallar : string -> int
type 'a resultado = Ok of 'a | Falla of string

let con_excepcion prog =
  handle prog () with
  | return x -> Ok x
  | Fallar m k -> Falla m
```

**Una vez: estado.** Un manejador de estado hace que cada cláusula devuelva una **función del estado**, y reanuda con la respuesta y el estado actualizado. Con dos efectos, `Obtener : unit -> int` y `Poner : int -> unit`:

```
effect Obtener : unit -> int
effect Poner : int -> unit

let con_estado inicial prog =
  (handle prog () with
   | return x -> (fun s -> (x, s))
   | Obtener () k -> (fun s -> k s s)
   | Poner n k -> (fun s -> k () n)) inicial
```

En `Obtener () k -> (fun s -> k s s)`, la cláusula devuelve una función que, dado el estado `s`, reanuda el programa con `s` como respuesta de `Obtener` (primer `s`) y sigue con el mismo estado (segundo `s`). En `Poner n k`, reanuda con `()` y con el estado nuevo `n`. El `return` devuelve el par (valor, estado final). Con `programa () = perform Poner (perform Obtener () + 1); perform Poner (perform Obtener () * 2); perform Obtener ()`, el estado 5 se vuelve 6, luego 12, y `con_estado 5 programa` da `(12, 12)`. **Hace lo mismo que la mónada de estado de la sección anterior, pero el programa no está escrito en forma monádica**: usa `perform` como si fuera una llamada normal.

**Muchas veces: no determinismo.** Si la cláusula llama a `k` dos veces, el resto del programa corre **una vez por cada respuesta**. Con `effect Elegir : unit -> bool`:

```
effect Elegir : unit -> bool

let rec anexar a b =
  match a with
  | [] -> b
  | x :: xs -> x :: anexar xs b

let todos prog =
  handle prog () with
  | return x -> [x]
  | Elegir () k -> anexar (k true) (k false)

todos (fun () -> let a = perform Elegir () in let b = perform Elegir () in (a, b))
```

El resultado es `[(true, true), (true, false), (false, true), (false, false)]`: las cuatro combinaciones, porque `k` se llamó dos veces en cada `Elegir`. En Ceiba las continuaciones se pueden **reusar**; en OCaml 5 (2022) cada una se reanuda **una sola vez**, por rendimiento.

El poder de los manejadores se ve al **combinarlos**. El mismo programa, con efectos de registro (`Log`), estado, y falla (`Fallar`), cambia de significado según qué manejadores se pongan, y en qué orden:

```
let programa () =
  perform Log "empiezo";
  let x = perform Obtener () in
  perform Poner (x + 1);
  perform Log "sumo uno";
  if x > 3 then perform Fallar "x es muy grande" else x * 10
```

Con el estado inicial 5, `x > 3` y el programa falla. Con `con_registro (fun () -> con_estado 5 (fun () -> con_excepcion programa))` el resultado es `((Falla "x es muy grande", 6), "empiezo;sumo uno;")`: la excepción es la capa de **adentro**, así que se desecha solo lo que quedaba del programa, y el estado (6) y el registro sobreviven. Con `con_registro (fun () -> con_excepcion (fun () -> con_estado 5 programa))` el resultado es `(Falla "x es muy grande", "empiezo;sumo uno;")`: ahora la excepción está **fuera** del estado, y descartar la continuación descarta también el manejador de estado: el 6 se pierde. Con la excepción en la capa de más afuera, hasta el registro se pierde y el resultado es solo `Falla "x es muy grande"`. Con manejadores esto se decide al **instalarlos**, sin tocar el programa.

*Diagrama: **El camino de un `perform`.** Diagrama de secuencia con tres participantes: el programa, el manejador de estado y el manejador de excepción, uno dentro del otro. ① El programa ejecuta `perform Poner 6`. ② El efecto sube: el manejador de excepción no maneja `Poner`, lo deja pasar. ③ El manejador de estado sí lo maneja: recibe la continuación `k` (la que incluye al manejador de excepción) y corre su cláusula. ④ La cláusula llama `k ()` con el estado nuevo y el programa se reanuda justo después del `perform`. ⑤ Más tarde, `perform Fallar` sube, es manejado por el de excepción, y como esa cláusula no llama a `k`, el programa no se reanuda: el resultado de ese `handle` es `Falla`.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-4))

*Diagrama: **El orden de los manejadores cambia el resultado.** Dos columnas con el mismo programa. A la izquierda, estado afuera y excepción adentro: la falla descarta solo el programa, el estado 6 se conserva y el resultado es `(Falla, 6)`. A la derecha, excepción afuera y estado adentro: la falla descarta la continuación que incluía al manejador de estado, el 6 se pierde y el resultado es `Falla`. Cada columna dibuja las capas como cajas anidadas y la zona que se descarta en rosa.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-diagrama-5))

> **Laboratorio interactivo: Un manejador de efectos en Ceiba: el mismo código produce un registro, un estado o una excepción según el manejador**
>
> El programa de arriba (editable) se envuelve en hasta tres capas: registro, estado y excepción. Elige las capas y su orden con las tres listas, y cambia el estado inicial. El deslizador recorre cada `perform`, cada reanudación `k v` y cada `return`: la figura dibuja la capa que atiende y las capas que se saltan. Prueba el orden «excepción afuera, estado adentro» y compara el resultado con «estado afuera, excepción adentro», y quita la capa de excepción con el estado inicial en 5 para ver el error de un efecto sin manejador.
>
> El programa es el mismo; cambia lo que lo rodea. Cada capa es un `handle`: **registro** junta los mensajes de `Log`, **estado** responde `Obtener` y `Poner`, **excepción** contesta `Fallar` sin reanudar. Cambia el orden de las capas (¿se pierde el estado o el registro cuando ocurre la falla?), quita una (¿qué pasa con un efecto que nadie maneja?) o cambia el estado inicial a 2 para que el programa no falle.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html#12-lab-2

## La propiedad y los préstamos de Rust como respuesta al aliasing (a fondo en Rust)

Rust ataca el problema de raíz con una regla que el verificador comprueba antes de ejecutar: en cada momento, un valor tiene **un dueño** y se puede tener o bien varias referencias de solo lectura (`&T`) o bien **una** referencia de escritura (`&mut T`), nunca las dos. Con eso no hay alias que escriban, y la función `f` de arriba con `f(&mut r, &mut r)` no compila. El detalle está en el temario de [Rust](https://aaramirez.github.io/rust/temario.html).

> **Un caso real.** Un equipo de una plataforma de reservas tenía una caché compartida: un diccionario que varios módulos usaban para guardar el resultado de consultas. Un módulo recibía un objeto de la caché, lo modificaba para dar formato a un informe y lo devolvía; semanas después otro módulo mostraba datos con formato extraño. El objeto modificado era el mismo de la caché: dos nombres, un solo objeto, y nadie había copiado. La corrección fue copiar al sacar el objeto y, después, volverlo inmutable.

> **En la práctica.** **Dónde vive esto.** Los manejadores de efectos están en OCaml 5 (módulo `Effect`, 2022), en el lenguaje Koka (Daan Leijen) que los lleva en el tipo y en Eff. Las mónadas son la norma en Haskell (`IO`, `State`).

## Ejercicios

**Ejercicio 12.1** ★☆☆. ¿Qué valor da `let r = ref 1 in let s = r in r := 2; !s`? ¿Y `let r = ref 1 in let s = ref !r in r := 2; !s`? Explica la diferencia con los casilleros.

**Pista.** En el primero `s` copia la llave; en el segundo, el contenido.

**Solución.** El primero da 2: `r` y `s` son dos nombres de la misma celda. El segundo da 1: `ref !r` alquila un casillero nuevo con una copia del contenido de `r`, y `r := 2` solo cambia el casillero viejo.

**Ejercicio 12.2** ★☆☆. Calcula `let r = ref 0 in (r := !r + 1; !r) - (r := !r * 10; !r)` evaluando de izquierda a derecha y de derecha a izquierda.

**Pista.** Lleva el contenido de `r` paso a paso en cada orden.

**Solución.** De izquierda a derecha: el operando izquierdo deja `r = 1` y vale 1; el derecho deja `r = 10` y vale 10; el resultado es $1 - 10 = -9$. De derecha a izquierda: el derecho deja $r = 0 \cdot 10 = 0$ y vale 0; el izquierdo deja `r = 1` y vale 1; el resultado es $1 - 0 = 1$. Con efectos, el orden de evaluación es parte del significado.

**Ejercicio 12.3** ★★☆. Con la restricción de valores, ¿cuáles de estos `let` se generalizan? (a) `let id = fun x -> x`; (b) `let r = ref []`; (c) `let p = ([], [])`; (d) `let f = map (fun x -> x)`; (e) `let n = (fun x -> x) 5`.

**Pista.** Un `let` se generaliza solo si el lado derecho es un valor sintáctico: variable, constante, `fun`, constructor o tupla de valores. Una aplicación nunca lo es.

**Solución.** (a) Sí: es una función. (b) No: `ref []` es una aplicación de `ref`, y es justamente el caso peligroso. (c) Sí: es una tupla de valores (`[]` es un valor). (d) No: es una aplicación parcial, y su tipo `'a list -> 'a list` quedaría débil; se arregla con `fun xs -> map (fun x -> x) xs`. (e) No es un valor, pero su tipo es `int` y no tiene variables que generalizar: no se pierde nada.

**Ejercicio 12.4** ★★☆. Demuestra la identidad por la derecha de la mónada de estado: `ligar m retornar = m`, para todo cómputo `m` (una función que recibe un estado y devuelve un par).

**Pista.** Dos funciones son iguales si dan el mismo resultado para todo `s`. Desarrolla `ligar m retornar` sobre un `s` cualquiera.

**Solución**

`ligar m retornar` es `fun s -> match m s with (a, s1) -> retornar a s1`. Como `retornar a s1 = (a, s1)`, queda `fun s -> match m s with (a, s1) -> (a, s1)`. Como `m s` es un par, hacer `match` y reconstruirlo es lo mismo que `m s`, y entonces la función es `fun s -> m s`, que es `m` por extensionalidad.

**Ejercicio 12.5** ★★★. Escribe un manejador `contar` para `effect Elegir : unit -> bool` que devuelva **cuántos caminos** tiene un programa, es decir, cuántas veces llega al final cuando se toman todas las combinaciones de respuestas. ¿Cuántos son con tres `perform Elegir ()` seguidos?

**Pista.** El `return` cuenta 1; cada `Elegir` suma lo que da reanudar con `true` y con `false`.

**Solución**

`let contar prog = handle prog () with | return x -> 1 | Elegir () k -> k true + k false`. Con tres `Elegir` el resultado es 8: cada `Elegir` duplica los caminos ($2^3$). Es un manejador que llama a `k` dos veces, y por eso necesita continuaciones que se puedan reanudar más de una vez (en OCaml 5 esto no se puede, y se resolvería de otra manera).

## La idea clave

El estado mutable rompe la transparencia referencial y obliga a ampliar la semántica con un almacén que se hila de una subexpresión a la siguiente; con él, el orden de evaluación pasa a importar, aparecen los alias y la generalización del `let` solo es segura para valores sintácticos. Hay dos maneras de gobernar los efectos: llevarlos en los tipos como mónadas, o separar la petición (`perform`) de su significado (el manejador), que recibe como `k` lo que le faltaba al programa y decide si reanudarlo cero, una o muchas veces: excepciones, estado y no determinismo son tres manejadores de la misma idea. Hacer explícito el estado en la semántica es lo que permite razonar sobre programas con efectos.

## Pruébate

### Pruébate

- **¿Qué tiene que agregar la semántica de paso grande para dar significado a `ref`, `!` y `:=`?**
  Respuesta: Un almacén $\sigma$, función parcial de direcciones a valores, que entra y sale de cada juicio: $\rho \vdash \langle e, \sigma \rangle \Downarrow \langle v, \sigma' \rangle$. Las reglas hilan el almacén de izquierda a derecha, y el orden de evaluación pasa a importar.
- **¿Qué es un alias y por qué complica el razonamiento?**
  Respuesta: Dos nombres para la misma celda: una escritura por uno se ve por el otro, y `f x y` se comporta distinto si `x` e `y` coinciden, algo que el texto de la llamada no muestra.
- **¿En qué se diferencian el paso por referencia y el de compartición?**
  Respuesta: En el primero el parámetro es un alias de la variable de quien llama. En el segundo se copia la referencia a un objeto: se puede mutar el objeto, pero reasignar el parámetro solo cambia el nombre local.
- **¿Por qué no se puede generalizar `let r = ref []`?**
  Respuesta: Porque `r : ∀'a. 'a list ref` permitiría escribir una lista de enteros y leerla como lista de cadenas por la misma celda. La restricción de valores solo generaliza si el lado derecho es un valor sintáctico, y `ref []` no lo es.
- **¿Qué hace la continuación `k` en un manejador de efectos?**
  Respuesta: Representa el resto del programa desde el `perform` hasta el `handle`. Llamar `k v` reanuda el programa con `v` como respuesta del `perform`; no llamarla lo descarta (una excepción); llamarla varias veces repite el resto (no determinismo).
- **¿Por qué importa el orden de los manejadores?**
  Respuesta: Al descartar una continuación se descartan los manejadores que contenía: con la excepción afuera del estado, el estado se pierde; con el estado afuera, sobrevive.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la lógica de separación y cómo razona sobre programas con punteros y alias?
   Pista: busca «separation logic Reynolds O'Hearn».
2. ¿Cambia el resultado según se apile `StateT` sobre `ExceptT` o al revés, y cómo se compara con el orden de los manejadores de este capítulo?
   Pista: busca «StateT over ExceptT vs ExceptT over StateT».
3. ¿Qué es el tipado de efectos con filas (*effect rows*) en Koka?
   Pista: busca «Koka row-polymorphic effect types».
4. ¿Cómo se comparan los *lenses*, las estructuras de datos persistentes y la inmutabilidad como alternativas al estado mutable?
   Pista: busca «persistent data structures Okasaki».
5. ¿Qué es un manejador «superficial» (*shallow handler*) y en qué se distingue del profundo?
   Pista: busca «shallow versus deep handlers Hillerström Lindley».

## Para saber más

### Para saber más

- [Handlers of Algebraic Effects, de Plotkin y Pretnar](https://homepages.inf.ed.ac.uk/gdp/publications/Effect_Handlers.pdf) · el artículo que introdujo los manejadores, en inglés
- [Effect handlers, en el manual de OCaml](https://ocaml.org/manual/effects.html) · el módulo Effect de OCaml 5, en inglés
- [Koka, el lenguaje con tipos de efectos](https://koka-lang.github.io/koka/doc/book.html) · una guía con ejemplos de manejadores, en inglés
- [Monads for functional programming, de Philip Wadler](https://homepages.inf.ed.ac.uk/wadler/papers/marktoberdorf/baastad.pdf) · la introducción clásica a las mónadas, en inglés
- [Relaxing the value restriction, de Jacques Garrigue](https://www.math.nagoya-u.ac.jp/~garrigue/papers/morepoly-long.pdf) · la restricción de valores de OCaml, en inglés
- [Understanding Ownership, en The Rust Book](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html) · propiedad y préstamos, en inglés
- [Types and Programming Languages, de Pierce](https://www.cis.upenn.edu/~bcpierce/tapl/) · el capítulo 13 sobre referencias y tipado del almacén, en inglés
