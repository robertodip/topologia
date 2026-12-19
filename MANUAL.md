# Topología — Manual

Arq. Roberto Dip

Cómo usar Topología: elegir un cuerpo, deformarlo, cortarlo o perforarlo, leer el panel y
llevar el modelo a otros programas, sobre todo a SketchUp.
En línea: https://robertodip.github.io/topologia/manual.html

## Primeros pasos

La idea: los cuerpos son de goma. Estirarlos, torcerlos o doblarlos cambia su forma pero no su
**topología**; cortarlos o perforarlos, sí. La aplicación deja hacer las dos cosas y muestra en
números qué cambia y qué no.

1. A la izquierda, elegí la pestaña **Superficies** o **Volúmenes** y un cuerpo de la lista.
2. Activá alguna de las **Fuerzas aplicadas** (por ejemplo, Torsión) y mové sus controles.
3. Mirá el **panel de la derecha**: el área y el volumen cambian; χ y el género, no.
4. Si querés empezar por algo armado, tocá uno de los [ejemplos](#ejemplos).

**Mover la vista:** arrastrá para girar, usá la rueda para acercar y el botón derecho para
desplazar. En el celular, un dedo gira y dos acercan o desplazan. **Centrar vista** vuelve a
encuadrar el cuerpo.

**Volver atrás:** **Deshacer** (Ctrl+Z) y **Rehacer** (Ctrl+Y). **Reiniciar** quita las
operaciones, las fuerzas y los tirones y deja el cuerpo original; también se puede deshacer.

## Cuerpos

### Superficies

Son hojas sin espesor: no encierran volumen.

| Superficie | Qué tiene de particular |
|---|---|
| **Polígonos regulares** | De 3 a 12 lados: se eligen con el control **Lados**. Para la topología son todos lo mismo: un disco, con un solo borde. |
| **Rectángulo** y **Círculo** | También son discos. El rectángulo es el más cómodo para plegar. |
| **Corona** | Un círculo con un agujero: tiene dos bordes. Equivale a un cilindro abierto, sin tapas. |
| **Cinta de Möbius** | Una sola cara y un solo borde. No es orientable: si la pintás sin levantar el pincel, terminás pintando «los dos lados». Es la única superficie que se puede [cortar por el medio](#cortar-por-el-medio-la-cinta-de-mobius). |
| **Botella de Klein** | No tiene ningún borde y tampoco es orientable: es cerrada, pero no separa un adentro de un afuera. |

**La botella de Klein** es un tubo que se dobla, atraviesa su propia pared y se une con el fondo
desde adentro. En el espacio de tres dimensiones no hay forma de construirla sin que se cruce,
así que el [aviso de autointersección](#aviso-de-autointerseccion) aparece siempre. El cruce es
del dibujo, no de la superficie: un punto que la recorre pasa de largo por ahí. Para ver cómo
sigue el tubo por adentro, activá **Solo alambres** en la sección Vista.

### Volúmenes

**Cubo**, **prismas** de base cuadrada, triangular y hexagonal, **cilindro**, **esfera** y
**toroide**. Todos, menos el toroide, son equivalentes a una esfera: ninguno tiene
perforaciones. El toroide tiene una, y ninguna deformación continua la puede cerrar.

## Fuerzas: deformaciones continuas

Cada fuerza tiene una casilla para activarla y sus controles. Se aplican **de arriba hacia
abajo** y el orden importa: torcer y después doblar no da lo mismo que doblar y después torcer.
Con las flechas **↑** y **↓** las cambiás de lugar.

| Fuerza | Qué hace | Controles principales |
|---|---|---|
| **Torsión** | Gira cada sección alrededor del eje, más cuanto más lejos de la parte que queda quieta. | Ángulo (hasta dos vueltas para cada lado), qué parte queda quieta, reparto |
| **Flexión** | Curva el cuerpo en un arco. | Ángulo, hacia dónde |
| **Plegar** | Dobla a lo largo de una línea, como un papel. Con más de un pliegue hace un acordeón. | Ángulo, cantidad de pliegues, línea y radio del pliegue, hacia dónde |
| **Ahusado** | Angosta o ensancha los extremos. | Escala arriba y abajo, reparto |
| **Estirar / comprimir** | Alarga o aplasta. | Factor; «conservar volumen» lo afina al estirarlo |
| **Esferizar** | Lleva el cuerpo hacia una esfera del mismo volumen. Solo para volúmenes. | Cantidad |
| **Ondulación** | Ensancha y angosta en ondas; a una hoja plana la ondula como una chapa. | Amplitud, ondas, fase |
| **Abollar** | Golpes y bultos irregulares. | Amplitud, tamaño de los bultos, semilla (otra semilla da otros bultos) |

Casi todas tienen además un **Eje**: la dirección en la que trabajan. La **x** es roja, la **y**
verde (profundidad) y la **z** azul (hacia arriba); para verlos, activá **Ejes** en Vista.

### La barra t y Animar

La barra **t** recorre la deformación: en 0 está el cuerpo original y en 1 el deformado. Cada
valor intermedio es un paso de la misma deformación, sin cortes. **Animar** la recorre ida y
vuelta. Con la cinta de Möbius sin fuerzas ni cortes, la barra muestra cómo se arma a partir de
un rectángulo.

### Tirones con el mouse

Tocá **Tirar** y arrastrá un punto del cuerpo: esa zona se estira hacia donde vas. También
funciona con **Mayús + arrastrar**, sin tocar el botón. El **Radio del tirón** dice cuánto
material acompaña al punto. Al cambiar de cuerpo, los tirones se borran.

## Operaciones NO topológicas

Estas sí pueden cambiar la topología, porque rompen o separan la superficie. Se aplican al
cuerpo **antes** que las fuerzas, en el orden de la lista. Cada una se puede apagar con su
casilla, cambiar de lugar o quitar con **✕**.

| Operación | Para qué cuerpos | Qué hace |
|---|---|---|
| **Perforar** | Volúmenes | Abre un túnel. Si sale del otro lado, el género sube 1. Si la profundidad es menor que 100 % puede quedar un pozo ciego, que no cambia la topología. |
| **Cortar** | Volúmenes | «Todo el plano» separa el cuerpo en partes. «Medio plano» es una rajadura hasta el eje: en un toroide, corta el anillo una sola vez y queda una pieza sin perforación. |
| **Cortar por el medio** | Cinta de Möbius | La corta a lo largo de su línea central. |

Después de perforar o cortar un volumen hay que rehacer la malla: puede tardar un momento y
aparece «Calculando…». En las demás superficies esta sección no se muestra.

### Cortar por el medio la cinta de Möbius

Es un experimento clásico, y sale igual con papel y tijera. Antes de hacerlo, pensá qué va a
quedar.

1. En la pestaña **Superficies**, elegí **Cinta de Möbius**.
2. En **Operaciones NO topológicas**, tocá **+ Cortar por el medio**.
3. Con **Separación** abrís el corte para verlo mejor.

No quedan dos cintas: queda **una sola**, el doble de larga y la mitad de ancha. Seguí una de
las mitades con la vista: al dar la primera vuelta aparece del otro lado del corte, y recién
después de la segunda vuelve al comienzo.

| | Cinta de Möbius | Cortada por el medio |
|---|---|---|
| Piezas | 1 | 1 |
| Curvas de borde | 1 | 2 |
| Orientable | no | sí |
| χ | 0 | 0 |

La cinta nueva tiene **dos vueltas completas** y dos caras. El panel dice que equivale a una
corona (un cilindro abierto): recorriéndola por dentro no hay diferencia. Las dos vueltas
dependen de cómo está puesta en el espacio, y no se pueden deshacer sin volver a cortarla.

Se corta una sola vez: lo que queda ya no es una cinta de Möbius. Para ver el corte abrirse de
a poco, usá el ejemplo **Möbius cortada por el medio**.

## El panel de topología y geometría

Está a la derecha de la vista. Se cierra con la **×** y se vuelve a abrir con el botón
**Topología y geometría**.

**No cambian con las fuerzas (topología):**

| Dato | Qué es |
|---|---|
| **V, A y C** | Vértices, aristas y caras (triángulos) de la malla. |
| **χ = V − A + C** | La característica de Euler. Depende de la superficie y no de cuántos triángulos tenga la malla: una esfera da 2 y un toroide, 0. |
| **Género** | La cantidad de perforaciones. Un guion (—) quiere decir que no se aplica: la superficie tiene borde o no es orientable. |
| **Superficie cerrada** | «Sí» cuando no tiene bordes. |
| **Orientable** | «Sí» cuando se pueden distinguir dos caras. |
| **Curvas de borde** | Cuántos bordes separados tiene (solo si no es cerrada). |
| **Equivalente a** | El nombre de la superficie más conocida con esa misma topología. |

χ solo no alcanza para distinguirlas: el toroide, la corona, la cinta de Möbius y la botella de
Klein dan 0. También hay que mirar los bordes y la orientabilidad.

**Cambian (geometría):** el **área** y el **volumen**, con el porcentaje respecto del cuerpo sin
deformar. Las superficies y la botella de Klein no encierran volumen.

Si una operación cambió la topología, el panel lo dice arriba, con los valores de antes y de
después.

### Aviso de autointersección

Cuando la superficie **se cruza a sí misma**, abajo en el panel aparece un aviso. Pasa siempre en
la botella de Klein, y en los demás cuerpos con deformaciones muy grandes: una flexión de una
vuelta entera o un tirón que atraviesa el cuerpo, por ejemplo.

- **La topología no cambia**: es la misma superficie. Pero con goma real no se podría hacer.
- **Para imprimir en 3D** conviene evitarlo: el programa de impresión puede interpretar mal la
  zona del cruce. Bajá el ángulo o la fuerza hasta que el aviso desaparezca.
- Se revisa cuando la figura queda quieta; en las mallas grandes puede demorar un poco.
  Mientras movés un control o corre una animación, no se muestra.
- Dos partes que apenas se **tocan**, sin atravesarse, no cuentan como cruce.

## Ejemplos

Son botones debajo de la lista de cuerpos, distintos en cada pestaña. Cada uno arma la figura y
la muestra en movimiento; después podés cambiarle lo que quieras.

| Ejemplo | Pestaña | Qué mirar |
|---|---|---|
| **Prisma retorcido** | Volúmenes | Media vuelta de torsión: cambia la forma, no χ. |
| **Cubo ≅ esfera** | Volúmenes | El cubo se infla hasta ser una esfera: son equivalentes. |
| **Cuerno** | Volúmenes | Tres fuerzas sumadas: torsión, ahusado y flexión. |
| **Tornillo** | Volúmenes | Dos vueltas de torsión en un prisma triangular estirado. |
| **Toro torcido** | Volúmenes | Se deforma mucho y la perforación sigue ahí. |
| **Esfera abollada** | Volúmenes | Bultos irregulares; sigue siendo una esfera. |
| **Columna salomónica** | Volúmenes | Ondulación y torsión en un prisma hexagonal. |
| **Taza = rosquilla** | Volúmenes | La taza se vuelve un toroide con género 1 en todo el camino. |
| **Abanico** | Superficies | Un cuadrado plegado en acordeón y angostado en la base. |
| **Cinta de Möbius** | Superficies | El armado desde un rectángulo. La topología cambia recién al pegar los extremos. |
| **Möbius cortada por el medio** | Superficies | Primero la cinta entera y después el corte que se abre: sigue siendo una sola pieza. |

## Vista

- **Pintura:** **Red sobre la goma** dibuja una cuadrícula que se estira con el cuerpo (con
  **Divisiones por cara** la hacés más fina). También hay damero, franjas, caras y superficies
  nuevas, y liso.
- **Malla:** muestra los triángulos.
- **Solo alambres:** deja las líneas y saca el relleno; sirve para ver lo que queda adentro.
- **Original:** el cuerpo sin deformar, apenas marcado.
- **Ejes:** x, y, z, con los mismos colores que en SketchUp.

## Llevar el modelo a SketchUp

SketchUp no deja escribir su formato propio (.skp, es cerrado), así que Topología exporta un
**.dae** (Collada): el formato de intercambio que SketchUp importa con las medidas puestas, en
milímetros y con la z hacia arriba.

### Paso 1 — Exportar desde Topología

1. Dejá la figura como la querés llevar (cuerpo, fuerzas, operaciones, tirones).
2. Abrí el menú **Archivo** (arriba a la izquierda). La parte de arriba es **Exportar modelo
   como**.
3. En **Lado mayor** poné cuánto querés que mida, en milímetros, el lado más largo de la
   figura (viene en 80 mm). Debajo se ven las medidas que va a tener.
4. En **Resolución** mirá cuántos triángulos dice que va a tener el archivo. Si pasa de
   100.000, elegí **Media** o **Baja**: SketchUp se pone muy lento con tantos. (Cuándo
   conviene cada una: [Resolución](#resolucion).)
5. Hacé clic en **SketchUp**. Se descarga un archivo con un nombre como
   `topologia-toro-80mm.dae` en la carpeta **Descargas**.

Si usás Topología en el **celular**, el archivo queda en las descargas del celular: pasalo a
la computadora donde está SketchUp (por correo, Google Drive o cable) antes del paso 2.

### Paso 2 — Importar en SketchUp

Hace falta SketchUp **de escritorio** (Pro, Studio o la versión para estudiantes) o SketchUp
Go. El SketchUp gratuito de la web no importa estos archivos: ver
[¿Qué SketchUp sirve?](#que-sketchup-sirve).

1. Abrí SketchUp. Conviene una plantilla en **milímetros** (por ejemplo, «Arquitectura —
   Milímetros») para leer las medidas en mm; el tamaño llega bien con cualquier plantilla.
2. Menú **Archivo → Importar** (File → Import).
3. Abajo a la derecha del cuadro, en el tipo de archivo, elegí **COLLADA (\*.dae)**. Si no, el
   archivo no aparece en la lista.
4. Buscá el archivo en **Descargas** y seleccionalo (un clic, todavía no lo abras).
5. Clic en **Opciones** (Options). Dejá tildadas las dos casillas, que ya vienen así:
   **Validar archivo COLLADA** y **Unir caras coplanarias** (esta junta los triángulos de las
   caras planas, como las de un cubo, en una sola cara). **Aceptar**.
6. Clic en **Abrir** (Windows) o **Importar** (Mac).
7. Si el modelo queda pegado al cursor, hacé clic donde lo quieras ubicar (por ejemplo, en el
   cruce de los ejes). Si no lo ves, usá **Zoom Extents** (Ctrl+Mayús+E en Windows,
   Cmd+Mayús+E en Mac): encuadra todo el modelo.

### Paso 3 — Dejarlo prolijo

- **Se ven las aristas de todos los triángulos:** seleccioná el modelo, clic derecho →
  **Suavizar/alisar aristas** (Soften/Smooth Edges) y mové el control hasta que desaparezcan
  las líneas de las partes curvas.
- **Comprobar la medida:** con la **Cinta métrica** (Tape Measure) medí el lado más largo:
  tiene que dar el «Lado mayor» que elegiste.
- **Los ejes coinciden:** en Topología y en SketchUp la **x** es roja, la **y** verde
  (profundidad) y la **z** azul (hacia arriba). Lo que acá se estira «en z», en SketchUp
  también está en z.
- **Va lento o pesa mucho:** volvé a exportar con resolución **Media** o **Baja**. La forma
  y la topología son las mismas, con menos triángulos.
- **La cinta de Möbius**, **la botella de Klein** y las superficies planas llegan como
  superficies sin espesor (no son sólidos). Es correcto: no encierran volumen.

### ¿Qué SketchUp sirve?

Relevado en octubre de 2026; Trimble cambia los planes seguido.

| Versión | Dónde corre | ¿Importa el .dae? | Costo |
|---|---|---|---|
| SketchUp Free | Web | **No**: solo importa .skp, .jpg y .png | Gratis |
| SketchUp Go | Web y iPad | Sí | Pago |
| SketchUp Pro / Studio | Escritorio | Sí (y también DXF y STL) | Pago |
| SketchUp Studio para estudiantes | Escritorio | Sí (es la Pro) | US$ 55 por año (precio oficial); preguntá si tu facultad tiene licencias |
| SketchUp for Schools | Web | Sí | Gratis, solo para escuelas primarias y secundarias |

**Si solo tenés el SketchUp gratuito de la web**, no puede abrir ningún archivo exportado por
Topología. Para mirar, medir o seguir trabajando el modelo usá alguno de los
[programas gratuitos](#otros-programas-gratuitos).

## Otros programas gratuitos

Todos son gratis. Con estos programas conviene **STL** u **OBJ**; el .dae solo lo abren
algunos.

| Programa | Dónde corre | Qué archivo abrir | Para qué | Descarga |
|---|---|---|---|---|
| **Online 3D Viewer** | En el navegador, sin instalar (también en el celular) | STL, OBJ o .dae | Mirar y girar el modelo; también lo pasa a otros formatos | https://3dviewer.net |
| **Tinkercad** | En el navegador, con cuenta gratuita de Autodesk | STL u OBJ (hasta 25 MB) | Modelar encima con formas simples; preparar para imprimir | https://www.tinkercad.com |
| **Blender** | Windows, Mac y Linux | OBJ o STL | Renders, materiales, animación | https://www.blender.org/download/ |
| **FreeCAD** | Windows, Mac y Linux | STL u OBJ | Dibujo técnico y CAD; llega como malla | https://www.freecad.org/downloads.php |
| **MeshLab** | Windows, Mac y Linux | STL, OBJ o .dae | Revisar la malla, repararla, bajarle triángulos | https://www.meshlab.net |
| **PrusaSlicer** | Windows, Mac y Linux | STL | Impresión 3D | https://www.prusa3d.com/page/prusaslicer_424/ |
| **UltiMaker Cura** | Windows, Mac y Linux | STL | Impresión 3D | https://ultimaker.com/software/ultimaker-cura/ |
| **OrcaSlicer** | Windows, Mac y Linux | STL | Impresión 3D | https://github.com/SoftFever/OrcaSlicer/releases |

Detalles:

- **Tinkercad:** al importar, elegí **milímetros** (con pulgadas sale de otro tamaño). Si el
  archivo pasa de 25 MB, exportá en resolución Media o Baja.
- **Blender:** desde la versión 5 ya no abre .dae; usá OBJ (se pone de pie solo) o STL.
- **Online 3D Viewer:** arrastrá el archivo a la página. Se abre en tu navegador: el archivo no
  se sube a ningún lado.
- **Autodesk Fusion** (gratis para estudiantes y docentes con la licencia educativa): ver
  [más abajo](#autodesk-fusion).

## Exportar: formatos y medidas

Menú **Archivo → Exportar modelo como**. Todos los archivos salen en **milímetros**: el lado más
largo del cuerpo mide lo que indique «Lado mayor», y el cuerpo queda centrado y apoyado en el
piso.

| Formato | Para qué | Cómo entra |
|---|---|---|
| **SketchUp** | SketchUp de escritorio y Go (no la versión web gratuita) | Es un archivo **.dae** (Collada). Ver [Llevar el modelo a SketchUp](#llevar-el-modelo-a-sketchup). |
| **STL** | Impresión 3D (PrusaSlicer, OrcaSlicer, Cura, Bambu Studio); Tinkercad; Autodesk Fusion | Al importar, elegir milímetros. No está disponible en las superficies (tampoco en la cinta de Möbius ni en la botella de Klein): sin espesor no se pueden imprimir. |
| **OBJ** | Blender, Rhino, Cinema 4D, Tinkercad | Viene con Y hacia arriba, como es costumbre en OBJ; Blender lo pone de pie solo. |
| **DXF** | AutoCAD, SketchUp Pro | Cada triángulo es una cara 3D. Llega como malla, no como sólido. |

### Resolución

Se elige en el menú **Archivo → Exportar modelo como**, en **Resolución**, antes de hacer clic
en el formato. Debajo, el menú muestra cuántos triángulos va a tener el archivo.

- **Completa**: la malla tal como se ve en pantalla.
- **Media** y **Baja**: vuelven a armar el cuerpo con menos triángulos y le aplican las mismas
  fuerzas; la forma y la topología son las mismas y el archivo pesa mucho menos. Las curvas se
  ven un poco más facetadas.

**Cuándo elegir cada una:**

| Resolución | Cuándo conviene |
|---|---|
| **Completa** | Renders e imágenes (Blender), impresión 3D (las curvas salen más suaves) y cualquier programa que la abra sin ponerse lento. |
| **Media** | **SketchUp** cuando el menú dice más de 100.000 triángulos. También si el programa se pone lento con la completa, o para mandar el archivo por correo. |
| **Baja** | **Autodesk Fusion** si vas a convertir la malla en sólido; **Tinkercad** si el archivo pasa de 25 MB; computadoras lentas; o si con la media sigue pesado. |

Regla práctica: empezá por **Completa**. Si el menú dice más de 100.000 triángulos o el
programa se pone lento, volvé a exportar en **Media**; si sigue pesado, en **Baja**. Como
referencia, el STL pesa unos 5 MB cada 100.000 triángulos.

### Autodesk Fusion

Es gratis para estudiantes y docentes con la licencia educativa de Autodesk (se renueva cada
año) y también con la licencia de uso personal. Importa **STL** y **OBJ**; el **.dae no** y el
**DXF** solo en 2D (el nuestro es 3D, no sirve). Conviene el **STL**:

- **Insertar → Insertar malla** (Insert → Insert Mesh) y elegir **milímetros** en el diálogo:
  así queda en tamaño real (ni el STL ni el OBJ guardan las unidades).
- El STL viene con z hacia arriba (como en esta aplicación y en SketchUp); el OBJ, con y hacia
  arriba. Si la pieza aparece acostada, se endereza en el mismo diálogo de Insertar malla.
- Llega como malla. Para convertirla en sólido (Malla → Convertir malla) exportar en
  resolución **media o baja**: Fusion no convierte bien mallas de decenas de miles de triángulos.

## Imagen de la vista e impresión

Menú **Archivo → Exportar imagen de la vista**. Solo la ventana de la vista (el plano o el volumen que
está en pantalla, con la red, la malla, el original y los ejes si están prendidos), nunca los
paneles:

- **PNG**: fondo transparente.
- **JPG**: fondo blanco.
- **Imprimir** (también Ctrl+P): imprime solo la vista sobre el blanco del papel, en hoja
  apaisada si la imagen es más ancha que alta.

Siempre con los colores del tema claro (para que las líneas se vean sobre blanco), hasta 3
veces la resolución de la pantalla (lado máximo 4096 px) y recortada al dibujo con un margen.

## Guardar y recuperar figuras

**Guardar** (en la cabecera) guarda la figura que está en pantalla con un nombre: el cuerpo base
con las operaciones, las fuerzas (con sus valores y su orden), los tirones y la posición de la
barra t. Es una foto: no guarda cómo se llegó a ella. Si el nombre ya existe, avisa y la
reemplaza.

**Recuperar** muestra la lista de figuras guardadas (la más nueva arriba) con el cuerpo y las
transformaciones de cada una. «Recuperar» la pone en pantalla; se puede volver atrás con
**Deshacer**. «✕» la borra (pide un segundo clic).

Las figuras quedan guardadas en el navegador de esa computadora: otro navegador u otra
computadora no las ven, y se pierden si se borran los datos de navegación del sitio. Guardar
un modelo para usarlo en otro programa es otra cosa: eso es **Exportar**.
