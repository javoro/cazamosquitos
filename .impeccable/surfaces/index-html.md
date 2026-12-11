---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: ["propuesta.html","agente.html"]
---

# Cazamosquitos: app (index.html) y documentos (propuesta.html, agente.html)

Scope: todo el proyecto. Superficie principal: la app (modo Operate). Superficies secundarias: propuesta.html y agente.html (modo Read), mismo mundo.
Audience: el dueño, de noche en la cama o al anochecer revisando; documentos para decidir qué construir y comprar.
Job: saber hacia dónde mirar y si es un mosquito de verdad (dirección y confianza con el mismo peso).
Constraints: todo en español; no encandilar de noche; nada de tono de juego; una mano; HTML/CSS/JS sin framework; detectores intactos.
Open decisions: país de compra para la cotización (moneda e impuestos).

## Direction contract

THESIS: La app es un mosquitero que se cierra sobre el mosquito: la malla hexagonal del tul es la cuadrícula con que se ubica. Rechaza la app nocturna genérica de fondo negro con un acento neón y la mira táctica.

OWN-WORLD: Noche vista a través del tul: fondo verde noche (#0c1412), superficies y líneas como hilos verdes oscuros, texto color tul pálido, menta del mosquitero como color del sistema (activo, escuchando, foco), coral sólo para el mosquito detectado, ámbar para calibrar o poca luz. Color plano, sin degradados ni brillos. Atkinson Hyperlegible Next en toda la interfaz y Atkinson Hyperlegible Mono para medidas (Hz, cercanía, horas, precios). Documentos: el mismo tul de día, fondo lino claro con tinta verde.

STORY: La persona abre la app medio dormida, pulsa Escuchar con el pulgar, ve subir la cercanía y la frecuencia en celdas fijas, gira para el barrido y ve en qué paño del mosquitero llega más fuerte; pasa a Cámara, apunta a la pared y la malla se cierra en coral sobre la mota, con la lupa para confirmar. El registro guarda cada hallazgo.

FIRST VIEWPORT: Cabecera fina con la marca (celda hexagonal con mosquito) y una franja de malla como dobladillo. Debajo, la cascada espectral con la banda del zumbido; luego la lectura: cercanía grande en mono tabular a la izquierda, estado y frecuencia/especie a la derecha, barra plana. Botón principal Escuchar ancho, abajo, al alcance del pulgar. Navegación inferior estándar de 4 pestañas.

FORM: Mosquitero, candidato 1 de la lista ordenada (sugerencia de impeccable elegida por el usuario sobre la asignada, candidato 6, almanaque nocturno). seed:f50bdf25e134d09f. Movimiento propio: la malla hexagonal que se cierra (marca de cámara como celda coral con sus 6 vecinas en menta; barrido 360° como el aro y los paños del mosquitero vistos desde abajo). Del tablero de estación: las cifras cambian dentro de celdas fijas. Del muro de streaming: al detectar, lo secundario se atenúa.

FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"
