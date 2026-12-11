---
name: Cazamosquitos
description: Un mosquitero que se cierra sobre el mosquito; la malla hexagonal del tul es la cuadrícula con que se ubica.
colors:
  noche: "#0c1412"
  noche-2: "#121d1a"
  noche-3: "#1a2925"
  hilo: "#263632"
  hilo-2: "#3a524b"
  tul: "#e2ebe6"
  tul-2: "#adc0b7"
  tul-3: "#8aa096"
  menta: "#86d1ad"
  menta-fondo: "#1d3d33"
  coral: "#ff7f61"
  ambar: "#e9c46a"
  fondo: "#efeee8"
  panel: "#e5e3db"
  linea: "#cfccc1"
  linea-2: "#a7a397"
  tinta: "#13201c"
  tinta-2: "#44574f"
  verde: "#22614b"
  coral-dia: "#b3412a"
  ambar-dia: "#86570a"
typography:
  app-title:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.01em"
  readout:
    fontFamily: "Atkinson Hyperlegible Mono, ui-monospace, monospace"
    fontSize: "50px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.04em"
    fontFeature: "tnum"
  status:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 700
    lineHeight: 1.25
  body:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.2
  measure:
    fontFamily: "Atkinson Hyperlegible Mono, ui-monospace, monospace"
    fontSize: "13.5px"
    fontWeight: 400
    lineHeight: 1.4
  doc-display:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "clamp(32px, 5.2vw, 50px)"
    fontWeight: 800
    lineHeight: 1.06
    letterSpacing: "-0.025em"
  doc-headline:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "clamp(23px, 2.6vw, 27px)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.01em"
  doc-body:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  doc-lead:
    fontFamily: "Atkinson Hyperlegible Next, system-ui, sans-serif"
    fontSize: "19.5px"
    fontWeight: 400
    lineHeight: 1.55
rounded:
  r-sm: "8px"
  r: "12px"
  pill: "999px"
spacing:
  s1: "4px"
  s2: "8px"
  s3: "12px"
  s4: "16px"
  s5: "24px"
  s6: "32px"
components:
  button-primary:
    backgroundColor: "{colors.menta-fondo}"
    textColor: "{colors.tul}"
    typography: "{typography.status}"
    rounded: "{rounded.r}"
    height: "56px"
    width: "100%"
  button-primary-stop:
    backgroundColor: "{colors.noche-2}"
    textColor: "{colors.tul}"
    rounded: "{rounded.r}"
    height: "56px"
  button:
    backgroundColor: "{colors.noche-2}"
    textColor: "{colors.tul}"
    typography: "{typography.body}"
    rounded: "{rounded.r-sm}"
    padding: "0 16px"
    height: "48px"
  button-hover:
    backgroundColor: "{colors.noche-3}"
  button-active:
    backgroundColor: "{colors.hilo}"
  segmented:
    backgroundColor: "{colors.noche-2}"
    textColor: "{colors.tul-2}"
    rounded: "{rounded.r-sm}"
    padding: "3px"
    height: "46px"
  segmented-checked:
    backgroundColor: "{colors.noche-3}"
    textColor: "{colors.tul}"
  readout-cell:
    backgroundColor: "{colors.noche-2}"
    textColor: "{colors.tul}"
    typography: "{typography.readout}"
    rounded: "{rounded.r-sm}"
    padding: "10px 12px"
    width: "calc(3ch + 26px)"
  readout-cell-hot:
    textColor: "{colors.coral}"
  nav-tab:
    textColor: "{colors.tul-3}"
    typography: "{typography.label}"
    height: "56px"
  nav-tab-selected:
    textColor: "{colors.menta}"
    rounded: "15px"
    width: "56px"
  instrument-frame:
    backgroundColor: "{colors.noche}"
    rounded: "{rounded.r}"
  doc-panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.r}"
    padding: "18px"
  doc-tag:
    textColor: "{colors.verde}"
    rounded: "{rounded.pill}"
    padding: "1px 8px"
---

# Design System: Cazamosquitos

## Overview

**Creative North Star: "El Mosquitero"**

La app es un mosquitero que se cierra sobre el mosquito. La noche se ve a través del tul: fondo verde noche, superficies y líneas como hilos verdes oscuros, texto color tul pálido. La malla hexagonal del tul no es decoración: es la cuadrícula con que se ubica. Aparece como dobladillo bajo la cabecera, como margen del estado vacío, como la celda que se cierra sobre la mota en la cámara y como los paños del mosquitero vistos desde abajo en el Barrido 360°.

El color es plano y semántico. Menta es el sistema (activo, escuchando, foco); coral es únicamente el mosquito detectado; ámbar es calibrar y precaución. Las cifras cambian dentro de celdas fijas, como en un tablero de estación, y al detectar, lo secundario se atenúa para que lo único vivo sea el hallazgo. Los documentos (`propuesta.html`, `agente.html`) son el mismo tul de día: lino crudo (gris cálido sin teñir, ni crema ni blanco) con tinta verde, con la noche reservada para el marco y las bandas de datos.

Se rechaza la app nocturna genérica de fondo negro con un acento neón y la mira táctica: nada de retículas, brillos, degradados ni rojo de alarma.

**Key Characteristics:**
- Verde noche (no negro) con hilos verdes como bordes; color plano sin brillos.
- Tres acentos con un solo significado cada uno: menta sistema, coral mosquito, ámbar calibrar/precaución.
- Malla hexagonal (tesela 24 × 13,86 px) como firma recurrente del mundo.
- Atkinson Hyperlegible Next para leer, Atkinson Hyperlegible Mono sólo para medidas.
- Un pulgar, poca luz: objetivos de 48–56 px y botón principal ancho abajo.

## Colors

Una paleta de noche verde tejida en hilos, con tres acentos que nunca comparten función.

### Primary
- **Menta del mosquitero** (`--menta` #86d1ad): el sistema. Estado activo, escuchando, foco (`outline: 2px solid`), pestaña elegida, iconos de consejos, marcadores de lista, barra de cercanía en reposo, aro del barrido, las 6 celdas vecinas en la cámara y la tesela de malla (a opacidad 0,22 en la app, 0,3 en documentos).
- **Fondo menta** (`--menta-fondo` #1d3d33): relleno del botón principal Escuchar y de la celda del icono. Tinte: `--menta-tinte` rgba(134,209,173,.14) para pestaña elegida, botones con `aria-pressed` e iconos del registro.

### Secondary
- **Coral del mosquito** (`--coral` #ff7f61): sólo el mosquito detectado. Cifra y borde de la celda de cercanía en caliente, estado de detección, barra en caliente, celda hexagonal sobre la mota, borde de la lupa, paño ganador del barrido, icono de mosquito posado en el registro, insignia de la pestaña Registro y el cuerpo del mosquito en el icono. Tinte: `--coral-tinte` rgba(255,127,97,.15). En documentos de día baja a `--coral` #b3412a (aquí `coral-dia`), en la banda de noche se usa `--coral-n` #ff7f61.

### Tertiary
- **Ámbar** (`--ambar` #e9c46a): calibración (barra de progreso e icono de "Midiendo el silencio…"). En documentos significa sólo precaución: el recuadro de seguridad del láser `.safe`, los nodos que actúan en el cuarto (láser, luz) y el paso «señalar» del ciclo del agente. Las etiquetas de madurez `.tag.mid` son neutras con borde punteado. De día baja a #86570a (`ambar-dia`); en la banda de noche, `--ambar-n` #e9c46a.

### Neutral
- **Noche** (`--noche` #0c1412): fondo de la app, del instrumento y de las bandas de noche de los documentos; también `background_color` del manifiesto e icono.
- **Noche 2 / Noche 3** (#121d1a / #1a2925): superficies (cabecera, navegación, celdas, tarjetas) y su estado hover o elegido. `theme_color` es #121d1a.
- **Hilo / Hilo 2** (#263632 / #3a524b): bordes de 1 px; hilo-2 para bordes de botón y rayos del barrido.
- **Tul / Tul 2 / Tul 3** (#e2ebe6 / #adc0b7 / #8aa096): texto principal, secundario y terciario (cifra en reposo, pestañas inactivas, horas).
- **Documentos de día:** `--fondo` #efeee8 (lino crudo), `--panel` #e5e3db, `--linea` #cfccc1, `--linea-2` #a7a397, `--tinta` #13201c, `--tinta-2` #44574f, `--verde` #22614b (enlaces, foco, encabezado de tabla, elección). Cada uno es `light-dark()`: con tema oscuro pasan a los valores de la noche (`--verde` → #86d1ad).

### Named Rules
**The Coral Es el Mosquito Rule.** Coral marca un mosquito detectado y nada más: ni errores, ni borrar, ni alertas. El botón de borrar el registro es neutro (`.danger` con borde hilo-2).

**The Color Plano Rule.** Sin degradados ni brillos en el mundo; las profundidades salen de saltar entre noche, noche-2 y noche-3.

## Typography

**UI y lectura:** Atkinson Hyperlegible Next (pesos 400, 600, 700, 800), con `system-ui` de respaldo; legible con la vista recién despierta.
**Medidas:** Atkinson Hyperlegible Mono (400, 700) sólo para cifras medidas: cercanía, Hz, bandas, horas, contadores, precios, ejes y puntos cardinales del barrido. Ambas se cargan desde Google Fonts.

### Hierarchy
- **App title** (800, 20px, 1, −0.01em): marca en la cabecera.
- **Readout** (Mono 700, 50px, 1, −0.04em, `tabular-nums`): la cercanía, dentro de su celda fija.
- **Status** (700, 18px, 1.25): estado del detector junto a la cifra; también el texto del botón principal (17px).
- **Body** (400, 16px, 1.5): interfaz; secundarios a 14–15px en tul-2.
- **Label** (600, 12px): etiquetas de la navegación inferior; subetiquetas del segmentado (400, 12px).
- **Measure** (Mono 400, 13–14px): frecuencias, horas del registro, conteos.
- **Doc display** (800, clamp(32px, 5.2vw, 50px), 1.06, −0.025em, máx. 21ch, `text-wrap: balance`).
- **Doc headline** (800, clamp(23px, 2.6vw, 27px), 1.15); h3 700 18px.
- **Doc body** (17px, 1.6, máx. 68ch) y **Doc lead** (19.5px, 1.55, máx. 62ch). Cifras grandes de presupuesto en Mono 700 clamp(30px, 4vw, 38px).

### Named Rules
**The Mono Mide Rule.** La mono aparece sólo donde hay una medida; nunca en títulos, etiquetas ni prosa.

## Layout

App de una columna en vertical: cabecera fina, `main` con scroll propio y navegación inferior fija de 4 pestañas (Escuchar, Cámara, Registro, Consejos). Escala de espaciado `--s1`…`--s6` (4, 8, 12, 16, 24, 32 px); las vistas apilan bloques con 16px de separación y 16px de margen lateral. Respeta `env(safe-area-inset-*)` arriba y abajo. Desde 720px, `main` se limita a 640px centrado y las pestañas a 120px cada una.

El instrumento manda en altura: cascada `clamp(190px, 32vh, 300px)`, cámara `clamp(260px, 48vh, 480px)`. La lectura es una rejilla `auto / 1fr`: celda de cifra a la izquierda, estado y frecuencia a la derecha, barra a lo ancho debajo. El botón principal va al final, ancho completo, al alcance del pulgar.

Documentos: contenedor de 1040px con `padding: 0 max(5vw, 16px)`; columna de lectura a 68ch; bandas de noche a sangre completa para diagramas y datos; tablas que se apilan en etiqueta/valor bajo 600px; rejillas de 3 columnas que pasan a 1 bajo 760–860px.

## Elevation & Depth

Plano con capas tonales: noche (fondo) → noche-2 (superficies) → noche-3 (hover/elegido), separadas por hilos de 1px. No hay sombras estructurales.

**Shadow Vocabulary**
- `0 6px 18px rgba(0,0,0,.55)`: sólo la lupa flotante sobre el video de cámara, para separarla de la imagen.
- `inset 0 -2px 0 var(--menta)`: subrayado de la página actual en la navegación de los documentos (es una línea, no elevación).
- `inset 0 0 0 1px var(--verde)`: refuerzo del borde del panel elegido en documentos.

## Shapes

Esquinas suavemente redondeadas: 8px (`--r-sm`) para botones, celdas, segmentado, lupa y miniaturas; 12px (`--r`) para el instrumento, barrido, detalles, botón principal y paneles de documento; píldora sólo en etiquetas de documento, insignia y la pastilla de la pestaña elegida (56 × 30, radio 15). Bordes de 1px en hilo; 1,5px menta en el botón principal; 2px coral en la lupa; 2px ámbar en el recuadro de seguridad.

La forma propia es el hexágono: iconos del registro recortados con `clip-path: polygon(25% 3%, 75% 3%, 100% 50%, 75% 97%, 25% 97%, 0 50%)`, numerales de fases en `agente.html` con el mismo polígono, píldoras del ciclo del agente con puntas hexagonales, y la tesela `--malla` (data-URI SVG de 24 × 13,86 px).

### Named Rules
**The Malla Firma Rule.** La malla hexagonal aparece en lugares fijos: dobladillo de 14px bajo la cabecera (app y documentos) con hilo de 1px encima, dobladillo sobre el pie de los documentos, margen del estado vacío del instrumento (inset 14% 7% tapado con noche), la celda coral con sus 6 vecinas menta en la cámara, los 12 paños del barrido y los iconos del registro. No se usa como textura de fondo general.

## Components

### Botón principal (Escuchar / Detener)
Ancho, firme, al pulgar. 56px de alto, ancho completo, fondo menta-fondo, borde 1,5px menta, texto tul 700 17px, icono menta, radio 12px. Hover `--menta-fondo-2` #244a3e, activo `--menta-fondo-3` #2a5547. Variante `.stop`: fondo noche-2, borde hilo-2, icono tul-2.

### Botón
48px mínimo, fondo noche-2, borde 1px hilo-2, texto 600 16px, radio 8px. Hover noche-3, activo hilo, foco `outline: 2px solid` menta con 2px de separación, deshabilitado a opacidad .55. `aria-pressed=true`: tinte menta y borde menta. Transiciones de 0,15s ease-out en color de fondo, borde y texto.

### Segmentado (banda, modo)
Pista noche-2 con borde hilo y 3px de relleno; opciones de 46px en tul-2 con subetiqueta de 12px (Mono en las bandas de Hz). Elegida: noche-3, borde hilo-2, texto tul, subetiqueta menta.

### Lectura de cercanía (firma)
La cifra vive en una celda fija: Mono 700 50px tabular, ancho `calc(3ch + 26px)`, alineada a la derecha, fondo noche-2, borde hilo, radio 8px. En reposo tul-3; en caliente cifra y borde coral, la barra de 8px pasa de menta a coral (transición de ancho 0,15s `cubic-bezier(.16,1,.3,1)`) y los campos y detalles secundarios de la vista bajan a opacidad .55.

### Instrumento y estado vacío
Marco noche con borde hilo y radio 12px que contiene un canvas a sangre. El estado vacío llena el marco con la malla y la tapa con noche dejando un margen de malla; icono menta de 32px, título 17px, texto tul-2 15px máx. 30ch. En calibración el icono y la barra de 6px son ámbar.

### Barrido 360°
El mosquitero visto desde abajo: aro menta de 6px, 12 paños separados por rayos hilo-2, cada paño se tupe con la tesela de malla según la intensidad, el paño ganador se rellena coral; N/E/S/O en Mono 700 tul-2; muesca tul para el rumbo. Va en una tarjeta noche-2 con radio 12px.

### Cámara
La malla se cierra: celda hexagonal coral de 3px sobre la mota con sus 6 vecinas menta (.55) y un leve pulso de cierre; en Vigilar, candidatos como hexágono menta pequeño. Lupa de 112px con borde coral. Mensaje sobre el video en noche al 90% con borde hilo.

### Navegación inferior
Cuatro pestañas de 56px; icono sobre etiqueta de 12px tul-3. Elegida: texto tul, pastilla de 56 × 30 con tinte menta e icono menta. Insignia del Registro: coral con número Mono 700 11px en noche.

### Registro
Filas en rejilla `36px / 1fr / auto` separadas por hilos; icono hexagonal (menta para oído, coral para mosquito posado), hora en Mono 13px tul-3, miniatura de 52px con radio 8px. Confirmación de borrado en línea con botones neutros.

### Documentos
Cabecera de noche (noche-2) con marca, navegación de enlaces 600 15px y dobladillo de malla; bandas de noche para diagramas; paneles en `--panel` con borde línea y radio 12px (elegido: borde y anillo interior verde); etiquetas píldora con borde `currentColor`; tablas con encabezado de 2px verde y cifras alineadas a la derecha y tabulares; pie con dobladillo de malla verde.

## Do's and Don'ts

### Do:
- **Do** usar menta (#86d1ad) para todo lo que es el sistema: activo, escuchando, foco, pestaña elegida.
- **Do** reservar coral (#ff7f61; #b3412a de día) al mosquito detectado.
- **Do** usar ámbar (#e9c46a; #86570a de día) para calibrar y para precauciones, como la seguridad del láser.
- **Do** mostrar medidas en Atkinson Hyperlegible Mono con `tabular-nums` dentro de celdas de ancho fijo.
- **Do** colocar la malla en sus lugares fijos con la tesela de 24 × 13,86 px y dobladillos de 14px.
- **Do** mantener objetivos táctiles de 48px (56px para el principal y la navegación) y respetar `prefers-reduced-motion`.
- **Do** atenuar lo secundario a .55 cuando hay detección, para que el hallazgo sea lo único vivo.

### Don't:
- **Don't** usar coral para errores, borrar o advertencias.
- **Don't** usar fondo negro puro con acento neón, retículas de mira ni brillos; el fondo es verde noche #0c1412.
- **Don't** usar degradados ni sombras de elevación en superficies; la única sombra es la de la lupa.
- **Don't** poner la mono en títulos, etiquetas o prosa.
- **Don't** extender la malla como textura de fondo general de pantallas o documentos.
- **Don't** dejar que una cifra cambiante mueva el diseño: siempre va en su celda fija.
