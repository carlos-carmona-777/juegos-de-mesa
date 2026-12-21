# Juegos de Mesa

App web (PWA) con el resumen de reglas de **Scopa**, **Solitario Pirámide**, **Crisps!**,
**Tien Len**, **Golf**, **Hearts**, **Hearts a 2 jugadores**, y cuatro juegos originales de
David Parlett: **Duck Soup**, **Bugami**, **Bravado** y **Dracula**, más **Mate**, un juego
alemán de 1915 de información perfecta, la **Brisca** española y el **500**, la variante
siciliana de la Marianna.
Se instala en la pantalla de inicio del iPhone y funciona **sin conexión**.

**En línea: https://carlos-carmona-777.github.io/juegos-de-mesa/**

## Qué hay aquí

```
index.html              toda la app: contenido, estilos y lógica en un solo fichero
manifest.webmanifest    nombre, iconos y modo pantalla completa
sw.js                   service worker: guarda todo en caché para el modo offline
fonts/                  Figtree autoalojada (nada de CDN); se declara al principio del <style>
icons/                  iconos PNG, incluido el apple-touch-icon de 180 px
.claude/launch.json     config para levantar el servidor local de pruebas
```

No hay dependencias, ni build, ni node_modules. Son ficheros estáticos.

## Probarlo en el Mac

```bash
cd "/Users/carloscarmona/1_APPS/REGLAS JUEGOS" && python3 -m http.server 8777
```

Y abre <http://localhost:8777>.

> El service worker **no se registra con `file://`**. Para probar el modo offline hace
> falta servirlo por HTTP, aunque sea en local.

## Instalarlo en el iPhone

Ya está publicado en GitHub Pages, así que solo queda:

1. Abre <https://carlos-carmona-777.github.io/juegos-de-mesa/> en **Safari**
   (tiene que ser Safari; Chrome en iOS no instala PWAs).
2. Botón **Compartir** → **Añadir a pantalla de inicio**.
3. Ábrela una vez con datos o wifi para que se descargue entera.
4. A partir de ahí funciona en avión, en el metro y sin cobertura.

## Publicar cambios

```bash
cd "/Users/carloscarmona/1_APPS/REGLAS JUEGOS" && git add -A && git commit -m "..." && git push
```

GitHub Pages reconstruye solo, en un minuto más o menos.

Y ya está: **los cambios de `index.html` llegan solos** a los móviles que tengan la
app instalada. El service worker pide la página a la red cada vez que se abre la
app y solo tira de la copia guardada si no hay cobertura (o si la red tarda más de
3 segundos), así que basta con abrirla una vez con datos para tener la última
versión. Ya no hay que tocar nada a mano para eso.

**Solo hay que subir `const CACHE` en `sw.js`** si cambias **fuentes, iconos o el
manifest**, porque esos sí se sirven siempre desde caché. Cambiar el número obliga
a volver a descargar la lista entera de `ASSETS`.

> Al abrir la app sin cobertura se sirve lo último que se descargó, no la versión
> del día de la instalación: cada vez que se abre con red, la copia guardada se
> actualiza.

## Volver a la versión anterior

El aspecto actual se pasa por páginas. Hay dos aspectos anteriores etiquetados, con las reglas de
entonces (las correcciones posteriores se pierden):

| Etiqueta | Cómo es |
|---|---|
| `sobria` | Cartas simples (número + palo), sin guirnalda, títulos planos |
| `festiva` | Cartas realistas con índices en las dos esquinas, guirnalda, toldo en el RESUMEN |

Para volver a la sobria:

```bash
cd "/Users/carloscarmona/1_APPS/REGLAS JUEGOS" && git checkout sobria -- index.html fonts
```

Y para recuperar la festiva:

```bash
cd "/Users/carloscarmona/1_APPS/REGLAS JUEGOS" && git checkout festiva -- index.html fonts
```

Cada una usa sus propias letras: después hay que poner en `ASSETS` de `sw.js` los
ficheros que queden en `fonts/`, subir `CACHE`, y hacer commit y push.

## Cómo se ve y se navega

- **Portada**: un cartel de color por juego (`--tc` en el CSS), «¿Cuántos sois?» filtra por
  número de jugadores (lee el texto de `.meta`) y el buscador también busca dentro de las reglas.
- **Juego**: el `.resumen` y cada `<section id>` son páginas que se pasan con el dedo, con las
  pestañas de `.snav`, con «Siguiente» o con las flechas del teclado. Las monta el script al
  arrancar: en el HTML la ficha sigue escrita de corrido. Debe haber un enlace en `.snav` por
  cada `<section id>`, en el mismo orden.

## Fondo y tema

El botón de la paleta, arriba a la derecha, abre el panel de aspecto: **seis fondos**
(Tapete, Madera, Burdeos, Marino, Papel y Blanco) y el **tema** (Automático, Claro u Oscuro).
Blanco es blanco puro; en tema oscuro pasa a negro neutro. Para tenerlo
siempre blanco, elige también Claro. La elección
se guarda en el propio móvil, en `localStorage` (`juegos-bg` y `juegos-theme`), y un
script diminuto en el `<head>` la aplica antes de pintar para que no parpadee el verde.

Cada fondo es una paleta en el `<style>`: redefine solo los neutros (`--bg`, `--surface`,
`--ink`, `--line`…), en claro y en oscuro, y el color de la cabecera (`--felt`). Los colores de acento de
cada juego son los mismos en todos los fondos. Para añadir otro fondo:

1. Copia los tres bloques de uno existente (claro, oscuro del sistema y oscuro forzado) y
   cámbiale el nombre y los colores. El selector `.bgv[data-bg="…"]` de cada bloque es el
   que pinta su muestra en el panel.
2. Dale su color a la cabecera de la portada: `:root[data-bg="…"], .bgv[data-bg="…"]{--felt:…}`, junto a los demás.
3. Añade su botón en el panel `#lookp`.
4. Añade el nombre a `BGS` en el script y a la lista que valida el script del `<head>`.

## Editar el contenido

Las reglas están en `index.html`, un bloque `<div class="wrap gv" id="g-...">` por
juego, cada uno con su panel `.resumen` arriba y las secciones de detalle debajo.
Las cartas se escriben con el componente `<b class="k">` y las jugadas con `<figure class="mesa">`. Para añadir un juego nuevo:

1. Duplica uno de esos bloques y cámbiale el `id` (`g-loquesea`).
2. Añade un `<li>` en la lista `#list` con `data-go="loquesea"` y sus `data-k`
   (palabras clave para el buscador). Necesita su `.art` con dos cartas, que también salen en la
   cabecera del juego, y su `.meta` con el número de jugadores, que usa «¿Cuántos sois?».
3. Añade `"loquesea"` al array `GAMES` y su nombre a `TITLES`, en el `<script>`.
4. Define un color de acento en `:root` y en los dos bloques de tema oscuro, y el color de
   su cartel (`--tc`) junto a los demás.

### Cómo se escriben las cartas

Cada carta es un `<b class="k" data-c="...">` vacío; el script del final del
fichero le dibuja la cara. El código son rango + palo:

```
data-c="Kh"    rey de corazones        data-c="7o"   siete de oros
data-c="10s"   diez de picas           data-c="Rb"   rey de bastos
data-c="9"     nueve sin palo (Crisps)
```

Palos: `s` picas · `h` corazones · `d` diamantes · `c` tréboles ·
`o` oros · `p` copas · `e` espadas · `b` bastos.
Rangos: `A 2…10 J Q K` y `S` sota, `C` caballo, `R` rey.
Comodín: `data-c="X"`, sin palo (en Dracula hace de vampiro). Boca abajo: `data-c="dorso"`
(inglesa) y `data-c="dorsoe"` (española).

Los palos latinos salen con la baraja española (1, 10, 11 y 12, y los cortes del marco que
distinguen cada palo) y los otros con la inglesa. Los dibujos son propios, en SVG, dentro del
script y del sprite del principio. Sin palo (Crisps!) se alternan los cuatro.

Modificadores: `class="k gana"` la rodea en dorado y `class="k off"` la oscurece.

### Cómo se escribe una jugada

```html
<figure class="mesa">
  <figcaption>Ana abre con el 2 de picas</figcaption>
  <div class="sit c2">   <!-- c1 a c4: columnas -->
    <div class="as win"><b class="who">Ana</b><span class="seq"><b class="k" data-c="2s"></b></span><small>palo de salida</small></div>
    <div class="as"><b class="who">Bru</b><span class="seq"><b class="k" data-c="Qh"></b></span><small>sin picas</small></div>
  </div>
  <p class="fin">Gana Ana</p>
</figure>
```

`as win` marca a quien gana. En vez de `sit`: `fil` pone una jugada por renglón, `due` compara
dos («¿se puede responder?») y `lin` es una fila suelta de cartas; `mesa abanico`, una mano entera
(con cuatro cartas o más, `style="--n:14"` en `.seq` dice cuántas hay).

## Sobre las reglas

Son resúmenes de consulta rápida, no reglamentos oficiales. Donde hay variantes
conocidas (pasadas del Pirámide, cortes del Tien Len, versiones de Crisps!) aparece
señalado en la propia app.

Crisps! es un juego reciente con *living rulebook*: conviene confirmar la versión
antes de jugar con gente de fuera.

**Hearts a 2 jugadores** sigue el vídeo *How to Play 2 Player Hearts* de *Riffle Shuffle &
Roll* (<https://www.youtube.com/watch?v=UWXXi-KIYnQ>), con el desempate y la excepción de
quedarse solo con corazones de gamerules.com: baraja recortada a 28 cartas quitando 3, 5, 7,
9, J y K, **sin triunfo** (gana la más alta del palo de salida), dos cartas muertas que nadie ve, 13 bazas y 20 puntos por
mano (7 corazones + 13 de la dama de picas). No es el Hearts de cuatro con dos personas:
si alguien propone la otra versión que circula —baraja entera, 13 cartas cada uno y un mazo
de 26 del que se roba tras cada baza— hay que pactar cuál se juega antes de repartir.

Los cuatro juegos de **David Parlett** (Duck Soup, Bugami, Bravado y Dracula) están
resumidos de sus reglamentos originales en <https://www.parlettgames.uk/oricards/>. Donde
el reglamento deja algo abierto y la ficha lo concreta, lo dice: por ejemplo, que en Dracula
los multiplicadores no se acumulan, que se deduce de sus propios ejemplos, o que en el sexto
reparto se barajan las cartas jugadas, porque con pocos vampiros usados el mazo no llega.

La **Brisca** sigue el reglamento de Heraclio Fournier
(<https://www.nhfournier.es/como-jugar/brisca/>): Pagat todavía no tiene reglas propias
de la brisca y remite a esa página. Las variantes de su última sección son de la
Wikipedia en español. El **500** sale de la página de Marianna de Pagat
(<https://www.pagat.com/marriage/marianna.html>), donde aparece como *Cinquecento*.

**Mate** está resumido de las reglas de pagat.com
(<https://www.pagat.com/misc/mate.html>), incluida la regla de apartar una carta
(*foreplace*) y sus variantes.

El **Golf** de la ficha es el de rejilla de 6 cartas; no confundir con el solitario
del mismo nombre. Las variantes de 4 y de 9 cartas están en su última sección.
