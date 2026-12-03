# Tienda - Maquetado semántico y jerarquía CSS

Proyecto de práctica de HTML semántico y CSS (SENA - ADSO, ficha 3381732).

## Estructura del proyecto

- `index.html`: catálogo con `header`, `nav`, `main`, `section`, `article`, `aside` y `footer`.
- `estilos.css`: herencia desde `body`, selectores por zona y clases para los botones de compra.

## Cálculo de especificidad

| Tipo de selector | Puntos |
|------------------|--------|
| Etiqueta         | 1      |
| Clase            | 10     |
| ID               | 100    |

Cuando dos reglas entran en conflicto, gana la de mayor puntaje. Si empatan, gana la que está después en el archivo (cascada).

### Selectores del proyecto

| Selector              | Cálculo      | Puntos |
|-----------------------|--------------|--------|
| `body`                | 1 etiqueta   | 1      |
| `header nav a`        | 3 etiquetas  | 3      |
| `aside a`             | 2 etiquetas  | 2      |
| `footer a`            | 2 etiquetas  | 2      |
| `.btn-comprar`        | 1 clase      | 10     |
| `.btn-destacado`      | 1 clase      | 10     |

### Conflicto inicial (versión con ID)

| Selector            | Cálculo    | Puntos |
|---------------------|------------|--------|
| `#btn-destacado`    | 1 ID       | 100    |
| `.btn-comprar`      | 1 clase    | 10     |

El ID (100) superaba a la clase (10), por lo que el enlace se veía rojo aunque la regla verde estuviera después en el archivo.

### Refactorización

Se eliminó el `#id` y se pasó a un sistema plano de etiquetas y clases, sin `!important`:

- `.btn-comprar` es la clase base (verde).
- `.btn-destacado` es el modificador (rojo) y va después de la base.
- Ambas valen 10 puntos, así que el orden decide y no hay colisión.
- Los selectores de zona se aplanaron: `header nav ul li a` (5 pts) pasó a `header nav a` (3 pts).

## Herencia

`font-family` y `color` se declaran solo en `body`. Los `h2`, `p` y `li` los heredan automáticamente. Los enlaces `<a>` tienen su propio color por zona.


# Hallazgos: El Modelo de Caja

Todo elemento HTML es una caja con cuatro capas, de adentro hacia afuera: **contenido → padding → border → margin**. En la tienda trabajé estas capas sobre los `<article>` (las tarjetas de producto) con esta regla:

```css
article {
    padding: 20px;
    margin: 15px;
}
```

### 1. Diferencia práctica entre Margin y Padding

**Padding (espacio interno):** está dentro de la caja, entre el contenido y el borde. Si la caja tiene fondo, el padding se pinta con ese fondo. En los `article` apliqué `padding: 20px`, y así el título, la descripción, el precio y el enlace "Comprar" ya no quedan pegados a los bordes de la tarjeta.

**Margin (espacio externo):** está fuera de la caja y es siempre transparente, no se pinta con el fondo. Con `margin: 15px` cada tarjeta se separa de las demás y de los bordes del `<main>`.

Lo que observé:
- Como los `article` todavía no tienen fondo ni borde, el padding casi no se nota a simple vista, pero en DevTools se resalta en verde. El margin se resalta en naranja.
- Si quiero que un elemento "respire" por dentro, uso padding. Si quiero alejarlo de sus vecinos, uso margin.

| | Padding | Margin |
|---|---|---|
| Ubicación | Dentro del borde | Fuera del borde |
| Se pinta con el fondo | Sí | No |
| Colapsa con vecinos | No | Sí (en vertical) |
| Mi valor en el proyecto | 20px | 15px |

### 2. Por qué es obligatorio usar `box-sizing: border-box`

Por defecto los navegadores usan `content-box`: el `width` mide **solo el contenido**, y el padding y el border se suman por fuera. Ejemplo con una tarjeta de `width: 300px` y mi `padding: 20px`:

- `content-box`: 300 + 20 + 20 = **340px** reales (más el margin).
- `border-box`: **300px** reales, y el contenido se encoge a 260px para dejar espacio al padding.

Con `content-box` tendría que calcular a mano cada vez (`width` menos padding menos border) para que las tarjetas encajen, y si me equivoco se desbordan de su contenedor o se rompen las columnas. Con `border-box` el `width` es el tamaño final de la caja, así que el diseño es predecible aunque cambie el padding.

Por eso agregué la regla global al inicio del CSS:

```css
*, *::before, *::after {
    box-sizing: border-box;
}
```

Nota: en mi página actual los `article` no tienen `width` definido, por lo que ocupan todo el ancho disponible y la diferencia aún no se ve. Se vuelve importante cuando defina anchos (por ejemplo, tarjetas en columnas).

### 3. Cómo se ven afectados los elementos hermanos con un margen grande

Los hermanos son elementos al mismo nivel, como los cuatro `<article>` dentro de `<section>`. Un margen grande en uno de ellos lo aleja de los demás:
- **Margen vertical** (`margin-top` / `margin-bottom`): los hermanos de abajo bajan, y si es `margin-top`, el de arriba queda más lejos.
- **Margen horizontal** (`margin-left` / `margin-right`): como los `article` son elementos de bloque, el margen reduce el ancho disponible y mueve el contenido hacia adentro.

Hallazgos concretos de mi proyecto:
1. **Colapso de márgenes:** entre dos tarjetas seguidas la separación es de **15px, no 30px**. Los márgenes verticales de bloques contiguos no se suman: prevalece el mayor. Si una tarjeta tuviera `margin-bottom: 15px` y la siguiente `margin-top: 50px`, la separación sería 50px, no 65px.
2. **En horizontal no hay colapso:** los márgenes izquierdo y derecho sí se aplican completos (15px por lado).
3. **Auditoría en DevTools (pestaña Computed):** comprobé que el diagrama muestra padding 20 y margin 15 en los cuatro lados, igual que mi código. El ancho horizontal total de una tarjeta es: `contenido + 20 + 20 + 0 + 15 + 15 = contenido + 70px`.
4. **Efecto sobre el contenedor:** como `<main>` no tiene padding ni borde, el margen superior de la primera tarjeta puede "salirse" y empujar a `<main>` entero hacia abajo, dejando una franja sin el color amarillo entre el header y el main. Se puede verificar en DevTools resaltando `<main>`.

### Conclusión

El padding protege el contenido, el margin organiza las cajas entre sí, y `border-box` hace que los tamaños que escribo sean los que realmente se ven. Entender estas tres cosas me permite predecir el espacio que ocupa cada elemento en lugar de ajustar a prueba y error.


# Hallazgos: Centralización de Identidad Visual y Espaciado

### 1. Variables declaradas en `:root`

**Colores**

| Variable | Valor | Uso |
|---|---|---|
| `--color-primario` | `#d4a62a` | Borde dorado de las tarjetas (`article`) |
| `--color-secundario` | `#2e7d32` | Enlaces del `aside` y botón `.btn-comprar` |
| `--color-acento` | `#c62828` | Enlaces del `footer` y botón `.btn-destacado` |
| `--color-texto` | `#333333` | Color de texto base del `body` |
| `--color-texto-claro` | `#ffffff` | Enlaces del menú sobre el banner |
| `--color-fondo-header` | `#e3f2fd` | Fondo de respaldo del `header` |
| `--color-fondo-main` | `#fff8e1` | Fondo del `main` |
| `--color-fondo-aside` | `#e8f5e9` | Fondo del `aside` |
| `--color-fondo-footer` | `#ffebee` | Fondo del `footer` |

**Espaciados**

| Variable | Valor | Uso |
|---|---|---|
| `--espaciado-pequeno` | `8px` | Padding vertical del `header` |
| `--espaciado-medio` | `16px` | Margen externo de las tarjetas |
| `--espaciado-grande` | `24px` | Padding de las tarjetas y separación entre opciones del menú |
| `--espaciado-menu` | `100px` | Margen superior que baja el menú dentro del banner |

**Tipografía:** `--fuente-principal` (`'Poppins', sans-serif`), cargada desde Google Fonts en el `<head>`.

### 2. Ventaja de reutilizar medidas de margen y relleno

Antes, cada selector tenía su propio número (30px, 20px, 15px, 10px...). Eran valores sueltos que no seguían ninguna lógica y que había que recordar o buscar uno por uno. Con una escala de tokens (8, 16 y 24px) todo el diseño usa las mismas proporciones, así que las tarjetas y secciones tienen el mismo "aire" y se ven ordenadas y consistentes. Además, si queremos que la página sea más espaciosa o más compacta, cambiamos un solo valor en `:root` y todo se ajusta, en lugar de editar muchos selectores. También se escribe menos código y se reducen los errores de digitación.

### 3. Cómo la centralización previene colisiones visuales

Cuando la hoja de estilos crece, es fácil que aparezcan versiones ligeramente distintas de un mismo color (por ejemplo, dos verdes parecidos en el `aside` y en un botón) o espaciados que no coinciden entre secciones. Al declarar cada valor una sola vez en `:root`, todos los selectores leen la misma fuente de verdad, por lo que no puede haber dos tonos o medidas "casi iguales" por descuido. Si un color o espacio cambia, se modifica en un único lugar y el cambio se refleja de forma uniforme en toda la página, sin dejar elementos con valores viejos. Esto facilita el mantenimiento y evita que el diseño se desordene a medida que se agregan nuevos estilos.


# Hallazgos: Pseudoclases y Pseudoelementos

En esta subactividad le di interactividad y decoración visual al Catálogo de Productos usando solo CSS, sin modificar el archivo HTML. Trabajé en la rama `feature/interactividad-css` para no afectar la versión estable del proyecto.

### 1. Diferencia funcional entre pseudoclase y pseudoelemento

**Pseudoclase (reacción a eventos o estados):**
Una pseudoclase selecciona un elemento que ya existe en el HTML, pero solo mientras se encuentra en un estado determinado. El navegador escucha las acciones del usuario y activa o desactiva el estilo automáticamente. En el proyecto usé tres:
- `:hover`: se activa cuando el cursor pasa por encima. En el `<aside>`, el enlace cambia su fondo a verde y su texto a blanco con una transición suave de 0.3 s. En los botones "Comprar", el fondo cambia al color primario.
- `:active`: se activa mientras el usuario mantiene presionado el clic. En los botones aplicé `transform: translateY(3px)` y reduje la sombra para simular que el botón se hunde.
- `:focus`: se activa cuando el elemento recibe el foco con el teclado (tecla Tab). En los enlaces del `<aside>` muestra un contorno con `outline: 3px solid var(--color-secundario)`.

**Pseudoelemento (inyección de contenido virtual):**
Un pseudoelemento no depende de un evento. Crea una parte virtual dentro del elemento, antes (`::before`) o después (`::after`) de su contenido, y se muestra con la propiedad `content`. Ese contenido existe en el DOM virtual del navegador, pero no en el archivo HTML. En el proyecto usé:
- `aside a::before` con `content: "• "` para poner una viñeta dorada antes de cada categoría.
- `article::after` con `content: "¡Oferta!"` para crear una insignia roja en la esquina de cada tarjeta, y `article:nth-child(2)::after` con `content: "Nuevo"` para que la segunda tarjeta tenga una insignia verde distinta.

**En resumen:** la pseudoclase cambia **cómo se ve** un elemento existente según su estado, y el pseudoelemento **agrega** una pieza visual que no está en el HTML.

### 2. Importancia técnica de `:focus` para la accesibilidad web

No todos los usuarios navegan con mouse. Personas con discapacidad motriz, personas con baja visión que usan lectores de pantalla y usuarios que simplemente prefieren el teclado se mueven por la página con la tecla Tab, que va saltando de un enlace o botón al siguiente. Para ellos, el único indicador de "en qué parte de la página estoy" es el contorno que muestra `:focus`.

Si ese contorno se elimina o es muy tenue, el usuario pierde la ubicación y no sabe qué enlace activará al presionar Enter. Por eso las pautas de accesibilidad web (WCAG) exigen que el foco del teclado sea visible. En mi proyecto personalicé el contorno con la variable `--color-secundario`, y agregué `outline-offset: 2px` para separarlo del enlace y que se vea con claridad. Así cada categoría del menú lateral se identifica sin ambigüedad al navegar con Tab.

### 3. Por qué es buena práctica decorar con `::before` y `::after`

- **HTML limpio y semántico:** el HTML debe contener solo contenido con significado (títulos, párrafos, enlaces). Si agregara etiquetas como `<span class="insignia"></span>` solo para decorar, mezclaría estructura con presentación.
- **Mantenimiento más fácil:** si quiero cambiar el texto de una insignia, su color o la viñeta del menú, lo hago en un solo lugar del CSS, sin editar cada tarjeta o cada enlace del HTML.
- **Reutilización:** una sola regla como `aside a::before` decora todas las categorías, incluso las que agregue en el futuro.
- **Mejor accesibilidad:** los elementos decorativos no se convierten en nodos vacíos que un lector de pantalla pueda leer sin aportar información.
- **Separación de responsabilidades:** el HTML define la estructura y el CSS define la apariencia, que es el principio que seguimos en todo el proyecto.

### 4. Auditoría con DevTools

Con las herramientas de desarrollador del navegador inspeccioné los enlaces del `<aside>` y los botones de las tarjetas. En el panel *Styles* abrí la opción **:hov** y forcé los estados `:hover`, `:active` y `:focus`, y comprobé que los estilos cambiaban como esperaba. También verifiqué que los bloques `::before` y `::after` aparecen en el árbol del DOM del navegador aunque no existen en el archivo HTML, lo que confirma que son contenido virtual inyectado desde CSS.


# Hallazgos: Arquitectura BEM y Modularidad

### 1. ¿Qué significa BEM y cómo se escribe visualmente?

BEM es la sigla de **Block, Element, Modifier** (Bloque, Elemento, Modificador). Es una metodología para nombrar las clases de CSS de forma ordenada, de manera que con solo leer el nombre de una clase se entienda a qué componente pertenece y qué papel cumple dentro de él.

Visualmente se escribe con la estructura `bloque__elemento--modificador`. El **bloque** es un componente que puede existir por sí solo, como `card`, `btn` o `sidebar`. El **elemento** es una parte interna de ese bloque y se separa con doble guion bajo (`__`), por ejemplo `card__title` o `card__price`. El **modificador** es una variante visual del bloque o del elemento y se separa con doble guion medio (`--`), por ejemplo `card--destacada` o `btn--secundario`.

En el HTML el modificador siempre acompaña a la clase base, porque la base define el estilo general y el modificador solo cambia lo que es distinto:

`<a href="#" class="btn btn--secundario">Comprar</a>`

### 2. ¿Por qué dividir el CSS en varios archivos facilita el trabajo colaborativo?

En este proyecto el CSS dejó de ser un solo archivo grande y se organizó en tres carpetas: `base/` (reset y estilos del body), `layout/` (header, contenedor, main y footer) y `components/` (tarjeta, botones y menú lateral). El archivo `estilos.css` quedó únicamente con los `@import` y las variables de `:root`, que funciona como un índice que conecta todos los módulos.

Esta división facilita el trabajo en equipo porque cada integrante puede encargarse de un componente distinto sin modificar el mismo archivo que sus compañeros. Al usar Git, esto reduce los conflictos al unir ramas, ya que los cambios quedan en archivos separados. También ayuda a encontrar errores con más rapidez: si algo falla en los botones, solo se revisa `botones.css` y no cientos de líneas mezcladas. Además, cada componente queda independiente, por lo que se puede reutilizar en otro proyecto copiando su archivo, y el código resulta más fácil de leer y de mantener.

### 3. ¿Cómo evita BEM la guerra de especificidad (cascada) al mantener un peso plano?

La especificidad es el peso que el navegador le asigna a cada selector para decidir qué regla se aplica cuando dos estilos entran en conflicto. Con selectores anidados como `.producto h2` o `aside a:hover`, el peso aumenta, y para sobrescribir esos estilos después hay que escribir selectores aún más pesados o recurrir a `!important`. Así se genera la "guerra de especificidad", donde cada cambio obliga a escribir una regla más fuerte que la anterior y el código se vuelve difícil de controlar.

BEM resuelve este problema porque cada elemento tiene su propia clase única y se estiliza solo con ella (por ejemplo `.card__title`). Todas las reglas tienen el mismo peso, una sola clase equivale a 10, sin importar en qué parte del HTML se encuentren. Como el peso es plano, el comportamiento es predecible: si dos reglas tienen el mismo peso, gana la que está más abajo en el código. Para crear una variante no hace falta escribir un selector más fuerte, basta con agregar un modificador como `.btn--secundario`. Además, los nombres son únicos (`card__title` nunca se confunde con `sidebar__title`), así que los estilos de un componente no afectan a otro por accidente.

Esto se comprobó en DevTools, en el panel de estilos, donde los selectores como `.card__title` muestran una especificidad de (0,1,0), es decir, peso 10.

# Hallazgos: Arquitectura Total con Flexbox

### 1. La importancia de `min-height: 100vh` y `flex-direction: column` en el contenedor global

Al comenzar la maqueta, el pie de página quedaba pegado justo debajo del último elemento del contenido. Esto funcionaba bien cuando había muchos productos, pero si la página tenía poco contenido, el footer subía y debajo quedaba un espacio vacío que le restaba profesionalismo al diseño.

La solución fue convertir el contenedor global `.app-layout` en un contenedor flex con dirección de columna. De esta manera, el header, el contenedor central y el footer dejan de comportarse como bloques sueltos y pasan a ser hijos de una misma columna que se puede controlar. Al agregarle `min-height: 100vh`, esa columna siempre mide como mínimo el alto completo de la pantalla. Luego, aplicando `flex: 1` a `.main-wrapper`, el contenedor central se encarga de absorber todo el espacio sobrante, y eso empuja el footer hasta el borde inferior de forma natural. Elegí `min-height` y no `height` porque, si el contenido crece más que la pantalla, la página simplemente se estira; con una altura fija, el contenido se desbordaría y se saldría del diseño.

### 2. Cómo la propiedad `gap` reemplazó los márgenes laterales en los menús

Antes de usar Flexbox, la separación entre los enlaces de los menús dependía de márgenes laterales en cada elemento `li`. Esa técnica tiene varios inconvenientes: el primer y el último elemento terminan con un margen sobrante en los extremos, lo que desalinea el menú, y si se quería cambiar la distancia entre enlaces había que modificar el valor en varios lugares del CSS.

Con la propiedad `gap` aplicada directamente al `ul`, el espacio se genera únicamente entre un elemento y el siguiente, sin sobrantes en los bordes. Además, al usar `var(--espaciado-medio)` como valor, la distancia queda conectada con las Custom Properties, así que el header, el menú lateral y el footer comparten el mismo criterio de espaciado y todo cambia desde un solo punto. Como consecuencia, los `li` quedaron con `margin: 0` y el código se volvió más corto, limpio y fácil de mantener.

### 3. La unión de BEM, Custom Properties y Flexbox en una tarjeta resistente a distintas longitudes de texto

La tarjeta de producto fue donde mejor se notó cómo las tres herramientas se complementan entre sí.

BEM me permitió nombrar cada parte de la tarjeta con clases claras y específicas, como `.card__description`, `.card__price-wrapper` y `.card__price-old`. Gracias a esto puedo darle estilo a un elemento concreto sin depender de su posición dentro del HTML. Antes usaba selectores como `p:first-of-type` y `p:last-of-type`, que funcionaban solo mientras la estructura no cambiara; en cuanto agregaba un elemento nuevo, los estilos se aplicaban al párrafo equivocado.

Las Custom Properties centralizan los colores y los espaciados que se repiten en toda la tarjeta. Si decido cambiar un color o una distancia, modifico la variable una sola vez y todas las tarjetas se actualizan al mismo tiempo, lo que garantiza coherencia visual.

Flexbox es lo que le da a la tarjeta su capacidad de adaptarse al contenido. Al aplicar `display: flex`, `flex-direction: column` y `height: 100%`, todas las tarjetas de una misma fila miden exactamente lo mismo, aunque unas tengan más texto que otras. Al darle `flex-grow: 1` a `.card__description`, ese bloque actúa como un resorte invisible: ocupa todo el espacio libre y empuja el precio y el botón de compra hacia el borde inferior, así que quedan alineados en todas las tarjetas sin importar si la descripción es corta o larga. Por último, un pequeño contenedor flex en `.card__price-wrapper`, con `justify-content: space-between` y `align-items: baseline`, coloca el precio de oferta junto al precio original tachado y los alinea sobre la misma línea base, aunque tengan tamaños de letra diferentes.

El resultado es una tarjeta simétrica y resistente: puede recibir textos de cualquier longitud y mantiene siempre la misma estructura, con el botón abajo y los precios bien alineados.


# Hallazgos: Grid CSS Avanzado

### 1. ¿Por qué `grid-template-areas` hace el código más legible?

Con `grid-template-areas` el layout se dibuja directamente en el CSS. Mirando el código ya se ve la forma de la página, sin tener que adivinar posiciones:

    grid-template-areas:
        "header header"
        "sidebar contenido"
        "footer footer";

Cada línea es una fila y cada palabra es una zona. Se lee casi como un plano: arriba el header ocupando todo el ancho, en el medio el menú lateral y el contenido, y abajo el footer. Después, cada componente solo necesita decir a qué zona pertenece (`grid-area: header;`). Si en el futuro quiero mover el sidebar a la derecha, solo cambio el orden de las palabras en un lugar, sin tocar el HTML ni los demás archivos. Con Flexbox o con floats habría que usar anchos, márgenes y el orden del HTML para lograr lo mismo, y el resultado no se entiende a simple vista.

### 2. ¿Qué pasa matemáticamente con `auto-fit` y `minmax()`?

La regla es:

    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));

El navegador hace este cálculo cada vez que cambia el ancho de la pantalla:

1. Toma el ancho disponible del contenedor (descontando los `gap`).
2. Calcula cuántas columnas de mínimo 280px caben (`minmax(280px, ...)`).
3. Crea esa cantidad de columnas.
4. Reparte el espacio sobrante en partes iguales entre ellas (`1fr`), así las tarjetas se estiran y no queda un hueco a la derecha.

Ejemplo: con 900px de ancho caben 3 columnas de 280px (840px) y los 60px sobrantes se reparten, así que cada columna queda un poco más ancha. Si la ventana baja a 700px, caben 2 columnas; si baja a 500px, solo 1. Todo esto pasa sin escribir ni una media query.

La diferencia con `auto-fill`: `auto-fill` conserva las columnas vacías que sobran, mientras que `auto-fit` las colapsa y deja que las columnas con contenido ocupen todo el

# Hallazgos: Mobile First y Media Queries

### 1. ¿Por qué la etiqueta viewport es la llave maestra del diseño responsivo?

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Sin esta etiqueta, los navegadores móviles fingen tener un "monitor virtual" de unos 980px de ancho y luego reducen toda la página para que quepa en la pantalla real. Como el navegador cree que la pantalla mide 980px, mis media queries nunca se activan: un celular de 390px nunca vería la regla `max-width: 700px` ni se saltaría `min-width: 768px`.

Con `width=device-width` el navegador usa el ancho real del dispositivo, y con `initial-scale=1.0` no hace zoom out al cargar. Solo así las media queries evalúan el tamaño verdadero y el diseño responsivo empieza a funcionar. Todo lo demás depende de esta línea.

### 2. Rendimiento: `min-width` (Mobile First) vs `max-width` (Desktop First)

- **Mobile First (`min-width`):** los estilos base son los del celular (una columna, elementos apilados) y las reglas para pantallas grandes se agregan encima. El celular aplica solo los estilos base y casi no tiene que sobrescribir nada.
- **Desktop First (`max-width`):** los estilos base son los de escritorio, y para el celular hay que deshacer lo anterior (quitar columnas, anchos fijos, `min-height: 100vh`). Esto significa más declaraciones sobrescritas, más trabajo de recálculo de estilos para el CPU del celular y CSS más largo y difícil de mantener. Me pasó con el `aside`: el `width: 220px` y el `max-width: 700px` viejos chocaban con el nuevo `min-width: 768px` y dañaban el rango de 600 a 800px.

**Sobre la red:** en una sola hoja de estilos, el navegador descarga todo el archivo sin importar qué media queries se cumplan, así que la diferencia de red es mínima. La ventaja real de Mobile First es en CPU y mantenimiento. Si el CSS se separa en archivos con `<link media="(min-width: 768px)">`, el navegador puede descargar los de pantallas grandes con menor prioridad, lo que sí ayuda a la red del celular.

### 3. ¿Cómo reorganizaron las Grid Areas el diseño sin mover etiquetas del HTML?

Cada bloque del HTML (`header`, `aside`, `main`, `footer`) tiene asignado un nombre con `grid-area`:

```css
header { grid-area: header; }
aside  { grid-area: sidebar; }
main   { grid-area: contenido; }
footer { grid-area: footer; }
```

El contenedor `.app-layout` define dónde va cada nombre con `grid-template-areas`. En móvil, una sola columna:

```css
grid-template-areas:
    "header"
    "sidebar"
    "contenido"
    "footer";
```

Desde 768px, la media query redibuja el mapa en dos columnas:

```css
grid-template-areas:
    "header header"
    "sidebar contenido"
    "footer footer";
```

El HTML nunca cambia de orden: lo que cambia es el mapa visual en el CSS. Así separo la **estructura** (HTML) de la **presentación** (CSS), y puedo reorganizar zonas completas de la página solo reescribiendo un texto en el archivo de estilos.