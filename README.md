# Cazamosquitos

App web instalable (PWA) para localizar mosquitos en una habitación con el celular.

- **Escuchar**: detecta el zumbido del batido de alas (250–1000 Hz) con el micrófono y guía "frío / caliente"; barrido 360° con la brújula.
- **Cámara**: marca motas oscuras pequeñas en paredes y techo claros, con lupa para confirmar.
- **Vigilar**: celular fijo; avisa con vibración, hora y foto cuando algo pequeño se posa.

Todo se procesa en el teléfono; no se envía audio ni video. Requiere abrirse por `https://` (GitHub Pages).

`propuesta.html` contiene el análisis de alternativas y el plan por fases.

`agente.html` contiene la investigación y la propuesta para convertir la app en un agente con cámaras, micrófonos y láser externos.

## Diseño

Mundo visual «Mosquitero»: la malla hexagonal del tul es la cuadrícula con que se ubica al mosquito. Verde noche en la app (se usa a oscuras), lino claro en los documentos; menta para el sistema, coral sólo para el mosquito detectado. `PRODUCT.md` describe el producto, `DESIGN.md` el sistema visual y `doc.css` la hoja común de los documentos.
