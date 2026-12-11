<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Una sola persona hispanohablante que quiere encontrar el mosquito que la molesta en su habitación, usando su propio teléfono. Dos escenas pesan igual:

- **De noche, en la cama:** la despertó el zumbido; habitación oscura o con una lámpara; medio dormida; teléfono en una mano.
- **Al anochecer, revisando:** antes de dormir, con luz encendida, recorre la habitación con calma buscando mosquitos posados en paredes y techo.

Las páginas de propuesta (`propuesta.html`, `agente.html`) son para el mismo dueño del proyecto: notas propias para decidir qué construir y qué comprar. No hay audiencia externa confirmada (ni inversores, ni comunidad, ni usuarios finales).

## Product Purpose

Cazamosquitos es una app web instalable (PWA) que ubica mosquitos dentro de una habitación con los sensores del teléfono: el micrófono escucha el zumbido y la cámara busca el punto oscuro posado en una superficie clara. Éxito: la persona sabe hacia dónde mirar y encuentra el mosquito, en vez de encender la luz y buscar a ciegas.

Las dos páginas de propuesta registran la investigación (alternativas, frecuencia de aleteo, modos) y la evaluación de un agente con dispositivos externos (cámaras, micrófonos, láser de señalización, Raspberry Pi), con cotización y presupuesto.

## Positioning

Ubica, no ahuyenta. Las apps de "repelente ultrasónico" afirman espantar mosquitos sin evidencia; Cazamosquitos mide la frecuencia real del aleteo (aprox. 250–1000 Hz) con análisis de armónicos y estabilidad de tono, y marca en la imagen de cámara dónde hay un punto que se comporta como mosquito. Todo corre en el teléfono.

## Operating Context

- Teléfono en orientación vertical, una mano, a menudo con poca luz y con la vista recién despierta.
- Se usa en ráfagas cortas: escuchar unos segundos, girar el teléfono (barrido 360° con brújula), luego apuntar la cámara a la pared.
- La cámara necesita luz: en oscuridad casi total el detector se detiene y pide encender una lámpara.
- Las páginas de propuesta se leen con calma en escritorio o teléfono, como documento de consulta.

## Capabilities and Constraints

- **Escuchar:** calibración de ruido de fondo (3 s), detección por banda (todas 250–1000 Hz, Aedes, Culex), nivel y frecuencia en vivo, cascada espectral, barrido 360° con gráfico polar según la brújula.
- **Cámara:** modo Buscar (manchas oscuras sobre fondo claro) y modo Vigilar (cambios contra un fondo aprendido), lupa sobre la marca, linterna si el teléfono la ofrece, botón para ignorar zonas, foto guardada en el registro.
- **Registro:** lista local de detecciones con hora, tipo y foto; se puede borrar con confirmación.
- Requiere https (GitHub Pages) para micrófono y cámara. Sin servidor, sin cuenta, sin datos fuera del teléfono (localStorage).
- HTML, CSS y JS sin framework ni paso de compilación; service worker para uso sin conexión.
- No probada todavía con mosquitos reales en cámara; la detección acústica se probó con audio sintético.
- Terminología: "Escuchar", "Cámara", "Registro", "Buscar", "Vigilar", "Barrido 360°", "Calibrar".

## Brand Commitments

- Todo en español. Sin versión en inglés.
- El nombre Cazamosquitos se usa hoy; el dueño no lo marcó como intocable.

## Evidence on Hand

- `index.html`: la app funcionando, publicada en https://javoro.github.io/cazamosquitos/.
- `propuesta.html`: investigación de alternativas y gráfico de frecuencias de aleteo por especie.
- `agente.html`: comparación de sistemas existentes (Bzigo Iris, Photon Matrix, Photonic Fence, proyectos con Raspberry Pi), tabla de dispositivos, cotización con fuentes y tres niveles de presupuesto (US$370, US$510, US$790).
- Una captura real de la habitación del dueño con falsos positivos (cables, colcha roja), usada para probar el detector.
- No hay: fotos reales de mosquitos detectados, testimonios, usuarios, métricas de precisión de campo. No inventar ninguno.

## Product Principles

1. **Ubicar con honestidad.** Mostrar lo que el sensor realmente mide y su confianza; nunca afirmar una detección que no ocurrió ni prometer matar o ahuyentar.
2. **Una mano, poca luz.** Cada acción principal se alcanza con el pulgar y se lee con la vista recién despierta, sin encandilar.
3. **Silencio ante la duda.** Es mejor no marcar que marcar sombras: un falso positivo hace perder la confianza en la herramienta.
4. **Todo en el teléfono.** Sin cuenta, sin servidor, sin anuncios; los datos se quedan en el dispositivo.
5. **Los documentos son para decidir.** Las propuestas priorizan cifras, fuentes y riesgos sobre persuasión.

## Accessibility & Inclusion

- Contraste suficiente en pantalla oscura y luz baja (WCAG AA como mínimo).
- Objetivos táctiles grandes para uso con una mano.
- Respetar `prefers-reduced-motion`.
- Estados del detector anunciados también en texto, no solo con color.
