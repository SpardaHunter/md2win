# md2win 1.49

Biblioteca y emulador retro en un solo archivo, con diseño propio de consola
16-bit: fondo en perspectiva, cartuchos, logo MD2WIN y pie
SELECT / PLAY / LOAD / FAV. Núcleo de emulación en C embebido en el propio
programa, sin dependencias de otros emuladores.

![Biblioteca filtrada por 32X](md2win_1.49_biblioteca_32x.png)

## Descargas de esta versión

Cada versión se entrega siempre con el número en el nombre:

| Archivo | Qué es |
|---|---|
| `md2win_1.49.pyw` | Versión de escritorio (Windows / Linux / macOS con Python) |
| `md2win_web_1.49.html` | Versión web autocontenida para móvil y navegador |
| `md2win_1.49.md` | Este documento: información y cambios de la versión |

Los nombres sin versión (`md2win.pyw`, `md2win_web.html`) pueden existir
como copia de la última versión, pero la entrega oficial es la versionada.
Las imágenes de este documento (`md2win_1.49_*.png`) van junto al `.md`
en la misma carpeta para que se vean al abrirlo o subirlo a GitHub.

## Qué sistemas emula

- **Mega Drive / Genesis** — núcleo principal: 68000, Z80, VDP modo 5 con
  shadow/highlight, entrelazado simple y doble, overscan, TMSS opcional,
  cambios a mitad de línea, CRAM dots y Direct Color DMA; YM2612 con
  multiplexación de operadores, SSG-EG, LFO, DAC y ladder; PSG calibrado
  frente a FM. Cartuchos especiales: SVP (Virtua Racing), SSF hasta 32 MB,
  Lock-On (Sonic & Knuckles), SRAM, EEPROM I2C (Acclaim, Sega/Capcom, EA,
  Codemasters/J-Cart, NBA Jam TE), SPI/MicroWire de homebrew, mappers
  Realtec y multicart, `.smd` desentrelazado.
- **Master System** — Z80 principal, VDP modo 4, scroll, sprites,
  alturas 192/224/240, IRQ de línea, PSG, mappers Sega / Codemasters /
  Korean, RAM de cartucho persistente, 2 mandos, pausa y BIOS opcional
  (no se incluye ninguna).
- **Game Gear** — ventana 160×144, paleta de 12 bits, botón Start,
  estéreo PSG por canal, siempre NTSC 60 Hz.
- **32X** — doble SH-2, SDRAM, framebuffer con paleta y prioridad, modos
  packed / direct / run-length, Auto Fill, PWM estéreo, DREQ/DMAC, WDT.
  Probado jugable con Star Wars Arcade, Pitfall, T-MEK, Shadow Squadron,
  Primal Rage, Kolibri, Knuckles' Chaotix, Virtua Racing Deluxe y
  Virtua Fighter.

No emula Mega-CD / Sega-CD: las imágenes de CD no arrancan.

![Nueve juegos 32X en la 1.49](md2win_1.49_9_juegos_32x.png)

## Requisitos

### Escritorio (`md2win_1.49.pyw`)

- Python 3 con Tkinter (en Windows, el instalador oficial de python.org
  ya lo trae; el `.pyw` se abre sin consola).
- Un compilador C para construir el núcleo la primera vez: en Windows,
  MinGW/gcc o el compilador que el programa detecte; en Linux, `gcc`.
  El núcleo compilado se guarda en caché y solo se recompila cuando
  cambia la versión.
- Pillow es opcional: mejora escalados y shaders en escritorio.
- ROMs propias en `.md`, `.bin`, `.gen`, `.smd`, `.sms`, `.gg`, `.32x`
  o dentro de `.zip`. No se incluye ninguna ROM ni BIOS.

### Web (`md2win_web_1.49.html`)

- Un solo HTML autocontenido con el mismo núcleo compilado a
  WebAssembly. Se abre en el móvil sin servidor.
- Navegador moderno con WebAssembly: Chrome/Android actual o Safari
  reciente en iPhone/iPad.
- Las ROMs se cargan desde el dispositivo y **no se suben a ningún
  sitio**; la biblioteca, los estados y los `.sav` viven en el
  almacenamiento local del navegador (IndexedDB/localStorage).

## Cómo se usa

### Escritorio

1. Abre `md2win_1.49.pyw`. La primera vez compila el núcleo (unos
   segundos) y muestra la biblioteca retro.
2. Añade carpetas o ROMs desde **Archivo**. El programa detecta el
   sistema por extensión y cabecera, genera carátulas ejecutando cada
   juego y etiqueta cada cartucho: `MEGA DRIVE`, `MASTER SYSTEM`,
   `GAME GEAR` o `32X`.
3. Navega con flechas o ratón, busca con `Ctrl+F` o `/`, salta por
   letra pulsándola, marca favoritos con `Ctrl+C` y juega con `Intro`.
4. Filtra por sistema en **Biblioteca > Sistema**: Todos, Mega Drive,
   Master System, Game Gear o 32X. Se combina con favoritos,
   colecciones manuales y búsqueda, con contadores por sistema.

### Web

1. Abre `md2win_web_1.49.html` en el navegador del móvil.
2. Toca **ROM** y elige el archivo (también `.zip`). El juego arranca
   primero y se guarda en la biblioteca del navegador en segundo plano.
3. Controles táctiles según sistema: Mega Drive/32X completos con
   X/Y/Z/Mode; Master System 1/2/PAUSA; Game Gear 1/2/START.
4. Si el sonido no arranca, toca el botón 🔊: Safari exige un gesto
   para desbloquear el audio.

## Controles por defecto (escritorio)

Todo reasignable en **Controles**, también por juego.

| Acción | Jugador 1 | Jugador 2 |
|---|---|---|
| Dirección | Flechas | I / K / J / L |
| A / B / C | Z / X / C | N / M / , |
| X / Y / Z | Q / W / E | U / O / Y |
| Mode | R | H |
| Start | Intro (también Enter numérico) | B |
| Turbo A / B / C | A / S / D | — |

Jugadores 3 y 4 (multitap/J-Cart): fila de números y teclado numérico.
En Master System: botón 1 = B, botón 2 = C, Pausa = Start. En Game
Gear: botón 1 = B, botón 2 = C, Start = Start.

Atajos del programa: `F11` pantalla completa, `F5` guardar estado,
`F8` cargar estado, `F12` captura, `P` pausa, `Tab` avance rápido,
`Retroceso` rebobinar, `Ctrl+F` buscar, `Ctrl+C` favorito, `Esc`
volver a la biblioteca, `F10` o clic derecho para el menú en pantalla
completa.

## Menús

Barra siempre visible en biblioteca y jugando, en azul oscuro retro:
**Archivo / Juego / Biblioteca / Vídeo / Audio / Controles / Emulación /
Ayuda**. Las opciones que no aplican al contexto aparecen en gris.

- **Archivo**: añadir ROMs/carpetas, copia de seguridad completa
  (configuración, carátulas, partidas y `.sav`) y restauración sin
  reiniciar.
- **Juego**: pausa, reiniciar, estados, avance rápido, rebobinar,
  velocidad 25–200 %, captura, trucos y buscador de trucos en RAM.
- **Biblioteca**: sistema, favoritos, colecciones, orden, carátulas
  (manual, imagen junto a la ROM o fotograma del juego; regenerar
  todas), ocultar juegos.
- **Vídeo**: escala, pantalla completa, aspecto PAR CRT / 4:3 / píxel
  cuadrado, entrelazado doble (CRT / Nítido / Promedio), overscan y
  shaders/filtros.
- **Audio**: volumen general, ganancias FM/PSG y filtro Model 1.
- **Controles**: teclado y mando USB, puertos, multitap Team Player /
  EA 4-Way / J-Cart, ratón Mega Mouse y pistolas Menacer/Justifier.
- **Emulación**: región, mando de 3/6 botones, runahead de 1 fotograma,
  overclock 68K ×1/×1.5/×2/×3, límite de sprites por línea, TMSS,
  Lock-On, BIOS Master System y submenú Avanzado (visor VDP/memoria,
  recompilar a nativo, exportar proyecto).
- **Ayuda**: controles y acerca de.

## Vídeo, shaders y filtros

Presets CRT doméstico, Trinitron, Arcade, Monitor PVM, LCD portátil,
CRT japonés 9300K, CRT europeo PAL 6500K, arcade vertical, monocromo
verde/ámbar, Game Boy, Game Gear LCD, Nomad, TV viejo, VHS, RF,
xBRZ/HQ aproximado y pixel perfect. Señal RGB / S-Video / Composite.

Once controles separados (scanlines, rejilla, curvatura, bloom,
sangrado, nitidez, brillo, contraste, saturación, gamma, temperatura)
con vista previa, preset propio guardable y asignación por sistema o
por juego, con precedencia juego > sistema > global.

![Comparativa de presets con Sonic 2](md2win_1.49_presets_sonic2.png)

En web los shaders van por WebGL. En escritorio son CPU: a x3 un CRT
puede bajar de 60 fps en equipos flojos; para medir rendimiento usa
sin shader o pixel perfect.

## Estados, partidas y trucos

- Estados guardados con slots y fecha (web: slots 1–4), guardado
  rápido F5/F8, rebobinado de unos 12 segundos y runahead opcional.
  **Los estados de versiones anteriores pueden ser incompatibles**
  cuando cambia el núcleo; la SRAM/EEPROM (`.sav`) sí persiste.
- SRAM y EEPROM se guardan junto a la ROM o en caché, y viajan en la
  copia de seguridad.
- Trucos Game Genie y Pro Action Replay (ROM y RAM) y buscador de
  trucos en RAM con candidatos, congelar y añadir como código.
  Ojo: los parches Game Genie pueden disparar la comprobación de
  checksum de algunos juegos (pantalla roja en Sonic 2); para eso
  existen los master codes, aceptados como códigos normales.

## Cómo funciona por dentro

- Un solo archivo Python/Tkinter: la interfaz y la biblioteca en
  Python; el núcleo de emulación en C embebido comprimido dentro del
  propio `.pyw`, que se compila a librería nativa en el primer
  arranque y se cachea por versión del núcleo.
- La web compila ese mismo núcleo C a WebAssembly y lo incrusta en
  base64 en el HTML, con interfaz táctil, AudioWorklet de baja
  latencia y biblioteca en IndexedDB.
- Temporización por ciclos en Mega Drive, DMA/FIFO del VDP, y
  verificación por regresiones con juegos reales en cada versión.

## Límites honestos

- No es 100 % idéntico al hardware: sin base de datos de ROMs por
  título, audio YM2612 sin calibración contra una consola real
  concreta, caché SH-2 simplificada en 32X, render por línea en
  Master System/Game Gear y FM YM2413 sin sonido.
- Web sin paridad total con escritorio: sin multitap táctil de 4
  jugadores, ratón, pistolas, trucos ni visor.
- Coloco DX no es jugable: a su volcado le falta el OTP del cartucho.
- El rendimiento 32X de la 1.49 está medido en máquina compartida
  (9,5–14,6 ms/fotograma en los nueve juegos); falta confirmación en
  cada equipo concreto.

## Novedades de la 1.49

Optimización 32X: de unos 30 fps a objetivo 60 fps. Ejecución SH-2
por lotes con sincronización en cada interacción observable, salto de
bucles de espera, rutas rápidas de bus y núcleo compilado con `-O3`.
Los nueve juegos probados bajan de 19–24 ms a 9,5–14,6 ms por
fotograma; gráficos idénticos por hash en Star Wars y Chaotix, audio
al mismo nivel con fase PWM ligeramente distinta.

## Historial de versiones

### 1.49 — Optimización 32X
SH-2 por lotes, salto de bucles de espera, bus rápido y `-O3`.
Nueve juegos 32X por debajo de 16,7 ms/fotograma en la máquina de
pruebas.

### 1.48 — Etiquetas de sistema
La banda del cartucho pone `MEGA DRIVE` en vez de `16-BIT CARTUCHO`,
y `MASTER SYSTEM` / `GAME GEAR` / `32X` en los suyos. Web con
etiqueta de sistema por juego.

### 1.47 — Colección por sistema
Biblioteca > Sistema (Todos / Mega Drive / Master System / Game Gear /
32X), combinable con favoritos, colecciones y búsqueda, con
contadores y persistencia. Web igualada.

### 1.46 — Filtros ampliados y shaders revisados
Once controles separados, presets nuevos (CRT JP/EU, monocromo,
Game Boy, Nomad, VHS, RF, xBRZ/HQ, pixel perfect), preset propio y
asignación por sistema/juego. Corregidos rejilla asimétrica, moiré
LCD, doble scanlines, negros lavados y viñeta excesiva.

### 1.45 — 32X cerrado con nueve juegos
Pitfall, Virtua Fighter, Chaotix, Shadow Squadron, Virtua Racing
Deluxe y Star Wars corregidos: espejo SDRAM, Auto Fill, división
SH-2, caché purge y postincremento.

### 1.44 — Capa 32X visible
La composición 32X ya no la sobrescribe el render Mega Drive línea a
línea; T-MEK, Kolibri y Primal Rage completos, Virtua Racing Deluxe
llega a título.

### 1.43 — Primera ronda 32X amplia
DMAC SH-2 alcanzable, DREQ0/DREQ1 y funciones del adaptador:
Knuckles' Chaotix pasa de negro a jugable. Tabla de gráficos,
rendimiento y audio de nueve juegos.

### 1.42 — 32X jugable
WDT del SH-2 esclavo, mapa de periféricos internos y división
corregidos: Star Wars Arcade llega a gameplay en cabina X-Wing.

### 1.41 — Núcleo 32X inicial
Doble SH-2, framebuffer, paleta, PWM y detección `.32x`. Star Wars
arrancaba pero quedaba en negro por deadlock de sincronización.

### 1.40 — Game Gear completo
Ventana 160×144, paleta 12 bits, Start, estéreo por canal,
detección `.gg` en zip y por cabecera, táctil 1/2/START.

### 1.39 — Master System
Núcleo SMS nuevo: Z80, VDP modo 4, PSG, mappers, RAM persistente,
2 mandos, pausa, BIOS opcional y biblioteca etiquetada.

### 1.38 — Shaders y arreglo de carga web
Pack CRT doméstico / Trinitron / Arcade / PVM / LCD con intensidad y
señal RGB/S-Video/Composite, foto comparativa con Sonic 2. Web:
arranca la ROM antes de guardar en biblioteca, sin quedarse en
«Núcleo listo. Elige una ROM.».

### 1.37 — Menús profesionales, diseño retro intacto
Archivo / Juego / Biblioteca / Vídeo / Audio / Controles / Emulación /
Ayuda, opciones en gris por contexto, acentos y atajos escritos,
copia de seguridad completa y web con ajustes persistentes y slots
con fecha.

### 1.36 — VDP fino y audio TDM
Cambios a mitad de línea, CRAM dots, Direct Color DMA y
multiplexación de operadores del YM2612 con sus latencias reales.

### 1.35 — Combat Cars 2P y norma web
Corregido el contador HV en entrelazado doble que dejaba Combat Cars
en negro; dos mandos simultáneos verificados. Desde aquí, cada
versión `.pyw` va con su versión web para el móvil.

### 1.34 — Entrelazado doble nítido
Modos CRT / Nítido / Promedio para Sonic 2 2P y Combat Cars, misma
altura y aspecto sin recortes al entrar en 2 jugadores.

### 1.33 — Overclock, Action Replay y buscador de trucos
Overclock 68K en vivo, límite de sprites removible, velocidad
25–200 %, códigos Pro Action Replay y buscador de trucos en RAM.

### 1.32 — Auditoría de audio YM2612
LFO que conserva posición al apagarse, SSG-EG hold/release, fase PAL
y remuestreo corregidos; similitud técnica documentada por técnica.

### 1.31 — Calibración PSG/FM
PSG a −11,0 dB frente a FM completo: la melodía cuadrada deja de
tapar el lead en «Go Straight» de Streets of Rage 2.

### 1.30 — Profundidad de modulación FM
La modulación de operadores era la mitad de la real; corregida, el
primer golpe de «Go Straight» se parece al original.

### 1.29 — Audio Streets of Rage 2
Key-code obsoleto, FM a media escala frente a DAC, Z80 por rodajas
de muestra, LFO, envolventes, CSM, latches y ladder corregidos.

### 1.28 — Bloques de precisión y periféricos
Flags de sprites, DMA Fill CRAM/VSRAM, HV con latch, address error,
multitap Team Player/EA/J-Cart, audio SSG-EG/ladder/filtro Model 1,
visor VDP/memoria, ratón y pistolas, runahead, PAR/NTSC, EEPROM
SPI y mappers sin licencia. Double Dragon, Evander Holyfield y
Fatal Rewind dejan de salir negros; títulos de biblioteca legibles.

### 1.27 — Sonic 2 2P, pantalla completa y favoritos
Desentrelazado adaptativo, F11 que agranda el juego de verdad,
regenerar todas las carátulas y favoritos en `Ctrl+C` sin bloquear
la búsqueda por letra.

### 1.26 — Audio NTSC de Virtua Racing
DSP SVP a su reloj real de 23 MHz y más colchón de audio para el
margen de tiempo real a 60 fps.

### 1.25 — Virtua Racing 2P VS
Los accesos ciegos del SVP al saltar polígonos avanzan el puntero;
ambas mitades del VS correctas.

### 1.24 — Geometría Virtua Racing
Preservar la fracción del acumulador SSP1601: ruedas rectangulares,
árboles cónicos y pista ancha, confirmado con foto.

### 1.23 — Vectorman, Sonic 2 y torre de Virtua Racing
Firma del mando de 6 botones en su ciclo correcto (Vectorman vuelve
a leer el mando), peine de entrelazado de Sonic 2 y latencia DMA
del cartucho SVP.

### 1.22 — Crash de Virtua Racing Europa
El búfer de estado crece según el juego; SVP ya no desborda memoria
al rebobinar. Enter numérico como Start.

### 1.21 — SVP funcional
Semántica PMC/PMx del SSP1601 corregida: título, menús y carrera de
Virtua Racing correctos.

### 1.20 — SVP inicial y Sonic 2 2P
Chip SVP emulado desde documentación, personajes de Sonic 2 en
ambas mitades y EEPROM de Micro Machines 2.

### 1.19 — Entrelazado doble
Tiles 8×16 y scroll por campo corregidos con Sonic 2 real.

### 1.18 — Temporización por ciclos
DMA con duración y busy, FIFO del VDP, eventos por línea/HBlank y
recompilador con ciclos. Estados anteriores incompatibles.

### 1.17 — Lock-On
Sonic & Knuckles con cartucho superior, parche de Sonic 2 y SRAM.

### 1.16 — EEPROM generalizada
Variantes Acclaim, Sega/Capcom, EA y Codemasters/J-Cart con
persistencia.

### 1.15 — Shadow/highlight, entrelazado, overscan y TMSS
Efectos de sombra/luz, modos de entrelazado, borde overscan y
licencia TMSS opcional.

### 1.14 — Mapper SSF
ROMs de más de 4 MB hasta 32 MB con bancos de 512 KB.

### 1.13 — Mando de 6 botones y jugador 2
X/Y/Z/Mode, segundo mando por teclado y opciones por juego.

### 1.12 — SRAM y EEPROM persistentes
Guardado `.sav` junto a la ROM, con respaldo en caché.

### 1.11 — College Slam
EEPROM I2C Acclaim: deja de salir la pantalla de rayas.

### 1.10 — Cyborg Justice
Latch de VINT que se limpia al aceptar la interrupción; el juego
deja de quedarse en negro.

### 1.9 — Coffee Crisis
BUSACK del Z80 correcto para juegos SGDK.

### 1.8 — Bubble and Squeak, velocidad
La intro deja de ir a cámara lenta por el contador V.

### 1.7 — Carátulas junto a la ROM
Imágenes sidecar con prioridad manual > sidecar > automática.

### 1.6 — Trucos, rebobinar y audio
Game Genie, rebobinado, avance rápido, audio SDL2, tiempo jugado,
juego aleatorio y copia de seguridad.

### 1.5 — Bubble and Squeak
Lectura del contador HV corregida; NTSC/auto, PAL con bloqueo de
región del propio juego.

### 1.4 — Biblioteca completa
Carátulas manuales y por fotograma, búsqueda, orden, ocultar,
colecciones, género editable, opciones por juego y pantalla
completa F11.

## Norma de entrega desde la 1.49

Cada versión nueva se entrega renombrada con su número y con su
documento:

- `md2win_<versión>.pyw`
- `md2win_web_<versión>.html`
- `md2win_<versión>.md` con qué es, cómo se usa, qué cambia y el
  historial actualizado.

Así siempre se ve de un vistazo qué versión se está probando.
