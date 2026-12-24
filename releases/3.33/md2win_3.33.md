# md2win 3.33

Biblioteca y emulador retro en un solo archivo, con diseño propio de consola
16-bit: fondo en perspectiva, cartuchos, logo MD2WIN y pie
SELECT / PLAY / LOAD / FAV. Núcleo de emulación en C embebido en el propio
programa, sin dependencias de otros emuladores.

![Biblioteca filtrada por 32X](md2win_1.49_biblioteca_32x.png)

## Descargas de esta versión

Cada versión se entrega siempre con el número en el nombre:

| Archivo | Qué es |
|---|---|
| `md2win_3.33.pyw` | Versión de escritorio (Windows / Linux / macOS con Python) |
| `md2win_web_3.33.html` | Versión web autocontenida para móvil y navegador |
| `md2win_3.33.md` | Este documento: información y cambios de la versión |

Los nombres sin versión (`md2win.pyw`, `md2win_web.html`) pueden existir
como copia de la última versión, pero la entrega oficial es la versionada.
Las imágenes de este documento (`md2win_3.33_*.png` y las de versiones anteriores citadas) van junto al `.md`
en la misma carpeta para que se vean al abrirlo o subirlo a GitHub.

## Sin BIOS propietaria, sin subir tus juegos

- **No contiene ninguna BIOS propietaria de Sega** ni firmware
  original de Mega Drive, Master System, Game Gear, 32X o
  Mega-CD. El arranque de Mega-CD (rutinas CDBIOS/BURAM) y de
  32X (entrega M_OK/S_OK a los SH-2) se hace con una
  **implementación HLE propia**, escrita para este proyecto,
  que reproduce el comportamiento que los juegos necesitan
  sin usar código ni datos de la BIOS de Sega. Tampoco hace
  falta que aportes ninguna BIOS: no se pide ni se carga.
  Es parcial por diseño (ver Límites honestos): un juego que
  llame rutinas bajas de la BIOS principal no cubiertas
  puede fallar, y eso se declara en vez de disimularse.
- **Tampoco incluye juegos.** Carga tus propias copias:
  cartuchos `.md`/`.bin`/`.gen`/`.smd`/`.sms`/`.sg`/`.sc`/`.gg`/`.32x`
  (también dentro de `.zip` y `.7z`; `.rar` no, con error
  claro) y discos Mega-CD `.cue`+`.bin`/`.wav`, `.iso` o `.chd` v5
  (también dentro de `.zip`/`.7z`, en web y escritorio).
- **Tus ROMs y discos son locales: nada se sube.** En
  escritorio se leen de tu disco; en la web se ejecutan en
  tu navegador (WebAssembly) y se leen en tu dispositivo,
  sin enviarse a ningún servidor. La biblioteca, carátulas,
  estados y partidas (`.sav`, backup Mega-CD `.brm`) viven
  en tu equipo o en el almacenamiento local del navegador
  (IndexedDB/localStorage).
- **Sistemas**: Mega Drive/Genesis (incl. SVP, Lock-On,
  multitap), Master System (FM YM2413, paddle/phaser/Sports
  Pad, gafas 3D), Game Gear (incl. modo SMS), 32X (doble
  SH-2 con caché real) y Mega-CD / Mega-CD 32X con HLE
  propio y cambio de disco en caliente.
- **Controles**: teclado y mando USB reasignables en
  escritorio (también por juego), multitap Team Player/EA
  4-Way/J-Cart, pistola, ratón y Sports Pad con ratón/toque;
  en web, pad táctil multitouch según sistema (en horizontal
  pequeño y semitransparente, START/MODE en esquinas, con
  ocultar/mostrar), pantalla completa y rotación.
- **Guardado**: SRAM/EEPROM persistente, estados con slots
  (compatibilidad y rupturas declaradas abajo), rebobinado,
  runahead opcional, trucos Game Genie/PAR y backup RAM
  Mega-CD exportable/importable en formato Sega `.brm`.

## Qué sistemas emula

- **Mega Drive / Genesis** — núcleo principal: 68000, Z80, VDP modo 5 con
  shadow/highlight, entrelazado simple y doble, overscan, TMSS opcional,
  cambios a mitad de línea, CRAM dots y Direct Color DMA; YM2612 con
  multiplexación de operadores, SSG-EG, LFO, DAC y ladder; PSG calibrado
  frente a FM. Cartuchos especiales: SVP (Virtua Racing), SSF hasta 32 MB,
  Lock-On (Sonic & Knuckles), SRAM, EEPROM I2C (Acclaim, Sega/Capcom, EA,
  Codemasters/J-Cart, NBA Jam TE), SPI/MicroWire de homebrew, mappers
  Realtec y multicart, `.smd` desentrelazado. Desde la 1.65: open bus/BUSACK, Team Player TL latch, región automática EUROPE/`-50` y opción Japón, fase HINT corregida a la del test de hardware en la 1.70 (decremento en los eventos V=0..224/240; ver Novedades), EEPROM/J-Cart/SRAM corregidos, Lock-On con parche de 256 KB aportado por el usuario y archivos `.7z` en escritorio y web. Barrido del fullset local de 859 cartuchos: ok-render 762 tras el resweep (ver Novedades; ok-render no es «jugable»).
- **Master System** — Z80 principal, VDP modo 4, scroll, sprites,
  alturas 192/224/240, IRQ de frame y de línea, PSG, **FM YM2413
  con sonido** (automático solo en juegos japoneses como en
  hardware, con selector Siempre/Nunca), efectos a mitad de
  línea, mappers Sega / Codemasters (detectado por firma) /
  Korean / MSX con selector manual, región automática PAL en
  juegos solo-Europa, RAM de cartucho persistente, 2 mandos,
  **paddle, light phaser y Sports Pad** con ratón/toque (desde la
  1.67 el Sports Pad es trackball en los 3 juegos oficiales y las
  **gafas 3D** se componen en anaglifo rojo/cian o lado a lado
  reteniendo el fotograma de cada ojo; ver Novedades), pausa y BIOS
  opcional (no se incluye ninguna). Barrido del fullset local de
  333 cartuchos en la 1.63: 315 ok-render, 0 negros, 0 corruptos
  (ver Novedades; ok-render no es «jugable»), rebarrido en la 1.64
  con el mismo resultado final y hash idéntico en 330/333.
- **Game Gear** — ventana 160×144, paleta de 12 bits, botón Start,
  estéreo PSG por canal, siempre NTSC 60 Hz; comparte el núcleo
  SMS. Desde la 1.64: registros VDP de encendido oficiales, mapper
  Codemasters completo, **modo SMS dentro de Game Gear** para los
  12 cartuchos SMS en carcasa Game Gear (imagen 256×192/224,
  Start = Pausa, sin FM, status «Game Gear modo SMS»), EEPROM
  93C46 de 128 bytes, RAM de Ernie Els (8K), SRAM de Nomo (256
  bytes) y base de datos propia por sha256 exacto (22 entradas).
  Barrido del fullset local de 373 cartuchos en la 1.64:
  ok-render 373/373 en el alcance del barrido, sin regresiones de
  categoría frente a la 1.63 (ver Novedades; ok-render no es
  «jugable al 100 %» y el cable link
  real entre dos consolas no está modelado: desde la 1.67 hay un
  loopback local de diagnóstico etiquetado, que no es 2 jugadores).
- **32X** — doble SH-2, SDRAM, framebuffer con paleta y prioridad, modos
  packed / direct / run-length, Auto Fill, PWM estéreo, DREQ/DMAC, FRT, WDT. Inventario de contrato
  completo en la 1.61 y ampliado en la 1.62 (ver Novedades). Desde la
  1.66: detección por cabecera SH-2 en `$3C0` saneada además de
  «SEGA 32X» en `$100` (también dentro de `.zip`/`.7z`, por el nombre
  interno), región automática que ya no fuerza PAL por serial `-50`
  en un 32X detectado, pull-up de TH en los puertos de mando, DMAC
  con TS/AR/DREQ por canal y registros VDP gateados por FM.
  Barrido del fullset local de 38 cartuchos en la 1.66: ok-render
  33/38, adaptador encendido en 38/38 (ver Novedades; ok-render no
  es «jugable» y no es el 100 %).
  Probado jugable con Star Wars Arcade, Pitfall, T-MEK, Shadow Squadron,
  Primal Rage, Kolibri, Knuckles' Chaotix, Virtua Racing Deluxe,
  Virtua Fighter, Doom (Europa, PAL), Metal Head (Japón/USA),
  Mortal Kombat II (Europa, ahora NTSC en automático como en
  hardware), NBA Jam Tournament Edition (World), Tempo retail
  (Japón/USA) y Darxide (Europa, PAL), estos dos últimos demostrados
  jugables en la muestra de la 1.65 y con hash idéntico en la 1.66.
  WWF Raw, World Series Baseball, Sangokushi IV y WWF WrestleMania
  salen del negro a menús/combate limpios; FIFA Soccer 96 llega a
  título, pantalla SELECT PASSCODE y menú limpio (cerrado sin
  parche en la 1.70: las filas de «B» eran el passcode por
  defecto, no corrupción; sin gameplay demostrado) y
  Spider-Man, que no estaba atascado: con Start en el momento
  correcto llega a ciudad 3D, menú START/OPTIONS y gameplay de
  lucha con HUD en dirigido (ver Novedades 1.68). Desde la 1.69
  **Motocross Championship es jugable en harness** (título, menú
  y carrera split-screen con HUD; acelera y cambia posición con
  input dirigido) y desde la 1.70 **Doom Resurrection también es
  jugable en harness** (menú vivo, partida en Area 1: avanzar,
  girar y disparar con diferencial frente a quedarse quieto;
  ver Novedades 1.70). **ISS Deluxe (Mega Drive) llega a menú y
  partido** Inglaterra–Francia con reloj desde la 1.70. Desde la
  1.71 **X-Men (proto, 32X) es jugable en harness** (título
  «Level 1 / Press start», gameplay Bishop nivel 1 con ninjas
  acercándose; semántica TRAPA del SH-2 corregida, sin quirk
  por ROM; ver Novedades 1.71).

- **Mega-CD / Sega-CD con BIOS HLE propia** — sub-CPU 68000 a
  12,5 MHz, PRG RAM 512 KiB, Word RAM 256 KiB (modos 2M/1M), puerta
  de comunicación, CDC/CDD, pistas CD-DA con fader, PCM Ricoh
  RF5C164 de 8 canales, temporizadores e interrupciones, ASIC
  gráfico de rotación/escala y de fuente, y backup RAM de 8 KiB.
  **Sin BIOS real**: el arranque IP/SP y las rutinas CDBIOS/BURAM se
  sintetizan en HLE propio, incluido el estado de puertos de mando
  que el BIOS deja al entregar el control (TH como salida,
  `ctrl=$40` en ambos puertos; desde la 1.66, necesario para que
  Silpheed, Popful Mail y Road Avenger vean Start, porque nunca
  configuran el registro de control). ASIC de sellos unificado (mapa/sello/
  repetición reales, traza con signo), Word RAM 2M/1M con vistas
  dot/cell fieles al manual y backup RAM en formato Sega `.brm`
  compatible (import/export en escritorio y web). Probado jugable
  en harness con Sonic CD (Europa), Final Fight CD (Japón y
  Europa), Shining Force CD (USA), Earthworm Jim Special Edition
  (Europa), Supreme Warrior (Europa, combinado Mega-CD+32X, con
  cambio de disco 1→2 en caliente), Road Avenger (USA, FMV/QTE),
  SoulStar, Batman Returns, Lunar Eternal Blue (USA), Snatcher
  (narración completa sin salto y voces PCM) y Keio Flying
  Squadron (película, título, atractivo con fondo y gameplay);
  Sonic CD incluye su fase especial jugable (ver límites).
  Escritorio acepta `.cue`+`.bin`/`.wav` (WAVE PCM de CD),
  `.iso` y `.chd` v5 (lector propio con FLAC para el audio); web acepta `.cue`+`.bin`/`.wav`,
  `.iso` y `.chd` v5 **por rangos** (el CHD no vive completo en
  memoria: caché cruda acotada a 8 MiB, ver límites).

![Sonic CD: título](md2win_1.51_soniccd_titulo.png)
![Sonic CD: Palmtree Panic](md2win_1.51_soniccd_palmtree.png)
![Sonic CD: gameplay con anillos](md2win_1.51_soniccd_gameplay.png)
![Sonic CD en web desde CHD: título](md2win_1.52_soniccd_web_titulo.png)
![Sonic CD en web desde CHD: gameplay](md2win_1.52_soniccd_web_chd.png)
![Sonic CD: opening FMV 1](md2win_1.53_soniccd_opening_1.png)
![Sonic CD: opening FMV 2](md2win_1.53_soniccd_opening_2.png)
![Sonic CD: opening FMV 3](md2win_1.53_soniccd_opening_3.png)

![Final Fight CD: gameplay](md2win_1.54_finalfight_gameplay.png)
![Shining Force CD: diálogo](md2win_1.54_shining_dialogo.png)
![Earthworm Jim: gameplay](md2win_1.54_ewj_gameplay.png)
![Supreme Warrior Mega-CD 32X: selección](md2win_1.54_supreme_seleccion.png)

![Shining Force CD: batalla controlable](md2win_1.55_shining_batalla.png)
![Supreme Warrior: gameplay del disco 2 tras cambiar de disco](md2win_1.55_supreme_disco2.png)
![Road Avenger: gameplay QTE con prompt de dirección](md2win_1.55_road_gameplay.png)
![Web: escenario girado 90° en pantalla completa](md2win_1.55_web_rotacion.png)

![SoulStar: gameplay con ASIC unificado](md2win_1.56_soulstar_gameplay.png)
![Batman Returns: conducción con ASIC](md2win_1.56_batman_conduccion.png)
![Lunar Eternal Blue: gameplay y guardado](md2win_1.56_lunar_gameplay.png)
![Web: botones de backup RAM Mega-CD](md2win_1.56_backup_web.png)

![Nueve juegos 32X en la 1.49](md2win_1.49_9_juegos_32x.png)

## Requisitos

### Escritorio (`md2win_3.31.pyw`)

- Python 3 con Tkinter (en Windows, el instalador oficial de python.org
  ya lo trae; el `.pyw` se abre sin consola).
- Un compilador C para construir el núcleo la primera vez: en Windows,
  MinGW/gcc o el compilador que el programa detecte; en Linux, `gcc`.
  El núcleo compilado se guarda en caché y solo se recompila cuando
  cambia la versión.
- Pillow es opcional: mejora escalados y shaders en escritorio.
- ROMs propias en `.md`, `.bin`, `.gen`, `.smd`, `.sms`, `.sg`, `.sc`, `.gg`, `.32x`
  o dentro de `.zip` o `.7z` (ver Novedades: `.rar` no soportado, con error claro); discos Mega-CD en `.cue`+`.bin`/`.wav` (los ficheros junto
  al `.cue`), `.iso` de datos o `.chd` v5, también dentro de
  `.zip`/`.7z` (se extrae a un temporal que se borra al cerrar). No se incluye ninguna ROM,
  disco ni BIOS: Mega-CD usa BIOS HLE propia.

### Web (`md2win_web_3.31.html`)

- Un solo HTML autocontenido con el mismo núcleo compilado a
  WebAssembly. Se abre en el móvil sin servidor.
- Navegador moderno con WebAssembly: Chrome/Android actual o Safari
  reciente en iPhone/iPad.
- Las ROMs se cargan desde el dispositivo y **no se suben a ningún
  sitio**; la biblioteca, los estados y los `.sav` viven en el
  almacenamiento local del navegador (IndexedDB/localStorage).
- Mega-CD web: elige el `.cue` y sus `.bin`/`.wav` a la vez, un `.iso` o
  un `.chd` v5 (cdlz/cdzl/cdfl, sin CHD padre); el disco no se
  guarda en la biblioteca por tamaño. El CHD se lee **por rangos**
  del fichero con caché cruda acotada a 8 MiB y prefetch, sin
  expandirlo a `.bin` ni cargarlo entero: con Sonic CD Europa
  (338 MB) el heap JS medido en Chromium baja de ~332 MB (1.54) a
  ~18 MB en gameplay. `.cue`+`.bin`/`.wav` e `.iso` siguen completos en
  memoria. En iPhone Safari falta la confirmación de Efren: un
  seek puede vivirse como una espera breve, no como un cuelgue.

## Cómo se usa

### Escritorio

1. Abre `md2win_3.31.pyw`. La primera vez compila el núcleo (unos
   segundos) y muestra la biblioteca retro.
2. Añade carpetas o ROMs desde **Archivo**. El programa detecta el
   sistema por extensión y cabecera, genera carátulas ejecutando cada
   juego y etiqueta cada cartucho: `MEGA DRIVE`, `MASTER SYSTEM`,
   `GAME GEAR`, `32X` o `MEGA-CD`.
3. Navega con flechas o ratón, busca con `Ctrl+F` o `/`, salta por
   letra pulsándola, marca favoritos con `Ctrl+C` y juega con `Intro`.
4. Filtra por sistema en **Biblioteca > Sistema**: Todos, Mega Drive,
   Master System, Game Gear, 32X o Mega-CD. Se combina con favoritos,
   colecciones manuales y búsqueda, con contadores por sistema.
5. Región en **Emulación > Región**: Automática / NTSC / PAL / **Japón** (desde la 1.65); la automática pone PAL si la cabecera dice EUROPE o el serial termina en `-50`, salvo en un 32X detectado por cabecera, donde el `-50` no fuerza PAL (Mortal Kombat II y Soulstar X arrancan NTSC; Darxide y Shadow Squadron siguen PAL). Un 32X se detecta también por su cabecera SH-2 aunque el archivo se llame `.bin` o venga dentro de `.zip`/`.7z`; una Mega Drive plana renombrada `.32x` sigue siendo Mega Drive exacta (región, SSF y SVP intactos). Para **Lock-On**, elige el cartucho superior en **Juego > Lock-On** y, para Knuckles en Sonic 2, aporta tu parche de 256 KB en **Juego > Lock-On: parche…** (sin parche avisa y carga Sonic & Knuckles solo; no se inventa ninguna ROM). En web, selecciona a la vez Sonic & Knuckles + cartucho superior (+ parche si es Sonic 2).
6. En Master System/Game Gear, **Emulación > Mapper SMS/GG** y
   **Emulación > FM SMS (YM2413)** quedan en automático salvo que
   quieras forzarlos, y en **Controles > Puerto 1/2** puedes poner
   **Paddle SMS**, **Light Phaser SMS** o **Sports Pad SMS**
   (ratón sobre la imagen; el paddle también con
   Izquierda/Derecha y el Sports Pad es un trackball: mover el
   ratón desplaza, clic = botón 1, la cruceta también empuja;
   signo/sensibilidad sin calibrar contra hardware). En
   **Vídeo > Gafas 3D SMS** eliges anaglifo rojo/cian o lado a
   lado para los 8 juegos 3D, y en **Controles** el cable link
   GG tiene un loopback local de diagnóstico (apagado por
   defecto; no es 2 jugadores). La región automática
   pone PAL en juegos solo-Europa. Un Game Gear en **modo SMS**
   (p. ej. Castle of Illusion) se sigue clasificando Game Gear, se
   ve a pantalla completa 256×192/224 en aspecto 4:3, el status
   dice «Game Gear modo SMS» y la tecla Start actúa como Pausa.
7. En un juego Mega-CD/Mega-CD 32X, **Juego > Cambiar disco
   Mega-CD…** cambia el disco en caliente cuando el juego lo pide
   (p. ej. Supreme Warrior disco 1→2), sin reiniciar ni perder la
   partida/backup RAM. **Juego > Exportar/Importar backup RAM
   Mega-CD** guarda o carga la backup interna como `.brm` Sega
   (también acepta `.sav` MCD1 de versiones anteriores, que
   convierte); tras importar, reinicia el juego para que la lea.

### Web

1. Abre `md2win_web_3.31.html` en el navegador del móvil.
2. Toca **ROM** y elige el archivo (también `.zip` y `.7z`; `.rar` da error claro pidiendo convertir a `.zip`/`.7z`). Para Mega-CD
   elige el `.cue` y sus `.bin`/`.wav` a la vez, un `.iso`/`.chd` suelto o
   el `.zip`/`.7z` que contenga el disco. El juego arranca primero y
   se guarda en la biblioteca del navegador en segundo plano (los
   discos no, por tamaño).
3. Controles táctiles según sistema: Mega Drive/32X completos con
   X/Y/Z/Mode; Master System 1/2/PAUSA; Game Gear 1/2/START (en
   modo SMS el botón pasa a **PAUSA** y el status dice «Game Gear
   modo SMS»). En SMS/Game Gear hay selectores de mapper y FM
   persistentes y puertos Paddle/Light Phaser/Sports Pad con
   puntero táctil o de ratón (arrastrar sobre la pantalla mueve
   el trackball), más selectores de gafas 3D SMS
   (anaglifo/SBS) y de cable link GG en loopback local.
4. Si el sonido no arranca, toca el botón 🔊: Safari exige un gesto
   para desbloquear el audio.
5. Con un disco Mega-CD cargado aparecen **Cambiar disco** para el
   cambio en caliente y **💾 Backup RAM** / **📥 Importar backup**
   para exportar/importar la backup interna `.brm` Sega (también
   acepta `.sav` MCD1 anterior; tras importar, reinicia el juego). El botón **⟳ Girar** entra en pantalla
   completa (o vista ampliada en iPhone Safari) girando todo el
   escenario 0°→90°→180°→270°, con el pad táctil girado con él;
   el giro se recuerda para la próxima vez. En **horizontal**
   los controles táctiles son desde la 1.70 más pequeños y
   semitransparentes, con **START/MODE en las esquinas** sobre
   cruceta y botones (el centro de la pantalla queda libre), y
   el botón flotante **🎮 Ocultar/Mostrar** (o la casilla
   «Controles táctiles» de Ajustes) los quita y los devuelve
   sin perder la partida; al ocultar se sueltan los dedos
   seguidos para que ningún botón quede pegado.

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
Gear: botón 1 = B, botón 2 = C, Start = Start; en un Game Gear en
modo SMS, Start actúa como Pausa (NMI), como en el hardware. Con Paddle SMS,
Light Phaser SMS o Sports Pad SMS en un puerto (Controles >
Puerto 1/2), la mira, la pala o el trackball siguen al ratón
sobre la imagen (en web, al toque arrastrando); el paddle
también se mueve con Izquierda/Derecha si el ratón está fuera
de la pantalla y la cruceta también empuja el Sports Pad.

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
  velocidad 25–200 %, captura, trucos, buscador de trucos en RAM,
  **Cambiar disco Mega-CD…**, **Exportar/Importar backup RAM
  Mega-CD** y **Exportar/Importar cartucho RAM Mega-CD**
  (solo en juego Mega-CD/Mega-CD 32X) y **Cartucho RAM
  Mega-CD insertado** (1.78, siempre disponible para
  preajustarlo; insertado por defecto, ajuste guardado).
- **Biblioteca**: sistema, favoritos, colecciones, orden, carátulas
  (manual, imagen junto a la ROM o fotograma del juego; regenerar
  todas), ocultar juegos.
- **Vídeo**: escala, pantalla completa, aspecto PAR CRT / 4:3 / píxel
  cuadrado, entrelazado doble (CRT / Nítido / Promedio), overscan,
  **Gafas 3D SMS** (apagadas / anaglifo rojo-cian / lado a lado) y
  shaders/filtros.
- **Audio**: volumen general, ganancias FM/PSG y filtro Model 1.
- **Controles**: teclado y mando USB, puertos (Mando / Mega Mouse /
  Menacer / Justifier / Paddle SMS / Light Phaser SMS / Sports
  Pad SMS), cable link GG en loopback local (diagnóstico, no es
  2 jugadores) y multitap Team Player / EA 4-Way / J-Cart.
- **Emulación**: región, mando de 3/6 botones, runahead de 1 fotograma,
  overclock 68K ×1/×1.5/×2/×3, límite de sprites por línea, TMSS,
  Lock-On, BIOS Master System, **Mapper SMS/GG** (Auto firma /
  Sega / Codemasters / Korean / MSX), **FM SMS (YM2413)** (Auto
  Japón / Siempre / Nunca) y submenú Avanzado (visor VDP/memoria,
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
  **Los estados anteriores a la 1.65 son incompatibles**: la cabecera nueva lleva identidad de la ROM; un estado de otra ROM o de una versión anterior se rechaza con mensaje claro sin tocar la máquina en curso (ruptura declarada en 1.65). la SRAM/EEPROM (`.sav`) sí persiste.
  **Desde la 1.68 los estados 32X y Mega-CD 32X de la 1.67 o
  anteriores también se rechazan** (el payload crece con el
  estado de la caché SH-2 real, que viaja guardado/restaurado
  en los estados nuevos; probado ida y vuelta y rechazo del
  estado 1.67 sin tocar la máquina). Los estados Mega Drive,
  Mega-CD sin 32X y SMS/Game Gear no cambian de formato.
  **Desde la 1.69 los estados 32X y Mega-CD 32X de la 1.68 o
  anteriores también se rechazan** (el payload crece con el
  estado SCI cruzado y el retardo de firmware pendiente, que
  viajan guardados/restaurados; probado ida y vuelta y rechazo
  del estado 1.68 con mensaje claro). **La 1.70 no cambia el
  formato de estado**: un estado 32X de la 1.69 carga en la
  1.70 y al revés, y el de Mega Drive también (el contador
  HINT ya viajaba guardado); probado ida y vuelta en ambas
  direcciones y en ISS Deluxe. **La 1.71 tampoco cambia el
  formato de estado** (solo cambia el vector de TRAPA):
  estado 32X de la 1.70 carga en la 1.71 y al revés, probado
  ida y vuelta.
  **Desde la 1.79 el payload Mega Drive/SVP/32X/Mega-CD
  crece 320 B** (la caché SAT del VDP viaja en el estado);
  los estados anteriores con ese layout **siguen cargando**
  en la 1.79 reconstruyendo la caché desde la SAT en VRAM
  (exacto salvo desincronización deliberada al guardar, caso
  Bloodlines), y los estados nuevos no cargan en núcleos
  viejos. SMS/Game Gear no cambian.
  **La 1.82 no cambia el formato de estado** y arregla el
  envoltorio de escritorio, que rechazaba estados de versiones
  anteriores solo porque cambiaba el hash de fuentes del
  núcleo: ahora un estado compatible de una versión anterior
  (probado 1.80 y 1.81) carga en la 1.82 como ya hacía en la
  web, y quien rechaza es el núcleo por formato/ROM. Al revés
  no: una 1.81 sin el arreglo sigue rechazando estados de la
  1.82. Un estado dañado del camino Mega Drive se sanea al
  cargar en vez de tumbar el programa. **La 1.83 extiende ese
  saneo a los sub-estados SMS/Game Gear, 32X, Mega-CD
  (también Mega-CD 32X) y SVP**, sin cambio de formato.
  **La 1.86/1.87 restaura el layout de estado Mega-CD de la
  1.84** (la 1.85 desplazó campos +4 B al añadir el modo
  de subcode): un estado Mega-CD de la 1.84 carga en la
  1.86 y al revés, probado ida y vuelta; **un estado
  Mega-CD guardado con la 1.85 no es compatible** y puede
  congelar el juego al cargarlo, hay que volver a guardar
  (ver Novedades de la 1.86 y la 1.87).
  Una Mega Drive plana cargada como `.32x` lleva payload Mars en
  su estado (tamaño distinto del de la misma ROM como Mega Drive).
  En SMS/Game Gear el estado es v6 desde la 1.67 (acepta v5/v4/v3
  validando sistema/región/mapper y v2 por sistema; un estado
  incompatible se rechaza, no se carga corrupto), el backup es por
  juego (EEPROM Game Gear 128 bytes, Ernie 8K, Nomo 256 bytes,
  resto 32K, con migración del `.sav` legado de 32K) y ya no se
  crea un `.sav` vacío todo-$FF en juegos sin memoria de cartucho.
- SRAM y EEPROM se guardan junto a la ROM o en caché, y viajan en la
  copia de seguridad. La backup RAM Mega-CD se guarda en formato
  Sega `.brm` de 8 KiB (compatible con otros emuladores); los
  `.sav` MCD1 de versiones anteriores se convierten solos.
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

- No es 100 % idéntico al hardware. Lo que queda, dicho claro:
  - **YM2413**: notas, volumenes y envolventes siguen el manual de
    Yamaha, pero los 15 instrumentos preset son timbres diseñados en
    casa a partir de su descripción, no la ROM del chip: la música FM
    suena con el timbre aproximado, no idéntico. El modo ritmo es
    simplificado (BD/TOM por seno con caída de tono, resto por ruido). El DAC multiplexado a 49716 Hz no se modela: la 1.79 trae un A/B con retención para el oído de Efren, sin parche hasta su veredicto.
  - **Audio YM2612** sin calibración contra una consola real concreta:
    PSG a −11,0 dB frente a un canal FM pleno (entre las escalas
    públicas −11,8 y −9,5 dB) y paso bajo de un polo a ~3,4 kHz tipo
    Model 1. Defendible con documentación, no medido en hardware.
  - **Caché SH-2 (32X) real desde la 1.68**: 4 KB, 4 vías × 64
    entradas × 16 B, write-through sin write-allocate, CCR
    CE/ID/OD/TW/CP/WAY, purga asociativa y array de
    direcciones/datos como almacenamiento de líneas, limpia en
    arranque/reset y guardada en los estados. Límites: el
    reemplazo es invalida-primero + edad saturada, no el
    pseudo-LRU exacto de 6 bits del SH7604 (quedó fuera sin
    batería completa), y no hay coste de ciclos por miss, así
    que los bucles de retardo calibrados para misses siguen
    acabando antes que en hardware. Un juego que comparta
    flags en SDRAM sin purgar ni acceso cache-through puede
    colgarse ahora como en hardware: la batería de nueve no
    cubre el fullset. Desde la 1.70 **TAS.B bypassa la caché**
    como en el SH7604 (semáforo multiprocesador; era la causa
    del menú congelado de Doom Resurrection).
  - **Timing 32X aproximado**: sin wait states ni contención de bus
    (toda instrucción SH-2 = 1 ciclo salvo excepción/IRQ), DMA auto
    instantáneo sin robo de ciclos, DREQ sin cadencia de bus, PWM
    DREQ1 por sondeo y FEN aproximado (bit1 = 1 en H/VBlank; el
    modelo «denegado solo durante fill/refresh» no está modelado y
    cambiarlo sin refresh colgaría Metal Head, que sondea FEN=1).
    PEN (bit13) sí sigue el manual desde la 1.62: 1 solo en
    H/VBlank o modo directo. El barrido de 38 cartuchos de la 1.66
    y los cuatro combinados Mega-CD 32X funcionan en lo declarado
    en Novedades; un título que sincronice por timing
    puede divergir.
  - **WDT 32X sin reset real** (pone WOVF y para el contador; la CPU
    sigue) y **firmware SH-2 HLE** desde cabecera + M_OK/S_OK sin
    funciones de firmware: juegos que llamen esas funciones o lean
    la boot ROM no están ejercitados. FRT sin input capture (ICF).
    Desde la 1.69 el arranque de cartucho modela un **tiempo de
    firmware** antes de entregar M_OK/S_OK y saltar al usuario
    (300 000 ciclos SH-2, ~13 ms; no es una constante de hardware
    medida, es el orden del trabajo de firmware —seguridad, test
    SDRAM, checksum, copia— sobre el umbral probado de
    100k–200k ciclos; el arranque Mega-CD 32X por `_CD_` no se
    retarda) y el **SCI cruzado** master↔slave con IRQ de
    recepción (nivel IPRB, vector VCRA; tiempo de transmisión
    escalado por BRR/SMR sin el divisor exacto de reloj del
    SH7604 y sin IRQ TXI/TEI/ERI ni DMA por RXI/TXI). El DMA
    DREQ-PWM avanza por espacio libre del FIFO PWM según destino
    L/R/mono desde la 1.69.
    Rama en delay slot: solo la regla de retorno rts/rte está
    probada con juegos (Surgical); el resto es comportamiento
    deducido del que dependen Chaotix/VR Deluxe, no tocar sin muestra.
  - **Master System/Game Gear tras los barridos 1.63/1.64**:
    «ok-render» (SMS 315/333; Game Gear 373/373 en el alcance del
    barrido) es renderizar y moverse/sonar con guiones de input de
    1800/3600 fotogramas, no jugabilidad completa ni gameplay largo
    probado de cada título. En SMS quedan 16 menús estáticos que el
    input genérico no navega (dirigidos 3600f en la 1.67:
    8 progresan a gameplay/escena y 8 quedan en menú/nombre con
    ese guión, sin patrón de núcleo; ninguno negro ni colgado) y
    2 homebrew silenciosos (Digger Chan y Pong Master 4k) que no
    deben sonar: 0 escrituras PSG y sin OUT a PSG en la ROM. La fase intra-línea de
    IRQ/contador/H es una calibración con los juegos (retardo IRQ
    de 1 instrucción, fase −1, apertura phaser ±8 líneas,
    `H=22+x/2`), no una medida en hardware: un título que
    sincronice por el ciclo exacto puede divergir. El punto de
    corte mid-line sigue aproximado (granularidad de instrucción).
    **Sports Pad y gafas 3D están modelados desde la 1.67**
    (ver Novedades), pero el signo/sensibilidad del trackball no
    están calibrados contra hardware ni con el ratón real de
    Efren, y dos Sports Pads a la vez en partido 2P no están
    probados. El **cable link real entre dos Game Gear sigue sin
    modelar**: lo que hay es un loopback local etiquetado (la
    consola se escucha a sí misma) que hace reaccionar a los
    juegos pero no es 2 jugadores; el diseño honesto sería dos
    instancias puenteadas por el frontend. Paddle y phaser
    están probados en harness, falta el veredicto con
    ratón/toque reales de Efren. La base de datos Game Gear de la
    1.64 caza solo **sha256 exactos** (22 entradas): otras
    revisiones o regiones de modo SMS/Codemasters/EEPROM no entran
    automáticamente. **Guardar en ruta real y continuar en proceso nuevo sí está
    probado desde la 1.67** en los 3 EEPROM y en Nomo (crear
    pennant, backup de 48 bytes no-$FF, CONTINUE llega a
    standings/selección; control sin backup no continúa); no está
    ejercitado guardar tras jugar un partido ni el EDIT completo.
    La variante EEPROM
    sin CS no está modelada y su DO listo es instantáneo. El quirk
    de Shining Final Conflict [T-Eng] es de hack de traducción, no
    de hardware, y sin Start sigue en negro en el guion genérico.
    Korean/MSX/Janggun no tienen autodetección fiable (selector
    manual) y la región/FM automáticos dependen en parte del
    nombre del fichero. Falta el veredicto de Efren en Windows e
    iPhone de esta versión.
  - **Base de datos de ROMs** pequeña y por título: cubre los casos
    documentados que se conocen (EEPROM, región PAL de los J-Cart,
    mando de 3 botones), no todos los cartuchos que existen. NBA Jam
    original sigue sin EEPROM: su cableado de lectura no está
    confirmado con la misma solidez que el resto.
- **Mega Drive tras el barrido 1.65**: ok-render 762/859 es renderizar/moverse/sonar con guiones de 1800 fotogramas, no jugabilidad completa de cada título. Quedan, declarados: Winter Challenge cerrado sin parche en la 1.67 (el RMS a la mitad era divergencia de escena del guión genérico, no nivel de audio; ojo, es Winter Challenge y no Olympic Winter Games; el veredicto de escucha real sigue siendo de Efren), ISS Deluxe desbloqueado en la 1.70 por la fase HINT/V (menú y partido Inglaterra–Francia con reloj en harness, con y sin multitap; los paneles del título son un bitmap foto con dither tal como se descomprime, sin corrupción del núcleo), Gauntlet 4 cerrado sin parche (el negro del input genérico es la transición del attract; menú/select-player/LEVEL 1 renderizan), Super Skidmarks con el registro limpio desde la 1.67 (plano inválido 64×128), Wonder Library en negro (espera Mega-CD, esperable/parcial), Mode 4 de VDP diferido, mapper del multicart Golden `$89000` no implementado (volcado truncado de 256 KB) y open bus como palabra en PC (aproximación probada, no prefetch real). `.7z` con contraseña AES, PPMd/BCJ2/BZip2 o multivolumen no se abre (error claro); desde la 1.89 un disco Mega-CD dentro de `.zip`/`.7z` sí se abre en web y escritorio (en 7z manda el tope de 128 MB por bloque; `.chd` dentro de archivo sigue la misma ruta pero no se discriminó con CHD sintético); `.rar` no se abre (ver Novedades). Falta el veredicto de Efren en Windows e iPhone y con un `.7z` real creado por él.
- **32X tras el barrido 1.66**: ok-render 33/38 es renderizar/
  moverse/sonar con guiones de 1800 fotogramas más dirigidos, no
  jugabilidad completa de cada título ni el 100 %. En la 1.77
  **After Burner Complete** ya no se congela al pulsar B
  repetido en movimiento en harness (60 s de gameplay hasta la
  fase 2, marcador 249540; ver Novedades), además del título
  completo y START/OPTIONS con contorno de la 1.76;
  **Soulstar X** (proto) sigue a gameplay con HUD completo.
  **X-Men (proto) es jugable en harness desde la 1.71** (TRAPA
  #imm = vector directo, semántica SH-2; sin quirk ROMDB),
  **FIFA Soccer 96 quedó cerrado sin parche en la 1.70**,
  **Doom Resurrection es jugable en harness desde la 1.70**
  (TAS.B cache-through) y Motocross desde la 1.69. Spider-Man
  no estaba atascado (dirigido 1.68). NBA Jam Tournament
  Edition con título limpio y negro a 1800 fotogramas en el
  dirigido con input (como en la 1.65) y negros tardíos en
  ruta genérica larga de World Series Baseball y Sangokushi
  IV (limpios en dirigido). **El desbloqueo 32X sigue en
  curso, no cerrado** y no se promete el 100 % del fullset ni
  que After Burner esté verificado entero: lo probado es
  título, cockpit, fase 1 y 60 s con B repetido hasta la
  fase 2 en harness, pendiente tu veredicto en
  Windows/iPhone (en especial pulsar B en movimiento en tu
  máquina). Los estados 32X/Mega-CD 32X anteriores cargan en la
  1.79 (payload +320 B por la caché SAT, con reconstrucción
  desde VRAM; ver Estados); los de 1.74 o anteriores siguen
  rechazados. Tempo (Japan/USA) y Darxide (Europe) los
  probó Efren el 2026-12-19 y van bien: el negro breve de
  Tempo en ruta genérica es artefacto de ruta, cerrado sin
  parche; Darxide se ralentizaba un poco en algunos
  momentos en su equipo; la 1.80 ataca la causa general
  (caché SH-2 más barata y sondeo COMM) y la 1.90 mete el
  candidato exacto descartado en la 1.89 (ver Novedades),
  pendiente su medida en su equipo. Los estados 32X de la
  1.79 cargan en la 1.80 y al revés (sin cambio de
  formato; con el salto de sondeo las edades de caché
  guardadas pueden diferir). Los estados SMS/Game Gear
  v5 de 1.65/1.66 vuelven a cargar en la 1.77 (escritorio y
  web); los demás sistemas siguen exigiendo tamaño exacto.
- **Coloco DX no es jugable**: a su volcado le falta el OTP del
  cartucho (56 bytes del sector seguro de la flash, fuera del espacio
  ROM). Sin un OTP de un cartucho real en el `.sav` el juego no puede
  descifrar su driver de guardado; ahora el programa avisa de ello en
  vez de fallar en silencio. No se inventa el dato.
- **B.O.B.**: Efren observó el 2026-12-16 que ya parece funcionar bien
  gráficamente. Queda como regresión visual (captura de la 1.50 sin
  franjas); el antiguo parpadeo de puerta de un fotograma nunca se
  reprodujo en local y no se afirma causa ni arreglo probado.
- **Mega-CD HLE es parcial por diseño.** Sin BIOS real, la
  compatibilidad depende de que el juego use las rutinas CDBIOS/
  BURAM sintetizadas y no llame rutinas bajas de la BIOS principal
  no cubiertas. Probados jugables en harness: Sonic CD (Europa,
  opening FMV completo y Palmtree Panic; la fase especial jugable desde 1.57), Final Fight CD (Japón y Europa),
  Shining Force CD (USA, batalla controlable y continuar desde
  backup convertido), Earthworm Jim Special Edition (Europa),
  Supreme Warrior (Europa, Mega-CD 32X, disco 1→2), Road Avenger
  (USA, intro FMV y QTE), SoulStar, Batman Returns y Lunar
  Eternal Blue (USA, continuar y menú de guardado; su ISO de prueba está
  truncado y pueden faltar voces PCM tardías), **Snatcher**
  (narración completa sin salto hasta Junker HQ y voces PCM
  verificadas en TALK; no probado el resto del Act 1) y
  **Keio Flying Squadron** (película con imagen, título
  completo, atractivo con fondo, Start y gameplay con
  disparo/score/Continue y cutscene tras Start Game con paleta
  natural desde 1.58) y **Corpse Killer (Europa, Mega-CD 32X)**
  desde la 1.62 (menú y gameplay AIRSTRIP con cruceta y disparo;
  ojo: el mando que lee es el del **puerto 2**, porque en el puerto 1
  espera la pistola — dispositivos `JG` en su cabecera —, así que
  con el mando principal en el puerto 1, o el pad táctil web,
  parecerá que no responde en el menú). Otros juegos
  pueden fallar en FMV, ASIC (stamp síncrono con timing/GRON
  modelado, sin contención Word RAM), PCM o backup. El seek
  CD-DA es un modelo HLE aproximado (base ~37 ms + distancia). La backup RAM interna es formato Sega `.brm`
  compatible, los MCD1 anteriores se convierten solos y desde
  1.58 hay cartucho RAM de 128 KiB siempre insertado con
  import/export `.brm` (sin interruptor para quitarlo; los
  juegos que lo sondean cambian de pantalla como con el
  cartucho real). Los backups viejos de Shining truncados no
  se recuperan. Los estados Mega-CD anteriores a 1.58 son
  incompatibles (el cartucho viaja en el estado y el tamaño
  cambia: se rechazan, no se cargan corruptos); desde 1.58
  cada estado registra el disco insertado y al cargar con
  otro disco avisa y pide el correcto antes de tocar nada. Cambiar el disco a mitad de un streaming sin que el
  juego lo pida puede dejarlo esperando datos que ya no vienen.
  CHD: solo v5 con codecs cdlz/cdzl/cdfl y sin CHD padre; el ECC
  de los sectores de datos no se regenera (el juego no lo
  necesita). Web: el CHD va por rangos con caché de 8 MiB (heap
  ~18 MB con Sonic CD en Chromium) y `.cue`+`.bin`/`.iso` siguen
  completos en memoria; falta el veredicto en el iPhone de Efren.
- Web: el multitap táctil de 4 jugadores a la vez en un móvil no es
  viable; el pad táctil se asigna a un jugador y los demás van por
  gamepad Bluetooth/USB o teclado. El visor web es de memoria/CPU
  (sin tiles/paletas/sprites como el de escritorio).
- El rendimiento 32X está medido solo en máquina compartida
  contendida. La 1.80 baja Darxide PAL de 27,82 a
  20,90 ms CPU/fotograma y Tempo de 20,34 a 18,90 en ruta
  genérica de 1800 fotogramas (hash/RMS/estado idénticos) y
  la 1.90, en segmento de gameplay A/B, Darxide de 21,876 a
  19,067 ms CPU/fotograma (−12,8 %, bajo el presupuesto PAL
  de 20 ms en ese segmento y en esa máquina) y Chaotix
  −7,7 %, con hash/RMS/estado idénticos; Tempo mejora
  marginal en las medidas de ese día con la máquina cargada.
  Son cifras relativas, no del equipo de Efren: falta su
  medida en Windows e iPhone y no se afirman 60/50 fps en
  su equipo. El shader
  CRT de escritorio baja su etapa de pantalla de ~8,4 a ~6,3 ms a
  960×672 en esa misma máquina; a pantalla completa grande puede
  seguir capando en equipos lentos.


## Novedades de la 3.33 — Web centrada en iPhone

En las capturas de Efren la web salía pegada a la
izquierda con franja negra a la derecha: Safari
ensanchaba el layout por encima del ancho visible.
Ahora html/body/cabecera/escenario/biblioteca ocupan
el 100% sin desbordar, el canvas usa % en vez de vw
y buscador/botones pueden encoger (min-width:0).
Sin cambio de núcleo ni de escritorio salvo versión.

![Web 3.33 en Chromium móvil](md2win_3.33_web_movil.png)

## Novedades de la 3.32 — Estudio fullset Mega Drive: regresiones BUSACK/CRAM, Columns III y EA

Paquete del estudio del fullset Mega Drive contra la
3.31 (859 títulos, tres frentes): las cuatro regresiones
ok→negro desde la 1.65 quedan diagnosticadas por bisect
y corregidas con causa general probada, Columns III
arranca con su Team Player en el puerto correcto, el
autodetect EA reconoce los títulos con apóstrofo que ya
sondeaban el adaptador, y el guardado EA no declarado en
cabecera por fin persiste. Sin parches por juego en el
núcleo salvo las listas de detección ya existentes, sin
código de otros emuladores y sin subir ROMs. Entrega
local, sin subir: pendiente aprobación fresca para
GitHub/Pages.

![Web 3.32 en Chromium móvil](md2win_3.32_web_movil.png)

### BUSACK: 105 corriendo, 420 en reset

- Bugs Bunny in Double Trouble, Olympic Winter Games y
  Rock n' Roll Racing pasaron de ok-render en la 1.65 a
  negro en la 3.31; el bisect los sitúa en la 3.27, cuyo
  único cambio Mega Drive fue el retardo fijo de 420
  relojes master para que BUSACK siguiera a BUSREQ.
- Los tres exigen la concesión ya en la primera lectura
  tras pedir el bus: Bugs Bunny salta a mitad de su
  `btst` si no está concedido, Olympic empuja SR en cada
  vuelta del sondeo sin desapilar (su `rts` salta a
  basura) y Rock n' Roll Racing cambiaba de fase hasta
  negro con input. En hardware el Z80 cede el bus al
  final de su ciclo máquina en curso, no de la
  instrucción entera: unos 7 estados Z80 como máximo.
- Con el Z80 en reset la concesión tarda más pero
  llega: Sonic CD, Lunar, Shining Force CD, Snatcher y
  Keio piden el bus con el reset afirmado y sondean
  hasta leer 0 antes de soltarlo (traza), mientras
  Terminator Europe pide el bus en reset y lee a los
  238 relojes esperando bit8=1 (sondeo invertido).
  Conceder a los 105 también en reset dejaba Terminator
  en negro, y no conceder nunca en reset dejaba en
  negro a los otros cinco.
- Ahora: retardo de 105 relojes master con el Z80
  corriendo y 420 en reset. Los tres juegos vuelven a
  sus valores de la 1.65 (nb 75,03 / 99,32 / 62,78 en
  la ruta del barrido), Terminator sigue llegando a
  gameplay y la batería Mega-CD pasa entera. El
  retardo sigue siendo fijo, no el resto exacto del
  ciclo máquina en curso.

### DMA a CRAM: el aborto es al cruzar el fin de paleta

- Frogger pasó de ok-render en la 1.65 a negro con
  audio en la 3.31; el bisect lo sitúa en la 1.78, que
  añadió el aborto del DMA a CRAM al pasar la dirección
  de $7F (Batman & Robin corrompe la paleta si envuelve).
- Frogger manda su DMA de paleta con dirección $8000 y
  las 64 entradas exactas: los bits altos de la
  dirección se ignoran para CRAM, pero comparar la
  dirección completa > $7F abortaba todo el DMA y la
  paleta quedaba negra.
- Ahora el aborto salta cuando la dirección cruza el
  fin de la paleta en sus bits bajos, que es el caso de
  Batman & Robin; Frogger vuelve a nb 54,24, el valor
  de la 1.65, y Batman & Robin sigue renderizando.

### Columns III y autodetect EA

- Columns III espera el Team Player en el puerto 2 con
  mando normal en el 1; el automático por el campo
  «4» de la cabecera lo ponía en el puerto 1 y salía
  negro. Ahora el automático lo pone en el puerto 2
  (escritorio y web; el menú manual sigue mandando) y
  arranca igual que sin multitap, con jugadores extra.
- NHL Hockey '94, NHL '95, NHL '96 y FIFA: Road to
  World Cup 98 ya sondeaban el EA 4-Way Play (escriben
  $7C en el puerto 2, traza en el fullset), pero el
  autodetect por título no los reconocía por el
  apóstrofo/formato y quedaban sin multitap. Ahora se
  reconocen; con EA activo entran en su ciclo de
  selección de jugador como NHL 97/98.
- NHL 96, que en el estudio quedaba parcial (sprites
  sobre negro en ruta larga), llega a gameplay en esa
  misma ruta con el EA activo y su guardado presente.

### Guardado EA no declarado en cabecera

- Varios deportivos EA leen/escriben su guardado en el
  carril impar $200001-$20FFFF igual que sus hermanos
  con «RA» en cabecera (NHL 94/97, FIFA 98 lo declaran),
  pero su cabecera no lo declara y el guardado se
  perdía: lectura $FF y escrituras a ninguna parte.
  FIFA Soccer '97 incluso prueba la SRAM escribiendo
  $55 y releyendo.
- Con acceso probado por traza se mapea esa SRAM en
  NHL '96, Madden NFL 98, NHL 98, FIFA Soccer '97,
  NBA Live '98, College Football USA '96 y PGA Tour
  Golf (32 KB, carril impar, sin cambio de formato de
  estado; el `.sav` de esos títulos pasa a existir).
  Ciclo guardar→recargar verificado en Madden NFL 98,
  NHL 98, NHL 96 y FIFA Soccer '97.

### Región: bit1 (Japón PAL) ya no se ignora

- El código hexadecimal de región usa el bit1 para
  Japón PAL y el parseo lo ignoraba: un cartucho solo
  «2» caía a EE. UU. NTSC. Ahora es PAL con registro de
  versión de Japón PAL ($60). Ningún título del fullset
  local usa «2» solo (sí «A»/«B», que no cambian), así
  que es corrección latente probada con cabecera
  sintética, no arreglo de un juego concreto.

### Regresiones de la 3.32

- Barrido de afectados y controles (61 títulos EA/TP/
  J-Cart/regresiones/congelados, rutas input y menu de
  1800 fotogramas) más muestra aleatoria de 60: los
  únicos cambios de nb input >2 frente a la 3.31 son
  los cinco arreglados (Bugs Bunny, Frogger, Olympic
  Winter Games, Rock n' Roll Racing y Columns III, de
  0 a 54-99), Double Dragon 2 (logo SEGA a negro, sigue
  congelado) y Super Skidmarks (100 a 95,8, fase).
  Muestra: diferencia máxima 1,1.
- MD12 contra la 3.31: 11/12 con la misma captura
  (B.O.B. difiere en 1 píxel, fase BUSACK), RMS a
  menos del 1 %. 32X 9/9 completos en ambas, RMS a
  menos del 1 % (hashes de fase distintos en 5).
- Batería Mega-CD 28/28 con exit 0; nonblack final
  idéntico a la 3.31 salvo Fahrenheit y Shining
  Control (fase), RMS cercano en los 28. Terminator
  Europe llega a gameplay en su ruta de 4800.
- Autoprueba del `.pyw` entregado OK; web en Chromium
  móvil 390x844 con Coffee Crisis, título 3.32 y 0
  errores. Región sintética «2» a PAL y controles
  «3»/«A»/«B»/«6» sin cambio.

### Límites honestos

Siguen sin funcionar de verdad, sin causa general
probada en este estudio y sin tocar: Buck Rogers
(ruido diagonal), Double Dragon 2 (J) (congelado, ahora negro en vez de logo SEGA),
Joe & Mac (título estático), Spider-Man vs The Kingpin
(ciudad estática; con la ruta de menú ahora avanza a
negro en vez de quedarse en la ciudad), Davis Cup
World Tour Tennis 2 beta (PRESS START estático) y
Wonder Library (sin su CD-ROM, esperable). No hay
doble Team Player (jugadores 5-8 imposibles en los de
8), el HLE de Mega-CD sigue parcial sin promesa de
full-set Sega CD/32X ni de fluidez Windows/iPhone,
cue MP3/OGG y `.rar` dan error claro, Drive sin
claves, Coloco DX sin OTP real y YM2612 sin
calibración contra consola real.

## Novedades de la 3.31 — FDRSET master cancela el fade; `.sg`/`.sc` como Master System

Paquete pequeño con solo los candidatos probados del
estudio final posterior a la 3.30, sin frentes nuevos:
una semántica HLE de sonido (`megacd.c`, sin cambio de
formato de estado), detección de dos extensiones en
escritorio y web, y corrección de referencias
documentales obsoletas. No se ha tocado la ventana de
congelado del opening de Sonic CD USA (causa interna no
probada: sigue declarada como en la 3.30, con su ruta
válida), ni se han añadido cue MP3/OGG ni opciones
especulativas. No es promesa de full-set Sega CD/32X:
el HLE sigue siendo parcial. Entrega local, sin subir:
pendiente aprobación fresca para GitHub/Pages.

![Web 3.31 en Chromium móvil](md2win_3.31_web_movil.png)

### Mega-CD: todo FDRSET cancela un FDRCHG en curso

- La semántica pública de la BIOS (changelog de
  ClownMDEmu 1.4.0.2: «FDRSET no cancelaba un FDRCHG en
  curso», sin distinguir forma) dice que fijar el
  volumen del fader cancela el fade en curso. En md2win
  la forma volumen ya lo hacía, pero la forma master
  (bit15) dejaba seguir el fade hasta su objetivo por
  un invariante deducido localmente, no por manual.
- Discriminante sintético propio (IP/SP sin ROM
  comercial): FDRCHG a objetivo 0 y después FDRSET
  master `$8400`; en la 3.30 el volumen CDBSTAT caía
  `$3F8→$398→$2D0→$1A0` en los fotogramas 0/10/30/60,
  y en la 3.31 queda constante en `$400`, igual que el
  control FDRSET volumen. Fijar el master no cambia el
  volumen: solo congela el objetivo en el volumen
  actual. Impacto: solo audio (un fade que debía parar
  al fijar el master ya no sigue); ningún negro conocido
  lo exigía y no se afirma como arreglo de un juego
  concreto. Semántica adoptada, no probada en hardware.

### `.sg` y `.sc` se detectan como Master System

- Las extensiones SG-1000 (`.sg`) y SC-3000 (`.sc`) no
  estaban en las listas de ROM: forzadas, se
  clasificaban como Mega Drive. Ahora se detectan como
  sistema Master System en escritorio y web, también
  dentro de `.zip`/`.7z` y en el escaneo de biblioteca,
  y el núcleo SMS ya trae los modos TMS básicos con
  paleta fija que esos cartuchos usan.
- Honestidad de alcance: es el núcleo Master System en
  modo TMS, no un SC-3000 completo — sin teclado ni
  cinta del SC-3000. Probado con la prueba sintética de
  detección (`.sg`/`.sc` → sistema 2, sueltos y en zip,
  biblioteca sistema 2); sin cartucho SG/SC real
  aportado, no se promete compatibilidad de un título
  concreto.

### Documentación

- Corregidas las referencias obsoletas a la 1.80 en la
  parte vigente de este documento (Requisitos de
  escritorio/web y «Cómo se usa» paso 1), arrastradas
  desde aquella versión; las menciones a la 1.80 dentro
  del historial de novedades se quedan como están.
- La lista vigente de cartuchos incluye ya
  `.sg`/`.sc`.

### Regresiones de la 3.31

- MD12 12/12 idénticos a la 3.30 (captura, RMS y
  tamaño), sin diferencias de fase esta vez.
- 32X 9/9 idénticos a la 3.30 (hash, RMS y estado,
  con ida/vuelta de estado en el fotograma 900).
- Batería Mega-CD 28/28 con exit 0, idéntica a la
  3.30: PNG 410/410, WAV 28/28 y `.brm` 5/5, sin
  negros nuevos.
- Barrido de 12 afectados/controles de la 3.30
  repetido con las mismas rutas: salida idéntica a la
  3.30 (salvo ms/fotograma), incluida la ventana
  Sonic CD USA declarada (sin cambio, no es regresión
  de esta versión).
- Web móvil Chromium 390×844: título 3.31, Coffee
  Crisis con imagen completa y 0 errores; captura
  arriba. Sin prueba iPhone/Safari real en esta
  versión, como siempre declarado.

### Límites honestos (sin cambio salvo lo de arriba)

HLE de Mega-CD parcial por diseño, sin promesa de
full-set Sega CD/32X ni de fluidez en Windows/iPhone;
ventana Sonic CD USA preexistente con ruta válida;
cue MP3/OGG y WAV no-CD rechazados con error claro
(convertir a `.bin`/`.wav` PCM de CD); `.rar` con error
claro; Drive sin claves; Coloco DX sin OTP real;
YM2612 sin calibración contra consola real; Sonic
MegaMix esperando copia completa (la única en Drive
está truncada y da error claro).

## Novedades de la 3.30 — Road Rash jugable en carrera; Road Avenger y Snatcher eran ruta

Versión que cierra el negro de carrera de Road Rash
declarado abierto en la 3.29, con dos semánticas generales
de tiempos DMA (solo cambian `megacd.c` y `vdp.c`, sin
cambio de formato de estado), y cierra Road Avenger y
Snatcher como artefacto de ruta de mando, sin parche:
los dos ya llegaban a gameplay en la 3.29 con la
pulsación correcta. No es promesa de full-set
Sega CD/32X: el HLE sigue siendo parcial. Entrega
local, sin subir: pendiente aprobación fresca para
GitHub/Pages.

![Web 3.30 en Chromium móvil](md2win_3.30_web_movil.png)

### Road Rash: dos causas generales, ninguna por juego

- **EDT del CDC instantáneo (`megacd.c`)**: al entrar en
  carrera, el consumidor de streaming del sub programa
  un DMA del CDC a PCM con CDCREAD y después sondea
  EDT (bit15 de `$FF8004`); solo dentro del sondeo con
  EDT=0 arranca los canales PCM y pone su flag de
  streaming activo, que es lo que el hilo del sub espera
  para seguir mandando comandos al principal. El HLE
  ponía EDT de forma síncrona en el propio CDCREAD: el
  primer sondeo ya veía EDT=1, el bucle nunca entraba,
  el flag nunca se ponía y principal y sub quedaban en
  espera mutua en negro mientras el LBA avanzaba. El
  DMA del CDC no es instantáneo: ahora los datos se
  siguen copiando ya (quien lea el destino sin sondear
  EDT ve el sector, como antes), pero EDT llega tras
  una cuenta atrás de `n*2` relojes master descontada
  por los ciclos ejecutados del sub (2048 B ≈ 76 µs).
  Duración aproximada declarada, no medida en hardware:
  lo probado es que EDT=0 debe observarse tras CDCREAD
  y expirar muy por debajo del timeout de sondeo de
  Pitfall y del periodo de sector. CDCACK no cancela la
  cuenta; CDCTRN y el drenaje host no cambian.
- **Duración del DMA del VDP con tasa congelada
  (`vdp.c`)**: con lo anterior la carrera ya cargaba,
  pero se congelaba dentro a los ~20-30 s. Por fotograma
  el juego dispara un DMA Word RAM→VRAM de 1664
  palabras en las últimas líneas activas, esperando que
  cruce a VBlank y acelere de 18 a 205 slots/línea
  (acaba en ~21 líneas). El VDP congelaba la tasa del
  instante de disparo: retenía la CPU principal 184
  líneas, VINT/HINT se entregaban con más de medio
  fotograma de retraso interrumpiendo handlers de
  comando, y el handler HINT de raster del juego —que
  supone interrumpir el bucle servidor con la parte
  alta de `d0` a cero— leía su tabla con basura: DMA
  espurios de 65536 palabras por fotograma y, a la
  larga, la entrada `ffff` que espera `HV > $ffff` para
  siempre. Ahora `dma_duration` integra la tasa de
  slots por fase de línea (activa/VBlank, NTSC y PAL,
  los tres tipos de DMA; con display apagado, tasa de
  blanking constante como antes, Direct Color intacto).
  Aproximación declarada: los slots de una línea se
  prorratean uniformemente en vez de concentrarse en
  HBlank, y un cambio de display/H40 a mitad de DMA no
  se sigue. El intervalo FIFO del puerto de datos sigue
  con la tasa del momento de escribir, como antes.
- Resultado inspeccionado: dos carreras seguidas en una
  ruta de 21600 fotogramas con gameplay más allá de
  18000 (velocidad, cronómetro y posición en HUD,
  detenido por el oficial en la primera, segunda
  carrera corriendo y controlable), sin congelado. No
  se ha completado una carrera entera ganando: las
  rutas acaban detenido o fuera de carretera por no
  seguir el trazado, declarado.

### Road Avenger y Snatcher: era la ruta, no el HLE

- **Road Avenger** (USA y Europe): la ruta genérica del
  barrido caía en fase con el bucle attract de ~1800
  fotogramas (Start en intro/RANKING/attract, donde no
  abre menú) y el único Start en ventana de título
  abría el menú justo al acabar la corrida, sin la
  segunda pulsación que selecciona GAME START. Con
  Start cada 300 fotogramas desde f600 (cuatro
  pulsaciones: saltan intro, abren menú y seleccionan
  GAME START) entra en gameplay FMV/QTE; manteniendo
  la dirección del prompt (no toque corto) el marcador
  sube (600/700 en USA, 400/500 en Europe, cuyo QTE va
  ~150 fotogramas por delante), con explosión al
  fallar, reintento y CONTINUE? con crédito probados.
  Prompt de botón (turbo) y OPTIONS MODE no probados.
- **Snatcher** (disco local y Spain del barrido): solo
  Start salta segmentos de la narración; la ruta
  genérica gastaba sus pulsaciones en A/C/derecha y a
  7200 fotogramas seguía en la intro. Con Start cada
  900 fotogramas llega a Junker HQ con Mika, y C abre
  el menú ENTER/LOOK/INVESTIGATE (ENTRAR/MIRAR/
  INVESTIGAR en el Spain), con navegación Down,
  submenú LOOK y vuelta con B: gameplay interactivo
  probado. Sin salto, la narración completa tarda
  ~27000 fotogramas desde el tercer Start (antes del
  título hay pantalla de backup RAM que consume una
  pulsación): cualquier barrido corto sin saltos lo
  dejará en intro/OPTIONS y parecerá «sin gameplay»
  otra vez. No se ha jugado el resto del Act 1.

### Regresiones de la integración

- MD12: 12/12 sin regresión frente a la 3.29. Seis
  idénticos (PNG y RMS); seis con diferencia de fase
  por la duración DMA corregida (Coffee y College mismo
  PNG, RMS distinto; B.O.B., Bubble and Squeak NTSC,
  Darius y Streets of Rage 2 captura distinta de fase,
  inspeccionada limpia: gameplay/título correctos, sin
  negros ni corrupción).
- 32X 9/9 sin regresión, ida/vuelta de estado en el
  fotograma 900 sin fallo: cinco idénticos a la 3.29
  (hash, RMS y estado); Star Wars Arcade, Primal Rage
  y Virtua Fighter con captura final idéntica a la 3.29
  y hash/estado interno en otra fase por la duración
  DMA corregida; Pitfall con la captura de título
  inspeccionada limpia y solo el cursor en otra fase.
- Batería Mega-CD 28/28 exit 0, incluido supreme_swap:
  PNG 322/410 idénticos a la 3.29, `.brm` 5/5 y WAV
  11/28; la captura final de 21/28 casos es idéntica y
  las 7 distintas (Ecco, Earthworm Jim, Final Fight EU,
  Shining control/largo, Supreme, Surgical) son fase
  de animación/FMV inspeccionada correcta, sin negros
  nuevos. Los desplazamientos de fase vienen de los tiempos
  DMA corregidos (EDT del CDC y slots por fase del
  VDP), no de negros nuevos.
- Barrido de afectados y controles (12 títulos) con el
  núcleo integrado: Road Rash a gameplay de carrera
  más allá de 18000 fotogramas; Pitfall, Cliffhanger
  (con Start repetido, porque los Start de la ruta fija
  caen en otra fase con los tiempos DMA nuevos),
  Radical Rex, Hook y Lawnmower a gameplay
  inspeccionado; Flink a título; Classics a
  menú/gameplay; Fahrenheit progresa como antes;
  Road Avenger a QTE con marcador (600/700) y
  Snatcher a menú de aventura, por las rutas de arriba.
  Sonic CD USA: sin mando el opening anima, con Start
  periódico y con la ruta fija desplazada +240
  (900/2040/2940) entra a gameplay (Palmtree Panic
  inspeccionado). La ruta fija de la 3.29
  (900/1800/2700) aterriza ahora en una ventana de
  carrera del handshake Word RAM que ya existía en
  la 3.29 (Start en 1530/1560 congelaba igual, mismo
  estado): la corrección DMA desplaza la fase +240
  fotogramas exactos y la ruta vieja queda invalidada,
  como la de Cliffhanger. No es regresión nueva.

### Límites que siguen

HLE parcial (duración EDT aproximada, no medida en
hardware; slots DMA prorrateados uniformemente por
línea; ventana preexistente de Sonic CD USA al pedir
salto del opening justo al arrancar el FMV (sin mando
anima; Start periódico o ruta +240 entra a gameplay);
discriminante CDCSETMODE de la 3.29 deducido,
no documentado; duración del TOC aproximada; entradas
boot library no implementadas retornan sin efecto;
INT6 sin subcode), Sonic MegaMix pendiente de la copia
completa (la única del Drive está truncada), sin
promesa full-set Sega CD/32X ni fluidez Windows/iPhone
(presentados Chaotix, Darxide, Safari, multitouch
pendientes de tu prueba), `.rar` error claro, Drive
sin claves, Coloco DX sin OTP, YM2612 sin consola
real.

## Novedades de la 3.29 — Radical, Pitfall, Road Rash y Flink; Hook y Lawnmower cerrados como ruta

Versión abierta tras el barrido de los otros 23 SEGA-CD
del Drive con la 3.28: 16 a gameplay, y 4 negros con tres
patrones distintos (Radical Rex regresionado por la 3.28,
Pitfall + Road Rash con la misma firma, Flink esperando
un estado que el HLE no producía), más Hook y Lawnmower
Man todavía sin gameplay alcanzado. La 3.29 arregla los
cuatro negros con semántica general HLE (solo cambia
`megacd.c`, sin cambio de formato de estado) y cierra
Hook y Lawnmower como ruta de mando, sin parche: los dos
ya llegaban a gameplay en la 3.28 con la pulsación
correcta. No es promesa de full-set Sega CD/32X: el HLE
sigue siendo parcial. Entrega local, sin subir: pendiente
aprobación fresca para GitHub/Pages.

![Web 3.29 en Chromium móvil](md2win_3.29_web_movil.png)

### Los cuatro negros, tres causas generales

- **Radical Rex (regresión de la 3.28) y Cliffhanger/
  Fahrenheit**: CDCSETMODE 0 (modo sondeo sin INT5) y el
  cargador script impulsado por INT5 piden lo contrario
  con la misma llamada. Discriminante deducido de los
  tres patrones observados: el sondeo solo se arma con
  handler INT5 propio instalado y sin lectura en curso.
  Radical y Pitfall llaman CDCSETMODE 0 desde su cargador
  simple ya con handler de streaming instalado (ahí el
  sondeo evita que ese handler robe un sector de la carga
  simple); Cliffhanger lo llama en su init aún con el
  handler por defecto y en su fase script con la lectura
  en marcha (armarlo en cualquiera de los dos lo deja
  negro, probado); Fahrenheit pide modo 1 para su
  streaming. No es semántica documentada (el manual BIOS
  no ficha $0096): es el discriminante de estado que
  separa los patrones, declarado como tal.
- **Pitfall y Road Rash**: dos semánticas que faltaban.
  Su cargador SEGAOS ritma el sondeo CDCSTAT esperando el
  flag que pone su handler de nivel 2 del sub, y el
  principal no instala VINT propio: en la BIOS real el
  handler VINT por defecto levanta IFL2/INT2 al sub cada
  fotograma; el HLE lo dejaba en un RTE pelado y el sub
  esperaba para siempre con la cola CDC llena. Ahora el
  handler por defecto levanta INT2. Y la BIOS real deja
  WP=$2A (PRG $0-$53FF protegido: vectores del sub y área
  BIOS); el HLE arrancaba sin protección y el sector de
  cabecera que el cargador de Pitfall transfiere a PRG $0
  como sumidero pisaba los vectores, así que la siguiente
  IRQ saltaba a datos del sector y re-arrancaba el SP.
  Con WP inicial como la BIOS real, Pitfall llega a
  gameplay inspeccionado (nivel, muerte y pantalla de
  continues) y Road Rash a menú de circuitos. Declarado
  sin cerrar: al entrar en carrera Road Rash queda en
  negro (CRAM a cero, principal esperando flag_sub bit6,
  sub en streaming; probado hasta 18000 fotogramas sin
  recuperar). El negro de arranque sí está arreglado; el
  de carrera queda como frente abierto sin causa probada,
  no se disimula.
- **Flink**: tras DRVINIT espera en CDBSTAT el bit5 de
  bios_status («reading TOC» del manual BIOS v2.00,
  0010xxxx) y después el nibble alto a 0 («finished»).
  El HLE saltaba directo a pausa (5) y el primer sondeo
  nunca se satisfacía. Ahora DRVINIT produce la
  transición de lectura del TOC (~100 ms, duración
  aproximada declarada; la pausa de 2 s tras el TOC del
  manual no se modela) antes de la pausa. Flink llega a
  título inspeccionado.

### Hook y Lawnmower Man: era la ruta, no el HLE

- **Hook**: exige dos pulsaciones de Start separadas
  dentro de una ventana corta del título (la primera abre
  la pantalla «PRESS START» con espera de 180 fotogramas
  del propio juego; la segunda dentro de esa ventana
  carga la partida). Una sola pulsación, mantener Start o
  repetir tarde expira y vuelve a la intro: eso era el
  «bucle» de la 3.28. Con la doble pulsación llega a
  gameplay controlable con HUD, muerte y reaparición
  probados, sin tocar el núcleo.
- **Lawnmower Man**: el título aparece muy pronto y
  caduca rápido; Start durante la intro vuelve al título,
  así que el Start periódico del barrido lo mantenía en
  bucle en fase con el logo. Start en el título entra en
  partida (gameplay con HUD, muerte, reintento y game
  over probados en la 3.28 sin cambios). No se ha
  completado Cyber Boogie con la secuencia exacta de
  cues: declarado.

### Regresiones de la integración

- MD12: 12/12 idéntico a la 3.28 (PNG y RMS).
- 32X 9/9: salida idéntica a la 3.28 en los 9, ida/vuelta
  de estado en el fotograma 900 sin fallo.
- Batería Mega-CD 28/28 exit 0, incluido supreme_swap:
  PNG 330/410 idénticos a la 3.28 y `.brm` 5/5; la
  captura final de 24/28 casos es idéntica y las 4
  distintas (Keio x2, Sonic CD opening, Supreme) son
  fase FMV/animación inspeccionada correcta, sin negros
  nuevos. Los desplazamientos de fase vienen de las
  transiciones nuevas (TOC, INT2 del VINT por defecto).
- Barrido de afectados y controles (12 títulos) con el
  núcleo integrado: Radical Rex, Pitfall, Cliffhanger,
  Hook y Lawnmower a gameplay inspeccionado; Flink a
  título; Classics a menú/gameplay; Fahrenheit, Chuck
  Rock, Wolfchild y Sonic CD USA progresan como antes;
  Road Rash a menú/FMV con el negro de carrera declarado
  arriba.

### Límites que siguen

HLE parcial (negro de carrera de Road Rash abierto;
  discriminante CDCSETMODE deducido, no
documentado; duración del TOC aproximada; entradas boot
library no implementadas retornan sin efecto; INT6 sin
subcode), Sonic MegaMix pendiente de la copia completa
(la única del Drive está truncada), Road Avenger y
Snatcher sin gameplay con la ruta genérica del barrido
(no cerrados como fallo sin ruta específica), opening de
Sonic CD USA con un fotograma corrupto a verificar si es
transición o defecto FMV, sin promesa full-set Sega
CD/32X ni fluidez Windows/iPhone (presentados Chaotix,
Darxide, Safari, multitouch pendientes de tu prueba),
`.rar` error claro, Drive sin claves, Coloco DX sin OTP,
YM2612 sin consola real.

## Novedades de la 3.28 — los negros que quedaban de SEGA-CD

Versión abierta a petición expresa tras el barrido de la
carpeta SEGA-CD: de los 8 títulos probados, Sega Classics y
Cliffhanger estaban en negro, Sonic MegaMix no abría, Hook
se quedaba en la intro y Lawnmower Man en bucle de intro.
La 3.28 resuelve Classics y Cliffhanger hasta gameplay
inspeccionado, explica MegaMix (su CHD está truncado; ver
abajo) y deja Hook y Lawnmower declarados como frentes
abiertos, sin disimularlos. No es promesa de full-set
Sega CD/32X: el HLE sigue siendo parcial. Entrega local,
sin subir: pendiente aprobación fresca para GitHub/Pages.

![Web 3.28 en Chromium móvil](md2win_3.28_web_movil.png)

### Mega-CD HLE: Classics y Cliffhanger a gameplay

Solo cambian `megacd.c` y `vdp.c` en el núcleo, más el
lector CHD de escritorio y web; sin cambio de formato de
estado.

- **Cliffhanger**: dos atascos encadenados. CDCACK limpiaba
  el bit EDT antes de que el cargador pudiera sondearlo
  tras la transferencia DMA; ahora EDT sigue visible hasta
  la siguiente preparación. Y CDCSETMODE ya no apaga INT5:
  el cargador script de Cliffhanger (y Fahrenheit) se
  impulsa desde INT5. Riesgo declarado: el sondeo sin INT5
  de la 3.27 lo motivó Radical Rex y su disco no estaba en
  local para regresionar esta vuelta atrás; si Radical se
  resiente en tu prueba, es el discriminante a afinar.
- **Sega Classics Arcade Collection**: cadena de cinco
  causas. DMNA se preserva al entrar en 1M solo cuando el
  principal espera en el VSync de la boot library (sin ese
  discriminante se rompían Road Avenger, Sonic CD y Final
  Fight CD; con él, los tres pasan). La espera VSync pone
  el bit de callback VINT que nadie ponía. Se implementan
  por deducción de llamadores las entradas de la boot
  library principal que el menú usa (espera de fotograma,
  rectángulo/relleno a VRAM, limpieza de scroll, salida de
  módulo, lista DMA y paleta desde WordRAM con copia al
  buffer que sube el VINT); el resto retorna sin efecto,
  declarado. El stall FIFO de subidas en bloque crecía
  exponencialmente y colgaba el host en el menú; ahora es
  el máximo necesario, no una suma. Y dos comandos comm
  seguidos por el mismo slot ya no se pisan: el segundo
  espera acuse. Resultado: menú 5-in-1 correcto y
  Streets of Rage a gameplay inspeccionado.
- **Carga del IP hasta el SP** (Sonic MegaMix): si el área
  de arranque deja hueco entre el fin declarado del IP y
  el inicio del SP, la continuación del IP se carga hasta
  el SP con el tope de la copia BIOS de 32 KiB, como hace
  el arranque real. En discos estándar el hueco es cero:
  sin cambio.

### CHD truncado: error claro en escritorio y web

El CHD de Sonic MegaMix de la carpeta SEGA-CD está
truncado: le faltan al menos 1.181.437 bytes (el mapa de
hunks empieza más allá del fin del fichero; se corta a
mitad del hunk 752 de 901). Ningún lector puede abrirlo
tal cual: hay que volver a copiar/descargar la imagen
completa. Lo que sí era bug nuestro es el error: el
escritorio moría con un `struct.error` sin capturar. Ahora
escritorio y web validan límites (metadatos, mapa, hunks
que salen del fichero o invaden el mapa, autorreferencias)
y dicen «CHD truncado o corrupto: … Vuelve a copiar o
descargar la imagen completa». Con la copia completa y la
carga IP de arriba, MegaMix debería arrancar: probado
hasta gameplay (Green Hill y segunda zona) con el 83 %
presente reconstruido en scratch; la cola ausente puede
contener niveles/música no probados, no se promete el
juego completo sin la copia íntegra.

### Hook y Lawnmower Man: abiertos, sin cerrar en falso

- **Hook**: la intro progresa (libro/pluma, balcón/luna,
  título PRESS START y attract sin tocar el mando). El
  Start periódico del barrido pausaba y reanudaba la
  película, manteniéndola en bucle aparente; eso explica
  el síntoma con esa ruta. Pero ninguna ruta probada
  (Start en título, mantenido, A/B/C, segundo título)
  entró en gameplay: frente abierto, o ruta no encontrada
  o defecto de aceptación de Start en título. No se
  cierra como correcto.
- **Lawnmower Man**: sigue en bucle de intro narrada sin
  menú en la ruta probada, igual que en la 3.27.

### Regresiones de la integración

- MD12: 12/12 con PNG idéntico a la 3.27 (RMS con
  variaciones mínimas de fase).
- 32X 9/9: hash de imagen idéntico en los 9, ida/vuelta
  de estado en el fotograma 900 sin fallo.
- Batería Mega-CD 28/28 exit 0, incluido supreme_swap
  (Mega-CD 32X con cambio de disco): PNG 377/410 idénticos
  a la 3.27 y `.brm` 5/5 idénticos; los distintos son fase
  FMV/animación discriminada con capturas inspeccionadas
  (Keio, Fahrenheit y Batman en gameplay/FMV correcto, sin
  negros nuevos).
- Barrido Drive SEGA-CD, 8 títulos con el núcleo
  integrado: Classics menú 5-in-1 y Streets of Rage a
  gameplay, Cliffhanger a gameplay, WWF/Chuck Rock/
  Wolfchild a gameplay como en la 3.27, Hook a título/
  attract sin gameplay alcanzado, Lawnmower en bucle de
  intro y MegaMix rechazado con el error claro de CHD
  truncado. Radical Rex y Terminator no estaban en local:
  sin regresionar, declarado.

### Límites que siguen

HLE parcial (entradas boot library no implementadas
retornan sin efecto; discriminantes por estado deducidos,
no semántica documentada; CDCSETMODE/INT5 con el riesgo
Radical Rex declarado arriba; INT6 sin subcode), Hook sin
gameplay y Lawnmower en bucle intro, MegaMix pendiente de
la copia completa, sin promesa full-set Sega CD/32X ni
fluidez Windows/iPhone (presentados Chaotix, Darxide,
Safari, multitouch pendientes de tu prueba), `.rar` error
claro, Drive sin claves, Coloco DX sin OTP, YM2612 sin
consola real.

## Novedades de la 3.27 — cierre real

Versión de **cierre real** del plan finito,
con el patrón negro de Mega-CD que quedaba
abierto: Terminator Europe, Sonic CD USA y
Radical Rex USA, los tres en negro o muertos
tras el título en la 3.26, llegan ahora a
gameplay con capturas inspeccionadas (título
y New Game de Sonic CD USA, Palmtree Panic
con anillos; título e intro de nivel de
Radical Rex y avance con enemigos; título y
primer nivel de Terminator con avance). No
era un único bug ni un parche por juego: son
semánticas HLE generales que los cargadores
de esos discos sondean con precisión, más
una de hardware Mega Drive (BUSACK) y el
rebobinado web de la auditoría de cierre.
Entrega local, sin subir: la 3.25 está
subida; 3.26 y 3.27 pendientes de
aprobación fresca para GitHub/Pages. Sin promesa de
fluidez ni fps en Windows/iPhone: sigue
pendiente el veredicto de fotogramas
presentados de Chaotix en su equipo.

![Web 3.27 en Chromium móvil](md2win_3.27_web_movil.png)

### Mega-CD HLE: el patrón negro, por semánticas

Solo cambian `megacd.c` (+146/-33) y
`md_sys.c` (+21/-6); sin cambio de formato
de estado (mismo tamaño, 217568 bytes; los
campos nuevos van en relleno o fuera del
estado y se sanean al cargar).

- **Tabla de salto BIOS y RTE manual**
  (Radical Rex): las entradas trap por
  defecto se apuntaban a sí mismas, así que
  un módulo que instala su handler guardando
  y encadenando al anterior recursaba para
  siempre; ahora van al stub RTE, como debe
  volver un encadenado. Y los RTE manuales
  del intercept restauraban SR a mano sin
  intercambiar USP/SSP: al volver a modo
  usuario la pila quedaba con el SSP (base
  de la tabla CDBSTAT) y el primer `rts`
  saltaba a basura. Ahora pasan por
  `m68k_set_sr`. Las IRQ por defecto **no**
  se tocan: probado que eso rompe Sonic CD
  desde el arranque.
- **CDBSTAT `bios_status`** (Terminator):
  el byte bajo conflaba con el alto y no
  había fase seek observable; el cargador
  esperaba byte bajo 8 (seek) o 1 (leyendo)
  para siempre. Ahora el byte bajo es el
  estado rom del manual BIOS (8 seek tras
  ROMREADx durante ~26 ms, 1 leyendo o con
  datos en cola CDC, 5 pausa, 0 completo) y
  la parada MSCSTOP se distingue de la
  pausa (byte alto 0, no 5), que es lo que
  sondea Radical Rex tras la intro.
- **CDCSETMODE e INT5** (Radical Rex,
  segundo fallo): el handler INT5 de la
  librería del juego robaba un sector de la
  carga simple porque el contador de
  streaming en PRG quedaba a `$FFFFFFFF` con
  datos del propio disco; el reintento del
  cargador recargaba el módulo encima de
  WordRAM y el motor de animación caía en
  un acceso impar. CDCSETMODE 0 ahora arma
  sondeo CDCSTAT sin INT5 solo si IEN5 ya
  estaba habilitado al llamar: el 0 inicial
  de Fahrenheit (antes de instalar su
  handler) no arma sondeo y su cargador
  sigue recibiendo INT5 — con sondeo
  permanente Fahrenheit quedaba negro,
  probado y descartado. Es un discriminante
  que separa ambos usos, no una semántica
  documentada de `$0096` (el manual no lo
  ficha): queda declarado como límite.
- **Fase INT2/WAITVSYNC** (Sonic CD USA):
  INT2 es el V-INT software que dispara el
  principal con IFL2; nuestro WAITVSYNC
  despertaba con la línea de vblank, antes
  de que el principal aceptara su VINT, así
  que el bucle del sub corría antes que
  USERCALL2 y el INT2 caía dentro de la
  ventana de copia del nombre en el
  cargador: en USA el nombre anterior casaba
  y cargaba el fichero equivocado a
  `$010000`, ejecutando datos como código.
  Ahora WAITVSYNC despierta con la entrega
  del INT2, antes de USERCALL2 (0 INT2 en
  la ventana de copia frente a 3 en USA y
  4 en EU; EU ya no necesita el reintento
  que lo salvaba).
- **Vectores y arranque en `$FFFFxxxx`**
  (Terminator): el IP se ejecuta en el
  espejo con signo extendido como lo
  entrega el BIOS; con `$00FFxxxx` su
  borrado de RAM no casaba con `$FFFFFD00`,
  seguía de largo y borraba la tabla de
  vectores. PC/SSP y vectores EXT/HINT/VINT
  y traps van ahora a `$FFFFxxxx` (mismo
  RAM por el bus de 24 bits, distinta
  semántica 68K en `lea`/CMPA.W). Y en 1M
  la petición de intercambio del principal
  escribiendo el bit2 de `$A12003` levanta
  DMNA sin tocar MODE, que es del sub.
- **BUSACK no instantáneo** (`md_sys.c`,
  Terminator): el Z80 termina la instrucción
  en curso antes de conceder el bus; con
  concesión instantánea el sondeo invertido
  de Terminator (escribe BUSREQ y espera
  bit8=1, la primera lectura aún sin
  conceder en hardware) giraba en negro.
  BUSACK sigue a BUSREQ tras 420 relojes
  master en ambos sentidos; el sondeo
  normal solo espera unos ciclos más. Es
  la causa de las pequeñas diferencias de
  fase de audio/animación frente a la 3.26
  en MD12/32X (ver Regresiones).

### Web: rebobinar ya no resucita la partida anterior

Solo cambia la plantilla web (más el WASM
nuevo del núcleo de arriba), diseño retro
intacto (CSS idéntico), Drive sin claves y
`.rar` con error claro. El anillo de
rebobinado solo se vaciaba al cargar juego
o disco: cargar un estado, reiniciar o
importar una partida cambiaba la línea
temporal pero los estados anteriores
quedaban, y rebobinar cruzaba el cambio y
resucitaba la partida anterior (al importar
un `.sav`, rebobinar incluso volvía a
guardar la partida vieja y perdía la
importación). Ahora todo cambio de línea
temporal vacía el anillo —slot, estado
importado, partida tras disco correcto,
reiniciar, `.sav` sidecar, backup Mega-CD
interna o cartucho y restaurar copia en
marcha—, como ya hacía el escritorio, y
cargar un estado vuelca su SRAM de
inmediato en vez de esperar al intervalo
de guardado. Discriminante Chromium móvil
390x844: 8 líneas base y 8 parche,
errores=0 (3 cambian, 5 controles
idénticos, incluido Coffee Crisis 600
fotogramas nb=71680), regresión web 13 OK
y smoke móvil sin errores de página.

### Barrido Drive SEGA-CD

Además de los tres del patrón, barrido de
otros títulos de la carpeta SEGA-CD del
Drive, descargados solo en local para
probar, sin redistribuir, priorizando no
descargados aún y razonables por tamaño:
Sonic MegaMix (USA), WWF - Rage in the
Cage (Europe), Sega Classics Arcade
Collection (USA), Hook (USA), Chuck Rock
(USA), Cliffhanger (USA), Lawnmower Man
(Europe) y Wolfchild (Europe), con
arranque y Start/New Game cuando aplica y
captura inspeccionada por título. Chuck
Rock y Wolfchild llegan a gameplay, WWF a
su menú de modos tras la intro FMV y
Lawnmower Man recorre su intro; Hook se
queda en la escena de intro y Sega
Classics y Cliffhanger en negro, igual que
en la 3.26 (comprobado en la base, no es
regresión de esta versión), y Sonic
MegaMix no abre: su CHD v5 no trae la
estructura de mapa que espera el lector.
Son límites HLE/lector conocidos, no
promesa de full-set: el resto de la carpeta
no se descargó en este cierre.

### Regresiones de la 3.27

Autoprueba OK y `py_compile` OK. MD12
12/12 completo: 11/12 con hash PNG
idéntico a la 3.26 y B.O.B. con diferencia
de fase de animación inspeccionada
correcta (puerta y personaje intactos);
RMS de audio con variaciones pequeñas
(≤~1 %) por la fase BUSACK. 32X 9/9
completo con ida/vuelta de estado: 4/9
hash idéntico y 5/9 diferencia de fase,
RMS cercanos. Batería Mega-CD 28/28 con salida 0
incluido el cambio de disco de Supreme
Warrior: PNG 342/410 idénticos a la 3.26
(los distintos son fase FMV/animación y
los avances de Snatcher —de negro a su
pantalla de opciones— y de la fase especial
de Sonic CD), backup `.brm` 5/5 idénticos
y WAV con fase de audio desplazada por
BUSACK/INT2. Web móvil
390x844 con título 3.27, Coffee Crisis
nb=71680 y 0 errores, captura inspeccionada
con el diseño retro intacto.

### Límites definitivos y prueba pendiente

- Mega-CD HLE parcial: `CDCSETMODE` sin
  ficha documental (el discriminante IEN5
  de arriba; la ruta streaming de Radical
  Rex en niveles no alcanzados podría
  resentirse), INT6 sin subcode real, seek
  CDBSTAT de duración aproximada, y sin
  promesa de 100 % full-set Sega CD ni
  Mega-CD 32X; juegos no probados pueden
  fallar (en el barrido: Hook en intro,
  Sega Classics y Cliffhanger en negro
  como en la 3.26, Sonic MegaMix sin abrir
  por su CHD).
- BUSACK con retardo fijo de 420 relojes
  master, no el resto exacto de la
  instrucción Z80 en curso.
- Sin veredicto Windows/iPhone: presentados
  de Chaotix, Darxide con y sin shader CRT,
  audio Safari, multitouch y rotación
  quedan para su prueba; no se promete
  fluidez sin esa medida.
- `.rar` con error claro (sin ruta limpia) y
  Google Drive en web sin claves: abrir o
  descargar desde Drive y abrir en local.
- Coloco DX sin OTP de cartucho real; link
  Game Gear solo diagnóstico en bucle, no
  dos consolas; YM2612 sin prueba contra
  consola real.
- Estados antiguos incompatibles según lo
  declarado en cada versión (1.85 Mega-CD
  re-guardar; anteriores a 1.65 rechazados).

Con esto se cierra el desarrollo continuo:
la siguiente acción es subir las versiones
pendientes cuando se apruebe y la prueba
en Windows/iPhone; solo un fallo serio
probado de esa prueba reabriría el trabajo.

## Novedades de la 3.26

Paquete con tres frentes integrados sobre la
3.25, dentro del plan finito de cierre (como
máximo la 3.27, salvo fallo serio probado en
la prueba Windows/iPhone): prioridad a
jugabilidad, guardado, timing e input sobre
formatos exóticos o micro-presentación. Solo
causa probada con discriminante propio; sin
código de otros emuladores, sin parches por
juego y diseño retro intacto. Entrega local:
la 3.24 está subida; 3.25 y 3.26 pendientes
de aprobación fresca para subir a
GitHub/Pages. Sin promesa de fluidez ni fps
en Windows/iPhone: sigue pendiente el
veredicto de fotogramas presentados de
Chaotix en su equipo.

![Web 3.26 en Chromium móvil](md2win_3.26_web_movil.png)

### Mega-CD: traza ASIC sin comportamiento indefinido

Solo cambia `megacd.c` (+8/-2 con comentario,
2 líneas de código). La traza del ASIC gráfico
(X/Y con signo, negativa en el uso normal,
p. ej. Soul Star arranca en -331,-247) se
convertía con un desplazamiento a la
izquierda de un negativo, comportamiento
indefinido en C que UBSAN caza y que un
optimizador podría explotar asumiendo X/Y
positivos; ahora se multiplica por 256,
exacto y sin cambiar ningún píxel (salida
idéntica sin sanitizer; discriminante UBSAN:
la base aborta en esa línea y el parche pasa
6/6). Auditoría de propiedades
BURAM/ECC/PCM/CD-DA/CDC/ASIC/estado (71
sondas, 0 anomalías) y fuzz ASAN/UBSAN
4 semillas x 60000 sin otros errores. Sin
cambio de formato de estado. HLE sigue
parcial: `CDCSETMODE` stub, INT6 sin subcode
real y sin promesa de 100 % full-set Sega CD
ni Mega-CD 32X.

### Núcleo 68000: excepción trace (vector 9)

Solo cambia `cpu.c` (+34 líneas). El bit T de
SR se conservaba pero nunca disparaba la
excepción trace: todo programa que lo usara
(depuradores/monitores, protecciones y
rutinas que avanzan instrucción a instrucción
apoyándose en el handler del vector 9)
ejecutaba como si el handler no existiera.
Ahora sigue el manual Motorola M68000: si T
está a 1 al empezar una instrucción, al
completarla se entra en el vector 9 con PC de
la siguiente instrucción (o destino de la
rama) y SR tras la instrucción; la entrada
limpia T y RTE lo restaura. Sin T al empezar
no hay trace aunque la instrucción lo ponga;
sin trace si la instrucción no se ejecuta
(IRQ en su lugar, ilegal, privilegiada, línea
A/F, address error); si la instrucción fuerza
otra excepción (TRAP, DIV0, CHK, TRAPV) esa
va primero y el trace después; STOP con T se
traza y no queda parado. Afecta a Mega Drive
y 32X (68K principal) y al sub-68K de Mega-CD
por compartir `cpu.c`; SMS/GG (Z80) y SVP no
cambian. Discriminante con 14 ROMs sintéticas
propias: base 4/14, parche 14/14, también
14/14 en la variante web sin setjmp.
Identidad 4/4, MD12 12/12 y 32X 9/9 idénticos
en integración. Sin cambio de formato de
estado (T ya viajaba en SR). Límites
honestos: no hay título comercial conocido
aquí que use T, así que no se afirma que
ningún juego concreto pase de roto a jugable:
es precisión general del 68K. Los ciclos de
la entrada son los de la excepción del propio
núcleo, sin medida de hardware propia; el
intercept HLE de Mega-CD consume el paso sin
instrucción 68K real y ese paso no se traza.

### Web: 6 defectos de guardado, carga e input

Solo cambia la plantilla web, diseño retro
intacto (CSS idéntico), Drive sin claves y
`.rar` con error claro. Sin contenedores
exóticos nuevos (plan finito): el progreso
SRAM ya no se pierde mientras se prepara el
juego nuevo (volcado final justo antes de
tocar el núcleo; el juego anterior sigue
jugable durante la carga); una selección
lenta anterior ya no pisa a la última elegida
(la generación se asigna al entrar y se
revalida); renombrar el juego en marcha ya no
resucita el `.sav` viejo ni deja el nombre
nuevo con la partida anterior; la biblioteca
en frío ya no lee todas las ROM a la vez en
memoria (tandas de 4; la lectura completa una
vez por juego sigue si falta la caché); los
gatillos-eje de mando no-estándar ya no quedan
con calibración pegada ni la hereda otro mando
en el mismo índice (se calibra al ver el
reposo y se olvida al desconectar); y la
captura PNG ya no puede descargarse con el
nombre del juego nuevo si cambia durante la
lectura. Discriminante Chromium móvil
390x844: 11 líneas base y 11 parche, todas
errores=0 (6 cambian, 5 controles idénticos,
incluido Coffee Crisis 600 fotogramas
nb=71680 en ambos), regresión web 13 OK y
smoke móvil sin errores de página.
Validación externa parcial: solo Chromium
headless móvil con ROM sintética propia y
Coffee Crisis; no prueba Windows/iPhone
reales, fps presentados, audio Safari,
multitouch ni rotación.

### Regresiones de la 3.26

Autoprueba OK, MD12 12/12 idéntico a 3.25,
32X 9/9 idéntico en hash/RMS/estado y batería
Mega-CD 28/28 con salida 0 incluido el cambio
de disco de Supreme Warrior, idéntica a la
batería 3.25. Web móvil 390x844 con título
3.26, Coffee Crisis nb=71680 y 0 errores,
captura inspeccionada con el diseño retro
intacto. Sin cambio de formato de estado.

### Plan finito de cierre

Queda como máximo la 3.27 de cierre, salvo
fallo serio probado de la prueba
Windows/iPhone. La 3.27 será auditoría final
y lista honesta de límites definitivos, sin
abrir frentes nuevos: solo lo que dicte esa
prueba (presentados de Chaotix primero) y la
subida de pendientes cuando se apruebe. Si
una pasada completa no encuentra defecto
general probado, se cierra antes con auditoría
en vez de inventar formatos o defectos.
Límites definitivos: Mega-CD HLE parcial sin
promesa de 100 %, sin promesa de fps en
Windows/iPhone sin su medición, `.rar` con
error claro y Drive sin claves.

## Novedades de la 3.25

Paquete con dos frentes integrados sobre la 3.24
y una auditoría Mega-CD HLE sin parche, dentro
del plan finito de cierre (3.25, 3.26 y como
máximo 3.27, salvo fallo serio probado en la
prueba Windows/iPhone): prioridad a jugabilidad,
guardado, timing e input sobre formatos exóticos
o micro-presentación. Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: la 3.23 está subida;
3.24 y 3.25 pendientes de aprobación fresca para
subir a GitHub/Pages.

![Web 3.25 en Chromium móvil](md2win_3.25_web_movil.png)

### Mega-CD HLE: auditoría sin defecto probado

No cambia `megacd.c`. Método nuevo sobre la
auditoría de la 3.24: matriz de vías de
terminación de lectura/reproducción, escritura
de byte en la puerta exhaustiva por registro,
lado y byte, biyección de las vistas cell 1M
(131072/131072) y entrelazado 2M
(262144/262144), y alcanzabilidad de estados
atascados. Los candidatos restantes quedaron
ambiguos, fuera de contrato o ya descartados,
así que no se inventó parche. HLE sigue parcial:
`CDCSETMODE` stub, INT6 sin subcode real y sin
promesa de 100 % full-set Sega CD. Sin cambio
de formato de estado. Para la 3.26 este frente
solo se reabre con evidencia nueva (fallo
reproducido con juego suministrado o de la
prueba Windows/iPhone); en la 3.27 de cierre,
batería completa y límites definitivos.

### Escritorio: nitidez y saturación exactas más baratas

Solo cambia `api.c` (+49/-4 líneas), con
identidad byte a byte: discriminante 35/35
categorías y 6.039 casos idénticos, pacing
14/14 e identidad de emulación 4/4. La forma
K16 aproximada de la 3.24 se extiende a los dos
huecos de deslizador sin K16 exacto, verificada
en runtime sobre la LUT que llega (si no
verifica, manda la ruta 3.24 byte a byte):
nitidez positiva 35/58/70/82 y saturación
135/158/170/182. A/B con nombres de igual
longitud re-medido en integración (máquina
compartida): nitidez directa 35 1,68x
(0,726→0,432 ms), 58 2,08x, 70 2,34x, 82 2,48x;
saturación directa 135 1,35x (0,680→0,503 ms),
158 1,76x, 170 1,93x, 182 2,07x; source crt con
nitidez 35 1,42x, crt_jp con saturación 135
1,41x, xbrz_hq 182+58 1,26x; controles
preset/display/resize/scanlines/NTSC/blend/
bloom/`rgb()`/fx 0,98-1,02x. Ganancia dependiente
de valores, declarada: los presets no usan esos
valores de deslizador. Auditoría de pacing/input
sin parche: FramePacer por deadline, tick dormido
hasta el deadline, input muestreado justo antes
de emular y runahead revisados, regresión 14/14
sin defecto probado; la ruta Chaotix probable
manda fuera de `api.c` (zoom Tk/PPM o copias
Pillow + núcleo 32X). Sin promesa de fluidez ni
fps en Windows/iPhone: la ruta vecino PAR sin
shader no cambia y el cierre sigue siendo el
contador de presentados de Chaotix en su equipo;
en rutas caras manda la degradación adaptativa
de 3.11.

### Web: 13 defectos de jugabilidad, guardado y timing

Solo cambia la plantilla web, diseño retro
intacto (CSS idéntico), Drive sin claves y
`.rar` con error claro. Sin contenedores exóticos
nuevos (plan finito): Escape ya no cierra
Ajustes/vista ampliada y además alterna la pausa
(en pausa despausaba); restaurar una copia con el
juego en marcha ya no se pisa al seguir jugando
(se vuelca antes y se inyectan partida/cartucho
RAM restaurados si casan tipo/tamaño); exportar
copia ya no lleva el `.sav` obsoleto de IndexedDB
(vuelca antes el backup del núcleo); importar un
estado ya no puede aplicarse a otro juego si
cambia durante la escritura (queda en su slot, no
se carga y se avisa; también se revalida la
partida pendiente tras swap); si el núcleo WASM
falla, la biblioteca guardada se pinta para ver o
exportar lo guardado; en `persistSav` la escritura
del cartucho RAM Mega-CD ya no espera a la del
`.sav` (en `pagehide` podía perderse); una carga
fallida ya no mata la cola `.m3u`, el rebobinado
ni la partida pendiente del juego en marcha, y
cambiar región con lista `.m3u` ya no pierde los
discos restantes; el swap de disco vacía el anillo
de rebobinado y el audio viejo, y reset/cargar/
importar estado vacían el audio ya producido; la
pista `.cue` WAVE a-law/mu-law G.711 ya no rechaza
el disco entero (se decodifica a WAVE de CD);
atajos Ctrl+I (exportar ROM), Ctrl+K (copia de
seguridad) y Ctrl+Z (rebobinar un paso; en campos
de texto sigue siendo deshacer); exportar estado
ya no puede descargar con el nombre del juego
nuevo si cambia durante la lectura; la grabación
de vídeo captura el nombre al empezar y desconecta
el destino de audio al parar; y `zipStoreBytes`
con más de 65.535 entradas o más de 4 GiB da error
claro en vez de corromper en silencio.
Discriminante Chromium móvil 390x844: 22 líneas
base y 22 parche, todas errores=0 (14 cambian, 1
control solo difiere en fecha/hora, 7 idénticos,
incluido Coffee Crisis 600 fotogramas nb=116980
en ambos), unitarios 7/7 y regresión 24 OK.
Validación externa parcial: solo Chromium headless
móvil con ROM/disco sintéticos y Coffee Crisis; no
prueba Windows/iPhone reales, fps presentados,
audio Safari, multitouch ni rotación. Límites:
restaurar inyecta solo si tipo/tamaño casan; la
copia sigue sin ZIP64 al escribir, ahora con error
claro.

### Regresiones de la 3.25

Autoprueba OK, MD12 12/12 idéntico a 3.24,
32X 9/9 idéntico en hash/RMS/estado y batería
Mega-CD 28/28 con salida 0 incluido el cambio
de disco de Supreme Warrior, idéntica a la
batería 3.24. Web móvil 390x844 con título
3.25, Coffee Crisis nb=71680 y 0 errores,
captura inspeccionada con el diseño retro
intacto. Sin cambio de formato de estado.

### Plan finito de cierre

Quedan como máximo la 3.26 y la 3.27 de cierre,
salvo fallo serio probado de la prueba
Windows/iPhone. La 3.26 solo hará lo que dicte
esa prueba (presentados de Chaotix primero; si
hay déficit, frente frontend/Tk/Pillow, no más
micro-shader) y la subida de pendientes cuando
se apruebe. La 3.27 será auditoría final y lista
honesta de límites definitivos, sin abrir frentes
nuevos. Si una pasada completa no encuentra
defecto general probado, se cierra antes.

## Novedades de la 3.24

Paquete con dos frentes integrados sobre la 3.23
y una auditoría Mega-CD HLE sin parche:
presentación de escritorio más barata en bloom
y blend, y ejes web (SARC/U8, PBO/VPP,
PKARC/LZO, Apple DOS, Commodore D64/T64,
carátulas KOA/NEO y más). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.24 en Chromium móvil](md2win_3.24_web_movil.png)

### Mega-CD HLE: auditoría sin defecto probado

No cambia `megacd.c`. Se auditaron puerta,
handshake DMNA/RET, Word/PRG/backup/PCM RAM,
CDC, unidad/CD-DA, CDBIOS/BURAM contra el
manual BIOS, PCM, ASIC, IRQ/RTE/WAITVSYNC,
timer/stopwatch/RES0/LED/fader y
reset/swap/estado. Los candidatos restantes
quedaron ambiguos, fuera de contrato o ya
descartados, así que no se inventó parche.
HLE sigue parcial: `CDCSETMODE` stub, INT6 sin
subcode real y sin promesa de 100 % full-set
Sega CD. Sin cambio de formato de estado.

### Escritorio: bloom y blend exactos más baratos

Solo cambia `api.c` (+145/-1 líneas), con
identidad byte a byte: discriminante 30/30
categorías y 5.392 casos idénticos, pacing
14/14 e identidad de emulación 4/4. Tres
formas exactas verificadas en runtime sobre la
LUT que llega (si no verifican, manda la ruta
3.23 byte a byte): umbral de bloom con forma
partida K=115253 en vez de carga de LUT por
byte; final de bloom 35/58/70/82 con float
aproximado de ≤3 excepciones corregidas en vez
de tabla de clamp con dos cargas; y blend con
una LUT sin K16 (nitidez negativa Game Gear
alpha 0,08, xBRZ 75/100) con K16 aproximado de
≤3 excepciones de +1 corregidas. VHS alpha 0,32
(5 excepciones) queda fuera a propósito: con 5
correcciones salía peor que la LUT; su ganancia
viene solo del bloom. A/B con nombres de igual
longitud re-medido en integración (máquina
compartida): bloom directo 6/18/25 1,25-1,27x
(0,315→0,249 ms), bloom 35 1,19x, blend directo
alpha 0,08/0,4875/0,65 1,18x (0,306→0,259 ms),
source crt/pvm 1,11-1,12x, arcade 1,10x,
mono_green 1,08x, crt_jp 1,06x, gamegear_lcd
1,05x, vhs 1,04x; controles display/resize/
scanlines/NTSC/fx 0,98-1,01x y `rgb()` 0,82x
sin tocar (layout, no prometido). Sin promesa
de fluidez ni fps en Windows/iPhone: la ruta
vecino PAR sin shader no cambia y el cierre
sigue siendo el contador de presentados de
Chaotix en su equipo; en rutas caras manda la
degradación adaptativa de 3.11.

### Web: 12 defectos de formatos y ejes

Solo cambia la plantilla web, diseño retro
intacto (CSS idéntico), Drive sin claves y
`.rar` con error claro. SARC BE/LE y U8
(`.arc`) abren; PBO (sres, `Cprs` con causa) y
VPP v1; PKARC almacenado/RLE y LZO/lzop con
LZO1X propio (también `.tar.lzo`); disco Apple
DOS 3.3 `.do`/`.dsk` con firma (catálogo, T/S
encadenadas, binario/texto); Commodore
D64/D71/D81 y T64; carátulas KOA y NEO; ROM en
texto array C/C++/Rust/Go e Intel HEX `.ihx`;
pista cue AIFF-C ima4/ulaw/alaw/fl32/fl64/raw y
crudo bf16le/be; copia de seguridad
restaurable desde SARC/U8/PBO/VPP/tar.lzo/Apple
DOS con manifiesto insensible a mayúsculas (no
desde PKARC/D64/T64 por longitud de nombre);
30 extensiones otra-consola y 30 no-juegos
nuevas avisadas; atajos Ctrl+H (Ajustes),
Ctrl+U (exporta `.sav`) y Ctrl+Y (fotograma en
pausa), también en el buscador. Discriminante
128+128 líneas errores=0 (121 cambian, 7
controles idénticos), unitarios 34/34 y
regresión 26 OK. Validación externa parcial:
`file` reconoce PKARC, lzop, D64/D71/D81, T64
y NEO, el bloque LZO1X se reprodujo byte a
byte contra liblzo2 y `ffmpeg` abre los AIFF-C;
SARC, U8, PBO, VPP, Apple DOS y KOA sin
validación externa completa. Límites: PBO
`Cprs` y VPP≠v1 con causa, PKARC crunched con
salida a .zip/.7z, Apple DOS binario ≤65535.

### Regresiones de la 3.24

Autoprueba OK, MD12 12/12 idéntico a 3.23,
32X 9/9 idéntico en hash/RMS/estado y batería
Mega-CD 28/28 con salida 0 incluido el cambio
de disco de Supreme Warrior, idéntica a la
batería 3.23 (PNG, WAV, `.brm` y estados).
Web móvil 390×844 con título 3.24, Coffee
Crisis en marcha y 0 errores, captura
inspeccionada. Sin cambio de formato de
estado: los estados anteriores cargan igual.

## Novedades de la 3.23

Paquete con tres frentes integrados sobre la 3.22:
Mega-CD HLE (la compensación de handshake
DMNA/RET cuenta una observación por acceso al
byte bajo, no por byte leído), presentación de
escritorio más barata en saturación alta
(sat>100 con K16 exacto y gris expandido) y ejes
web (ASAR/VPK, PK3/LOVE/NW, OLE/CFB, YAFFS2,
CP/M/ProDOS, WAD/Unreal, TOAST/MDF, carátulas
SPR/Degas y más). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.23 en Chromium móvil](md2win_3.23_web_movil.png)

### Mega-CD HLE: una observación del handshake es el byte bajo

Solo cambia `megacd.c`. La compensación de
handshake DMNA/RET (las dos primeras lecturas de
observación de `$A12002`/`$FF8002` ven la
propiedad anterior de Word RAM si cambió dos
veces sin lectura intermedia) contaba una
observación en cada byte leído: una sola lectura
de palabra se descompone en byte alto + byte
bajo y agotaba las dos observaciones, así que la
segunda comprobación de un sondeo de palabra ya
veía el valor real, el intercambio perdido que la
compensación existe para evitar. Y leer solo el
byte alto (WP, sin DMNA/RET) también contaba:
dos lecturas de WP consumían la compensación
entera y el no-visto antes de la devolución, sin
haber observado el handshake. Ahora una
observación es un acceso al byte bajo
(`$A12003`/`$FF8003`, donde viven DMNA/RET): la
palabra cuenta una vez, WP ninguna, y la lectura
interna de escritura de byte sigue sin contar,
como ya pasaba. Discriminante sintético por las
rutas públicas de la puerta: base 33/48,
candidato 48/48, con el sondeo de byte bajo y la
expiración 8000/8001 idénticos. Regresión corta
(Sonic CD, Earthworm Jim, Fahrenheit y Lunar
guardar) 64/64 ficheros idénticos. Sin cambio de
tamaño ni de formato de estado: los estados
anteriores cargan igual. No se afirma que un
título concreto sondeara de palabra o leyera WP
en el instante crítico; lo probado es que la
base agotaba la compensación contra su propio
invariante. HLE sigue parcial: `CDCSETMODE`
stub, INT6 sin subcode real y sin promesa de
100 % full-set Sega CD.

### Escritorio: saturación alta exacta más barata (dependiente de datos)

Solo cambia `api.c` (+31 líneas), con identidad
byte a byte: discriminante 28/28 categorías y
4.952 casos idénticos, pacing 14/14 e identidad
de emulación 4/4. La etapa sat>100 (modo 1) era
escalar por píxel (gris + float + clamp
ramificado por canal) y con datos extremos el
clamp despredice: en el preset crt_jp, con
nitidez antes de sat 105, costaba ~0,82 ms en
contexto. Si la LUT admite K16 exacto en los 256
valores (96 de 100 alphas de sat; crt_jp/eu/gg/
xbrz sí), el gris se expande a un plano
reutilizado y el final es un bucle plano entero;
sin K16 o sin memoria manda la ruta de la 3.22
byte a byte. A/B con nombres de igual longitud
re-medido en integración (máquina compartida):
source crt_jp 1,34x (1,60→1,20 ms), crt_jp sin
bloom 1,46x, crt_jp con sat 150 1,81x y sat
directo 150 2,41x (0,97→0,40 ms); controles
crt_jp sin sat 1,00x, display con curva 1,00x,
scanlines 0,99x, `rgb()` 0,99x y fx vecino x3
1,00x. La ganancia es dependiente de datos: con
imagen tras nitidez o sat alto ahorra
~0,4-0,6 ms/fotograma en esta máquina, pero con
datos aleatorios y sat bajo (102/105/115) la
re-medida da 0,99-1,03x, sin ganancia ni pérdida
firme, y crt_eu/gamegear/xbrz quedan en
0,99-1,00x. No es una ganancia general de
presentación y no toca la ruta vecino PAR sin
shader. Sin promesa de fluidez ni fps en
Windows: el cierre sigue siendo el contador de
presentados de Chaotix en el equipo de Efren y
en rutas caras manda la degradación adaptativa
de la 3.11. Memoria: un plano de gris
reutilizado (~215 KB a 320x224), solo crece.
Sin cambio de formato de estado.

### Web: 14 defectos de ejes corregidos (solo template)

Discriminante móvil 390x844 de 144 líneas en
base y parche con `errores=0` (124 cambian
base→parche, 20 controles idénticos), unitarios
32/32 y regresión 24 OK con CSS idéntico y
diseño retro intacto. Drive sigue sin claves y
`.rar` con error claro.

1. ASAR de Electron y VPK de Source v1/v2
   abren su contenido; entradas `unpacked` u
   otros volúmenes dan la causa.
2. Paquetes ZIP de juego PK3/LOVE/NW abren como
   ZIP de juego (PK4/IWD ya abrían).
3. Compuesto OLE/CFB (MSI/DOC/XLS/PPT/MSG y
   renombrado) abre con lector propio
   FAT/MiniFAT/directorio.
4. YAFFS2 abre escaneando chunks página+spare;
   chunk ausente avisa de truncado.
5. CP/M y ProDOS abren con firma válida
   (directorios, extents, seedling/sapling/tree).
6. WAD2/WAD3 y PAK de Unreal abren;
   comprimidos/cifrados dan la causa.
7. TOAST crudo y `.mdf` solo abren como disco
   Mega-CD; `.sub`/`.sbi` junto a cue/ccd ya no
   avisa de no-juego.
8. Carátulas SPR de GoldSrc y Degas
   PI1/PI2/PI3/PC1/PC2/PC3.
9. ROM en texto `.mem`/`.mif`/`.coe`/`.ti-txt`/
   `.mos` (FPGA/TI/MOS, con checksum).
10. Pistas cue VAG, WAVE IMA/MS ADPCM y crudos
    `u16/u24/u32/f16` le/be; MP2 solo aviso y
    causa clara, sin decodificación (Chromium y
    WebCodecs lo rechazaron).
11. La copia de seguridad restaura también desde
    ASAR, VPK, PK3, LOVE, MSI/CFB, YAFFS2 y
    Unreal PAK (no desde CP/M/ProDOS/WAD3: no
    cabe el nombre del manifiesto).
12. 30 extensiones de otra consola nuevas con
    aviso.
13. 30 no-juegos nuevos con aviso por familia.
14. Atajos Ctrl+E (exporta estado), Ctrl+G
    (captura PNG) y Ctrl+J (cambia de disco),
    también en el buscador.

Límites honestos: ASAR `unpacked` y VPK de
otros volúmenes no abren solos; CFB con streams
planos; YAFFS2 sin verificar ECC; CP/M sin
offset de pistas de sistema; WAD3 comprimido y
Unreal cifrado/no-zlib no abren; TOAST/MDF solo
disco crudo Mega-CD reconocible; SPR primer
frame; VAG mono; MP2 sin decodificar. Lectores
propios desde la estructura pública de cada
formato, con validación externa parcial
(`file`/`7z`/`ffmpeg` en VPK, PK3/LOVE, MSI/DOC,
PI1, WAV ADPCM y VAG) y sin validación externa
completa de ASAR, YAFFS2, CP/M, ProDOS, WAD3,
Unreal, SPR, texto FPGA/TI/MOS ni TOAST/MDF.
Nada de esto prueba compatibilidad total ni el
veredicto en Windows/iPhone, que sigue
pendiente.

## Novedades de la 3.22

Paquete con tres frentes integrados sobre la 3.21:
presentación de escritorio más barata (NTSC plano,
scanlines/blend/bleed con K16 partido, bloom
verificado y display con curva en dos pasadas),
Mega-CD HLE (la edad de la compensación de
handshake DMNA/RET se reinicia al cargar estado)
y ejes web (HFS clásico/JFFS2, PCK/RPA/XP3/BA2,
IMG/DAT, OVA/BOX, ECM/CISO, carátulas FLI/TXD y
más). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin
parches por juego y diseño retro intacto. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.22 en Chromium móvil](md2win_3.22_web_movil.png)

### Escritorio: NTSC, scanlines y bloom exactos más baratos

Solo cambia `api.c`, con identidad byte a byte:
discriminante 24/24 categorías y 4.691 casos
idénticos, pacing 14/14 e identidad de emulación
4/4. El NTSC pasa a bucles planos por etapa
(desenfoque, mezcla y dot crawl) con fallback al
bucle por pares sin memoria o en sitio; la escala
`int(c*k)` de scanlines/blend/bleed usa K16
partido en Kh/Kl, verificado en los 256 valores,
que vectoriza donde la forma entera directa no
ganaba; bloom y saturación usan forma float
verificada o clamp-tabla según el valor; el
display con curva se hace en dos pasadas
(remapeo delta a temporal y factor plano, tope
800 kpx) y el bilineal fx vertical en dos bucles
planos. A/B con nombres de igual longitud
re-medido en integración (máquina compartida):
scanlines directo 2,42-2,66x y envoltura
1,92-2,14x, NTSC 2,20-2,32x, source
CRT/arcade 1,76-1,80x, Nomad 1,48x, CRT-JP
1,36x, display con curva 1,17x
(2,22→1,90 ms), fx bilineal con scanlines
1,49-1,86x; controles LCD/vecino 0,99-1,01x y
una ganancia de layout de 1,37x en display
tabulado solo scanlines, ruta sin tocar, que no
se promete. Sin promesa de fluidez ni fps en
Windows: el cierre sigue siendo el contador de
presentados de Chaotix en el equipo de Efren, la
ruta vecino PAR sin shader no cambia (1,00x) y
en rutas caras manda la degradación adaptativa
de la 3.11. Caché de display hasta ~10 MB a
878x672. Sin cambio de formato de estado.

### Mega-CD HLE: la compensación DMNA/RET sobrevive a cargar estado

Solo cambia `megacd.c`. La compensación de
handshake DMNA/RET (las dos primeras lecturas de
observación de `$A12002`/`$FF8002` ven la
propiedad anterior de Word RAM si cambió dos
veces sin lectura intermedia) expira a los 8000
relojes master contados por un acumulador de
sesión fuera de `MCD`. Ese acumulador no se
reiniciaba al cargar un estado: la compensación
sí viaja en el estado, pero si en la sesión en
curso ya había expirado una compensación
anterior, cargar un estado guardado con la
compensación armada la borraba en el primer
avance, antes de las dos lecturas que debe
cubrir. Ahora la edad se reinicia en apagado,
inicialización y carga de estado, como ya hacía
el resto fraccional PCM, y al cargar se concede
la ventana completa de 8000 relojes.
Discriminante sintético por la vía real de la
puerta: base 17/25, candidato 25/25, con los
controles y el borde de expiración 8000/8001
idénticos. Regresión corta (Sonic CD, Earthworm
Jim, Fahrenheit y Lunar guardar) 64/64 ficheros
idénticos. Sin cambio de tamaño ni de formato de
estado: los estados anteriores cargan igual. No
se afirma que un título concreto dependiera del
defecto; la ruta exige guardar con el handshake
a medias y cargar tras una expiración previa en
la sesión. HLE sigue parcial: `CDCSETMODE` stub,
INT6 sin subcode real y sin promesa de 100 %
full-set Sega CD.

### Web: 13 defectos de ejes corregidos (solo template)

Discriminante móvil 390x844 de 130 líneas con
`errores=0` (118 cambian base→parche, 12
controles idénticos), unitarios 28/28 y regresión
25 OK con CSS idéntico y diseño retro intacto.
Drive sigue sin claves y `.rar` con error claro.

1. HFS clásico (`.hfs`, `.img`, renombrado y
   dentro de APM) y JFFS2 abren su contenido;
   antes error o basura como Mega Drive.
2. PCK de Godot v1/v2 y RPA de Ren'Py (lector
   pickle acotado, sin ejecutar nada) abren.
3. XP3 de Kirikiri y BA2 GNRL abren; BA2 DX10
   da la causa clara.
4. IMG VER2 de GTA y DAT de Fallout validando el
   árbol; el `.dat` genérico sigue como ROM.
5. OVA/BOX expanden el VMDK interior; los
   inválidos dan causa y el `.ovf` suelto avisa.
6. ECM solo, con cue (directo y por tallo) y en
   ZIP, y CISO como disco Mega-CD.
7. Carátulas FLI/FLC (primer fotograma) y TXD
   RenderWare.
8. ROM en texto xxd, hexdump -C y array C
   `.h`/`.inc`.
9. Pistas cue ADX de CRI, VOX Dialogic y crudos
   `s8/u8/s24le/be/s32le/be/f32be/f64le/be`.
10. La copia de seguridad restaura también desde
    HFS clásico, JFFS2, PCK, RPA, XP3, BA2, IMG
    y DAT.
11. 30 extensiones de otra consola nuevas con
    aviso.
12. 30 no-juegos nuevos con aviso por familia.
13. Atajos Ctrl+L (cargar estado), Ctrl+D
    (favorito) y Ctrl+B (controles táctiles),
    también en el buscador.

Límites honestos: HFS clásico sin overflow de
extents ni fork de recursos; JFFS2 solo
crudo/ceros/zlib sin verificar CRC; PCK cifrado
no y BA2 solo GNRL; IMG con relleno a sector;
ECM regenera EDC/ECC a cero y no verifica el pie,
así que no es el `.bin` exacto; TXD sin DXT ni
paleta de 4 bits; ADX solo estándar y VOX fijo a
8000 mono. Lectores propios desde la estructura
pública de cada formato, sin validación externa
completa de PCK/XP3/BA2/DAT/ECM/FLI/VOX/texto
(ADX sí validado con `file`/ffmpeg). Nada de
esto prueba compatibilidad total ni el veredicto
en Windows/iPhone, que sigue pendiente.


## Novedades de la 3.21

Paquete con tres frentes integrados sobre la 3.20:
presentación de escritorio más barata (caché de
display por canal, bilineal fx separable y NTSC
por punteros), Mega-CD HLE (el STOP del sub-CPU
ya no despierta con IRQ no entregables) y ejes
web (NTFS, HFS+/APM, sparse Android, POD/AFS,
carátulas TIM/PICT y más). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.21 en Chromium móvil](md2win_3.21_web_movil.png)

### Escritorio: display y fx exactos más baratos

La caché de display cambia de forma: con curva,
registro empaquetado de 8 bytes/píxel en un solo
flujo; sin curva, factor por canal/byte ya
resuelto en flujo plano vectorizable, incluyendo
LCD/Game Boy/scan-vertical sin viñeta. Misma
clave de 11 parámetros, construcción tras repetir
clave y bucle original fuera de rango o
alternando. El bilineal fx pasa a separable en
bytes RGB con forma delta exacta, NTSC avanza
por punteros y scanlines/ruido/sharp usan forma
aritmética solo cuando coincide con la tabla en
los 256 valores, comprobado en runtime. Todo
con identidad byte a byte: discriminante 19/19,
2.399 casos idénticos, pacing 14/14, identidad
de emulación 4/4. A/B con nombres de igual
longitud en máquina compartida (frente): display
LCD/Game Boy ~5,0-5,2x directo, scan+viñeta
~3,9x, máscara+viñeta ~2,9x, curva 1,30-1,35x,
bilineal fx x2 1,84-1,87x y x3 1,34-1,40x.
Re-medido en integración (nombres de igual
longitud): display LCD 1,45x, Game Boy 1,46x,
CRT 1,32x, source CRT 1,29x, xBRZ/HQ 1,08x,
NTSC 1,02-1,03x, fx bilineal x3 1,91x y x2
1,83x; resize y vecino x3 1,00-1,01x. Límites:
sin Windows aquí, no se promete fluidez hasta tu
prueba de Chaotix con presentados frente a
emulados; sin Pillow manda el PPM final de Tk en
rutas caras, donde sigue la degradación 3.11.
La caché usa hasta ~10,4 MB en el tope y tarda
unas llamadas en construirse (amortiza en ~3-7
fotogramas estables; alternando no se construye).

### Mega-CD: STOP del sub-CPU e IRQ entregables

El STOP del 68000 del sub-CPU despertaba con
cualquier latch IRQ pendiente, también con su
IEN apagado o nivel no mayor que la máscara SR.
Como INT4 se levanta 75 veces por segundo aunque
IEN4 esté apagado, todo STOP despertaba en
≤13,3 ms ejecutando el código siguiente sin
interrupción. Ahora el latch no entregable se
conserva y el sub-CPU solo despierta al tomar la
excepción entregable (IEN activo y nivel mayor
que la máscara), igual que ya hacía el principal;
al habilitar el IEN o llegar un nivel mayor,
despierta por la vía correcta. Sin cambio de
tamaño, offsets ni formato de estado.
Discriminante 17/26 en la base y 26/26 con el
parche; regresión corta 64/64 idéntica. Límites:
la BIOS HLE sigue parcial (`CDCSETMODE` stub,
INT6 sin subcode real, sin promesa 100%
full-set); el nivel 7 sin fuente no se inventa.

### Web: NTFS, HFS+, sparse, POD/AFS y más

Doce frentes de defectos probados base→parche,
solo en la plantilla web: discos NTFS (también
partición MBR 0x07) con lector propio
MFT/fixup/runs/sparse; HFS+ y APM con catálogo
B-tree; imagen sparse de Android `.simg`;
archivos de juego POD y AFS; carátulas TIM y
PICT; ROM en texto decimal/octal/binario/base36;
pistas cue IRCAM, PCM crudo y G.711; lista
multidisco `.lst/.txt` con orden y cola de
cambio de disco; copia de seguridad restaurable
desde NTFS/HFS+/POD/AFS/sparse; lotes de 30
extensiones de otra consola y 30 de no-juegos
que ya no entran en la biblioteca; y atajos
Ctrl+P, Ctrl+F y F1. Discriminante de 111
líneas con `errores=0`, unitarios 23/23,
regresión sin fallos y diseño retro intacto;
Drive sigue sin claves y `.rar` sigue con error
claro. Límites: NTFS comprimido/cifrado no
soportado; HFS+ sin overflow de extents ni
`decmpfs`; POD renombrado no prometido (sin
firma); PICT solo opcodes implementados;
PCM/G.711 con definición fija por extensión.

---

## Novedades de la 3.20

Paquete con tres frentes integrados sobre la 3.19:
presentación de escritorio más barata (caché de
geometría del display, EPX fusionado y scanlines
fx tabuladas), Mega-CD HLE (DRVOPEN ya cancela la
pausa de datos de ROMPAUSEON) y ejes web (VHDX,
romfs/minix, BIG/VIV/GOB, carátulas VTF/BLP/
TM2/TPL, IPS32 y más). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.20 en Chromium móvil](md2win_3.20_web_movil.png)

### Escritorio: caché de display y fx exactos

El display cachea su geometría y factores por
píxel (clave de 11 parámetros; solo se construye
tras repetir clave dos llamadas seguidas y fuera
de rango manda el bucle original), EPX se fusiona
a RGB en Scale2x x2 y en la segunda etapa x4 sin
curva, las scanlines fx usan tabla por fila exacta
y se abaratan NTSC por pares, bilineal fx, resize
con columnas cacheadas y source bleed/mono/ruido.
Todo con identidad byte a byte: discriminante
14/14, 1.823 casos idénticos, pacing 14/14,
identidad de emulación 4/4. A/B con nombres de
igual longitud en máquina compartida (frente):
display CRT con curva 1,37-1,39x, arcade vertical
1,36-1,38x, máscara+viñeta sin curva 2,64-2,82x,
Scale2x x2 con scanlines 1,61-1,88x, vecino x2
con scanlines 1,58-1,74x. Re-medido en
integración (una pasada, nombres de igual
longitud): display CRT 1,37x, resize dim100 1,05x, NTSC 1,03-1,08x, fx bilineal x3 1,10x y vecino x3 1,06x; controles LCD/Game Boy 1,00x, source CRT 0,99x, xBRZ/HQ 0,97x y fx bilineal x2 0,95x (layout del binario). Límites: sin Windows
aquí, no se promete fluidez hasta tu prueba de
Chaotix con presentados frente a emulados; la
ruta vecino PAR sin shader de ese vídeo no cambia
(1,00x en el frente) y el PPM final de Tk sigue
sobre el intervalo en rutas caras, donde manda la
degradación 3.11. La caché de display usa 7
bytes/píxel (tope ~9,1 MB).

### Mega-CD: DRVOPEN cancela la pausa de datos

DRVOPEN detenía la lectura CDC, tiraba la cola y
su INT5 y paraba el CD-DA, igual que CDCSTOP y el
cambio de disco, pero dejaba puesta la pausa de
datos de ROMPAUSEON. Con la bandeja abierta,
CDBSTAT byte0 valía 0 (pausa de una lectura ya
tirada) en vez de 5, y si el cierre llegaba con
DRVINIT sin pasar por el cambio de disco del
front-end, tras MSCPAUSEOFF la música sonaba con
byte0=0 en vez de 1. Una asignación lo corrige,
sin cambio de tamaño, offsets ni formato de
estado. Discriminante 16/19 en la base y 19/19
con el parche (fallan en la base exactamente los
3 casos de DRVOPEN tras ROMPAUSEON); regresión
corta 64/64 idéntica, incluida la ruta
ROMPAUSEON de Earthworm Jim. Límites: la BIOS
HLE sigue parcial (`CDCSETMODE` stub, INT6 sin
subcode real, sin promesa 100% full-set).

### Web: VHDX, romfs/minix, BIG/GOB y más

Doce frentes de defectos probados base→parche,
solo en la plantilla web: discos VHDX dinámicos
y fijos; sistemas de ficheros romfs y minix
v1/v2; archivos BIG/VIV (con RefPack) y GOB;
carátulas VTF, BLP, TM2/TIM2 y TPL; ROM en texto
Base91/Base62/Base16; parche IPS32 junto a su
ROM; pistas cue NIST SPHERE/PVF/HTK; copia de
seguridad restaurable desde romfs, minix, BIG y
VHDX (con arreglo del nombre 8.3 en FAT); lotes
de 30 extensiones de otra consola y 30 de
no-juegos que ya no entran en la biblioteca; y
atajos Ctrl+R (antes recargaba y perdía la
partida), Ctrl+M y Ctrl+1..4. Discriminante de
103 líneas con `errores=0`, unitarios 26/26,
regresión sin fallos y diseño retro intacto;
Drive sigue sin claves y `.rar` sigue con error
claro. Límites: VHDX diferencial da causa clara;
VHDX, romfs, BIG/GOB, VTF/BLP/TM2/TPL, IPS32 y
HTK están probados con escritores propios desde
la estructura pública sin validación externa;
la copia en GOB no se promete.

---

## Novedades de la 3.19

Paquete con tres frentes integrados sobre la 3.18:
presentación de escritorio más barata (display con
curva y tabulado, source sharp/saturación y fx),
Mega-CD HLE (el flag de vsync del principal ya
viaja en el estado guardado) y ejes web (discos
virtuales QCOW2/VDI/VMDK/DMG, exFAT, MPQ, BSA,
MDS/MDF, CSO/ZSO, carátulas y más). Solo causa
probada con discriminante propio; sin código de
otros emuladores, sin parches por juego y diseño
retro intacto. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 3.19 en Chromium móvil](md2win_3.19_web_movil.png)

### Escritorio: display, source y fx exactos

El display con curva ya no paga un clamp superior
inalcanzable en sus filas rápidas y desenvuelve el
ciclo principal; el display tabulado sin curva se
calcula aritméticamente donde es exacto (LCD/Game
Boy conserva su tabla porque salió más lenta); la
tabla delta con signo quita la rama de signo y la
división por byte en sharp, en la saturación del
source y en el ajuste de saturación fx; el vecino
fx con ratio entero no construye tabla de columnas
y EPX/croma separan bordes. Todo con guarda y
fallback original fuera de rango. Discriminante
12/12, 1.410 casos idénticos byte a byte, pacing
14/14, identidad de emulación 4/4. A/B con nombres
de igual longitud en máquina compartida, dos
pasadas del frente: display CRT con curva
1,27-1,38x, tabulado con rejilla sin curva
6,9-7,2x, source CRT 1,89-2,01x, xBRZ
3,17-3,27x, fx saturación 1,64-1,67x; controles
0,99-1,02x. Re-medido en integración (una pasada,
nombres de igual longitud): display CRT 1,28x,
source CRT 1,88x, xBRZ/HQ 3,22x, vecino fx x3
1,04x; controles resize/NTSC/bilineal 0,99-1,02x,
display LCD/Game Boy 0,97-0,98x y `rgb()` 0,79x
sin cambio de código (alineación/layout del
binario, +0,018 ms, documentado en el informe del
frente). Límites: sin Windows aquí, no se promete
fluidez hasta tu prueba de Chaotix con presentados
frente a emulados; la ruta RGB+vecino PAR de ese
vídeo apenas cambia y el shader con curva sin
Pillow sigue sobre el intervalo por el PPM final
de Tk, donde manda la degradación 3.11.

### Mega-CD: el vsync del principal viaja en el estado

La rutina BIOS `$308` (espera VSync del principal)
consumía un flag que vivía fuera del estado
guardado, mientras el gemelo del sub-CPU
(WAITVSYNC `$5F10`) sí viajaba. Guardar entre el
vblank y la espera y cargar tras consumirlo en
otra sesión alargaba la espera un fotograma;
cargar un estado anterior al vblank en una sesión
donde ya ocurrió la acortaba un fotograma. El flag
pasa al relleno tras `scd_mode` dentro del propio
estado: sin cambio de tamaño, offsets ni formato,
y los estados anteriores cargan con el flag a 0
como hasta ahora. Discriminante 17/21 en la base
y 21/21 con el parche (fallan en la base
exactamente los 4 casos de pérdida/fuga entre
sesiones); regresión corta 72/72 idéntica.
Límites: la BIOS HLE sigue parcial (`CDCSETMODE`
stub, INT6 sin subcode real) y los estados
guardados por la 3.18 o anteriores no recuperan
el flag.

### Web: discos virtuales, exFAT, MPQ/BSA y más

Diez frentes de defectos probados base→parche,
solo en la plantilla web: discos virtuales
QCOW2/VDI/VMDK/DMG (dispersos y comprimidos) que
se leen como disco crudo con sus particiones y
sistemas de ficheros; exFAT suelto y en partición;
archivos MPQ de Blizzard y BSA de Bethesda; disco
Alcohol `.mds`+`.mdf` y CSO/ZSO; carátulas Cineon,
PVR y PKM (ETC1 incluido); ROM en texto
Base64url/Base32hex/z-base-32/Crockford, que antes
jugaban basura; parche GDiff junto a su ROM; pista
DSD `.dsf/.dff` en el cue convertida a PCM de CD;
copia de seguridad restaurable desde MPQ, BSA,
exFAT y QCOW2; y lotes de 25 extensiones de otra
consola y 30 de no-juegos que ya no entran en la
biblioteca. Discriminante de 98 líneas con
`errores=0`, unitarios 25/25, regresión sin fallos
y diseño retro intacto; Drive sigue sin claves y
`.rar` sigue con error claro. Límites: HFS+ dentro
de DMG no se lee; backing QCOW2, VDI diferencial,
compresiones MPQ implode/Huffman/ADPCM y texturas
PVRTC/ASTC/DXT/ETC2/EAC dan causa clara; MPQ, BSA,
MDS, exFAT, Cineon, PVR, PKM y DFF están probados
con escritores/lectores independientes propios sin
validación externa en esta máquina.

## Novedades de la 3.18

Paquete con tres frentes integrados sobre la 3.17:
presentación de escritorio más barata (fx bilineal
separable, resize sin clamp, display LCD/Game Boy,
source smooth aritmético, NTSC y vecino fx),
Mega-CD HLE (el RTE directo del sub-CPU ya limpia
la marca de handler activo por el marco de
excepción) y ejes web (CramFS, discos
particionados MBR/GPT y VHD, carátulas DPX y de
editores, Z85/Base45, PAK/WAD/GRP/HOG, GDI y
más). Solo causa probada con discriminante propio;
sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.18 en Chromium móvil](md2win_3.18_web_movil.png)

### Escritorio: fx, resize, display y NTSC exactos

El fx bilineal sin curva interpolaba cada fila
fuente en cada fila de salida; ahora es separable
y cachea las dos filas fuente activas, con las
mismas fórmulas float. El resize `dim=100` ya no
paga un clamp por canal que nunca actúa
(interpolación de bytes con pesos en [0,1]); el
display tabulado LCD/Game Boy usa un solo factor
sin rejilla y no construye la tabla entera si no
se usa; la vertical de `sh_smooth` (sharp/bloom/
xBRZ/VHS/RF) sustituye tres cargas de LUT por
`c>>1`/`c>>2` exactos cuando las LUT son esas;
NTSC reutiliza su fila temporal sin `malloc` por
fotograma y resuelve los bordes solo en los
extremos; el vecino fx copia con `memcpy` las
filas de salida repetidas; el ajuste fx no calcula
el gris con saturación neutra ni carga LUT
identidad con brillo/contraste neutros, y `rgb()`
a escala 1 va con punteros. Discriminante 10/10,
1.137 casos idénticos byte a byte, pacing 14/14,
identidad de emulación 4/4. A/B con nombres de
igual longitud en máquina compartida, dos pasadas:
resize `dim100` 1,48-1,51x, fx bilineal x3
1,57-1,68x (x2 1,84-1,86x), NTSC 1,42-1,87x según
fuerza, display LCD 1,32-1,35x y Game Boy
1,29-1,33x, source 1,17-1,26x, vecino fx x3
1,18-1,19x, `rgb()` 1,92-2,22x; controles ~1,00x.
Re-medido en integración (una pasada, nombres de
igual longitud): resize 878x672 1,53x, fx bilineal
x3 2,22x, NTSC 1,43/1,88x, display LCD 1,74x,
vecino fx x3 1,97x, `rgb()` 1,79x; controles
dim55 1,00x y display CRT 0,99x.
Límites: sin Windows aquí, no se promete fluidez
hasta tu prueba de Chaotix con presentados frente
a emulados; la ruta RGB+vecino PAR de ese vídeo no
cambia salvo `rgb()`, el display con curva sigue
siendo el mayor coste con shader y el shader sin
Pillow sigue sobre el intervalo por el PPM final,
donde manda la degradación 3.11.

### Mega-CD HLE: RTE directo por el marco

Un handler IRQ del sub-CPU instalado parcheando su
entrada en la tabla BIOS se distingue de su epílogo
por una marca de activo. La 3.17 hizo que salir
encadenando al stub RTE de la BIOS limpiara la
marca según el marco de excepción, pero el RTE
directo seguía limpiándola por la máscara SR
actual: si dentro del handler saltaba otra
excepción (trap, división por cero…) y su handler
volvía con RTE, borraba la marca del anfitrión y
al salir por el epílogo el handler se reejecutaba,
en bucle si la excepción se repetía; y un handler
que cambiaba su máscara SR antes del RTE dejaba la
marca puesta y la siguiente IRQ de ese nivel se lo
saltaba (solo corría en alternas). Ahora las dos
salidas con RTE comparten el mismo criterio por el
marco (`sub_handler_exit`). Discriminante 15/25 a
25/25 y regresión corta 72/72 idéntica. Sin cambio
de formato de estado. `CDCSETMODE` sigue stub,
INT6 sin subcode real y HLE parcial: no se promete
compatibilidad total.

### Web: CramFS, particiones, GDI y más formatos

Once defectos probados, solo plantilla: imagen
CramFS (LE/BE, también en ZIP); disco particionado
MBR/GPT y `.vhd` fijo/dinámico con FAT/ext/CramFS/
SquashFS/ISO dentro de cada partición; carátula
DPX (primer elemento, 8/10/12/16 bits y float);
carátulas Sketch/Adobe XD/Procreate desde su vista
previa incrustada; ROM en texto Z85 y Base45;
archivos de juego de PC `.pak`/`.wad`/`.grp`/
`.hog` con lector de directorio propio; disco
`.gdi` con sus pistas (también en ZIP) con Cambiar
disco y sin guardar pistas en biblioteca; pistas
de audio `.caf`/`.w64`/`.voc`/`.8svx` en el cue y
WAVE RF64/BW64 con lector propio; copia de
seguridad en `.tar.lz4/.tar.lzma/.tar.sz`,
`.cramfs` y `.pak`, detectada por contenido y
restaurable; 25 extensiones de otra consola/
virtual/FPGA y 30 no-juegos nuevos avisados en vez
de jugar basura. Discriminante 99 líneas
errores=0, unitarios 25/25, diseño retro intacto y
Drive sin claves. Límites: VHD diferencial y
VHDX/VMDK/QCOW con causa clara, DPX sin RLE/YCbCr
ni orientaciones 4-7, Sketch/XD/Procreate solo
vista previa PNG/JPEG, CAF solo lpcm, VOC sin
ADPCM propietario, 8SVX mono, `.rar` con error
claro.

## Novedades de la 3.17

Paquete con tres frentes integrados sobre la 3.16:
presentación de escritorio más barata (resize y
display exactos en C, zoom entero en un paso),
Mega-CD HLE (IRQ del sub-CPU encadenada al stub
ya no se pierde en fotogramas alternos) y ejes
web (ext2/3/4, SquashFS/AppImage, PSB/Aseprite,
EXR/KTX y más). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.17 en Chromium móvil](md2win_3.17_web_movil.png)

### Escritorio: resize, display y zoom exactos

El resize con `dim==100` dividía en float por
canal; ahora esa ruta vectoriza, con identidad
probada exhaustivamente sobre los 1.140.850.689
floats en [0,512]. El display de xBRZ/HQ es
identidad `memcpy` y el de curva (CRT/VHS/RF/TV/
PVM/trinitron/arcade) ya no carga ni multiplica
una constante por píxel; el blur horizontal va
con punteros y la ruta fx tabula la columna
origen sin división de 64 bits por píxel. En el
frontend, el vecino entero puro (cuadrado
x2/x3/x4 sin Pillow) se hace en un solo
`copy -zoom`. Discriminante 915 casos idénticos
byte a byte, pacing 14/14, identidad de
emulación 4/4. A/B con nombres de igual longitud
en máquina compartida: resize 878x672
2,53→1,94 ms, display xBRZ 4,08→2,12, fx
Scale2x 1,49→0,68, vecino cuadrado x3
6,03→4,70 ms; controles ~1,00x. Límites: sin
Windows aquí, no se promete fluidez hasta tu
prueba de Chaotix con presentados frente a
emulados; RGB+vecino PAR o Pillow bilineal no
cambian y el shader sin Pillow sigue sobre el
intervalo por el PPM final, donde manda la
degradación 3.11.

### Mega-CD HLE: IRQ encadenada al stub BIOS

Un handler IRQ del sub-CPU instalado parcheando
su entrada en la tabla BIOS que salía encadenando
al handler anterior guardado —para INT5, el stub
RTE de la BIOS, ruta de Fahrenheit— dejaba puesta
la marca de handler activo, así que la siguiente
IRQ de ese nivel se trataba como epílogo y el
handler solo corría en IRQ alternas. Ahora salir
por el stub limpia la marca del nivel activo.
Discriminante 13/21 a 21/21 y regresión corta
72/72 idéntica. Sin cambio de formato de estado.
`CDCSETMODE` sigue stub, INT6 sin subcode real y
HLE parcial: no se promete compatibilidad total.

### Web: ext, SquashFS, carátulas y más formatos

Diez defectos probados, solo plantilla:
imagen ext2/ext3/ext4 con lector propio
(indirectos y extents, también en ZIP);
SquashFS/`.snap`/`.AppImage` zlib/xz/zstd;
carátulas PSB y Aseprite (primer frame);
carátulas EXR scanline, KTX1 sin comprimir y
PIC/RGBE/XYZE, con el HDR existente ya sin salir
casi negro; listas LPL/JSPF/XSP/OPML multidisco
con Cambiar disco; copia de seguridad en
`.tar.xz/.tar.bz2/.tar.zst/.cab/.cpio/.ar`, sin
extensión o renombrada, detectada por contenido
y restaurable; ROM en texto quoted-printable y
data URI; 25 extensiones de otra
consola/estado/película y 30 no-juegos nuevos
avisados en vez de jugar basura; atajos con foco
en campo de texto interceptados. Discriminante
101 líneas errores=0, unitarios 17/17, regresión
44 OK, diseño retro intacto y Drive sin claves.
Límites: SquashFS LZMA/LZO/LZ4 con causa clara,
EXR sin tiled/PIZ, KTX2 ilegible, Aseprite solo
primer frame, `.rar` con error claro.


## Novedades de la 3.16

Paquete con tres frentes integrados sobre la 3.15:
presentación de escritorio más barata (resize
separable y display sin curva tabulado), Mega-CD
HLE (IRQ del sub-CPU ya no se pierde en rutinas
BIOS) y ejes web (LZH, UDF/Rock Ridge, FAT,
MacBinary y más). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 3.16 en Chromium móvil](md2win_3.16_web_movil.png)

### Escritorio: resize separable y display tabulado

A PAR x3 sin Pillow el shader CRT costaba ~28,5 ms:
el resize repetía la interpolación horizontal de
cada fila fuente en cada fila de salida y el
display sin curva interpolaba aunque con curva 0
el remapeo es la identidad. Ahora `md_resize_rgb`
es separable al ampliar (horizontal por fila fuente
una vez, mismas expresiones float y valores ya
redondeados) y `md_shader_display` sin curva
tabula factores y escala (LCD/Game Boy/Game Gear/
Nomad/xBRZ, con y sin Pillow); con curva manda el
bucle anterior, medido sin ganancia. Discriminante
6/6 con 4.446 casos byte a byte e identidad Tk en
56 escenarios, pacing 14/14, identidad de
emulación 4/4. A/B entrelazado con nombres de
igual longitud en máquina compartida: resize
6,98→2,53 ms, display LCD 6,73→4,25, render sin
Pillow CRT 29,14→24,30 y LCD 23,70→17,26 ms.
Límites: sin Windows aquí, no se promete fluidez
hasta tu prueba de Chaotix con presentados frente
a emulados; su ruta probable RGB+vecino no cambia
(control 1,00x) y lo que queda a x3 es PPM/display
con curva, donde manda la degradación 3.11.

### Mega-CD HLE: IRQ del sub-CPU en rutinas BIOS

Una IRQ entregable del sub-CPU que llegaba con el
PC en una entrada de rutina BIOS HLE (BURAM,
`$5F1C`, CDBIOS) se ejecutaba después de la
rutina; si era CDCSTOP/DRVOPEN/ROMREAD o
SCDSTOP/SCDINIT, la IRQ pendiente se perdía
entera al limpiar la rutina su latch o apagar su
IEN. Ahora el intercept devuelve el paso y la
excepción se toma con ese PC; el RTE vuelve a la
entrada y entonces corre la rutina. Bajo la
máscara SR o con IEN apagado, comportamiento
anterior y latch conservado. Discriminante
30/47 a 47/47 y regresión corta 72/72 idéntica.
Sin cambio de formato de estado. `CDCSETMODE`
sigue stub, INT6 sin subcode real y HLE parcial:
no se promete compatibilidad total.

### Web: LZH, UDF, FAT y más formatos

Diez defectos probados, solo template: LZH/LHA
con decodificador propio y CRC por entrada; ISO
UDF y Rock Ridge con nombres largos; imágenes
FAT12/16/32 con LFN y subdirectorios; MacBinary/
AppleSingle abren su data fork; PEM/PGP armor y
Base58 solo si el contenido es reconocible (un
certificado real sigue con causa y sin guardar);
listas `.zpl/.kpl/.aimppl/.strm` con cola de
discos; carátulas XCF y alias IFF/VDA/ICB/VST/
BW/RGBA/Sun/OTB; copia de seguridad en
`.7z/.tar/.tar.gz` que ahora restaura; 29 ROM de
otra consola y 35 no-juegos nuevos avisados sin
guardar. Discriminante 108 líneas errores=0,
unitarios 19/19, regresión 42 OK, retro intacto,
Drive sin claves y `.rar` con error claro.
Límites: UDF 2.50 con partición de metadatos da
causa clara, LZH solo métodos lh0/lh5/lh6/lh7,
XCF 8 bits/RLE.

### Regresiones de la 3.16

Autoprueba OK, MD12 12/12 idéntico a la 3.15,
32X 9/9 idéntico hash/RMS/estado, batería
Mega-CD 28/28 (PNG 410/410, WAV 27/28 con solo
fase en Surgical Strike por la entrega IRQ
intencionada, .brm 5/5, estados 2/2) y web móvil 390×844 sin errores
con captura inspeccionada. Sin cambio de formato
de estado.

## Novedades de la 3.15

Paquete con tres frentes integrados sobre la 3.14:
etapa source del shader sin Pillow en C, Mega-CD
HLE (IRQ del principal ya no se pierde en rutinas
BIOS) y ejes web (7z/ZIP con contraseña AES,
ISO9660, correo con adjuntos y más). Solo causa
probada con discriminante propio; sin código de
otros emuladores, sin parches por juego y diseño
retro intacto. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 3.15 en Chromium móvil](md2win_3.15_web_movil.png)

### Escritorio: shader sin Pillow en C

La etapa source del shader en Python costaba a
320×224: CRT 13,3 ms, VHS 16,8, xBRZ/HQ 18,8 y
CRT europeo 22,5, el intervalo NTSC entero antes
de escalar o emular, solo sin Pillow. Ahora diez
funciones en `api.c` reproducen cada etapa byte a
byte con las mismas LUT; reserva Python si el
núcleo es antiguo y ruta con Pillow intacta.
Discriminante 22/22, identidad en 751 casos,
identidad de emulación 4/4 y pacing 14/14. A/B
nombres de igual longitud: CRT 13,02→2,39 ms,
VHS 17,19→3,23, CRT europeo 22,32→3,30, xBRZ
19,21→2,65; render PAR x3 CRT+vecino
39,99→28,12 ms. Límites: sin Windows aquí, no se
promete fluidez hasta tu prueba de Chaotix con
presentados frente a emulados; lo que queda a x3
es PPM/display, donde manda la degradación 3.11.

### Mega-CD HLE: IRQ en rutinas BIOS del principal

Una IRQ entregable (VINT/HINT/EXT) que llegaba
con el PC en una entrada de rutina BIOS HLE se
perdía en modo intérprete: el intercept consumía
el paso y al siguiente fotograma el latch ya no
existía; en la espera VSync `$308` el handler de
paleta no corría ese fotograma. Ahora el
intercept devuelve el paso y `m68k_step` toma la
excepción con ese PC; el RTE vuelve a la rutina.
Bajo la máscara SR, comportamiento anterior.
Discriminante 21/35 a 35/35 y regresión corta
72/72 idéntica. Sin cambio de formato de estado.
`CDCSETMODE` sigue stub, INT6 sin subcode y HLE
parcial: no se promete compatibilidad total.

### Web: contraseñas AES y más formatos

Diez defectos probados, solo template: 7z con
contraseña (contenido y cabecera cifrada) con
AES-256 propio y clave pedida una vez sin
guardarla; ZIP AES WinZip AE-1/AE-2 con HMAC
verificado; ISO9660/Joliet de datos con ROM;
correo `.eml`/`.mbox` con ROM adjunta; ROM en
texto Ascii85/Base85/Base32; carátulas farbfeld,
Sixel y PFM; listas `.b4s/.wax/.wmx/.wvx` con
cola de discos; 27 ROM de otra consola y 34
no-juegos avisados sin guardar; copia de
seguridad recomprimida que ahora restaura.
Discriminante 100 líneas errores=0, unitarios
18, regresión 78/78, retro intacto, Drive sin
claves y `.rar` con error claro. Límites: ISO sin
Rock Ridge/UDF, correo solo adjuntos con nombre.

### Regresiones de la 3.15

Autoprueba OK, MD12 12/12 idéntico a la 3.14,
32X 9/9 idéntico hash/RMS/estado, batería
Mega-CD 28/28 y web móvil 390×844 sin errores
con captura inspeccionada. Sin cambio de formato
de estado.

## Novedades de la 3.14

Paquete con tres frentes integrados sobre la 3.13:
NTSC compuesto/S-Video y scanlines del preset CRT
en C en el núcleo, Mega-CD HLE (WAITVSYNC del
sub-CPU ya no bloquea las IRQ hasta el vblank) y
ejes web (RPM, XAR/.pkg, ZIP con contraseña
ZipCrypto y más formatos). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.14 en Chromium móvil](md2win_3.14_web_movil.png)

### Escritorio: NTSC y scanlines en C

Seguimiento del pacing de la 3.8-3.13. El coste
de presentación que quedaba era Python: compuesto
NTSC 4,23 ms y S-Video 2,39 ms a 320×224 por
fotograma, más que el núcleo Mega Drive, y
scanlines 1,79 ms a 878×672. Ahora las tres
funciones viven en C en `api.c`, byte a byte
idénticas a las de Python de la 3.13, con reserva
Python automática si el núcleo es antiguo.
Discriminante 16/16 (NTSC idéntico en 300 casos,
scanlines en 180, render completo en Tk real con
píxeles idénticos en 9 escenarios), identidad de
emulación 4/4 y regresión de pacing 14/14. A/B en
la máquina compartida con nombres de igual
longitud: compuesto 4,33→0,76 ms, S-Video
2,44→0,44 ms, scanlines 1,79→0,96 ms; compuesto
con vecino a PAR x3 sin Pillow 10,18→6,59 ms.
Límites: sin Windows aquí, no se promete fluidez
en tu equipo hasta tu prueba de Chaotix mirando
presentados frente a emulados; si tu ruta es RGB
con vecino sin preset CRT este cambio no la toca, y
compuesto con bilineal sin Pillow a x3 sigue sobre
el intervalo, donde manda la degradación
adaptativa de la 3.11.

### Mega-CD HLE: IRQ durante WAITVSYNC

WAITVSYNC del sub-CPU (`$5F10`) bloqueaba la
entrega de IRQ hasta el vblank: el intercept
devolvía siempre «espera» sin vsync y ningún
handler entregable corría durante la espera,
aunque WAITVSYNC es una rutina BIOS con
interrupciones habilitadas, no un STOP. Ahora, si
hay IRQ entregable (latch, IEN puesto, nivel sobre
la máscara SR), se toma la excepción con el PC de
la espera en el marco y el RTE vuelve a `$5F10`,
donde la espera se repone; con IEN apagado o bajo
la máscara espera como antes y conserva el latch.
Discriminante 22/31 a 31/31 y regresión corta
54/58 idéntica, con la diferencia intencionada
declarada e inspeccionada: Sonic CD va ligeramente
adelantado de fase porque los handlers ahora
corren durante la espera, sin corrupción. Sin
cambio de formato de estado. No se afirma que un
título concreto dependiera del defecto.
`CDCSETMODE` sigue stub, INT6 sin subcode real y
la HLE sigue parcial sin promesa de 100 % de
ningún fullset.

### Web: RPM, XAR, ZipCrypto y más

Diez defectos probados y corregidos solo en el
template, diseño retro intacto: RPM se abre con
lector propio (payload cpio gz/xz/bz2/lzma/zstd/
none), XAR/.pkg con lector XAR, ZIP ZipCrypto se
descifra pidiendo la clave una vez sin guardarla
(AES con causa nombrada), ROM en texto
xxencode/BinHex/yEnc con CRC verificado,
carátulas ILBM/LBM/DCX/JNG/FITS/MacPaint/PNTG,
listas `.smil`/`.ram`/`.dpl` como multidisco,
29 no-juegos nuevos avisados por familia sin
guardar, 15 comprimidos sin ruta con error claro,
trucos PAR sin dos puntos aceptados y copia de
seguridad que ya no pierde ajustes por juego al
restaurar. Discriminante de 87 líneas con
errores=0, unitarios 15/15 y regresión web 70/70.
Límites: RPM solo payload cpio sin verificar firma
ni scripts, ZipCrypto solo tradicional, BinHex
solo data fork, ILBM sin HAM, DCX primera página,
JNG sin alfa, brotli/lzo sin decodificador y
`.rar` con su error claro.

## Novedades de la 3.13

Paquete con tres frentes integrados sobre la 3.12:
presentación bilineal sin Pillow mucho más barata
en el núcleo, Mega-CD HLE (un handler de excepción
del sub-CPU instalado en la tabla de saltos BIOS ya
se ejecuta) y ejes web (ar/.deb, lzip, xdelta,
discos .toc y más formatos). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.13 en Chromium móvil](md2win_3.13_web_movil.png)

### Escritorio: bilineal sin Pillow más barato

Seguimiento del pacing de la 3.8-3.12. Tras
abaratar las cadenas de presentación, la ruta cara
restante era el resize bilineal del núcleo sin
Pillow, que repetía división y floor por píxel:
a 878×672 costaba 22,6 ms solo el resize, sobre el
intervalo NTSC de 16,69 ms. Ahora tabula columnas
una vez por llamada con la misma fórmula y las
mismas expresiones por canal: 22,6 a 7,0 ms en esa
medida A/B de la máquina compartida, y el render
bilineal sin Pillow x3 de 34,9 a 23,0 ms.
Discriminante 11/11 con píxeles idénticos en 88
casos de resize y 10 escenarios de render,
identidad de emulación 3/3 y regresión de pacing
14/14. Límites: sin Windows aquí, no se promete
fluidez en tu equipo hasta tu prueba de Chaotix
mirando presentados frente a emulados; si tu ruta
es Pillow bilineal o vecino sin Pillow este cambio
no la toca, y a x3 sin Pillow el render sigue sobre
el intervalo por el parseo final, donde manda la
degradación adaptativa de la 3.11.

### Mega-CD HLE: handlers de excepción de la tabla

Un handler de excepción del sub-CPU instalado
parcheando el operando de la tabla de saltos BIOS
(bus/address/illegal/div0/chk/trapv/trace/line-A/
line-F) nunca se ejecutaba: el intercept paraba el
sub sin mirar el operando, aunque las entradas
vecinas de la misma tabla (IRQ, traps) sí lo
respetan. Ahora, si la entrada es un jmp a un
handler distinto de la propia entrada, se ejecuta
ese jmp; el stub por defecto sigue parando el sub
como antes. Discriminante 8/12 a 12/12 y regresión
corta 58/58 idéntica, sin cambio de formato de
estado. No se afirma que un juego de la batería
instale handlers así: la regresión idéntica dice
que esas rutas no caen en el caso. `CDCSETMODE`
sigue stub, INT6 sin subcode real y la HLE sigue
parcial sin promesa de 100 % de ningún fullset.

### Web: ar, lzip, xdelta, .toc y más

Diez defectos probados, solo template: lector
ar/.a/.deb propio (el .deb solo lee su data.tar),
lzip `.lz` con CRC32 verificado para ROM, disco,
tar.lz y pista cue, parche xdelta/VCDIFF aplicado
a su ROM con Adler32, disco cdrdao `.toc`+bin/wav,
listas `.wpl`/`.asx` como `.m3u` con cambio de
disco, carátulas ICNS/RAS/SGI/RGB/XWD, 25
no-juegos nuevos avisados sin abrir ni guardar,
tar v7/checksum firmado/enlace adelantado sin
perder la ROM, ZIP autoextraíble y nombre Unicode
extra sin mojibake, y en input F5/F8/F9 ya no
repiten en ráfaga ni llegan direcciones opuestas
al núcleo. Discriminante de 66 líneas sin errores,
unitarios 27/27 y regresión 61/61, diseño retro
intacto y Drive sin claves. Límites: ar thin no,
xdelta sin compresión secundaria ni tabla propia,
`.toc` subconjunto cdrdao, ICNS solo PNG, SGI de
16 bpp no, ZIP multivolumen sin ruta y opuestas
en neutro, no last-win. `.rar` sigue sin ruta
limpia.

### Regresiones de la 3.13

Autoprueba OK. MD12 12/12 idéntico a la 3.12 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 con salida 0 incluido
`supreme_swap`, idéntica a la 3.12 en PNG, WAV,
`.brm` y estados. Web móvil 390×844 con título
3.13, Coffee nb=71680 y 0 errores, captura
inspeccionada con el diseño retro intacto. Sin
cambio de formato de estado: los estados de la
3.12 cargan tal cual.

## Novedades de la 3.12

Paquete con tres frentes integrados sobre la 3.11:
presentación de escritorio más barata en las
cadenas con subsample (entrelazado doble y PAR
sin Pillow ya no crean una imagen nueva por paso
y fotograma), Mega-CD HLE (escribir el byte bajo
de SBRQ/SRES ya no re-dispara INT2) y ejes web
(Snappy `.sz`, CPIO, volúmenes partidos, ROM en
texto, turbo/autofire y más formatos). Solo causa
probada con discriminante propio; sin código de
otros emuladores, sin parches por juego y diseño
retro intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.12 en Chromium móvil](md2win_3.12_web_movil.png)

### Escritorio: cadenas de presentación reutilizadas

Seguimiento del pacing de la 3.8-3.11. La 3.10
y la 3.11 reutilizaron destinos para el vecino
racional y el zoom entero, pero las cadenas con
subsample seguían creando una PhotoImage nueva
por paso y por fotograma. Medido en Tk real con
intervalo NTSC de 16,69 ms: Sonic 2 2P cuadrado
x3 pasaba de 21,9 a 9,4 ms, vecino PAR doble sin
Pillow de 27,4 a 16,2 ms, y las cadenas con
bilineal/Scale2x o filtro del núcleo también
bajan. Ahora cada paso zoom/subsample puro se
copia sobre destinos reutilizados, eligiendo el
orden de ejes con menos píxeles tocados, y la
etiqueta no se reconfigura si la imagen
reutilizada es el mismo objeto y tamaño, lo que
también ahorra en la ruta de Chaotix.
Discriminante 26/26 con píxeles idénticos en 13
escenarios, regresión de pacing 14/14 e
identidad de emulación 3/3. Límites: sin Windows
aquí, no se promete fluidez en tu equipo hasta
tu prueba de Chaotix mirando presentados frente
a emulados; algunas cadenas con bilineal siguen
sobre el intervalo en la máquina compartida y
ahí manda la degradación adaptativa de la 3.11.

### Mega-CD HLE: el byte bajo ya no re-dispara INT2

Escribir el byte bajo `$A12001` (SBRQ/SRES, el
procedimiento oficial `$00/$03/$01`) re-disparaba
INT2 si el bit IFL2 estaba latcheado, porque la
palabra reconstruida al escribir por byte volvía
a dispararlo aunque ese byte no pone el bit en
el bus. En la ventana en que la IRQ ya está
seleccionada para entrega eso duplicaba el
handler de nivel 2 por un solo disparo. Ahora
ese disparo lleva el mismo guard de byte que ya
tenían RES0/DD; palabra y byte alto disparan
como siempre. Discriminante 23/28 a 28/28 y
regresión corta 58/58 idéntica, sin cambio de
formato de estado. `CDCSETMODE` sigue stub,
INT6 sin subcode real y la HLE sigue parcial
sin promesa de 100 % de ningún fullset.

### Web: Snappy, CPIO, partidos, texto y turbo

Diez defectos probados, solo template: Snappy
`.sz` con CRC32C verificado (ROM, disco y pista
cue; antes jugaba basura), lector CPIO
newc/crc/odc con enlaces y disco cue+bin dentro,
volúmenes partidos `.001/.002` y `.part1`
seleccionados juntos se unen (si falta una parte
se dice cuál), ROM en texto `.b64`, `.hex/.ihex`,
`.srec/.s19` y `.uue` decodificada con checksum
donde aplica, carátulas WBMP/MNG/CUR/ANI, 25
no-juegos nuevos avisados sin abrir ni guardar,
nueva opción Turbo/autofire en Ajustes (2
fotogramas sí, 2 no, persistente), tar sparse
GNU/pax y longlink sin perder la ROM, filtros
BCJ de 7z para ARM/ARMT/ARM64/PPC/SPARC y
Swap2/Swap4, y listas `.pls`/`.xspf` como
`.m3u` con cambio de disco. Discriminante de 74
líneas sin errores, unitarios 23/23 y regresión
74/74, diseño retro intacto y Drive sin claves.
Límites: Snappy crudo solo por extensión, CPIO
binario antiguo no se lee, el volumen partido
exige la serie completa, MNG solo primer
fotograma, turbo a ritmo fijo y BCJ IA64/BCJ2/
PPMd siguen con error claro. `.rar` sigue sin
ruta limpia.

### Regresiones de la 3.12

Autoprueba OK. MD12 12/12 idéntico a la 3.11 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 con salida 0 incluido
`supreme_swap`, idéntica a la 3.11 en PNG, WAV,
`.brm` y estados. Web móvil 390×844 con título
3.12, Coffee nb=71680 y 0 errores, captura
inspeccionada con el diseño retro intacto. Sin
cambio de formato de estado: los estados de la
3.11 cargan tal cual.

## Novedades de la 3.11

Paquete con tres frentes integrados sobre la 3.10:
presentación de escritorio que se degrada sola si
los fotogramas presentados no siguen a los
emulados (shader, bilineal y compuesto bajan un
escalón con histéresis, sin tocar tu
configuración), Mega-CD HLE (espiar la puerta en
el visor de memoria ya no tiene efectos
laterales) y ejes web (`.Z`, LZ4 legacy, cue
MOTOROLA, carátulas SVGZ/APNG, estados
`.ssN/.stN`, atajos y exportar ROM de la
biblioteca). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.11 en Chromium móvil](md2win_3.11_web_movil.png)

### Escritorio: presentación adaptativa

Seguimiento del pacing de la 3.8-3.10 y del
vídeo de Chaotix con presentados muy por debajo
de emulados. Medido en Tk real a 878×672 con
núcleo de 7,3 ms e intervalo de 16,69 ms, las
rutas que la 3.10 no tocaba superan el
intervalo: bilineal con shader CRT 19,6-25,8 ms,
otros shaders 17,9-25,8, shader sin Pillow
54,9-84,6, bilineal sin Pillow 35,7-48,9,
lanczos 15,0-15,2 y compuesto con bilineal
13,1-13,4; a PAR ×4 todo crece. Ahora, si los
presentados quedan por debajo del 92 % de los
emulados dos ventanas de 1 s seguidas, la
presentación baja un escalón (shader fuera,
bilineal/lanczos a vecino, compuesto a RGB,
preset a ninguno), con déficit severo un escalón
por ventana; avance rápido o velocidad distinta
de 100 % no cuentan, y si el cuello es el núcleo
(emulados y presentados parejos) no degrada. No
toca tu configuración guardada ni los menús, la
barra de estado avisa «presentación reducida» y
no vuelve a subir en la misma partida para no
oscilar; cambiar opciones de vídeo o abrir otro
juego reinicia. Además el zoom entero clásico
reutiliza destino: 12,3 a 4,8 ms a 960×672 con
píxeles idénticos 6/6. Discriminante 38/38,
simulación con costes medidos de 60/30 a 61/60
en las rutas caras, regresión de pacing 14/14 e
identidad de emulación 3/3. Límites: sin Windows
aquí, no se promete fluidez en tu equipo hasta
tu prueba de Chaotix; si tu ruta es vecino sin
Pillow sin shader no hay escalones que bajar, la
degradación es pegajosa tras un tirón de 2 s
hasta cambiar opción o juego, y el indicador no
se ve en pantalla completa (queda en el log).

### Mega-CD HLE: espiar la puerta sin tocarla

El visor de memoria promete espiar sin efectos
laterales y que la E/S devuelve 0, pero la
puerta Mega-CD se espiaba con la lectura real:
mirar `$A12009` avanzaba el puntero host del CDC
y agotaba el sector preparado (el juego recibía
`$FFFF` en vez de sus datos), y mirar
`$A12002/03` consumía las observaciones del
handshake DMNA/RET sin que el principal hubiera
leído. Ahora la puerta `$A12000-$A120FF` se
espía como el resto de la E/S, con valor 0, y
BIOS, PRG-RAM, Word RAM y cartucho se siguen
espiando de verdad; la lectura real del juego
no cambia. Discriminante sintético propio: base
18/38, parche 38/38, controles idénticos.
Regresión corta 58/58 ficheros idénticos,
incluida la `.brm` de Lunar. Sin cambio de
tamaño ni formato de estado. Límites: es un
defecto del visor, sin abrirlo sobre la puerta
en plena partida ya iba bien, y el visor ya no
muestra valores de la puerta; `CDCSETMODE`
sigue stub sin causa probada e INT6 sigue sin
subcode real; el HLE sigue parcial y no se
promete el 100 % de ningún fullset.

### Web: .Z, LZ4 legacy, atajos y exportar ROM

Diez defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido.
Lector `.Z` de Unix compress propio para ROM,
disco, zip, `.tar.Z`, renombrado por firma y
pista de cue; LZ4 legacy de bloques dependientes
en ROM y `.tar.lz4`; cue `MOTOROLA` big-endian
entra como BINARY. Carátulas SVGZ y APNG como
sidecar, también en zip. Estados
`.ssN/.stN/.savestate` junto a su juego o
sueltos se importan y cargan. No-juegos nuevos
avisados con causa y sin guardar, entre ellos
`.cso/.gcz/.wux/.xbe/.d88/.ima/.isz/.scr/.reg`.
Sidecar con doble extensión o sufijo box-front
casa con su juego. Atajos Ctrl/Cmd+S guardar,
Ctrl/Cmd+O abrir, Alt+Enter pantalla completa y
Esc pausa. Exportar ROM de la biblioteca con ⬇
por fila sin abrirla. Tar con hardlink o symlink
se resuelve dentro del propio tar. Discriminante
en Chromium móvil 390×844 con 0 errores,
unitarios `.Z`/LZ4 12/12, smoke móvil sin
errores y regresión 70/70, diseño retro intacto.
Límites: `.Z` sin checksum (cierta corrupción
indetectable, tope 160 MB), LZ4 legacy sin
validación externa en esta máquina, MOTOROLA
probado en pista de datos, SVGZ según navegador,
enlace tar solo a entradas anteriores, Esc en
pantalla completa sale de ella, `.rar` sigue sin
ruta limpia y Drive sigue sin claves.

### Regresiones de la 3.11

Autoprueba OK, MD12 12/12 idéntico a la 3.10,
32X 9/9 idéntico hash/RMS/estado y batería
Mega-CD de cierre 28/28 exit 0 (incluido el
cambio de disco real) con PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos a la 3.10,
logs solo tiempos. Sin cambio de formato de estado.
Pendiente el veredicto en Windows/iPhone, en
especial Chaotix con el contador de presentados
y si la presentación reducida llega a activarse.

## Novedades de la 3.10

Paquete con tres frentes integrados sobre la 3.9:
pacing de escritorio (el cebado del colchón de
audio ya no salta fotogramas sin presentar y la
presentación PAR ×3 sin Pillow cuesta un tercio),
Mega-CD HLE (INT5 se re-levanta por los frames
CDC que quedan en cola) y ejes web (`.zst`,
renombrados por firma, carátulas DDS/HDR/KRA/ORA,
`.brm`/`.state` junto a su juego, pegar carátula,
grabar vídeo y F6/F7). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir
a GitHub/Pages.

![Web 3.10 en Chromium móvil](md2win_3.10_web_movil.png)

### Escritorio: cebar el audio sin saltar juego

Seguimiento del pacing de la 3.8 y la 3.9. Al
arrancar o cargar, despausar, soltar el avance
rápido, volver al 100 %, encender el sonido o
tras un tirón del sistema que vaciara la cola,
el cebado del colchón de audio emulaba una
ráfaga de hasta 6 fotogramas NTSC de golpe y
presentaba solo el último: unos 100 ms de juego
sin ver, con el mismo input repetido, el salto
único que la 3.8 dejó como límite. El colchón
exige bytes en la cola, no saltar juego: ahora
se rellena con silencio alineado a la trama
estéreo hasta el mismo nivel de colchón y se
emula y presenta 1 fotograma como en régimen.
Coste honesto: un hueco de silencio de hasta
~76 ms en esos momentos; la latencia audio/vídeo
no cambia y con colchón ya presente no se
inserta silencio. Discriminante 29/29: cebado
NTSC base 6 fotogramas de golpe, parche 1;
régimen de 10 s con presentados idénticos y sin
underrun; reanudar, soltar avance rápido, tirón
de 90 ms y PAL igual. Regresión de pacing 14/14
e identidad de emulación 2/2 (Chaotix 32X y
Sonic 2, hash/RMS/estado idénticos); el núcleo
no cambia por este frente y no hay cambio de
formato de estado. Límites: sin Windows aquí, no
se promete fluidez en tu equipo hasta tu prueba
de Chaotix mirando presentados frente a
emulados, y pausar/reanudar puede oírse ese
hueco breve de silencio.

Y el vídeo de Chaotix con emulados 54-60 pero
presentados solo 32-34 tiene causa medida: a
878×672 (PAR ×3, el defecto) sin Pillow, la ruta
de presentación creaba 3 imágenes Tk por
fotograma con un intermedio de 3520 px y costaba
22,1 ms en esta máquina, más que el propio
núcleo en juego (7,3 ms); la simulación con el
pacer real reproduce sus contadores (59,8
emulados, 32,9 presentados). Ahora los mismos
pasos zoom/subsample copian sobre destinos
reutilizados: 8,1 ms, con identidad de píxeles
6/6 (PAR NTSC/PAL, H32, ×2, scanlines,
entrelazado) y simulación 60,0/60,0 aquí, sin
prometer su equipo. El bocadillo HOLD titilante
es del propio juego: manteniendo B lo dibuja 3
de cada 4 fotogramas emulados (medido 447/600,
ausente exactamente 1 de cada 4, también sin
límite de sprites); al presentar la mitad, los
huecos duran el doble con patrón irregular y se
ven como errores. A 60 presentados quedará un
parpadeo regular leve, propio del juego. Límite:
si su configuración usa Pillow con bilineal o
shader CRT, este arreglo no toca esa ruta; la
prueba de cierre es su contador de presentados
en la 3.10, y si no sube, la degradación
adaptativa queda como frente prioritario.

### Mega-CD HLE: INT5 por los frames que quedan

Al confirmar un frame CDC desde el propio
handler INT5 quedando otros en cola, nadie
re-levantaba INT5 por los restantes: la entrega
ya había limpiado el latch y confirmar solo lo
conservaba, lo que basta si el juego sondea pero
no desde el handler. Con la lectura en marcha la
siguiente llegada lo tapaba, pero al completar
una lectura, tras un error de sector o con la
pausa de datos activa, los frames restantes
quedaban listos sin interrupción que los
anunciara. Ahora liberar un frame quedando otros
y sin llegada futura re-levanta INT5; con la
lectura en marcha la cadencia no se toca, porque
re-levantar también ahí desplazaba la fase de
las rutas FMV. Discriminante sintético propio:
base 41/50, parche 50/50, con los controles
idénticos (sin INT5 espurio al vaciar, latch por
sondeo, cadencia en marcha). Regresión corta
del frente: 57/58 ficheros idénticos, incluida
la `.brm` de Lunar; solo difiere la fase PCM de
Sonic CD con misma duración, pico y RMS. Sin
cambio de tamaño ni formato de estado: los
estados de la 3.9 cargan tal cual. Límites:
prueba sintética, ninguna ruta de la regresión se
colgaba en la base; `CDCSETMODE` sigue stub sin
causa probada e INT6 sigue sin subcode real; el
HLE sigue parcial y no se promete el 100 % de
ningún fullset.

### Web: .zst, renombrados por firma, grabar vídeo

Diez defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido.
Lector Zstandard propio: `.zst` de ROM o disco,
sin extensión, dentro de zip/tar, `.tar.zst`,
renombrado, pista de cue y ZIP método 93 ya se
abren; el corrupto avisa con causa y el
diccionario externo se rechaza con causa. Los
renombrados por firma se abren renombrando en
memoria: disco como `.bin`/`.md`, cue como
`.iso`, cartucho como `.iso`/`.cue`. Carátula
DDS, HDR, KRA y ORA como sidecar, también en
zip. No-juego nuevos avisados con causa y sin
guardar, incluidos `.html`/`.json`/`.ini`/`.log`
y `.bak`/`.tmp`/`.msix`/`.psb`/`.eps`/`.ova`/
`.vdi`/`.fbx`, que antes jugaban basura y
entraban en la biblioteca. La `.brm` junto a su
disco se importa, y el `.state` junto a su juego
se importa al slot y se carga. Pegar una imagen
con Ctrl+V con un juego en marcha la pone de
carátula de ese juego. Grabar vídeo en Ajustes
con el canvas y el audio del juego (mp4 en
Safari, webm en Chrome, según el navegador). Un
archivo dentro de otro archivo junto a la ROM ya
no se pierde. F6/F7 cambian al slot de estado
anterior/siguiente. Discriminante en Chromium
móvil 390×844 con controles idénticos y 0
errores, unitarios zstd 27/27 contra el zstd del
sistema, smoke móvil sin errores y regresión
72/72, diseño retro intacto. Límites: zstd sin
diccionario y tope de 160 MB, ZIP método 93 sin
validación externa, `.m3u` que referencia el
nombre antiguo de un renombrado no casa,
`.brm`/`.state` en cambio de disco siguen
avisando, la grabación depende del navegador,
`.rar` sigue sin ruta limpia y Drive sigue sin
claves.

### Regresiones de la 3.10

Autoprueba OK, MD12 12/12 idéntico a la 3.9,
32X 9/9 idéntico hash/RMS/estado y batería
Mega-CD de cierre 28/28 exit 0 (incluido el
cambio de disco real) con PNG 408/410, WAV
18/28 y `.brm` 5/5 idénticos a la 3.9; las
diferencias son la fase INT5 intencionada de
arriba (2 capturas de Shining con 295 y 112
píxeles de animación, 10 WAV con misma duración
y RMS, y los 2 estados con 78 y 115 bytes de
fase), inspeccionadas sin escena rota. Sin
cambio de formato de estado. Pendiente el
veredicto en Windows/iPhone, en especial Chaotix
con el contador de presentados y este cebado sin
salto al pausar y reanudar.

## Novedades de la 3.9

Paquete con tres frentes integrados sobre la 3.8:
pacing de escritorio (el audio ya no puede
congelar la imagen ni acelerar el juego), Mega-CD
HLE (reescribir una partida en una backup casi
llena) y ejes web (`.cab`, Deflate64, parche
BSDIFF, lista `.m3u` multidisco, carátulas
TIFF/PSD, rebobinado, copia de seguridad completa
y gamepad). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin
parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly con el
template parcheado. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 3.9 en Chromium móvil](md2win_3.9_web_movil.png)

### Escritorio: el audio es colchón, no reloj

Seguimiento del pacing de la 3.8. Quedaban dos
rutas donde la cola de audio mandaba sobre el
juego. Si el dispositivo de salida dejaba de
consumir (desconexión o cambio de salida), el
programa retornaba sin emular ni presentar
mientras la cola estuviera llena, sin límite ni
mensaje: imagen congelada para siempre aunque
sobrara CPU. Ahora un vigilante detecta la cola
llena durante 1 s seguido, cierra la salida,
avisa en la barra de estado y sigue sin sonido
al ritmo del deadline; el sonido se reactiva a
mano en Emulación > Sonido, y un transitorio de
0,5 s no cierra nada. Con la salida por ffplay,
tras una pausa, un avance rápido o un cambio de
velocidad la estimación de cola quedaba en cero
para siempre y el ajuste fino empujaba el juego
un ~1,5 % rápido de forma permanente; ahora la
estimación se reinicia al vaciarse, la escritura
no bloquea y el exceso se descarta como en SDL.
Discriminante 17/17 con reloj falso y el
`step()` real: parada de 6 s, la base presenta
0 fotogramas y el parche 299 tras el segundo de
espera con aviso; en régimen sano base y parche
son idénticos (605 emulados, 600 presentados en
10 s). Identidad de emulación 3/3 y autoprueba
OK; el núcleo no cambia por este frente y no hay
cambio de formato de estado. Límites honestos:
sin Windows ni binario ffplay aquí, la lógica
común está probada con audio falso y ffplay
sobre un tubo real; la recuperación sigue sin
sonido hasta reactivar Sonido en el menú; no se
promete fluidez en tu equipo hasta tu prueba de
Chaotix mirando presentados frente a emulados.
La cola de audio web se exploró y no se toca:
tiene ~1 fotograma de colchón y un colchón mayor
costaría latencia sin medida en iPhone que lo
justifique.

### Mega-CD HLE: reescribir en backup casi llena

`BRMWRITE` rechazaba reescribir un fichero que
no es el último de una backup casi llena: al
reescribir quitaba el descriptor anterior pero
sus datos seguían ocupando el hueco, y el nuevo
se colocaba tras el fin de todos los ficheros,
aunque borrar el anterior libera exactamente su
espacio. Con la interna a 120/125 bloques,
reescribir el primer fichero con el mismo tamaño
o incluso encogerlo de 60 a 10 bloques devolvía
error; en el cartucho RAM pasaba igual, y
reescribir el último sí funcionaba: el fallo
dependía del orden, no del espacio real. Ahora
al borrar el anterior se compacta el hueco como
hace el borrado real. Discriminante sintético
propio sin ROMs ni discos: base 26/33, parche
33/33, con los controles idénticos. Regresión
corta del frente: 58/58 idéntica, incluida la
`.brm` de Lunar. Sin cambio de tamaño ni formato
de estado: los estados de la 3.8 cargan tal cual.
Límites: `CDCSETMODE` sigue stub sin causa
probada e INT6 sigue sin subcode real; el HLE
sigue parcial y no se promete el 100 % de ningún
fullset.

### Web: .cab, .m3u, rebobinado, copia completa

Nueve defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido.
Una ROM o disco en `.cab` (suelto, en zip o
renombrado) ahora se descomprime con lector
propio stored/MSZIP y juega; LZX, multivolumen
o truncado avisan con causa. ZIP y 7z con
Deflate64 (método 9) ya se abren. El parche
BSDIFF junto a su ROM se aplica como
IPS/BPS/UPS/PPF. La lista `.m3u` multidisco
manda el orden: el botón de cambiar disco
inserta el siguiente de la lista sin abrir
selector, también dentro de zip. Carátula TIFF
y PSD como sidecar con decodificador propio.
No-juego nuevos (`.crdownload`, `.part`, `.dds`,
`.hdr`, `.exr`, `.jp2`, `.cur`, `.py`, `.yaml`,
`.lnk`) avisados con causa y sin guardar.
Rebobinado: mantener Retroceso o el botón ⏪ en
Ajustes, anillo de unos 12 s. Copia de seguridad
completa: exportar y restaurar biblioteca,
partidas, estados, carátulas y ajustes en un
`.zip` con manifiesto, desde Ajustes o Abrir
ROM, mezclando sin borrar. Gamepad: gatillos
como ejes calibrados por su reposo dan A/C sin
que el stick derecho dispare, y Home
pausa/continúa. Discriminante en Chromium móvil
con controles idénticos y 0 errores; regresión
100/100, diseño retro intacto. Límites: CAB
Quantum/LZX/multivolumen fuera y checksums CAB
sin verificar, BSDIFF sin CRC porque el formato
no lo lleva, la `.m3u` exige los discos
seleccionados a la vez, BigTIFF/CMYK/Lab y PSD
por capas fuera, rebobinado de ~12 s sin medir
en iPhone/Windows, la copia restaura mezclando
y los ajustes completos se aplican al recargar,
un gatillo pulsado al conectar no calibra,
`.rar` sigue sin ruta limpia y Drive sigue sin
claves.

### Regresiones de la 3.9

Autoprueba OK, MD12 12/12 idéntico a la 3.8,
32X 9/9 idéntico hash/RMS/estado y batería
Mega-CD de cierre 28/28 (incluido el cambio de
disco real) con PNG 410/410, WAV 28/28, `.brm`
5/5 y estados 2/2 idénticos a la 3.8. Sin cambio
de formato de estado. Pendiente el veredicto en
Windows/iPhone, en especial Chaotix con el
contador de presentados de la 3.8 y este
vigilante de audio.

## Novedades de la 3.8

Paquete con tres frentes integrados sobre la 3.7:
pacing de escritorio (los saltos con contador a
60 fps), Mega-CD HLE (la posición dentro del
sector CD-DA ya no sobrevive a una lectura de
datos) y ejes web (`.lzma`, `.lz4`, parche PPF,
carátulas PBM/PAM/XBM/XPM, gamepad no estándar,
partida `.eep/.fla/.sra`, volumen por teclado y
pista `.au/.aiff`). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.8 en Chromium móvil](md2win_3.8_web_movil.png)

### Escritorio: pacing por deadline y contador honesto

El vídeo de Chaotix en Windows con contador
58-62 fps y saltos visibles no era falta de CPU:
el contador contaba fotogramas emulados, no
presentados, y la presentación estaba cuantizada
por el audio (bloques de 23,22 ms), así que unos
fotogramas se presentaban dos veces y otros no
llegaban a verse (simulación del modelo anterior:
59,90 emulados/s pero solo unos 43 presentados
distintos/s). Ahora la presentación va por
deadline al ritmo del sistema (59,92 Hz NTSC,
49,70 Hz PAL), un fotograma por presentación,
con recuperación máxima de 2 y descarte del
atraso acumulado; el audio pasa a ser solo
colchón (cebado de unos 4 bloques al arrancar,
despausar, cargar o soltar el avance rápido, y
ajuste fino del deadline si la cola se sale de
su banda). En Windows se pide resolución de
temporizador de 1 ms mientras dura la sesión
(`timeBeginPeriod(1)`, restaurada al salir). El
contador de estado ahora dice la verdad:
`NN fps emulados | NN presentados`. Simulación
antes/después con el pacer real: después, NTSC
59,92/59,93 con saltos todos de 1 fotograma, PAL
49,71 todos de 1, también con deriva de audio
de ±0,2 % y sin audio; en sobrecarga sostenida
presenta más y con saltos menores que antes.
Discriminante 36/36 e identidad de emulación
3/3 (Chaotix, Coffee, Sonic 2: hash/RMS/estado
idénticos, el núcleo no cambia por este frente).
Prueba Tk real en Xvfb: la base presentaba unos
31 distintos/s con saltos de 1 a 6; el parche
presenta con saltos de 1 y recuperación de 2.
Límites honestos: sin Windows aquí, el
temporizador de 1 ms y la presentación real no
están medidos en tu equipo y no se promete
fluidez hasta tu prueba con Chaotix mirando
presentados frente a emulados; Tk no tiene
vsync, así que 59,92 Hz sobre pantalla de 60 Hz
duplica un fotograma cada ~12,5 s; el cebado de
audio puede dar un salto único al arrancar,
despausar o soltar el avance rápido. La web no
se toca en este frente: ya presentaba por
acumulador de `requestAnimationFrame`.

### Mega-CD HLE: la posición CD-DA no sobrevive a leer datos

La posición dentro del sector de audio
(`cdda_pos`/`cdda_phase`) sobrevivía a una
lectura de datos que mueve el cabezal. Todas las
rutas que mueven el cabezal a límite de sector
(reproducir, buscar, abrir bandeja, cambiar
disco) ya la reiniciaban; las únicas que no eran
empezar a leer datos y entregar cada sector.
Tras leer datos la unidad queda en pausa y al
reanudar con `MSCPAUSEOFF` sonaba el sector
donde quedó el cabezal desde el desplazamiento
de la música anterior, saltándose ese tramo.
Ahora empezar a leer datos y entregar un sector
reinician esa posición, como el resto de rutas.
`CDCSTOP` no la reinicia a propósito: pausar la
música y reanudar sigue donde iba (control
idéntico antes/después). Discriminante sintético
propio sin ROMs: base 15/21, parche 21/21.
Regresión corta del frente: 58/58 idéntica. Sin
cambio de tamaño ni formato de estado: los
estados de la 3.7 cargan tal cual. Límites:
`CDCSETMODE` sigue stub sin causa probada e
INT6 sigue sin subcode real; el HLE sigue
parcial y no se promete el 100 % de ningún
fullset.

### Web: .lzma, .lz4, PPF, gamepad y más

Nueve defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido.
Una ROM o disco en `.lzma` o `.lz4` (con
extensión, sin ella, dentro de zip/tar,
renombrado a `.bin` solo si decodifica a algo
reconocible, y hasta la pista de un cue) ahora
se descomprime con lector propio y juega; antes
el `.iso.lz4` entraba en biblioteca como basura.
El parche PPF v1/v2/v3 junto a su ROM se aplica
(con su bloque de verificación; si es de otra
ROM avisa y abre sin parchear). Carátula
PBM/PAM/XBM/XPM como sidecar. Gamepad no
estándar: hat DirectInput, gatillos analógicos
y L3/R3 como Start/Mode. La partida
`.eep/.fla/.sra` se importa como sidecar en vez
de entrar como juego. No-juego nuevos
(`.torrent/.ics/.dwg/.gcode/.pages/.kfx` y más)
avisados con causa y sin guardar. Volumen por
teclado: F2 silencio/restaura, F3/F4 −/+10 %.
Pista `.au/.aiff` de cue con lector propio, que
antes el navegador rechazaba y el disco no
abría. Discriminante en Chromium móvil con
controles idénticos y 0 errores; regresión
90/90, diseño retro intacto. Límites: `.lzma`
concatenado y `.lz4` sin frame fuera, el bloque
de verificación PPF manda y su undo se salta,
XPM solo colores básicos, AIFC comprimido fuera,
`.rar` sigue sin ruta limpia y `.zst` fuera con
salida.

### Regresiones de la 3.8

Autoprueba OK, MD12 12/12 idéntico a la 3.7,
32X 9/9 idéntico hash/RMS/estado y batería
Mega-CD de cierre 28/28 (incluido el cambio de
disco real) con PNG 410/410, WAV 28/28 y
`.brm` 5/5 idénticos a la 3.7; un estado difiere
en 9 bytes, la posición CD-DA reiniciada. Sin cambio de formato de
estado. Pendiente el veredicto en Windows/iPhone,
en especial Chaotix con el nuevo contador de
presentados.


## Novedades de la 3.7

Paquete con dos frentes integrados sobre la 3.6 y un
tercero diagnosticado sin integrar: Mega-CD HLE
(escribir un byte a la puerta de comunicación ya no
pisa el otro byte guardado ni dispara efectos de
palabra) y ejes web (`.bz2` completo, carátula
QOI/PCX, CloneCD `.ccd+.img`, imagen renombrada,
estado `.state2/.gs1/.sta`, renombrar en biblioteca,
fotograma en pausa, teclado por posición, diagonal
de stick y no-juego nuevos). El frente de resto no
integra su parche de rendimiento: identidad total
pero ganancia dentro del ruido, sin cifra; en su
lugar documenta el pacing de escritorio como frente
prioritario de la 3.8 (ver abajo). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.7 en Chromium móvil](md2win_3.7_web_movil.png)

### Mega-CD HLE: un byte a la puerta ya no pisa el otro byte guardado

Escribir un solo byte a un registro de la puerta de
comunicación reconstruía la palabra desde el valor
leído (leer, sustituir el byte, escribir la
palabra). Eso solo es inocuo si la lectura devuelve
el registro guardado, y en varios registros no: el
fader `$FF8034` lee 0 salvo EFDT, así que escribir
un byte borraba el otro de FD10-0 (volumen `$123`
más un byte `$F0` en el bajo dejaba `$00F` en vez de
`$12F`); la base de mapa del ASIC `$FF805A` lee
enmascarada según SMS/STS, y escribir su byte alto
borraba los bits guardados que un cambio de modo
posterior hace visibles; el comando CDD
`$FF8042-$FF804B` lee `$FFFF`, así que escribir su
byte alto ponía el nibble de comando guardado a
`$F` sin que el programa lo hubiera escrito. Y dos
efectos de palabra los disparaba un byte: escribir
el byte alto del timer `$FF8030`, donde no hay
registro (el valor va en el bajo), recargaba la
cuenta INT3 igual que escribir el valor, y un byte
0 al stopwatch `$FF800C` lo borraba o no según el
contador que el RMW arrastraba en el byte no
escrito, cuando solo la palabra 0 lo borra. Ahora
el byte no escrito sale del valor guardado en
fader, comando CDD y registros ASIC —como ya se
hacía a mano con RES0 y DD/CA— y esos dos efectos
de palabra ya no los dispara un byte: el byte alto
del timer no hace nada y un byte al stopwatch no
lo borra. Ninguna escritura de palabra cambia y
las de byte que ya eran correctas quedan como
estaban. Discriminante sintético propio sin ROMs:
base 27/36, parche 36/36. Regresión corta del
frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado: los estados de la 3.6 cargan tal cual.
Límites honestos: el borrado del stopwatch queda
como semántica de palabra ya existente (solo la
palabra 0 borra; si el hardware borrara también con
un byte 0, seguiría sin modelar); el registro del
fader solo lo actualiza la escritura directa, así
que un byte tras FDRSET/FDRCHG conserva el byte del
último valor directo y no el del fade (límite
previo del modelo); `CDCSETMODE` sigue stub sin
causa probada e INT6 sigue sin subcode real. El
HLE sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: .bz2, QOI/PCX, CloneCD, renombrar, fotograma y más

Diez defectos solo de la web (template), sin cambio
de formato de estado ni `.sav` válido. Una ROM o
disco en `.bz2` (`.md.bz2`, `.iso.bz2`, `.bz2` a
secas, dentro de un zip, `.tbz`, renombrado a `.bin`
y hasta la pista `pista.mp3.bz2` de un cue) se
rechazaba como «bzip2 no soportado», y el ZIP con
método BZip2 y el 7z con coder BZip2 se rechazaban
nombrando el método pese a poder decodificarlo:
ahora hay lector bzip2 propio (Huffman, MTF/RUNA-
RUNB, inversa BWT, RLE, CRC de bloque y combinado,
streams concatenados, tope 160 MB, validado 15/15
contra Python) y juega en todas esas rutas; corrupto
da causa y salida. Una carátula `.qoi` se reconocía
pero el navegador no la decodificaba («ilegible») y
la `.pcx` ni se reconocía y jugaba como ROM en la
biblioteca: decodificador propio QOI y PCX como
sidecar. Un disco CloneCD `.ccd+.img` se rechazaba
pidiendo convertirlo aunque el `.img` es el mismo
volcado crudo de sectores de 2352: ahora se parsea
el `.ccd` y el disco juega con su pista de audio
(también en zip/7z/tar y en cambio de disco, y el
`.sub` a la vez ya no da el aviso de subcanal); el
`.img` crudo suelto de 2352 también juega como disco
de una pista y el `.ccd` solo dice que se elija
junto a su `.img`. Una imagen PNG/JPEG renombrada a
`.bin` jugaba como Mega Drive basura y entraba en la
biblioteca: ahora se detecta por firma (PNG/JPEG/
GIF/WebP/QOI/PCX/BMP) y se avisa con la salida, sin
guardar. Un estado `.state2`/`.gs1`/`.sta`
seleccionado solo jugaba basura en la biblioteca:
ahora se trata como el `.state`, importando al slot
actual con el juego abierto si el formato casa y con
la causa en el error si es de otro emulador, sin
tocar la partida. La biblioteca gana renombrar
(✏️): mueve rom, carátula, partida, estados de los
4 slots con su fecha, filtro y trucos por juego,
favorito, colección y sistema, sin tocar nada si el
destino ya existe; antes un nombre erróneo solo se
corregía borrando el juego con su partida. En pausa,
la tecla `.` y el botón ⏭ Fotograma en Ajustes
avanzan un fotograma para inspeccionar una animación
paso a paso. El teclado de letras de los 4 jugadores
va por posición física (`e.code`): en AZERTY la W de
abajo era el botón Y en vez de A y la A de arriba el
Z del jugador 3 en vez del X del 1; en
QWERTY/español no cambia nada. La diagonal suave del
stick de gamepad (0,42/0,42, magnitud 0,59) no daba
ninguna dirección con el umbral por eje: ahora 8
direcciones por ángulo y magnitud en ambos sticks.
Y archivos que no son juego nuevos (`.cbr`, `.whl`,
`.stl`, `.sqlite`, `.crx` y hermanas) ya se avisan
con causa y no se guardan; el `.whl` jugaba su
`modulo.py`. Discriminante en Chromium móvil
390×844: 32 líneas base/parche, controles idénticos,
0 errores de página; regresión 80/80 con smoke,
diseño retro intacto. Límites: sintéticos propios
(el .7z BZip2 del discriminante es un contenedor
mínimo propio con stream bzip2 estándar); el bloque
aleatorizado de bzip2 anterior a 0.9.5 se rechaza con
su causa y `.zst` sigue fuera con salida; el `.img`
suelto es una sola pista de datos y el subcanal
`.sub` se ignora; QOI/PCX acotados a 4096×4096 y
4 Mpx; el estado con sufijo se importa al slot
actual, no al del sufijo, y solo si es formato
md2win; renombrar no cambia la extensión si el
nombre nuevo ya lleva una; quien tenga Dvorak pierde
el mapeo por letra y queda el espacial, como en los
juegos; fotograma solo en pausa y mantener `.`
repite.

### Resto: sin parche de rendimiento y pacing de escritorio para la 3.8

El candidato de rendimiento exacto 32X de esta
versión (bucles `dt/bf` en `poll_fast`) tiene
identidad total —discriminante 48/48, MD12+SMS/GG
16/16 y 32X 9/9 idénticos en hash/RMS/estado— pero
su ganancia queda dentro del ruido entre ventanas
de medida: en el A/B final Chaotix se mueve
+0,23 % en mediana y el control Sonic 2, que no usa
ese código, −1,35 %, y el signo de Chaotix cambió
entre tres ventanas. No se integra el parche ni se
anuncia cifra alguna: no es una mejora firme.

Lo que sí deja este frente es el diagnóstico del
pacing de escritorio, frente prioritario de la 3.8.
En el vídeo de Chaotix en Windows el contador marca
58-62 fps con saltos percibidos, y la causa está en
el código, no en falta de CPU: el contador cuenta
fotogramas emulados, no presentados. Con audio, el
bucle ejecuta fotogramas hasta rellenar la cola de
audio y presenta solo el último; la cola se mide en
chunks completos de 4096 B (23,22 ms por búfer a
44100 Hz), así que solo baja del umbral cuando un
chunk entero termina, y entonces se ejecutan 1-2
fotogramas de golpe (patrón 2,1,2,1…), se presenta
solo el último y los ticks intermedios no presentan
nada: fotograma duplicado en pantalla. La simulación
del modelo exacto (60 s, tick 4 ms, emulación 6 ms +
render 4 ms) da 59,90 emulados/s pero solo 43,05
presentados distintos/s, con saltos de 2 fotogramas
e intervalo mediano de presentación de 24 ms:
exactamente contador a ~60 con imagen no fluida. No
se vende como rendimiento ni se afirma ningún fps
del equipo más allá de ese vídeo; la granularidad
real del tick y el refresco de la pantalla no están
medidos en ese equipo. Plan de la 3.8 (frontend, sin
cambiar qué se emula, solo cuándo se presenta):
medir primero en el equipo real (log opcional por
tick con fotogramas ejecutados, cola y tiempos, y
prueba sin shader CRT y con recompilado), pacing por
deadline con un fotograma por presentación y
catch-up máximo de 2, `timeBeginPeriod(1)` en
Windows para que el tick no caiga a 15,6 ms, y un
contador honesto de presentados distintos.

### Regresiones de la 3.7

Autoprueba OK, MD12 12/12 idéntico a la 3.6 y
32X 9/9 idéntico en hash/RMS/estado. Batería Mega-CD 28/28 exit 0 (incl.
`supreme_swap` con cambio de disco real), PNG 410/410,
WAV 28/28, `.brm` 5/5 y estados 2/2 idénticos a la 3.6;
logs solo ruta del core y tiempos.
Web móvil 390×844 con título 3.7, Coffee nb=71680, 0 errores
y captura inspeccionada con el diseño retro
intacto. Sin cambio de formato de estado. Límites:
Mega-CD HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, INT6 sin subcode,
`.rar` sin ruta limpia, límites web de arriba,
pacing de escritorio pendiente como frente
prioritario de la 3.8 y pendiente veredicto en
Windows/iPhone.

---

## Novedades de la 3.6

Paquete grande con los tres frentes sobre la 3.5:
Mega-CD HLE (las lecturas de la RAM principal en
el intercept BIOS ya envuelven en 64 KiB), ejes web
(parches IPS/BPS/UPS, `.xz`, velocidad 25-200 % y
Tab, atajos, pegar, teclado J3/J4, carátula
TGA/PPM, exportar ROM y más) y resto (rendimiento
exacto 32X: `poll_fast` cruza la línea de caché y
entra en trozos cortos). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.6 en Chromium móvil](md2win_3.6_web_movil.png)

### Mega-CD HLE: el retorno BIOS ya envuelve al principio de la RAM principal

Las rutinas BIOS del CPU principal interceptadas
leen su dirección de retorno de la pila en la RAM
principal de 64 KiB. Dos rutas ya la leían byte a
byte envolviendo; el resto (grupo de pads/paleta/
display/VSync, tabla baja, BURAM, marco de
excepción y la cuenta de colores de la paleta)
leía de corrido, así que con la pila pegada al
final de la RAM la lectura cruzaba el final del
array y la dirección de retorno salía de bytes
ajenos a la RAM principal (la memoria siguiente
del emulador) en vez de envolver a su principio
como hace el bus. Ahora dos helpers envuelven cada
byte en todas las lecturas de desplazamiento
variable del intercept; las de desplazamiento fijo,
que no pueden cruzar, quedan como estaban y
ninguna ruta con la pila en su sitio cambia un
solo byte. Discriminante sintético propio sin
ROMs: base 25/33, parche 33/33. Regresión corta
del frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros y 4
logs idénticos. Sin cambio de tamaño ni formato de
estado: los estados de la 3.5 cargan tal cual.
Límites honestos: una pila impar en hardware real
daría address error antes de llegar a la rutina
BIOS, pero el intercept HLE no pasa por el bus y
ahora al menos no lee fuera del array;
`CDCSETMODE` sigue stub sin causa probada e INT6
sigue sin subcode real. El HLE sigue parcial: no
se promete el 100 % de ningún fullset.

### Web: parches IPS/BPS/UPS, .xz, velocidad, atajos y exportar ROM

Diez defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Un
parche IPS/BPS/UPS junto a su ROM (suelta o en
zip/7z/tar) ya se aplica al cartucho que casa por
nombre o al único candidato y entra en biblioteca
con el nombre de la ROM, en vez de rechazarse;
IPS con RLE y extensión, BPS y UPS con CRC32 de
origen/destino/parche: un parche corrupto avisa la
causa y la ROM se abre sin parchear. Una ROM o
disco en `.xz` (`.md.xz`, `.iso.xz`, `.xz` a
secas, dentro de un zip, `.txz`, renombrado y
hasta la pista `pista.mp3.xz` de un cue) ya se
descomprime con lector propio y juega; corrupto
da causa y salida. Un ZIP con método LZMA o XZ ya
juega en vez de rechazarse nombrando el método
(BZip2/Deflate64/Zstandard/AES siguen con error
que nombra método y salida). Ajustes gana selector
de velocidad 25/50/100/150/200 % persistente y
Tab mantenido es 300 % jugando, como en
escritorio; fuera del 100 % el audio se silencia
en vez de encolar viejo. F8 carga el slot, F11
pantalla completa, F12 captura PNG y P
pausa/continúa. Pegar un archivo con Ctrl+V entra
por la misma ruta que el selector (en campos de
texto sigue siendo texto). El teclado J3 ya está
completo (C, X/Y/Z, Start/Mode) y J4 existe en el
teclado numérico, por posición física. Archivos
que no son juego ya se avisan y no se guardan:
`.deb/.mobi/.csv` ya no juegan como Mega Drive ni
entran en la biblioteca, `.sub` ya no da el
genérico «Sin ROM», `.bz2` ofrece la salida `.xz`
y un programa renombrado a `.bin` (ELF, script,
MZ) ya no juega basura (también hermanas
rpm/pkg/ipa/appimage/flatpak/snap, azw/fb2, tsv,
sbi y zst). Una carátula TGA o PPM/PGM junto a su
ROM ya se decodifica como sidecar en vez de dar
«demasiado pequeño». Y Ajustes gana «Exportar ROM»,
que descarga el cartucho abierto tal como está
guardado en la biblioteca. Discriminante en
Chromium móvil 390×844: 38 líneas base/parche,
controles idénticos, 0 errores de página;
regresión 89/89 con smoke, diseño retro intacto.
Límites: sintéticos propios; el parcheado sustituye
a la ROM con su nombre en biblioteca y comparte su
partida/estados, el parche solo no se aplica al
juego abierto e IPS no tiene CRC de origen (un IPS
de otra ROM puede producir basura sin detectarse;
BPS/UPS sí validan); xz sin filtros BCJ de otras
arquitecturas ni LZMA1, y con check CRC64/SHA256
el check de datos no se valida; `.bz2/.zst` siguen
sin abrirse, con salida; velocidad fuera del 100 %
silencia el audio, Tab solo avanza jugando, F11/F12
dependen de que el navegador entregue la tecla y
pegar de que el sistema ponga ficheros en el
portapapeles; TGA/PPM acotados a 4096×4096 y
4 Mpx.

### Resto: rendimiento exacto 32X cruzando la línea de caché y en trozos cortos

Tras los bucles de sondeo de memoria de la 3.5,
quedaban sin saltar los bucles principales de
Tempo y Darxide por dos causas generales: cruzan
el borde de línea de caché de 16 B (la rama llega
con la línea anterior retenida) y caen en trozos
cortos de trabajo cuando el acceso a registros del
sistema o a COMM parte el slice, por debajo del
umbral que exigía la guarda. Ahora `poll_fast`
acepta el bucle si cada línea suya es la retenida
o tiene entrada de caché saturada coincidente,
leyendo test y carga de donde los leería su fetch,
y el umbral baja a trozos cortos solo en los casos
bt/bf de bucle corto, sin entrar a mitad de slice
si hubo sondeo COMM en él. El resto de condiciones
de exactitud de la 3.5 no cambia: dentro del trozo
no corre el otro SH-2 ni el 68K, el valor sondeado
es constante y solo se consumen iteraciones
completas, dejando el resto a los pasos normales.
Identidad total del frente: discriminante 48/48,
MD12+SMS/GG 16/16 y 32X 9/9 idénticos en
hash/RMS/estado/framebuffer, sin cambio de formato
de estado. Al remediar en integración con los
otros frentes (nombres de core de igual longitud,
5 repeticiones entrelazadas, máquina compartida,
`-O3` como compila la entrega, Darxide con
calentamiento de 900 fotogramas): Tempo −18,1 %,
Darxide −13,4 % y Chaotix −3,9 % en mediana
(−18,9/−12,2/−3,3 % en mínimo), con identidad total
en cada repetición. Matiz honesto: Virtua Fighter
no mejora (+1,9 % en mediana, +0,7 % en mínimo, por
layout del binario) y el control Sonic 2, que no
usa este código, se mueve −2,1/−1,7 %, así que no
se anuncia una cifra global firme de rendimiento
32X: la ganancia es de los títulos que sondean
memoria en bucles que cruzan línea o caen en
trozos cortos. Sin fps prometidos en ningún
equipo: el veredicto en Windows/iPhone sigue
pendiente.

### Regresiones de la 3.6

Autoprueba OK, MD12 12/12 idéntico a la 3.5 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 exit 0 (incl. `supreme_swap` con
cambio de disco real), PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos a la 3.5; logs
solo ruta del core y tiempos. Web móvil 390×844
con título 3.6, Coffee nb=71680, 0 errores y
captura inspeccionada con el diseño retro intacto.
Sin cambio de formato de estado. Límites: Mega-CD
HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, INT6 sin subcode,
`.rar` sin ruta limpia, límites web de arriba,
pendiente veredicto en Windows/iPhone.

---

## Novedades de la 3.5

Paquete grande con los tres frentes sobre la 3.4:
Mega-CD HLE (una inicialización fallida ya apaga
la máquina), ejes web (.gz, trucos .cht, F5/F9,
captura PNG, borrar estado del slot, gamepad y
más) y resto (rendimiento exacto 32X en bucles de
sondeo de memoria SH-2, el frente que la 3.4 dejó
abierto: Darxide ahora mejora). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.5 en Chromium móvil](md2win_3.5_web_movil.png)

### Mega-CD HLE: una inicialización fallida ya no deja la máquina encendida a medias

Si la carga de un disco Mega-CD fallaba al leer el
IP o el SP (o la tabla de entradas SP caía fuera
del módulo, validación de la 3.4), el error se
devolvía pero la máquina quedaba encendida a
medias: estado guardable de tamaño completo,
cambio de disco aceptado y la puerta/Word RAM
respondiendo sobre un sub-CPU sin arrancar. Un
sector 0 corto ni tocaba el estado, así que una
sesión anterior seguía encendida tras el intento
fallido, y un reset sin sector 0 legible dejaba la
sesión anterior en marcha como si el reset hubiera
funcionado. Ahora todo retorno de error de la
inicialización y el fallo de sector 0 del reset
apagan la máquina. Apagar no borra la backup RAM
interna, el cartucho RAM ni la tabla de pistas: la
siguiente carga los conserva igual que antes,
verificado en el discriminante. Ninguna carga
válida cambia. Discriminante sintético propio sin
ROMs: base 40/61, parche 61/61. Regresión corta
del frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado: los estados de la 3.4 cargan tal cual.
Límites honestos: tras un reset fallido el
front-end sigue arrancando el IP en RAM principal,
pero sin puerta/Word RAM/sub respondiendo;
`CDCSETMODE` sigue stub sin causa probada e INT6
sigue sin subcode real. El HLE sigue parcial: no
se promete el 100 % de ningún fullset.

### Web: .gz, trucos .cht, F5/F9, captura PNG y gamepad

Diez defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Una
ROM o disco en `.gz` (`.md.gz`, `.iso.gz`, `.gz` a
secas, dentro de un zip y hasta la pista
`pista.mp3.gz` de un cue) ya se descomprime y
juega, también renombrado; si el navegador no
puede o está corrupto, error con la causa y la
salida. Archivos que no son juego ya se avisan y
no se guardan: `.swf/.swc/.f4v/.m4b/.r00` ya no
juegan como Mega Drive ni entran en la biblioteca,
`.zip.001` ya no da «ZIP no válido» y
`.pdf/.txt/.ccd` solos ya no dan el genérico «Sin
ROM» ni se pierden en silencio junto a una ROM
(también hermanas fig/mx1/ipf/woz, m4p/oga/sid/psf,
rmvb/vob/m2ts y volúmenes `.zNN/.NNN`, con firma
Flash/PDF/CloneCD si va renombrado; el readme
`.txt` junto a un juego sigue en silencio). Un
archivo de trucos `.cht` ya se aplica al juego
abierto o al de la misma selección (plano y
RetroArch, respetando `enable=false`), también en
zip/7z/tar, y queda guardado por juego, en vez de
jugar basura o perderse. El botón de sonido en
pausa ya no reanuda el audio procesando silencio:
avisa y sigue suspendido. F5 ya no recarga la
página perdiendo la partida: F5 guarda el estado
del slot y F9 lo carga (fuera de campos de texto y
sin Ctrl/Cmd/Alt). Ajustes gana dos botones con el
mismo estilo: borrar el estado del slot con
confirmación (antes solo borrando el juego entero)
y captura PNG que descarga la pantalla actual como
`<juego>.png`. Un ZIP con método BZip2/LZMA/
Deflate64/Zstandard/XZ/AES ya nombra el método y
la salida en vez de «no soportada (12)». En
gamepad de mapeo estándar, los gatillos LT/RT ya
son A/C y el stick derecho la cruceta. Y la zona y
dirección del visor de memoria persisten al
recargar, como el resto de opciones.
Discriminante en Chromium móvil 390×844: 34 líneas
base/parche, controles idénticos, 0 errores de
página; regresión 82/82 con smoke y captura
base/parche idéntica byte a byte, diseño retro
intacto. Límites: sintéticos propios; `.gz`
depende de `DecompressionStream` (Safari 16.4+,
tope 160 MB en memoria), `.NNN` se trata como
volumen partido, el `.cht` sustituye el texto de
trucos del juego y el gamepad es el de mapeo
estándar.

### Resto: rendimiento exacto 32X en bucles de sondeo de memoria

Tras los bucles de espera puros de la 3.4, los
SH-2 pasan la mayor fracción de pasos sondeando
memoria en bucles de 3 instrucciones (Darxide
`mov.b @(d,Rm),R0; tst; bt -4` ~21,5 M
iteraciones/300 fotogramas, Chaotix ~15,2 M, Tempo
~17,3 M medidos por contadores), que el detector
existente no saltaba. El nuevo `poll_fast` consume
de golpe solo las iteraciones completas que caben
en el presupuesto del slice y deja el resto a los
pasos normales, solo con el valor sondeado
constante dentro del slice (el otro SH-2, el 68K y
los periféricos están congelados), verificado con
una lectura sin efectos que exige que R0 ya valga
lo sondeado, carga pura fuera de la FIFO DREQ y de
COMM, y hit de caché exigido en ventana cacheable:
equivalencia por construcción. Identidad total del
frente: discriminantes 42/42 y 28/28, MD12+SMS/GG
16/16 y 32X 9/9 idénticos en
hash/RMS/estado/framebuffer, sin cambio de formato
de estado. Al remediar en integración con los
otros frentes (nombres de core de igual longitud,
5 repeticiones entrelazadas, máquina compartida,
`-O3` como compila la entrega): Chaotix −16,1 %,
Darxide −7,1 % y Tempo −3,1 % en mediana
(−16,5/−7,8/−3,4 % en mínimo), con identidad total
en cada repetición. Darxide, que en la 3.4
regresaba por layout, ahora mejora de verdad.
Matiz honesto: Virtua Fighter regresa +2,4 % en
mediana (+2,2 % en mínimo) por layout del binario
y Sonic 2 queda en ruido (−0,1/+1,7 %), así que no
se anuncia una cifra global firme de rendimiento
32X: la ganancia es de los títulos que sondean
memoria en bucles y Virtua Fighter no mejora. Sin
fps prometidos en ningún equipo: el veredicto en
Windows/iPhone sigue pendiente.

### Regresiones de la 3.5

Autoprueba OK, MD12 12/12 idéntico a la 3.4 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 exit 0 (incl. `supreme_swap` con
cambio de disco real), PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos a la 3.4; logs
solo ruta del core y tiempos. Web móvil 390×844
con título 3.5, Coffee nb=71680, 0 errores y
captura inspeccionada con el diseño retro intacto.
Sin cambio de formato de estado. Límites: Mega-CD
HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, INT6 sin subcode,
`.rar` sin ruta limpia, `.gz` web según navegador,
pendiente veredicto en Windows/iPhone.

---

## Novedades de la 3.4

Paquete grande con los tres frentes sobre la 3.3:
Mega-CD HLE (cabecera de arranque IP/SP validada),
ejes web (pistas de audio comprimidas en el cue,
cue UTF-16, archivos que no son juego, aviso de
autosav, caché de carátulas, volumen a 0, trucos
con descripción, visor/input y estado
exportable/importable) y resto (rendimiento exacto
32X en bucles de espera SH-2). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.4 en Chromium móvil](md2win_3.4_web_movil.png)

### Mega-CD HLE: la cabecera de arranque IP/SP ya se valida

La cabecera de arranque del disco ya se valida
contra su destino: un tamaño de IP mayor que la
RAM principal de 64 KiB se recorta a ella (antes
escribía más allá, pisando memoria del emulador) y
una tabla de entradas SP fuera del módulo cargado
rechaza la carga (antes leía fuera de PRG-RAM y
arrancaba con entradas inventadas). Ningún disco
con cabecera válida cambia: el recorte solo actúa
por encima del hueco físico y la validación solo
rechaza tablas que no están en el SP cargado.
Discriminante sintético propio sin ROMs: base
31/36, parche 36/36. Regresión corta del frente
(Sonic CD, Fahrenheit, Surgical Strike Mega-CD
32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado: los estados de la 3.3 cargan tal cual.
Límites honestos: qué hace la BIOS real con un
`ip_size` que no cabe no está cerrado en el
manual, así que se modela el mismo recorte que el
propio código ya aplicaba a `sp_size`, sin inventar
una envoltura; las 4 entradas SP pueden seguir
apuntando fuera del SP (el bus del sub enmascara a
24 bits). `CDCSETMODE` sigue stub sin causa
probada e INT6 sigue sin subcode real. El HLE
sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: pistas comprimidas, cue UTF-16, no-juegos y estado exportable

Nueve defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Las
pistas de audio del `.cue` en MP3/OGG/FLAC/M4A
(también declaradas BINARY, dentro de zip y en
cambio de disco) y el WAVE no-CD (mono 8 bits
22050 Hz, 24 bits 48000 Hz) ya no rechazan el
disco entero: la pista se decodifica a PCM de CD
en memoria (FLAC con el lector propio de CHD,
WAVE con conversor propio, el resto con
`decodeAudioData` del navegador) y el disco juega
con su pista de audio; si el navegador no puede
con ese formato, error con la causa y la salida
(convertir a `.wav` PCM/`.flac`/`.mp3`). Un cue
UTF-16 (Bloc de notas «Unicode», LE/BE con BOM, y
también sin BOM por la pauta de nulos) ya juega en
vez de dar «no contiene pistas». Archivos que no
son juego ya se avisan y no se abren ni se guardan:
`.docx` ya no se expande como zip, `.jar` ya no
juega su `Main.class` como Mega Drive, `.ecm` ya
no juega basura y el soundtrack `.vgm/.mid/.ape`
tampoco (también `.xlsx/.pptx/.odt/.rtf/.djvu/.chm/
.class/.dll/.bat/.sh/.psd/.ttf…` y audio
`.wv/.tta/.mka/.mod/.xm/.nsf/.spc…`, con firma
ECM/VGM/MIDI/APE/WavPack si va renombrado). Si
IndexedDB rechaza el volcado automático de partida
(cuota), ahora hay aviso una vez por episodio de
fallo con la salida (exportar `.sav`/`.brm`), en
vez de reintentar cada 5 s en silencio y perder la
partida al cerrar sin saberlo. Marcar favorito (o
colección/filtro) ya no relee de IndexedDB las
carátulas de todos los juegos mostrados: caché en
memoria invalidada al guardar/borrar carátula, con
el mismo resultado. Con el volumen a 0 el
AudioContext ya se suspende en vez de seguir
procesando silencio, se reanuda al subir el volumen
jugando y el botón dice 🔇 a 0. Los trucos con
descripción o valor `0x` («Vidas infinitas
FF0000:0x1234», «FF0002:99 energia», «Energia:
FF0004:ABCD») ya extraen el código y se aplican en
vez de rechazarse enteros. Enter en la dirección
del visor ya lee, Enter con un `summary` enfocado
abre/cierra el panel sin tocar el pad (antes era
Start del jugador 1) y Escape cierra Ajustes antes
que la vista ampliada. Y el estado ya es
exportable/importable: botón «💾 Exportar estado
del slot» en Ajustes, con el mismo estilo, e
importar un `.state` seleccionado solo con el
juego abierto lo lleva al slot actual y lo carga
(si el disco no casa queda guardado y Cargar pide
el disco correcto). Discriminante en Chromium
móvil 390×844: 39 líneas base/parche, controles
idénticos, 0 errores de página; regresión 83/83
con smoke y captura inspeccionada con el diseño
retro intacto. Límites: sintéticos propios (audio
generado con ffmpeg; MP3/OGG/M4A dependen de
`decodeAudioData` del navegador —en Safari
OGG/OPUS puede dar el error con causa y salida—;
FLAC sin total de muestras en STREAMINFO cae a
`decodeAudioData`), estado importado solo con el
juego abierto y al slot actual (con ROM en la misma
selección sigue avisando) y caché de carátulas en
memoria que no ve cambios de otra pestaña.

### Resto: rendimiento exacto 32X en bucles de espera

Los SH-2 pasan una fracción enorme de pasos en
bucles de espera puros de 2–3 instrucciones
(Chaotix `dt Rn; bf dt` ~50 % de pasos, Virtua
Fighter `nop; dt Rn; bf nop` ~45 %, Tempo
`bra $; nop` ~37 % medidos por contadores). El
nuevo `wait_fast` consume de golpe solo las
iteraciones completas que caben en el presupuesto
del slice (≤64 ciclos) y deja el resto a los pasos
normales, solo sin delay slot pendiente, sin IRQ
que escanear y con todo el bucle en la línea de
caché caliente: equivalencia por construcción, sin
lecturas ni escrituras de datos. Identidad total
del frente: discriminantes 56/56, MD12+SMS/GG
16/16 y 32X 9/9 idénticos en hash/RMS/estado, sin
cambio de formato de estado. Al remediar en
integración con los otros frentes (nombres de core
de igual longitud, 5 repeticiones entrelazadas,
máquina compartida, `-O3` como compila la entrega)
la ganancia se sostiene en los títulos con bucles
de espera: Chaotix −21,1 %, Virtua Fighter −21,4 %
y Tempo −13,0 % en mediana (−19,6/−22,4/−12,9 %
en mínimo), con identidad total en cada repetición.
Matiz honesto: Darxide, que sondea memoria y no
tiene esos bucles, regresa +1,9 % en mediana
(+3,3 % en mínimo) por layout del binario —en el
arnés de regresión `-O2` su regresión sube a
+11,6 % y las ganancias bajan a Chaotix −16,0 %,
Virtua Fighter −13,3 % y Tempo −5,6 %—, así que no
se anuncia una cifra global firme de rendimiento
32X: la ganancia es de los títulos que esperan en
bucles `dt`/`bra` y Darxide no mejora.
Los bucles de sondeo de memoria (Darxide y
similares) no se saltan: queda como frente futuro,
no parcheado a ciegas. Sin fps prometidos en ningún
equipo: el veredicto en Windows/iPhone sigue
pendiente.

### Regresiones de la 3.4

Autoprueba OK, MD12 12/12 idéntico a la 3.3 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 exit 0, PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos a la 3.3; logs
solo tiempos. Web móvil 390×844 con título 3.4,
0 errores y captura inspeccionada con el diseño
retro intacto. Sin cambio de formato de estado.
Límites: Mega-CD HLE parcial sin promesa de
100 % de ningún fullset, `CDCSETMODE` stub, INT6
sin subcode, `.rar` sin ruta limpia, pendiente
veredicto en Windows/iPhone.


## Novedades de la 3.3

Paquete grande con los tres frentes sobre la 3.2:
Mega-CD HLE (error de sector CDC), ejes web
(archivos tar, nombres no UTF-8/NFD, audio en
pausa, buscador, carpeta soltada, exportar
`.sav`, Escape y cue CR) y resto (rendimiento
exacto 32X). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin
parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly con el
template parcheado. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 3.3 en Chromium móvil](md2win_3.3_web_movil.png)

### Mega-CD HLE: un error de sector CDC ya pausa la unidad

Si una lectura de datos pide un sector fuera del
disco (o el proveedor falla), la unidad ya queda
en pausa como al terminar `ROMREADN` o con
`CDCSTOP`, con los sectores ya encolados legibles.
Antes quedaba en estado de reproducción sin
lectura en marcha y el último sector encolado
sonaba como CD-DA con la cabeza avanzando por el
disco. Discriminante sintético propio sin ROMs:
base 17/24, parche 24/24. Regresión corta del
frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros y
logs idénticos. Sin cambio de tamaño ni formato
de estado: los estados de la 3.2 cargan tal cual.
Límites honestos: `CDCSETMODE` sigue stub sin
causa probada y no se fuerza, e INT6 sigue sin
levantarse sin subcode real. El HLE sigue
parcial: no se promete el 100 % de ningún
fullset.

### Web: tar, nombres, audio en pausa, buscador y `.sav`

Nueve defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Un
archivo `.tar`/`.tgz`/`.tar.gz` ya se expande
como zip/7z (también disco Mega-CD en tar, tar
dentro de zip y en cambio de disco) en vez de
jugar como Mega Drive basura o dar «gzip no
soportado», y un archivo no soportado
(`.cab/.arj/.lzh/.ace/.zoo/.sit`, también
renombrado a `.bin` por firma) se avisa en vez de
jugar basura o perderse en silencio. Los nombres
no UTF-8 ya se leen bien: zip antiguo CP437 sin
flag UTF-8 ya no deja «Ni�o.md» y un cue
windows-1252 ya encuentra su `.bin` («música.bin»)
seleccionado. Los nombres en NFD (macOS/iPhone)
se normalizan a NFC, así una ROM «Pokémon.md» en
NFD casa con su carátula NFC y con biblioteca
vieja en NFD sin duplicar. El audio ya se
suspende al pausar u ocultar la página y se
reanuda al continuar o volver, en vez de seguir
procesando silencio y gastando batería. El
buscador de la biblioteca espera 180 ms tras la
última tecla (Enter busca al momento) en vez de
releer claves y carátulas en cada tecla. Soltar
una carpeta sobre la página ya la recorre con
subcarpetas y la abre como el selector de
carpeta, en vez de no hacer nada en silencio. Ya
se puede exportar la partida de cartucho
SRAM/EEPROM con el botón «💾 Partida .sav» (solo
visible con backup de cartucho), como ya se podía
importar el `.sav` y exportar la backup Mega-CD.
Escape ya sale de la vista ampliada
(pseudo-full de Safari). Y un cue con saltos CR
solos ya juega en vez de dar «no contiene
pistas», y la carátula `.ico` junto a su ROM ya
es carátula sidecar en vez de «demasiado
pequeño». Discriminante en Chromium móvil
390×844: 32 líneas base/parche, controles
idénticos, 0 errores de página; regresión 68/68
con smoke y captura inspeccionada con el diseño
retro intacto. Límites: sintéticos propios, el
`.tgz` necesita DecompressionStream gzip (Safari
16.4+; sin él, error con la salida), tar disperso
(sparse) no soportado con aviso por entrada y la
biblioteca vieja en NFD no se renombra (solo casa
al importar, carátula y `.sav`).

### Resto: rendimiento exacto 32X

Rutas calientes SH-2 directas sin cambiar la
semántica: ventana cacheable ampliada a todo
`a<$07000000` salvo registros `$4000-$43FF`,
lecturas y escrituras bajas/ROM/huecos directas
replicando la ruta lenta (tamaños, doble lectura,
flags de polling, FIFO, actualización de caché),
`mars_run_cycles` alineada a 64 y el candidato
exacto de la 3.2 combinado (ventanas ROM 32X y
puerto VDP directos en el bus 68K, `wp_check`
frío). Identidad total del frente:
discriminantes 153/153, MD12+SMS/GG 16/16 y 32X
9/9 idénticos en hash/RMS/estado, sin cambio de
formato de estado. Al remediar en integración con los otros frentes
(nombres de core de igual longitud, 5 repeticiones
entrelazadas, máquina compartida) el layout cambió
y la ganancia ya no sale del ruido de forma firme:
Tempo −1,4 % y Darxide −0,7 % en mediana, pero
Chaotix +0,7 % y Virtua Fighter −0,2 %, dentro del
suelo de ruido/layout medido base contra base. Por
eso en esta versión no se anuncia cifra firme de
rendimiento: el trabajo eliminado es real y medido
por contadores y la identidad es total, pero la
cifra no se sostiene tras integrar.
Sin fps prometidos en ningún equipo: el veredicto
en Windows/iPhone sigue pendiente.

### Regresiones de la 3.3

Autoprueba OK, MD12 12/12 idéntico a la 3.2 y
32X 9/9 idéntico en hash/RMS/estado. Batería Mega-CD 28/28 exit 0, PNG 410/410, WAV
28/28, `.brm` 5/5 y estados 2/2 idénticos a la
3.2; logs solo tiempos.
Web móvil 390×844 con título 3.3, 0 errores y
captura inspeccionada con el diseño retro
intacto. Sin cambio de formato de estado.
Límites: Mega-CD HLE parcial sin promesa de
100 % de ningún fullset, `CDCSETMODE` stub, INT6
sin subcode, `.rar` sin ruta limpia, pendiente
veredicto en Windows/iPhone.


## Novedades de la 3.2

Paquete grande con los tres frentes sobre la 3.1:
Mega-CD HLE (pausa de datos y `CDCSTOP`), ejes web
(vídeo y playlists que no son juego, sistema por
firma y trucos solapados) y resto (sin parche
firme). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin
parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly con el
template parcheado. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 3.2 en Chromium móvil](md2win_3.2_web_movil.png)

### Mega-CD HLE: `CDCSTOP` cancela la pausa de datos

`CDCSTOP` ya cancela también la pausa de lectura
de datos (`ROMPAUSEON`), igual que tira la cola
CDC y deshabilita su interrupción: la lectura que
se pausaba se ha terminado. Antes, tras
`ROMPAUSEON` y `CDCSTOP`, un `MSCPAUSEOFF` sonaba
con CDBSTAT en estado de pausa de datos de una
lectura que ya no existía, en vez de «sonando».
Discriminante sintético propio sin ROMs: base
20/23, parche 23/23. Regresión corta del frente
(Sonic CD, Fahrenheit, Surgical Strike Mega-CD
32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado: los estados de la 3.1 cargan tal cual.
Límites honestos: `CDCSETMODE` sigue stub sin
causa probada y no se fuerza, e INT6 sigue sin
levantarse sin subcode real. El HLE sigue
parcial: no se promete el 100 % de ningún
fullset.

### Web: vídeo, playlists, sistema por firma y trucos

Seis defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Un
vídeo suelto o trailer (`.mp4/.mkv…` sin cue,
junto a ROM, solo en zip/7z, extra junto a un cue
o renombrado a `.bin`) ya no «juega» como Mega
Drive ni entra en la biblioteca ni se pierde en
silencio: se avisa y no se abre ni guarda (con
cue que lo referencia, el cue da su causa; también
en cambio de disco). Una playlist `.m3u` de discos
ya no da «demasiado pequeño» ni ruido de
importación: avisa de la salida, abrir cada disco
por separado y el segundo con Cambiar disco; la
lista entera no se abre. Más extensiones de otra
consola, programa o manual (`.gdi/.nsp/.xci/.wad/
.dol/.elf/.prg/.t64/.d81/.g64/.sg/.pbp/.rvz/
.xiso`, `.exe/.apk/.msi`, `.epub/.cbz`,
`.srt/.ass`) se avisan en vez de jugar como Mega
Drive o perderse en zip/7z. Un disco o cartucho
renombrado al revés (iso/CHD como `.cue`, cue como
`.iso/.chd`, cartucho como `.iso/.cue`) da error
claro por firma con la salida. El sistema lo manda
la firma (TMR SEGA/cabecera SEGA/32X) frente a la
extensión cruzada: GG como `.sms`, SMS como
`.gg`/`.md` y MD como `.sms` ya no juegan en el
sistema equivocado; sin firma manda la extensión,
como hasta ahora. Y trucos RAM solapados de
palabra y byte (`FF0000:1234` + `FF0001:99`) ya
avisan del solape/conflicto byte a byte en vez de
mandar el último según el orden en silencio.
Discriminante en Chromium móvil 390×844: 40 líneas
base/parche, controles idénticos, 0 errores de
página; regresión 95/95 con smoke y captura
inspeccionada con el diseño retro intacto.
Límites: sintéticos propios, detección por
extensión y firma (renombrado sin firma detectable
sigue entrando) y la `.m3u` no se abre entera.

### Resto: sin parche firme

El candidato exacto de este frente (ventanas ROM
32X y puerto VDP directos en el bus, `wp_check`
frío) tenía identidad total en hash/RMS/estado
(discriminantes 125/125, regresión MD12+SMS/GG
16/16 y 32X 9/9 del frente), pero en el A/B con
nombres de core de igual longitud su ganancia no
salía del ruido ni del layout del binario y Tempo
y Virtua Fighter regresaban en la repetición: no
se integra y no se anuncia mejora de rendimiento
por este frente, sin fps prometidos en ningún
equipo. Sin cambio de formato de estado.

### Regresiones de la 3.2

Autoprueba OK, MD12 12/12 idéntico a la 3.1 y
32X 9/9 idéntico en hash/RMS/estado. Batería
Mega-CD 28/28 exit 0, PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos a la 3.1;
logs solo tiempos.
Web móvil 390×844 con título 3.2, 0 errores y
captura inspeccionada con el diseño retro intacto.
Sin cambio de formato de estado. Límites: Mega-CD
HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, INT6 sin subcode,
`.rar` sin ruta limpia, pendiente veredicto en
Windows/iPhone.


## Novedades de la 3.1

Paquete grande con los tres frentes sobre la 3.0:
Mega-CD HLE (cambio de disco en caliente), ejes web
(formatos de disco/audio, trucos y visor) y resto
(sin parche firme). Solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.1 en Chromium móvil](md2win_3.1_web_movil.png)

### Mega-CD HLE: el cambio de disco limpia el SCD

El cambio de disco en caliente ahora deja el
reproductor CD (SCD) como tras un `SCDSTOP`: se
deshabilita IEN6 en `$FF8032` conservando el resto
de la máscara, se limpia el latch INT6 pendiente y
se cancela el `rom_paused` de la lectura anterior.
Antes quedaban restos del disco viejo: IEN6
habilitado con el SCD parado, su INT6 sobreviviendo
hasta el siguiente `SCDSTART`, y un `MSCPAUSEOFF`
tras el cambio sonaba con CDBSTAT byte0=0 en vez
de 1. Discriminante sintético propio sin ROMs:
base 19/22, parche 22/22. Regresión corta del
frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado. Límites honestos: no se toca IEN5 en el
cambio (límite declarado en la 2.8), `CDCSETMODE`
sigue stub sin causa probada y no se fuerza, e
INT6 sigue sin levantarse sin subcode real. El HLE
sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: audio, discos renombrados, MODE2 y trucos

Ocho defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Un
audio suelto o soundtrack (`.wav` sin cue, `.mp3`
con ROM, en zip/7z, `.wav` extra no referenciado
por el cue o renombrado a `.bin`) ya no «juega»
como Mega Drive basura ni entra en la biblioteca ni
se pierde en silencio: se avisa y no se abre ni
guarda (la pista que un cue sí referencia sigue
jugando, también en cambio de disco). Un disco
Mega-CD o CHD renombrado a cartucho (`.bin` de
disco, CHD como `.bin`/`.iso`) da error claro por
firma con la salida (renombrar a `.iso`/`.chd` o
cue+bin). Un disco MODE2/2352 o 2336 real, que se
rechazaba «falta SEGADISCSYSTEM» por llevar la
firma en el offset 24, y la `.iso` de sectores
2336/2324 ya juegan. Un cue que declara BINARY una
pista WAVE/MP3 ya no suena desplazado con la
cabecera RIFF como audio: el WAVE PCM se usa como
WAVE y el comprimido da su causa real. Más
extensiones de otra consola o disco no soportado
(`.fds/.vb/.jag/.d64/.adf/.st/.tap/.dsk/.crt/.xex/
.atr/.hes/.sgx/.min/.3ds/.cia/.wbfs/.gcm`,
`.toast/.vhd/.vhdx/.vmdk/.qcow2/.dmg`) se avisan en
vez de jugar como Mega Drive o perderse en zip/7z.
En trucos, un conflicto de parche ROM ya avisa en
vez de mandar el último en silencio, y varios
códigos por línea separados por coma o espacio se
aceptan. El visor de memoria fuera de rango (VRAM
`10000`, CRAM `1000`, bus pasado de `FFFFFF`) da
error claro o corta en `FFFFFF` en vez de enseñar
datos de otra dirección rotulados como la pedida.
Y Espacio/RePág/AvPág/Inicio/Fin jugando ya no
desplazan la página. Discriminante en Chromium
móvil 390×844: 38 líneas base/parche, controles
idénticos, 0 errores de página; regresión 85/85
con smoke y captura inspeccionada con el diseño
retro intacto. Límites: sintéticos propios,
detección por extensión y firma (renombrado sin
firma detectable sigue entrando) y MODE2 sin juego
real probado.

### Resto: sin parche firme

El candidato exacto de este frente (sprites MD
fuera de pantalla y limpieza SMS/GG) tenía
identidad total en hash/RMS/estado/framebuffer
(discriminantes 105/105, regresión MD12+SMS/GG
16/16 y 32X 9/9 del frente), pero en el A/B con
nombres de core de igual longitud su ganancia no
salía del ruido ni del layout del binario y
regresaba en Mega Drive: no se integra y no se
anuncia mejora por este frente, sin fps prometidos
en ningún equipo. Sin cambio de formato de estado.

### Regresiones de la 3.1

Autoprueba OK, MD12 12/12 idéntico a la 3.0 y
32X 9/9 idéntico en hash/RMS/estado. Batería Mega-CD 28/28 exit 0, PNG 410/410, WAV 28/28, `.brm` 5/5 y estados 2/2 idénticos a la 3.0; logs solo tiempos.
Web móvil 390×844 con título 3.1, 0 errores y
captura inspeccionada con el diseño retro intacto.
Sin cambio de formato de estado. Límites: Mega-CD
HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, `.rar` sin ruta
limpia, pendiente veredicto en Windows/iPhone.

## Novedades de la 3.0

Paquete grande con los tres frentes sobre la 2.9:
Mega-CD HLE (DMA CDC a PRG-RAM), ejes web
(formatos, biblioteca, trucos y arrastrar/soltar) y
resto (rendimiento exacto SMS). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 3.0 en Chromium móvil](md2win_3.0_web_movil.png)

### Mega-CD HLE: el DMA a PRG-RAM envuelve

El DMA del CDC a PRG-RAM (destino DD=5) ahora
envuelve al principio de los 512 KiB al cruzar el
final, como manda el contador de dirección de
19 bits (`$FF800A` lleva A18-A3 y en PRG-RAM se
usan todos los bits) y como ya hacían los destinos
PCM y Word RAM. Antes los bytes tras el final se
descartaban en silencio y un sector posterior sin
reprogramar la dirección se perdía entero.
Discriminante sintético propio sin ROMs: base
21/30, parche 30/30. Regresión corta del frente
(Sonic CD, Fahrenheit, Surgical Strike Mega-CD
32X, Lunar guardar): 58/58 ficheros y logs
idénticos. Sin cambio de tamaño ni formato de
estado. Límites honestos: ninguna ruta real de la
regresión ejercita la envoltura (la prueba es el
discriminante contra el ancho documentado del
registro), `CDCSETMODE` sigue stub sin causa
probada y no se fuerza, e INT6 sigue sin
levantarse sin subcode real. El HLE sigue parcial:
no se promete el 100 % de ningún fullset.

### Web: formatos, biblioteca, trucos y arrastrar

Nueve defectos solo de la web (template), sin
cambio de formato de estado ni `.sav` válido. Un
fichero de otra consola o disco no soportado
(`.nes/.sfc/.gb…`, `.img`+`.ccd`, `.mdf/.nrg/.cdi…`)
ya no «juega» como Mega Drive basura ni entra en
la biblioteca, tampoco en zip/7z: se avisa y no se
abre ni guarda (el `.img` pista de un `.cue` sigue
jugando). La basura de carpeta suelta (`LICENSE`,
`.sfv/.md5/.url…`) se filtra como el readme. Una
carátula HEIC/AVIF/SVG/TIFF/JFIF ya es sidecar en
vez de «demasiado pequeño» o pérdida silenciosa
(si el navegador no la decodifica, aviso de
ilegible). Un `.cue` con `FILE` entre comillas
simples o sin comillas con espacios ya juega, y
un `.iso` crudo de sectores de 2352 bytes también
(también en cambio de disco). La biblioteca ordena
con números (Sonic 2 antes que Sonic 10) y busca
por palabras (`sonic knuckles`, `knuckles sonic`,
`sonic2`). En trucos, un parche fuera de la ROM ya
da error en vez de contarse activo sin efecto, el
espejo RAM `E00000`/`FF0000` ya no cuenta doble en
silencio y `0xFF0000:99` se acepta. Arrastrar y
soltar una ROM o disco sobre la página ya lo abre
como el selector, sin que el navegador navegue al
fichero perdiendo el juego. Y un nombre en zip con
espacio final ya se recorta para que su carátula
y `.sav` casen. Discriminante en Chromium móvil
390×844: 33 líneas base/parche, controles
idénticos, 0 errores de página; regresión 80/80
con smoke y captura inspeccionada con el diseño
retro intacto. Límites: sintéticos propios (un
HEIC real solo lo decodifica Safari; en Chromium
dará el aviso de carátula ilegible), otra consola
detectada por extensión (renombrada a `.bin` sigue
entrando) y arrastrar probado con evento
sintético, no arrastre real.

### Resto: rendimiento exacto SMS

Reutilización exacta del trabajo de sprites y
fondo mode4 en SMS: la expansión de planos que
evaluate ya calculaba para colisión ya no se
recalcula al renderizar, y celdas vecinas iguales
reutilizan la suya. Identidad total en
hash/RMS/estado/framebuffer: discriminantes 71/71,
regresión MD12+SMS/GG 16/16 y 32X 9/9 del frente.
A/B con nombres de core de igual longitud en
máquina compartida: Sonic SMS −1,4 % de CPU
(mediana y mínimo) y Alex Kidd SMS −3,3 %/−2,7 %,
mismo resultado; en resumen, SMS ~1-3 % menos CPU
en máquina compartida. Game Gear mixto y
Mega Drive/SVP/32X no ejecutan esa ruta: sin cifra
declarada y sin fps prometidos en ningún equipo.
Sin cambio de formato de estado.

### Regresiones de la 3.0

Autoprueba OK, MD12 12/12 idéntico a la 2.9 y
32X 9/9 idéntico en hash/RMS/estado. Batería Mega-CD 28/28 exit 0, PNG 410/410, WAV 28/28, `.brm` 5/5 y estados 2/2 idénticos a la 2.9; logs solo tiempos.
Web móvil 390×844 con título 3.0, 0 errores y
captura inspeccionada con el diseño retro intacto.
Sin cambio de formato de estado. Límites: Mega-CD
HLE parcial sin promesa de 100 % de ningún
fullset, `CDCSETMODE` stub, `.rar` sin ruta
limpia, pendiente veredicto en Windows/iPhone.


## Novedades de la 2.9

Paquete grande con los tres frentes sobre la 2.8:
Mega-CD HLE (latch INT5 de la cola CDC), ejes web
(pistas cue, sidecars, parches, comprimidos, trucos,
visor y biblioteca) y resto (historial de audio
SMS/GG y rendimiento exacto SMS). Solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.9 en Chromium móvil](md2win_2.9_web_movil.png)

### Mega-CD HLE: el INT5 ya no sobrevive a su cola

La interrupción CDC (INT5) ya se confirma al terminar
de leer el último sector y se cancela al parar la
lectura (CDCSTOP), abrir la bandeja, cambiar de disco
o empezar una lectura nueva. Antes el latch quedaba
pendiente tras confirmar o tirar la cola y se entregaba
después, ya sin sector que leer, al reanudar con
CDCSTART (que rehabilita IEN5) o al bajar la máscara;
CDCACK que liberaba el último frame tampoco confirmaba
la interrupción que su propio comentario promete, ni la
liberación automática por CDCSTAT/CDCREAD. Si quedan
frames en cola se conserva el latch coalescido (p. ej.
último sector de ROMREADN) y la ruta Fahrenheit
CDCREAD→CDCACK→CDCTRN queda intacta. Mismo núcleo
Mega-CD y Mega-CD 32X, sin cambio de tamaño ni formato
de estado: los estados de la 2.8 cargan tal cual y un
latch huérfano guardado se sanea al cargar.
Discriminante sintético propio sin ROMs: base 28/39,
parche 39/39. Regresión corta del frente (Sonic CD,
Fahrenheit, Surgical Strike Mega-CD 32X, Lunar
guardar): 57/58 ficheros idénticos; solo difiere el WAV
de Surgical Strike por fase intencionada (misma
duración/pico, RMS 1836,1→1836,3) con estado final
idéntico. Límites honestos: la fase fina del LC8951 no
está medida en hardware real (lo corregido es que una
INT ya confirmada o de cola tirada no se entrega
después), MSCSTOP/DRVINIT/seek con CDC leyendo sigue
sin tocar sin causa cerrada y `CDCSETMODE` sigue stub
sin causa probada y no se fuerza. El HLE sigue
parcial: no se promete el 100 % de ningún fullset.

### Web: cue, sidecars, parches, comprimidos, trucos, visor y biblioteca

Ocho defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Una pista `.cue`
que no es `.bin`/`.wav` (MP3 suelto, en zip o en 7z) ya
no da la causa falsa «elige el .cue y su .bin»: dice
«Tipo de fichero .cue no soportado: MP3», y una pista
`.dat` válida dentro de zip ya juega sin importarla
como ROM extra (también en swap). Un sidecar duplicado
(`.sav`+`.srm`, dos carátulas) ya no pisa al primero
anunciando ambos: se conserva el primero y se avisa.
Un `.brm`/`.state` en Abrir ROM ya no se pierde en
silencio ni da el genérico «Sin ROM»: avisa con la
salida (Importar backup / slots 1-4), también desde
zip/7z y en swap, y un zip solo con carátula/`.sav` de
biblioteca ahora los aplica. Un parche IPS/BPS/UPS ya
no entra en la biblioteca como ROM ni «juega» solo: se
avisa de que no se ha aplicado. Una ROM
gzip/xz/bzip2/zstd ya no «juega» como basura: error
claro por firma, como el `.rar`. En trucos, los
comentarios `#`/`;`/`//` de listas pegadas ya se
ignoran en vez de dar error, y un duplicado/conflicto
RAM ya no cuenta doble mandando el último en silencio:
RAM por dirección+tamaño con aviso de conflicto. El
visor ya no lee `00FF00` en silencio ante `FF00ZZ`:
«Dirección no válida» sin leer. Y buscar `pokemon` en
la biblioteca ya encuentra «Pokémon Sintético.md»
(comparación sin acentos). Discriminante en Chromium
móvil 390×844: 31 líneas base/parche, controles
idénticos, 0 errores de página; regresión 86/86 con
smoke y captura inspeccionada con el diseño retro
intacto. Límites: sintéticos propios, el audio
comprimido de cue sigue sin decodificarse (error con
causa real), parche/comprimido no se abren (error
claro) y `.brm` no se auto-importa.

### Resto: historial de audio SMS/GG y rendimiento exacto SMS

Defecto probado en Master System/Game Gear: el
historial del remuestreador de audio se indexaba como
si fuera el de Mega Drive, así que las primeras
salidas de cada toma leían el historial desplazado
media trama y el audio dependía de cómo se troceara
la toma (Sonic SMS con tomas de 8192/100/7/1 muestras
daba 4 resultados distintos, con tramas izquierda≠
derecha en mono; tras guardar+cargar estado, más).
Ahora la salida es invariante al troceo en los 16
casos del discriminante, con el resultado de la toma
grande de la base; el RMS SMS/GG baja ~0,1 frente a
baterías anteriores por la corrección, con hash y
estado idénticos. Sin cambio de formato de estado.
Rendimiento exacto: caché de la lista de sprites
evaluate→render mode4, invalidada en escrituras
VDP/reset/load. A/B con nombres de core de igual
longitud, 5 repeticiones: Sonic SMS −5,3 % mediana /
−5,2 % mínimo de CPU con resultado idéntico;
Mega Drive/SVP/32X neutros dentro de ruido/layout, sin
cifra que anunciar ahí y sin fps prometidos en tu
equipo. Discriminantes idénticos salvo ese RMS −0,1
en 8 líneas SMS/GG, regresión MD12+SMS/GG 16/16 y 32X
9/9 incluido Virtua Fighter en el frente.

### Regresiones de la 2.9

Batería Mega-CD 28/28 exit 0 comparada con la 2.8:
PNG 410/410 idénticos, WAV 27/28 idénticos y el de
Surgical Strike con igual duración/pico y RMS
1298,5→1298,6 por la fase intencionada del INT5,
`.brm` 5/5 y estados binarios 2/2 idénticos; logs
solo tiempos salvo el debug del sub en Surgical.
MD12 12/12 idéntico a la 2.8 (SoR2 RMS 608,6,
captura inspeccionada) y 32X 9/9 idéntico en
hash/RMS/estado; autoprueba OK; web móvil 390×844
título 2.9, Coffee nb=71680, 0 errores, captura
inspeccionada con «md2win 2.9» visible y diseño
retro intacto. Sin cambio de formato de estado en
ningún frente.


## Novedades de la 2.8

Paquete grande con los tres frentes sobre la 2.7:
Mega-CD HLE (bits de habilitación IRQ de la BIOS),
ejes web (zip/7z, carátulas, .brm, cue, .sav sidecar
y redibujo en pausa) y resto/rendimiento exacto (sin
parche firme, declarado abajo). Solo causa probada con
discriminante propio; sin código de otros emuladores,
sin parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly con el
template parcheado. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 2.8 en Chromium móvil](md2win_2.8_web_movil.png)

### Mega-CD HLE: la BIOS mueve sus bits IRQ ($FF8032)

Según el manual BIOS Mega-CD, tras la inicialización
quedan habilitadas las interrupciones de nivel 2 y
nivel 4, y según las llamadas CD-ROM las de nivel 5
(CDC) y 6 (SCD) se habilitan o deshabilitan sin que
el programa deba tocar esos bits de la máscara
`$FF8032`. La base solo modelaba IEN5 al ROMREAD: tras
el init no se habilitaba IEN4 (INT4 nunca llegaba a un
programa que sigue el manual), `CDCSTART`/`CDCSTARTP`
reanudaban sin habilitar IEN5, `CDCSTOP` no lo
deshabilitaba y `SCDSTART`/`SCDSTOP`/`SCDINIT` no
movían IEN6. Ahora la BIOS HLE mueve sus bits como en
hardware. Causa raíz destapada al habilitar IEN4: un
nivel mayor llegado durante WAITVSYNC sobrescribía y
perdía el menor (INT4 a 75/s pisaba el INT2 del
comando comm); el parche elige la IRQ al ejecutar
desde el latch, sin perder niveles. Mismo núcleo
Mega-CD y Mega-CD 32X, sin cambio de tamaño ni
formato de estado. Discriminante sintético propio sin
ROMs ni discos: base 21/29, parche 29/29 (máscara tras
init `$04`→`$14`; CDCSTART/P `$14`→`$34`; CDCSTOP
`$3E`→`$1E`; SCDSTART modos 1/2/3 habilita IEN6 y
STOP/INIT/modo 0 lo quita; INT2 en WAITVSYNC ya no se
pierde ante INT4; controles ROMREAD+INT5, escritura
del programa en `$FF8032`, ROMREADN, SCDPQ y tamaño de
estado idénticos). Regresión corta del frente (Sonic
CD opening, Fahrenheit, Surgical Strike Mega-CD 32X,
Lunar guardar): 55/58 ficheros idénticos; las 3
diferencias son la fase intencionada de entregar INT4
(captura Sonic f600 con la cabeza +6 sectores y WAV
Sonic/Lunar de igual duración y RMS casi igual).
Límites honestos: INT6 sigue sin levantarse (sin
subcode real; solo se corrige el bit observable), la
auto-pausa ROMREADN no deshabilita IEN5 al encolar el
último sector (su INT5 debe entregarse), DRVOPEN/swap
no mueven IEN5 y la fase fina del INT4 es la ya
modelada, no probada contra hardware. Rutas que
dependieran de que INT4 no se entregara ahora lo
reciben como en hardware y pueden desplazar unos
fotogramas. `CDCSETMODE` sigue stub sin causa probada
y no se fuerza. El HLE sigue parcial: no se promete
el 100 % de ningún fullset.

### Web: zip/7z, carátulas, .brm, cue, .sav y pausa

Seis defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Una entrada mala
en `.zip`/`.7z` (CRC o método no soportado) ya no
bloquea las ROM buenas del mismo archivo: se salta,
juega e importa el resto y el aviso lleva la causa
(también disco en zip y swap). La carátula ilegible o
sin pareja en ruta normal ya no se pierde en silencio
ni da el error falso «Imagen sin juego»: avisa la
causa real (ilegible, sin pareja o no extraída del zip
por CRC). Un `.brm` de tamaño exacto pero basura
(8 KiB/128 KiB con pie Sega) ya no se anuncia
importado sin cambiar ni un byte insertando el
cartucho: error claro sin tocar ni insertar; la válida
idéntica o distinta, igual que antes. Un `.cue` con
sector final parcial (`.bin` truncado) ya no se acepta
truncando en silencio: error claro, y con ROM extra
juega la ROM avisando la causa; WAVE parcial no se
toca. La partida `.sav` sidecar junto a la ROM o en el
zip ya no se pierde en silencio: se importa si el
tamaño casa exacto, se guarda para la extra/biblioteca
y se aplica al abrirla, y lo que no casa se avisa con
la causa. Y cargar estado o reiniciar en pausa ya
redibuja al momento la escena cargada (o el arranque
tras reset) sin ejecutar un fotograma, siguiendo en
pausa. Discriminante en Chromium móvil 390×844: 29
líneas base/parche, 0 errores de página, controles
idénticos salvo la redacción del aviso de carátula
guardada; regresión 70/70 con smoke y captura
inspeccionada con el diseño retro intacto. Límites:
sintéticos propios (el `.7z` se genera con el `7z` del
sistema), `.sav` solo si el tamaño casa exacto,
fotograma en pausa renderizado desde el estado (no
píxel exacto; gafas 3D un ojo hasta continuar) y sin
veredicto Windows/iPhone todavía.

### Resto/rendimiento exacto: sin parche firme

El candidato explorado (check inline de paleta,
parámetros de plano MD cacheados por dirty y
`sprite_line` sin recargas) es exacto —discriminantes
132 líneas idénticas, MD12+SMS/GG 16/16 y 32X 9/9
idénticas incluido Virtua Fighter— pero su ganancia
no sale del ruido/layout y regresa en mínimos en 4/8
títulos del A/B final con nombres de core de igual
longitud (Sonic 2 +1,1 %, Tempo +2,4 %, Darxide
−0,3/+0,8 % mediana/mínimo de CPU, sin cifra firme en
ningún título). No se integra: repetiría declarar una
mejora no demostrada. Sin cambio de este frente en la
2.8 y sin fps prometidos en tu equipo.

### Regresiones de la 2.8

Batería Mega-CD 28/28 exit 0 comparada con la 2.7: PNG 352/410 idénticos y 58 con la fase intencionada de entregar INT4 (mismo nonblack/colores en las inspeccionadas: Sonic CD opening, Silpheed y Shining), WAV 8/28 idénticos y 20 con igual o casi igual duración y RMS casi igual por esa fase, `.brm` 5/5 idénticos y los 2 estados binarios con la fase IRQ desplazada; logs con la máscara `$FF8032` ya con IEN4 y tiempos/ruta del core. MD12 12/12 idéntico a la 2.7 y 32X 9/9
idéntico en hash/RMS/estado; autoprueba OK; web móvil
390×844 título 2.8, Coffee nb=71680, 0 errores,
captura inspeccionada con «md2win 2.8» visible y
diseño retro intacto. Sin cambio de formato de estado
en ningún frente.

## Novedades de la 2.7

Paquete grande con los tres frentes probados sobre la
2.6: Mega-CD HLE (cabecera real del sector), ejes web
(discos corruptos con ROM buena, swap, multitap, cue,
trucos y carátulas) y resto (rendimiento exacto
MD/SMS/GG/32X). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Web recompila el mismo
núcleo a WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.7 en Chromium móvil](md2win_2.7_web_movil.png)

### Mega-CD HLE: CDCREAD/CDCTRN devuelven la cabecera real del sector

`CDCREAD` devuelve en d0.l la cabecera del sector
`mmssffMD` (minuto, segundo, frame en BCD y byte de
modo MD), `CDCTRN` escribe esa misma cabecera de 4 B
en el buffer y la tabla de estado la guarda en +$1C:
es la cabecera real del sector en el disco (bytes
12-15 del sector crudo de 2352 B, tras el sync). La
base la ignoraba y la sintetizaba desde el LBA con
MD=1 siempre en pista de datos y MD=0 en audio: en un
disco Mode 2, un juego que valida MD (o el MSF de la
cabecera) tras CDCREAD/CDCTRN recibía MD=1 y el MSF
del LBA, no los del sector, y un sector Mode 0
(pregap con sync) también recibía MD=1. Ahora, si el
sector en cabeza de la cola CDC es de pista de datos
y trae sync válido, se devuelve su cabecera real
(bytes 12-15): en Mode 2 el juego ve MD=2 y en Mode 0
MD=0, como en hardware. Sin sync válido (pista de
audio, que no tiene cabecera, o pregap a cero generado
por el front-end) se conserva la síntesis anterior
desde el LBA, byte a byte la de antes. En Mode 1 la
cabecera real y la sintetizada coinciden (MSF =
LBA+150 en BCD, MD=1), así que las rutas Mode 1 no
cambian. Mismo núcleo Mega-CD y Mega-CD 32X, sin
cambio de tamaño ni formato de estado.
Discriminante sintético propio sin ROMs ni discos:
base 11/17, parche 17/17 (sector Mode 2
`$00040001` → `$00040002` en CDCREAD, en el buffer de
CDCTRN y en `_cdstat+$1C`; Mode 0 `$00020001` →
`$00020000`; cabecera `01:23:45` Mode 2 encolada en
otro LBA devuelta tal cual; controles Mode 1, audio
sin sync y pregap a cero idénticos, CDCTRN sigue
transfiriendo 2048 B desde +16). Regresión corta del
frente (Sonic CD opening, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): 58/58 ficheros
PNG/WAV/BRM idénticos y 4/4 logs idénticos salvo
tiempos/ruta, porque las cuatro rutas son Mode 1.
Límites honestos: solo se corrige la cabecera
devuelta; el tamaño y el offset de la transferencia
CDC siguen fijos a Mode 1 (2048 B desde +16 en
CDCTRN/DMA/host data 2052 B), porque Mode 2 Form 1
(subheader, datos en +24), Form 2 (2324 B) y el buffer
de 2336 B que el manual da a CDCTRN dependen de
`CDCSETMODE`, que sigue stub sin causa probada y no
se fuerza. Sin sync válido se sigue sintetizando: un
sector de datos corrupto o generado sin cabecera
devuelve el MSF del LBA con MD=1, como antes. El HLE
sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: disco corrupto con ROM buena, swap, multitap, cue, trucos y carátulas

Seis defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Seleccionar un
disco corrupto (un `.iso` no múltiplo de 2048, o un
`.cue` huérfano) junto a una ROM buena, en cualquier
orden, ya no aborta toda la selección: juega e importa
el resto (Lock-On incluido) y el aviso lleva la causa
del disco («ojo: el disco no se pudo abrir: …; se juega
e importa el resto de la selección»); sin ROM extra, el
error del disco de siempre, y con disco bueno + ROM,
idéntico. Cambiar de disco seleccionando el disco
nuevo junto a una ROM extra ya no la pierde sin aviso:
el aviso la nombra como no guardada en la biblioteca,
también en la ruta de partida pendiente de disco; el
swap normal, idéntico. El multitap/mando automático ya
se redetecta tras el swap desde el sector 0 del disco
nuevo (antes seguía el del disco anterior: un disco
cuyo sector 0 pide EA 4-Way Play dejaba
`md_multitap_mode` a 0 tras el swap, aunque abrirlo
directamente sí lo detectaba; los valores manuales se
reaplican igual). Un `.cue` con `PREGAP` o `POSTGAP`
repetidos ya no pisa el primero en silencio desplazando
la pista sin causa: da error claro («La pista N del
.cue repite PREGAP/POSTGAP»), como el `INDEX` repetido;
el cue bueno, idéntico. El texto de trucos sin aplicar
ya no se pierde al cambiar de juego: se guarda al
teclear por juego, como el resto de opciones; aplicar
sigue siendo el botón y no se aplica nada solo. Y la
carátula en ruta disco ya no se pierde sin aviso: se
intenta siempre, se guarda si casa con una ROM extra o
con un juego de la biblioteca, y si no casa el aviso
dice que no se guardó porque el disco no entra en la
biblioteca. Discriminante en Chromium móvil 390×844:
16/16 líneas, 0 errores de página, controles idénticos;
regresión del frente 48/48, Coffee Crisis 600
fotogramas idéntico (nb=116980). Límites: casos con
discos/ROMs sintéticos propios (multitap con disco de
título FIFA sintético en el sector 0, no un disco EA
real; un multidisco real suele repetir título entre
discos), un texto de trucos a medias queda guardado
para ese juego y se reaplica solo al cargarlo, igual
que ya pasaba tras pulsar Aplicar con errores. Siguen
conocidos `.rar` sin ruta limpia, nombres ZIP CP437 sin
flag UTF-8, dos discos con el mismo nombre de cue/bin
sin desambiguar y estado cargado en pausa sin redibujo
hasta despausar.

### Resto: rendimiento exacto MD/SMS/GG/32X

Sin cambio visual, sonoro ni de estados (hash/RMS/
estado/framebuffer idénticos base/parche en
discriminantes 41+14+34+11+1+10 líneas —incluido uno
nuevo de overscan con fondo de márgenes, tomas de audio
irregulares de 1 a 4096 muestras por llamada, mono SMS
con estado y estéreo GG con vuelta a SMS—, regresión
MD12+SMS/GG4 16/16 y 32X 9/9 incluido Virtua Fighter).
La paleta MD se copia solo cuando CRAM cambia de verdad
(dirty puesto en la única escritura de `cram[]`, en
restauración de estado y limpio al copiar/reset, en vez
de comparar 128 B en cada línea) y el color de fondo de
segmento y márgenes de overscan sale de la LUT de
paleta en vez de las tres divisiones de `rgb()` por
segmento/línea. El remuestreador 53267→44100 de MD y
SMS, con `used>=7`, recorre los 16 taps con puntero
contiguo sin la rama de historial por tap (con `used<7`
va por el bucle de siempre; mismos taps, mismo orden de
suma, mismo resultado muestra a muestra). Y en SMS
mono, si los estados de filtro de ambos canales son
iguales (el caso normal), el filtro de audio se calcula
una vez y se copian los estados (con estados distintos,
p. ej. carga de estado GG, va por el bucle de siempre;
GG estéreo no entra). El A/B del frente aislado (nombres de core de igual
longitud, 5 reps entrelazadas, identidad total) dio el
mínimo del parche por debajo del mínimo base en los 8
títulos (−0,2 a −0,9 %, ~0,5 % típico) sin solape cero
en ninguno: ya ahí no había cifra firme por título. Y
al remediar el binario integrado contra la 2.6 con el
mismo método (`core_aaaa.so`=2.6, `core_cccc.so`=2.7;
5 reps entrelazadas, ms CPU por fotograma
mediana/mínimo, identidad hash/RMS/estado/framebuffer
en todas, sin traducción a fps en tu equipo), el
resultado ya no sostiene ni esa ganancia típica: Sonic
SMS −0,2 %/−0,7 %, Sonic 2 +0,2 %/−0,1 %, Streets of
Rage 2 +0,7 %/+0,9 % (confirmado con 7 reps extra:
+1,2 %/+1,8 %), Virtua Racing SVP +0,0 %/+0,0 %,
Knuckles Chaotix +0,9 %/+0,7 % (7 reps extra:
−0,1 %/+0,6 %), Tempo −1,2 %/−1,8 %, Darxide (PAL)
+0,1 %/+0,0 % y Virtua Fighter +0,5 %/−0,1 %. Es
decir: hay regresión en mínimos en Streets of Rage 2
y Chaotix en el binario integrado —el cambio Mega-CD
de esta misma versión mueve el layout del binario y
eso basta para mover estas cifras ~1 %—, así que este
frente se declara prescindible y sin cifra firme: se
mantiene porque es trabajo estrictamente menor por
construcción y exacto en todas las pruebas, no porque
se haya probado una ganancia en el integrado. Si en tu
equipo rindiera peor, quitarlo no pierde ninguna
función.

### Regresiones del integrado y límites

Batería Mega-CD 28/28 exit 0 comparada con la 2.6: PNG 410/410 idénticos, WAV 28/28 idénticos, `.brm` 5/5 idénticos y estados binarios 2/2 idénticos; logs idénticos salvo tiempos y ruta del core. Es lo esperado: las rutas de la batería son Mode 1, donde la cabecera real coincide con la sintetizada, y el resto exacto no cambia ninguna muestra. MD12 12/12 y 32X 9/9 idénticos a la 2.6 en hash/RMS/estado; discriminantes integrados Mega-CD 17/17, resto 41+14+34+11+1+10 líneas idénticas a lo probado y ejes web 16/16 sobre la web final con 0 errores; autoprueba OK (md2win 2.7). Sin cambio de formato de estado en ningún frente.

Web en Chromium móvil 390×844 con título 2.7, Coffee
Crisis nb=71680, 0 errores y captura inspeccionada
(diseño retro intacto). Límites honestos: Mega-CD HLE
parcial (arriba), `CDCSETMODE` stub sin causa, `.rar`
sin ruta limpia, rendimiento medido solo en máquina
compartida y sin fps en tu equipo hasta tu medida en
Windows/iPhone, pendiente tu veredicto.

## Novedades de la 2.6

Paquete grande con los tres frentes probados sobre la
2.5: Mega-CD HLE (la cabeza CD-DA recorre el disco
secuencial), ejes web (multidisco, carátulas, filtro,
rotación, biblioteca y discos) y resto (rendimiento
exacto SMS/GG). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Web recompila el mismo
núcleo a WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.6 en Chromium móvil](md2win_2.6_web_movil.png)

### Mega-CD HLE: la cabeza CD-DA ya cruza pistas como la real

`MSCPLAY` reproduce en continuo desde la canción
designada siguiendo por las siguientes; `MSCPLAY1` solo
una vez y `MSCPLAYR` repite la designada. La base, al
cruzar el fin de una pista en continuo, saltaba al
INDEX 01 de la siguiente comiéndose su pregap entero
(normalmente 150 sectores = 2 s: cada canción siguiente
entraba unos 2 s antes y el audio INDEX 00 nunca
sonaba); al acabar la última pista la repetía desde su
inicio para siempre, un `MSCPLAYR` no pedido, sin llegar
nunca a la pausa de fin de disco; sonando sobre una
pista de datos la posición quedaba congelada en estado
«sonando», sin avanzar en mute ni llegar a la siguiente
pista de audio; y el scan inverso se atascaba en el
INDEX 01 sin cruzar al pregap/pista anterior (el scan
hacia delante con modo una-sola-vez pausaba al cruzar en
vez de mover la cabeza). Ahora la cabeza avanza sector a
sector siempre que suena/scan sin lectura CDC en curso
(la excepción ROMPAUSEON de Earthworm Jim se conserva):
solo suena el audio, datos/lead-in avanzan en silencio;
en continuo sigue por el pregap de la siguiente y pausa
en el lead-out si no hay siguiente; repetir vuelve a su
INDEX 01 y una-sola-vez pausa, como antes; el scan cruza
pistas en ambos sentidos sin aplicar el modo de
reproducción. Sin cambio de tamaño ni formato de estado.
Discriminante sintético sin ROMs/discs: base 16/28,
parche 28/28, controles idénticos (una-sola-vez,
repetir, avance intra-pista, pausa, `sizeof(MCD)`).
Regresión corta del frente (Sonic CD, Fahrenheit,
Surgical Strike Mega-CD 32X, Lunar guardar): 58/58
ficheros PNG/WAV/BRM idénticos y 4/4 logs idénticos
salvo tiempos/ruta, porque ninguna de esas rutas cruza
fin de pista CD-DA en su duración. Límites honestos: la
pausa de fin de disco usa el mismo estado que
una-sola-vez al acabar su pista (si el CDD real quedara
en stop en lead-out no está cerrado en el manual leído y
no se inventa otro estado), `CDCSETMODE` sigue stub sin
causa probada y el HLE sigue parcial: no se promete el
100 % de ningún fullset.

### Web: swap, carátulas, filtro, rotación, biblioteca y discos

Ocho defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Cargar una partida
guardada con el disco B estando el A ya no queda en
pausa tras insertar el disco correcto: sigue jugando
como anuncia el aviso (el swap normal, idéntico). Un ZIP
con ROM sin extensión (`romC` + `romC.png`) ya guarda su
carátula, como con extensión y en .7z; solo
carátula/readme sigue dando «el ZIP no contiene ninguna
ROM». Tocar el filtro/shader antes de cargar ningún
juego ya no deforma el lienzo en blanco (pasaba a
aspecto 300/150); con juego en pausa sigue redibujando
su fotograma. Girar 270°→0° ya en pantalla completa
vuelve a bloquear landscape, en vez de dejar la
orientación desbloqueada del giro anterior. Seleccionar
un archivo corrupto primero junto a una ROM buena ya no
aborta toda la selección: juega la buena y el corrupto
queda apuntado con su causa («no se pudo con:
corrupto.zip: ZIP no válido»); un solo archivo corrupto
da el mismo error de siempre. Si IndexedDB rechaza
borrar una ROM de la biblioteca ya no se anuncia
«borrada»: se avisa del rechazo con causa y el juego
sigue en la lista. Seleccionar dos discos avisa de que
la selección traía N discos y solo se abrió/insertó
este, que los demás no se guardan (cámbialos con 💿
Cambiar disco); un solo disco, idéntico. Y cargar un
disco ya no deja carátula ni sistema huérfanos en local
pese al aviso «no guardado en biblioteca»: con disco no
se captura carátula automática ni se apunta sistema.
Discriminante en Chromium móvil 390×844: 14/14 líneas,
0 errores de página, controles idénticos; regresión del
frente 46/46, Coffee Crisis 600 fotogramas idéntico
(nb=116980). Límites: rotación con
`screen.orientation`/fullscreen simulados (no es un móvil
físico ni prueba el lock real de Chrome Android),
borrado con `kvDel` forzado a fallar (no una cuota
real), swap/discos con ISO sintéticos propios. Paridad
PAR `00VV` declarada sin tocar: la web escribe la
palabra completa (decisión 2.4) y el escritorio escribe
solo el byte exacto si `val<=0xFF`, así que el mismo
código puede dar distinto resultado en web y escritorio;
no se cambia sin prueba. Siguen conocidos `.rar` sin
ruta limpia, nombres ZIP CP437 sin flag UTF-8, dos
discos con el mismo nombre de cue/bin sin desambiguar,
estado cargado en pausa sin redibujo hasta despausar y
carátula en archivo con disco no guardada.

### Resto: rendimiento exacto SMS/GG

Sin cambio visual, sonoro ni de estados (hash/RMS/
estado/framebuffer idénticos base/parche en
discriminantes 41+14+34+11+1 líneas —incluido uno nuevo
de PSG con 240000 muestras deterministas—, regresión
MD12+SMS/GG4 16/16 y 32X 9/9 incluido Virtua Fighter).
El fondo SMS modo 4 pinta la celda completa de 8
píxeles sin el cálculo de chunk ni el switch del bucle
general cuando la celda está alineada y no cruza x=192
(franja fina, celdas parciales y borde 192 siguen por el
bucle general intacto), y el PSG, si ningún contador de
tono/ruido vence dentro de la muestra, avanza los
contadores de una vez y devuelve el nivel constante (con
algún toggle va por el bucle de siempre). Hallazgo de
método: el nombre/ruta del `.so` mueve la medida MD ~9 %
por layout en memoria (probado base-vs-base), así que el
A/B del integrado se midió con nombres de igual longitud
(`core_aaaa.so`=2.5, `core_cccc.so`=2.6; 5 reps
entrelazadas, ms CPU por fotograma mediana/mínimo,
identidad total en todas, sin traducción a fps en tu
equipo): Sonic SMS −7,5 %/−7,2 %, confirmado con 7 reps
extra −8,9 %/−6,6 % sin solape de rangos (firme);
Sonic 2 +0,8 %/−0,9 %, Streets of Rage 2 −0,7 %/+1,0 %,
Virtua Racing SVP −1,5 %/−2,4 %, Knuckles Chaotix
+2,7 %/+1,5 %, Tempo +0,3 %/+0,3 %, Darxide (PAL)
+0,3 %/+0,8 % y Virtua Fighter +0,4 %/+0,8 % son
ruido/layout, sin cifra firme: el código SMS no se
ejecuta en 32X, el SVP no cambia y el PSG es neutro en
MD, así que esos movimientos son de layout del binario,
no trabajo nuevo ni regresión clara.

### Regresiones del integrado y límites

Batería Mega-CD 28/28 exit 0 comparada con la 2.5: PNG 410/410 idénticos, WAV 28/28 idénticos y `.brm` 5/5 idénticos; estados binarios 1/2 idéntico (Shining) y el de Road Avenger difiere en 9 bytes de posición de cabeza CD-DA (mismo tamaño y formato; la ruta que lo carga da PNG/WAV idénticos y solo cambia el LBA de cabeza en el fotograma 1020, 31294 → 31305, porque ahora la cabeza avanza en silencio sobre la pista de datos en vez de quedarse congelada, la causa buscada); logs idénticos salvo tiempos, ruta del core y ese LBA. Ninguna ruta de la batería cruza fin de pista CD-DA en continuo, así que el pregap/lead-out nuevo no desplaza ningún PNG/WAV de la batería. MD12 12/12 y 32X 9/9 idénticos a la 2.5 en hash/RMS/estado; discriminantes integrados Mega-CD 28/28, resto 41+14+34+11+1 líneas idénticas a lo probado y ejes web 14/14 sobre la web final con 0 errores; autoprueba OK (md2win 2.6). Sin cambio de formato de estado en ningún frente.

Web en Chromium móvil 390×844 con título 2.6, Coffee
Crisis nb=71680, 0 errores y captura inspeccionada
(diseño retro intacto). Límites honestos: Mega-CD HLE
parcial (arriba), `CDCSETMODE` stub sin causa, `.rar`
sin ruta limpia, paridad PAR `00VV` web/escritorio
declarada arriba sin tocar, rendimiento medido solo en
máquina compartida y sin fps en tu equipo hasta tu
medida en Windows/iPhone, pendiente tu veredicto.


## Novedades de la 2.5

Paquete grande con los tres frentes probados sobre la
2.4: Mega-CD HLE (tono PCM exacto del RF5C164), ejes web
(biblioteca, carátulas, guardado, mandos, puntero,
importación y visor) y resto (rendimiento exacto MD/SVP,
SMS/GG y 32X). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Web recompila el mismo
núcleo a WebAssembly con el template parcheado. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.5 en Chromium móvil](md2win_2.5_web_movil.png)

### Mega-CD HLE: el tono PCM ya no queda bajo

El RF5C164 avanza la dirección de cada canal PCM en FD
por tick interno de 30,72 µs (32552 Hz, el reloj que el
manual Mega-CD ver. 0.10 documenta para stopwatch/timer),
pero la salida de audio del núcleo va a 53267 Hz: el
avance exacto por muestra es fraccionario. La base hacía
la división entera en cada muestra y perdía el resto
siempre, así que el tono PCM quedaba sistemáticamente
bajo, más cuanto menor es FD: −0,044 % con FD=$0800
(≈0,8 cents), −0,28 % en notas graves (FD=$0100), −18 %
con FD=2 y un canal con FD=1 no avanzaba nunca (quedaba
clavado en la misma muestra y su posición legible en
`$FF0021/$FF0023` no se movía). Ahora se acumula el resto
del remuestreo por canal y tras N muestras el avance es
el exacto del modelo; canal apagado, global OFF y
loop-stop no acumulan, como antes. Sin cambio de tamaño
ni formato de estado (el resto no viaja en el estado: al
cargar se pone a cero, desfase menor que un incremento de
dirección; la dirección guardada se conserva exacta).
Discriminante sintético sin ROMs/discs: base 14/22,
parche 22/22, controles idénticos (FD=0, canal/global
OFF, marcador `$FF` y loop, ruta de registros,
guardar/cargar estado, `sizeof(MCD)`). Regresión corta
del frente (Sonic CD, Fahrenheit, Surgical Strike
Mega-CD 32X, Lunar guardar): PNG de Sonic/Lunar y el
guardado `.brm` idénticos; los 4 WAV cambian por el
efecto buscado (misma duración, nivel comparable, tono
exacto) y 12 PNG FMV de Fahrenheit/Surgical se desplazan
de fase porque su driver sincroniza el streaming con la
posición PCM: al ritmo correcto el vídeo va ligeramente
por delante de la base lenta, inspeccionado sin
corrupción ni negro. Límites honestos: el modelo sigue
con 32552 Hz entero (el reloj real 12,5 MHz/384 difiere
2,6 ppm), no se modela el hold/interpolación del DAC ni
los wait states de Wave RAM/ON-OFF, `CDCSETMODE` sigue
stub sin causa probada y el HLE sigue parcial: no se
promete el 100 % de ningún fullset.

### Web: biblioteca, carátula, slot, mandos, puntero, cuota y visor

Siete defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Si con el filtro de
una colección activo se borraba su último juego (o se
quitaba de la colección), la lista salía vacía («0 de N»)
hasta el siguiente refresco: ahora la colección muerta se
normaliza a «Todas» antes de filtrar. La miniatura
automática a los 4 s ya no puede ser el fotograma del
juego anterior si pausas nada más cargar (u ocultas la
pestaña): solo captura sin pausa y con un fotograma ya
dibujado de ese juego, reintentando cada 4 s (tope
~10 min; la carátula sidecar sigue mandando). Un slot con
estado pero sin fecha (meta rechazada o perdida) se
anuncia «guardado (sin fecha)» en vez de «vacío». Los
mandos ya no cambian de jugador al desconectar uno: la
asignación es estable por índice del navegador y el
primer mando que aparece sigue siendo el jugador 1. Soltar
un botón del ratón fuera de la pantalla sin haber pulsado
sobre ella ya no deja pegado el botón de Mega
Mouse/pistola. Si el navegador rechaza guardar una ROM en
importación múltiple (cuota), el aviso dice la causa y no
queda apuntada en la biblioteca. Y el visor de memoria sin
juego avisa de que hay que abrir uno, en vez de volcar
ceros como si hubiera memoria. Discriminante en Chromium
móvil 390×844: 9/9 casos, 0 errores de página; regresión
del frente 47/47, Coffee Crisis 600 fotogramas idéntico
(nb=116980). Límites: cuota/meta y gamepads del
discriminante son simulados, no cuota ni mando físico;
siguen conocidos la carátula en archivo con disco no
guardada, dos discos con el mismo nombre sin desambiguar,
estado en pausa sin redibujo hasta despausar, `.rar` sin
ruta limpia y nombres ZIP CP437 sin flag UTF-8.

### Resto: rendimiento exacto MD/SVP, SMS/GG y 32X

Sin cambio visual, sonoro ni de estados (hash/RMS/
estado/framebuffer idénticos base/parche en
discriminantes 41+14+34+11 líneas —incluido uno nuevo de
paleta restaurada con otra paleta en medio—, regresión
MD12+SMS/GG4 16/16 y 32X 9/9 incluido Virtua Fighter).
La paleta MD/SMS se refresca por flag dirty en vez de
comparar 128/64 bytes en cada segmento/línea (en SMS el
refresco sigue tras el chequeo de display apagado, como
antes: el discriminante nuevo cazó esa regresión en la
primera versión antes de integrar); el plano Mega Drive
sin ventana ni vscroll de 2 celdas va por celdas sin
recalcular ventana/vscroll por tramo (ventana y 2-cell
siguen por el bucle general intacto); el cargo de bus
plano del 68K quita tres chequeos de contexto que la ruta
ya garantiza; el SVP comprueba primero sus tops
frecuentes (70 % de las instrucciones en Virtua Racing);
y SMS hoistea offsets de fondo y salta sprites fuera del
tramo visible o transparentes. Medido A/B en máquina
compartida (5 reps entrelazadas, ms CPU por fotograma
mediana/mínimo, sin traducción a fps en tu equipo):
Sonic 2 −5,0 %/−4,8 % y Virtua Racing SVP −5,2 %/−5,9 %
sin solape de rangos (firmes), Streets of Rage 2
−6,6 %/−6,4 %; Sonic SMS −1,0 %/−1,8 % modesto; y 32X
mejora en mediana y mínimo en los cuatro títulos
(Chaotix −1,6 %, Tempo −2,4 %, Darxide −0,9 %, Virtua
Fighter −1,1 % en mediana) pero con solape de rangos por
la carga compartida, sin cifra 32X firme por título.

### Regresiones del integrado y límites

Integrado secuencial: `py_compile` OK, autoprueba «AUTOPRUEBA OK» (md2win 2.5), discriminantes de los tres frentes en el integrado (Mega-CD 22/22 idéntico al parche, resto 41+14+34+11 líneas idénticas, ejes 9/9 sobre la web final con Coffee nb=116980), MD12 12/12 y 32X 9/9 idénticos a la 2.4 en hash/RMS/estado. Batería Mega-CD de cierre 28/28 con exit 0, comparada con la 2.4: PNG 369/410 idénticos y 41 distintos por la fase que desplaza la sincronía PCM (10 Fahrenheit, 18 Keio, 8 Surgical Strike, 1 Supreme Warrior, 1 Lunar con 5 píxeles y 1 Shining Force CD; montaje 24|25 inspeccionado, FMV/anime coherente sin corrupción ni negro); WAV 3/28 idénticos (Shining largo, Snatcher, Sonic Palmtree) y 25 cambian por el tono PCM exacto buscado, misma duración y nivel RMS comparable salvo Keio, donde también cambia el total de muestras capturadas (+4416 en control, −16927 en largo) al desplazarse su intro sincronizada por posición PCM; backup `.brm` 5/5 idénticos; los 2 estados `.bin` guardados en ruta con PCM activo difieren en la dirección PCM exacta y la fase (mismo tamaño y formato, y las rutas que los cargan completan con PNG idénticos); logs solo tiempos, línea WAV y subpc/LBA de la misma sincronía.

Web en Chromium móvil 390×844 con título 2.5, Coffee
Crisis nb=71680, 0 errores y captura inspeccionada
(diseño retro intacto). Límites honestos: Mega-CD HLE
parcial (arriba), `.rar` sin ruta limpia, rendimiento
medido solo en máquina compartida y sin fps en tu equipo
hasta tu medida en Windows/iPhone, pendiente tu
veredicto.

## Novedades de la 2.4

Paquete grande con los tres frentes probados sobre la
2.3: Mega-CD HLE (DSR del CDC), ejes web (archivo
anidado, PAR, audio suspendido, carátulas y botones sin
juego) y resto (rendimiento exacto SMS/GG, MD/SVP y
32X). Solo causa probada con discriminante propio; sin
código de otros emuladores, sin parches por juego y
diseño retro intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.4 en Chromium móvil](md2win_2.4_web_movil.png)

### Mega-CD HLE: DSR del CDC se apaga al transferir

Manual Mega-CD ver. 0.10, páginas de `$FF8004` (sub) y
`$A12004` (principal): EDT (bit 15) = «todos los datos
del CDC han sido transferidos»; DSR (bit 14) = «dato
del CDC puesto en el registro host» (`$FF8008` /
`$A12008`). La base ponía DSR = cola CDC no vacía, así
que con el sector ya transferido —drenado por host
hasta EDT, `CDCTRN` o DMA de `CDCREAD`— el registro
host ya leía `$FFFF` pero DSR seguía a 1 hasta
`CDCACK`: un cargador que sondeara DSR después de
transferir y antes del ACK veía un dato que ya no
estaba. Ahora DSR = hay sector en cola y no consumido;
tras `CDCACK` el siguiente sector vuelve a dar DSR=1,
como en hardware. Sin cambio de tamaño ni formato de
estado. Discriminante sintético sin ROMs/discs: base
22/28, parche 28/28, controles idénticos (DSR sin
sectores y con sector sin transferir en ambos lados,
EDT y host tras drenar, copias `CDCTRN`/DMA, siguiente
sector tras ACK, ACK sin transferir no libera).
Regresión corta del frente (Sonic CD, Fahrenheit,
Surgical Strike Mega-CD 32X, Lunar guardar): 58/58
ficheros PNG/WAV/BRM idénticos y 4/4 logs idénticos,
sin efecto observable en esas rutas. Límites honestos:
DSR se modela a nivel BIOS/cola HLE, no ciclo a ciclo
del LC8951, y sigue espejado en ambos lados como antes
(el lado no destino no está probado con fuente
primaria); `CDCSETMODE` sigue stub sin causa probada,
CDD directo, subcode R-W/CD+G, parpadeo LED y reset de
puerta sin modelar, y el HLE sigue parcial: no se
promete el 100 % de ningún fullset.

### Web: archivo anidado, PAR 00xx, audio, carátula y botones

Cinco defectos solo de la web (template), sin cambio de
formato de estado ni `.sav` válido. Un archivo dentro
de otro archivo (`.zip` con el `.zip` del disco o de
varias ROM dentro, p. ej. la carpeta de Drive
reempaquetada) ahora se expande entero, también al
cambiar de disco, con tope de 3 niveles: antes el
`.bin` del disco sonaba como cartucho Mega Drive y
quedaba en la biblioteca, o la selección ni cargaba
(«demasiado pequeño») perdiendo las ROM del interior.
Los trucos Pro Action Replay de palabra con byte alto
cero (`FF0000:00FF`) escriben los dos bytes; antes
solo el bajo y en la dirección equivocada. Si el audio
del navegador se suspende (llamada, Safari), ya no se
acumula audio viejo en cola durante la interrupción:
al volver suena lo nuevo (30 fotogramas encolaban 30
mensajes sin consumidor; ahora 0, y en marcha sigue
30/30). Las carátulas sidecar se acotan a 320×640 (una
imagen altísima ya no puede agotar el almacenamiento
de la biblioteca) y si el navegador rechaza guardar la
carátula se avisa, en vez de anunciar que se guardó.
Sin juego cargado, Pausa/Guardar/Cargar/Reiniciar
avisan de que hay que elegir una ROM (antes Pausa
quedaba en «Continuar» sin nada pausado y Guardar
parecía guardar sin hacerlo); Reiniciar en pausa avisa
de que reinició. Discriminante en Chromium móvil
390×844: 9/9 casos, 0 errores de página; regresión del
frente 41/41, Coffee Crisis 600 fotogramas idéntico
(nb=116980 en el frente).

### Resto: rendimiento exacto SMS/GG, MD/SVP y 32X

Sin cambio visual, sonoro ni de estados (hash/RMS/
estado/framebuffer idénticos base/parche en
discriminantes 41+14+34 líneas, regresión MD12+SMS/GG4
16/16 y 32X 9/9 incluido Virtua Fighter). Memoria
SMS/GG inline en el despacho Z80 con la misma ruta
rápida de la 2.1 sin llamada entre unidades (espejo
refrescado en `sms_frame` y en escrituras de
`mem_ctrl`/`sega_fffc`/bancos; resto de mappers/BIOS/
RAM de cartucho por la ruta completa), colisión de
sprites SMS por máscara de 256 bits, sprites Mega
Drive por columnas de tesela con el mismo orden,
colisión y recorte, YM2612 con `eg_step`/`egrate_inc`/
`op_calc` always_inline, SVP `hot`, y `sys_pre`/audio
con un solo OR, `pad_mask` solo si cambió y lecturas
de audio diferidas a cuando hay muestra. Medido A/B en
máquina compartida (5 reps entrelazadas, ms CPU por
fotograma mediana/mínimo, sin traducción a fps en tu
equipo): Sonic SMS −6,9 %/−9,0 % sin solape de rangos
(firme), Virtua Racing SVP −2,0 %/−1,9 %, Sonic 2
−1,4 %/−1,6 %; Streets of Rage 2 dentro del ruido
(+1,2 % mediana, −1,2 % mínimo) sin cifra firme, y 32X
dentro del ruido (~1-2 %: Chaotix −2,2 %/−2,5 %, Tempo
−0,9 %/−0,1 %, Darxide −0,9 %/−0,2 %, Virtua Fighter
+0,1 %/−0,6 %) sin ganancia 32X declarada.

### Regresiones del integrado y límites

Autoprueba OK, MD12 12/12 idéntico a la 2.3 (SoR2 RMS 608,6), 32X 9/9 idénticos en hash/RMS/estado, discriminantes integrados idénticos a lo probado por cada frente (Mega-CD 28/28, resto 41+14+34 líneas, ejes 9/9). Batería Mega-CD 28: 28/28 exit 0, con PNG 410/410, WAV 28/28, `.brm` 5/5 y estados `.bin` 2/2 idénticos a la 2.3; los logs solo difieren en tiempos de ejecución.

Web en Chromium móvil 390×844 con título 2.4, Coffee
Crisis nb=71680, 0 errores y captura inspeccionada
(diseño retro intacto). Límites honestos: Mega-CD HLE
parcial (arriba), `.rar` sin ruta limpia, rendimiento
32X no firme y sin fps en tu equipo hasta tu medida en
Windows/iPhone, pendiente tu veredicto.

## Novedades de la 2.3

Paquete grande con los tres frentes probados sobre la
2.2: Mega-CD HLE (el tick de stopwatch/timer INT3 a su
periodo documentado), ejes web (biblioteca, formatos y
opciones) y resto (rendimiento exacto MD/SMS/SVP/32X).
Solo causa probada con discriminante propio; sin código
de otros emuladores, sin parches por juego y diseño
retro intacto. Web recompila el mismo núcleo a
WebAssembly con el template parcheado. Entrega local:
pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.3 en Chromium móvil](md2win_2.3_web_movil.png)

### Mega-CD HLE: stopwatch y timer INT3 a 30,72 µs

Manual Mega-CD ver. 0.10, páginas de `$FF800C`
(stopwatch) y `$FF8030` (timer INT3): en ambas, «each
clock tick represents 30.72 us». 30,72 µs de periodo son
32552 Hz (el reloj de muestreo PCM). La 2.2 generaba
esos ticks a 30720 Hz: la cifra del manual leída como
frecuencia en vez de periodo, así que el stopwatch y la
cadencia INT3 iban un 5,6 % lentos en Mega-CD y
Mega-CD 32X. Ahora los ticks van a 32552 Hz con el
mismo acumulador de resto, y la cuenta de RES0 pasa de
3072 a 3255 ticks para que su duración observable siga
siendo los ~100 ms documentados (antes salían por
casualidad aritmética con el tick erróneo). Sin cambio
de tamaño ni formato de estado. Discriminante sintético
sin ROMs/discs: base 11/17, parche 17/17, con controles
idénticos (lectura del timer = valor fijado, INT3
presente tras 1 s y ausente a 7 ms con n=255 y siempre
con n=0, stopwatch solo se limpia escribiendo 0, RES0
lee 0 a 99 ms y 1 a 101 ms en ambos, trocear el tiempo
no pierde ticks, tamaño de estado). Regresión corta del
frente con juegos (Sonic CD, Fahrenheit, Surgical
Strike Mega-CD 32X, Lunar guardar): 57/58 ficheros
PNG/WAV/BRM idénticos; el único distinto es el WAV de
Lunar guardar, cuyo driver PCM va a cadencia INT3
(`irq_mask=$2C`) y ahora suena a la cadencia de
hardware (RMS 1444,8 → 1439,8, mismos PNG y mismo
`.brm`). Límites honestos: 32552 Hz es el entero del
periodo documentado con 4 cifras (el reloj real,
12,5 MHz/384 = 32552,08 Hz, difiere en 2,6 ppm, por
debajo de la precisión del manual) y la fase del tick
respecto al arranque no está cerrada; CDCSETMODE sigue
stub sin causa probada, CDD directo, subcode R-W/CD+G,
parpadeo LED y reset de puerta sin modelar, y el HLE
sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: biblioteca mixta, .7z, ZIP truncado y filtro

Cuatro defectos solo de la web (template), sin cambio
de formato de estado ni `.sav` válido. Una selección
mixta con un disco Mega-CD (`.iso/.cue/.chd`) o con
Sonic & Knuckles + cartucho superior cargaba el
disco/combo y perdía en silencio las demás ROM de la
selección: un `.zip`/carpeta entero con un disco o con
S&K dentro perdía el resto de juegos. Ahora las ROM
extra se importan en segundo plano por la misma vía de
siempre (con `.cue` los `.bin` son pistas, no extra, y
los componentes del combo no se importan por separado;
combo exacto y disco solo quedan como hasta ahora, y
las carátulas de las extra también casan). La misma ROM
de extensión desconocida (`juego.rom`, o sin extensión)
cargaba suelta y dentro de un `.zip` pero dentro de un
`.7z` salía «no contiene ninguna ROM»: el lector 7z
ahora tiene el mismo fallback de candidatos desconocidos
que el zip (un `.7z` solo readme+.sav sigue rechazado
claro, y solo entra el desconocido si no hay ninguna
ROM/disco de extensión conocida). Un ZIP con el
directorio central truncado (nombre/extra/comentario
declarados fuera del fichero) se aceptaba con un nombre
basura formado por los bytes siguientes, EOCD incluido,
y la ROM quedaba en biblioteca con ese nombre; ahora se
rechaza claro («ZIP corrupto (directorio central
truncado)»), y de paso el extra ZIP64 `0x0001` más
corto que los campos saturados que declara se rechaza
con causa («ZIP64 corrupto (extra corto…)»). Y con el
alcance del filtro en «este juego» o «este sistema»,
cambiar el filtro mientras una carga estaba en curso se
anunciaba aplicado pero no se guardaba, y al terminar la
carga el filtro guardado del juego nuevo lo pisaba en
silencio; ahora el cambio se apunta y la carga lo aplica
y guarda ya con la identidad nueva (con otra carga en
cola se espera a la última, y si la carga falla se
descarta y vuelve el filtro guardado del juego que sigue
en marcha; el alcance global queda como hasta ahora).
Límites: con disco corrupto + ROMs manda el error del
disco y las extra no se importan en ese intento; con
`.cue`, un `.bin` extra que en realidad fuera una ROM
suelta se trata como pista; cambiar solo el alcance del
filtro durante la carga no se apunta. Siguen sin cambio
la carátula en archivo con disco no guardada, dos discos
con el mismo nombre de cue/bin sin desambiguar, el
estado cargado en pausa sin redibujo hasta despausar,
los nombres ZIP CP437 sin flag UTF-8 y `.rar` sin ruta
limpia.

### Rendimiento exacto (MD, SMS/GG, SVP y 32X)

Sin cambio visual, sonoro ni de formato de estados. El
núcleo se compila sin LTO (escritorio y web), así que
cada llamada entre unidades por acceso de bus costaba de
verdad: los accesos 68K `bus_r8/r16/w8/w16` pasan a
inline en la cabecera con ruta plana directa sobre
ROM/RAM cuando ningún otro dispositivo puede reclamar
esas direcciones (sin Mega-CD, 32X, EEPROM, SRAM en el
cartucho, mapper, Game Genie ni watchpoints; con
cualquiera de ellos se va por la ruta lenta de siempre,
con los mismos cuerpos renombrados `bus_*_slow` y
envoltorios exportados intactos para DMA y el
recompilado, que usa la misma ruta plana), con el mismo
cargo de bus de 4 ciclos + robo de refresco; el
despacho Z80 también va inline (SMS/GG directo, en Mega
Drive la RAM Z80 directa, el resto a los cuerpos de
siempre); `advance_audio` siempre inline; tramos de
fondo de celda 1..8 bytes con tamaño constante en VDP y
SMS; y alineación de funciones calientes (solo layout;
en `mars_run_cycles` empeoraba Tempo y no se aplicó).
Medido en máquina compartida, reps entrelazadas con
orden rotado, hash/RMS/estado idénticos base/parche en
todas: Streets of Rage 2 −7,0 % de CPU por fotograma
(mediana; −8,2 % en el mínimo) y Sonic 2 −4,5 %
(−4,3 % mínimo), sin solape de rangos; Virtua Racing
SVP −1,5 % (−2,7 % mínimo) y Sonic SMS −1,0 %
(−1,5 % mínimo), con solape en la cola, no firmes.
**32X dentro del ruido, sin cifra firme**: Chaotix
−2,0 % y Tempo −1,0 % en mediana pero Tempo empeora en
mínimo y Darxide/Virtua Fighter van +0,6/+0,7 % en
mediana, dentro del ruido/layout conocido (~1-2 %);
solo se declara que no hay regresión clara. El binario
crece por el inline de bus/Z80/audio. Las cifras solo
valen dentro de cada A/B en la máquina compartida; no
se traducen a fps en el equipo de Efren sin su medida
en Windows/iPhone. Sin hallazgo de precisión nuevo esta
ronda: nada parcheado a ciegas sin discriminante.

### Regresiones de la 2.3 en harness

Autoprueba OK. MD12 12/12 idéntico a la 2.2 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 2.2 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD 17/17 (base 11/17; el discriminante se adaptó
al inline de bus de resto con stubs `bus_*_slow`, sin
tocar el núcleo), resto identidad línea a línea salvo
el sha de estado de las 4 líneas de disco sintético
(contadores stopwatch/timer del tick corregido, con
hash y RMS idénticos) y ejes con los cuatro casos
corregidos y controles idénticos, 0 errores sobre la
web final. Web recompilada en Chromium móvil 390×844:
título 2.3, Coffee Crisis nb=71680, 0 errores, captura
inspeccionada. Batería Mega-CD 28 completa: 28/28 exit 0. Contra la 2.2, PNG 350/410 idénticos y los 60 distintos solo en Keio (control y largo), Popful Mail, Silpheed y SoulStar, que marcan su ritmo con el stopwatch/timer: con el tick a su cadencia de hardware la animación va desfasada respecto a la captura a fotograma fijo (misma escena y juego coherente en el montaje inspeccionado, sin negro ni corrupción; en Silpheed el marcador y la secuencia de fin de partida caen en otro instante). WAV 16/28 idénticos y 12 distintos en rutas cuyo driver usa INT3/stopwatch (Ecco, Keio ×2, Lunar ×4, Popful, Silpheed, Sonic Palmtree, SoulStar y Supreme Warrior), con RMS prácticamente igual salvo Keio y Popful por el mismo desfase; `.brm` 5/5 idénticos y los 2 estados `.bin` distintos solo en 5-6 bytes de contadores stopwatch/timer. El resto de logs solo difiere en tiempos y en el PC de la sub-CPU en los instantes de captura de esas rutas.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 2.2 cargan en la 2.3 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G stub, CDD directo, subcode,
parpadeo LED y reset de puerta sin modelar), `.rar` sin
ruta limpia, rendimiento 32X no firme, sin promesa de
100 %, sin medida de fps del equipo de Efren y
pendiente su veredicto Windows/iPhone.

## Novedades de la 2.2

Paquete grande con los tres frentes probados sobre la
2.1: Mega-CD HLE (el estado de la unidad CD se mueve
con el tiempo, no solo en llamadas), ejes web
(formatos, swap y guardado) y resto (rendimiento
exacto MD/SMS/SVP/32X). Solo causa probada con
discriminante propio; sin código de otros emuladores,
sin parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 2.2 en Chromium móvil](md2win_2.2_web_movil.png)

### Mega-CD HLE: estado CDD en tiempo real

Manual BIOS v2.00: el proceso CD-BIOS se gestiona en
la interrupción de nivel 4 (13,3 ms) y CDBSTAT
devuelve la tabla de 32 B `_cdstat` en el área común
(`$5E80`) con bios_status, LED, cdd_status (tiempo
absoluto/relativo, flag en tiempo real), volumen del
fader y cabecera; ROMREADN/ROMREADE ejecutan CDCSTOP
automáticamente al leer el número de sectores
designado. En la 2.1 el estado de la unidad solo se
movía en llamadas y eventos sueltos, no con el
tiempo: `_cdstat` solo se reescribía en llamadas
CDBIOS, así que leer la tabla directa (puntero de
CDBSTAT guardado) durante la reproducción, un fade
FDRCHG o una lectura de datos daba posición y volumen
congelados en el último evento; durante
ROMREAD/ROMREADN el cabezal no avanzaba y el tiempo
de cdd_status y el Q sintetizado de SCDPQ reportaban
el sector inicial durante toda la lectura; al
completar ROMREADN/ROMREADE la unidad quedaba en
estado 1 (leyendo/sonando) en vez de la pausa del
CDCSTOP automático (bios_status 5), con los sectores
aún en el buffer CDC; y con la lectura de datos en
marcha podía sonar CD-DA si la posición caía en una
pista de audio, con un solo cabezal. Ahora
`update_cdstat()` corre en cada INT4 (75/s), tras el
paso del fader, con el mismo contenido que devolvería
CDBSTAT en ese instante; el cabezal (`drive_lba`)
avanza a cada sector traído al buffer CDC (por
delante del consumo del host hasta los 5 frames del
buffer, como el cabezal real); la lectura finita
completada deja la unidad en pausa (estado 4) si
estaba en estado 1, con los sectores del buffer
legibles igual; y no suena CD-DA mientras el CDC lee
datos, salvo ROMPAUSEON (lectura pausada y música
sonando, ruta de Earthworm Jim con bios_status 0,
intacta). El modelo bios_status byte0 probado por
juegos (5 pausa/parada, 1 sonando/leyendo, 0 tras
ROMPAUSEON) no se toca, y no hay cambio de tamaño ni
formato de estado. Discriminante sintético sin
ROMs/discs: base 13/22, parche 22/22, con controles
idénticos (CDBSTAT a0=`$5E80` y pausa inicial,
sectores en buffer, lectura continua en estado 1,
CD-DA con ROMPAUSEON, LEDSET en `_cdstat`, tamaño de
estado). Regresión corta del frente con juegos
(Sonic CD, Fahrenheit, Surgical Strike Mega-CD 32X,
Lunar guardar): 58/58 ficheros PNG/WAV/BRM idénticos.
Límites honestos: la posición exacta del cabezal
dentro del buffer CDC (sector en curso frente a
último traído) no está cerrada al frame en el manual
y se reporta el último sector traído; CDCSETMODE
sigue stub sin causa probada, CDD directo,
subcode R-W/CD+G, parpadeo LED y reset de puerta sin
modelar, y el HLE sigue parcial: no se promete el
100 % de ningún fullset.

### Web: ZIP64, swap con causa, guardado y biblioteca

Cuatro defectos solo de la web (template), sin cambio
de núcleo/WASM, formato de estado ni `.sav` válido.
Un `.zip` en formato ZIP64 (herramientas que lo
fuerzan incluso en ROMs pequeñas; también discos
grandes) saturaba el EOCD a `0xffff/0xffffffff` y la
web moría con «Offset is outside the bounds of the
DataView», sin causa, mientras el escritorio lo lee;
ahora se leen el localizador y registro ZIP64 y el
extra `0x0001` por entrada (tamaños/offset de 64
bits), el multivolumen se rechaza claro y un
directorio central truncado da error claro en vez de
RangeError; de paso, la firma EOCD dentro del
comentario del zip ya no engaña (solo vale la cuyo
comentario llega justo al final). Al cambiar de disco
con un disco dentro de un `.zip/.7z` corrupto o
cifrado, el error de expansión se tragaba y salía el
genérico «Elige el disco nuevo», perdiendo el CRC o
la contraseña reales; ahora, si no hay cue/iso/chd
aprovechable se relanza la causa del archivo, y si
entre el resto sí hay disco, el archivo extra malo se
sigue ignorando y el disco carga como hasta ahora.
Con la lectura del `.sav` (o del cartucho RAM) aún en
vuelo tras arrancar (más de 800 ms, guarda de la
2.1), importar un `.brm` —o cargar un estado, misma
vía— dejaba la backup nueva en el núcleo pero el
volcado seguía bloqueado: cerrar la página antes de
que llegara la lectura lenta perdía la importación
pese al aviso «importada»; ahora el bloqueo solo
manda si la backup no se reemplazó desde la carga, y
si el usuario la reemplazó a propósito lo del núcleo
se vuelca ya (interna y cartucho). Y en la biblioteca,
`USA/Juego.md` + `Europe/Juego.md` en la misma
selección (zip/carpeta) perdía el segundo juego en
silencio («1 ROM guardada», sin error); ahora los
nombres repetidos de la misma selección se guardan
como «Juego (2).md», «Juego (3).md»… y quedan todos,
y reimportar el mismo zip en otra selección sigue
actualizando las mismas entradas en el mismo orden.
Límites: las lecturas lentas del discriminante son
simuladas (retraso inyectado), no un IndexedDB real
lento, y si IndexedDB no responde nunca sigue
valiendo el límite de la 2.1 para el volcado
automático; solo se renombran ROMs de la misma
selección (dos discos con el mismo nombre de cue/bin
dentro de un archivo no se desambiguan, y la carátula
del duplicado queda en captura automática); ZIP64
multivolumen rechazado claro y nombres CP437 sin flag
UTF-8 como hasta ahora. Siguen sin cambio la carátula
en archivo con disco no guardada, las carátulas de 7z
sin caso ejecutado, el estado cargado en pausa sin
redibujo hasta despausar y `.rar` sin ruta limpia.

### Rendimiento exacto (MD, SMS/GG, SVP y 32X)

Sin cambio visual, sonoro ni de formato de estados.
El núcleo se compila sin LTO (escritorio y web), así
que cada llamada entre unidades por instrucción o
acceso costaba de verdad: el bucle por instrucción
del 68K pasa a donde `sys_pre`/`sys_post` se
inlinean (envoltorios exportados intactos para el
recompilado) y sin Mega-CD el intercept solo anotaba
`main_pc` y devolvía 0, ahora un wrapper inline anota
el mismo valor en un espejo de debug sincronizado al
guardar/cargar estado; `resolve`/`mrd`/`mwr` y
`cart_dev_r8/w8` siempre inline con los mismos
cuerpos; SVP (`ext_reg_r/w`, `blind`, `ext_w`) y 32X
(`sh2_read/write`, `frt_tick`, `wdt_tick`) siempre
inline; hoists por canal/muestra en YM2612 y VDP con
`__restrict__` en salidas que no solapan con sus
fuentes; y SMS/GG con `run_line` y `audio_advance`
siempre inline y el reloj de audio leído una vez por
llamada. Medido en máquina compartida, reps
entrelazadas con orden rotado, hash/RMS/estado
idénticos base/parche en todas: Sonic SMS −4,7 % de
CPU por fotograma (mediana; −2,4 % en el mínimo),
Sonic 2 −7,0 % (−7,1 % mínimo), Streets of Rage 2
−8,7 % (−8,3 % mínimo) y Virtua Racing SVP −13,0 %
(−12,3 % mínimo), sin solape de rangos salvo la cola
de SoR2 y de SMS. **32X sin cifra firme**: Chaotix
−1,4 %, Tempo −0,6 %, Darxide −1,2 % y Virtua
Fighter −2,5 % en mediana, dentro del ruido/layout
conocido (~1-2 %), así que solo se declara que no
empeora y apunta a −1/−2,5 %. El binario crece por el
inline forzado. Las cifras solo valen dentro de cada
A/B en la máquina compartida; no se traducen a fps
en el equipo de Efren sin su medida en
Windows/iPhone. Sin hallazgo de precisión nuevo esta
ronda: nada parcheado a ciegas sin discriminante.

### Regresiones de la 2.2 en harness

Autoprueba OK. MD12 12/12 idéntico a la 2.1 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 2.1 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado
(con `megacd.c` fusionado de los frentes Mega-CD y
resto, sin solape): Mega-CD 22/22 (base 13/22), resto
identidad línea a línea y ejes con los cuatro casos
corregidos y controles idénticos, 0 errores sobre la
web final. Web recompilada en Chromium móvil
390×844: título 2.2, Coffee Crisis nb=71680,
0 errores, captura inspeccionada. Batería Mega-CD de 28 de cierre sobre la 2.2: 28/28 exit 0 (PNG 398/410, WAV 22/28, `.brm` 5/5 y `.bin` 1/2 idénticos a la 2.1). Las diferencias son solo donde el estado CD en tiempo real cambia la ruta, con causa probada: Night Trap 1 difiere en 12 PNG desde el fotograma 2400 (misma escena y mapa inspeccionados, reloj y contador de capturas distintos porque el juego lee el tiempo de la unidad) y en su WAV (RMS 550,2 → 556,1); Batman Returns, Ecco, Earthworm Jim, Shining Force CD (continuar) y Night Trap 2 difieren solo en el WAV, con RMS prácticamente igual (1912,9 → 1913,0; 609,7 → 609,3; 1480,5 → 1480,5; 1669,0 → 1668,8; 519,9 → 519,9), porque el cabezal ahora avanza durante la lectura de datos y no suena CD-DA mientras lee; el estado guardado de Road Avenger difiere en 5 bytes (tabla `_cdstat`/posición del cabezal); y los logs de SoulStar y Supreme Warrior difieren solo en el LBA del cabezal reportado, con PNG/WAV idénticos. El resto de logs es idéntico salvo ruta del núcleo y tiempos.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 2.1 cargan en la 2.2 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G stub, CDD directo, subcode,
parpadeo LED y reset de puerta sin modelar),
`.rar` sin ruta limpia, rendimiento 32X no firme,
sin promesa de 100 %, sin medida de fps del equipo
de Efren y pendiente su veredicto Windows/iPhone.

## Novedades de la 2.1

Paquete grande con los tres frentes probados sobre la
2.0: Mega-CD HLE (RES0 modela la ventana de reset de
periféricos de 100 ms), ejes web (guardado, formatos,
trucos y opciones) y resto (rendimiento exacto
MD/SMS/SVP). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Web recompila el mismo
núcleo a WebAssembly. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 2.1 en Chromium móvil](md2win_2.1_web_movil.png)

### Mega-CD HLE: RES0 y la ventana de reset de 100 ms

Manual Mega-CD, registro `$FF8000`: bit0 RES0 es el
reset de periféricos; escribir `0` resetea, escribir
`1` no hace nada, y al leer vale `0` durante el reset
hasta que el hardware lo pone a `1` tras 100 ms,
cuando la operación es posible. La 2.0 lo leía siempre
a `1` y escribir `0` no tenía efecto observable (solo
se guardaban los LED): un programa del sub que resetea
periféricos y sondea el bit para esperar el fin del
reset pasaba al instante, sin la ventana de 100 ms.
Ahora escribir RES0=0 (palabra a `$FF8000` o byte bajo
a `$FF8001`) arranca o rearranca una ventana de 100 ms
(3072 ticks del reloj de 30,72 kHz del
stopwatch/timer) durante la que el bit lee `0`, y al
cumplirla lee `1`; escribir `1` no la cancela, y
escribir solo el byte alto (LED) no dispara nada. Al
arrancar el HLE lee `1` (operable), como antes, sin
espera nueva en el arranque. La cuenta vive en bits
libres de un campo existente: sin cambio de tamaño ni
formato de estado, y guardar/cargar en plena ventana
la conserva. Discriminante sintético sin ROMs: base
10/17, parche 17/17, con controles idénticos (RES0
inicial, LED, byte alto, tamaño de estado). Regresión
corta del frente con juegos: 58/58 ficheros
PNG/WAV/BRM idénticos. Límite honesto: el alcance del
reset sobre los periféricos (CDC/CDD/PCM/fader) no
está cerrado en el manual y no se inventa; solo se
modela la lectura documentada. CDCSETMODE sigue stub
sin causa probada, CDD directo, subcode/INT6 y
parpadeo LED sin modelar, y el HLE sigue parcial: no
se promete el 100 % de ningún fullset.

### Web: guardado, formatos, trucos y opciones

Seis defectos solo de la web. Guardar estado con la
escritura lenta y borrar el juego entretanto no servía
de nada: el guardado llegaba después del borrado y el
estado resucitaba pese al aviso; ahora se revalida el
sello de biblioteca y, si el juego ya no está, se
cancela y se limpia lo escrito. Al cargar, la lectura
del `.sav` (y del cartucho RAM Mega-CD) tenía un
timeout de 800 ms tratado como «sin partida»: con
IndexedDB más lenta el juego arrancaba en blanco y el
primer volcado pisaba la partida guardada con ese
blanco; ahora el juego sigue arrancando sin esperar,
pero el volcado de esa clave queda bloqueado hasta que
la lectura llega, y al llegar se inyecta si es la misma
carga y nadie cargó estado ni importó backup
entretanto. `parseCueDisc` aceptaba en silencio un
`.cue` imposible: pista que empieza más allá del final
de su `.bin` (pista fantasma), INDEX repetido, dos
tamaños de sector en el mismo `.bin` (lectura
desalineada) y pistas desordenadas; ahora se rechazan
con la causa clara, sin ampliar a tipos nuevos. Un
código PAR de 16 bits en dirección impar
(`FF0001:1234`) escribía los bytes vecinos y
`3FFFFF:1234` parcheaba fuera del cartucho; ahora
sigue la misma regla que Game Genie (el byte impar
`FF0001:12` sigue válido). Al cargar una partida de
otro disco insertando el disco correcto (swap
pendiente), el cartucho RAM quedaba insertado en el
núcleo pero la casilla y el ajuste guardado decían
retirado, y la próxima carga lo retiraba; ahora ambas
rutas sincronizan la casilla. Y cambiar región (o
mapper/FM en SMS) con el juego en pausa lo recargaba y
lo arrancaba; ahora la recarga por opción conserva la
pausa, mientras abrir un juego nuevo desde
biblioteca/fichero sigue arrancando como hasta ahora.
Límites: las lecturas/escrituras lentas del
discriminante son simuladas (retraso inyectado); si
IndexedDB no responde nunca, el volcado de esa clave
queda bloqueado y el progreso nuevo no se persiste
hasta recargar, y si el juego escribe SRAM en los
primeros segundos antes de que llegue la lectura
tardía, la inyección manda sobre ese progreso inicial
salvo carga de estado o importación de backup
entretanto. Siguen sin cambio la carátula en archivo
con disco no guardada, las carátulas de 7z sin caso
ejecutado y `.rar` sin ruta limpia.

### Rendimiento exacto (MD, SMS/GG y SVP)

Sin cambio visual, sonoro ni de formato de estados:
el bus 68K compara el umbral del robo DRAM en ciclos
de la instrucción en curso en vez de sumar 64 bits por
acceso y lee/escribe la palabra big-endian de una sola
carga en las rutas rápidas RAM/ROM (también en el
`vr16` del VDP y en SVP); SMS/GG modo 4 pinta el fondo
directo en el framebuffer con LUT compacta y el sprite
que gana sobrescribe, sin la pasada final de 256 px ni
la tabla dispersa de 4 KB, con camino rápido de memoria
para el caso común del mapper Sega; y 32X ejecuta la
instrucción plain sin división de 64 bits por
instrucción y compone los modos 1/3 con una sola carga
por píxel. Medido en máquina compartida, reps
entrelazadas con orden rotado, hash/RMS/estado
idénticos base/parche en todas: Streets of Rage 2
−4,1 % de CPU por fotograma (mediana; −3,0 % en el
mínimo, sin solape de rangos), Virtua Racing SVP
−3,6 % (−3,4 % mínimo, sin solape) y Sonic SMS
−2,5 % (−2,0 % mínimo). **Sonic 2 y 32X sin ganancia
declarada**: Sonic 2 empeora ~+1 % con rangos
solapados, y 32X es mixto (Chaotix y Virtua Fighter
mejoran en mediana con solape, Tempo neutro y Darxide
+1,7 % en la ruta corta medida, pendiente de repetir
en ruta de gameplay antes de declarar nada). Las
cifras solo valen dentro de cada A/B en la máquina
compartida; no se traducen a fps en el equipo de Efren
sin su medida en Windows/iPhone. Sin hallazgo de
precisión nuevo esta ronda: nada parcheado a ciegas
sin discriminante (la tabla `color555` se descartó por
A/B: exacta pero más lenta).

### Regresiones de la 2.1 en harness

Autoprueba OK. MD12 12/12 idéntico a la 2.0 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 2.0 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD 17/17 (base 10/17), resto identidad línea a
línea y ejes con los seis casos corregidos y controles
idénticos, 0 errores sobre la web final. Web
recompilada en Chromium móvil 390×844: título 2.1,
Coffee Crisis nb=71680, 0 errores, captura
inspeccionada. Batería Mega-CD de 28 de cierre sobre la 2.1: 28/28 exit 0 (PNG 410/410, WAV 28/28, `.brm` 5/5 y `.bin` 2/2 idénticos a la 2.0; logs idénticos salvo ruta del núcleo y tiempos: ninguna ruta de la batería escribe RES0=0 sondeando el bit, así que no hay diferencia esperada que declarar).

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 2.0 cargan en la 2.1 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE stub, CDD directo y subcode sin modelar,
alcance del reset RES0 sobre periféricos sin modelar),
`.rar` sin ruta limpia, sin promesa de 100 %, sin
medida de fps del equipo de Efren y pendiente su
veredicto Windows/iPhone.

## Novedades de la 2.0

Hito 2.0 (no 2.00 ni 1.100) y paquete grande con los tres
frentes probados sobre la 1.99: Mega-CD HLE (SBRQ/SRES
detiene y rearranca el sub-CPU), ejes web (biblioteca,
guardado, input y validación `.cue`) y resto (rendimiento
exacto SMS/GG y 32X). Solo causa probada con discriminante
propio; sin código de otros emuladores, sin parches por
juego y diseño retro intacto. Web recompila el mismo
núcleo a WebAssembly. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 2.0 en Chromium móvil](md2win_2.0_web_movil.png)

### El hito 2.0: de un sistema sin web a seis sistemas

Las primeras 1.x eran solo Mega Drive y sin versión web.
La 2.0 acumula seis sistemas en el mismo programa:
Mega Drive (con SVP), Master System, Game Gear, 32X,
Mega-CD con BIOS HLE propia y Mega-CD 32X combinado, en
escritorio (`.pyw`) y en web autocontenida, publicada
gratis en GitHub Pages para abrirla desde el móvil sin
instalar nada. Por el camino: barridos de los fullsets
que aportó Efren (SMS, Game Gear, Mega Drive y 32X;
ok-render no es «jugable entero»), la batería Mega-CD de
28 casos de cierre que se repite en cada entrega y el
verificador de entrega que bloquea cualquier versión con
un solo fallo. Sin prometer el 100 % de ningún fullset:
el HLE de Mega-CD sigue parcial para juegos no probados
y eso se declara en cada versión, también en esta.

### Mega-CD HLE: SBRQ/SRES detiene y rearranca el sub-CPU

Manual Mega-CD y procedimiento oficial de carga del sub:
escribir `$00` en `$A12001` resetea el sub-CPU, `$03` pide
el bus para copiar el programa a PRG-RAM, `$00` otra vez y
`$01` lo deja correr; soltar solo el bus sin resetear no
basta en hardware real. Es decir, bit0 SRES (0 = en reset,
1 = marcha) y bit1 SBRQ (1 = bus cedido, sub detenido).
La 1.99 solo almacenaba el registro y lo leía de vuelta
(el sondeo pasaba), pero el sub ejecutaba igual con
SRES=0 o SBRQ=1 y soltar SRES no lo rearrancaba: un
cargador que detiene el sub para copiar a PRG-RAM o lo
resetea para relanzar el SP corría sobre un sub que nunca
se paró. Ahora solo `(reset_reg & 3) == 1` ejecuta el sub
(sin acumular crédito detenido: nada de ráfaga al soltar;
CDC, timer/stopwatch, ASIC e INT4/fader siguen con el
tiempo), la transición SRES 0→1 rearranca como el
arranque HLE (SSP/PC de los vectores de PRG-RAM
sintetizados `$5E80`/`$5E00`, registros a cero, SR
`$2000`, IRQ de la puerta enmascaradas y pendientes
limpias) y soltar SBRQ sin tocar SRES reanuda sin reset,
con PC y registros intactos. Escribir SRES=1 estando ya
a 1 e IFL2 por palabra `$0101` no resetean, y la RAM y
los registros de la puerta quedan intactos: es reset de
CPU, no la secuencia de reset de la puerta entera, que
sigue sin modelar como tal. Discriminante sintético sin
ROMs: base 10/21, parche 21/21, con controles idénticos
(marcha normal, IFL2, SRES 1→1, stopwatch detenido y
tamaño de estado). Regresión corta del frente con
juegos: 58/58 ficheros PNG/WAV/BRM idénticos. Sin cambio
de tamaño ni formato de estado. Límites: CDCSETMODE
sigue stub sin causa probada, CDD directo, subcode/INT6,
RES0 y parpadeo LED sin modelar, y el HLE sigue parcial:
no se promete el 100 % de ningún fullset.

### Web: biblioteca, guardado, input y `.cue`

Cinco defectos solo de la web. Un clic de biblioteca
lento (IndexedDB tardando) cargaba y resucitaba en la
biblioteca, con su `.sav`, un juego borrado entretanto;
ahora el clic captura el sello de escritura y solo carga
si no avanzó, y el importador en segundo plano también
avanza el sello al escribir. Una sidecar de carátula
lenta resucitaba la carátula borrada o pisaba una más
nueva; ahora un sello por carátula descarta la selección
vieja. El cartucho RAM Mega-CD compartido (128 KiB) se
reescribía entero en IndexedDB en cada volcado de 5 s
aunque no cambiara ni un byte; ahora solo escribe si
cambió, solo cachea si la escritura salió bien (si falla
reintenta) y al cargar un disco la caché es lo inyectado.
Las teclas de símbolo/dígito del pad (`,` = C del J2,
`5`–`8` = cruceta J3) se casaban por `e.key`, que cambia
con Shift o la distribución: pulsar, pulsar Shift y
soltar dejaba el botón pegado hasta perder el foco;
ahora esas cinco teclas van por posición física
(`e.code`), así que en distribuciones donde esa posición
lleva otro símbolo manda la posición, no el símbolo
impreso. Y `parseCueDisc` aceptaba en silencio tamaños
de sector imposibles (`MODE1/999`), tiempos MSF
imposibles (`00:02:75`, `PREGAP 00:60:00`), pistas fuera
de 1–99 o repetidas e `INDEX 00` posterior a `INDEX 01`;
ahora se rechazan con la causa clara (sin ampliar a tipos
nuevos: CDI/2336 sigue rechazado como hasta ahora).
Límites: las lecturas lentas del discriminante son
simuladas (retraso inyectado), borrar o reemplazar
durante la lectura cancela el clic y hay que volver a
tocar el juego ya actualizado, en una selección con dos
ficheros del mismo nombre la biblioteca se queda con el
primero importado, la carátula en archivo con disco sigue
sin guardarse, las de 7z sin caso ejecutado y `.rar` sin
ruta limpia.

### Rendimiento exacto (SMS/GG y 32X)

Sin cambio visual, sonoro ni de formato de estados:
SMS/GG modo 4 fusiona la tabla de selección con la LUT
de paleta (RGB final directo, backdrop incluido), pinta
directo en el framebuffer sin línea temporal ni memcpy
de 1 KB por línea y lee los sprites desplazando el byte
bajo; 32X salta el bloque de evento FRT cuando el tramo
no alcanza match ni wrap y cachea los niveles PWM por
clave completa en vez de dos divisiones por muestra; y
el VDP de Mega Drive solo rellena los márgenes de
overscan. Medido en máquina compartida saturada, reps
entrelazadas con orden rotado, hash/RMS/estado
idénticos base/parche en todas: Sonic SMS −5,8 % de CPU
por fotograma (mediana; −7,3 % en la corrida previa de
7 reps, sin solape de rangos), Virtua Fighter 32X
−1,7 % y Tempo 32X −2,1 %. **Darxide no se declara**:
−0,5 % de mediana con rangos solapados, dentro del
ruido; Knuckles Chaotix −0,7 % y Mega Drive/SVP neutros
sin cambio medido. Las cifras solo valen dentro de cada
A/B en la máquina compartida; no se traducen a fps en el
equipo de Efren sin su medida en Windows/iPhone. Sin
hallazgo de precisión nuevo esta ronda: nada parcheado a
ciegas sin discriminante (las tablas YM2612 y la sombra
SVP se descartaron por A/B: exactas pero más lentas).

### Regresiones de la 2.0 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.99 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.99 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD 21/21 (base 10/21), resto identidad línea a
línea y ejes con los cinco casos corregidos y controles
idénticos, 0 errores sobre la web final. Web recompilada
en Chromium móvil 390×844: título 2.0, Coffee Crisis
nb=71680, 0 errores, captura inspeccionada. Batería
Mega-CD de 28 de cierre sobre la 2.0: 28/28 exit 0 (PNG 410/410, `.brm` 5/5 y `.bin` 2/2 idénticos a la 1.99; WAV 27/28: único cambio `lunar_japan.wav`, 544 de 5298800 muestras en los segundos 4/10/18 con RMS 2388,2 y pico 15036 idénticos, efecto esperado SBRQ/SRES probado con núcleo instrumentado: Final Fight CD Japan y Lunar Eternal Blue Japan escriben `$03`→`$01` en `$A12001` al arrancar y el sub ahora se detiene durante el bus request como en hardware, desfase de `subpc` en sus logs con comm/lba/memmode y PNG idénticos; resto de logs solo ruta/tiempos).

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.99 cargan en la 2.0 (salvo el
aviso conocido de estados Mega-CD guardados por la 1.85).
Límites sin cambio: Mega-CD HLE parcial (CDCSETMODE stub,
CDD directo y subcode sin modelar), `.rar` sin ruta
limpia, sin promesa de 100 %, sin medida de fps del
equipo de Efren y pendiente su veredicto Windows/iPhone.


## Novedades de la 1.99

Paquete grande con los tres frentes probados sobre la 1.98:
Mega-CD HLE (DMA CDC al banco Wave RAM del PCM y LEDSET
con LED verde/rojo), ejes web (pausa, guardado y biblioteca)
y resto (rendimiento exacto SMS/GG, MD, SVP y 32X). Solo
causa probada con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro intacto.
Web recompila el mismo núcleo a WebAssembly. Entrega local:
pendiente de aprobación fresca para subir a GitHub/Pages.

![Web 1.99 en Chromium móvil](md2win_1.99_web_movil.png)

### Mega-CD HLE: banco Wave RAM en DMA PCM y LED de LEDSET

Manual hardware Mega-CD: el destino CDC DD=4 es DMA al
RF5C164 (PCM) y la dirección DMA `$FF800A` para PCM solo
lleva A12–A3, así que el sector cae en el banco Wave RAM
de 4 KiB seleccionado (WB3–WB0), igual que la ventana CPU
`$FF2001+`. La 1.98 escribía lineal en `pcmram[a & $FFFF]`:
con banco distinto de 0 y dirección conforme a manual
(`$1000`/`$0000`) el sector caía en el banco equivocado y
solo acertaba si el driver ponía la dirección lineal
`banco<<12`, fuera de contrato. Ahora el destino es
`banco*4 KiB + (a & $0FFF)`; el banco no auto-incrementa
al cruzar 4 KiB (sin prueba de que lo haga: el driver
selecciona el siguiente entre sectores). Un driver fuera
de contrato cambiaría de destino, que es lo que haría el
hardware real. Y LEDSET (modos 0–7 del manual BIOS: READY,
DISCIN, ACCESS, STANDBY, ERROR…) solo guardaba el modo:
los bits GR (verde/rojo) de CDBSTAT y `$FF8000` quedaban
como estuvieran, sin reflejar el LEDSET. Ahora cada modo
fija su tabla GR; el periodo/fase de parpadeo no está
documentado con prueba suficiente, así que el LED en
blink se deja en fase encendida, sin inventar cadencia.
Discriminante sintético: base 11/34, parche 34/34, con
controles idénticos (DMA PRG/Word 2M, ventana PCM, LED
directo, timer, máscara IRQ y guardar/cargar estado). Sin
cambio de tamaño ni formato de estado. Límites:
CDCSETMODE sigue stub sin causa probada, CDD directo,
subcode/INT6 y RES0 sin modelar, y el HLE sigue parcial:
no se promete el 100 % de ningún fullset.

### Web: pausa, guardado y biblioteca

Seis defectos solo de la web. En pausa el bucle seguía
despertando con `requestAnimationFrame` 60/120 veces por
segundo sin emular nada (gasto de batería); ahora la pausa
para el bucle del todo y al continuar resetea el reloj
para no soltar una ráfaga. La identidad de disco lenta
(p. ej. guardar estado en un Mega-CD pausado con lectura
CHD que bloquea) restauraba la pausa sin revalidar y
dejaba congelado el juego nuevo cargado entretanto, con
el botón diciendo «⏸ Pausa»; ahora quien pausa por dentro
solo restaura si nadie tocó la pausa ni cambió el juego.
Borrar el juego en marcha resucitaba su `.sav` y su
carátula por el volcado/captura automáticos, pese al aviso
de borrado con partida incluida; ahora no se recrea nada
de un juego borrado en marcha (reabrirlo vuelve a guardar,
y guardar estado explícito sigue siendo acción del
usuario), y el volcado captura la identidad del cartucho
RAM antes de cualquier espera. Si el navegador cerraba la
conexión IndexedDB, todo fallaba en silencio hasta
recargar; ahora se olvida la conexión muerta y se reintenta
una vez reabriendo. El sistema cacheado lento de la
biblioteca pisaba el de un reemplazo con el mismo nombre
(pintaba «MEGA DRIVE» sonando Master System); ahora no se
cachea el viejo. Y la captura automática de carátula
pisaba la carátula sidecar guardada entretanto; ahora un
sello por carátula descarta la captura en vuelo. Límites:
las lecturas lentas y el cierre de IndexedDB del
discriminante son simulados (retraso/cierre inyectados),
tocar Pausa durante una pausa interna reanuda y la
intención «pausar» exige un segundo toque, la carátula en
archivo con disco sigue sin guardarse, las de 7z sin caso
ejecutado y `.rar` sin ruta limpia.

### Rendimiento exacto (SMS/GG, MD, SVP y 32X)

Sin cambio visual, sonoro ni de formato de estados:
SMS/GG modo 4 expande los 4 planos a índices por tabla
(la ganancia grande), Z80 con tablas de flags/ciclos
verificadas 256/256, PSG con amplitudes por canal una vez
por muestra, bus/audio de Mega Drive con lecturas de
ajustes una vez por llamada, SVP con flags sin ramas,
sondeo 32X comprobando primero las banderas baratas y
VDP limpiando la fila de segmentos con `memset`. Medido
en máquina compartida saturada, reps entrelazadas con
orden rotado, hash/RMS/estado idénticos base/parche en
todas: Sonic SMS −21,8 % de CPU por fotograma (mediana),
Sonic 2 MD −2,6 %, Virtua Racing SVP −2,3 %, Virtua
Fighter 32X −4,3 %, Tempo −2,4 %, Knuckles Chaotix
−5,3 % y Darxide (PAL) −3,2 %, con rangos sin solape en
Sonic SMS, Chaotix y Darxide. **Streets of Rage 2 no
mejora** (+0,9 % mediana, rangos solapados): se declara
sin ganancia en ese título, no se oculta. Las cifras solo
valen dentro de cada A/B en la máquina compartida; no se
traducen a fps en el equipo de Efren sin su medida en
Windows/iPhone. Sin hallazgo de precisión nuevo esta
ronda: nada parcheado a ciegas sin discriminante.

### Regresiones de la 1.99 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.98 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.98 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD 34/34 (base 11/34), resto identidad línea a
línea y ejes con los seis casos corregidos y controles
idénticos, 0 errores sobre la web final. Web recompilada
en Chromium móvil 390×844: título 1.99, Coffee Crisis
nb=71680, 0 errores, captura inspeccionada. Batería
Mega-CD de 28 de cierre sobre la 1.99: 28/28 exit 0; frente a la 1.98, PNG 410/410, `.brm` 5/5 y
estados 2/2 idénticos y WAV 27/28 idénticos. El único cambio
es `popful.wav` en los segundos 25–32 (RMS total 823,6 →
844,5, mismo pico y duración, juego y capturas idénticos):
es el efecto esperado del banco Wave RAM en el DMA PCM,
declarado sin veredicto de oído todavía. Logs idénticos
salvo ruta/tiempos y esa línea WAV de Popful..

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.98 cargan en la 1.99 (salvo el
aviso conocido de estados Mega-CD guardados por la 1.85).
Límites sin cambio: Mega-CD HLE parcial (CDCSETMODE stub,
CDD directo y subcode sin modelar), `.rar` sin ruta
limpia, sin promesa de 100 %, sin medida de fps del
equipo de Efren y pendiente su veredicto Windows/iPhone.

## Novedades de la 1.98

Paquete grande con los tres frentes probados sobre la 1.97:
Mega-CD HLE (escribir DD resetea DMA/EDT), ejes web
(biblioteca, guardado y filtro por juego) y resto (corrección
CSM del YM2612 al restaurar estado + rendimiento exacto).
Solo causa probada con discriminante propio; sin código de
otros emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a WebAssembly.
Entrega local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 1.98 en Chromium móvil](md2win_1.98_web_movil.png)

### Mega-CD HLE: escribir DD en $FF8004 resetea DMA y EDT

Manual hardware Mega-CD de Sega ver. 1.0: al escribir los
bits DD2-DD0 de `$FF8004` (destino de la transferencia CDC)
el circuito DMA se resetea, incluida su dirección, y EDT
(bit15, transferencia terminada) se resetea al fijar el
destino. La 1.97 solo guardaba DD/CA: la dirección fijada
en `$FF800A` sobrevivía a la escritura de DD, así que un
cargador que fija dirección y luego destino (o reescribe DD
por sector esperando el reset) recibía el DMA de CDCREAD en
la dirección vieja en vez de en 0, y EDT quedaba puesto tras
cambiar de destino. Ahora escribir DD (palabra o byte alto)
pone la dirección DMA y EDT a 0; escribir solo el byte bajo
(CA) no resetea. De paso los campos leen solo lo documentado:
DD `& 7`, CA `& $0F`, RS1 `$FF8006` con byte alto a 0 en el
sub (antes `$FF00`) y máscara IRQ `$FF8032` solo IEN6-1
(`& $7E`), igual en Mega-CD y Mega-CD 32X. Los juegos que
fijan DD antes que la dirección (orden de hardware, la
batería) no notan nada. Sin campos nuevos ni cambio de
formato: los estados anteriores cargan igual. Límites:
CDCSETMODE y R-W/CD+G siguen stub sin causa probada, UBR,
CDD directo, subcode y el valor LC8951 tras RS1 sin modelar,
y el HLE sigue parcial: no se promete el 100 % de ningún
fullset.

### Web: biblioteca, slots y filtro por juego

Cinco defectos solo de la web, todos de acciones lentas que
ganaban a la última acción del usuario. El botón ▶ de la
biblioteca no revalidaba tras la lectura lenta: pulsar romA
y después romB acababa sonando romA; ahora captura la
generación y solo carga si sigue vigente. El refresco de la
biblioteca al buscar no tenía guarda: teclear «romA» con
lectura lenta y luego «romB» dejaba la lista pintando romA;
ahora solo pinta el refresco más reciente. La info de slots
de guardado leía el juego en cada slot sin revalidar y podía
mostrar el disco del juego anterior mezclado con los slots
del nuevo; ahora solo pinta la petición más reciente del
juego en marcha. El filtro por juego se heredaba al siguiente
juego si este no tenía filtro propio, de sistema ni global
(romB con el CRT de romA y el alcance pegado en «este
juego», así que el siguiente ajuste se guardaba como filtro
de romB sin haberlo elegido); ahora sin filtro propio manda
siempre el global (o ninguno) y el alcance vuelve a «todo»
solo si lo había puesto el juego anterior, respetando una
elección manual del selector. Y el importador en segundo
plano de una selección múltiple pisaba una ROM nueva con el
mismo nombre elegida después y resucitaba una borrada
mientras importaba; ahora un sello por nombre impide
reescribir lo cargado o borrado después, sin cancelar el
resto de la importación. Límites: las lecturas lentas del
discriminante son simuladas (retraso inyectado), no un
IndexedDB/Drive real lento; la carátula en archivo con disco
sigue sin guardarse, las de 7z sin caso ejecutado y `.rar`
sin ruta limpia.

### Precisión y rendimiento exacto (MD/SVP, SMS/GG, 32X)

Corrección CSM del YM2612: la tecla de cada operador es una
máscara de dos fuentes (bit0 tecla normal, bit1 CSM del
canal 3 por timer A), pero el saneado al restaurar estado la
colapsaba a 0/1. Tras cargar un estado guardado con CSM
activo, el key-off CSM dejaba la tecla puesta sin fuente y
el operador nunca entraba en release: sonaba para siempre en
sustain. Ahora se conserva el rango legítimo 0..3
(`key &= 3`), así que guardar/cargar (o runahead/rebobinado)
a mitad de nota CSM suelta igual que no guardar. Sin CSM no
cambia nada. Rendimiento exacto, sin cambio visual, sonoro
ni de formato de estados: VDP con caché de fila de plano y
ganador por rango sin shadow/highlight, SMS/GG modo 4 con
fondo en un byte e índices por celda, YM2612 con kc/fne/
incremento por canal una vez por muestra y salida DAC/ladder
por tabla, `sys_post`/`sys_pre` sin divisiones en la ruta
común, tabla de categorías EA del 68K, FRT del 32X por
shift/máscara y fetch SVP contra palabras precalculadas.
Medido en máquina compartida saturada, reps entrelazadas,
hash/RMS/estado idénticos en todas: Streets of Rage 2
−17,6 % y Sonic 2 −11,1 % de CPU por fotograma (mediana),
Sonic SMS −5,4 %, Virtua Racing SVP −2,8 %, Virtua Fighter
32X −2,4 %, Tempo −4,2 % y Knuckles Chaotix −3,0 %; Darxide
se solapó entre base y parche y **no se declara ganancia
Darxide** ni fps en el equipo de Efren desde la máquina
compartida.

### Regresiones de la 1.98 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.97 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.97 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD PASS=5 FAIL=0 (base 1/4, escribir DD resetea DMA/
EDT), resto CSM PASS con ambas rutas idénticas (base no
soltaba tras guardar/cargar) e identidad línea a línea, y
ejes con los seis casos corregidos y controles idénticos,
0 errores sobre la web final. Web recompilada en Chromium
móvil 390×844: título 1.98, Coffee Crisis nb=71680,
0 errores, captura inspeccionada. Batería Mega-CD de 28 de cierre sobre la 1.98:
28/28 exit 0; frente a la 1.97, PNG 410/410, WAV 28/28,
`.brm` 5/5 y estados 2/2 idénticos, logs solo ruta/tiempos
tras normalizar, sin diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm` válido;
estados de la 1.97 cargan en la 1.98 (salvo el aviso
conocido de estados Mega-CD guardados por la 1.85). Límites
sin cambio: Mega-CD HLE parcial (CDCSETMODE y R-W/CD+G stub,
código VDP `$0C` sin modelar), `.rar` sin ruta limpia, sin
promesa de 100 %, sin medida de fps del equipo de Efren
(Darxide sin declarar) y pendiente su veredicto
Windows/iPhone (Darxide/fps 32X, disco en zip/7z, web).

## Novedades de la 1.97

Dos frentes probados: Mega-CD HLE (campos y
alineaciones ASIC) y ejes web (acciones async,
carátulas, trucos, teclado), solo causa probada
con discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. El frente «resto» de esta ronda terminó
con error y sin informe, así que quedó excluido
de la 1.97: no entra nada suyo, ni rendimiento
nuevo. Web recompila el mismo núcleo a
WebAssembly. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 1.97 en Chromium móvil](md2win_1.97_web_movil.png)

### Mega-CD HLE: campos ASIC $FF8058-$FF8066 enmascarados

En los registros ASIC de rotación/escala solo
existen los bits de campo documentados (manual
Mega-CD de Sega ver. 0.10): `$FF8058` GRON y
SMS/STS/RPT, `$FF805A` base de mapa según
SMS/STS, `$FF805C` VCS, `$FF805E` base de imagen
alineada a 32 B, `$FF8060` LN/dot, `$FF8062`
HW y `$FF8066` base de traza alineada a 8 B; el
resto lee 0 y no forma parte de la dirección. La
1.96 devolvía la palabra escrita entera y usaba
también los bits fuera de campo en las tres
bases: una base de mapa desalineada leía el mapa
de otra zona, la de imagen escribía la conversión
corrida y la de traza la leía corrida. Ahora la
base de mapa se enmascara según SMS/STS al usarla
y al leerla (el modo puede cambiar después de
fijarla), imagen y traza se alinean como en
hardware y las lecturas devuelven solo sus
campos, igual en Mega-CD y Mega-CD 32X. Los
juegos que escriben bases alineadas no notan
nada. Sin campos nuevos ni cambio de formato:
los estados anteriores cargan igual. Límites:
Vdot `$FF8064` bit8 y la polaridad RPT siguen
sin cerrar y no se tocan, CDCSETMODE y R-W/CD+G
siguen stub sin causa probada, subcode/RS1
directos sin modelar y el HLE sigue parcial: no
se promete el 100 % de ningún fullset.

### Web: acciones lentas, carátulas, trucos y teclado

Cuatro defectos solo de la web. Las acciones con
lectura lenta (cambio/selección de disco, importar
backup RAM `.brm`, cargar/guardar estado, capturar
carátula) no revalidaban el juego al terminar: un
swap lento se aplicaba sobre la ROM cargada
mientras tanto y dejaba disco y juego desparejados,
una selección de disco lenta ganaba a un juego de
la biblioteca elegido después, el `.brm` se
importaba y persistía sobre el juego nuevo y el
estado anterior se intentaba cargar sobre el núcleo
nuevo. Ahora cada acción captura la identidad
(`romName`/`curSystem`) y la revalida tras cada
espera —si el juego cambió, se cancela sin tocar
nada— y un contador `fileSelGen` invalida la
selección de ficheros lenta anterior. La carátula
de una selección múltiple casaba solo contra la
biblioteca, donde la segunda ROM aún no estaba, y
acababa en la primera; ahora casa también contra
las ROM de la propia selección (incluidas las de
zip/7z y el combo Lock-On), y una imagen suelta
con otro nombre ya no se pega al juego en marcha:
da el error claro de «Imagen sin juego». Los trucos
fuera de Mega Drive/32X (Mega-CD, SMS, GG) salían
en silencio dejando el recuento del juego anterior
y sin guardar el texto; ahora avisan de que solo
valen en Mega Drive/32X, el texto queda guardado
para ese juego y, con errores de sintaxis, el
recuento de los activos acompaña al error. Y el
teclado: Enter con un botón enfocado activaba el
botón y además pulsaba Start, y Ctrl+Z pulsaba el
botón A; ahora Enter/Espacio sobre un botón solo
activa el botón y Ctrl/Meta/Alt+tecla no es pad
(la tecla suelta sigue igual). Límites: las
lecturas lentas del discriminante son simuladas
(retraso inyectado), no un Drive/CHD real lento;
guardar estado y capturar carátula comparten la
guarda sin caso ejecutado propio; la carátula en
archivo con disco sigue sin guardarse y las de 7z
sin caso ejecutado.

### Regresiones de la 1.97 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.96
(SoR2 RMS 608,6). 32X 9/9 idénticos a la 1.96 en
hash/RMS/estado. Discriminantes de los dos
frentes en el integrado: Mega-CD PASS=3 FAIL=0
(base 1/3, campos ASIC enmascarados) y ejes con
los casos corregidos y controles idénticos, 0
errores sobre la web final. Web recompilada en
Chromium móvil 390×844: título 1.97, Coffee
Crisis nb=71680, 0 errores, captura inspeccionada.
Batería Mega-CD de 28 de cierre sobre la 1.97:
28/28 exit 0; frente a la 1.96, PNG/WAV/`.brm` y
estados idénticos, logs solo ruta/tiempos, sin
diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.96 cargan en la 1.97
(salvo el aviso conocido de estados Mega-CD
guardados por la 1.85). Límites sin cambio:
Mega-CD HLE parcial (CDCSETMODE y R-W/CD+G stub,
código VDP `$0C` sin modelar), `.rar` sin ruta
limpia, sin promesa de 100 %, sin medida de fps
del equipo de Efren y pendiente su veredicto
Windows/iPhone (Darxide/fps 32X, disco en zip/7z,
web).

## Novedades de la 1.96

Paquete grande: Mega-CD HLE, ejes web
(formatos/biblioteca, opciones durante carga,
fullscreen, input) y rendimiento exacto de
render y bucles calientes, solo causa probada con
discriminante propio; sin código de otros
emuladores, sin parches por juego y diseño retro
intacto. Web recompila el mismo núcleo a
WebAssembly. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 1.96 en Chromium móvil](md2win_1.96_web_movil.png)

### Mega-CD HLE: el fader directo $FF8034 ahora suena

El registro `$FF8034` del sub es el fader del
CD-DA: al escribir, FD10-0 (bits 14-4) es el
volumen de fade (`$4000` = máximo, el mismo
`$0400` de FDRSET; «soft mute» al pasar a
`$0000`), DEF1-0 la de-énfasis y EFDT (bit 15)
el fin de transferencia; al leer solo existe
EFDT y el resto de bits va a 0 (manual Mega-CD
de Sega ver. 0.10 y manual BIOS v2.00). La 1.95
solo almacenaba la palabra escrita y la devolvía
al leer: un cargador que pusiera el volumen
escribiendo `$FF8034` sin pasar por FDRSET (p.
ej. silencio con `$0000`) seguía sonando al
volumen anterior. Ahora la escritura directa es
el volumen nuevo y se queda; si hay un FDRCHG
en curso, el proceso de la BIOS seguiría
escribiendo el registro en cada INT4, así que el
objetivo del fade no se toca y el fade continúa
hasta él, como en hardware. La lectura devuelve
0 (solo EFDT, transferencia síncrona acabada).
FDRSET/FDRCHG, master y ganancia intactos, igual
en Mega-CD y Mega-CD 32X. Sin campos nuevos ni
cambio de formato: el tamaño de estado Mega-CD
(1015224) no cambia y los estados anteriores
cargan igual. Límites: DEF/de-énfasis sin efecto
y tiempo de transferencia sin modelar (EFDT
siempre 0; un sondeo que esperara EFDT=1 antes
que 0 no está modelado), CDCSETMODE y R-W/CD+G
siguen stub sin causa probada, subcode/RS1
directos sin modelar y el HLE sigue parcial: no
se promete el 100 % de ningún fullset.

### Web: ZIP sin ROM, carátulas en archivo, cargas, fullscreen e input

Cinco defectos solo de la web. Un `.zip` sin ROM
ni disco (readme + partida `.sav`, la carpeta
típica comprimida sin el juego) jugaba
`partida.sav` como ROM y metía readme y `.sav`
en la biblioteca; ahora, como escritorio y el
lector 7z, da el error claro de «no contiene
ninguna ROM» (una ROM sin extensión o con otra
sigue entrando), y la carátula sidecar dentro de
un `.zip`/`.7z` con su ROM ya no se pierde: se
guarda igual que la suelta, y una carátula
corrupta o no soportada se salta sin bloquear la
ROM. Tocar opciones durante una carga resucitaba
el juego anterior: cargar el juego B y cambiar la
región antes de que terminara encolaba la recarga
del juego A detrás de B; ahora región y mapper/FM
SMS difieren la recarga al fin de la carga (una
sola aunque se toquen varias opciones, y una
carga nueva la cancela) y el resto de acciones
(guardar/cargar estado, cambiar disco,
backup, trucos, pausa/reset, borrar de la
biblioteca) avisa «Espera a que termine de cargar
el juego para …» sin tocar el juego anterior. El
doble toque rápido en fullscreen podía dejar el
pseudo-fullscreen encima del real y exigir dos
toques para salir; ahora hay guarda de reentrada
y el fallo no entra en pseudo si ya hay pantalla
completa. El puntero bajo la pantalla seguía
«dentro» (la pistola/paddle apuntaba por debajo
del canvas, y las bandas letterbox daban
coordenadas fuera de rango) y soltar un botón del
ratón soltaba todos; ahora fuera del contenido es
(-1,-1) como escritorio, sin delta al reentrar, y
los botones se siguen por `pointerId` con los que
quedan pulsados, conservando el botón fuera de la
pantalla para el disparo offscreen. Y una
colección de biblioteca llamada «constructor» o
«__proto__» explotaba sin crearse; ahora ambas se
crean y guardan como las demás, y una lista de
colecciones corrupta en localStorage se descarta
en vez de explotar al refrescar. Límites: la
carátula dentro de un archivo con disco
(cue+bin+png) se separa pero no se guarda (el
disco no entra en la biblioteca), la ruta 7z de
carátulas comparte el camino probado del zip sin
caso .7z ejecutado esta ronda, y el doble
fullscreen se probó con `requestFullscreen`
simulado, no con el gesto real en Chrome/Safari.

### Rendimiento exacto: render por celdas y bucles sin trabajo repetido

Tras el bus de la 1.95, el coste estaba en
trabajo por píxel, por instrucción y por muestra
que no depende del dato. El plano del VDP Mega
Drive y el fondo SMS/GG modo 4 avanzan ahora por
tramos dentro de una celda (la entrada y la fila
del tile se repiten 8 píxeles), cortando en fin
de celda y en todos los bordes donde cambia el
valor por píxel (ventana, vscroll 2-cell, fino,
x=192 en SMS, wrap), con los nibbles/índices de
la fila precalculados y la paleta SMS/GG en LUT
cacheada validada por contenido. El segmento de
render iza punteros y shadow/highlight fuera del
bucle por píxel. `sys_pre`/`bus_charge`/audio
cachean las divisiones de `sys.i`, no recorren
las tablas de pads/pistolas sin guion y evitan
las dos divisiones por muestra con ganancias
100/100. El YM2612 iza los parámetros de canal
fuera del bucle de operadores y no calcula
modulación en silencio exacto probado sobre la
tabla (`att12 > 3583` da salida 0 sea cual sea
la fase; fase, envolvente y `kc` avanzan igual).
El SH-2 ahorra la llamada IRQ por paso sin IRQ
que tomar y SVP/Z80 usan ayudantes calientes
`static inline` (sin LTO no se inlineaban: `reg_r`
era el 14 % en Virtua Racing). Ni un píxel ni una
muestra cambian. Medido A/B en la máquina
compartida saturada, reps entrelazadas con un
core por proceso y hash/RMS/estado idénticos en
todas las reps: Streets of Rage 2 −24,6 % de ms
CPU/fotograma en mediana, Sonic 2 −19,2 %,
Virtua Racing SVP −9,5 %, Virtua Fighter 32X
−7,0 %, Tempo −9,7 %, Knuckles Chaotix −5,7 % y
Sonic SMS −3,1 % (ganancia pequeña, declarada
como tal). En Darxide manda el SH-2 y la ganancia
del lado MD/VDP fue ruido en esa máquina (−0,9 %,
rangos solapados): no se declara ganancia
Darxide. Son cifras relativas de esa máquina, no
fps del equipo de Efren: falta su medida en
Windows/iPhone y el shader CRT de escritorio
puede tapar parte de la mejora en pantalla.

### Regresiones de la 1.96 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.95
(SoR2 RMS 608,6). 32X 9/9 idénticos a la 1.95 en
hash/RMS/estado. Discriminantes de los tres
frentes en el integrado: Mega-CD PASS=4 FAIL=0
(base 1/4, estado 1015224 intacto), resto con
salida idéntica línea a línea a base y parche
(transiciones de sistema, GG con cmp, watchpoint
267397 eventos) y ejes con los casos corregidos
y controles idénticos. Web recompilada en
Chromium móvil 390×844: título 1.96, Coffee
Crisis nb=71680, 0 errores, captura inspeccionada.
Batería Mega-CD de 28 de cierre sobre la 1.96:
28/28 exit 0; frente a la 1.95, PNG/WAV/`.brm` y
estados idénticos, logs solo ruta/tiempos, sin
diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.95 cargan en la 1.96
(salvo el aviso conocido de estados Mega-CD
guardados por la 1.85). Límites sin cambio:
Mega-CD HLE parcial (CDCSETMODE y R-W/CD+G stub,
código VDP `$0C` sin modelar), `.rar` sin ruta
limpia, sin promesa de 100 % y pendiente
veredicto de Efren en Windows/iPhone (Darxide/fps
32X, disco en zip/7z, web).

## Novedades de la 1.95

Paquete grande: Mega-CD HLE, ejes web
(biblioteca/formatos/trucos/input) y rendimiento
exacto del bus 68K/Z80, solo causa probada con
discriminante propio; sin código de otros emuladores,
sin parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 1.95 en Chromium móvil](md2win_1.95_web_movil.png)

### Mega-CD HLE: $A12030+ no es gate array

Los registros gate del principal son
`$A12000-$A1202F`; desde `$30` (timer INT3, máscara
IRQ, fader, CDD, fuente y ASIC `$58-$66`) solo existen
en el sub (`$FF8030+`), según el mapa principal y la
tabla de registros por lado del manual Mega-CD de
Sega ver. 0.10. La 1.94 no miraba el lado desde `$30`:
el principal leía y escribía esos registros del sub
por `$A12030+` —parar/cambiar el timer, enmascarar
IRQ1-6 del sub en `$A12032`, tocar fader/CDD/fuente y
hasta arrancar la conversión ASIC escribiendo
`$A12066`—. Ahora el principal lee `$FFFF` en
`$A12030+` (el valor de no-mapeado ya usado en
`$A1200A` reservado; el valor exacto de bus abierto
ahí no está probado en hardware) y sus escrituras se
ignoran, también por byte. Lado sub y principal
`$00-$2E` intactos, igual en Mega-CD y Mega-CD 32X.
Sin campos nuevos ni cambio de formato: el tamaño de
estado Mega-CD (1015224) no cambia y los estados
anteriores cargan igual. CDCSETMODE y R-W/CD+G siguen
stub sin causa probada, declarados; el HLE sigue
parcial y no se promete el 100 % de ningún fullset.

### Web: Mega-CD 32X en biblioteca, carpeta mixta, trucos e input

Cuatro defectos solo de la web. La biblioteca contaba
sistemas 0–5 sin el 6: el filtro siempre enseñaba
«Mega-CD 32X (undefined)» y una entrada guardada con
sistema 6 se degradaba a Mega-CD al recalcularse por
extensión, así que el filtro Mega-CD 32X nunca la
mostraba; y al cargar un disco 32X por el selector el
estado final decía «Mega-CD (BIOS HLE)» pisando el
correcto. Ahora cuenta y acepta el sistema 6 y el
estado nombra Mega-CD 32X. El selector de
ficheros/carpeta no filtraba: con una carpeta típica
(readme + ROM + `.sav` + carátula `.gif`) cargaba
readme.txt como juego e importaba readme y `.sav` a
la biblioteca, y la carátula `.gif` se intentaba como
ROM; ahora las carátulas también son `.gif`/`.bmp` y
se descartan extensiones conocidas no-ROM
(txt/nfo/diz, sav/srm/brm/state, pdf/html/json/xml/
ini/cfg/log/db, mp3/ogg/flac, `._*`, `.DS_Store`,
`Thumbs.db`), conservando `.wav` (pista de un cue) y
las ROMs sin extensión o con otra, con error claro si
la selección no trae ROM. En trucos, un Game Genie de
dirección impar (que escritorio rechaza) parcheaba en
silencio bytes vecinos y un PAR con `:` extra se
aceptaba quedándose con las dos primeras partes;
ahora ambos dan error con el mismo criterio que
escritorio, y si hay más de 16 palabras de ROM el
texto avisa cuántas no se aplican en vez de
descartarlas en silencio. Y la ruta de puntero sobre
la pantalla (Mega Mouse, pistolas, paddle, phaser,
sports pad) no atendía `pointerleave`: al salir el
puntero seguía dentro y reentrar por el lado
contrario mandaba un delta de casi todo el ancho;
ahora salir pone posición (-1,-1) en ambos puertos y
olvida el último punto como escritorio, el clic fija
el origen del delta y este se acota a ±200.

### Rendimiento exacto: bus 68K sin trabajo por acceso

El bus del 68K pagaba por cada acceso trabajo que no
depende del acceso: getters entre unidades sin LTO
(`mars_on()`, `megacd_on()`, `sms_active()` y
compañía eran llamadas reales por acceso de bus,
instrucción, muestra de audio y acceso Z80), la
palabra ROM/RAM repetía todo por byte (precedencias,
espejo ROM y bucle de la tabla Game Genie de 16
entradas por byte, también sin trucos) y el
`rom_byte` SMS/GG hacía un módulo cuando el banco
excedía. Ahora las cabeceras exponen las propias
variables de estado y el getter es una carga inline
del mismo valor (con `megacd_on_v` como espejo
sincronizado en los tres únicos sitios que asignan
`m.on`, porque este vive dentro del blob de estado y
moverlo cambiaría el formato), hay ruta rápida exacta
para palabra/byte RAM y ROM plana con el parche GG
aplicado igual que en la ruta lenta (watchpoints
incluidos: con watchpoint se va por la ruta lenta y
los eventos de byte se registran igual), contadores y
máscaras precalculados (`gg_any`, `rom_span_mask`,
máscara SMS/GG con tamaño potencia de dos). Ni un
píxel ni una muestra cambian. Medido A/B en la
máquina compartida saturada, reps entrelazadas con un
core por proceso y hash/RMS/estado idénticos en todas
las reps: Streets of Rage 2 (Mega Drive puro)
−38,5 %/−37,7 % de ms CPU/fotograma en mediana en dos
pasadas, Sonic 2 −33,0 %, Virtua Racing SVP −16,3 %,
Virtua Fighter 32X −9,1 % y Sonic SMS −4,2 % (rangos
sin solapar). En Darxide manda el SH-2 y la ganancia
del lado 68K fue ruido en esa máquina (−0,3 %, rangos
solapados): no se declara ganancia Darxide. Son
cifras relativas de esa máquina, no fps del equipo de
Efren: falta su medida en Windows/iPhone y el shader
CRT de escritorio puede tapar parte de la mejora en
pantalla.

### Regresiones de la 1.95 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.94 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.94 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD PASS=4 FAIL=0 (base 2/4, estado 1015224
intacto), resto con salida idéntica línea a línea a
base y parche (transiciones de sistema, GG con cmp,
watchpoint 267397 eventos) y ejes con los casos
corregidos y controles idénticos. Web recompilada (WASM 745839 B) en
Chromium móvil 390×844: título 1.95, Coffee Crisis
nb=71680, 0 errores, captura inspeccionada. Batería Mega-CD de
28 de cierre sobre la 1.95: 28/28 exit
0; frente a la 1.94, PNG 410/410, WAV 28/28, `.brm`
5/5 y estados 2/2 idénticos, logs solo ruta/tiempos,
sin diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.94 cargan en la 1.95 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G stub, código VDP `$0C` sin
modelar), `.rar` sin ruta limpia, sin promesa de
100 % y pendiente veredicto de Efren en Windows/iPhone
(Darxide/fps 32X, disco en zip/7z, web).

## Novedades de la 1.94

Paquete grande: Mega-CD HLE, ejes web
(guardado/formatos/input) y rendimiento exacto del
render MD y SMS/GG, solo causa probada con
discriminante propio; sin código de otros emuladores,
sin parches por juego y diseño retro intacto. Web
recompila el mismo núcleo a WebAssembly. Entrega
local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 1.94 en Chromium móvil](md2win_1.94_web_movil.png)

### Mega-CD HLE: lectura gate $02 por lado

El byte bajo del registro de modo de memoria (`$02`)
no es el mismo en cada lado de la puerta gate: en el
principal (`$A12002`) son BK1/BK0 (banco PRG-RAM de la
ventana `$020000`) y en el sub (`$FF8002`) PM1/PM0
(prioridad dot/ASIC), con MODE/DMNA/RET comunes y el
byte alto WP legible en ambos. La 1.93 devolvía el
byte interno unificado tal cual a los dos lados: con
BK=3 y PM=2 ambos leían `$D2` en vez de `$C2`
(principal) y `$12` (sub), así que un sondeo por
igualdad del sub (el handler INT2 de Silpheed espera
`memmode==2`) nunca casaba si el principal había
dejado BK≠0 tras usar la ventana PRG. Ahora la
lectura se enmascara por lado (principal `& $C7`, sub
`& $1F`) tras la compensación de visibilidad DMNA/RET
existente, y los bits reservados leen 0 también en
`$00` del principal (bits7-2) y en `$04` (bits5-3 en
ambos lados). Sin campos nuevos ni cambio de formato:
el tamaño de estado Mega-CD (1015224) no cambia y los
estados anteriores cargan igual. CDCSETMODE y R-W/CD+G
siguen stub sin causa probada, declarados; el HLE
sigue parcial y no se promete el 100 % de ningún
fullset.

### Web: carga fallida no mata ni contamina, cue en ZIP Windows, pointercancel

Tres defectos solo de la web. Una carga fallida ponía
`running=false` y aplicaba la identidad nueva antes de
saber si el núcleo aceptaba la ROM: una ROM corrupta
de la biblioteca paraba el juego en marcha aunque el
núcleo no se hubiera tocado, un rechazo del núcleo
(SMD tipo 7 nombrado `.bin`) dejaba su nombre como
juego actual, entraba en la biblioteca y cambiar la
región recargaba el archivo rechazado, y una ROM de
más de 32 MB (que escritorio y núcleo rechazan) se
guardaba entera en IndexedDB. Ahora la identidad
nueva solo se aplica con carga aceptada, el fallo
antes de tocar el núcleo restaura el juego en marcha,
el fallo con el núcleo ya tocado restaura
identidad/disco anteriores y bloquea persistir el
backup rechazado hasta la próxima carga buena, y la
web aplica el tope de 32 MB de escritorio con su
mismo mensaje. Un disco cue+bin dentro de un ZIP con
separador Windows (`disco\juego.cue`) no encontraba su
`.bin` porque el nombre base solo se cortaba por `/`;
ahora se normaliza la barra invertida como ya hacía el
lector 7z. Y el botón de ratón/pistola/paddle sobre la
pantalla solo se soltaba en `pointerup`: con
`pointercancel` (gesto del sistema) quedaba pegado en
disparo/clic permanente; ahora se suelta igual que el
pad táctil. Tras un rechazo del núcleo el juego
anterior no se reanuda solo (el núcleo ya no lo tiene
cargado): se recupera con región/Reiniciar/biblioteca,
que ahora apuntan al juego correcto; el `.sav` quedó
volcado antes de intentar la carga.

### Rendimiento exacto: caché de celda/fila MD y fuera la división por píxel SMS/GG

El render Mega Drive releía la entrada de celda por
píxel (la misma 8 píxeles seguidos), recargaba el byte
de tile (el mismo 2 píxeles) y en vscroll de 2 celdas
releía VSRAM por píxel; como VRAM/VSRAM no cambian
durante la llamada, ahora hay caché de entrada por
dirección, de la fila de 4 bytes del tile y de vscroll
por columna, también en sprites. El render SMS/GG
hacía una división entera por píxel (`sy %= wrap`,
256×192) aunque `sy` solo toma dos valores por línea:
se calculan una vez, con caché de celda/patrón y LUT
de paleta de 32 entradas por llamada. Ni un píxel
cambia (discriminante de exactitud 15/15 con
shadow/highlight, ventana, vscroll 2-cell, H32,
entrelazado doble, alturas SMS 192/224/240, GG nativa
y cambios de VRAM/CRAM entre líneas; las cachés son
locales a cada llamada). Medido A/B en la máquina
compartida saturada, dos pasadas con reps entrelazadas
y hash/RMS/estado idénticos: Streets of Rage 2 (Mega
Drive puro) −2,5 %/−2,8 % de ms CPU/fotograma en
mediana y Sonic SMS −24,2 %/−24,3 % (rangos sin
solapar en SMS). Son cifras relativas de esa máquina,
no fps del equipo de Efren: falta su medida en
Windows/iPhone y el shader CRT de escritorio puede
tapar parte de la mejora MD.

### Regresiones de la 1.94 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.93 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.93 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD PASS=7 FAIL=0 (base 3/4), ejes con los casos
corregidos y controles idénticos, y exactitud del
render 15/15. Web recompilada (WASM 742631 B) en
Chromium móvil 390×844: título 1.94, Coffee Crisis
nb=71680, 0 errores, captura inspeccionada. Batería Mega-CD de 28 de cierre sobre la 1.94: 28/28 exit
0; frente a la 1.93, PNG 410/410, WAV 28/28, `.brm` 5/5 y
estados 2/2 idénticos, logs solo ruta/tiempos, sin
diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.93 cargan en la 1.94 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G stub, código VDP `$0C` sin
modelar), `.rar` sin ruta limpia, sin promesa de
100 % y pendiente veredicto de Efren en Windows/iPhone
(Darxide/fps 32X, disco en zip/7z, web).


## Novedades de la 1.93

Paquete grande: Mega-CD HLE, ejes web
(guardado/disco/formatos) y rendimiento exacto del
render, solo causa probada con discriminante propio;
sin código de otros emuladores, sin parches por juego
y diseño retro intacto. Web recompila el mismo núcleo
a WebAssembly. Entrega local: pendiente de aprobación
fresca para subir a GitHub/Pages.

![Web 1.93 en Chromium móvil](md2win_1.93_web_movil.png)

### Mega-CD HLE: registros gate por lado

La puerta gate (`$A12000` principal frente a `$FF8000`
sub) compartía offsets sin distinguir lado: el sub leía
en `$FF8000` el IFL2/SBRQ/SRES del principal, apagar un
LED directo limpiaba el IFL2 pendiente y los LED no
salían en CDBSTAT; el principal podía cambiar el
destino CDC DD/CA escribiendo `$A12004` (solo lectura
según el manual) y mover la dirección DMA del sub por
`$A1200A` (reservado por Sega); y cualquier escritura
al stopwatch lo borraba, no solo el 0. Ahora cada
registro se comporta por lado como dice el manual:
LED directos en `$FF8000` y en CDBSTAT (bits GR),
`$A12004` solo lectura, `$A1200A` reservado y stopwatch
solo se borra escribiendo 0. Sin campos nuevos ni
cambio de formato: el tamaño de estado Mega-CD
(1015224) no cambia. CDCSETMODE y R-W/CD+G siguen
stub sin causa probada, declarados; el HLE sigue
parcial y no se promete el 100 % de ningún fullset.

### Web: borrar de verdad, disco coherente, ROM corrupta

Tres defectos solo de la web. Borrar un juego de la
biblioteca prometía borrar su partida y estados, pero
solo borraba la clave antigua del `.sav`: la partida
actual (claveada por tipo y tamaño) y los trucos
guardados sobrevivían y reaparecían al reañadir la
misma ROM; ahora se borran todas sus variantes y los
trucos (si el juego sigue en memoria, su progreso
posterior puede volver a persistir, como avisa el
mensaje). Tras cambiar de disco, cambiar la región
arrancaba el IP del disco anterior sobre las pistas
del nuevo, mezclando dos discos sin error; ahora la
región recarga desde el disco insertado. Y una ROM
copiada como texto (muchos bytes sustituidos por el
carácter de reemplazo UTF-8) cargaba en silencio como
basura en web, mientras el escritorio la rechazaba con
error claro; la web aplica ahora el mismo criterio y
mensaje (copiar en binario), sin tocar discos ni ROMs
con pocos de esos bytes legítimos.

### Rendimiento exacto: LUT de paleta del VDP

El render Mega Drive convertía la paleta a RGB por
píxel (tres divisiones por componente en 320×224
píxeles) aunque el resultado solo depende de las 64
entradas de paleta, el nivel shadow/highlight y un bit
de registro. Ahora esas 64×3 entradas se precalculan
una vez por cambio de paleta y el bucle indexa la
tabla, autovalidada en cada segmento: ni un píxel
cambia (discriminante de exactitud 8/8 con
shadow/highlight, ventana, cambio de paleta entre
líneas y evento CRAM mid-line). Medido A/B en la
máquina compartida: Streets of Rage 2 (Mega Drive
puro) −5,4 % de ms CPU/fotograma en mediana y Darxide
(32X) −0,3 %, donde el coste dominante sigue siendo
los SH-2. Son cifras relativas de esa máquina, no fps
del equipo de Efren: falta su medida en Windows/iPhone
y el shader CRT de escritorio puede tapar la mejora.

### Regresiones de la 1.93 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.92 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.92 en hash/RMS/estado.
Discriminantes de los tres frentes en el integrado:
Mega-CD PASS=7 FAIL=0 (base 3/4), ejes con los casos
corregidos y controles idénticos, y exactitud del
render 8/8. Web recompilada (WASM 742443 B) en Chromium móvil
390×844: título 1.93, Coffee Crisis nb=71680,
0 errores, captura inspeccionada. Batería Mega-CD de 28 de cierre sobre la 1.93: 28/28 exit
0; frente a la 1.92, PNG 410/410, WAV 28/28, `.brm` 5/5 y
estados 2/2 idénticos, logs solo ruta/tiempos, sin
diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.92 cargan en la 1.93 (salvo el
aviso conocido de estados Mega-CD guardados por la
1.85). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G stub, código VDP `$0C` sin
modelar), `.rar` sin ruta limpia, sin promesa de
100 % y pendiente veredicto de Efren en Windows/iPhone
(Darxide/fps 32X, disco en zip/7z, web).

## Novedades de la 1.92

Paquete grande: formatos web, Mega-CD HLE y precisión
68000, solo causa probada con discriminante propio; sin
código de otros emuladores, sin parches por juego y diseño
retro intacto. Web recompila el mismo núcleo a
WebAssembly. Entrega local: pendiente de aprobación fresca
para subir a GitHub/Pages.

![Web 1.92 en Chromium móvil](md2win_1.92_web_movil.png)

### Web: `.smd` por contenido y ZIP con CRC

En web, todo `.smd` de tamaño 512+bloques de 16 KB se
desentrelazaba por extensión: un volcado plano con cabecera
de copiadora de 512 B nombrado `.smd` salía basura, y un
SRAM tipo 7, una parte split o un truncado tipo 6 cargaban
en silencio como si fueran ROM. Ahora se decide por la
marca AA BB como en escritorio y núcleo, con los mismos
errores claros; sin marca no se toca y lo resuelve el
núcleo. Además, el lector ZIP web ignoraba el CRC-32 y el
flag de cifrado: un ZIP corrupto cargaba una ROM distinta
en silencio y uno cifrado descomprimía basura. Ahora ambos
dan error claro, como el 7z web y el escritorio. Límite
declarado: al cambiar de disco con un ZIP corrupto el
mensaje sigue siendo el genérico de elegir disco (el disco
anterior queda intacto); en apertura normal sí se muestra
el error CRC/cifrado.

### Mega-CD HLE: CDC DD=2 es el host principal

Según el manual, DD=2 en `$FF8004` es lectura por la CPU
principal y DD=3 por la sub; DMA solo es DD=4/5/7
(PCM/PRG/Word). La 1.91 trataba DD=2 como DMA: copiaba el
sector a RAM principal pisándola y el principal que drena
`$A12008` recibía `$FFFF`. Ahora DD=2 se une a DD=3 como
lectura host hasta EDT + CDCACK, sin campos nuevos y con
el mismo tamaño de estado. CDCSETMODE sigue stub sin
causa probada, declarado.

### Precisión 68000: BTST a inmediato

`BTST Dn,#imm` y `BTST #n,#imm` leían el byte del bus en
la dirección $0 en vez del inmediato, con acceso de bus
espurio incluido. Ahora usan el inmediato como el resto
de instrucciones. BCHG/BCLR/BSET a inmediato ya saltaban
ilegal correctamente y no cambian.

### Regresiones de la 1.92 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.91 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.91 en hash/RMS/estado.
Discriminantes de los tres frentes: ejes 6 controles
idénticos y 6 casos corregidos, Mega-CD PASS=6 FAIL=0
(base 5/1) y resto 19/19 (base 5 fallos). Web recompilada
(WASM 742428 B) en Chromium móvil 390×844: título 1.92,
Coffee Crisis nb=71680, 0 errores, captura inspeccionada.
Batería Mega-CD de 28 de cierre sobre la 1.92: 28/28 exit
0; frente a la 1.91, PNG 410/410, WAV 28/28, `.brm` 5/5 y
estados 2/2 idénticos, sin diferencias de contenido.

Sin cambio de formato de estado ni de `.sav`/`.brm`
válido; estados de la 1.91 cargan en la 1.92 (salvo el
aviso conocido de estados Mega-CD guardados por la 1.85).
Límites sin cambio: Mega-CD HLE parcial (CDCSETMODE y
R-W/CD+G stub, código VDP `$0C` sin modelar), `.rar` sin
ruta limpia, sin promesa de 100 % y pendiente veredicto
de Efren en Windows/iPhone (Darxide/fps 32X, disco en
zip/7z, web).

## Novedades de la 1.91

Paquete grande: ejes timing/input/web/opciones/guardado,
Mega-CD HLE y precisión CPU, solo causa probada con
discriminante propio; sin código de otros emuladores, sin
parches por juego y diseño retro intacto. Web recompila el
mismo núcleo a WebAssembly. Entrega local: pendiente de
aprobación fresca para subir a GitHub/Pages.

![Web 1.91 en Chromium móvil](md2win_1.91_web_movil.png)

### Web/escritorio: mandos en Mega-CD y guardado con runahead

En web, multitap y tipo de mando solo se aplicaban en Mega
Drive/32X: en Mega-CD/Mega-CD 32X la opción se guardaba pero
nunca llegaba al núcleo. Ahora se aplica también en disco
(Team Player y mando de 3/6 en caliente). En el núcleo,
Reiniciar en Mega-CD no reiniciaba la máquina principal
(VDP/sonido/Z80 quedaban del juego en marcha); ahora equivale
a carga fresca conservando RAM, backup y multitap. En
escritorio con runahead, el guardado periódico de SRAM/backup
nunca escribía porque se llamaba con el fotograma especulativo
sin restaurar; ahora restaura el estado real y persiste la
SRAM real cada ~1 s, no solo al salir.

### Mega-CD HLE: ROMSEEK y partida de Fahrenheit

ROMSEEK buscaba y pausaba pero dejaba la posición CD-DA de la
pista anterior: al despausar sonaba desde el desplazamiento
viejo. Ahora ROMSEEK/MSCSEEKT/DRVINIT-en-pausa buscan-y-pausan
limpios. Fahrenheit guarda su partida como «FAHRENHEIT » con
espacio de relleno y la base la escribía pero luego la veía
sin formatear, perdiendo esa y las demás partidas del backup;
ahora el espacio es válido al leer/escribir/importar (una
imagen ya escrita vuelve a ser legible) y un nombre inválido
devuelve error sin tocar la imagen. CDCSETMODE sigue stub sin
causa probada, declarado.

### Precisión CPU: Z80 bloque I/O, prefijos y ADDA/SUBA/CMPA

Z80 INI/IND/OUTI/OUTD y repetidas: banderas N/H/C/P y
dirección de puerto como el chip (antes N=1 fijo y B al
revés), Y/X del PC al repetir bloque, y prefijos DD/FD
sueltos ante ED/CB ya cobran sus 4 T. En 68000,
ADDA/SUBA/CMPA con modo de direccionamiento ilegal ya saltan
a vector 4 en vez de ejecutarse como inmediato.

### Regresiones de la 1.91 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.90 (SoR2 RMS
608,6). 32X 9/9 idénticos a la 1.90 en hash/RMS/estado.
Discriminantes de los tres frentes sobre lo integrado:
ejes web/reset/flush, Mega-CD 9/9 y resto 46/46. Web
recompilada (WASM 742558 B) en Chromium móvil 390×844:
título 1.91, Coffee Crisis nb=71680, 0 errores, captura
inspeccionada. Batería Mega-CD de 28 de cierre sobre la
1.91: 28/28 exit 0; frente a la 1.90, PNG 409/410, WAV
27/28, `.brm` 5/5 y estados 2/2 idénticos —única diferencia
Fahrenheit f4800/WAV, efecto esperado de leer su partida
(captura inspeccionada, misma escena PRESS START)—.

Sin cambio de formato de estado ni de `.sav`/`.brm` válido;
estados de la 1.90 cargan en la 1.91 (salvo el aviso conocido
de estados Mega-CD guardados por la 1.85). Límites sin
cambio: Mega-CD HLE parcial (CDCSETMODE y R-W/CD+G stub,
código VDP `$0C` sin modelar), `.rar` sin ruta limpia, sin
promesa de 100 % y pendiente veredicto de Efren en
Windows/iPhone (Darxide/fps 32X, disco en zip/7z, web).

## Novedades de la 1.90

Paquete grande agrupado a petición de Efren (menos versiones
micro): rendimiento 32X exacto —el candidato descartado en la
1.89, con la causa del estado de Virtua Fighter localizada y
corregida— y tres arreglos de precisión con discriminante
propio (DIVS del 68000, bits no usados de CRAM/VSRAM en el
VDP de Mega Drive y read buffer de la paleta en Master
System/Game Gear). Solo causa probada; sin código de otros
emuladores, sin parches por juego y con el diseño retro
intacto. La web recompila el mismo núcleo a WebAssembly.
Entrega local: pendiente de aprobación fresca para subir a
GitHub/Pages.

![Web 1.90 en Chromium móvil](md2win_1.90_web_movil.png)

### Rendimiento 32X: entra el candidato, ahora exacto también en estado

El candidato de la 1.89 (línea de fetch caliente por CPU,
bandera «puede haber IRQ», avance en bloque de temporizadores
PWM/FRT, tabla por índice de paleta en el compuesto y copia
del latch de compuesto) se descartó porque Virtua Fighter
salía idéntico en pantalla y sonido pero con el estado final
distinto. Localizada la causa byte a byte: el estado difería
en solo 4 bytes, la cola obsoleta de los FIFO PWM. Al vaciar
un FIFO, el bucle periodo a periodo desplaza los valores con
`memmove` y deja tras el contador una cola que nadie lee
antes de que una escritura la sobrescriba, pero que viaja
serializada en el estado; el avance en bloque solo reproducía
el valor actual y el contador, no esa cola. Ahora el bloque
reproduce también la cola, en tiempo constante y sin
`memmove`: Virtua Fighter da 0 bytes de diferencia en el
estado completo base/parche.

Medidas A/B en la máquina compartida, mismo segmento de
gameplay desde el mismo estado, mediana de 5 repeticiones
entrelazadas con hash/RMS/estado idénticos: Darxide
21,876 → 19,067 ms CPU/fotograma (−12,8 %, por debajo del
presupuesto PAL de 20 ms en ese segmento y en esa máquina),
Knuckles Chaotix 17,708 → 16,340 (−7,7 %) y Tempo mejora
marginal en las medidas de hoy (−1,2 %/−1,1 % en dos
pasadas, con la máquina cargada por otros frentes; no es la
cifra real del parche). **No se declaran fps en el equipo de
Efren** sin su medida en Windows: el shader CRT de
escritorio puede tapar la mejora. La exactitud está probada
en la regresión de 9 títulos y en los segmentos A/B, no en
el fullset 32X entero, y no se promete el 100 %.

### DIVS 68000: el cociente −32768 también desborda

El 68000 detecta el overflow de DIVS antes del bucle cuando
el cociente absoluto es ≥ `$8000`: un cociente exactamente
−32768, aunque cabría en la palabra con signo, también
desborda, y en overflow el registro destino queda sin cambios
con V=1 y C=0. La base aceptaba −32768 como válido y el caso
`INT_MIN / -1` lo resolvía poniendo el destino a cero. Ahora
`-32768/1`, `32768/-1` e `INT_MIN/-1` dejan el destino intacto
con V=1, C=0 y N/Z conservados (el manual los deja
indefinidos; las suites de hardware los conservan, y eso hace
el parche, igual que ya hacían el overflow positivo y DIVU).
Afecta a todo lo que ejecuta 68000 (Mega Drive, SVP,
Mega-CD). Discriminante sintético sin ROMs y controles
(DIVU, división por cero, cocientes válidos) idénticos.

### VDP Mega Drive: bits no usados de CRAM/VSRAM desde el read buffer

CRAM guarda 9 bits útiles y VSRAM 11 en el modelo actual,
pero la base devolvía el resto de bits a cero al leer. En
hardware las lecturas van por el read buffer y los bits que
la memoria no respalda conservan lo que el buffer contenía;
las entradas VSRAM 40–63 no tienen respaldo y el buffer queda
intacto. Ahora una lectura CRAM/VSRAM mezcla los bits útiles
con los del buffer anterior, como el hardware. Los juegos
enmascaran estos bits; solo cambia lo que ve quien lee
paleta/scroll y mira bits no usados (homebrew, tests, fades
que leen CRAM). El código de acceso `$0C` (lectura VRAM de
8 bits) sigue sin modelar, declarado: no se cerró con fuente
suficiente qué byte se selecciona ni el avance exacto, y
parchearlo sería inventar.

### Master System/Game Gear: escribir la paleta carga el read buffer

La documentación del VDP SMS dice que escribir al puerto de
datos carga el read buffer con el valor escrito, sin
excepción por destino, y que el latch CRAM de Game Gear es un
registro distinto del buffer de lectura VRAM. La base solo
cargaba el buffer al escribir VRAM, así que leer justo tras
escribir la paleta devolvía el buffer viejo. Ahora devuelve
el último byte de paleta escrito, en SMS y en GG (también
modo SMS en GG), con la lectura siguiente y la lectura CRAM
directa de GG idénticas a la base.

### Regresiones de la 1.90 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.89 (incluidos
Virtua Racing SVP USA/EUR y Streets of Rage 2 RMS 608,6;
captura de Coffee Crisis inspeccionada). 32X 9/9 idénticos a
la 1.89 en hash, RMS y sha de estado, Virtua Fighter incluido
(`916f286f…`, el sha de la base que en la 1.89 el candidato no
daba). Discriminante del frente resto sobre lo integrado:
32/32 (base 10 fallos, exactamente los casos discriminantes,
controles idénticos) y su regresión MD12+SMS/GG 16/16.
Web recompilada (WASM 741835 B) en Chromium móvil 390×844:
título 1.90, Coffee Crisis nb=71680, 0 errores, captura
inspeccionada. Batería Mega-CD de 28 de cierre sobre la
1.90: 28/28 exit 0 y frente a la 1.89 todo idéntico: PNG
410/410, WAV 28/28, `.brm` 5/5, estados `.bin` 2/2 y logs
normalizados 28/28.

Sin cambio de formato ni tamaño de estado en ningún sistema;
los estados de la 1.89 cargan en la 1.90 y al revés (salvo el
aviso ya conocido de estados Mega-CD guardados por la 1.85,
que siguen incompatibles; la partida `.brm`/SRAM no se ve
afectada). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G siguen stub, código VDP `$0C` sin
modelar), `.rar` sin ruta limpia, sin promesa de 100 % de
ningún fullset y pendiente el veredicto de Efren en
Windows/iPhone (Darxide y fps 32X en su equipo, disco en
zip/7z, audio/fullscreen web).

## Novedades de la 1.89

Paquete grande agrupado a petición de Efren (menos versiones
micro): disco Mega-CD dentro de `.zip`/`.7z` en web y
escritorio y música CD-DA que busca y pausa como manda la BIOS
(MSCSEEK1), con la batería
Mega-CD de 28 casos de cierre sobre esta 1.89 comparada con la
1.88. Solo causa probada y discriminante propio base/parche;
sin código de otros emuladores, sin parches por juego y con el
diseño retro intacto. La web recompila el mismo núcleo a
WebAssembly y su plantilla lleva el arreglo de formatos. La 1.88 consta subida a GitHub y Pages; la 1.89 es entrega
local pendiente de aprobación fresca para subir.

![Web 1.89 en Chromium móvil](md2win_1.89_web_movil.png)

### Disco Mega-CD dentro de .zip/.7z: ya carga como disco (web y escritorio)

La web anunciaba disco `.cue`+`.bin`/`.iso`/`.chd` y archivos
`.zip`/`.7z`, pero al expandir un archivo solo miraba
extensiones de ROM: en un zip cue+bin el `.cue` se descartaba
y el `.bin` de datos se cargaba como ROM Mega Drive (pantalla
basura/negra); un `.iso` único dentro del zip arrancaba sin
disco ni pistas registradas, así que el juego no podía leer
el disco; en `.7z` pasaba igual, y el cambio de disco tampoco
expandía archivos. Es el flujo real de Drive/móvil: carpeta
descargada como `.zip` o disco compartido comprimido. Ahora
la expansión incluye `.cue`/`.iso`/`.chd` (y el `.wav` del
cue) en zip y en 7z, también para cambiar de disco; un zip
ROM+soundtrack sigue cargando la ROM. En 7z manda el tope ya
existente de 128 MB desempaquetados por bloque.

El mismo defecto existía en escritorio y entra en el mismo
paquete: el `.pyw` extrae el disco y sus `.bin`/`.wav` a un
temporal que vive con el disco y se borra al cerrarlo; vale
para abrir, para la biblioteca, para la miniatura, para el
modo sin ventana y para cambiar de disco (también el disco
de una partida guardada). Discriminantes con disco/ROM
sintéticos propios, base 1.88 contra parche: web en Chromium
móvil y escritorio, 5 casos de disco (cue+bin zip, cue+wav
zip, iso zip, cue+bin 7z, iso 7z) más cambio de disco
cuebin.zip → iso.zip pasan de Mega Drive/sin disco/error a
Mega-CD con sus pistas, y los controles ROM zip/7z,
multi-ROM y ROM+wav salen idénticos a la base. Un `.chd`
dentro de zip/7z sigue la misma ruta de expansión, pero no
se discriminó con un CHD sintético en esta ronda.

### Mega-CD: MSCSEEK1 busca y pausa; la música arranca en tu cue

El manual de la BIOS Mega-CD v2.00 dice que MSCSEEK1 va al
principio de la canción designada y pausa, y que al salir de
la pausa (MSCPAUSEOFF) la reproduce una sola vez. Hasta la
1.88 reproducía al instante: Final Fight CD llama MSCSEEK1
y después MSCPAUSEOFF para arrancar la música en su momento,
y con la base la música arrancaba sola cuando vencía la
búsqueda modelada, no en el cue del juego. Ahora MSCSEEK y
MSCSEEK1 buscan y pausan con su modo (continuo o una vez) y
la posición CD-DA se reinicia al buscar, para que el primer
sector tras despausar no suene desde el desplazamiento de la
pista anterior. Discriminante sintético sin discos: 3/6 en
la 1.88, 6/6 en la 1.89, controles idénticos. En Final Fight
CD Europa el inicio de la música pasa de 7,562 s a 7,274 s,
en el MSCPAUSEOFF del juego, con RMS/pico equivalentes.
Siguen stub, declarados, CDCSETMODE y R-W/CD+G: sin causa
probada no se tocan.

### Rendimiento 32X: candidato medido pero descartado en esta ronda

Había un candidato de rendimiento 32X (línea de fetch caliente
por CPU, bandera «puede haber IRQ», avance en bloque de
temporizadores PWM/FRT y tabla por índice de paleta en el
compuesto) medido en la máquina compartida con mejoras del
1,9 % al 11,7 % según título (Darxide 21,74 → 19,20 ms
CPU/fotograma en ese segmento). **No entra en la 1.89**: al
completar la regresión de 9 títulos base/parche, Virtua
Fighter salió idéntico en hash de pantalla y RMS pero con el
sha del estado final distinto, y un candidato de rendimiento
solo entra si hash, RMS y estado son idénticos en los nueve.
Queda declarado y para una ronda propia que localice qué
campo del estado se mueve; el `mars.c` de la 1.89 es byte a
byte el de la 1.88. No se declaran fps en Windows/iPhone sin
la medida de Efren.

### Regresiones de la 1.89 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.88 (incluidos
Virtua Racing SVP USA/EUR y Streets of Rage 2 RMS 608,6).
32X 9/9 idénticos a la 1.88 en hash, RMS y estado (el
`mars.c` no cambió: candidato de rendimiento descartado,
arriba). Discriminantes sobre lo integrado: MSCSEEK1 6/6
igual que el parche del frente, disco en zip/7z web en
Chromium móvil exacto al parche (5 casos + cambio de disco,
controles idénticos) y escritorio 5 casos + cambio de disco
con controles idénticos, Coffee Crisis nb=71680 sin errores
en Chromium móvil 390×844, captura inspeccionada. Mega-CD
corto (Sonic CD, Fahrenheit, Surgical Strike Mega-CD 32X):
33/33 PNG/WAV idénticos a la regresión del frente. Batería
Mega-CD de 28 de cierre sobre la 1.89: 28/28 exit 0; frente
a la 1.88, PNG 408/410, WAV 26/28, `.brm` 5/5, estados
`.bin` 2/2 y logs normalizados 26/28 idénticos. Las únicas
diferencias son el efecto buscado en Final Fight CD Europa
y Japón: la captura de f600 difiere solo en la fase de la
animación del mapa (inspeccionadas, sin corrupción, y f900
en adelante reconverge idéntico) y el WAV en el arranque de
la música en el cue del juego (Europa 7,562 → 7,274 s, RMS
1274,7 → 1278,6, mismo pico), con sus logs reflejando la
posición CD-DA adelantada.

Sin cambio de formato ni tamaño de estado en ningún sistema;
los estados anteriores cargan igual (salvo el aviso ya
conocido de estados Mega-CD guardados por la 1.85, que
siguen incompatibles; la partida `.brm`/SRAM no se ve
afectada). Límites sin cambio: Mega-CD HLE parcial
(CDCSETMODE y R-W/CD+G siguen stub), `.rar` sin ruta limpia,
sin promesa de 100 % de ningún fullset y pendiente el
veredicto de Efren en Windows/iPhone (Darxide, disco en
zip/7z, audio/fullscreen web).

## Novedades de la 1.88

Paquete grande agrupado a petición de Efren (menos versiones
micro): rendimiento 32X/Darxide, web/input/timing y cierre de
ejes en una sola entrega, con la batería Mega-CD de 28 casos
repetida sobre la 1.87 y otra de cierre sobre esta 1.88. Solo
causa probada y discriminante propio base/parche; sin código
de otros emuladores, sin parches por juego y con el diseño
retro intacto. La web recompila el mismo núcleo a
WebAssembly y su plantilla lleva los dos arreglos web de
abajo. La 1.83 a la 1.86 constan subidas a GitHub y Pages
sirve la 1.86; la subida de la 1.87 quedó aprobada y la
1.88 es entrega local pendiente de aprobación fresca.

![Web 1.88 en Chromium móvil](md2win_1.88_web_movil.png)

### Batería Mega-CD de 28 sobre la 1.87: sin regresión

La batería completa sobre la 1.87 salió 28/28 exit 0 con
PNG 410/410, WAV 28/28, `.brm` 5/5, logs normalizados
28/28 y estados `.bin` 2/2 idénticos byte a byte a la 1.86
(y a la 1.85 salvo los 7 bytes de layout ya declarados de
los estados guardados por la 1.85, que siguen
incompatibles; la partida `.brm`/SRAM no se ve afectada).
El fader y el WDT de la 1.87 no alteran ninguna salida de
la batería, incluidos los Mega-CD 32X.

### Rendimiento 32X: Darxide y compañía, mismo resultado

Optimización exacta del SH-2, sin cambio de semántica ni de
timing observable: espejo por entrada de la última vía de
caché (fetch y datos alternando ya no caen al bucle de tags),
salto del touch de edades cuando ya están saturadas, caché
de escaneo de interrupciones por generación en
`take_interrupt` (si nada cambió desde un escaneo sin
entrega no se reescanea; la latencia de IRQ no cambia ni un
paso) y prólogo de paso perezoso. El candidato agresivo de
salto por presupuesto rechazado en la 1.80 no se reintentó.

Medido en la máquina compartida saturada (cifras relativas,
no del equipo de Efren; segmento de gameplay repetido desde
el mismo estado, A/B entrelazado, mediana): Darxide PAL
24,86 → 20,66 ms CPU/fotograma (−16,9 %; ruta larga de
7200 fotogramas 25,16 → 21,06), Tempo 17,96 → 13,95
(−22,3 %), Knuckles Chaotix 21,95 → 17,51 (−20,2 %),
Virtua Racing Deluxe 18,80 → 15,32 (−18,5 %) y Doom
Resurrection 23,22 → 18,64 (−19,7 %). Darxide sigue sobre
el presupuesto PAL de 20 ms/fotograma en gameplay tardío
en esa máquina: no se declaran fps en Windows/iPhone sin
la medida de Efren. Regresión de 9 títulos 32X idéntica en
hash, RMS y estado base/parche, y segmentos de los cinco
títulos medidos y Darxide 7200 también idénticos.

### Web: ritmo de hardware en todos los sistemas

La web iba a 60/50 Hz exactos en Mega Drive, 32X y Mega-CD
(SMS/Game Gear ya usaban 59,92/49,70): 0,13 % rápido en
NTSC y 0,60 % en PAL, y el audio producido por fotograma
superaba al consumido, con lo que la cola del worklet
crecía hasta su tope (unas 31 s en PAL) y luego descartaba
muestras con latencia creciente. Es el mismo defecto
arreglado en escritorio en la 1.81 que no había llegado a
la web. Ahora todos los sistemas van a 59,92/49,70 Hz.
Discriminante en Chromium móvil con timestamps sintéticos
de 60 s: NTSC 3599 → 3595 fotogramas y PAL 3000 → 2982,
los esperados. Además, la tecla Y pulsaba a la vez Z del
jugador 2 y B del jugador 3 (único solape de teclado); B
del jugador 3 pasa a G y la ayuda dice T/G.

### 32X: la petición de interrupción FRT es por nivel

El manual SH7604 (§11.2.4/§11.5) habilita la petición FRT
cuando el flag de FTCSR está a 1: es la AND flag+enable,
con prioridad ICI > OCI > OVI. Hasta la 1.87 solo se
encolaba en el flanco del match/overflow, e ICI no se
encolaba nunca: habilitar TIER con el flag ya puesto, subir
el nivel IPRB desde 0 o volver del handler sin limpiar el
flag no generaba interrupción hasta el siguiente match.
SCI ya reevaluaba por nivel; FRT era la excepción.
Discriminante sin ROMs: 15/27 en la 1.87, 27/27 en la
1.88. Sin campos nuevos ni cambio de formato de estado.

### SMS/Game Gear: la NMI anidada mataba las IRQ

Al aceptar una NMI, el Z80 pone IFF1=0 y deja IFF2 sin
cambio; RETN copia IFF2 a IFF1. El código copiaba IFF1
sobre IFF2 al aceptar, invisible fuera de un handler, pero
en una segunda NMI dentro del handler (segunda pausa SMS
antes del RETN, o NMI serie Game Gear dentro del suyo)
pisaba el valor guardado y los RETN restauraban IFF1=0: el
juego perdía las IRQ de frame/línea para siempre.
Discriminante con ROM SMS propia: base 3/4 (el caso
anidado sin IRQ de frame), parche 4/4, controles
idénticos. Sin cambio de formato ni tamaño de estado.

### Z80: R no incrementaba en el acknowledge de INT/NMI

El acknowledge de INT es un ciclo M1 especial con su
refresco y el de NMI un fetch ficticio: en ambos R
incrementa. No se hacía, así que todo `LD A,R` en un
handler leía 1 menos por interrupción y los drivers que
usan R como semilla aleatoria divergían en cada IRQ
(Mega Drive: VINT al Z80 cada fotograma; SMS/Game Gear:
frame/línea y pausa). Discriminantes: caja blanca INT
9/13 → 13/13 y ROM SMS de pausa con +1 exacto por NMI.
Efecto buscado visible en regresión: Columns Game Gear
cambia hash/RMS (lee R como semilla; mismo tamaño de
pantalla, determinista), y los estados finales de Primal
Rage y Knuckles Chaotix 32X difieren en el sha por el
valor de R, con hash de pantalla y RMS idénticos.

### Regresiones de la 1.88 en harness

Autoprueba OK. MD12 12/12 idéntico a la 1.87 (incluidos
Virtua Racing SVP USA/EUR y Streets of Rage 2 RMS 608,6).
32X 9/9 idénticos en hash y RMS a la 1.87 y 7/9 en estado
(Primal Rage y Chaotix, por R, arriba). Muestra SMS/Game
Gear con pausa y estado ida/vuelta: 3/4 idénticos y
Columns como se declara. Discriminantes sobre lo
integrado: NMI 4/4, FRT 27/27, R 13/13 y +1 por NMI, web
ritmo/teclas exactos y Coffee Crisis nb=71680 sin errores
en Chromium móvil, captura inspeccionada. Batería Mega-CD
de 28 de cierre sobre la 1.88: 28/28 exit 0, PNG 410/410,
WAV 28/28, `.brm` 5/5 y logs 28/28 idénticos a la 1.87 y
la 1.86; la única diferencia en 473 archivos es 1 byte de
un estado `.bin`, el registro `r` del Z80 (29 → 113, las
IRQ aceptadas hasta ese fotograma), efecto esperado del
arreglo de R, sin cambio de layout ni tamaño. Sin cambio de
formato ni tamaño de estado en ningún sistema; los estados
anteriores cargan igual (salvo el aviso ya conocido de
estados Mega-CD guardados por la 1.85). Límites sin
cambio: Mega-CD HLE parcial (CDCSETMODE y R-W/CD+G siguen
stub), reset de chip WDT RSTE=1 sin modelar, `.rar` sin
ruta limpia, sin promesa de 100 % de ningún fullset y
pendiente el veredicto de Efren en Windows/iPhone
(Darxide, audio/fullscreen web).


## Novedades de la 1.87

Ronda de comparación tras la 1.86 en dos frentes, más la
batería Mega-CD de 28 casos repetida sobre la 1.86. Solo
causa probada y discriminante propio base/parche; sin
código de otros emuladores, sin parches por juego y con
el diseño retro intacto. La web recompila el mismo núcleo
a WebAssembly; su plantilla no cambia. La 1.82 consta
subida a GitHub; la 1.83, la 1.84, la 1.85 y la 1.86 no,
y la 1.87 tampoco: entrega local pendiente de aprobación
fresca (Pages sigue sirviendo la 1.81).

![Web 1.87 en Chromium móvil](md2win_1.87_web_movil.png)

### Batería Mega-CD de 28 sobre la 1.86: sin regresión

La batería completa sobre la 1.86 salió 28/28 exit 0 con
PNG 410/410, WAV 28/28 y `.brm` 5/5 idénticos byte a byte
a la 1.85 y a la 1.84. Los dos estados `.bin` difieren de
la 1.85 en exactamente 7 bytes cada uno y son byte a byte
los de la 1.84: el layout restaurado en la 1.86 queda
confirmado también en la batería entera, no solo en la
carga cruzada. Sigue vigente el aviso: un estado Mega-CD
guardado con la 1.85 no es compatible con la 1.86/1.87 ni
con la 1.84 (puede congelar sin error); la partida
`.brm`/SRAM no se ve afectada.

### 32X: el watchdog SH-2 con RSTE=0 no se reseteaba por dentro

En cada SH-2, el WDT en modo watchdog al desbordar pone
WOVF; si RSTE=0 el manual SH7604 (§12.2.3/§12.4.5) dice
que el chip no se resetea, pero WTCNT y WTCSR sí se
resetean dentro del WDT a sus valores iniciales
(`$00`/`$18`, TME=0, conteo parado). Hasta la 1.86 esa
rama no hacía nada —el watchdog seguía contando con su
configuración intacta— y solo la rama RSTE=1 tocaba
WTCSR, al revés del manual. Además, OVF y WOVF solo se
limpian escribiendo 0 tras haberlos leído a 1
(§12.2.2/§12.2.3); hasta la 1.86 cualquier escritura
válida los limpiaba sin leer, así que un handler que
limpiaba «a ciegas» perdía el flag sin haberlo visto.

Ahora la rama RSTE=0 resetea el WDT y para el conteo en
el mismo tick, y la limpieza de OVF/WOVF exige la lectura
previa a 1 (escribir 1 ni pone ni limpia). Discriminante
sin ROMs contra el manual: 28/41 en la 1.86, 41/41 en la
1.87, controles (WDT intervalo, IPRA, SCI, FRT)
idénticos. En la regresión de 9 juegos el defecto se
ejercita en un juego real: Star Wars Arcade retenía OVF
sin leer y su estado difiere en 1 byte (`wtcsr` del slave
`$18`→`$98`), con hash y RMS idénticos. Sin cambio de
formato ni de tamaño de estado; los estados anteriores
cargan igual. Límites declarados: el reset de chip
completo de RSTE=1 sigue sin modelar (aproximación
declarada, como antes), WDTOVF externo/standby fuera, y
la fase del divisor vuelve a 0 en el reset por precedente
del TME.

### Mega-CD: fijar el volumen master cancelaba el fade en curso

FDRSET (`$0085`) con bit15 fija el volumen master y sin
bit15 el volumen del fader; son ganancias independientes
(la ganancia aplicada es vol×master/`$400`, con palabras
separadas en CDBSTAT) y FDRCHG mueve el vol hacia su
objetivo a 75 pasos/s. Hasta la 1.86 una línea común al
final de FDRSET igualaba el objetivo al vol actual, así
que fijar el master en pleno fade lo cancelaba en
silencio: la música se quedaba clavada donde estuviera.

Ahora fijar el master no toca el fade; fijar el vol
directamente sí lo cancela, como antes (control que el
parche no mueve). Discriminante sintético: 4/6 en la
1.86 (fade de subida clavado en 0 y de bajada en `$400`
tras fijar master), 6/6 en la 1.87. Sin campos nuevos ni
cambio de estado. Límites que quedan: FDRCHG con speed=0
sigue con paso 1 (el manual leído no cierra si 0 es
«hold» o mínimo) y CDCSETMODE y R-W/CD+G siguen stub
declarado.

### Regresiones de la 1.87 en harness

- Batería Mega-CD de 28 sobre la 1.86: 28/28 exit 0, PNG
  410/410, WAV 28/28, `.brm` 5/5 y logs 28/28 idénticos
  a la 1.85 y la 1.84; estados byte a byte los de la
  1.84. No repetida entera sobre la 1.87; la sustituyen
  el corto y los discriminantes de abajo.
- Mega Drive 12 casos: 12/12 idénticos a la 1.86 en
  píxeles, hash y RMS.
- 32X, 9 juegos de control a 1800 fotogramas: 9/9
  idénticos a la 1.86 en hash y RMS; 8/9 en estado, con
  la única diferencia de 1 byte en Star Wars Arcade
  explicada arriba (OVF retenido como manda el manual).
- Mega-CD corto (Sonic CD opening, Fahrenheit, Surgical
  Strike Mega-CD 32X): 33/33 PNG/WAV y 3/3 logs idénticos
  a la referencia con el arreglo del fader sobre la 1.86.
- Discriminantes reejecutados sobre lo integrado: WDT
  41/41 y fader 6/6. Autoprueba de escritorio OK; web en
  Chromium móvil 390×844 con Coffee Crisis, imagen
  completa y 0 errores.

### Límites honestos

- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (R-W/CD+G, Q modo 2/3 y CDCSETMODE siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- El reset de chip del WDT con RSTE=1 sigue sin modelar;
  solo se ha cerrado la rama RSTE=0 y la limpieza de
  flags tras lectura.
- Los estados Mega-CD guardados con la 1.85 no cargan
  bien en la 1.87 (ver aviso arriba); los de la 1.84, la
  1.86 y la 1.87 comparten layout.
- Pendientes el veredicto de Efren en su Windows/iPhone de
  las versiones recientes (incluido el rendimiento
  Darxide); no se declaran fps sin su medida.

## Novedades de la 1.86

Ronda de comparación tras la 1.85 en dos frentes, más la
corrección de un defecto de estados que la batería Mega-CD
de 28 casos sobre la 1.85 destapó. Solo causa probada y
discriminante propio base/parche; sin código de otros
emuladores, sin parches por juego y con el diseño retro
intacto. La web recompila el mismo núcleo a WebAssembly;
su plantilla no cambia. La 1.82 consta subida a GitHub; la
1.83, la 1.84 y la 1.85 no, y la 1.86 tampoco: entrega local
pendiente de aprobación fresca (Pages sigue sirviendo la
1.81).

![Web 1.86 en Chromium móvil](md2win_1.86_web_movil.png)

### Estados Mega-CD: la 1.85 desplazó campos; la 1.86 vuelve al layout de la 1.84

La batería de 28 sobre la 1.85 salió 28/28 exit 0 con PNG
410/410, WAV 28/28 y `.brm` 5/5 idénticos byte a byte a la
1.84, pero los 2 estados `.bin` diferían en 7 bytes: el
modo de subcode (`scd_mode`) de la 1.85 se puso donde se
creía que había un byte de relleno antes de `cdc_dma_addr`
y ahí no lo había, así que `cdc_dma_addr` y los campos
siguientes hasta `waiting_vsync` quedaron desplazados
+4 bytes dentro del estado (el tamaño total no cambió, y
por eso un estado de la 1.84 cargado en la 1.85 —y al
revés— se aceptaba sin error y el juego se congelaba,
medido en la ruta Road Avenger de la batería).

La 1.86 mueve `scd_mode` a un relleno real: el primer
byte de los 3 que en la 1.84 quedaban tras `irq_mask`
antes de `irq_pending`. Verificado por `offsetof` campo a
campo: **ningún campo cambia de offset respecto a la
1.84** (`sizeof(MCD)` sigue 1015224) y un estado de la
1.84 carga con el subcode parado. Probado en la misma
ruta de la batería, en las dos direcciones: estado
generado por la 1.84 cargado en la 1.86 y estado generado
por la 1.86 cargado en la 1.84 dan los 12 PNG y el WAV
idénticos a la salida de la batería (13/13 en cada
dirección); el estado que genera la 1.86 en esa ruta es
además byte a byte el de la 1.84.

**Aviso:** un estado Mega-CD (o Mega-CD 32X) guardado con
la 1.85 lleva el layout desplazado y **no es compatible**
con la 1.86 ni con la 1.84: cargarlo puede congelar el
juego sin mensaje de error, porque tamaño y cabecera
coinciden. Si guardaste algo con la 1.85, vuelve a guardar
desde la 1.86 (la partida `.brm`/SRAM no se ve afectada).
Los estados Mega Drive, SMS/Game Gear y 32X sin Mega-CD
no cambian.

### 32X: los niveles IPRA de DMAC y DIVU estaban cruzados

En cada SH-2, el registro IPRA reparte los niveles de
interrupción internas por nibbles (manual SH7604 §5.3.1):
bits 15-12 DIVU, bits 11-8 DMAC (común a los dos canales),
bits 7-4 WDT y bits 3-0 reservados. Hasta la 1.85 el fin
de DMA del canal 0 tomaba el nivel DIVU y el overflow de
la división tomaba el nibble reservado, casi siempre 0:
un juego que programaba IPRA como manda el manual
recibía la IRQ de DMA0 al nivel equivocado —o no la
recibía si dejaba DIVU a 0— y nunca recibía la de overflow
de división. El canal 1, WDT y SCI/FRT (IPRB) ya eran
correctos.

Ahora DMA0 y DMA1 usan el campo DMAC y DIVU el suyo.
Discriminante sin ROMs contra el manual: 14/21 en la
1.85, 21/21 en la 1.86, con los controles (DMA1, WDT,
SCI, FRT, relectura de IPRA) idénticos. Sin cambio de
formato ni de tamaño de estado. Auditados sin parche en
esta ronda, declarados: el reset del WDT y su limpieza
de flags sin lectura previa, la fase TDRE del SCI y
FER/PER sin generar, la IRQ ICI del FRT sin encolar (en
32X no hay pin FTI) y DRCR≠0 del DMAC sin modelar.

### Mega-CD: DRVINIT con bit7 reproduce la primera pista (autoplay)

DRVINIT recibe en a0 la tabla `startTNO`/`endTNO`
(normalmente `$01`/`$FF`) y el manual BIOS v2.00 dice que
si el bit 7 de `startTNO` está puesto, la primera canción
se reproduce automáticamente tras leer el TOC. Hasta la
1.85 la tabla ni se leía: siempre pausa al principio, así
que un reproductor CD o homebrew que pedía autoplay con
`$81`/`$82` nunca sonaba.

Ahora, con bit 7, se reproduce la pista `startTNO & $7F`
por el mismo camino de play ya probado; sin bit 7 el
comportamiento es el de la 1.85 exacto, y una pista
inexistente queda en pausa sin inventar semántica.
Discriminante sintético: 2/5 en la 1.85, 5/5 en la 1.86.
Límites declarados que quedan: el rango start/end no
restringe CDBTOCREAD (el TOC completo ya está registrado
por el front-end) y la pausa de 2 s tras leer el TOC no
se modela (HLE síncrono). SCDREAD (R-W/CD+G), los Q modo
2/3 y CDCSETMODE siguen stub declarado, como en la 1.85.

### Regresiones de la 1.86 en harness

- Batería Mega-CD de 28 sobre la 1.85: 28/28 exit 0, PNG
  410/410, WAV 28/28 y `.brm` 5/5 idénticos byte a byte a
  la 1.84 (es la que destapó el desplazamiento de estado
  corregido arriba). No repetida entera sobre la 1.86; la
  sustituyen el corto y la carga cruzada de abajo.
- Mega Drive 12 casos: 12/12 idénticos a la 1.85 en
  píxeles, hash y RMS.
- 32X, 9 juegos de control a 1800 fotogramas: 9/9
  idénticos a la 1.85 en hash, RMS y estado.
- Mega-CD corto (Sonic CD opening, Fahrenheit, Surgical
  Strike Mega-CD 32X): 33/33 PNG/WAV y 3/3 logs idénticos
  a la referencia con DRVINIT sobre la 1.85; ningún caso
  usa autoplay, el efecto queda en el discriminante.
- Carga cruzada de estados 1.84↔1.86 (Road Avenger):
  13/13 PNG/WAV idénticos en cada dirección, sin el
  congelamiento de la 1.85.
- Discriminantes reejecutados sobre lo integrado: IPRA
  21/21, DRVINIT 5/5, subcode PQ 12/12 y FRT TEMP 48/48.
  Autoprueba de escritorio OK; web en Chromium móvil
  390×844 con Coffee Crisis, imagen completa y 0 errores.

### Límites honestos

- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (R-W/CD+G, Q modo 2/3 y CDCSETMODE siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- Los estados Mega-CD guardados con la 1.85 no cargan
  bien en la 1.86 (ver aviso arriba); los de la 1.84 y
  anteriores con ese layout sí, probado ida y vuelta.
- Pendientes el veredicto de Efren en su Windows/iPhone de
  las versiones recientes (incluido el rendimiento
  Darxide); no se declaran fps sin su medida.

## Novedades de la 1.85

Ronda de comparación tras la 1.84 en dos frentes, solo con
causa probada y discriminante propio base/parche; sin código
de otros emuladores, sin parches por juego y con el diseño
retro intacto. La web recompila el mismo núcleo a
WebAssembly; su plantilla no cambia. La batería Mega-CD de
28 casos se completó sobre la 1.84 (28/28, contenido
idéntico byte a byte al de la 1.83); en esta ronda no se
repite entera y abajo consta qué regresión la sustituye.
La 1.82 consta subida a GitHub; la 1.83 y la 1.84 no, y la
1.85 tampoco: entrega local pendiente de aprobación fresca
(Pages sigue sirviendo la 1.81).

![Web 1.85 en Chromium móvil](md2win_1.85_web_movil.png)

### 32X: el enganche TEMP del FRT y la limpieza de flags

El temporizador FRT de cada SH-2 tiene registros de 16 bits
(FRC, OCRA, OCRB, ICR) sobre un bus de 8: el manual SH7604
manda que escribir el byte alto solo cargue el registro
TEMP compartido y que el registro se escriba al escribir el
byte bajo combinado con TEMP; leer el alto de FRC/ICR
engancha el bajo en TEMP. Hasta la 1.84 no existía TEMP:
escribir solo el alto ya movía el registro (un match
intermedio que en hardware no existe) y leer el bajo
devolvía el valor actual, no el enganchado. Además los
flags FTCSR (ICF/OCFA/OCFB/OVF) se limpiaban escribiendo 0
sin haberlos leído antes a 1, como exige el manual.

Ahora TEMP existe y es único compartido, OCRA/OCRB leen
directo sin tocarlo, FTCSR solo limpia lo leído a 1 y sus
bits reservados leen 0. Discriminante sin ROMs contra el
manual: 29/48 en la 1.84, 48/48 en la 1.85, y el
discriminante de la 1.84 sigue 25/25. Sin cambio de formato
ni de tamaño de estado: un estado anterior carga con TEMP
y el armado de flags a 0. Quedan declarados los contenciones
de ciclo del FRT y los pines FTOA/FTOB/FTI sin conexión en
32X, sin mezclarlos en este parche.

### Mega-CD: subcode PQ (SCDPQ/SCDPQL) sintetizado

Las rutinas SCDPQ/SCDPQL de la BIOS devolvían siempre
carry=1 y SCDINIT/SCDSTART/SCDSTOP no guardaban nada,
aunque el manual BIOS documenta SCDSTART con modo (1=R-W,
2=PQ, 3=PQ+R-W) y SCDPQ entregando el canal Q de 12 bytes
con carry OK/NULL, y el HLE conoce el TOC y la posición.
Un juego que sondea el Q para saber pista/tiempo recibía
siempre «sin datos».

Ahora el modo se guarda (en un byte de relleno: el tamaño
de estado no cambia y un estado viejo carga parado) y el Q
modo 1 se sintetiza desde la posición: bit de datos en el
control, pista/índice en BCD, tiempo relativo desde el
INDEX01 (en pregap, INDEX=0 con cuenta atrás), tiempo
absoluto, pista `$AA` en lead-out y CRC CCITT invertido.
Sin PQ arrancado sigue carry=1 sin tocar el buffer, como
antes. Discriminante sintético: 5/12 en la 1.84, 12/12 en
la 1.85, incluidos los Q exactos de audio, pregap, datos y
lead-out y la supervivencia del modo a guardar/cargar.
SCDREAD (R-W/CD+G) y los Q modo 2/3 siguen stub declarado:
las imágenes cue/bin/iso no traen subcode. CDCSETMODE
también sigue stub: no está en el manual BIOS v2.00 y el
parámetro que le pasan los juegos instrumentados no es
coherente entre ellos, así que no se inventa su semántica.

### Regresiones de la 1.85 en harness

- Batería Mega-CD de 28 sobre la 1.84: 28/28 exit 0, PNG
  410/410, WAV 28/28 y `.brm` 5/5 idénticos byte a byte a
  la 1.83. No repetida sobre la 1.85 en esta ronda; los dos
  frentes traen su regresión acotada idéntica (abajo).
- Mega Drive 12 casos: 12/12 idénticos a la 1.84 en
  píxeles, hash y RMS.
- 32X, 9 juegos de control a 1800 fotogramas: 9/9
  idénticos a la 1.84 en hash, RMS y estado.
- Mega-CD corto base/parche (Sonic CD opening, Fahrenheit,
  Surgical Strike Mega-CD 32X): 33/33 PNG/WAV idénticos.
- Discriminantes reejecutados sobre lo integrado: FRT
  48/48 y subcode 12/12. Autoprueba de escritorio OK; web
  en Chromium móvil 390×844 con Coffee Crisis, imagen
  completa y 0 errores.

### Límites honestos

- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (R-W/CD+G, Q modo 2/3 y CDCSETMODE siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- Pendientes el veredicto de Efren en su Windows/iPhone de
  las versiones recientes (incluido el rendimiento
  Darxide); no se declaran fps sin su medida.

## Novedades de la 1.84

Ronda de comparación tras la 1.83 en dos frentes, solo con
causa probada y discriminante propio base/parche; sin código
de otros emuladores, sin parches por juego y con el diseño
retro intacto. La web recompila el mismo núcleo a
WebAssembly y su plantilla lleva el espejo del frente de
formatos. La batería Mega-CD de 28 casos se completó sobre
la 1.83 (28/28, contenido idéntico al de la 1.82); en esta
ronda no se repite entera y abajo consta qué regresión la
sustituye en cada frente. Ni la 1.82 ni la 1.83 constan
subidas a GitHub/Pages, y la 1.84 tampoco: entrega local
pendiente de aprobación fresca.

![Web 1.84 en Chromium móvil](md2win_1.84_web_movil.png)

### 32X: el segundo comparador del FRT (OCRB) ya existe

El temporizador FRT de cada SH-2 tiene dos registros de
comparación, OCRA y OCRB, que comparten dirección
(`$FFFFFE14/15`); el bit OCRS de TOCR selecciona cuál se
accede. Hasta la 1.83 solo existía uno: escribir OCRB
pisaba OCRA (el periodo que el juego ya había fijado), el
flag OCFB nunca se ponía y la interrupción OCIB nunca se
pedía aunque el juego la habilitara. No era teórico:
Knuckles' Chaotix programa OCRB=1 en el master y esa
escritura caía sobre OCRA. Además ICR, de solo lectura en
hardware, aceptaba escrituras.

Ahora OCRB vive en su propio campo, el match FRC==OCRB
pone OCFB y con OCIBE pide la interrupción OCI (mismo
vector que OCIA), e ICR es de solo lectura. Discriminante
sin ROMs contra el manual SH7604: 14/25 en la 1.83,
25/25 en la 1.84. Sin cambio de formato ni de tamaño de
estado: un estado de la 1.83 o anterior carga con OCRB=0.
Quedan declarados como siguiente hueco del mismo registro
el enganche TEMP de 16 bits y la limpieza de flags FTCSR
solo tras leerlos a 1, sin mezclarlos en este parche.

### Mega-CD: cue con pistas WAVE y POSTGAP de verdad

El parser `.cue` ignoraba el tipo del `FILE` y el comando
`POSTGAP`, en escritorio y en web:

- **`FILE "audio.wav" WAVE`** (el clásico iso+wav por
  pistas) se leía como binario crudo desde el byte 0: el
  primer sector de audio empezaba por la cabecera `RIFF`
  y todo el audio iba desplazado. Ahora se localiza el
  chunk `data` del WAVE PCM de CD (44,1 kHz, 16 bits,
  estéreo) y el PCM sale exacto. Un `FILE ... MP3` o un
  WAVE que no es de CD (p. ej. 22050 Hz) se rechaza con
  mensaje claro y conversión sugerida, en vez de sonar
  a basura o deformado.
- **`POSTGAP`** no generaba el silencio: la pista
  siguiente empezaba justo al final de la anterior. Ahora
  el hueco existe y se lee como silencio. Ojo con la
  trampa de las hojas cue clásicas de Mega-CD, que
  describen el mismo hueco de 2 s dos veces (`POSTGAP`
  en la pista de datos y `PREGAP` en la primera de
  audio): solo se cuenta el exceso del POSTGAP sobre el
  PREGAP siguiente, así que esos discos quedan con un
  solo hueco, idénticos a como cargaban hasta hoy.
- **`PREGAP` en el mismo fichero** dejaba la pista con
  0 frames (invisible en el TOC); ahora la pista existe
  con su muestra exacta.

Uso: en escritorio, el `.cue` y sus `.bin`/`.wav` en la
misma carpeta, como hasta ahora; en web, elige el `.cue`
y sus ficheros a la vez. La identidad de disco de los
discos actuales no cambia (5 cue/bin locales reales
idénticos base/parche en pistas, identidad y hash de
sectores), así que estados y `.brm` siguen casando.

### Regresiones de la 1.84 en harness

- Mega Drive 12 casos (Coffee, Cyborg, College, B.O.B.,
  Action 52, Chakan, Bubble NTSC/PAL, Darius, Virtua
  Racing USA/EUR con SVP, Streets of Rage 2): 12/12
  idénticos a la 1.83 en píxeles, hash y RMS.
- 32X, 9 juegos de control a 1800 fotogramas: 9/9
  idénticos a la 1.83 en hash y RMS, Chaotix incluido.
- Discriminantes reejecutados sobre lo integrado: FRT
  25/25; cue escritorio y web `ok=true`, idénticos a los
  del parche. Autoprueba de escritorio OK; web en
  Chromium móvil 390×844 con Coffee Crisis, imagen
  completa y 0 errores.
- La batería Mega-CD de 28 no se repite en esta ronda:
  consta completa sobre la 1.83 (28/28, idéntica a la
  1.82) y los dos frentes no tocan ese camino salvo el
  parser cue, cuya identidad de disco para los discos
  actuales queda probada idéntica arriba. Declarado, no
  disimulado.

### Límites honestos

- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (p. ej. CDCSETMODE y subcode/CD+G siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- WAVE solo PCM de CD: MP3/FLAC/AIFF en un cue se
  rechazan con mensaje; una copia iso+mp3 sigue sin
  cargar hasta convertirla a `.wav` PCM o `.bin`. RF64 y
  WAVE con `data` antes de `fmt` no están soportados.
- Pendientes el veredicto de Efren en su Windows/iPhone de
  las versiones recientes (incluidos un cue+wav real y el
  rendimiento Darxide); no se declaran fps sin su medida.

## Novedades de la 1.83

Ronda de comparación tras la 1.82 que cierra la familia de
defectos declarada en ella: el saneo de estados dañados cubría
el camino Mega Drive, pero los sub-estados de Master System/
Game Gear, 32X, Mega-CD (también Mega-CD 32X) y SVP se copiaban
tal cual. Solo hallazgos con causa probada y discriminante
propio base/parche; sin código de otros emuladores, sin
parches por juego y con el diseño retro intacto. La web
recompila el mismo núcleo a WebAssembly; su plantilla no cambia.

![Web 1.83 en Chromium móvil](md2win_1.83_web_movil.png)

### Estados dañados: ningún sistema tumba el programa

Un estado con la cabecera intacta pero escalares internos
dañados (slot restaurado de una copia, estado web en
IndexedDB sin CRC, fichero manipulado) podía dar segfault,
división por cero, cuelgue o congelación de segundos en los
cuatro sub-estados que faltaban:

- **Master System / Game Gear**: la identidad del payload
  (sistema, PAL, mapper, especial, modo SMS) se copiaba tal
  cual y podía cambiar el framebuffer 256×192↔160×144, el
  timing o convertir la SRAM de 32 KB en EEPROM de 128 B;
  `irq_hold` enorme suprimía la IRQ para siempre; dobles FM
  imposibles (`1e308`) daban NaN en el audio; el deadline del
  link Game Gear podía dejar el TX ocupado para siempre.
  Ahora la identidad se restaura de la sesión actual (en un
  estado legítimo ya coincide) y el resto se sanea a su rango.
- **SVP**: el puntero de pila del DSP (`sp`) se usaba como
  índice antes del módulo: `sp=±50000000` era segfault y en
  Virtua Racing un `sp` dañado corrompía memoria.
- **32X**: `cpu.id`, `fb_display`, `irq_n`, FIFO DREQ/PWM
  dañados eran segfault en la propia carga; `credit` o
  `dma_tcr` enormes colgaban; temporizadores PWM/FRT/WDT
  enormes congelaban segundos. Fuzz de 50 casos: 9 fallos en
  la 1.82, 0 en la 1.83.
- **Mega-CD / Mega-CD 32X**: cola CDC, posición/phase CD-DA,
  banco PCM, fader, IRQ pendiente del sub-CPU, dirección DMA
  CDC, crédito del sub y retardos ASIC/seek dañados daban
  lecturas fuera de rango, desbordes o cuelgues (16 de 26
  discriminantes en la 1.82, 26/26 limpios en la 1.83; fuzz
  de la cola escalar 3/60 → 0/60). De paso, el contador de
  traza desbordaba `int` tras ~29 minutos de juego legítimo.

Sin cambio de formato ni de tamaño en ningún sistema: un
estado legítimo no cambia ni un bit (controles y regresiones
idénticos, extremos legítimos comprobados sin clamp: crédito
negativo, `dma_tcr=0` = 16M, fader `$FFFF`, FIFO llenas). Un
estado dañado carga saneado; no se promete que la partida
resultante sea jugable, solo que no cae ni se cuelga.

### Límites honestos

- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (p. ej. CDCSETMODE y subcode/CD+G siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- Pendientes el veredicto de Efren en su Windows/iPhone de las
  versiones recientes (incluido cargar estados de versiones
  anteriores y el rendimiento Darxide); no se declaran fps
  sin su medida.

## Novedades de la 1.82

Ronda de comparación tras la 1.81 en tres frentes (formatos/
guardado, opciones/estabilidad y Mega-CD HLE en profundidad).
Solo hallazgos con causa probada y discriminante propio; sin
código de otros emuladores (documentación pública de hardware
y del manual BIOS Mega-CD solo como referencia de semántica),
sin parches por juego y con el diseño retro intacto. La web
recompila el mismo núcleo a WebAssembly; su plantilla no cambia.

![Web 1.82 en Chromium móvil](md2win_1.82_web_movil.png)

### Escritorio: los estados de versiones anteriores vuelven a cargar

El escritorio rechazaba cualquier estado cuyo hash de fuentes
del núcleo no coincidiera con el actual, y ese hash cambia con
cualquier retoque aunque el formato de estado no cambie:
ningún estado de la versión anterior cargaba nunca en
escritorio, en contradicción con la compatibilidad declarada
y con la web, que deja decidir al núcleo. Ahora la clave de
fuentes del envoltorio es solo informativa y quien decide es
el núcleo (magic/versión/sistema/tamaño de payload/identidad
de ROM), más el sha de ROM y la identidad de disco del
envoltorio. Probado: un estado real de la 1.80 y otro de la
1.81 cargan en la 1.82 con el hash de estado idéntico; otra
ROM, payload corrupto y envoltorio truncado siguen
rechazándose. Sin cambio de formato ni migración. Ojo a la
dirección contraria: una 1.81 sin este arreglo seguirá
rechazando estados guardados por la 1.82, igual que hoy
rechaza los de la 1.80; y las rupturas declaradas (anteriores
a la 1.65, 32X ≤1.68) las sigue imponiendo el núcleo.

### Datos dañados: sanear o rechazar, no tumbar el programa

Tres defectos de la misma familia, probados con
discriminantes base/parche:

- **Estado dañado (núcleo, camino Mega Drive)**: los escalares
  internos del payload se copiaban tal cual y varios indexan,
  dividen o acotan bucles; un slot restaurado de una copia, un
  estado web sin CRC o un fichero manipulado podían dar
  segfault, división por cero o cuelgue. Ahora se sanean a su
  rango legítimo al restaurar (línea/HINT, créditos Z80/SVP,
  eventos, periféricos, EEPROM/SPI, VDP, YM2612/PSG, Z80 y el
  bloque de audio). Sin cambio de formato: un estado legítimo
  no cambia ni un bit (control y regresión idénticos), y el
  fuzz acotado pasa de 1 caída en 60 casos a 0. Un estado
  dañado carga saneado; no se promete que la partida resultante
  sea jugable, solo que no cae ni se cuelga.
- **Slot bomba zlib (escritorio)**: la descompresión del slot
  no tenía tope y un fichero muy compresible expandía cientos
  de MB en RAM antes de que el núcleo rechazara el tamaño.
  Ahora hay tope de 8 MiB (el estado legítimo mayor, Mega-CD
  32X, ronda 2,5 MB) y el exceso se declara dañado.
- **Shader/filtro con inf/NaN (escritorio)**: una config o
  copia editadas con `Infinity`/`NaN` (el json de Python los
  acepta) tumbaban el render. Ahora se sanean a neutro/rango;
  los valores legítimos no cambian.

### Mega-CD HLE: ROMPAUSEON pausa de verdad y MSCSCANOFF respeta la pausa

Dos semánticas del manual BIOS Mega-CD que el HLE no cumplía:

- **ROMPAUSEON** solo cambiaba el byte de estado que espera
  Earthworm Jim, pero los sectores CDC seguían llegando a
  75/s durante la pausa y llenaban el buffer: un cargador que
  pausa para procesar recibía sectores «del futuro». Ahora la
  entrega se detiene sin acumular tiempo, los sectores ya en
  el buffer siguen legibles, el byte de estado no cambia y
  ROMPAUSEOFF reanuda en el siguiente LBA a 75/s sin ráfaga.
- **MSCSCANOFF** volvía siempre a play, también si el scan
  había salido de pausa; el manual dice que en ese caso la
  unidad vuelve a pausa. Ahora se recuerda el origen del scan
  sin cambiar el tamaño ni el formato del estado Mega-CD.

Discriminantes sintéticos: 6 PASS/4 FAIL en la 1.81,
10 PASS/0 FAIL en la 1.82. La batería Mega-CD completa de 28
casos, repetida secuencial sobre la 1.82 contra la referencia
1.80, da **28/28 con exit 0**, capturas 409/410 idénticas,
WAV 27/28 y backup `.brm` 5/5. El desplazamiento es el
esperado de Fahrenheit: llama ROMPAUSEON sin ROMPAUSEOFF
(reanuda vía ROMREAD) y su FMV llega a la captura f2100 con
otra fase —misma escena, sin corrupción— y converge desde
f2400; es el efecto buscado de pausar la entrega, no un
cuelgue. Road Avenger guarda su estado intermedio con un
contador CDC desplazado en 2 bytes por la misma pausa, con
capturas y audio idénticos. La batería también cazó un
exceso del saneo de estados: el crédito Z80 legítimo puede
ser negativo tras una instrucción larga (el estado de
Shining Force CD guarda −214) y sanearlo a 0 desplazaba su
audio; el rango saneado lo admite y su WAV vuelve a ser
idéntico al de la 1.80.

### Límites honestos

- El saneo de estados dañados cubre el camino Mega Drive; los
  sub-estados SMS/Game Gear, 32X, Mega-CD y SVP siguen
  copiándose tal cual y no se han fuzzado en esta ronda: un
  estado dañado de esos sistemas podría aún tumbar el núcleo.
  Queda como frente siguiente.
- Mega-CD HLE sigue parcial por diseño para juegos no
  probados (p. ej. CDCSETMODE y subcode/CD+G siguen como
  stubs declarados); no se promete el 100 % de ningún
  fullset.
- Pendientes el veredicto de Efren en su Windows/iPhone de las
  versiones recientes (incluido cargar en la 1.82 un estado
  guardado con la 1.80/1.81 y el rendimiento Darxide); no se
  declaran fps sin su medida.

## Novedades de la 1.81

Ronda de comparación tras la 1.80 en los ejes que quedaban
(timing/input y web/opciones) más la batería Mega-CD completa
repetida sobre la 1.80. Solo hallazgos con causa probada y
discriminante propio; sin código de otros emuladores
(PicoDrive/ClownMDEmu y documentación de hardware solo como
referencia de semántica), sin parches por juego y con el diseño
retro intacto.

![Web 1.81 en Chromium móvil](md2win_1.81_web_movil.png)

### Batería Mega-CD 28 sobre la 1.80: sin regresión

La batería completa de 28 casos que en la 1.80 quedó declarada
sin repetir se ejecutó entera sobre el núcleo 1.80:
**28/28 con exit 0**, capturas 410/410 idénticas a la 1.79,
backup `.brm` 5/5 y estados intermedios 2/2 idénticos. La única
diferencia es el WAV de Supreme Warrior (Mega-CD 32X): 88
muestras de 17 millones difieren por la cuantización del salto
de sondeo COMM de la 1.80, el mismo efecto ya aceptado en
Kolibri; sus capturas, incluido el cambio de disco, son
idénticas. Night Trap y Tempo siguen cerrados como
comportamiento correcto confirmado por Efren, sin parche.

### Input: readback de pines de salida del puerto de mandos

Leer el registro de datos de un puerto devuelve el nivel de
todos los pines: los configurados como salida se leen tal cual
se escribieron. md2win ya lo hacía para ratón/pistola pero no
para mando/Team Player/EA 4-Way, así que rutinas de detección
que configuran TR/TL/D3-D0 como salidas veían valores
imposibles en hardware (p. ej. TR salida a 0 leído como Start
sin pulsar). Ahora `pad_read` aplica la misma máscara que el
camino de periféricos. Discriminantes sintéticos: 3/6 en la
1.80, 6/6 en la 1.81, con la lectura normal (TH como única
salida) idéntica y el paquete Team Player sin cambios.
Regresión Mega Drive/SVP de 12 juegos idéntica.

### Timing: ritmo Mega Drive sin audio al de hardware

Sin audio o en cámara lenta/turbo, Mega Drive iba a 60/50 Hz
exactos frente a los 59,92/49,70 Hz de hardware que Master
System/Game Gear ya usaban: en PAL eso es un 0,6 % rápido
respecto al ritmo que impone la cola de audio a velocidad
normal. Ahora todos los sistemas usan 59,92/49,70. El pacing
con audio no cambia.

### Web: guardado, WakeLock y WebGL

Tres defectos probados en Chromium móvil (390×844), solo en la
plantilla web, sin tocar el núcleo:

- **No perder el guardado al cambiar de juego**: cambiar de
  juego o región antes del volcado periódico de 5 s perdía el
  SRAM/EEPROM reciente (el escritorio sí volcaba); además una
  carga podía pisar el `.sav` del juego entrante y dos cargas
  solapadas se interferían. Ahora se vuelca antes de cargar,
  las cargas se serializan y Guardar estado ya no anuncia éxito
  si IndexedDB rechaza la escritura.
- **WakeLock**: pausar mientras la petición de pantalla
  encendida estaba pendiente dejaba la pantalla encendida en
  pausa; ahora se libera al resolverse si ya no se juega.
- **WebGL**: si el contexto gráfico se perdía (segundo plano o
  memoria en iOS/Android), el shader quedaba en respaldo CPU
  para siempre; ahora se restaura al volver el contexto.

Aclaración de paridad: **rebobinado y runahead son solo de
escritorio**; la web no los tiene (presupuesto de memoria y
batería en móvil por decidir).

### Límites honestos

- Pendientes el veredicto de Efren: Darxide en su equipo
  (rendimiento 1.80), web en su iPhone (WakeLock/WebGL/
  fullscreen/Safari audio) y el resto de confirmaciones
  anteriores. No se declaran fps sin su medida.
- Auditados sin parche por falta de causa probada: colchón de
  audio/latencia/VSync de escritorio, Sports Pad sin calibrar
  con ratón real, link Game Gear real y arranque/fullscreen/
  rotación/multitouch web.
- No se promete el 100 % de ningún fullset; Mega-CD HLE sigue
  parcial por diseño para juegos no probados.

## Novedades de la 1.80

Solo rendimiento 32X: el parche probado del frente Darxide
(cand3h) integrado sobre la 1.79, sin cambios de interfaz
(diseño retro intacto), sin parches por juego y sin código
de otros emuladores. En el núcleo cambia únicamente
`mars.c`; el resto de archivos es byte a byte el de la
1.79, incluido el TOCR `0xE3` de esa versión.

![Darxide 32X en gameplay PAL, en la 1.80](md2win_1.80_darxide.png)

### Causa general: coste de la caché SH-2 y sondeos COMM

Efren probó Darxide (Europe, PAL) bien en la 1.79, pero
con ralentizaciones leves en algunos momentos. Medido en
máquina compartida (cifras relativas de CPU, no fps de su
equipo): Darxide iba a ~28–31 ms CPU/fotograma en ruta
dirigida genérica, por encima del presupuesto PAL de
20 ms/fotograma, y no era una escena concreta: todo el
gameplay 3D iba por encima. Tampoco era solo Darxide:
era una regresión general 32X de ~1,8× desde la 1.65,
con dos causas probadas con contadores y ablaciones:

- **Coste por acceso de la caché SH-2 real de la 1.68**:
  ~1 M de lookups por fotograma con tags, validez y
  edades dispersos por vía; solo la caché costaba
  ~10,9 ms/fotograma (38 %) en Darxide. La semántica era
  correcta; la representación era cara.
- **Sondeos de espera no detectados**: el slave de
  Darxide pasaba el 55–66 % de sus pasos en un bucle de
  9 instrucciones sondeando COMM esperando al master.
  Como el periodo (9) no divide al slice de 64 ciclos,
  el detector de espera existente nunca lo veía. El
  mismo patrón aparece en Tempo.

### Qué cambia

- **Caché SH-2 exacta más barata**: espejos contiguos de
  tags+validez por entrada y edades empaquetadas
  (2 bits/vía) con touch aritmético idéntico, fill con
  `memcpy` idéntico byte a byte, misma prioridad de vías
  y mismo reemplazo. Rutas rápidas inline con última
  línea verificada contra el espejo; todo lo demás cae a
  la ruta completa original. El formato de save state no
  cambia: las edades se vuelcan al guardar y los espejos
  se reconstruyen al cargar/resetear.
- **Detección de sondeo puro COMM**: si dentro del slice
  el estado completo (pc/sr/registros/pr/gbr/vbr/mach/
  macl) se repite sin escrituras ni lecturas con efecto
  lateral y el bucle lee COMM (`$4020-$402F`), se salta
  solo el resto del slice, igual que el detector de
  espera previo. Sin salto extra ni persistente: esas
  variantes cambiaban hash en Chaotix/Star Wars/Kolibri
  y se descartaron.

### Medidas (máquina compartida, relativas)

Ruta genérica 1800 fotogramas, ms CPU/fotograma, con
hash/RMS/estado idénticos a la base en Darxide y Tempo:

- Darxide PAL: 27,82 → **20,90** (−25 %).
- Tempo NTSC: 20,34 → **18,90**.
- Darxide a 3600 fotogramas: hash, RMS y estado
  idénticos a la base.
- Regresión nueve 32X: 8/9 hash+RMS idénticos; Kolibri
  hash idéntico y RMS 2197,0 frente a 2197,1
  (cuantización del sondeo COMM, explicada).

Regresión de integración sobre la 1.79 (máquina
saturada, cifras de tiempo solo relativas): selftest OK;
Darxide 1800 fotogramas 34,41 → 20,90 ms CPU/fotograma
y Tempo 25,39 → 18,52 en esa corrida, con hash, RMS y
estado idénticos a la 1.79 en ambos; Darxide dirigido
3600 fotogramas hash idéntico a la 1.79; nueve 32X
idénticos salvo el RMS de Kolibri ya explicado; After
Burner con B repetido en movimiento 3600 fotogramas sin
freeze y hash/RMS/estado idénticos; muestra Mega
Drive/SVP de 12 juegos idéntica; muestra Mega-CD (Sonic
CD opening 3600 fotogramas) con WAV y capturas
idénticos a la 1.79 — la batería Mega-CD completa no se
repitió en esta ronda, queda para la siguiente. Web
WASM recompilada y probada en Chromium móvil 390×844
(Coffee Crisis, sin errores).

![Web 1.80 en Chromium móvil con Coffee Crisis](md2win_1.80_web_movil.png)

### Límites honestos

- Darxide sigue cerca del presupuesto PAL de
  20 ms/fotograma en esta máquina compartida: debería ir
  mejor que en la 1.79 en el equipo de Efren, pero **no
  se declaran fps sin su medida**. Queda trabajo genuino
  de render del master; frentes siguientes posibles:
  coste por paso del intérprete SH-2 y sondeo COMM más
  largo validado por título.
- Con el salto de sondeo, las edades de caché guardadas
  en un estado pueden diferir de la 1.79 (menos touches),
  como ya pasaba con el detector de espera previo; el
  formato no cambia y los estados anteriores cargan.
- La web lleva el mismo núcleo recompilado a WASM (C
  portable, sin intrínsecos); el rendimiento web no se
  ha medido en este frente, solo que arranca y juega en
  Chromium móvil. Falta el veredicto en el iPhone.
- No se promete el 100 % del fullset 32X ni de ningún
  sistema; el resto de límites de la 1.79 sigue igual.

## Novedades de la 1.79

Dos frentes de comparación tras la 1.78 (Mega-CD HLE con
ClownMDEmu como referencia de hechos/semántica BIOS y el resto
de ejes), integrados solo con causa probada y discriminante
propio. Sin código de otros emuladores (PicoDrive/ClownMDEmu
solo hechos y semántica documentada, implementación propia),
sin parches por juego y con el diseño retro intacto: esta
versión no cambia la interfaz.

### Mega Drive: caché SAT real y geometría VScroll de 2 celdas

![Castlevania The New Generation (E), stage 2-5, en la 1.79](md2win_1.79_castlevania.png)

- **Caché interna SAT del VDP**: el hardware guarda Y y
  size/link de cada sprite en una caché write-through que
  solo se actualiza cuando una escritura VRAM (CPU o DMA
  68K→VRAM) cae sobre la SAT actual (reg5); mover reg5 no la
  refresca, tile y X se leen de la SAT actual en VRAM, y DMA
  fill/copy la saltan. md2win leía todo de VRAM, así que al
  mover la SAT a mitad de pantalla (la explotación
  documentada de Castlevania Bloodlines para el reflejo:
  X/tile nuevos con Y/size/link cacheados) el sprite
  aparecía con la Y nueva en vez de la cacheada. Ahora se
  modela la caché (80 sprites, a cero en reset: el estado
  de encendido real es desconocido y se elige determinista).
  Discriminantes sintéticos: mover reg5 sin reescribir y DMA
  copy sobre la SAT dan el sprite en la Y cacheada con
  X/tile nuevos, como hardware; controles sin mover y
  reescribiendo la SAT nueva, idénticos a la 1.78. Fuera de
  alcance: la sensibilidad al bit 16 en modo VRAM 128K (no
  modelado). Ojo: homebrew que preparaba la SAT con
  fill/copy y dependía del comportamiento laxo verá sprites
  ocultos, como en hardware.
- **VScroll por columnas de 2 celdas: geometría de fetch**
  (⚠️ aproximación declarada en la columna parcial): con
  hscroll fino `m` (1–15) las columnas siguen la rejilla de
  fetch desplazada por el hscroll fino, no bloques fijos de
  pantalla (manual Sega: hay 21 columnas visibles y solo 20
  entradas VSRAM por plano en H40; los `m` primeros píxeles
  no tienen entrada propia). La 1.78 indexaba por pantalla:
  con hs=8 la columna 1 empezaba en x=16 en vez de x=24;
  ahora empieza en x=24 y los controles hs=0/16 son
  idénticos. Para el valor de esa columna parcial izquierda
  se usa la aproximación documentada en la literatura
  `VSRAM[38] & VSRAM[39]` (H40) y su análogo
  `VSRAM[30] & VSRAM[31]` en H32: **ninguno de los dos AND
  está probado contra hardware en esta ronda**; el hunk es
  separable y se puede revertir solo ese valor manteniendo
  la geometría si tu ojo en un juego concreto lo contradice.
- **Estados +320 B con compatibilidad hacia atrás**: la
  caché SAT viaja en el estado, así que el payload crece
  320 B exactos en Mega Drive/SVP/32X/Mega-CD (SMS/Game Gear
  no cambian). Los estados de la 1.78 y anteriores con ese
  layout **siguen cargando** en la 1.79: se reconstruye el
  layout insertando la caché y rellenándola desde la SAT en
  VRAM (exacto salvo si el juego había desincronizado la
  caché a propósito justo al guardar, el caso Bloodlines:
  ese estado antiguo cargaría con la caché de VRAM). Los
  estados nuevos de la 1.79 no cargan en núcleos viejos
  (payload mayor), como en rondas anteriores.

### Mega-CD HLE: CDCREAD doble falla y fader a 75/s

![Night Trap Mega-CD 32X tras cambiar al disco 1 y pulsar Start: gameplay DRIVEWAY](md2win_1.79_nighttrap_swap.png)

- **Segunda preparación CDCREAD del mismo sector falla**
  (carry=1), igual que la segunda transferencia CDCTRN ya
  fallaba: semántica BIOS/CDC documentada (cargadores que
  llaman hasta que falla). Antes devolvía éxito
  re-preparando el mismo sector. No afecta a
  CDCREAD→CDCACK→CDCTRN (Fahrenheit: el ACK no descarta)
  ni a CDCTRN sin ACK liberado en CDCSTAT (Earthworm Jim):
  ambos con discriminante propio PASS antes y después.
- **Fader CD-DA a 75/s**: el paso de fade se aplicaba en
  cada llamada por instrucción principal, así que un fade
  completaba en ~16 instrucciones. Ahora se suma
  `fader_speed` en cada interrupción CDD (75/s), como
  documenta la BIOS, con la misma fórmula de paso y
  ganancia. Efecto audible esperado: los fundidos de música
  CD duran lo real (p. ej. Ecco, que usa FDRCHG con speed
  4–8, tarda 1,7–3,4 s y espera el fin del fade: sus
  transiciones ya no son instantáneas). En la batería
  Mega-CD solo cambian por esto 8 capturas de Ecco (la ruta
  temporizada llega antes de tiempo; con ruta larga llega a
  gameplay igual) y 7 WAV con RMS +0,1 % aprox. y misma
  duración/picos.
- **Night Trap con el disco erróneo: cerrado sin parche,
  comportamiento correcto**. Causa probada instrumentando:
  el juego no verifica el número de disco tras el prompt
  «Insert CD #1 and press START» (no lee sector 0/DISK1;
  pasa de DRVINIT a leer el LBA 20245 confiando en que
  cambiaste el disco), y la longitud de chunk del disco 2
  en ese LBA pisa RAM/pila del principal y corrompe el
  retorno de excepción: negro también en hardware real con
  la misma secuencia (la BIOS solo clasifica tipo de disco,
  ambos son game disc). Inventar una verificación DISK1 en
  el HLE sería semántica por juego, así que no se parchea.
  **Efren confirmó el 2026-12-19 en su máquina: cambiando a
  disco 1 y Start funciona bien; el negro con disco erróneo
  es correcto.** El swap CD2→CD1 tras la petición sigue
  llegando a gameplay (captura arriba).
- **Shining Force CD backup sin regresión**: COPY DATA
  interna→cartucho y el caso sin cartucho reproducen hash y
  `.brm` interna/cartucho idénticos a la 1.78 (solo RMS
  +0,1 % por el fader).

### 32X: TOCR conserva OLVLA

- **TOCR con máscara 0xE3** (antes 0xE2): se guardaba OLVLB
  (bit1) pero se descartaba OLVLA (bit0), justo el bit que
  el mecanismo FRT de bumping `/IRL0` alterna. Sin efecto
  observable en los juegos probados que no leen TOCR. El
  bumping completo (FTOA/niveles IRL) **no** se implementa:
  md2win entrega las interrupciones externas por flanco sin
  perderlas y la diferencia observable no está demostrada
  en ningún juego; queda como frente separado documentado,
  igual que el slot exacto FIFO del VDP (sin tabla primaria
  completa verificable esta ronda, no se parchea a ciegas).

![Tempo 32X en gameplay (ruta larga 7200 fotogramas, 1.79)](md2win_1.79_tempo.png)

![Darxide 32X en gameplay (ruta larga, 1.79)](md2win_1.79_darxide.png)

- **Tempo y Darxide: cerrados sin parche por tu prueba**
  (2026-12-19): probaste Tempo Japan/USA y Darxide Europe y
  ambos van bien en tu máquina; el negro de Tempo en la ruta
  genérica del harness era artefacto de ruta (negro→intro),
  no fallo del núcleo. Darxide se ralentiza un poco en
  algunos momentos en tu equipo: queda como frente de
  rendimiento aparte, no bloquea esta versión y no se
  afirman fps sin tu medición.

### YM2413: A/B para tu oído, sin parche

- Captura A/B [md2win_1.79_ym2413_ab.mp3](md2win_1.79_ym2413_ab.mp3):
  A = FM actual de la 1.78/1.79 (12,4 s) + 1 s de silencio +
  B = la misma captura con retención a 49716 Hz (el chip
  genera una muestra cada 72 relojes con DAC multiplexado
  por canal; md2win genera a 53267 Hz sin ese multiplexado
  ni el suavizado analógico). RMS idéntico, diferencia RMS
  5,6 % de A. Caveat honesto: la retención se aplica sobre
  señal ya remuestreada a 44100 Hz, no es el multiplexado
  por canal ni el RC externo; sirve para tu oído, no como
  prueba. **Sin referencia hardware ni tu veredicto no se
  toca el FM.**

### Regresiones de la 1.79 en harness

Autoprueba sin ROM OK (azul uniforme, núcleo compilado
desde el `.pyw` empaquetado); discriminantes sintéticos
idénticos a los parches probados (SAT/VScroll/fill y
Mega-CD 10 PASS / 0 FAIL / 5 OBS); MD9 + Virtua Racing SVP
USA/EUR + Streets of Rage 2 **12/12 idénticos** a la 1.78
en nonblack, hash y RMS (SoR2 RMS 608,6 intacto);
Castlevania The New Generation (E) 3600 fotogramas PAL
hasta stage 2-5 idéntico (nb 45033, RMS 1385,6; el reflejo
SAT en sí lo cubre el discriminante sintético, no esta
ruta); muestra SMS/Game Gear 7/7 idéntica y GG120 idéntico;
32X nueve idénticos a la 1.78 en hash/RMS, controles
Chaotix/Doom/Kolibri/Harrier, Motocross, Spider-Man,
Soulstar X (con y sin input) y X-Men idénticos, After
Burner 3600 fotogramas idéntico y con B repetido en
movimiento sin congelamiento (hash final `c836c5df771a`,
igual que la 1.78, cargando además un estado anterior);
**Tempo y Darxide rutas largas 7200 fotogramas idénticos
a la 1.78** en hash/RMS y a gameplay inspeccionado (Tempo
nb 71530, Darxide nb 12948; los ms/fotograma del harness
son de la máquina compartida contendida, no de tu equipo);
estados: Mega Drive 1.78 (217248 B) carga en la 1.79
(217568 B, +320) y continúa con hash idéntico, guardar/
cargar 1.79 OK, estado 1.79 rechazado en la 1.78 con
mensaje claro, Chaotix 32X 1.78 carga en la 1.79
(1491632→1491952 B) con ida y vuelta OK, estado SMS v5
carga y corrupto/truncado/mayor rechazados, restauración
de framebuffer 5/5; batería Mega-CD **28/28 exit 0** con
402/410 capturas idénticas a la 1.78 (difieren solo 8 de
Ecco por la cadencia real del fader: la ruta temporizada
llega antes de tiempo y con ruta larga de 9000 fotogramas
Ecco llega a gameplay igual), 21/28 WAV idénticos
(difieren Ecco, Keio largo, Shining control/continue y
Sonic opening/palmtree/special por el fundido a 75/s:
RMS Sonic 1594,8→1596,8 y 2055,3→2056,6, Shining +0,1 %,
misma duración y picos; Ecco cambia más porque su ruta
temporizada cae en otra escena) y **5/5 `.brm` idénticos**
(backup Shining/Lunar sin regresión); GUI de escritorio
xvfb con diseño retro intacto (Sonic SMS, toggle RAM cart
persistente) y web Chromium móvil 390×844 sin errores
(Coffee Crisis nb 71680, cartucho RAM por defecto
insertado, WASM recompilado con el estado +320 B).

![Web 1.79 en Chromium móvil 390×844: Coffee Crisis](md2win_1.79_web_movil.png)

Ok-render no es «jugable entero» ni 100 %: pendiente tu
veredicto en Windows/iPhone (reflejo de Bloodlines y columna
parcial VScroll en un juego con scroll fino, fundidos CD en
Ecco/Sonic CD, oído YM2413 A/B y web en tu iPhone).

## Novedades de la 1.78

Tres frentes de comparación sistema por sistema tras la 1.77,
integrados con causa general probada en cada uno (sin parches
por juego y sin código de otros emuladores: solo semántica de
hardware documentada e implementación propia). Diseño retro
intacto; los únicos cambios de interfaz son la opción nueva
del cartucho RAM Mega-CD y el límite de sprites que ahora sí
llega a Master System/Game Gear.

### Mega Drive/SVP: cinco semánticas VDP más

![After Burner Complete fase 2 en la 1.78, sin congelamiento con B repetido](md2win_1.78_after_stage2.png)

- **DMA a CRAM aborta al pasar de $7F**: en hardware la
  transferencia a paleta se aborta cuando la dirección supera
  $7F; md2win envolvía y sobrescribía las primeras entradas
  (la documentación cita corrupción de paleta en Batman &
  Robin niveles 1 y 3 sin este aborto). Direct Color con
  autoincremento 0 no se ve afectado (control idéntico). El
  instante exacto en que la CPU recupera el bus no está
  medido en hardware: se descuenta lo no transferido.
- **SRAM declarada mayor de 64 KB ya no se rechaza entera**:
  se usa hasta 64 KB (lo que cabe sin cambiar el formato de
  estado ni de `.sav`); un cartucho/homebrew de 128 KB pasa
  de no guardar nada a guardar 64 KB. No es SRAM de 128 KB
  completa: eso exigiría formato nuevo y decisión de
  compatibilidad.
- **HSZ=10 (tamaño de plano inválido) repite la primera
  fila** de la name table en todas las líneas, como documenta
  el hardware; antes se trataba como plano de 32 normal.
- **Ventana izquierda: columna duplicada tras la ventana**
  (⚠️ cambio visible correcto-en-hardware, señalado a
  propósito): con ventana parcial a la izquierda y scroll
  fino horizontal ≠ 0, la columna de 2 celdas siguiente a la
  ventana se dibuja como la posterior, duplicando una
  columna tras el HUD. Es el bug real del VDP que ven los
  juegos con HUD de ventana + scroll; si un juego tuyo con
  HUD se ve «raro» tras la ventana en la 1.78, es esto, y
  conviene tu ojo para confirmarlo en un título concreto.
- **Reg0 bit2 (palette select)**: con el bit a 0 solo se usa
  el bit bajo de cada componente de color (8 colores), como
  en hardware; antes siempre paleta completa. El nivel
  exacto de ese bit único (1/7) es la lectura literal de la
  documentación, sin captura de hardware que lo calibre.
  Acompañamiento: la ROM sintética de la autoprueba ahora
  pone ese bit (sin él, su fondo azul salía oscuro, también
  en hardware).

### Master System/Game Gear + web

![Castle of Illusion Game Gear en la 1.78](md2win_1.78_castle_gg.png)

- **La opción «Límite de sprites por línea» ahora también
  aplica a SMS/Game Gear**: antes solo llegaba al VDP de
  Mega Drive y en SMS/GG el sprite 9/10 seguía ausente con
  el límite desactivado. Con el límite activado (por
  defecto), idéntico a la 1.77.
- **YM2413 (FM SMS): KSL de portadora y AM de moduladora**,
  dos campos del instrumento que se parseaban y nunca se
  aplicaban. Una nota aguda con KSL=3 ahora se atenúa
  ≈18 dB frente a la misma nota grave (antes sonaban igual);
  el vibrafono (AM solo en moduladora) por fin modula.
  Captura sintética para tu oído:
  [md2win_1.78_ym2413.mp3](md2win_1.78_ym2413.mp3) (12,4 s:
  KSL bloque 4/7, vibrafono y piano). **No es calibración
  contra hardware**: los timbres preset siguen siendo diseño
  propio aproximado; tu veredicto de oído manda.
- **Estados SMS/GG dañados saneados al cargar**: un blob
  corrupto podía dejar campos fuera de rango y escribir
  fuera de memoria en el fotograma siguiente; ahora se
  acotan altura, audio, PSG, FM y demás campos. Ningún
  estado propio válido cambia.
- **Rendimiento SMS/GG**: sin unidad FM ya no se calcula FM
  por muestra (SMS sin FM ×2,5-3,7 en la máquina de
  pruebas) y el PSG estéreo de Game Gear se mezcla en una
  pasada (≈15 %); hash y RMS idénticos. No es promesa de
  fps en tu Windows/iPhone.
- **Web**: una sola conexión IndexedDB (antes una apertura
  por operación, 14 al cargar y jugar), biblioteca cargada
  en paralelo, WakeLock solo mientras se juega (se libera
  en pausa; en Safari sin WakeLock no hace nada), teclado y
  puntero se sueltan al perder el foco (ya no queda una
  dirección «pegada»), el puntero se mapea sobre la imagen
  visible y no sobre las bandas letterbox (mira de
  Light Phaser/paddle/Sports Pad correcta en pantalla
  completa ancha), la SRAM se persiste también al ocultar o
  cerrar la pestaña, y menos asignaciones por fotograma
  (ImageData reutilizada; si el dispositivo no da abasto se
  suelta el backlog en vez de acumular retraso). El flujo
  de Google Drive no cambia (abrir/descargar/cargar local,
  sin claves).

### Mega-CD / 32X: SH7604 y SCI más fieles, y cartucho RAM opcional

![Soulstar X con HUD completo en la 1.78](md2win_1.78_soulstar.png)

![X-Men proto (Bishop) en la 1.78](md2win_1.78_xmen.png)

![Shining Force CD con cartucho RAM: panel CARTRIDGE y COPY DATA](md2win_1.78_shining_cartucho.png)

![Shining Force CD sin cartucho RAM: solo backup interna, sin COPY DATA](md2win_1.78_shining_sin_cartucho.png)

- **Instrucción ilegal en delay slot**: vector 6 con el PC
  guardado en el destino de la rama, como manda el manual
  SH7604 (antes vector 4 y PC del código ilegal). Las
  instrucciones de caché de SH-3/SH-4 (`0083/0093/00A3/
  00B3`) y SHAD/SHLD (SH-3), que no existen en el SH7604,
  ahora son ilegales en vez de ejecutarse como NOP/SH-3;
  instrumentación de los nueve juegos + After Burner/
  Soulstar X/X-Men: cero ejecuciones, así que ningún título
  de hardware real depende de ellas.
- **SCI por nivel con prioridad ERI > RXI > TXI > TEI** y
  vectores correctos por fuente (la 1.77 leía el byte de
  ERI para RXI; X-Men funcionaba porque su VCRA es $4242),
  y semántica SSR de Hitachi: TEND solo lectura, los flags
  solo se limpian escribiendo 0 tras haberlos leído a 1, TX
  solo arranca con clear efectivo de TDRE, TE=0 pone
  TDRE/TEND y en overrun el dato nuevo se pierde conservando
  el anterior. **TRAPA #imm cuesta 8 ciclos** (tabla
  SH7604; antes 4). X-Men proto y T-MEK, los que usan
  TRAPA+SCI, salen idénticos en hash y RMS en la ruta
  probada; pendiente tu prueba en X-Men/T-MEK.
- **Cartucho RAM Mega-CD insertado/retirado, opción real**
  en escritorio (Juego → «Cartucho RAM Mega-CD insertado»)
  y en web (Ajustes → «Cartucho RAM Mega-CD insertado»):
  insertado por defecto, ajuste guardado, se aplica antes
  de cargar el disco y al cambiarlo (reinicia el juego para
  que lo detecte al arrancar). Retirado, el juego no ve
  cartucho (lecturas $FF, BRMINIT sin cartucho) pero tu
  `.brm` de 128 KiB se conserva intacto y vuelve al
  reinsertar; importar un `.brm` de cartucho lo inserta si
  estaba retirado, y el toggle viaja en los estados sin
  crecer su tamaño. Probado con Shining Force CD con
  cartucho (COPY DATA interna→cartucho por pad, por fin
  probado) y sin cartucho (menú sin panel CARTRIDGE ni
  COPY DATA, solo la backup interna). Pendiente tu prueba
  con Shining/Lunar con y sin cartucho.
- **Night Trap con el disco erróneo sigue en negro** al
  pulsar Start, igual que en la 1.77: fallo preexistente
  reproducido idéntico, causa general aún no probada, sin
  parche a ciegas. El swap CD2→CD1 tras la petición sí
  llega a gameplay. FRT/WDT/CDC no se han tocado (sin
  fuente FTI conocida en placa, reset watchdog sin
  equivalencia probada con el arranque HLE y cadencia CDC
  con causa probada en juegos, respectivamente).

### Regresiones de la 1.78 en harness

Autoprueba sin ROM OK (con la ROM sintética corregida en
reg0 bit2, arriba); MD9 + Virtua Racing SVP USA/EUR +
Streets of Rage 2 **12/12 idénticos** a la 1.77 en
nonblack, hash y RMS (SoR2 RMS 608,6 intacto, calibración
de Efren sin tocar); muestra SMS/Game Gear 7/7 idéntica y
fullset SMS+GG 705/706 idéntico (solo Solomon no Kagi
cambia el RMS 227,6 → 227,9 por el FM YM2413 corregido,
imagen idéntica); discriminantes sintéticos MD idénticos
al parche probado, SMS/GG 8 PASS / 0 FAIL y estado dañado
saneado sin sanitizer, Mega-CD/32X 33 PASS / 0 FAIL;
32X nueve idénticos a la 1.77 en hash/RMS, controles
Chaotix/Doom/Kolibri/Harrier, Motocross, Spider-Man,
Soulstar X con HUD y X-Men idénticos, After Burner con B
repetido y movimiento 3600 fotogramas hasta fase 2
(marcador 249540) sin congelamiento y hash idéntico;
estados Chaotix guardar/cargar y cruzados 1.77↔1.78 con
tamaños sin cambio, restauración de framebuffer 5/5,
estado SMS v5 cargando y corrupto rechazado; Sports
Pad/3D idéntico a la 1.77 (con el mismo fallo preexistente
de su comprobación Zaxxon, sin cambio); batería Mega-CD
**28/28** con 410/410 capturas, 28/28 WAV y 5/5 `.brm`
idénticos a la 1.77; Shining Force CD con cartucho (COPY
DATA probado) y sin cartucho (sin panel CARTRIDGE) a
través de la opción nueva del frontend; Night Trap con
disco erróneo negro idéntico a la 1.77 (preexistente);
GUI de escritorio xvfb con diseño retro intacto y toggle
RAM cart persistente, y web Chromium móvil sin errores
(IndexedDB 1 apertura, WakeLock al jugar, teclado soltado
al perder foco, puntero letterbox correcto, multitouch
intacto, cartucho RAM persistido tras recargar).

Ok-render no es «jugable entero» ni 100 %: pendiente tu
veredicto en Windows/iPhone (X-Men/T-MEK, cartucho RAM en
Shining/Lunar, oído YM2413 con el MP3, web en tu iPhone y
un HUD de ventana Mega Drive para la columna duplicada).

## Novedades de la 1.77

Tres frentes de comparación sistema por sistema, integrados con
causa general probada en cada uno (sin parches por juego y sin
código de otros emuladores: solo semántica de hardware
documentada e implementación propia).

### After Burner Complete 32X: ya no se congela al pulsar B en movimiento (DIV0 del 68000)

![After Burner Complete fase 2 tras 60 s con B repetido y movimiento en la 1.77](md2win_1.77_after_stage2.png)

- Efren reportó en la 1.76 que After Burner Complete se
  congelaba a los pocos segundos al pulsar B (misil)
  moviéndose. Reproducido exacto en harness: con dirección
  cíclica y B pulsado repetido (4 fotogramas sí / 4 no) la
  imagen se paralizaba en el fotograma 483 de gameplay
  (marcador 18160, fase 1); con B mantenido o sin B no pasaba
  — hace falta pulsar B repetido, como hacía Efren —.
- **Causa general probada**: el PC apilado en la excepción
  68000 de división por cero. La 1.75 lo había cambiado a la
  dirección de la propia instrucción DIV; After Burner divide
  por cero en gameplay normal (8 veces en 900 fotogramas, en
  sitios variados) y su handler del vector 5 es un `RTE`
  pelado, así que el `RTE` reejecutaba el DIV sin fin y el
  68000 no avanzaba (los SH-2 seguían vivos en sus bucles
  idle: no era un cuelgue SH-2/COMM/PWM/VDP). El manual
  M68000 dice que las excepciones de grupo 1/2 apilan la
  **siguiente instrucción** (zero-divide es grupo 2;
  TRAP/TRAPV/CHK/zero-divide apilan tras la instrucción,
  illegal/line-A/F apilan la ofensora). La justificación de
  la 1.75 queda refutada por el manual, el handler del juego
  y la reproducción, y así se corrige también en el historial
  de la 1.75 de este documento. El arreglo es una línea:
  apilar la siguiente instrucción, manteniendo el limpiado
  N/Z/V/C de la 1.75 (X intacto). Antes de la 1.75 ya se
  apilaba así: es revertir la parte errónea de aquel cambio,
  no un parche por juego.
- Probado: 3600 fotogramas (60 s) desde gameplay con B
  repetido y movimiento, sin congelamiento, hasta la **fase
  2 con marcador 249540** y HUD completo (captura de arriba,
  inspeccionada); variantes de cadencia de B y A+B también
  sin congelamiento, y desde arranque sin estado tampoco.
  No es el juego entero: pendiente tu veredicto en tu
  máquina pulsando B en movimiento.

### Mega Drive/SVP: cinco semánticas VDP (y Golden Axe II deja de salir corrupto)

![Golden Axe II intro limpia en la 1.77](md2win_1.77_goldenaxe2.png)

- **Escritura de registro VDP limpia el código de acceso**:
  tras escribir un registro, el código queda en modo registro
  (`code=(code&0x3C)|2`) y la dirección toma los 14 bits
  bajos del valor; un acceso a datos posterior ya no va al
  destino anterior. Es el cambio con efecto visible en un
  título real suministrado: **Golden Axe II** pasaba de intro
  corrupta en la 1.76 (basura azul, texto ilegible, sin logo)
  a logo SEGA e intro limpios («A FEW YEARS AFTER THE LAST
  BATTLE…» legible, captura de arriba). En College Slam la
  misma semántica desplaza 11 fotogramas el arranque de su
  ráfaga de audio final (RMS de la ruta 971,5 → 945,3 con el
  fotograma final idéntico): es el cambio buscado, no una
  regresión de nivel.
- **HScroll modo 01**: la tabla se indexa por `fy&7` (antes
  se comportaba como modo 0).
- **Overflow de sprites por presupuesto de dots**: si el
  presupuesto de celdas de la línea corta un sprite, se pone
  el flag SOVR (antes solo contaba el número de sprites).
- **VB con display apagado**: el bit de vblank del status se
  lee a 1 también con el display desactivado.
- **VSRAM de 40 entradas**: leer las entradas 40–63 devuelve
  0 y escribirlas se descarta (antes había 64 entradas
  vivas). Sin cambio de formato de estado.
- MD9 con hash idéntico en los 9 casos y Virtua Racing
  (SVP, USA/EUR) idéntico en hash y RMS; los 5
  discriminantes sintéticos pasan de la semántica 1.76 a la
  documentada sin mover los controles.

### Master System/Game Gear: scroll fino, máscara GG, EXT/serie sin cable, colisión en bordes y estados v5

![Castle of Illusion Game Gear con la columna izquierda visible en la 1.77](md2win_1.77_castle_gg.png)

- **Franja de scroll fino izquierdo**: con scroll fino, los
  píxeles de la franja ya no muestran la columna envuelta de
  la derecha; queda el fondo (transparente para sprites).
- **Máscara de columna 0 (reg0 bit5) sin efecto en Game
  Gear**, como en hardware: en GG modo SMS la 1.76 enmascaraba
  8 píxeles que deben verse. Visible en **Castle of Illusion
  GG**: la columna izquierda de la pantalla de título deja de
  salir en negro y muestra la continuación del terreno
  (captura de arriba; +168 píxeles, RMS idéntico).
- **Puerto EXT de GG sin cable**: entradas sin conectar leen
  alto (pull-up), salidas leen el latch, RGN/TON fuerzan la
  dirección de TR/TL; `$DC`/`$DD` ya no filtran bits del
  mando 2, que en GG no existe. En GG modo SMS no cambia
  nada. **Serie GG sin cable**: escribir TX desplaza el byte
  aunque no haya cable (TXFL se afirma durante la
  transmisión y se limpia al terminar; sin RX ni FRER).
  Efecto medido en el fullset GG: 8 títulos solo desplazan la
  fase de la música (pantalla idéntica), 2 convergen tras un
  desplazamiento de intro, 2 ganan la columna izquierda y 2
  (Ronald, Vampire) tardan más en salir de negro en el
  checkpoint de 360 fotogramas porque sus bucles de espera de
  arranque ya no salen antes de tiempo por la vía falsa de la
  1.76 — en rutas largas convergen al mismo estado, no es
  cuelgue —.
- **Colisión de sprites en bordes superior/inferior**: se
  evalúan las líneas de borde solo para colisión, sin
  levantar overflow, solo modo 4 y con display activo. El
  rango exacto de líneas de borde no está documentado (8 bajo
  el activo, 16 sobre el activo al final del fotograma): es
  la parte con más incertidumbre, acotada a poner un flag que
  el hardware pone y la 1.76 nunca ponía; si un juego leyera
  colisión totalmente fuera de ese rango seguiría sin verla,
  como en la 1.76, sin regresión posible por ese lado.
- **`sms_redraw` fiel al fotograma en curso**: redibuja con
  el scroll Y y la altura latcheados al empezar el
  fotograma, no con los del siguiente que el juego ya pudo
  programar en vblank antes de guardar el estado; la foto
  restaurada tras cargar un estado es la guardada.
- **Estados SMS/Game Gear v5 (1.65/1.66) vuelven a cargar**,
  en escritorio y en web: el núcleo acepta payload menor que
  el actual solo en SMS/GG (el v5 es prefijo del v6 y se
  valida versión/tamaño exactos por versión) y ambos
  frontends aceptan `len <= state_size()` con mínimo de
  cabecera y longitud exacta `32 + payload` declarado, para
  no pasar nunca un buffer truncado al núcleo. Un estado
  corrupto se rechaza con el mensaje de «otra ROM o versión»
  (antes podía salir «no hay ROM cargada»). El resto de
  sistemas sigue exigiendo tamaño exacto.
- Discriminantes sintéticos SMS/GG: **46 PASS / 0 FAIL**
  (1.76: 34/12) sin romper controles. Fullset a 360
  fotogramas contra la 1.76: **SMS 333/333 idénticas**;
  **GG 359/373 idénticas** y las 14 diferencias explicadas
  arriba, ninguna regresión.

### Regresiones de la 1.77 en harness

Autoprueba sin ROM OK; MD9 exacto (College Slam con el RMS
explicado arriba); SVP/Virtua Racing idéntico; muestra
SMS/Game Gear idéntica salvo la mejora de Castle of Illusion
GG; controles 32X Chaotix/Doom/Kolibri/Harrier, Soulstar X
con HUD, X-Men, Motocross y Spider-Man idénticos a la 1.76
en hash y RMS; After Burner con B repetido 3600 fotogramas
hasta la fase 2 sin congelamiento; estados (guardar/cargar,
restauración de framebuffer compuesto, estado SMS v5
simulado cargando y corrupto/truncado rechazados); Sports
Pad/3D idéntico a la 1.76 (con el mismo fallo preexistente
de su comprobación Zaxxon, sin cambio) y batería Mega-CD
28/28 (407 de 410 capturas idénticas a la 1.76; difieren
2 píxeles en Lunar título y la fase de animación en 2
capturas de Keio, con fotogramas finales idénticos y RMS
de Lunar título 1825,3 → 1821,5 por el desplazamiento de
semántica VDP/DIV0, sin regresión); GUI de escritorio con el
diseño retro intacto y web en Chromium sin errores. Diseño
retro sin cambios: los tres frentes son núcleo más el
acompañamiento de estados en los frontends. Ok-render no es
«jugable entero» ni 100 %: pendiente tu veredicto en
Windows/iPhone, en especial After Burner pulsando B en
movimiento en tu máquina.

## Novedades de la 1.76

### After Burner Complete: título completo y texto con contorno (dos causas probadas)

![After Burner Complete título completo en la 1.76](md2win_1.76_after_titulo.png)

![After Burner gameplay fase 1 en la 1.76](md2win_1.76_after_gameplay.png)

![START/OPTIONS con contorno en el cockpit](md2win_1.76_after_start.png)

![Space Harrier START/OPTIONS con contorno](md2win_1.76_harrier.png)

- **SH-2 `NEGC`: el borrow nunca llegaba a T** (semántica
  general, sin quirk). `NEGC Rm,Rn` calcula `Rn = 0 - Rm - T`
  y pone T si hay borrow; md2win restaba en 32 bits antes de
  ensanchar a 64, así que T quedaba 0 siempre que `Rm != 0`
  (`SUBC`/`ADDC` ya ensanchaban bien; solo `NEGC` estaba
  mal). En After Burner, su descompresor RLE de texturas usa
  `negc`+`bf` para distinguir «run de ceros» de «fin»: con
  T=0 salía tras el primer byte sin subir la textura del
  logo, pero la entrada de caché ya quedaba creada y nunca
  reintentaba — de ahí el rectángulo blanco con una «I»
  roja. Con el borrow correcto la textura se sube y el
  título «AFTER BURNER COMPLETE» se lee entero sobre las
  esferas; el cockpit no cambia y la ruta dirigida llega a
  gameplay de la fase 1 con marcador y HUD.
- **Transparencia Mega Drive por código de color 0, no por
  RGB negro** (semántica general de mezcla 32X). Al componer
  MD+32X, md2win decidía «MD transparente» si el píxel MD
  era RGB negro; en hardware transparente es el **código de
  color 0** del ganador MD. Un contorno opaco negro (código
  ≠ 0, RGB 0) dejaba pasar la capa 32X trasera y el texto
  parecía comido donde el 32X es claro — START/OPTIONS de
  After Burner y de Space Harrier recuperan su contorno —, y
  al revés, un backdrop MD no negro tapaba al 32X trasero.
  El VDP ahora registra por píxel el código ganador MD
  (planos/sprites/fondo, shadow/highlight con el código del
  plano subyacente, display apagado/LCB y bordes overscan
  como código 0, dot de CRAM como píxel forzado opaco) y la
  composición packed/direct/RLE usa ese código. La máscara
  no viaja en los estados (sin cambio de formato: estados
  1.75 cargan en 1.76 y el compuesto guardado se sirve tal
  cual; al redibujar se regenera).
- Cambios de hash legítimos donde hay contornos negros MD o
  backdrop no negro: Doom (99 px de contorno HUD/texto),
  Space Harrier (426 px, START/OPTIONS), Virtua Fighter y
  Shadow Squadron en la batería de nueve; Chaotix, Kolibri,
  Soulstar X y X-Men idénticos a la 1.75 en sus rutas.
- Regresiones de la 1.76 en harness: MD9 exacto, muestra
  SMS/Game Gear idéntica a la 1.75, batería de nueve 32X y
  controles Chaotix/Doom/Kolibri/Harrier, X-Men/Motocross/
  Spider-Man dirigidos, Soulstar X con HUD, After Burner
  título/cockpit/gameplay, estados (guardar/cargar y
  restauración de framebuffer compuesto 5/5), Sports
  Pad/3D (con el fallo preexistente ya conocido de la 1.75)
  y batería Mega-CD 28/28. Web comprobada en Chromium
  cargando After Burner sin errores. Ok-render no es
  «jugable entero» ni 100 %: pendiente tu veredicto en
  Windows/iPhone.

## Novedades de la 1.75

### After Burner y Soulstar X: causa común probada (PC en delay slot)

![Soulstar X gameplay con HUD en la 1.75](md2win_1.75_soulstar.png)

![After Burner cockpit en la 1.75](md2win_1.75_after.png)

- **Causa común, semántica SH-2 general, sin quirk por juego**:
  el «PC» de un operando PC-relativo es `instrucción+4` en
  ejecución normal, pero **`destino_de_la_rama+2` cuando la
  instrucción está en el delay slot de una rama tomada**.
  md2win usaba siempre `instrucción+4`. Aplica a
  `mov.w`/`mov.l`/`mova` y a destinos de rama en delay slot
  (`bra`/`bsr`/`bt`/`bf`/`bt/s`/`bf/s`/`braf`/`bsrf`); el PR de
  `bsr`/`bsrf` sigue siendo `instrucción+4`.
- **After Burner Complete**: un loader con `mov.w` en delay
  slot leía la máscara `ffffdeae` (una instrucción vecina)
  en vez de `0ff9`; el consumer iteraba 32 entradas sobre una
  tabla de 12 y machacaba sysregs/COMM (el blanco plano).
  Con la semántica correcta arranca, título con PRESS START y
  cockpit VULCAN GUN/MISSILE legibles en harness. **Límite
  honesto**: el logo del título sigue mal (rectángulo blanco
  con «I» roja) y START/OPTIONS salen parcialmente comidos;
  queda un segundo frente de staging/paleta investigado sin
  causa general probada todavía (descartados en esta ventana:
  caché/coherencia, scheduling poll/lockstep/slave-first).
  No se declara After cerrado.
- **Soulstar X**: la carrera mailbox era downstream de
  literales PC-relativos en delay slots mal resueltos. Con la
  semántica correcta pasa a gameplay; además se integra el
  **espejo de framebuffer `04040000-0405FFFF`** (y
  cache-through `2404xxxx`) como ventana normal de decode
  general —sin él faltaba el HUD SHIELD/ENERGY/score/RAM,
  con él HUD completo inspeccionado—.
- **UBC SH7604** (`FFFFFF40-7B`, R/W 16/32 sin acceso byte,
  por CPU y en los estados): el slave de After lo usa como
  almacén de estado de audio; sin modelar el disparo
  user-break de BRCR. **DIV0 del 68000**: en la 1.75 el PC
  apilado pasó a ser la dirección de la instrucción DIV (con
  N/Z/V/C limpios) — **eso era un error**, corregido en la
  1.77: el manual M68000 apila la siguiente instrucción en
  las excepciones de grupo 1/2 (zero-divide es grupo 2), y
  apilar la propia DIV hacía que un handler `RTE` pelado la
  reejecutara sin fin (el congelamiento de After Burner
  Complete al pulsar B repetido, reportado por Efren en la
  1.76). Se mantiene el limpiado N/Z/V/C de la 1.75.
- **Game Gear**: sin cable ya no se afirma el bit2 de error
  del puerto serie `$05` al habilitarlo. Era una regresión de
  la 1.67 que dejaba **Hyper Chou Pro Yakyuu '92** en negro
  (escribía `$05=0x30`, leía `0x34` y no progresaba); vuelve
  a renderizar/sonar como en la 1.64. El loopback explícito
  queda intacto.
- **Estados 32X**: el framebuffer compuesto MD+32X viaja en
  el estado y al cargar se sirve el fotograma guardado (o se
  recompone si no hay compuesto válido); antes se veía un
  frame ajeno hasta el siguiente fotograma. Verificado con
  restauración exacta en 5 títulos (FIFA 96, After Burner,
  Spider-Man, BC Racers, Blackthorne). El payload 32X crece:
  estados 32X/Mega-CD 32X de 1.74 o anteriores se rechazan.
- Regresiones de la 1.75 en harness: controles 32X
  Chaotix/Doom/Kolibri/Harrier, batería de nueve 32X, MD9,
  muestra SMS/Game Gear, Sports Pad/3D y batería Mega-CD 28
  (detalle y hashes en el informe de integración; ok-render
  no es «jugable» ni 100 %).

## Novedades de la 1.74

### Abrir ROM de Drive: no solo .zip, y carpeta como .zip

![Abrir ROM, Google Drive y Abrir carpeta en la web 1.74](md2win_1.74_drive.png)

- Efren preguntó si al abrir por Google Drive solo dejaba `.zip`.
  En la web el filtro `accept` listaba todos los formatos
  (`.md .bin .gen .smd .sms .gg .32x .zip .7z`, Mega-CD
  `.cue+.bin .iso .chd`, carátulas), pero en iOS Safari ese
  filtro deja seleccionable en la práctica solo lo que iOS
  reconoce, como `.zip`, y el resto salía en gris.
- **Corregido**: se retira el `accept` de Abrir ROM, Cambiar
  disco e Importar backup; ahora se puede elegir cualquier
  archivo descargado de Drive y valida el código (`.rar`
  sigue con error claro). Probado en Chromium cargando
  sueltos `.gg`, `.sms` y `.bin`, sin errores.
- **Carpeta**: en Drive, Descargar una carpeta te da un
  `.zip`; ábrelo con **📂 Abrir ROM** y ahora se importan
  **todas** sus ROM a la biblioteca (antes solo la mayor),
  probado con un zip de carpeta GG+SMS (2 de 2) y con
  **📁 Abrir carpeta** local. En iPhone no hay selector de
  carpeta: usa ese `.zip`. En escritorio, carpeta
  sincronizada de Drive o Abrir carpeta, y el selector de
  ROM ya listaba todos los formatos más «Todos los archivos».
- Sin cambios de núcleo: After Burner Complete y Soulstar X
  siguen sin causa general probada ni parche a ciegas.

## Novedades de la 1.73

### Google Drive sin claves: abrir, descargar y cargar

![Botones Google Drive y Abrir carpeta en la web 1.73](md2win_1.73_drive.png)

- Por elección de Efren, se retira el selector Picker y **ya no se
  pide Client ID, API key ni App ID**, ni quedan campos de claves
  en Ajustes.
- **Web**: **☁️ Google Drive** abre Drive en una pestaña nueva para
  iniciar sesión y descargar la ROM o carpeta; al volver se abre
  con **📂 Abrir ROM** o el nuevo **📁 Abrir carpeta** local.
  md2win no accede a Drive ni guarda credenciales.
- **Escritorio**: igual que antes, Archivo > **Google Drive
  (carpeta sincronizada)…**.
- Sin cambios de núcleo: After Burner Complete y Soulstar X siguen
  sin causa general probada ni parche a ciegas, y se mantiene la
  comparación completa sistema por sistema.

## Novedades de la 1.72

### Google Drive: elegir ROM o carpeta

![Ajustes de Google Drive en la web](md2win_1.72_drive.png)

- **Web**: botón **☁️ Google Drive** con el selector oficial
  (Google Picker), multiselección de ROMs y carpetas. Solo se
  pide el permiso mínimo `drive.file`: md2win solo accede a lo
  que elijas en el selector, descarga esos archivos a tu
  navegador y los carga por la misma ruta que «Abrir ROM»
  (biblioteca, carátulas, Lock-On y discos incluidos). Una
  carpeta se lee recursivamente (máx. 500 archivos compatibles).
- **Requiere tu propio proyecto de Google Cloud** (gratis),
  porque Google exige credenciales por aplicación: activa
  Drive API y Picker API, crea un Client ID OAuth de tipo web
  con origen autorizado `https://spardahunter.github.io`, una
  API key restringida a `https://spardahunter.github.io/*` y
  `https://docs.google.com/*`, y pega en **Ajustes > Google
  Drive** el Client ID, la API key y el App ID (número de
  proyecto). Se guardan solo en tu navegador. Sin eso, el botón
  lo explica con un error claro en vez de fallar en silencio.
  La conexión de Google Drive en Muse no transfiere
  credenciales a esta web: son flujos OAuth distintos.
- **Escritorio**: Archivo > **Google Drive (carpeta
  sincronizada)…** añade a la biblioteca la carpeta que
  sincronice Google Drive para escritorio.
- Probado en Chromium: sin configurar abre Ajustes con el
  error exacto y guardar las claves funciona; con Picker
  simulado, carpeta → listado → descarga → ROM cargada.
  Acceso/listado/descarga reales validados además con el
  conector Drive de Muse (carpetas GG/32X/MD/SMS y una ROM
  Game Gear ejecutada en harness). El Picker real queda
  pendiente de las credenciales de Efren.

### 32X: After Burner y Soulstar X, discriminantes 1.72

Sin parche integrable y sin prometerlos: en After Burner se
cerraron IRQ/DMA/DREQ/espejos/firmware/ciclos-miss con blanco
idéntico y el diagnóstico `mask12` ni siquiera da el título
correcto; en Soulstar X, un diseño poll-wake por ciclo sin
pasos extra ni borrow más prefetch SH7604 documentado prueba
que el clear borra el mailbox ~183 ciclos antes de que el
slave lea su primer elemento, y la tabla/handler necesarios
no quedan residentes. Refuerza el límite proto dependiente
de la referencia. Auditoría comparativa completa sistema por
sistema (rendimiento, sonido, gráficos, timing, input,
guardado, formatos, web, opciones, estabilidad) sin mejoras
de causa probada pendientes de integrar.

## Novedades de la 1.71

Un único cambio de núcleo de causa probada, semántica general
sin interruptores ni parches por juego: **en el SH-2, el
inmediato de `TRAPA #imm` ES el número de vector**. Con eso
**X-Men (proto, 32X) pasa de la pantalla de debug a gameplay
del nivel 1** en harness, sin quirk ROMDB y sin la decisión
especial que se le pedía a Efren en la 1.70: la conclusión de
entonces («el autor confundió inmediato con vector») estaba
invertida; el autor tenía razón y el error era nuestro.
Diseño retro intacto, sin menús nuevos. Render ≠ jugable en
todo lo que sigue y no se promete el 100 % de ningún sistema.
Se inicia además la **tabla comparativa honesta sistema por
sistema** que pidió Efren (abajo): solo hechos comprobados,
sin inventar datos del otro emulador.

![X-Men proto: título Level 1 / Press start to select level](md2win_1.71_xmen_titulo.png)
![X-Men proto: gameplay Bishop nivel 1](md2win_1.71_xmen_gameplay.png)
![X-Men proto: ninja rojo acercándose con input dirigido](md2win_1.71_xmen_ninja.png)
![Web horizontal sin pantalla completa: el juego llena el alto, controles overlay](md2win_1.71_web_horizontal.png)

### 32X: X-Men jugable — TRAPA #imm es el vector

- **Causa probada con manual y traza propia**: el manual
  SH-1/SH-2 (Hitachi) y las tablas SH7040/SH-2A (núcleo SH-2)
  definen `TRAPA #imm` (código `11000011iiiiiiii`) como
  «PC/SR → pila, `(imm × 4 + VBR)` → PC», es decir
  `PC = *(VBR + imm*4)`, sin desplazamiento. Los «vectores de
  usuario trap 32–63» de la tabla de excepciones son 32–63
  porque el software usa inmediatos 32–63, no porque el
  hardware sume 32. Nuestro `mars.c` hacía
  `exception(s, 32 + d, -1)`: eso es la semántica del
  `TRAP #n` del 68000 (vector 32+n, correcta en `cpu.c`),
  trasplantada por error al SH-2.
- **El proto lo usa a propósito**: único `C341` alineado de
  la ROM, en `020219a4` = `TRAPA #65`, tras programar IPRA
  nivel WDT 4, VCRWDT vector 65 y SR IMASK=4. Entra al
  dispatch del slave por el vector 65 como si fuera la IRQ
  WDT y el dispatch selecciona por el IMASK de entrada el
  scheduler WDT. Ambas tablas de vectores de la ROM llevan
  los vectores 32–63 a la rutina de debug, 64–71 al dispatch
  unificado y el 97 a cero: con el `32+d` antiguo caía en el
  vector 97 = 0 → PC=0 → vagabundeo → debug. Diseño
  deliberado, no bug del proto.
- **Parche**: una línea en `mars.c`,
  `exception(s, (int)d, -1)`, con comentario de manual. Sin
  ROMDB, sin cambio de formato de estado ni de timing
  declarado (los ciclos de TRAPA siguen en 4; el manual da
  8 en SH7040 / 5 en SH-2A según núcleo: anotado en la tabla
  para la comparación de timing, no tocado sin discriminante).
  Tampoco se toca el vector de instrucción ilegal (siempre
  vec4; el hardware distingue vec4 general / vec6 en delay
  slot: anotado, sin evidencia de impacto en ningún título).
- **Evidencia A/B** (mismo binario, interruptor diagnóstico
  en copia aislada): base 1.70 reproducida —título en el
  fotograma 300, debug en el 450, slave con vec97=1 y un
  solo TRAPA imm65—; con la semántica correcta, título
  idéntico en el 300, gameplay Bishop nivel 1 en el 450 y
  ninja rojo acercándose en el 900 con la ruta de input
  (diferencial de movimiento/ataque), slave entrando por
  vec65 (con las IRQ WDT) y vec66/SCI, TRAPA imm65 repetido
  como parte del scheduler, sin vec97 ni vec4. Sin input se
  queda en el título: el Start manda. En la integración
  1.71 se repite con el núcleo final: título f300, Bishop
  f450, ninja f900 (capturas de arriba, inspeccionadas) y
  sin input título en f600.
- **Controles**: 23 títulos 32X con ruta de input de 600
  fotogramas, base contra semántica nueva —Chaotix, Doom,
  Kolibri, Doom Resurrection, Motocross, Spider-Man, Space
  Harrier, Star Wars, Tempo, MKII, NBA Jam, Virtua Racing
  Deluxe, Virtua Fighter, Shadow Squadron, BC Racers,
  Blackthorne, Pitfall, WWF Raw, Metal Head, Darxide, FIFA,
  After Burner y Soulstar X— **todos idénticos en hash,
  colores y RMS, y ninguno ejecuta TRAPA en esa ruta**.
  Nadie dependía del `+32`; el riesgo del cambio se limita a
  títulos que ejecuten TRAPA y en la muestra solo X-Men lo
  hace.

### Lo que sigue atascado: After Burner y Soulstar X (discriminantes 1.71)

Sin parche en ninguno de los dos: no hay causa general
probada y no se integra diagnóstico por dirección ni por
juego. Queda probado qué **no** es, para no repetirlo:

- **After Burner Complete (Japan, USA)** sigue en blanco
  plano (hash y COMM `ffff` como en la 1.70). Mecanismo ya
  probado: el loader termina con `mov.w` en delay slot cuyo
  literal `deae` (así está en la ROM, checksum íntegro) se
  extiende a `ffffdeae`, se OR-ea en la máscara de segmentos
  y el consumer itera entradas basura que machacan
  sysregs/COMM/VDP. El diagnóstico `mask12` (limitar la
  máscara a 12 bits por dirección) da título PRESS START y
  cockpit legibles, pero es un parche por dirección: **no
  se integra**. Descartados en la 1.71 con interruptores
  aislados, todos con el blanco idéntico: caché apagada y
  CCR inicial en varias combinaciones (incl. TW/ID/OD; el
  juego ni escribe CCR ni ejecuta cache-ops antes del
  crash), sync slave-first y pasos pequeños, GBR/SR/boot-
  delay HLE, región PAL (bloqueo de región, no arreglo; la
  referencia confirmada por Efren era la versión Europe),
  extensión de signo sola, saltar el `mov.w` del delay slot
  y calcular su EA desde el destino de rama (da título pero
  cockpit con paleta saturada incorrecta, inspeccionado:
  descartado por evidencia visual y por semántica SH-2).
  Ninguna escritura de slave/68K/DMA parchea el literal, la
  tabla ni la máscara antes del crash. Quedan por
  discriminar: timing fino SH-2 (1 ciclo/instrucción, slice
  de 64, skip de bucles de espera, sin coste de miss),
  niveles/orden de IRQ y su entrelazado con el consumer,
  DMA/DREQ instantáneo dentro del slice, estado inicial
  completo de firmware y decode de espejos sysreg en
  `00004000` (esto último solo no basta).
- **Soulstar X (proto)** sigue en starfield sin progresión.
  Cadena probada: el handler del comando `0c` limpia
  `0x4600` palabras de SDRAM que incluyen mailbox, tabla de
  comandos, handlers y dispatch; ambos SH-2 solo sobreviven
  si sus líneas están residentes en caché. Dos eslabones:
  (1) carrera mailbox por granularidad de sync —el
  diagnóstico poll-wake llega al comando `10`— y (2)
  residencia de caché imposible con la secuencia medida: la
  entrada de tabla del comando `10` se expulsa en el
  streaming del comando `1c` y el handler nunca se llena
  antes del clear, sin relectura posterior. Descartados en
  la 1.71: flush 68K↔SH-2 más fino (empeora), LRU verdadero
  y exacto, área cacheable ampliada, CCR TW/ID/OD, boot sin
  retardo (rompe el handshake), slave-first, bus timing y
  paquete sin caché tipo Pico (ambos SH-2 caen antes).
  Controles Chaotix/Doom/Kolibri idénticos con esos
  diagnósticos. Sin caché, el código/tabla borrados tampoco
  sobrevivirían sin DRC o stubs HLE, así que el gameplay en
  el otro emulador no demuestra una semántica de hardware
  que copiar: puede ser un proto dependiente de residencia
  incidental/DRC. **No hay parche candidato integrable**;
  siguiente paso defendible si Efren quiere seguir: diseño
  sync poll-wake con contabilidad completa + prefetch
  documentado SH7604 y re-medir, o aceptar el límite.

### Web: horizontal sin pantalla completa, texto que se oculta y ajustes auditados

- **Horizontal sin pantalla completa**: en la captura de
  Efren de la 1.70 el juego salía extremadamente pequeño
  centrado, con la toolbar arriba y los controles abajo.
  Ahora, en apaisado bajo (verificado 844×390), la página es
  una columna de todo el alto: **toolbar compacta de una
  fila**, el escenario llena **todo el alto disponible** y
  el canvas llena ese alto conservando el aspecto, con los
  **controles semitransparentes flotando sobre el juego**
  (START/MODE en esquinas, ocultar/mostrar y multitouch
  intactos). Biblioteca y ayuda se ocultan en apaisado bajo
  —girar a vertical para usarlas—; Abrir ROM sigue en la
  toolbar.
- **Texto superior en vista ampliada**: se muestra **5
  segundos y se auto-oculta con fade**; reaparece al tocar
  la zona superior del escenario, al girar (botón ⟳ o el
  móvil) y con cada mensaje nuevo. Los errores no se ocultan.
- **Ajustes auditados uno a uno** (duda de Efren: ¿aplican
  al pulsar?): región, overclock, límite de sprites,
  volumen, filtro/intensidad/señal/alcance y ajustes finos,
  multitap, mando, jugador del pad táctil, controles
  táctiles, puertos 1/2, gafas 3D, cable link GG, mapper/FM
  SMS, trucos, slot y filtros de biblioteca se aplican
  **inmediatamente sin recargar la página** (región y
  mapper/FM recargan el juego, como debe ser), **persisten**
  y sincronizan la UI, ahora con mensaje de confirmación
  («aplicado: …») en el texto superior. Corregidos en la
  auditoría: jugador del pad táctil y mostrar/ocultar
  controles no persistían, el alcance de filtro «global» no
  reaplicaba el filtro global guardado y el filtro de
  biblioteca Mega-CD 32X no se restauraba. Verificado en
  Chromium pulsando cada ajuste y comprobando efecto,
  persistencia y restauración tras recargar. Ojo: multitap,
  periféricos y link GG se aplican al instante pero algunos
  juegos solo los detectan al arrancar (Reiniciar), y eso lo
  dice el mensaje.
- **Carátulas en la biblioteca web**: en la 1.70 la
  biblioteca existía (búsqueda, sistema, colecciones,
  favoritos) pero **sin imágenes**, aunque el README las
  prometía. Ahora al jugar se guarda a los 4 s una
  **miniatura del fotograma** en IndexedDB y se ve en la
  biblioteca; si seleccionas una **imagen sidecar**
  (`.png`/`.jpg`/`.webp` con el mismo nombre que la ROM o
  junto a ella al abrirla) esa manda como carátula y la
  captura automática no la pisa. Todo local, nada se sube;
  al borrar un juego se borra su carátula. En horizontal
  apaisado la biblioteca se oculta para dar el alto al
  juego: gira a vertical para verla con sus carátulas.

### Tabla comparativa honesta sistema por sistema (iniciada en la 1.71)

Comparación pedida por Efren: todo, sistema por sistema
—jugabilidad, rendimiento, sonido, gráficos y demás ejes—,
integrando solo lo probado. Reglas de la tabla: la columna
de md2win es lo que el código y las regresiones de esta
versión demuestran; la del otro emulador (PicoDrive vía
EmulatorJS, la página que Efren cargó) contiene **solo
hechos comprobados** en esta comparación —caché SH-2 no
modelada con CCR inerte, arranque HLE sin firmware con
GBR/VBR/IDL y stubs sintéticos, sync desde el reloj 68K con
slave primero y pasos pequeños, y que After Burner Europe,
Soulstar X y X-Men llegan a gameplay allí—; donde no se ha
comprobado, se dice «no comprobado» y no se afirma nada.
Sin copiar código ajeno (licencia MAME/no comercial del otro
núcleo): solo hechos y semántica de hardware, implementación
propia. La tabla se irá completando sistema por sistema en
las próximas versiones; esta es la primera pasada, centrada
en 32X (el frente abierto) con el resto de ejes declarados.

| Sistema / eje | md2win 1.71 (probado) | PicoDrive/EmulatorJS (solo hechos) | Estado / siguiente |
|---|---|---|---|
| 32X SH-2 TRAPA | **Corregido en 1.71**: inmediato = vector, `PC=*(VBR+imm*4)`; X-Men jugable en harness | X-Men llega a gameplay sin quirk (confirmado por Efren) | Cerrado con semántica de manual |
| 32X excepciones | Ilegal siempre vec4 (HW: vec4 general / vec6 delay slot); ciclos TRAPA 4 (manual 8/5 según núcleo) | No comprobado | Anotado; tocar solo con discriminante |
| 32X caché SH-2 | Real 4 KB 4 vías write-through sin write-allocate, CCR CE/ID/OD/TW/CP, purga asociativa, TAS.B cache-through (1.70); límites: reemplazo edad saturada (no pseudo-LRU exacto), cache-ops NOP, escrituras externas no invalidan la caché propia, sin coste de miss | No modelada: array plano 4 KB, CCR inerte, escrituras directas (coherente por construcción, menos fiel si un juego depende de caché/TW) | Soulstar demuestra que ni con ni sin caché basta; no copiar el modelo plano sin prueba |
| 32X sync 68K↔SH-2 | Ráfagas de 1024 ciclos, slices de 64 master primero, skip de espera/SLEEP, 1 ciclo/instrucción; flush en interacción 68K/línea/audio/estado | Desde reloj 68K, slave primero, pasos pequeños, poll COMM despierta | Riesgo md2win: entrelazado COMM/IRQ/DMA cuantizado; After/Soulstar pendientes de timing fino |
| 32X arranque | Firmware HLE desde cabecera `$3D4`, stacks y VBR de cabecera, SR=`F0`, GBR=0, CCR=1, retardo de firmware 300k ciclos (1.69), M_OK/S_OK+checksum | HLE sin firmware: vectores/stubs sintéticos (go/IDL), GBR/VBR fijados en C | En X-Men no era la causa (VBR y SCI ya correctos); en Soulstar quitar el retardo rompe el handshake |
| 32X gráficos/sonido | Packed/direct/RLE, bit de prioridad de paleta, FM gatea FB/paleta/VDP por lado, espejos sysreg `00004000`/`20004000` iguales; PWM estéreo con FIFO de 3 e IRQ por contador, tick por slice de 64 | No comprobado en detalle (solo que los tres títulos citados renderizan gameplay allí) | Comparar paleta/prioridad y PWM con capturas cuando toque el frente gráfico/sonoro |
| Mega Drive | 68000/Z80/VDP modo 5 shadow/highlight, entrelazado, mid-line, DMA/FIFO, HINT fase de hardware (1.70), SVP, SSF, Lock-On, SRAM/EEPROM I2C, Team Player; fullset local 859, ok-render 762 (no = jugable) | No comprobado en esta comparación | Re-barrido y rutas dirigidas con el núcleo final cuando cierre 32X |
| Master System | Z80, VDP modo 4, FM YM2413 (timbres preset aproximados, no ROM del chip), mappers Sega/Codemasters/Korean/MSX, paddle/phaser/Sports Pad, gafas 3D anaglifo/SBS; fullset 333, ok-render 315, 0 negros | No comprobado | Sports Pad sin calibrar contra hardware; fase intra-línea calibrada con juegos, no medida |
| Game Gear | Ventana 160×144, paleta 12 bits, estéreo PSG, modo SMS en carcasa GG, EEPROM 93C46; fullset 373, ok-render 373/373 en el alcance del barrido | No comprobado | Link real entre dos consolas no modelado (loopback local etiquetado) |
| Mega-CD / combinado | BIOS HLE propia (parcial por diseño), sub-68K, Word RAM 2M/1M, CDC/CDD, CD-DA, PCM RF5C164, ASIC, backup `.brm`, cartucho RAM 128 KiB, cambio de disco en caliente; batería de 28 casos en cada versión | No comprobado | No prometer 100 % fullset Sega CD sin probarlo todo; HLE sigue parcial en juegos no probados |
| Latencia input / frame pacing / VSync / audio sync | Escritorio: runahead opcional de 1 fotograma (menos latencia, más CPU), rebobinado ~12 s; web: AudioWorklet de baja latencia, audio desbloqueado por gesto en Safari. Sin medición de latencia extremo a extremo ni de pacing/VSync contra hardware en esta versión | No comprobado | Pendiente medir con el equipo/iPhone de Efren; no afirmar cifras |
| VDP mid-line / DMA / IRQ / caché / contention | Mid-line y DMA/FIFO modelados, IRQ HINT/VINT con fase corregida (1.70); sin wait states ni contención de bus 32X, DMA auto instantáneo sin robo de ciclos, sin coste de miss de caché | No comprobado (salvo caché SH-2 no modelada, arriba) | Contention/timing fino es el frente abierto de After Burner |
| Guardado: SRAM/EEPROM/estados/RAM cart/backup | `.sav` SRAM/EEPROM persiste entre versiones; estados con identidad de ROM, rupturas declaradas (pre-1.65, 32X ≤1.68) y compatibilidad 1.70↔1.71 probada; backup Mega-CD `.brm` Sega + cartucho RAM import/export; GG EEPROM/Ernie/Nomo por juego | No comprobado | RAM cart sin interruptor para quitarlo; Coloco DX bloqueado sin OTP real (no se inventa) |
| Formatos: ZIP/7z/CHD/multi/lock-on/mappers/regiones | `.zip`/`.7z` escritorio+web (`.rar` error claro; 7z con AES/PPMd/BCJ2/multivolumen no), CHD v5 cdlz/cdzl/cdfl sin padre (web por rangos, caché 8 MiB), `.cue`+`.bin`/`.iso`, multi-disco en caliente, Lock-On con parche del usuario, mappers y región automática EUROPE/`-50`/Japón | No comprobado | Falta `.7z` real creado por Efren por probar |
| Input: multitap/pistola/ratón/Sports Pad/link GG/multitouch | Team Player/EA 4-Way/J-Cart, Menacer/Justifier, Mega Mouse, paddle/phaser/Sports Pad con ratón/toque, link GG loopback (no 2P); web multitouch verificado en Chromium, controles horizontales pequeños/semitransparentes con ocultar/mostrar (1.70) | No comprobado | Multitap táctil 4P en un móvil no viable (pad a 1 jugador); verdictos de Efren pendientes |
| Web: arranque/fullscreen/rotación/Safari/batería | HTML autocontenido WASM, biblioteca IndexedDB, fullscreen/rotación 0/90/180/270 con pad girado, CHD por rangos (~18 MB heap con Sonic CD en Chromium); Safari/iPhone sin confirmación completa de Efren; consumo de batería no medido | EmulatorJS en navegador es la referencia que Efren cargó; resto no comprobado | Pendiente su iPhone: audio sync, unlock Safari, multitouch/fullscreen/rotación reales |
| Shaders/overclock/cheats/rewind/runahead/filtros | Presets CRT/LCD/etc. con 11 controles (web WebGL, escritorio CPU: CRT puede capar fps), overclock 68K ×1/×1.5/×2/×3, Game Genie/PAR + buscador en RAM (ojo checksum/master codes), rewind ~12 s, runahead 1f, filtro Model 1 y ganancias FM/PSG | No comprobado | Medir rendimiento sin shader o pixel perfect; YM2612 sin calibrar contra consola real |
| Estabilidad rutas largas / fullset | Regresiones por versión con juegos reales (MD9, muestra MD, SMS/GG, 32X nueve+muestra, Mega-CD 28) y barridos fullset locales SMS 333 / GG 373 / MD 859 / 32X 38 en sus versiones; ok-render ≠ jugable y rutas largas pueden divergir (negros tardíos declarados) | Solo los tres títulos 32X citados a gameplay | Misma metodología sistema por sistema tras cerrar 32X, como pidió Efren |

### Verificado (regresiones de la 1.71)

- **X-Men dirigido con el núcleo final**: título f300, gameplay
  Bishop f450, ninja acercándose f900 (capturas inspeccionadas,
  arriba); sin input se queda en título f600. Controles de 23
  títulos 32X idénticos base contra semántica nueva (ninguno
  ejecuta TRAPA en esa ruta).
- **Mega Drive**: MD9 exacto (nonblack esperados, MD9 OK) y
  muestra de 10 (Gauntlet, RBI, ISS, Micro Machines 2 J-Cart,
  Cannon Fodder ratón, Back to the Future III, SSF2, Virtua
  Racing SVP, Sonic & Knuckles, Skidmarks) con nb/RMS idénticos
  a la 1.70; Lemmings 2 y Winter Challenge hash idénticos a la
  1.70.
- **SMS/Game Gear**: muestra idéntica a la 1.70 (hash/RMS);
  Sports Pad (3 juegos, move≠quieto), Zaxxon 3D ojos
  anaglifo/SBS y link loopback con valores idénticos a la 1.70
  (incluido su FALLOS 1 preexistente del script en Columns
  loopback, igual en ambas).
- **32X**: nueve juegos hash/RMS idénticos a la 1.70; muestra
  Space Harrier/Tempo/MKII/NBA Jam y controles
  Chaotix/Doom/Kolibri idénticos; Motocross carrera y
  Spider-Man gameplay idénticos; Doom Resurrection move/still
  idénticos a la 1.70 (diferencial de movimiento). After
  Burner sigue blanco y Soulstar X en starfield, como
  declarado.
- **Mega-CD**: batería de 28 casos, 28/28 exit 0 (Sonic CD,
  Final Fight JP/EU, Shining Force guardar/continuar/control,
  Lunar guardar/continuar/Japón, Snatcher sin salto, Keio,
  Silpheed, Fahrenheit, Ecco, Popful, Supreme Warrior swap
  1→2, Surgical Strike y Night Trap 1/2 Mega-CD 32X, entre
  otros). Frente a la 1.70: 399/410 PNG y 27/28 WAV
  idénticos; difieren solo Road Avenger QTE (11 PNG + WAV,
  misma escena FMV viva desplazada en fase, RMS 4559,0→4554,1,
  captura inspeccionada: cockpit QTE correcto, sin negro ni
  corrupción).
- **Estados**: formato sin cambio; estado 32X 1.70 carga en
  1.71 y al revés (hash tras +600 idéntico al de la 1.70),
  ida/vuelta 1.71 e ISS Mega Drive ida/vuelta con hash igual.
- **GUI escritorio** (Xvfb, diseño retro intacto, captura
  inspeccionada): launcher, menús Sports Pad/3D/link y
  Chaotix jugando; GUI171 OK. **Selftest** con caché fría:
  AUTOPRUEBA OK (núcleo compilado desde el PAYLOAD 1.71).
- **Web Chromium** (móvil 390×844 y horizontal 844×390,
  capturas inspeccionadas): vertical sin regresión; horizontal
  sin pantalla completa con canvas 465×349 llenando el alto
  disponible (toolbar compacta de 41 px, aspecto 4/3, pad
  overlay semitransparente, START en esquina), multitouch
  152→24 en vertical/horizontal/pantalla completa,
  ocultar/mostrar, texto superior auto-ocultado a los 5 s
  (opacidad 0) y reaparecido al tocar la zona superior,
  carátula automática y sidecar visibles en biblioteca, y
  auditoría de ajustes pulsando cada uno con efecto
  inmediato, persistencia y restauración tras recargar:
  AUDIT_AJUSTES OK, errores [], WEB171 OK.


### Pendiente y límites de esta fase

- After Burner y Soulstar X siguen sin causa general
  probada (discriminantes arriba); no se promete el 100 %
  del fullset 32X ni de Sega CD.
- Pendiente el veredicto de Efren en su Windows/iPhone:
  X-Men jugable, ISS/Doom Resurrection de la 1.70, fps 32X,
  controles web horizontales, audio sync y unlock de Safari.
- La tabla comparativa queda iniciada y honesta: se
  completará sistema por sistema integrando solo lo probado
  (rendimiento, sonido, gráficos y demás ejes), sin copiar
  código ajeno ni subir ROMs a sitios de referencia.

## Novedades de la 1.70

Dos cambios de núcleo de causa probada, semántica general sin
interruptores ni parches por juego —**fase HINT/V de Mega
Drive** y **TAS.B cache-through en SH-2**—, más la **web
táctil horizontal** que pidió Efren al ver que los botones
tapaban la pantalla. Diseño retro intacto, sin menús nuevos.
Render ≠ jugable en todo lo que sigue y no se promete el
100 % de ningún sistema.

![ISS Deluxe: menú OPEN GAME](md2win_1.70_iss_menu.png)
![ISS Deluxe: partido Inglaterra–Francia con reloj](md2win_1.70_iss_partido.png)
![Doom Resurrection: partida en Area 1](md2win_1.70_doomres_gameplay.png)
![Web horizontal: controles pequeños y semitransparentes, START/MODE en esquinas](md2win_1.70_web_horizontal.png)

### Mega Drive: ISS Deluxe a menú y partido — fase HINT/V

- **Causa probada**: no era Team Player, pad, región ni
  SRAM. Tras PRESS START el juego espera a que cambie un
  contador que solo incrementa su handler HINT si al entrar
  el byte V vale exactamente `$5A` (programa reg10=`$5A` cada
  frame). Nuestra fase antigua disparaba ese HINT en la línea
  91 con V=`$5C`, así que el contador no subía nunca y el
  título quedaba colgado con el VINT vivo.
- **Arreglo general**: el contador HINT decrementa en los
  eventos V=0..224 (V28) / V=0..240 (V30), justo tras subir V
  —el modelo del test de hardware SpritesMind—: en nuestra
  numeración, fin de la última línea de VBlank y fin de las
  líneas activas 0..223/239, sin recarga en la línea 0.
  Recarga en VBlank y al expirar; escribir reg10 no recarga.
  Con reg10=1 sigue disparando en V impares (Lemmings 2
  espera `$CF`) y con reg10=`$5A` dispara en V=`$5A`.
- **Evidencia en harness**: título → menú OPEN GAME →
  navegación → Inglaterra/Francia → estadio → partido con
  reloj 5:00→4:59 y jugadores/HUD/radar en movimiento
  (capturas inspeccionadas; confirmar es C, como dice la
  leyenda en pantalla). Sin input va a la demo attract:
  diferencial probado. También en NTSC y con mando de
  3 botones. Límite honesto: el instante intra-línea del
  HINT sigue siendo nuestro evento HBlank aproximado, no
  H=`$86` exacto; lo corregido es la línea/V, que es lo que
  este juego comprueba.
- **Vigilancia de fase**: Lemmings 2 y Winter Challenge
  cambian de hash por el desplazamiento de fase del raster/
  driver HINT (menú y select-event correctos en ambos,
  capturas inspeccionadas); sin referencia de hardware de
  audio no se declara regresión ni mejora en Winter. El
  resto de controles HINT/HV (Gauntlet, RBI, Sonic, Bubble,
  Combat Cars, Sunset Riders) quedan idénticos.

### 32X: Doom Resurrection jugable — TAS.B bypassa la caché

- **Causa probada**: el mezclador de sonido compartido
  master/slave reclama cada canal con un spinlock TAS.B
  sobre SDRAM. Nuestro TAS.B era cacheable desde que la
  caché real se activó en la 1.68: la línea del slave
  quedaba en `0x80`, el desbloqueo del master en SDRAM le
  era invisible sin coherencia y su TAS reescribía `0x80`
  millones de veces —semáforo bloqueado para siempre y menú
  New Game congelado esperando el ack del comando 6—.
- **Arreglo general**: el ciclo read-modify-write de TAS.B
  siempre bypassa la caché, como dice el manual SH (es el
  semáforo multiprocesador): dirección cacheable se ejecuta
  cache-through; el resto (CCR, estados, timing declarado)
  no cambia.
- **Evidencia en harness**: menú vivo y partida en Area 1
  (spawn AMMO 50 / HEALTH 100 %); con input dirigido
  avanzar/girar/disparar llega a AMMO 41 / HEALTH 41 %,
  mientras quedarse quieto sigue en spawn 50/100 %:
  diferencial move/still probado, capturas inspeccionadas.
  Controles Chaotix/Doom/Kolibri idénticos en hash.

### Web: controles horizontales que no tapan la pantalla

- En horizontal bajo (móvil apaisado, también pantalla
  completa y giro 90/270) cruceta y botones son **más
  pequeños y semitransparentes** (fondo ~42–45 % de opacidad,
  pulsado bien visible), y **START/MODE salen del centro a
  las esquinas**, sobre cruceta y botones: el centro del
  juego queda libre.
- Botón flotante **🎮 Ocultar/Mostrar** en horizontal y
  pantalla completa, sincronizado con la casilla «Controles
  táctiles» de Ajustes (que también sirve en vertical). Al
  ocultar se sueltan los dedos seguidos: ningún botón queda
  pegado.
- Solo CSS/posición y el interruptor: el código multitouch
  por pointerId no se toca. Verificado en Chromium móvil
  horizontal y vertical (ver Verificado); falta el veredicto
  en el iPhone de Efren.

### Cierres sin parche y lo que sigue atascado

- **FIFA Soccer 96 cerrado sin parche**: las filas `BBBB…`
  eran la pantalla SELECT PASSCODE con los índices por
  defecto a cero (tabla de passcode sin vocales, `tabla[0]=B`,
  primera B amarilla de cursor), no corrupción de menú ni de
  texto. La misma ruta llega a menú limpio SELECT MODE /
  FRIENDLY / LEAGUE / TOURNAMENT / PLAYOFFS / OPTIONS /
  RESTORE. Render de passcode/menú probado; jugabilidad
  completa no declarada.
- **After Burner sigue en blanco, mecanismo probado sin
  causa general**: una máscara de paleta `ffffdeae` hace que
  el consumidor copie segmentos basura sobre COMM/VDP y
  machaque el estado (blanco desde el fotograma 33). Un
  diagnóstico que enmascara a 12 bits llega a título y
  cockpit, pero es un AND por dirección concreta y **no se
  integra** como arreglo: falta probar por qué en hardware
  esa máscara difiere.
- **X-Men (proto) sigue en debug, quirk pendiente de
  Efren**: ambas tablas de vectores de la ROM tienen el
  vector 97 a cero y el código hace TRAPA #65 esperando
  entrar como la IRQ WDT de vector 65 (el autor confundió
  inmediato con vector; debió ser TRAPA #33). No hay
  semántica general que lo justifique sin inventar datos
  del juego: solo un quirk explícito por ROM, **no aprobado
  y no integrado**.
- **Soulstar X reabierto, causa parcial probada**: carga en
  otro emulador (Efren), así que el cierre de la 1.69 como
  proto roto queda retirado. Lo probado: el master limpia
  SDRAM incluido el mailbox antes de que el slave lea sus
  17 palabras (carrera por granularidad de sincronización)
  y la residencia en caché de tabla/handler tras el clear
  decide quién sobrevive; un modelo poll-wake + prefetch de
  diagnóstico avanza hasta el comando siguiente con
  controles idénticos, pero tal cual no es integrable sin
  un diseño de sincronización con contabilidad de ciclos.
  Sin parche en la 1.70 y sin declarar título/gameplay.

### Verificado (regresiones de la 1.70)

- Dirigidos: ISS menú OPEN GAME (f2400) y partido Inglaterra-Francia
  0-0 con reloj 4:59 (f6000, capturas inspeccionadas); Doom
  Resurrection con movimiento AMMO 41 / HEALTH 41 (f3900) frente a
  quieto en spawn 50/100. Jugables en harness.
- Mega Drive: regresión de 9 casos exacta; muestra amplia con
  píxeles no negros idénticos (RMS varía décimas por la fase en
  Gauntlet/Skidmarks). Lemmings 2 y Winter Challenge: menú/selección
  correctos, hash distinto por la nueva fase HINT (Winter mismo
  hash de imagen, RMS 501.0 a 501.8). Sports Pad/3D: valores
  idénticos a la 1.69 (el «FALLOS 1» de ese script ya salía en
  la 1.69 con los mismos valores: es su criterio de ojos, no
  una regresión).
- Master System/Game Gear: muestra idéntica a la 1.69.
- 32X: nueve juegos con hash/RMS idénticos a la 1.69; muestra
  Space Harrier/Tempo/Mortal Kombat II/NBA Jam y controles
  Chaotix/Doom/Kolibri idénticos; Spider-Man idéntico; Motocross
  sigue en carrera split-screen.
- Mega-CD/combinado: batería de 28 casos completa, 385/410 PNG y
  25/28 WAV idénticos a la 1.69; Silpheed (19 PNG) y SoulStar
  (6 PNG) difieren por desplazamiento de fase de la escena viva
  (capturas comparadas, misma escena), Night Trap WAV con mismo
  tamaño/RMS y fase de muestras desplazada. Sin pantallas negras
  ni corrupción nueva.
- Estados guardados: 1.69 a 1.70 y vuelta cargan (mismo tamaño
  de payload); ida/vuelta 32X e ISS con hash idéntico tras
  cargar y avanzar 600 fotogramas.
- Escritorio: GUI real en Xvfb con diseño retro intacto,
  Chaotix abierto por la ruta real y menús Sports Pad/3D/link
  invocados; autoprueba `--selftest` con caché fría OK.
- Web: controles táctiles verificados en Chromium móvil
  vertical y horizontal, también a pantalla completa
  horizontal (pequeños/semitransparentes —cruceta 47 px y
  botones 45 px a 844×390, fondo al 42–45 %—, START/MODE en
  esquinas, ocultar/mostrar sincronizado con Ajustes y
  multitouch START+derecha+B soltando un dedo sin soltar los
  demás; capturas inspeccionadas, errores de consola []).
  Pendiente el veredicto en el iPhone de Efren.

### Pendiente y límites de esta fase

- After Burner (causa general de la máscara), X-Men (quirk
  por decidir por Efren) y Soulstar X (modelo de
  sincronización/prefetch/arbitraje) siguen abiertos; el
  desbloqueo 32X no está cerrado y no se promete el 100 %.
- Fase HINT: Lemmings 2/Winter cambian de hash por fase
  (menús correctos); el instante intra-línea sigue
  aproximado. Falta el veredicto de Efren en Windows/iPhone:
  ISS y Doom Resurrection en su equipo, fps 32X con caché
  real + TAS, y los controles web horizontales en su móvil.
- Estados: la 1.70 no cambia el formato (1.69↔1.70 carga en
  ambas direcciones); los rechazos declarados de versiones
  anteriores siguen igual.

## Novedades de la 1.69

Tres cambios integrados, solo los de causa probada, todos
semántica general 32X sin interruptores ni parches por juego:
**DMA DREQ-PWM con ritmo**, **tiempo de firmware** en el
arranque SH-2 y **SCI cruzado** master↔slave. Diseño retro
intacto, sin menús nuevos. Render ≠ jugable en todo lo que
sigue y no se promete el 100 % de ningún sistema.

![Motocross Championship: título PRESS START](md2win_1.69_motocross_titulo.png)
![Motocross Championship: carrera split-screen con HUD](md2win_1.69_motocross_carrera.png)
![Doom Resurrection: título](md2win_1.69_doomres_titulo.png)
![Doom Resurrection: menú New Game sobre gameplay con HUD](md2win_1.69_doomres_menu.png)

### 32X: Motocross jugable — tiempo de firmware en el arranque

- **Causa probada**: el master SH-2 pone FM=1 nada más arrancar
  y espera COMM0=5; el init del 68K limpia FM después. Nuestro
  HLE arrancaba el código de usuario SH al instante de escribir
  RES, antes de que el 68K acabara su init, así que el `bclr`
  del 68K borraba el FM del SH y quedaba FM=0 para siempre:
  logo SEGA estático con música, sin escrituras al framebuffer.
  En hardware el firmware tarda (seguridad, test/limpieza
  SDRAM, checksum, copia) y el usuario arranca después de esos
  `bclr`, con su FM sobreviviendo. Umbral medido con
  discriminante: 100k ciclos SH sigue en logo, 200k–2M título
  limpio.
- **Modelo integrado**: tras RES de cartucho, la ejecución de
  usuario y la entrega de M_OK/S_OK esperan un tiempo de
  firmware fijo de **300 000 ciclos SH-2 (~13 ms, menos de un
  fotograma)**. No se presenta como constante de hardware
  medida: es el orden del trabajo de firmware, sobre el umbral
  probado con margen. Entregar M_OK al instante con el usuario
  parado rompía Chaotix y Virtua Fighter (negro: el 68K sigue
  tras M_OK y espera respuesta SH fuera de su ventana), por eso
  el handshake llega al final del retardo como en hardware. El
  arranque Mega-CD 32X por `_CD_`, con el 68K ya inicializado,
  no se retarda. El resto pendiente viaja en los save states.
- Resultado dirigido: título PRESS START y menú
  MODE/PLAYERS/LEVEL/MUSIC limpios, selección de moto y
  **carrera split-screen con HUD TIME/LAPS/SPEED**; con B
  acelera y cambian velocidad y posición frente a no acelerar
  (diferencial de input): **jugable en harness**, sin afirmar
  partida completa.

### 32X: Doom Resurrection llega al menú — DMA DREQ-PWM con ritmo

- **Causa probada**: el slave programa DMA1 con DREQ PWM para
  316 muestras; nuestro `dma_run` transfería 4 palabras por
  slice de 64 ciclos y el bloque acababa en ~5k ciclos cuando
  el ritmo real lo marca el PWM (ciclo 1045, FIFO de 3): la IRQ
  de fin de DMA se repetía sin parar, el slave nunca volvía a
  limpiar COMM2 y el master esperaba para siempre tras S_Init
  (negro).
- **Arreglo general**: el DMA DREQ-PWM solo transfiere cuando
  el FIFO PWM destino puede aceptar, revisado por
  transferencia según destino —`$4034`=L, `$4036`=R,
  `$4038`=mono (ambos), y una transferencia larga a L/R escribe
  dos registros—; si el FIFO está lleno no transfiere en ese
  slice y se reintenta tras el tick PWM. Es la semántica del
  pin DREQ1, sin tope fijo. WWF WrestleMania, otro usuario de
  DMA→PWM en el slave, progresa más en la intro que en la 1.68
  en la misma ruta.
- Resultado: título DOOM con fuego y **menú New Game / Load
  Game / Save Game / Join Game sobre gameplay con HUD** (AMMO
  50, HEALTH 100 %, ARMOR 0 %). **No se declara jugable**: el
  menú queda congelado desde ahí en todas las rutas dirigidas
  probadas (también en el discriminante aislado): el master
  espera que el slave limpie un comando de sonido posterior y
  ese segundo bloqueo aún no tiene causa probada. Queda
  declarado, sin parche a ciegas.

### 32X: SCI cruzado — X-Men despierta al slave y cae en debug

- **Causa probada**: en 32X los SCI de master y slave están
  conectados entre sí. X-Men (proto) configura el master para
  transmitir y el slave para recibir con IRQ nivel 5; nuestro
  núcleo leía el SCI como 0 e ignoraba escrituras, el slave
  dormía para siempre, la cola de tareas nunca se consumía y
  el contador del master acababa en trap tras Start.
- **Semántica general integrada**: registros SMR/BRR/SCR/TDR/
  SSR/RDR/SCMR por CPU, SSR con TDRE+TEND al reset y flags de
  escritura-0-limpia; limpiar TDRE con TE=1 transmite TDR al
  peer, que recibe en RDR con RDRF (+ORER si no había leído) e
  IRQ de recepción si RIE=1, nivel de IPRB y vector de VCRA
  como programa el juego. Tiempo de transmisión escalado por
  BRR y divisor SMR (32 ciclos en el ajuste más rápido; no es
  el divisor exacto de reloj del SH7604). TXI/TEI/ERI y DMA por
  RXI/TXI no están modelados. El estado SCI viaja en los save
  states (los estados 32X de ≤1.68 se rechazan, ver Estados).
- Resultado honesto: el slave **despierta y consume la cola**
  como en hardware, pero el proto salta después por
  `TRAPA #65` al vector 97, que está vacío en su tabla, y cae
  en su pantalla de debug (SLAVE: GENERAL ILLEGAL INSTRUCTION,
  PC=0). No hay semántica SH-2 que justifique redirigir ese
  trap: solo un quirk explícito por ROM lo desbloquearía, y
  **no se ha integrado sin la aprobación de Efren**. X-Men
  sigue sin gameplay en esta versión.

### Cierres sin parche y lo que sigue atascado

- **Soulstar X (proto) cerrado como racy/roto en hardware** en
  ese punto, sin integrar warmup de firmware: el CCR de
  arranque real es 0x01 como ya se asumía, y la línea de tabla
  que el dispatch necesita tras un clear cache-through es
  expulsada ya al tercer fill del streaming del comando
  anterior, con caché vacía, con residuo de firmware o con
  cualquier LRU inicial probado. Sin parche por juego.
- **ISS Deluxe**: los paneles del título son un bitmap foto con
  dither fuerte tal como se descomprime (mismo camino de datos
  que escenas foto limpias, paleta de foto, sin revuelto de
  tiles); no hay corrupción del núcleo probada ni parche. El
  no-avance título→menú es igual con y sin Team Player: no es
  el multitap. No se declara ISS jugable.
- **After Burner** blanco y **FIFA 96** menú corrupto siguen
  sin causa probada y sin parche (en FIFA la capa corrupta es
  el framebuffer 32X, no Mega Drive; falta discriminar la causa
  del texto). Ninguno se declara desbloqueado.

### Verificado (regresiones de la 1.69)

- 32X nueve de Efren a 1800 fotogramas: hash idéntico a la
  1.68 en 8/9 (Star Wars, Pitfall, T-MEK, Shadow Squadron,
  Kolibri, Chaotix, Virtua Racing Deluxe, Virtua Fighter);
  Primal Rage difiere solo en fase de escena (gameplay limpio
  inspeccionado en dirigido) y el RMS varía en décimas por fase
  de audio en varios. Controles Chaotix/Doom/Kolibri con input
  a 600 fotogramas: hash idéntico a la 1.68. Muestra extra
  (Space Harrier, Mortal Kombat II, NBA Jam T.E.) hash idéntico;
  Tempo y WWF WrestleMania progresan más en su intro que en la
  1.68 en la misma ruta. Spider-Man dirigido a menú
  START/OPTIONS y gameplay. Estado Chaotix ida y vuelta
  idéntico tras cargar; estado 1.68 rechazado con mensaje claro.
- Dirigidos: Motocross título/menú/carrera inspeccionados con
  diferencial de aceleración; Doom Resurrection título/menú
  inspeccionados y menú congelado declarado; X-Men debug tras
  Start declarado. Tiempos orientativos en máquina compartida
  contendida: Motocross ~20,4, Chaotix ~20,0 y Doom ~14,2
  ms/fotograma (no es el equipo de Efren).
- Mega Drive 9/9 con nonblack exactos de la 1.68 y muestra
  representativa (Gauntlet, RBI 94, ISS, Micro Machines 2,
  Cannon Fodder, BTTF3, SSF2, Virtua Racing SVP, Sonic &
  Knuckles, Skidmarks) OK. SMS/Game Gear: muestra idéntica a la
  1.68 (hash/RMS) y Sports Pad/3D/link con los mismos valores
  que en la 1.67.
- Mega-CD: batería completa 28/28 con exit 0 y, frente a la
  1.68, **410/410 PNG y 28/28 WAV idénticos** (incluidos los
  combinados Mega-CD 32X; el retardo de firmware no se aplica
  al arranque `_CD_`).
- Autoprueba con caché fresca OK (1.69), GUI Tk real en Xvfb
  con launcher retro intacto y Chaotix, y web en Chromium móvil
  390×844 (Zaxxon anaglifo, multitouch, sin errores).

### Pendiente y límites de esta fase

- El veredicto de Efren en su Windows: fps 32X con la caché
  real de la 1.68 (sigue pendiente) y con estos cambios, y si
  Motocross/Doom Resurrection se comportan igual en su equipo.
- Decisión de Efren: quirk explícito TRAPA #65→vector 65 solo
  para el proto de X-Men (desbloquearía su gameplay en harness,
  pero es una muleta por ROM, no semántica), o dejarlo en debug
  como en hardware.
- Doom Resurrection: segundo bloqueo en el menú (comando de
  sonido sin limpiar) por discriminar. After Burner y FIFA 96
  sin causa. ISS menú/partido sin ruta. Soulstar X cerrado
  racy. No se promete el 100 % de 32X ni de ningún sistema.

## Novedades de la 1.68

Dos cambios integrados, solo los de causa probada: la **caché
SH-2 real** en 32X/Mega-CD 32X y el **arranque del paquete
Team Player** que desbloquea el Start de ISS Deluxe con
multitap. Diseño retro intacto, sin menús nuevos. Render ≠
jugable en todo lo que sigue y no se promete el 100 % de
ningún sistema.

![ISS Deluxe con Team Player: título tras aceptar Start](md2win_1.68_iss_titulo_tp.png)
![Spider-Man 32X: escena 3D de ciudad con Start tardío](md2win_1.68_spiderman_ciudad.png)
![Spider-Man 32X: menú START/OPTIONS](md2win_1.68_spiderman_menu.png)
![Spider-Man 32X: gameplay de lucha con HUD](md2win_1.68_spiderman_gameplay.png)
![Knuckles' Chaotix con caché SH-2 real](md2win_1.68_chaotix_cache.png)
![Doom 32X con caché SH-2 real](md2win_1.68_doom_cache.png)

### 32X: caché SH-2 real (siempre activa, sin interruptores)

- Hasta la 1.67 la caché era simplificada: sin líneas, todo al
  respaldo. Ahora es la del SH7604: **4 KB, 4 vías × 64
  entradas × 16 B, write-through sin write-allocate**,
  tag/entrada por bits de dirección, CCR con CE/ID/OD/TW/CP/
  WAY (en TW las vías 0/1 son la RAM privada de 2 KB y solo
  reemplazan las 2/3), purga asociativa, array de direcciones
  legible/escribible y el array de datos como almacenamiento
  de las líneas. El firmware HLE deja CE=1 al arrancar como el
  real; la caché se **limpia en arranque y reset** (sin líneas
  del juego anterior) y su estado completo **viaja en los
  save states** (ida y vuelta probada con caché caliente; los
  estados 32X/Mega-CD 32X de ≤1.67 se rechazan por tamaño con
  mensaje claro, ver Estados).
- Probada antes de integrar en batería aislada: los nueve
  juegos de regresión en ruta con input y control sin input,
  **18/18 pares idénticos** (hash/nb/RMS) contra la 1.67. Al
  integrar se repitió la batería completa (ver Verificado).
  Soulstar X ejecuta desde caché pero **sigue sin
  desbloquear**: con LRU exacto y timing documentado muere en
  el dispatch porque el streaming de un comando expulsa la
  línea de tabla; puede ser racy en hardware o depender de
  estado de firmware no modelado. No se integraron el LRU
  exacto, el arbitraje de bus ni el prefetch: sin batería
  completa y sin desbloqueo no entran.
- **Rendimiento provisional**: en la máquina compartida la
  caché costó del orden de +5…11 % de CPU por fotograma en la
  mayoría de la batería (Kolibri ~−19 %) en una repetición,
  sin reps completas por contención. No es una promesa de fps:
  falta el veredicto de Efren en su Windows, que es donde el
  32X iba justo.

### Mega Drive: Team Player, el Start de ISS Deluxe

- **Causa probada**: el lector de ISS descarta 2 nibbles de
  cabecera y lee tipos y datos; nuestro Team Player no
  construía el paquete al caer TH con TR=0 y lo construía al
  subir TR presentando $F, así que el juego descartaba F,F y
  todo quedaba desplazado 2 nibbles: el Start del jugador 1
  caía fuera de su slot y los botones fantasma saltaban la
  intro. Arreglo general, no por juego: **habilitar TR de
  salida con TH=0 y TR=0 también arranca el paquete**
  presentando ya el primer nibble; cada conmutación de TR
  avanza uno. Gauntlet (habilita TR con TR=1, paquete en
  curso) y RBI 94 quedan con menú **idéntico** a la 1.67.
- Resultado: con Team Player en puerto 1 ISS ya hace la intro
  completa como sin multitap y **Start en el título es
  aceptado**, con estado final idéntico al de sin multitap en
  la misma ruta (captura inspeccionada: título sin PRESS
  START). **No se declara ISS jugable con Team Player**: la
  ruta de menú posterior no avanzó en harness y las banderas
  inferiores siguen sin causa probada (sin referencia de
  hardware no se parchean).

### Spider-Man 32X: no estaba atascado

- Era artefacto de ruta: con Start solo al principio se
  quedaba en logo/copyright. Con **pulsos de Start tardíos**
  progresa a escena 3D de ciudad, menú START/OPTIONS limpio,
  periódico y **gameplay de lucha con HUD** (capturas
  inspeccionadas, input dirigido). Sale de la lista de
  atascados en logo sin gameplay; no se afirma partida
  completa ni se tocó código por él.

### Lo que sigue atascado (sin parche a ciegas)

- **Doom Resurrection** negro: deadlock COMM0 en su ruta
  SRAM/SSF y negro también sin ella. **After Burner** blanco:
  bits altos de la máscara de paleta bloquean (probado
  enmascarando a mano sale título corrupto, no es arreglo).
  **Motocross** logo SEGA estático con música: FM=0 sin
  escrituras al framebuffer, el heap no es el único
  bloqueante. **X-Men proto** excepción SH-2 tras Start (FEN
  descartado). **FIFA 96** menú corrupto con swap correcto.
  **Soulstar X** starfield sin progresión (ver caché). Ninguno
  se declara desbloqueado y ninguno lleva parche por juego.

### Verificado (regresiones de la 1.68)

- Sintético de caché sin ROM comercial (19 comprobaciones):
  CE=1 al arrancar, miss rellena, hit sirve línea obsoleta sin
  purga como hardware, cache-through ve el respaldo, purga
  asociativa, write-through con hit y sin write-allocate, CP
  purga y se autoclear, OD no rellena datos pero el fetch sí
  con ID=0, array de direcciones tag+valid, TW sin líneas en
  vías 0/1 y reset sin líneas stale. Todo OK.
- 32X: los nueve de Efren (Star Wars, Pitfall, T-MEK, Shadow
  Squadron, Primal Rage, Kolibri, Chaotix, Virtua Racing
  Deluxe, Virtua Fighter) a 1800 fotogramas con hash/nb/RMS
  **idénticos a la 1.67**, más la batería aislada previa
  18/18 pares idénticos con input y control sin input.
  Capturas inspeccionadas de Chaotix en gameplay y Doom en
  selección de dificultad con la caché activa. Spider-Man
  dirigido a ciudad/menú/gameplay (ver arriba). Estado
  Chaotix ida y vuelta con caché caliente idéntico tras
  cargar y estado 1.67 rechazado con mensaje claro.
- Mega Drive 9/9 con nonblack exactos de la 1.67 y muestra
  representativa (Gauntlet, RBI 94, ISS, Micro Machines 2
  J-Cart, Cannon Fodder ratón, BTTF3, SSF2, Virtua Racing
  SVP, Sonic & Knuckles y Skidmarks) OK; solo ISS cambia
  (nb/RMS) por el arreglo Team Player, y Gauntlet/RBI con
  Team Player quedan idénticos a la 1.67 en menú dirigido.
- SMS/Game Gear: muestra (Alex Kidd, Space Harrier 3-D, Sonic
  SMS, Sonic GG, Columns GG, Faceball, Castle of Illusion
  modo SMS) con hash/RMS idénticos entre núcleo 1.67 y 1.68.
- Mega-CD: batería completa **28/28 exit 0** con el núcleo
  final, comparada con la 1.67: **410/410 PNG y 28/28 WAV
  idénticos**, incluidos los combinados Mega-CD 32X (Supreme
  Warrior con cambio de disco, Surgical Strike y Night Trap).
- Autoprueba con caché fresca OK (compila el núcleo 1.68 y
  pinta el azul esperado), GUI Tk real en Xvfb con el diseño
  retro intacto (biblioteca, menús, Chaotix abriendo y
  avanzando fotogramas) y web en Chromium móvil 390×844 con
  Zaxxon 3-D en anaglifo, multitouch y sin errores de
  consola. Chromium emulado, no iPhone/Safari.

### Pendiente y límites de esta fase

- Veredicto de Efren: **fps 32X en su Windows con la caché
  real** (es el riesgo de esta versión), un `.7z` real creado
  por él, audio NTSC de Virtua Racing, calibrar el Sports Pad
  con ratón real, gafas 3D en su pantalla y web en su iPhone
  (multitouch, fullscreen, rotación, audio Safari).
- ISS Deluxe: Start con Team Player aceptado, menú/partido
  con TP y banderas sin cerrar. Desbloqueo 32X en curso con
  seis títulos (Doom Resurrection, After Burner, Motocross,
  X-Men, FIFA 96, Soulstar X), no cerrado.
- Caché sin coste de miss ni LRU exacto; timing 32X sigue
  aproximado. Link GG real entre dos consolas sin modelar
  (solo loopback etiquetado).
- Todo lo demás de Límites honestos sigue vigente: ok-render
  no es jugable y Mega-CD HLE es parcial.

## Novedades de la 1.67

Frente de residuales tras los barridos: Mega Drive (Skidmarks,
Gauntlet, Winter Challenge, ISS), Master System/Game Gear
(Sports Pad, gafas 3D, cable link, EEPROM/Nomo, estáticos,
homebrew) y diagnóstico 32X sin integrar toggles sin probar.
Diseño retro intacto; solo entradas nuevas en los menús de
siempre. Render ≠ jugable en todo lo que sigue y no se promete
el 100 % de ningún sistema.

![Super Skidmarks: registro limpio sobre el paisaje](md2win_1.67_skidmarks_registro.png)
![Great Ice Hockey con Sports Pad: selección de periodo](md2win_1.67_hockey_sportspad.png)
![Sports Pad Football: selección de equipo CPU](md2win_1.67_football_sportspad.png)
![World Soccer con Sports Pad: selección de equipo](md2win_1.67_worldsoccer_sportspad.png)
![Zaxxon 3-D: anaglifo rojo/cian de los dos ojos retenidos](md2win_1.67_zaxxon_anaglifo.png)
![Zaxxon 3-D: lado a lado (izquierdo | derecho)](md2win_1.67_zaxxon_sbs.png)

### Mega Drive: Skidmarks y tres cierres sin parche

- **Super Skidmarks, causa probada y parche general**: el fondo
  del registro salía con fragmentos de tiles porque el juego
  deja un tamaño de plano inválido (64×128 = 8192 celdas, más
  de las 4096 de la name table) con scroll vertical apuntando a
  filas que son datos de tiles. El VDP ahora envuelve la altura
  a `4096/ancho` cuando el plano supera 4096 celdas: registro
  limpio (REGISTRATION/PRESS START sobre el paisaje) y attract
  idéntico. Sintético sin ROM comercial: los tres tamaños
  inválidos (64×128, 128×64, 128×128) pasan y los válidos
  quedan intactos; controles reales base vs parche idénticos.
  No es un parche por juego: cualquier título con tamaño
  inválido cambia de render, que es la semántica buscada.
- **Gauntlet 4, cerrado sin parche**: el negro del input
  genérico tras las tablas es la transición del ciclo attract
  (~480 fotogramas: tablas → LEGEND → negro → tablas), no un
  atasco. Menú = select player/name entry, Start = LEVEL 1,
  Team Player entra. No se afirma gameplay completo.
- **Winter Challenge, cerrado sin parche** (era Winter
  Challenge, no Olympic Winter Games): el RMS de audio «a la
  mitad» comparaba escenas distintas (GIANT SLALOM gameplay
  con la fase HINT antigua frente a SELECT TRAINING EVENT con
  la actual); en la misma escena el RMS es el mismo y la fase
  antigua deja Lemmings 2 en negro, así que se mantiene
  HINT+1. La escucha real sigue siendo veredicto de Efren.
- **ISS Deluxe, límite honesto**: las banderas inferiores se
  ven con textura de ruido, pero el descompresor del juego
  reimplementado produce byte a byte lo que hay en VRAM y la
  paleta coincide con su buffer: no hay evidencia de
  corrupción del núcleo y no se parchea a ciegas. Si Efren
  aporta una referencia de hardware de cómo deben verse, se
  reabre. Hallazgo aparte sin resolver: con Team Player en el
  puerto 1 el juego salta la intro y Start no entra en el
  título, así que **no se afirma ISS jugable con Team Player**.

### Master System: Sports Pad y gafas 3D

- **Sports Pad** (periférico 6 en Controles > Puerto 1/2,
  escritorio y web): protocolo probado por la rutina idéntica
  en los 3 juegos oficiales (Great Ice Hockey, Sports Pad
  Football, World Soccer; Great Soccer discriminado: no lo
  usa). TH conmuta los nibbles X/Y con signo NEG, TL/TR son
  los botones. En escritorio se mueve con el ratón sobre la
  imagen (clic = botón 1) y la cruceta también empuja; en web
  arrastrando el toque sobre la pantalla. Probado en harness:
  Hockey mueve el cursor de banderas y llega a partido en
  pista, Football hace scroll de equipos y el campo difiere
  derecha/izquierda/quieto, World Soccer detecta el pad al
  arrancar y entra en modo sports. **Signo y sensibilidad sin
  calibrar contra hardware**: 1 píxel de framebuffer = 1
  cuenta y la cruceta empuja a velocidad fija; falta que
  Efren lo calibre con su ratón real. Dos Sports Pads a la
  vez en partido 2P no están probados.
- **Gafas 3D** (Vídeo > Gafas 3D SMS en escritorio, selector
  en Ajustes en web): el núcleo latchea el ojo de la escritura
  `$FFF8-$FFFB` bit0 (1 = izquierdo abierto, 0 = derecho) y
  el frontend retiene el fotograma de cada ojo tal como lo
  marca el juego, componiendo **anaglifo rojo/cian** o **lado
  a lado (SBS)**. Los 8 títulos (Blade Eagle, Line of Fire,
  Maze Hunter, Missile Defense, Out Run 3-D, Poseidon Wars,
  Space Harrier 3-D, Zaxxon 3-D) escriben ~1 vez por
  fotograma alternando; Line of Fire no activa el modo 3D por
  defecto (160 escrituras). Captura de Zaxxon 3-D en gameplay
  con la nave desdoblada rojo/cian y en SBS. La captura de
  pantalla (F12) guarda la composición si el modo está activo.

### Game Gear: cable link en loopback honesto

- Selector **Cable link GG** (Controles en escritorio, Ajustes
  en web), **apagado por defecto**: sin cable, el estado serie
  pone el bit2 de error al habilitar TON/RON (documentado) sin
  regresión en la muestra. En **loopback local** la consola se
  escucha a sí misma (serie UART con baud 4800-300, estado,
  NMI al recibir y paralelo cruzado 0↔2, 1↔3, 4↔5, 6↔6): los
  juegos reaccionan (Faceball hace handshake consigo y espera,
  Baku Baku muestra CHECK CARTRIDGE, Squinky Tennis sigue
  esperando al compañero) pero **no es 2 jugadores ni un cable
  real**. El diseño para 2P real sería dos instancias
  puenteadas por el frontend (2 procesos en escritorio, 2
  módulos WASM en web), que el núcleo singleton actual no
  puede alojar; queda documentado, no vendido como hecho.

### EEPROM/Nomo, estáticos y homebrew: documentado

- **Guardar real y continuar probados** en los 4 (Majors Pro
  Baseball, World Series Baseball V1.1 y '95 con EEPROM 93C46
  y Nomo con SRAM): crear el pennant deja un backup de 48
  bytes no-$FF y, recargando en proceso nuevo, PENNANT
  CONTINUE llega a standings y selección batter/pitcher; sin
  backup, CONTINUE no hace nada en los 4 (control). No
  ejercitado: guardar tras jugar un partido ni el EDIT
  completo.
- **16 estáticos tardíos SMS sin patrón de núcleo**: dirigidos
  3600 fotogramas, 8 progresan (ALF, Basket Ball Nightmare,
  California Games II, GP Rider, Great Baseball, Pro Yakyuu,
  Rampart, Monopoly) y 8 quedan en menú/nombre/selección con
  ese guión (American Baseball/Reggie Jackson, Micro Machines,
  Parlour Games, Populous, R.C. Grand Prix, Trivial Pursuit,
  WWF). Ninguno negro, corrupto ni colgado; sigue sin ser
  prueba de jugabilidad completa de cada título.
- **Homebrew silenciosos que no deben sonar**: Digger Chan y
  Pong Master 4k hacen 0 escrituras PSG en NTSC y PAL y su ROM
  no contiene OUT a PSG. El silencio es del homebrew.

### 32X: diagnóstico sin integrar, desbloqueo en curso

- El diagnóstico aislado de los restantes **no encontró causa
  probada integrable** y en la 1.67 **no se integró ningún
  toggle 32X sin probar** (pri13, fen, rv, caché real y
  ssf32x quedan hipótesis; aplicarlos a ciegas sería lo
  contrario de la metodología). Patrones por título, como
  diagnóstico y no como arreglo: Doom Resurrection, FIFA
  Soccer 96 y Spider-Man tienen imagen en el framebuffer que
  no se muestra o se muestra corrupta; Soulstar X apunta a la
  caché SH-2 real (un clear cache-through sobrescribe código
  que en hardware seguiría en caché); Motocross a un
  off-by-one de heap que pone a cero el byte alto de un
  puntero; After Burner a una máscara de segmentos de paleta
  corrupta que copia más allá de la tabla; X-Men proto a un
  trap deliberado cuando un contador llega a 127 sin que el
  main lo limpie. **El desbloqueo 32X (y el Start de ISS con
  Team Player) sigue en curso en un frente paralelo, no
  cerrado**; esta versión no lo espera ni lo promete.

### Verificado (regresiones de la 1.67)

- Sintéticos sin ROM comercial: plano inválido (3 inválidos
  envuelven, 3 válidos intactos) y Sports Pad/gafas/link
  (nibbles puerto A/B con signo, ojo 3D con copia en RAM
  intacta, TX con baud/estado/RX, paralelo cruzado, bit2 sin
  cable), todo OK.
- Mega Drive 9/9 con nonblack exactos de la 1.66 y muestra
  representativa (Gauntlet, RBI 94, ISS, Micro Machines 2
  J-Cart, Cannon Fodder ratón, BTTF3, SSF2, Virtua Racing
  SVP, Sonic & Knuckles y Skidmarks) con nb/RMS idénticos a
  la 1.66 salvo el registro de Skidmarks, que es el arreglo.
- SMS/Game Gear: muestra (Alex Kidd, Space Harrier 3-D, Sonic
  SMS, Sonic GG, Columns GG, Faceball, Castle of Illusion
  modo SMS) con hash/RMS idénticos a la 1.66 sin cable ni
  periférico nuevo; Sports Pad dirigido difiere del control
  quieto en los 3 juegos y Zaxxon 3-D retiene ambos ojos
  (1802 escrituras de ojo en 1800 fotogramas).
- 32X: los nueve de Efren con hash/RMS idénticos a la 1.66
  (sin cambios de núcleo 32X en esta versión) y muestra
  Chaotix/WWF Raw idéntica.
- Mega-CD: batería completa 28/28 con el núcleo final,
  comparada con la 1.66.
- GUI Tk real en Xvfb con el diseño retro intacto (biblioteca,
  menús nuevos Sports Pad/3D/link) y web en Chromium móvil
  390×844 con multitouch, selector Sports Pad/3D/link y sin
  errores de consola. Chromium emulado, no iPhone/Safari.
- Estados SMS/GG v6 (acepta v5 como prefijo validando
  sistema/región/mapper/special/modo SMS).

### Pendiente y límites de esta fase

- Veredicto de Efren: fps 32X en su Windows, un `.7z` real
  creado por él, audio NTSC de Virtua Racing, calibrar el
  Sports Pad con ratón real (signo/sensibilidad), gafas 3D en
  su pantalla y web en su iPhone (multitouch, fullscreen,
  rotación, audio Safari).
- ISS Deluxe: banderas sin causa probada (falta referencia de
  hardware) y Start muerto con Team Player; no se afirma
  jugable con TP. Desbloqueo 32X en curso, no cerrado.
- Link GG real entre dos consolas sin modelar (solo loopback
  etiquetado); dos Sports Pads en 2P sin probar; guardar tras
  partido y EDIT completo de EEPROM/Nomo sin ejercitar.
- Todo lo demás de Límites honestos sigue vigente: ok-render
  no es jugable, Mega-CD HLE parcial, caché/timing SH-2
  aproximados y rendimiento medido solo en máquina compartida.

## Novedades de la 1.66

Fase 32X fullset con la misma metodología que Mega-CD, Master System,
Game Gear y Mega Drive: barrido completo de los 38 cartuchos 32X
locales, corrección por patrones de semántica general (sin parches
por juego), regresiones amplias y una regresión propia que la propia
batería destapó, corregida y re-probada antes de empaquetar. Diseño
retro intacto.

![WWF Raw: menú de modos ONE-ON-ONE / TAG TEAM / BEDLAM](md2win_1.66_wwfraw_menu.png)
![Sangokushi IV: intro japonesa sobre el río](md2win_1.66_sangokushi_intro.png)
![World Series Baseball: pantalla DRAFT con roster](md2win_1.66_wsbaseball_draft.png)
![WWF WrestleMania: combate Doink contra Bret Hart](md2win_1.66_wrestlemania_combate.png)
![FIFA Soccer 96: título](md2win_1.66_fifa96_titulo.png)
![Tempo retail: gameplay](md2win_1.66_tempo_gameplay.png)
![Darxide: cabina en gameplay PAL](md2win_1.66_darxide_cockpit.png)
![Spider-Man: logo Marvel Comics](md2win_1.66_spiderman_logo.png)

### El barrido 32X, antes y después

Método idéntico al de la 1.65: 38 ROMs en memoria, cada título sin
input y con input genérico (Start y ciclo de botones en el mando 1)
× 1800 fotogramas, región automática, checkpoints a 300/900/1800,
capturas inspeccionadas y 74 trabajos dirigidos (menú/pulso/largo
3600/región opuesta, pad de 3 botones, multitap, ciclo de backup
guardar→recargar). **ok-render ≠ jugable**: no se prueba progresión
completa ni guardado real de cada título.

| Categoría | 1.65 | 1.66 |
|---|---|---|
| ok-render | 28 | **33** |
| negro | 8 | **1** |
| corrupto probable | 1 | 1 |
| estático sin respuesta al input | 1 | 2 |
| estático tardío | 0 | 1 |

Sin crashes, timeouts ni fallos de carga en ninguno. Región
automática: PAL 4 → **2** (Darxide y Shadow Squadron, 240 líneas) y
NTSC 34 → 36. Adaptador 32X encendido: 35/38 → **38/38**. Hash de
imagen y RMS de audio idénticos a la 1.65 en 28/38 títulos: sin
regresión en la corrida base de esos 28; difieren solo los diez que
cambian de estado (Spider-Man, Doom Resurrection, FIFA, Motocross,
Sangokushi IV, Soulstar X, World Series Baseball, WWF Raw,
WrestleMania y X-Men). El «corrupto» es After Burner en blanco plano
y los estáticos son Motocross (logo SEGA con música), Soulstar X
(starfield NTSC) y WWF Raw (menú limpio esperando, navegable en el
dirigido de menú: es la métrica, no un cuelgue).

### Patrones corregidos

- **Detección 32X**: además de «SEGA 32X» en `$100`, se acepta la
  cabecera SH-2 en `$3C0` saneada (nombre ASCII de 16 bytes, ceros y
  src/dst/tamaño/PC/VBR en rango), en núcleo, frontend de escritorio
  y web, también por el nombre interno dentro de `.zip`/`.7z`.
  Encender el sistema 32X explícito enciende el adaptador aunque no
  detecte, pero es la detección real (`mars_det`) la que decide la
  región por serial `-50` y los chips SSF/SVP: una Mega Drive plana
  renombrada `.32x` sigue siendo Mega Drive exacta, con su PAL, su
  SSF y su SVP intactos (probado con Back to the Future III,
  Super Street Fighter II y Virtua Racing forzados a sistema 32X:
  mismo hash que como Mega Drive). Salen del negro por detección
  FIFA Soccer 96 (título), X-Men y Doom Resurrection (adaptador
  encendido, ver restantes).
- **Región**: el serial `-50` solo fuerza PAL si no es un 32X
  detectado. Mortal Kombat II y Soulstar X dejan de arrancar PAL en
  automático y arrancan NTSC como en hardware (MKII con intro limpia
  y el mismo hash que en PAL); Darxide y Shadow Squadron siguen PAL
  en automático, y en NTSC Darxide muestra su mensaje PAL/SECAM,
  correcto.
- **Puertos de mando (IO TH)**: con TH en entrada el pin lee 1 por
  pull-up, el contador del mando de 6 botones no avanza con TH en
  entrada y las aristas se generan también al cambiar la dirección
  en el registro de control; TR/TL no llevan pull-up (rompía RBI
  Baseball 94 e ISS Deluxe, probado). Esto saca del negro a WWF Raw
  (menús de 1–4 jugadores y modos limpios) y contribuye al grupo
  siguiente. La batería Mega-CD destapó la otra mitad del patrón:
  Silpheed, Popful Mail y Road Avenger nunca escriben el registro de
  control y dependen del estado que deja el BIOS de Mega-CD al
  entregar el control; como nuestro arranque es HLE y no corre el
  BIOS real, ahora se aplica ese estado (`ctrl=$40`, TH salida, en
  ambos puertos) al cargar un disco y al reiniciar un disco. Quien
  escribe el control con TH en entrada sigue viendo el pull-up, y
  en cartucho el arranque sigue como antes. Los tres juegos vuelven
  idénticos a la 1.65 (ver Verificado).
- **SH-2 `pend_ret`**: PR solo se restaura si el delay slot de
  `rts`/`rte` es `bsr`/`jsr`/`bsrf`; si es el pop de PR manda el pop.
  Es la corrección que destapa World Series Baseball (draft/roster
  limpio navegando).
- **DMAC**: CHCR con TS en bits 11-10 (TS3 = bloque de 16 bytes de
  verdad, TCR cuenta longwords), AR en bit 9 (1 auto, 0 por DREQ),
  DREQ por canal (canal 0 = FIFO del 68K, canal 1 = PWM) y DRCR0/1
  distinto de 0 como petición SCI, que nunca pide en 32X. Grupo que
  destapa Sangokushi IV (intro y menú japoneses limpios) y deja
  WrestleMania con combate limpio Doink/Bret Hart y más colores que
  en la 1.65.
- **Registros VDP 32X gateados por FM**: escribirlos exige el lado
  con acceso según FM, igual que ya se gateaban framebuffer y
  paleta; es lo que dice el manual y no cambia el hash de controles
  ni de fallidos. El resto de toggles probados (PRI, REN, IRQ latch,
  FEN manual, PWM exacto…) se rechazó con evidencia: ninguno
  arreglaba ningún fallido y varios rompían controles.
- **Sintéticos propios**: 11/11 en C (retorno PR, DMAC TS3/AR/DREQ/
  DRCR), 38/38 en Python (detección, región, SSF/SVP, pull-up TH,
  estado IO del BIOS Mega-CD) y 12/12 de etiquetas frontend/web.

Tempo retail y Darxide ya se demostraron jugables en la muestra de
la 1.65; en la 1.66 su hash es idéntico al de esa muestra. Su CPU
orientativa en máquina compartida contendida fue ~10,8 y ~17,2
ms/fotograma: no es una medida del Windows ni del iPhone de Efren y
no se afirman 60/50 fps en su equipo.

El ciclo de backup guardar→recargar en proceso nuevo es idéntico en
los 7 títulos con backup (Chaotix, Doom Resurrection, Golf,
Sangokushi IV, World Series Baseball, NBA Jam y NFL Quarterback
Club). Escriben NBA Jam (48 bytes) y ahora también Sangokushi IV
(4859 bytes): eso no prueba que el guardado del juego persista datos
útiles.

### Restantes por título

- **Doom Resurrection**: negro persistente en todo dirigido, ya con
  el adaptador encendido y algo de audio al inicio. Sin causa probada.
- **After Burner**: blanco plano de un color, hash idéntico a la
  1.65 en todo dirigido NTSC (en PAL, mensaje NTSC-only correcto).
  Sin causa probada.
- **FIFA Soccer 96**: título limpio, pero el menú con input genérico
  sale corrupto (marrón/verde) y en dirigido largo negro; los
  dirigidos de selección de mando/modo casi limpios no demuestran
  gameplay. En automático sigue NTSC pese a ser Europe.
- **Motocross**: ya no negro — logo SEGA estático con música en todo
  dirigido NTSC, sin progresar. Sin causa probada.
- **Soulstar X** (proto de más de 4 MB, fuera de especificación):
  starfield NTSC con audio tras dejar el bloqueo de región, sin
  progresión en ningún dirigido.
- **X-Men** (proto): pantalla de excepción SH-2 (volcado de
  instrucción ilegal) en todo dirigido NTSC; en PAL, mensaje de
  región correcto. Sin causa probada.
- **Spider-Man**: logo Marvel y copyright limpios, título y escena
  en dirigidos, sin gameplay controlable demostrado.
- **NBA Jam Tournament Edition**: título limpio y negro a 1800
  fotogramas en el dirigido con input, igual que en la 1.65 (en la
  ruta final el título a 1799 y el partido a 6599 salen limpios);
  transición larga o cuelgue tras el título, no demostrado.
- **World Series Baseball y Sangokushi IV**: limpios en dirigido
  (draft/stats y menú japonés), pero con negro tardío en la ruta
  genérica larga (WSB a 1800–3600, Sangokushi a 3600).

### Verificado (regresiones finales)

- AUTOPRUEBA OK; PAYLOAD de 25 claves idéntico a las fuentes del
  núcleo. Sintéticos 11/11 + 38/38 + 12/12 (arriba).
- Mega Drive 9/9 exactas (nonblack 71680/26091/71680/38543/11024/
  39546/57331/1102/59813) y muestra Mega Drive 9/9 (Gauntlet 4, RBI
  94, ISS Deluxe, Micro Machines 2 J-Cart, Cannon Fodder con ratón,
  Back to the Future III PAL, Super Street Fighter II, Virtua
  Racing SVP y Sonic & Knuckles). Sonic SMS/GG y GG dirigido:
  hashes y RMS idénticos a la 1.65.
- 32X nueve originales: hash y RMS 9/9 idénticos a la 1.65. Doom,
  Metal Head, Mortal Kombat II (PAL forzado idéntico; NTSC
  automático con hash igual y captura de lucha limpia), NBA Jam y
  Corpse Killer idénticos. Combinados Mega-CD 32X (Supreme Warrior,
  Night Trap, Surgical Strike, Corpse Killer): hashes y RMS
  idénticos. Controles de mando tras la corrección IO (WWF Raw,
  Gauntlet 4, RBI 94, ISS Deluxe, Micro Machines 2, Back to the
  Future III, Chaotix, Surgical Strike, Corpse Killer): hash y RMS
  idénticos a la corrida previa a la corrección.
- Mega-CD 28/28 exit 0 con el núcleo final, comparación PNG/WAV
  frente a la 1.65: PNG 410/410 idénticos, WAV 28/28 idénticos y
  registro de audio 27/27 igual. Silpheed, Popful Mail y Road
  Avenger vuelven exactos a la 1.65 tras la corrección del estado
  IO del BIOS, y también Earthworm Jim Special Edition: la leve
  diferencia de fase de su WAV vista en la corrida previa a esa
  corrección (RMS 1480,5 → 1480,1) no aparece con el núcleo final,
  que lo reproduce byte a byte como la 1.65.
- Estados 11/11: ida y vuelta Mega Drive y 32X (Chaotix), estado de
  otra ROM y magic corrupto rechazados sin tocar la máquina, estado
  antiguo rechazado, reset limpio y Game Gear. GUI Tk con biblioteca
  retro intacta: Chaotix clasificado 32X, Sonic desde `.7z`, región
  Japón y vuelta a automático. Web Chromium con el HTML final
  1.66 a 390×844, sin errores de consola: Chaotix 32X con
  multitouch START+derecha+B (soltar START no suelta el resto),
  Sonic Mega Drive desde `.7z` con multitouch, error `.rar` claro
  conservando el juego, Sonic CD desde CHD y Castle of Illusion
  Game Gear en modo SMS con botón PAUSA. Chromium emulado no es
  el iPhone: falta el veredicto de Efren.
- ms/fotograma no afirmados: máquina compartida contendida.

### Pendiente y límites de esta fase

Los restantes por título de arriba; ok-render ≠ jugable y no es el
100 %; caché SH-2 sin líneas reales y timing aproximado, FEN/WDT y
firmware HLE como en Límites honestos; estados de Mega Drive plana
cargada como `.32x` con payload Mars; Mega-CD HLE sigue parcial para
juegos no probados. Falta el veredicto de Efren en su Windows e
iPhone, incluido el rendimiento 32X en su equipo.

## Novedades de la 1.65

Fase Mega Drive fullset: barrido completo de 859 cartuchos, corrección
por patrones (no parches por juego), regresiones que el propio barrido
destapó corregidas después, Lock-On completo con parche del usuario y
soporte `.7z` en escritorio y web. Diseño retro intacto.

![Lemmings 2: menú MAP PLAY PRACTICE PASSWORD](md2win_1.65_lemmings2_menu.png)
![Telebradesco: formulario](md2win_1.65_telebradesco.png)
![Time Killers: título](md2win_1.65_timekillers.png)
![Sonic and Knuckles solo: gameplay Mushroom Hill](md2win_1.65_sonic_knuckles_gameplay.png)
![Get Blue Spheres: tablero](md2win_1.65_blue_sphere.png)
![Micro Machines 96: menú 1 a 4 jugadores](md2win_1.65_micromachines96.png)
![Gauntlet 4: selección de jugador](md2win_1.65_gauntlet4.png)
![Sonic cargado desde un archivo 7z](md2win_1.65_sonic_7z.png)

### El barrido Mega Drive, antes y después

Método: 859 ROMs en memoria, cada título sin input y con input genérico
(Start y ciclo de botones en el mando 1) × 1800 fotogramas, región
automática, checkpoints a 300/900/1800 y capturas inspeccionadas, más
570 trabajos dirigidos (menú/pulso/largo 3600/región opuesta, multitap,
J-Cart, ciclo de backup guardar→recargar, compilaciones, ratón, pistolas).
**ok-render ≠ jugable**: no se prueba progresión completa ni guardado
salvo ese ciclo de backup.

| Categoría | 1.64 | Resweep 1.65 |
|---|---|---|
| ok-render | 753 | **762** |
| negro | 14 | **6** |
| silencioso | 27 | 28 |
| estático tardío | 36 | 35 |
| estático sin respuesta al input | 27 | 26 |
| corrupto probable | 2 | 2 |

Sin crashes ni timeouts en ninguno. Región automática: PAL 203 / NTSC
656 (antes 178/681; 25 títulos nuevos a PAL, ninguno al revés). Los 2
«corruptos» son falsos positivos visuales conocidos (Aerobiz Supersonic
de color plano y Sonic 2 REVSC02 en entrelazado 320×448).

El resweep destapó **tres regresiones propias**, corregidas después con
bisect por toggle (causa probada, no supuesta) y muestra de 49 títulos
re-ejecutada: **ninguno peor** que en el resweep.

- **Sonic & Knuckles solo** mostraba NO WAY: el espejo de ROM <4 MB le
  hacía verse a sí mismo como cartucho superior en `$200100+`.
  **Madden NFL 98** quedaba negro: sondea su save EA sin declarar en
  `$200001+` y leía la ROM espejada como save. Corrección general: el
  espejo del cartucho se aplica solo en la ventana baja
  `$000000-$1FFFFF`; en `$200000-$3FFFFF` manda el dispositivo del
  cartucho (SRAM/EEPROM/J-Cart/Lock-On) y más allá de la ROM se lee
  `$FF`. Ambos vuelven **exactos a la 1.64** (S&K gameplay nb100
  RMS819,8; Madden 98 SETUP nb93,57 RMS857,4).
- **Golden 20-in-1** quedaba silencioso en la lista: su volcado truncado
  cae en un inmediato a registro de direcciones, ilegal en el manual.
  El grupo inmediato (ORI/ANDI/SUBI/ADDI/EORI/CMPI) con destino An se
  ejecuta sobre An como en la 1.64, mismo precedente que ADDQ.B a An;
  el resto de EA ilegales sigue saltando la excepción vector 4. Vuelve
  exacto a la 1.64 (Tetris, RMS132,6). El mapper Golden `$89000` no se
  implementa: sin el volcado completo no se puede verificar.

### Patrones corregidos

- **Open bus + BUSACK**: solo el bit 0 del byte par de `$A11100` es
  BUSACK; el resto y las direcciones sin decodificar devuelven open bus
  (palabra en PC, aproximación probada; no es prefetch real). Salen del
  negro Telebradesco (formulario), Time Killers (título) y Turrican.
  En Mega-CD/32X sin PC en ROM/RAM esas zonas leen `$FFFF` (antes 0):
  vigilado en regresión, ver abajo.
- **Team Player (TL latch)**: TL no es «0 en reposo» (eso rompía RBI
  Baseball 94, probado por bisect): al caer TH toma TR, al subir TH tras
  paquete queda 0 y sin paquete vuelve a 1. Gauntlet 4 muestra tablas
  4P y select-player, ISS Deluxe título PAL, RBI 94 gameplay con Team
  Player (antes se detectaba EA por error: corregido en la detección).
  Los J-Cart quedan excluidos del multitap automático. Auditoría EA de
  9 franquicias × EA/TP/ninguno: ningún título EA en negro con EA (no
  es la lista completa de 29).
- **Región**: `EUROPE` en la cabecera o serial terminado en `-50` ⇒ PAL
  en automático (el override manda): Back to the Future III, Superman,
  ISS y 25 títulos en total pasan a PAL, y Puggsy/Psycho Pinball salen
  del negro. **Japón** como valor propio en núcleo, menú Región,
  opciones por juego, CLI `--region jp` y selector web.
- **HINT +1 línea** (decremento en líneas 1..activas+1): Lemmings 2
  pasa de negro a menú completo MAP/PLAY/PRACTICE/PASSWORD en PAL,
  también con ratón. Controles Combat Cars/Bubble and Squeak/Sonic
  hash-idénticos. Coste declarado: Donald Duck cambia de fase de audio
  (RMS baja y converge a 7200f, mismo hash) y **Winter Challenge queda
  con RMS a la mitad de forma persistente** a 7200f: es el mismo cambio
  que arregla Lemmings 2 y no se revierte sin evidencia; falta escucha
  de Efren o análisis de su driver.
- **EEPROM / J-Cart / SRAM**: NBA Jam 24C02 de 256 bytes, SegaNet 128,
  Tecmo SRAM 8192, Brian Lara 1024, Micro Machines 96/Military/
  Skidmarks J-Cart por checksum+tamaño (2048/1024/2048, menús 1–4
  Player), Psy-O-Blade rechazado, tamaños >64K rechazados, I2C con SCL
  primero y fuera el backup ciego por defecto. Ciclo guardar→recargar
  en proceso nuevo renderiza en los 32 títulos probados; no prueba que
  el guardado del juego persista datos útiles.
- **Núcleo**: LCB, espejos VDP cada `$40`, espejo ROM solo en ventana
  baja (arriba), copier en el núcleo, V30 NTSC→224, reset de máquina
  con pulso RESET, **cabecera de estado con identidad** (ruptura
  declarada: estados anteriores y de otra ROM se rechazan con `-2` y
  mensaje claro, sin tocar la máquina), EA ilegales por categorías con
  la excepción del inmediato a An, y limpieza de parches Game Genie al
  cargar (con reaplicación tras cargar en escritorio, como ya hacía la
  web). DMA fill no tocado. **Mode 4 diferido**, declarado.
- **Lock-On**: escritorio empareja Sonic & Knuckles + cartucho superior
  + **parche de 256 KB si el usuario lo aporta** (Juego > Lock-On:
  parche…, config y CLI `--lockon-top/--lockon-patch`); con Sonic 2 sin
  parche avisa y carga S&K solo en vez de negro. Web: selección múltiple
  S&K + superior (+ parche sin cabecera SEGA). Probado: +Sonic 3
  gameplay, +Sonic 1 NO WAY y con A+B+C **Get Blue Spheres** jugable,
  incompatible NO WAY y también Blue Sphere, como en hardware. No se
  inventa ninguna ROM ni parche.
- **Backup por kind+tamaño**: si el `.sav` legado tiene otro tamaño se
  conserva intacto y se usa clave nueva `<nombre>.<kind>_<n>.sav` en
  escritorio y `sav:<nombre>:<kind>:<n>` en web; no se inyecta truncado.

### Archivos .7z (y por qué .rar no)

- **`.7z` real en escritorio y web**, lector propio desde la descripción
  pública del formato, sin dependencias ni licencias nuevas (escritorio
  usa `lzma` de la stdlib; web, decodificador LZMA generalizado propio,
  sin tocar el LZMA de CHD). Métodos: Copy, Delta, BCJ x86, LZMA, LZMA2
  y Deflate; cabecera codificada, bloques sólidos, nombres UTF-16LE y
  CRC de pack/folder/substream. Se extrae solo el folder destino, con
  topes de 256 MB (escritorio) / 128 MB (web) desempaquetados y ROM
  ≤32 MB como antes. La biblioteca lista los `.7z` sin decodificar la
  ROM en el escaneo. Errores claros por nombre: contraseña AES-256,
  PPMd/BCJ2/BZip2/BCJ de otras arquitecturas/Zstd, multivolumen, sin
  ROM y CRC corrupto. Discos Mega-CD dentro de `.7z` fuera de alcance,
  igual que en `.zip`. Fixtures 20/20 en escritorio y 20/20 en web, y
  Sonic en `.7z` idéntico byte a byte al `.zip` en captura y estado.
- **`.rar` no viable limpio** con paridad escritorio+web: la
  especificación oficial RAR5 describe las cabeceras, no el algoritmo
  de compresión, y la única descripción completa es el código UnRAR,
  propietario con restricción de uso para recrear el algoritmo. Las
  vías reales serían binario externo (no garantizado en el Windows del
  usuario) o WASM de terceros con licencias que aceptar y atribuir.
  Por eso `.rar` se detecta por firma (RAR4/RAR5, también con otra
  extensión) y da error claro: «archivo .rar no soportado todavía:
  descomprímelo o conviértelo a .zip o .7z», conservando el juego en
  curso en web. Está en el diálogo de abrir solo para mostrar ese
  error; no entra en el escaneo de biblioteca.

### Verificado (regresiones finales)

- AUTOPRUEBA OK; PAYLOAD 25 claves idénticas a las fuentes del núcleo.
- Mega Drive 9/9 exactas (nonblack 71680/26091/71680/38543/11024/
  39546/57331/1102/59813). Sonic SMS/GG y GG dirigido: hashes y RMS
  idénticos a la 1.64.
- 32X nueve: hash y frames de audio 9/9 idénticos a la 1.64 (RMS
  idénticos salvo Shadow Squadron 316,0→316,1, fase). Cinco nuevos:
  Doom, NBA Jam T.E. y Corpse Killer idénticos; Mortal Kombat II
  hashes idénticos con RMS 935,6→935,9 (+0,03 %, fase de audio
  compatible con HINT +1, captura de lucha correcta); Metal Head
  hash/RMS difieren leve (RMS 990,4→991,8), determinista al repetir y
  con misión/HUD correctos en captura: desplazamiento de fase/ruta,
  no corrupción, sin bisect 32X específico que lo atribuya probado.
  Combinados Mega-CD 32X (Supreme/Night Trap/Surgical/Corpse):
  hashes y RMS idénticos. ms/fotograma no afirmados: máquina
  compartida con carga.
- Mega-CD 28/28 exit 0. PNG frente a 1.64: 410 comunes, 365
  idénticos; difieren keio_control (20), Silpheed (19) y SoulStar (6).
  Keio explicado: la batería cargaba un estado antiguo y la cabecera
  nueva lo rechaza (`-2`, ruptura declarada), así que la ruta era
  fresca; con estado fresco/convertido, Keio reproduce 21/21 PNG y el
  WAV byte-idénticos a la 1.64. Silpheed difiere en 20–22 píxeles de
  57344 en la franja inferior y SoulStar en 24–267, con planeta/nave/
  HUD correctos en captura: fase, compatible con HINT +1. WAV: 23/27
  iguales en frames/RMS; Night Trap solo cambia el pico, Silpheed
  RMS 2495,9→2482,6 y SoulStar 1644,3→1644,7.
- Estado: ida y vuelta idéntica, identidad de otra ROM y magic corrupto
  rechazados sin tocar la máquina, estado antiguo rechazado con
  mensaje claro, reset igual a arranque limpio, Game Genie limpio al
  cargar. Muestra de antes-fallidos 13/13 (incl. Brian Lara 320×240 PAL
  correcto) y montaje de 16 capturas inspeccionado.
- GUI Tk: biblioteca lista el `.7z`, Sonic desde `.7z` jugable con
  teclado, menú Región Japón y aviso Lock-On Sonic 2 cargando S&K solo.
  Web Chromium: Sonic Mega Drive desde `.7z` y `.zip`, multitouch
  START+derecha+B (soltar START no suelta el resto), error `.rar`
  claro, CHD Sonic CD PAL intacto, Sonic GG multitouch y Castle modo
  SMS, sin errores de consola.

### Pendiente y límites de esta fase

Winter Challenge RMS a la mitad por HINT (escucha/análisis pendientes);
banderas inferiores de ISS Deluxe corruptas (residual previo, también
sin multitap); Gauntlet 4 con input genérico negro tras las tablas
(transición no confirmada como gameplay); Wonder Library en negro
(espera Mega-CD); Mode 4 diferido; mapper Golden sin implementar;
auditoría EA de muestra, no de los 29 títulos; ok-render ≠ jugable;
estados anteriores incompatibles. Falta el veredicto de Efren en su
Windows e iPhone, incluido un `.7z` real creado por él con 7-Zip
(LZMA2 por defecto, sólido y no sólido) abierto en escritorio y móvil.

## Novedades de la 1.64

Fase Game Gear con la misma metodología que Master System, 32X y
Mega-CD: barrido completo del fullset local de Efren (373 cartuchos
`.gg`, no redistribuidos), muestra de gameplay/guardado/web,
diagnóstico de los patrones que fallaban y correcciones de semántica
general, con una base de datos pequeña y propia por sha256 exacto
solo donde el hardware no se puede detectar por cabecera o firma.
Master System se rebarrió entero tras el cambio para medir regresión.

![Castle of Illusion Game Gear en modo SMS: Mickey y HUD completo a 256×192, antes recortado a 160×144](md2win_1.64_castle_smsmode.png)
![The Majors Pro Baseball con EEPROM 93C46: menú PENNANT CONTINUE / EXHIBITION / PENNANT START, antes negro](md2win_1.64_majors_eeprom.png)
![Ernie Els Golf: NEXT ST DAVIDS HOLE 1, 442 yds PAR 4, antes negro](md2win_1.64_ernie_hoyo1.png)
![Ryu Kyu: rejilla y TOTAL 13000 correctos, antes franjas verticales](md2win_1.64_ryu_kyu.png)
![Excellent Dizzy Collection en modo SMS y Codemasters: Dizzy bajo el árbol a 256×224](md2win_1.64_excellent_224.png)
![Fantastic Dizzy en modo SMS: inventario HOME SWEET HOME a 256×224](md2win_1.64_fantastic_224.png)
![Sonic The Hedgehog Game Gear nativo 160×144: Green Hill con HUD](md2win_1.64_sonic_gg.png)
![Shining Force Gaiden Final Conflict (T-Eng): diálogo «Oh, a visitor! Perhaps we can read this book»](md2win_1.64_shining_dialogo.png)

Las capturas muestran esas escenas concretas en el harness; no
prueban por sí solas el juego completo, la progresión larga ni el
guardado en ruta real de cada título.

### El barrido Game Gear, antes y después

Método comparable en ambas versiones: 373 ROMs × 2 modos (sin input
e input genérico determinista) × 1800 fotogramas, Game Gear forzado,
NTSC, con capturas y métricas a 300/900/1800 (hash de imagen,
colores, dimensión, RMS de audio) y hash cada 60 fotogramas.
«Ok-render» significa que renderiza una escena reconocible y se
mueve o suena en esa ventana; **no significa jugable al 100 %** ni
prueba gráficos correctos en todo el juego, progresión, guardado o
audio correcto. Los 81 sospechosos se reprobaron con dirigidos de
3600 fotogramas (Start periódico, pulsos y largo) y los montajes de
los 373 se inspeccionaron visualmente.

Conteo métrico del barrido genérico:

| Categoría métrica | 1.63 | 1.64 |
|---|---:|---:|
| ok-render | 316 | **327** |
| negro | 13 | **3** |
| corrupto probable | 10 | 10 |
| estático sin respuesta al input | 14 | **13** |
| estático tardío | 11 | 11 |
| silencioso | 9 | 9 |
| crash / timeout / fallo de carga | 0 | **0** |

Conteo final tras dirigidos e inspección visual, por patrón:

| Clasificación final | 1.63 | 1.64 |
|---|---:|---:|
| ok-render | 350 | **373** |
| modo SMS degradado (+Codemasters) | 12 | **0** |
| Codemasters sin firma en negro/corrupto | 4 | **0** |
| negro por EEPROM | 3 | **0** |
| corrupto real | 2 | **0** |
| negro Ernie Els | 1 | **0** |
| negro Shining Final Conflict [T-Eng] | 1 | **0** |

Es decir: **ok-render 373/373 en el alcance de este barrido** (1800
fotogramas genéricos + dirigidos de 3600 + inspección visual), los
23 títulos no-ok finales de la 1.63 pasan a ok-render y **no hay
regresiones de categoría** (ok→no-ok: 0 en métrica y en final). Los
46 no-ok métricos restantes son falsos positivos o transiciones
(menús de dos colores, pantallas que progresan con Start periódico,
negro transitorio a 1800 que progresa a 3600); todos renderizan
escena, título o menú reconocible y suenan en al menos un dirigido.
Esto no es «jugable 100 %»: no se ha jugado entero ningún título de
los 373 ni se ha probado el guardado de cada uno.

### Patrones corregidos

- **Registros VDP de encendido (power-on)**: sin BIOS, SMS, Game
  Gear y modo SMS arrancan con los valores oficiales
  `{36 A0 FF FF FF FF FB 00 00 00 FF}` en vez de registros a cero;
  con BIOS SMS no se imponen y un reset en caliente los conserva.
  La causa probada era Ryu Kyu: con registros a cero quedaba una
  IRQ de frame pendiente que, al escribir su tabla de init VDP,
  desplazaba los pares de bytes y dejaba la name table y los
  sprites apuntando a `$0000` (franjas verticales). El mismo patrón
  arregla Solitaire Poker, que en la 1.63 estaba corrupto en
  franjas sin que la métrica lo detectara. Buster Ball no tenía
  fallo: las «barras verdes» eran un fotograma de transición entre
  menús; con input dirigido llega al partido con robots y
  temporizador.
- **Modo SMS dentro de Game Gear (12 títulos)**: Castle of
  Illusion, Chase H.Q., Excellent Dizzy Collection, Fantastic
  Dizzy, Olympic Gold, OutRun Europa, Predator 2, Prince of
  Persia, R.C. Grand Prix, Rastan Saga, Super Kick Off y WWF Steel
  Cage Challenge son cartuchos SMS en carcasa Game Gear. Ahora el
  sistema sigue siendo Game Gear (biblioteca, etiqueta y controles
  de Game Gear) pero el núcleo usa VDP/CRAM de SMS: imagen completa
  256×192 (256×224 en Excellent y Fantastic), paleta de 6 bits,
  puertos `$00-$06` de memoria/IO con la semántica de Game Gear
  (solo el bit de BIOS de `mem_ctrl` tiene efecto; el init serial
  de R.C. Grand Prix ya no mata cartucho, RAM e IO), **Start actúa
  como Pausa (NMI)** y el **FM nunca está presente**, como en el
  hardware Game Gear (Rastan Saga detectaba FM en modo SMS y se
  quedaba mudo). En escritorio el status dice «Game Gear modo SMS»
  también en la línea periódica de fps, la imagen se muestra en
  aspecto 4:3 y en web el botón táctil pasa de START a **PAUSA**
  con el mismo status. Los 12 se inspeccionaron a tamaño nativo:
  Mickey y HUD, carretera de Chase, Dizzy a 224 líneas, inventario
  de Fantastic, pista de R.C. Grand Prix, montañas de Rastan con
  sonido PSG, jaula de WWF, etc.
- **Mapper Codemasters completo**: registros de banco en cualquier
  dirección de cada slot `$0000/$4000/$8000`, bancos iniciales
  0/1/0, sin protección del primer KB y RAM de 8K en `$A000-$BFFF`
  con el bit 7 del slot 1. La firma solo caza 3 de los 8 reales en
  Game Gear, así que Drop Zone, Micro Machines 2, Pete Sampras
  Tennis, S.S. Lucifer y Ernie Els entran por la base de datos
  (abajo); Cosmic Spacehead, Fantastic Dizzy y Micro Machines ya
  entraban por firma y Excellent Dizzy combina modo SMS y
  Codemasters. Super Kick Off **no** es Codemasters y no se trata
  como tal. Los 4 Codemasters SMS (Cosmic, Dinobasher, Fantastic,
  Micro Machines) se reprobaron sin regresión.
- **EEPROM 93C46 (3 títulos)**: The Majors Pro Baseball, World
  Series Baseball '95 y World Series Baseball V1.1 estaban en
  negro siempre, no solo sin guardar: su rutina serie esperaba una
  EEPROM que no existía y nunca salía del sondeo. Se modela el
  protocolo real que usa el código (CS/CLK/DI en `$8000`, DO en
  lectura, instrucciones x16 READ/WRITE/ERASE/EWEN/EWDS/ERAL/WRAL,
  64 palabras = 128 bytes) con backup propio de 128 bytes; un
  `.sav` legado de 32K conserva su prefijo de 128 bytes. Los tres
  llegan a sus menús (PENNANT/EXHIBITION, RELIEF PITCHER,
  PITCHER SELECT) y en web/escritorio anuncian backup EEPROM de
  128 bytes sin crear `.sav` vacío. **Guardar en ruta de juego real
  no está ejercitado**: en las rutas cortas probadas el backup
  queda todo-$FF porque el juego solo lee al arrancar; la
  persistencia está probada a nivel de protocolo y backup, no
  editando un equipo entero o guardando tras un partido.
- **Ernie Els Golf y Nomo's World Series Baseball**: Ernie estaba
  en negro por el mapper Codemasters incompleto (escribía el banco
  del slot 1, que se ignoraba); con el mapper completo y backup de
  8K llega al hoyo 1 de St Davids. Nomo usa SRAM de 256 bytes en
  la ventana exacta `$8008-$8107`; se modela con backup de 256
  bytes (un `.sav` legado de 32K migra los bytes 8..263). Su menú
  y campo renderizan, pero **su guardado tampoco está ejercitado**
  en ruta corta.
- **Shining Force Gaiden Final Conflict [T-Eng]**: la traducción
  nunca ejecuta su init VDP (su cadena de arranque no retorna al
  código que lo llama) y esperaba para siempre una IRQ de frame
  que nunca se habilitaba. No hay arreglo general honesto sin el
  original japonés para discriminar, así que lleva un **quirk
  etiquetado como hack de traducción** solo para su sha256 exacto:
  preset de registros VDP y forzado de modo 4/pantalla/IRQ en
  escrituras VDP. Con Start llega al diálogo y a los slots; sin
  Start el barrido genérico sigue en negro, como en la 1.63.
- **Base de datos por sha256 exacto (22 entradas, propia y
  documentada en el código)**: 12 de modo SMS, 5 Codemasters sin
  firma (incluido Ernie), 3 EEPROM, Nomo y Shining. Solo caza esos
  sha256 exactos de la ROM sin cabecera copier: otras revisiones o
  regiones de los mismos títulos no entran automáticamente (el
  selector manual de mapper sigue mandando donde aplica).
- **Backup por juego y estados v5**: EEPROM 128 bytes, Ernie 8K,
  Nomo 256 bytes y el resto 32K; ya no se crea un `.sav` vacío
  todo-$FF. El estado SMS/Game Gear sube a v5 con los campos
  nuevos (special/modo SMS) validados; acepta v4/v3 validando
  sistema/región/mapper y conservando el special/modo actuales, y
  v2 solo por sistema. Un estado incompatible se rechaza, no se
  carga corrupto.

### Master System rebarrido: sin regresión

Tras el power-on y el Codemasters completo, los 333 SMS se
rebarrieron con el mismo método: métrica idéntica a la 1.63 y final
**ok-render 315 · estático tardío 16 · silencioso 2 · negro 0 ·
corrupto 0**, idéntico a la 1.63, con 0 cambios de categoría y hash
de imagen a 1800 fotogramas idéntico en **330/333** (los 3 que
difieren son fase desplazada por el power-on, con escenas correctas
en dirigidos; Strider cae en una transición negra del guion
genérico y progresa en los dirigidos). Sega Chess sigue cerrado y
los 4 Codemasters SMS dan el mismo hash que en la 1.63.

### Verificado

- Sintéticos propios del núcleo SMS/Game Gear: **76/76** (power-on
  y reset, Codemasters por slots/RAM, protocolo EEPROM y legado,
  modo SMS puertos/FM/CRAM/224/Pausa, ventana Nomo, quirk Shining,
  estados v5 ida/vuelta y rechazos).
- Juegos antes fallidos en harness y por el frontend sin ventana:
  los 12 modo SMS, 8 Codemasters, 3 EEPROM, Ernie, Nomo, Ryu,
  Buster, Shining, Sonic Game Gear/SMS y Sega Chess, con capturas
  inspeccionadas y sonido en todos.
- Muestra representativa de 36 Game Gear (en la 1.63): 28 jugable
  demostrado, 5 menú/intro, 3 bloqueados por modo SMS —esos 3
  (Castle, Fantastic, OutRun Europa) son los que esta versión
  desbloquea— y 0 fallos fuera de ese patrón; estéreo real donde
  el juego panea y ningún cuelgue esperando cable link en
  solitario en la muestra. El **cable link real entre dos consolas
  no está modelado**: los juegos de enlace se prueban en solitario.
- GUI de escritorio real (Tk en Xvfb): biblioteca retro intacta,
  Castle en sistema Game Gear con modo SMS, imagen 256×192 mostrada
  512×384 y status periódico «Game Gear modo SMS | … fps |
  intérprete | NTSC | 512x384» tras pulsar Return (Pausa); Majors
  con backup EEPROM de 128 bytes sin crear `.sav`; Sonic Game Gear
  nativo 160×144 con Start y derecha por teclado hasta gameplay.
- Web Chromium con el HTML final 1.64 (viewport móvil 390×844):
  Sonic Game Gear con START y multitouch START+derecha+1 con
  soltado independiente hasta gameplay; Castle con **PAUSA**,
  status «Game Gear modo SMS», aspecto 4:3 y multitouch PAUSA+1;
  Majors con backup EEPROM [kind 2, 128 bytes] y menú; **0 errores**
  de consola. Es Chromium emulado, no el iPhone de Efren.
- Regresiones del resto de sistemas: Mega Drive **9/9** exactas;
  32X nueve + cinco nuevos y cuatro combinados Mega-CD 32X con
  hash/audio idénticos a la 1.63; Mega-CD **28/28** con **PNG
  410/410 byte-idénticos** a la batería 1.63 y audio idéntico en
  los comunes. Autoprueba del `.pyw` final compilando el núcleo
  desde cero: **AUTOPRUEBA OK** (256×224 azul uniforme).
- Sonic SMS/Game Gear difiere de la 1.63 solo en un hash tardío del
  guion dirigido (determinista al repetir, capturas de Green Hill
  correctas en ambas); compatible con el cambio de power-on, causa
  no aislada en esta batería. No se afirman ms/fotograma de esta
  versión: las medidas fueron en máquina compartida con carga.

### Pendiente y límites de esta fase

Guardar/continuar en ruta real de los 3 EEPROM y de Nomo; otras
revisiones/regiones fuera de la base de datos por sha256; el quirk
de Shining es de hack, no de hardware; cable link real no modelado;
Sports Pad y gafas 3D de SMS siguen sin modelar; y falta el
veredicto de Efren en su Windows y su iPhone (fps, audio, multitouch
y Safari), que ninguna prueba en máquina compartida sustituye.

## Novedades de la 1.63

Fase Master System con la misma metodología que Sega CD y 32X:
barrido completo del fullset local de Efren (333 cartuchos `.sms`,
no redistribuidos), muestra de gameplay, auditoría del núcleo con
sintéticos propios, diagnóstico de los patrones que fallaban y
solo correcciones de semántica general, sin parches por título.
Game Gear comparte el núcleo SMS y hereda las correcciones que le
aplican; su barrido completo queda para una fase posterior, así
que esta versión no afirma el catálogo Game Gear entero.

![Shadow Dancer: gameplay con el ninja en la calle, antes negro sin BIOS](md2win_1.63_shadowdancer_gameplay.png)
![Earthworm Jim SMS: gameplay oscuro con personaje, plataformas y HUD x3](md2win_1.63_earthwormjim_gameplay.png)
![Sega Chess: tablero 3D completo con WHITE TO MOVE, antes negro al pulsar un botón](md2win_1.63_segachess_tablero.png)
![Micro Machines Codemasters: menú Head to Head de selección de personaje en 224 líneas](md2win_1.63_micromachines_menu.png)
![Back to the Future Part III en PAL automático: jinete en el desierto con marcador 000100](md2win_1.63_backtofuture3_pal.png)
![Gangster Town con light phaser: rejilla SHOOT IN YOUR NAME con RRRR registrado apuntando a la R](md2win_1.63_gangstertown_phaser.png)
![Wanted con light phaser: escena 1 frente al BAR con HUD de vida y puntuación](md2win_1.63_wanted_phaser.png)

Las capturas muestran esas escenas concretas en el harness; no
prueban por sí solas el juego completo ni la puntería fina en
hardware real.

### El barrido, antes y después

Método comparable en ambas versiones: 333 ROMs × 2 modos (sin
input e input genérico determinista) × 1800 fotogramas, sin BIOS,
con capturas y métricas a 300/900/1800 (hash de imagen, colores,
altura, RMS/pico de audio). «Ok-render» significa que renderiza y
se mueve o suena en esa ventana; **no significa jugable** ni
prueba progresión, guardado o audio correcto. Los sospechosos se
reprobaron con región opuesta, pulsos dirigidos, 3600 fotogramas
y paddle/phaser donde aplicaba, y los montajes etiquetados de los
333 se inspeccionaron visualmente.

| Clasificación final | 1.62 | 1.63 |
|---|---:|---:|
| ok-render | 282 | **315** |
| negro | 14 | **0** |
| estático tardío (menú/título que el input genérico no navega) | 20 | **16** |
| estático sin respuesta al input | 7 | **0** |
| corrupto probable | 7 | **0** |
| silencioso | 3 | **2** |
| crash / timeout / fallo de carga | 0/333 | **0/333** |

Comparación título a título contra la 1.62: **mejora 36, igual
297, empeora 0**. La métrica automática sin el reprobar dirigido
da en la 1.63 ok-render 304, negro 2, estático tardío 18, sin
respuesta 4, corrupto probable 3 y silencioso 2; los dos negros
métricos son transiciones a 1800 fotogramas que con input dirigido
o más tiempo llegan a gameplay/tablero (Earthworm Jim y Sega
Chess, ver abajo). En el barrido 1.63 la región automática nueva
dejó 161 juegos en PAL y 172 en NTSC, el FM automático estuvo
presente en 19 japoneses y el mapper Codemasters se detectó en 4.

Los 18 no-ok finales son 16 menús/títulos estáticos tardíos (ALF,
American Baseball, Basket Ball Nightmare, California Games II,
GP Rider, Great Baseball, Micro Machines en su menú de 224
líneas, Monopoly, Parlour Games, Populous, Pro Yakyuu,
R.C. Grand Prix, Rampart, Reggie Jackson, Trivial Pursuit y WWF;
con pulsos dirigidos la mayoría progresa, así que no es evidencia
de fallo del núcleo) y 2 homebrew silenciosos pero animados
(Digger Chan y Pong Master 4k, RMS 0 también con input dirigido;
sin referencia no se afirma que deban sonar).

### Patrones corregidos

- **Arranque sin BIOS como post-BIOS (Shadow Dancer, Ace of
  Aces)**: sin BIOS, la máquina quedaba con SP=$FFFF y el primer
  `call` de esos cartuchos, anterior a su `ld sp`, escribía el
  retorno sobre los registros de banco $FFFD/$FFFE y dejaba el
  banco 1 a cero: negro silencioso. Ahora, sin BIOS, se inicializa
  como deja la BIOS la máquina (SP=$DFF0, registro VDP 10=$FF y su
  contador a $FF, para que no llueva una IRQ de línea por línea
  mientras el juego programa el VDP con `outi`). Con BIOS fijada
  no se impone nada; quitar la BIOS resetea SMS, nunca Game Gear.
- **Mapper Codemasters por firma, con selector**: la detección
  antigua solo elegía Codemasters si no había cabecera TMR SEGA,
  así que Cosmic Spacehead, Dinobasher, Fantastic Dizzy y Micro
  Machines (con cabecera) caían en mapper Sega (negro/morado) y
  tres japoneses sin cabecera de 128K (Argos, Solomon, Loletta)
  caían en Codemasters (negro/basura). Ahora se detecta la firma
  real en $7FE0 (`$10` … `$93`, ceros en 10–15 y producto TMR
  000000; en los 333 da exactamente esos 4, sin falsos positivos),
  se quita la heurística sin-cabecera y el mapper Codemasters
  modela 32K fijos + banco en el slot 2 + RAM con el bit 7 del
  slot 1. Nuevo selector persistente **Emulación > Mapper SMS/GG**
  (Auto firma / Sega / Codemasters / Korean / MSX; también en web
  y `--sms-mapper` en headless) para lo que la firma no cubre.
- **FM YM2413 como en hardware: auto Japón / siempre / nunca**:
  la unidad FM estaba «siempre instalada» también en exportación,
  y el motor de sonido compartido de Walter Payton Football,
  American Pro Football y Wanted la detectaba por $F2 y tomaba una
  ruta FM que en esos cartuchos export se corrompe (negro, pila y
  bancos destrozados). Ahora el modo por defecto es **Auto
  Japón**: FM presente solo en máquina/juego japonés (cabecera
  región Japón o pista Japan/(J) en el nombre), ausente en
  exportación/PAL como en hardware ($F0–$F2 leen $FF), con
  selector **Emulación > FM SMS (YM2413)** Auto Japón / Siempre /
  Nunca (web y `--sms-fm` igual) para quien quiera la música FM
  occidental como extra opt-in. $F2 devuelve los bits 1–0 y el
  mute PSG sigue la tabla real: 00 solo PSG, 01 solo FM, 02
  ninguno, 03 ambos. En Game Gear $F0–$F2 leen $FF.
- **Contador V completo, overshoot y LSB $BF**: la tabla del
  contador V estaba mal en NTSC 192 y PAL 224/240 (valores que un
  polling de raster/vblank esperaba no llegaban nunca); ahora es
  la tabla completa región × altura. El exceso de la instrucción
  que cruza el fin de línea se arrastra a la línea siguiente en
  vez de regalarse (la CPU corría hasta un 1,3 % rápida respecto
  a VDP/audio). La primera escritura al puerto de control $BF
  actualiza el byte bajo de la dirección al instante, como en
  hardware (patrón del que depende Cosmic Spacehead).
- **Status sin efectos laterales de render**: colisión, overflow
  y quinto sprite se calculaban al pintar, así que repintar o
  leer status a mitad de fotograma rearmaba flags ya consumidos.
  Ahora los sprites se evalúan una vez por línea, separados del
  render, y el repintado es puro.
- **Fase IRQ/contador de línea (Sega Chess, Earthworm Jim)**: dos
  negros que quedaban tras el primer rebarrido. Sega Chess hace
  polling del bit 7 de status con la IRQ de fotograma activa; al
  afirmarse la IRQ en el borde de línea, el handler siempre
  limpiaba el flag antes de que el polling lo viera (deadlock con
  pantalla apagada). Earthworm Jim programa IRQ de línea con
  registro 10=$23 y espera valores V concretos ($6B/$90/$91/$A8/
  $A9); nuestra primera IRQ caía una línea tarde y se perdían el
  encendido de pantalla y el update de juego (negro con música).
  Corrección general: la aceptación de la IRQ del VDP se retarda
  1 instrucción al subir la línea de IRQ (frame o línea, también
  al habilitarla por registro), la fase inicial del contador de
  línea al cargar en la línea 0 va −1 (primera IRQ en V=registro
  10; periodo registro 10+1 al recargar) y, cuando frame y línea
  coinciden, la primera lectura de status en la línea de frame no
  limpia el pendiente de línea (Spider-Man distingue ambas IRQ
  por el bit 7; sin esta separación quedaba negro). Es una fase
  intra-línea calibrada con los juegos, no medida en hardware
  (ver límites).
- **Light phaser y paddle SMS**: nuevos periféricos en
  **Controles > Puerto 1/2** (escritorio y web), con ratón sobre
  la imagen o toque en web; el paddle también se mueve con
  Izquierda/Derecha si el ratón está fuera. El phaser modela
  gatillo por TL, TH bajo el resto de la línea al pasar el haz
  por la mira con apertura vertical de ±8 líneas (los juegos
  exigen ≥5 muestras; con una sola línea el disparo se rechazaba)
  y latch H en la escala real `H = 22 + x/2`, con el contador H
  crudo en la misma escala para que el latch por TH y el del
  phaser coincidan. Probado: Marksman Shooting/Trap Shooting/
  Safari Hunt arrancan en sus bandas, Gangster Town registra las
  letras correctas de la rejilla (RRRR apuntando a 128,96; IIII
  en 64,64) y Wanted llega a la escena del BAR. El paddle modela
  el auto-toggle TR japonés a 8 kHz y la selección por TH con eco
  TR de exportación; Woody Pop responde diferencial a
  izquierda/centro/derecha. **Sports Pad y gafas 3D aún no están
  modelados** (los juegos 3D se ven con imagen de un ojo).
- **Región automática PAL**: la cabecera TMR no distingue PAL de
  NTSC y todo SMS arrancaba NTSC salvo ajuste manual. Ahora, en
  automático, un nombre solo-Europa (Europe/(E) sin USA/Japan/
  World/(U)/(J)/(UE)/(JU)) arranca PAL, más Back to the Future
  Part III (UE) en la base de datos porque en NTSC queda negro
  silencioso y en PAL es gameplay; el resto NTSC. El ritmo sin
  audio pasa a 59,92/49,70 Hz en SMS/Game Gear. Ojo: si renombras
  la ROM quitando la pista de región, el automático puede fallar;
  la región manual sigue mandando.
- **Detección Game Gear/copier**: la detección por cabecera
  reconoce Game Gear (regiones 5–7) y quita la cabecera de
  copiadora de 512 bytes también en frontend/web y en `.bin`, no
  solo en el núcleo.
- **Backup sin `.sav` vacío**: todo SMS/Game Gear anunciaba SRAM
  de 32K y generaba `.sav` aunque el cartucho no tuviera memoria.
  Ahora no se crea ni se persiste un `.sav` todo-$FF sin cambios
  (escritorio y web); el tamaño sigue siendo 32K universal y la
  carga de `.sav` existentes no cambia (ver límites).
- **Estados v4**: el blob SMS/Game Gear pasa a v4 (campos IRQ al
  final) y valida sistema, PAL/NTSC y mapper al cargar: un estado
  de otra región/mapper se rechaza en vez de cargarse corrupto.
  Se aceptan estados v3 (misma validación, fase IRQ a cero) y v2
  legado (solo validación de sistema).
- **Game Gear compartido**: con BIOS SMS fijada, Game Gear ya no
  hereda `mem_ctrl` que le impedía arrancar; ignora el
  cart-disable de $3E como en hardware; los modos TMS usan la
  CRAM 16–31 en vez de la paleta fija TMS; el puerto serie $05
  tiene los bits 0–2 de solo lectura. El reset conserva
  RAM/VRAM/CRAM/RAM de cartucho y el hash de estado cubre mapper,
  puertos y dirección VDP.

### Verificado

- Sintéticos propios: 59/59 de la integración (SP/registro 10/
  BIOS/Game Gear, firma y slots Codemasters, japoneses sin
  cabecera, modos FM/$F2/mute por RMS, contador V en 20 casos,
  overshoot exacto NTSC/PAL, LSB $BF, status/repintado/overflow,
  Game Gear mem/TMS/serie, latch H, paddle TH+toggle japonés,
  phaser TH/gatillo/latch, reset, estados v3/v2, hash) y 29/29
  de la fase IRQ/phaser (registro 10 = 0/1/35 en NTSC y PAL,
  polling de status con EI/DI, retardo exacto de 1 instrucción,
  coincidencia frame+línea, apertura phaser ±8 y latch
  `22+x/2`, paddle intacto, estados v4/v3/v2).
- Muestra de gameplay de 46 juegos en la 1.62 (29 jugables
  demostrados, 1 mixto, 3 solo menú/escena, 7 bloqueados por
  periférico y 6 fallos reales) como base de patrones; los
  fallos de esa muestra quedan cerrados o explicados arriba.
- Regresiones del resto de sistemas: Mega Drive 9/9 exactas;
  32X nueve originales y cinco nuevos con hash de imagen, nonblack
  y RMS idénticos a la 1.62; combinados Mega-CD 32X idénticos;
  batería Mega-CD 28/28 con WAV idénticos y PNG 378/378
  byte-idénticos a la 1.62; Sonic SMS gameplay y Sonic Game Gear
  gameplay dirigido; GUI Tk real con los menús nuevos Mapper/FM/
  Paddle/Phaser y diseño retro intacto; web Chromium con Sonic
  SMS, selectores nuevos y multitáctil verificado. AUTOPRUEBA OK
  en la copia final 1.63 y web final comprobada en Chromium sin
  errores de consola.
- Solo cambian `sms.c`, `sms.h` y `api.c` del núcleo embebido
  respecto a la 1.62; las otras 22 fuentes embebidas son
  byte-idénticas. Falta el veredicto de Efren en su Windows/iPhone
  (incl. paddle/phaser con ratón y toque reales).

## Novedades de la 1.62

Muestra 32X ampliada con los cinco cartuchos y el cuarto combinado
que pedía la 1.61, con la misma metodología: reproducir el fallo,
encontrar el patrón general, sintético discriminante propio y
corrección de semántica, sin parches por título y sin prometer el
catálogo entero. Tres de los nuevos no arrancaban o no pasaban del
menú en la 1.61 por tres bordes generales distintos; Doom y Mortal
Kombat II ya eran jugables y quedan como regresión de la muestra.

![Doom (Europa) PAL: hangar del nivel 1, pistola y HUD AMMO 50 / HEALTH 100 %](md2win_1.62_doom_gameplay.png)
![Metal Head: misión controlable, cabina POWER 100 / TIME 356 / MISSION START](md2win_1.62_metalhead_mision.png)
![NBA Jam Tournament Edition: partido Phoenix contra L.A. Clippers, THREE POINTS](md2win_1.62_nbajam_partido.png)
![Mortal Kombat II (Europa) PAL: FIGHT!! Kung Lao contra Baraka](md2win_1.62_mk2_lucha.png)
![Corpse Killer (Europa) Mega-CD 32X: gameplay AIRSTRIP con zombis, cruceta y HUD](md2win_1.62_corpsekiller_gameplay.png)

- **EEPROM/SRAM del cartucho visible con RV=1 (NBA Jam T.E.)**: el
  juego accede a su EEPROM serie Acclaim en `$200000/$200001` con
  ADEN=1 poniendo RV=1 (el cartucho vuelve al 68K), pero el remapeo
  32X reclamaba todo `$000000-$3FFFFF` antes que el dispositivo y la
  EEPROM nunca recibía nada: pantalla de error de franjas y halt del
  68K. Ahora el dispositivo de guardado del cartucho decodificado en
  el espacio bajo precede al remapeo solo cuando el cartucho está
  visible al 68K (sin ADEN o con RV=1); con ADEN=1 y RV=0 el
  adaptador sigue reclamando el espacio, como en hardware. Vale
  también para SRAM y para accesos de palabra descompuestos en bytes.
  Sintético I2C a nivel de bus: 4 ok/4 FAIL → 8/8.
- **Handshake COMM partido por el lote SH-2 (NBA Jam T.E., carga del
  partido)**: un SH-2 que escribe un estado en COMM y lo relee acto
  seguido podía quedar partido por el fin del lote de ejecución: el
  68K aplicaba su limpieza de COMM entre la escritura y la relectura,
  orden imposible en tiempo continuo, y ambos quedaban en espera
  mutua (negro con música). En cada escritura COMM del 68K se
  adelantan 16 ciclos SH-2 prestados y la deuda se descuenta de los
  ciclos siguientes, sin cambiar el ritmo medio. Sintético de
  carrera con 4001 ventanas de lote: 2 cuelgues → 0.
- **Pilas SH-2 del firmware HLE (Metal Head)**: las pilas de arranque
  estaban desplazadas 4 KiB abajo (master `0603F000`, slave
  `0603E000`); un juego que pone el slave en `0603F000` y usa el
  master tal cual compartía pila entre ambos SH-2 y las IRQ se
  pisaban PC/SR/PR hasta colgar el handshake tras el logo. Ahora
  master `06040000` y slave `0603F000`, en cartucho y en combinado
  Mega-CD 32X. Sintético con PEN: 7 ok/3 FAIL → 10/10.
- **PEN bit13 (Tempo beta)**: el status VDP `2000410a` ponía PEN=1
  siempre; el manual dice que la aprobación de acceso a paleta es 1
  solo en H/VBlank o en modo directo. Tempo sondea PEN=0 por cada
  palabra de una tabla y quedaba en bucle infinito con el menú
  dibujado y sin confirmar. FEN bit1 queda como aproximación
  documentada (ver «Límites honestos»).
- **Cabecera del módulo SH-2 en combinados (Corpse Killer)**: el
  arranque Mega-CD 32X exigía que el módulo copiado al framebuffer
  empezara por el literal `MARS`, pero ese campo de 16 bytes es el
  nombre del módulo (aquí `CORPSEKILLER_32X`), no una firma: el
  firmware HLE no copiaba nada a SDRAM y el 68K esperaba M_OK/S_OK
  en negro para siempre. Ahora la cabecera se valida por su
  estructura: nombre texto imprimible con relleno a cero, destino y
  PC master/slave dentro de SDRAM, tamaño no cero que cabe tras la
  cabecera y VBR cero o en SDRAM. Sintético: 9/9 (los nombres
  arbitrarios arrancan; basura, destino/PC fuera, tamaño 0 o
  excesivo y VBR basura se rechazan).
- **Jugado en la 1.62 integrada** (capturas inspeccionadas, input
  diferencial contra control sin input donde aplica): Doom (Europa)
  PAL hasta gameplay del nivel 1 con mover/girar/disparar, daño y
  muerte, hash y RMS idénticos a la corrida de la 1.61; Metal Head
  hasta misión controlable (el control sin input sigue otra ruta:
  hash distinto desde el primer movimiento); Mortal Kombat II
  (Europa) en PAL forzado hasta lucha Kung Lao contra Baraka con
  HUD, rondas y audio, RMS idéntico a la 1.61; NBA Jam T.E. hasta
  partido Phoenix contra L.A. Clippers con THREE POINTS, marcador y
  EEPROM escrita (48 bytes no-FF); Corpse Killer (Europa) combinado
  desde arranque en frío hasta menú y gameplay AIRSTRIP con el
  **mando en el puerto 2** (cruceta que se mueve con la cruceta,
  disparo con B, salud bajando por ataques; la pistola iría en el
  puerto 1, no probada con pistola real). **Tempo es una beta**
  (1995-02-07, checksum de cabecera 0000): con el arreglo de PEN el
  menú confirma y llega al nivel, pero ese nivel es demo — con input
  y sin él los hashes y el RMS son idénticos fotograma a fotograma y
  al terminar vuelve al logo —, así que **no se afirma Tempo jugable
  sin un retail**; su PWM nunca se inicializa en esta beta.
- **Verificado**: sintéticos finales NBA EEPROM 8/8 + carrera COMM
  0/4001, Metal/PEN 10/10 y Corpse 9/9 sobre el núcleo integrado;
  AUTOPRUEBA OK; regresiones Mega Drive 9/9 exactas; SMS/Game
  Gear/FM con nonblack y audio idénticos a la 1.61; nueve 32X a 1800
  fotogramas con hash RGB, nonblack y frames de audio idénticos a la
  1.61 y 11,1–16,7 ms/fotograma en máquina compartida; combinados
  Supreme Warrior, Night Trap y Surgical Strike con hash y RMS
  idénticos a antes del arreglo, más Corpse Killer arrancando;
  batería Mega-CD integrada 28/28 exit 0 (incluidos Supreme con swap
  disco 1→2, Surgical y Night Trap discos 1/2); web Chromium carga
  NBA Jam T.E. 32X (logo Iguana, NTSC) y Corpse Killer CHD combinado
  (PAL, CHD por rangos, logo U-Direct) sin errores de consola, con
  el diseño retro intacto. Falta el veredicto de Efren en su
  Windows/iPhone (incl. fps 32X y el mando en puerto 2 de Corpse
  Killer). Los estados guardados de versiones anteriores pueden ser
  incompatibles por el cambio de núcleo.

## Novedades de la 1.61

Fase 32X con la misma metodología que Sega CD: inventario de
contrato completo (SH-2, VDP, caché, bus, DREQ, DMAC, PWM, FRT,
WDT, FEN, COMM, firmware HLE y combinado), sintéticos propios
sin ROM ni BIOS ajenos, y solo correcciones de semántica general
discriminadas por un sintético que fallaba antes. Sin parches por
título y sin prometer el catálogo 32X entero: la muestra real
sigue siendo los nueve cartuchos de Efren + Supreme Warrior,
Surgical Strike y Night Trap como combinados.

![Knuckles Chaotix: gameplay con HUD score/time/rings](md2win_1.61_chaotix_gameplay.png)
![Kolibri: pantalla Enter password con el colibrí](md2win_1.61_kolibri_password.png)
![Virtua Fighter: PLAYER SELECT con Akira](md2win_1.61_virtuafighter_select.png)

- **SH-2, semántica corregida** (sintéticos 91 PASS/12 FAIL →
  103/103, también limpios con UBSan+ASan; el original abortaba
  por UB en MAC): DIV0U limpia T además de M/Q; MAC.W con S=1
  satura a 32 bits solo en MACL y pone el LSB de MACH en overflow
  (antes saturación genérica de 48 bits), MAC.L con S=1 satura
  solo los 48 bits, y el acumulador de 64 bits envuelve sin UB;
  instrucción ilegal y TRAPA ya no tocan IMASK; SR se enmascara a
  `0x3F3` en LDC/LDC.L/RTE y en el SR empujado; DIVU con OVFIE
  genera su IRQ (IPRA bits 3-0, VCRDIV), que no existía; la IRQ
  de DMA canal 0 usa el nivel IPRA bits 15-12 (el canal 1 ya usaba
  11-8); SHAD/SHLD/ADDV/SUBV sin UB en los extremos.
- **FRT y composición** (sintéticos 72 ok/4 FAIL → 76/76):
  CCLRA es FTCSR bit0, no TCR bit1 (TCR bits 1-0 son CKS, el
  divisor): con CKS=0/1 FRC nunca reiniciaba al comparar y con
  CKS=2 reiniciaba aunque CCLRA estuviera a 0; además OVF ya no
  se pone en el tick en que CCLRA deja FRC=0, solo al envolver.
  El fotograma compuesto retenido se invalida en reset, al apagar
  el 32X (cambio de juego) y al cargar estado: antes podía servirse
  el fotograma del juego/estado anterior si coincidían las medidas.
- **PRI/240 no se tocan**: la propuesta decía PRI bit13 / 240
  bit7, pero el manual 32X describe el registro Bitmap Mode por
  bytes (byte bajo: PRI bit7, 240 bit6, M1/M0 bits 1-0; byte alto:
  PAL bit15 solo lectura). El código actual (máscara `0xC3`,
  PRI=`0x80`, 240=`0x40`) coincide con el manual y los nueve +
  combinados componen bien con él; sintético: escribir `0x2001`
  se lee `0x0001`. Cambiarlo a bit13 habría roto la composición.
- **Inventario honesto** (implementado/deducido/no ejercitado):
  quedan como huecos conocidos el timing (caché sin líneas, sin
  wait states ni contención, DMA auto instantáneo, DREQ1 por
  sondeo, FEN siempre listo), WDT sin reset, firmware HLE sin
  funciones, FRT sin input capture y la rama en delay slot fuera
  de la regla rts/rte. Ver «Límites honestos». Para discriminarlos
  harían falta títulos fuera de la muestra (Doom, Metal Head o
  Tempo, Mortal Kombat II o NBA Jam T.E., y un cuarto combinado
  como Corpse Killer o Slam City).
- **Verificado**: sintéticos integrados A 103/103 (+UBSan/ASan) y
  B 76/76 (dos premisas de test cruzadas entre fases, CCLRA y el
  nivel DMA ch0, documentadas en el checkpoint; no regresión de
  código); AUTOPRUEBA OK; regresiones Mega Drive 9/9 exactas;
  SMS/Game Gear/FM con imagen y audio; nueve 32X a 1800
  fotogramas con hash RGB, nonblack, frames de audio y RMS
  idénticos a la 1.60 en los nueve y 10,8–15,9 ms/fotograma en
  máquina compartida (capturas inspeccionadas: Chaotix gameplay
  con HUD, Kolibri password, Virtua Fighter select, Star Wars
  logo); batería Mega-CD integrada 28/28 exit 0, incluidos los
  combinados Supreme (swap disco 1→2), Surgical y Night Trap
  discos 1/2; web Chromium carga Knuckles Chaotix 32X sin errores
  de consola. Falta el veredicto de Efren en su Windows/iPhone
  (incl. fps 32X). Los estados guardados de versiones anteriores
  pueden ser incompatibles por el cambio de núcleo.

## Novedades de la 1.60

Cuatro patrones generales de la HLE que exponian Surgical
Strike (Brasil, Sega CD 32X), Night Trap (Europa, Mega-CD
32X) y Popful Mail (USA); Ecco the Dolphin (Europa) ya
funcionaba en la 1.59 sin cambios. Sin parches por titulo:
semantica del contrato BIOS/CDC/SH-2 que faltaba. La HLE
sigue siendo parcial: no se promete el full set de Sega CD
sin probarlo entero (auditoria de patrones en el informe
de entrega).

![Surgical Strike: gameplay](md2win_1.60_surgical_gameplay.png)
![Popful Mail: gameplay](md2win_1.60_popful_gameplay.png)
![Night Trap: gameplay FMV con interfaz](md2win_1.60_nighttrap_gameplay.png)
![Night Trap disco 2: pide el CD 1](md2win_1.60_nighttrap_cd2.png)

- **Deteccion de combinado Mega-CD 32X**: no basta la
  cabecera IP `SEGA 32X`; Surgical dice `SEGA GENESIS` y
  lleva el sufijo en el identificador de volumen del
  sector 0 (`S_STRIKE32X`). Nucleo, escritorio y web miran
  tambien ese campo (bytes 16..27 tras `SEGADISCSYSTEM`).
- **SH-2: rama en el delay slot de un retorno**: el destino
  de retorno ya comprometido manda y la rama anidada no lo
  sobrescribe ni cambia PR (Surgical: `rts` con `bsr` en su
  delay slot repetia la limpieza de framebuffer sin llegar
  al handshake COMM). Solo retornos (`rts`/`rte`): la regla
  general para toda rama en delay slot rompia Chaotix y VR
  Deluxe, verificado por biseccion.
- **CDC: primer sector inmediato**, siguientes a 75/s. El
  cargador de Digital Pictures espera el primer sector en
  su primer sondeo CDCSTAT; con un periodo completo de
  espera su reintento negaba el contador y la cabecera de
  chunk quedaba `$FFFF`, colgando el master SH-2.
- **CDBSTAT `bios_status.w`**: el estado va en ambos bytes
  y leer datos es estado 1 (como reproduciendo), con
  CDCSTOP volviendo a pausa (5). El handler CDC de Night
  Trap enmascara `$10FF` y exige 1; antes leia `$0500`,
  nunca transferia sectores y el FMV quedaba negro con
  audio e interfaz vivos. Compatible con Lunar/Snatcher
  (5 en pausa, 1 sonando), Earthworm Jim (0 tras
  ROMPAUSEON), Batman y Keio.
- **Composicion 32X retenida**: se compone al final de las
  lineas activas, antes de VBlank, y el fotograma queda
  retenido para la salida; un BLAN en VBlank ya no borra
  el FMV antes de presentarlo.
- **Verificado**: Surgical titulo/FMV/gameplay con input y
  audio; Popful Mail titulo/gameplay/menus/audio y guardar/continuar
  en proceso nuevo (ranura 1 ELF WOODS persiste en el
  backup `.brm`, sin parche por titulo); Night
  Trap disco 1 intro/creditos FMV y gameplay con ventana
  FMV, plano, reloj, cambio de habitacion con el mando y
  audio; disco 2 arrancado directo pide `Insert CD #1 and
  press START`. Limites honestos: pulsar Start con el
  disco equivocado aun puede caer a negro, el cambio
  CD1->CD2 de Night Trap no se ha alcanzado en harness, y
  los juegos no estan verificados de principio a fin.
  Bateria Mega-CD integrada 28/28 exit 0, regresiones Mega
  Drive 9/9 exactas, SMS/Game Gear/FM y nueve 32X con
  imagen y audio. Los estados guardados de versiones
  anteriores pueden ser incompatibles por el cambio de
  nucleo.

## Novedades de la 1.59

Silpheed y Fahrenheit (Europa) arrancaban en negro. No era
región ni 32X: Fahrenheit Europe es Mega-CD plano (el disco
32X fue solo norteamericano). El patrón común es el contrato
de interrupciones de la BIOS que la HLE no sintetizaba entero:
quién habilita INT5, a dónde encadena un handler, qué confirma
CDCACK, cómo termina un handler parcheado y la visibilidad del
handshake DMNA/RET. Los arreglos son semántica general, sin
mirar el nombre del juego. Lunar Eternal Blue Japón, disco
completo, ya funcionaba en 1.58 y queda verificado.

![Silpheed: gameplay fase 1](md2win_1.59_silpheed_gameplay.png)
![Fahrenheit: gameplay FMV](md2win_1.59_fahrenheit_gameplay.png)
![Lunar Eternal Blue Japón: continuar](md2win_1.59_lunar_japon.png)

- **Fahrenheit**: ROMREAD/ROMREADN habilita IEN5 como la BIOS
  real; el destino por defecto de INT5 es un stub RTE (el
  juego encadena al handler anterior); CDCACK solo libera el
  frame ya transferido (orden CDCREAD→CDCACK→CDCTRN del
  streaming FMV). Intro, título START/OPTIONS y gameplay FMV
  con HUD verificados con input real, WAV RMS 3147.
- **Silpheed**: reentrar en la entrada de un IRQ parcheado
  activo es su epílogo (RTE), no un redisparo; latch de
  visibilidad DMNA/RET en 2M para handshakes que comprueban
  dos veces. Apertura, título, menú y fase 1 con score,
  enemigos y Game Over verificados, WAV RMS 2389.
- **Lunar Japón**: título, nueva partida, apertura, Dragon
  Ruins, guardado interno, continuar en proceso nuevo y copia
  a cartucho RAM verificados en 1.58 sin cambios; disco
  completo (195089 sectores de datos) frente al ISO USA
  truncado. Juego completo no verificado.
- **Verificación**: batería Mega-CD integrada 23/23 exit 0
  (los 20 de 1.58 más Fahrenheit, Silpheed y Lunar Japón),
  capturas inspeccionadas y WAV. Límites: latch DMNA/RET es
  compensación de granularidad deducida, no hecho hardware;
  CDCSTOP no limpia IEN5; Silpheed probado fase 1 y
  Fahrenheit intro/título/gameplay; HLE sigue parcial y falta
  veredicto Windows/iPhone de Efren.

## Novedades de la 1.58

Se cierran los límites seguros que quedaban de la 1.57: la
cutscene de Keio ya no sale magenta, hay cartucho RAM
Mega-CD y los estados registran el disco insertado.

![Keio Flying Squadron: cutscene con paleta natural](md2win_1.58_keio_cutscene.png)
![Shining Force CD: panel CARTRIDGE del cartucho RAM](md2win_1.58_cartucho_ram.png)
![Supreme Warrior: estado restaurado tras cambio de disco](md2win_1.58_estado_disco.png)

- **Keio cutscene con paleta natural ($2E8/$308)**: la causa
  no era fade a medias: CRAM conservaba la paleta del menú
  durante toda la cutscene. El módulo escribe la paleta de
  escena en el buffer `FFFB80`, pone `FFFE29` bit0 y llama
  `$308`; nadie en el juego lee ese bit, lo procesa la BIOS
  en el VINT con `$2E8`, que era retorno seguro. Ahora `$2E8`
  sube los 64 colores a CRAM preservando el puerto VDP del
  hilo interrumpido (sin eso las teselas caían en CRAM) y
  `$308` espera VSync real. Villano de sombrero morado,
  protagonista rubia con piel natural, bosque teal y
  transiciones negras verificados en secuencia sin saltar
  la cutscene; WAV idéntico a la base magenta.
- **Cartucho RAM Mega-CD de 128 KiB**: el cartucho oficial
  de 1 Mbit, siempre insertado y formateado si virgen
  (2045 bloques libres; la interna sigue con 125). Selección
  como en hardware: BURAM del sub = interna, MBURAM del
  principal = cartucho, con mapa directo $400001–$43FFFF.
  Mismo formato Sega `.brm`: exportar/importar cartucho en
  escritorio (menú Juego) y web (botón «💾 Cartucho RAM»),
  persistencia global compartida como el cartucho físico
  (`cache/saves/megacd_ramcart.brm` / IndexedDB), e importar
  un `.brm` mayor de 8 KiB por la vía existente lo enruta al
  cartucho. Shining lista el panel CARTRIDGE con COPY DATA
  y continúa solo desde cartucho (el propio juego ejercita
  READ/DEL/WRITE protegido/VERIFY en el cartucho); Lunar
  escribe sus slots en el cartucho al estar presente; Sonic
  sin cambios. Límite: sin interruptor para quitarlo, y
  COPY DATA por pad y guardar en campamento al cartucho no
  están probados con juego.
- **Estados que registran el disco insertado**: cada estado
  Mega-CD guarda la identidad del disco dentro (nombre,
  tamaño y huella de sector 0 + pistas + sectores de
  muestra; renombrar o convertir el formato no lo cambia).
  Cargar con el mismo disco es directo; con otro disco avisa
  con ambos nombres y pide el disco correcto, validándolo
  antes de tocar la unidad: cancelar o elegir otro no cambia
  el disco ni carga nada. Los estados antiguos sin disco
  registrado avisan antes de cargar sobre el disco insertado
  y el guardado automático cruzado ya no carga a ciegas.
  Probado Supreme disco 1↔2 en GUI de escritorio y web
  Chromium, con controles Sonic/Final Fight sin diálogo.
- **Verificación integrada**: autoprueba OK, Mega Drive 9/9
  exactas, SMS/GG Sonic, Phantasy Star Japan FM y los nueve
  32X con imagen y audio, batería Mega-CD completa 20/20
  (Sonic opening/Palmtree/especial, Final Fight JP/EU,
  Shining batalla/continuar, Earthworm Jim, Supreme swap
  1→2, Road QTE, SoulStar, Batman, Lunar, Snatcher sin
  salto, Keio largo/control/cutscene) con capturas
  inspeccionadas y WAV. Web Chromium: CHD por rangos, swap,
  backup, cartucho, estados con disco 18/18 y rotación
  83/83. Rendimiento solo en máquina compartida; falta el
  veredicto en el Windows y el iPhone de Efren. Los estados
  Mega-CD anteriores a 1.58 se rechazan por tamaño.

## Novedades de la 1.57

Se cierran los tres frentes que quedaban de la batería final:
Snatcher sin saltar la narración, Keio Flying Squadron jugable
y la fase especial de Sonic CD.

![Snatcher: narración sin salto](md2win_1.57_snatcher_narracion.png)
![Keio Flying Squadron: gameplay](md2win_1.57_keio_gameplay.png)
![Keio Flying Squadron: atractivo con fondo](md2win_1.57_keio_atractivo.png)
![Sonic CD: fase especial](md2win_1.57_sonic_especial.png)

- **Snatcher sin salto (HINT latcheado)**: la causa no era
  HLE/CDC, sino el modelo de interrupciones del VDP: el
  pending de HINT no se latcheaba con IE1=0. En hardware el
  pending se pone al desbordar el contador aunque IE1=0, solo
  lo limpia INTACK e IE1 solo compuerta IRQ4. Sin ese pending
  la dedicatoria dejaba el display apagado y todas las escenas
  cargaban en negro. Ahora la narración completa se ve, se
  llega a Junker HQ y las voces PCM de TALK están verificadas
  (canales PCM 0-3, voz RMS 1823,5 frente a música ~937).
  El pending de VINT se deja como estaba a propósito:
  preservarlo dejaba Fatal Rewind en blanco con el timing
  actual (verificado idéntico a la base con este fix acotado).
- **Keio Flying Squadron jugable**: rutinas bajas de la BIOS
  principal no sintetizadas ($298 pads, $2B0 tabla VDP con
  sombras, $2D0/$2D4 DMA, $2D8/$2DC display on/off, $2E4
  paleta) hacían que la película saliera negra y el título
  parcial; y el fondo del atractivo se perdía porque el
  CD-DA instantáneo hacía durar el aviso ANME solo 2828
  relojes. Se añade seek CD-DA genérico por distancia
  (estado 2, base ~37 ms + distancia, máx. ~0,62 s; una base
  mayor rompía la entrada a la fase especial de Sonic CD en
  la batería integrada y se ajustó con esa evidencia).
  Película con imagen, título completo, atractivo con fondo,
  Start, movimiento, disparo, score, Game Over/Continue y
  recarga de fase verificados con input real. Límite: la
  cutscene tras Start Game sale con paleta muy magenta/rosa
  sin probar correcta; varias rutinas bajas son deducidas de
  los llamadores, no de manual.
- **Sonic CD fase especial (ASIC Vdot/GRON)**: el stamp se
  calculaba, pero el sub-CPU esperaba a que Vdot llegara a 0
  y nuestro ASIC nunca lo decrementaba ni ponía GRON. Ahora
  la conversión tiene la duración documentada en relojes
  sub-CPU, Vdot decrementa a 0, GRON indica ocupado y la
  INT1 llega al completar. Fase especial visible y
  controlable (giro, salto en bola, tiempo, vuelta al
  título); opening y Palmtree sin regresión. Límite: stamp
  síncrono y sin contención Word RAM con GRON=1; probado el
  stage 1 por sound test hasta fin por tiempo, no destruyendo
  los 6 UFO ni otros stages.
- **Verificación integrada**: autoprueba OK, Mega Drive 9/9
  exactas, SMS/GG Sonic, Phantasy Star Japan FM y los nueve
  32X con imagen y audio, y batería Mega-CD completa
  (Sonic opening/Palmtree/especial, Final Fight JP/EU,
  Shining batalla/continuar, Earthworm Jim, Supreme swap
  1→2, Road QTE, SoulStar, Batman, Lunar, Snatcher sin
  salto, Keio largo y control) con capturas inspeccionadas
  y WAV. Web Chromium: CHD por rangos, swap, rotación y
  backup (ver checkpoint 1.57). Rendimiento medido solo en
  máquina compartida; falta el veredicto en el Windows y el
  iPhone de Efren.

## Novedades de la 1.56

La batería final Mega-CD queda integrada: SoulStar, Batman Returns
y Lunar Eternal Blue jugables en harness, Snatcher jugable con
salto de narración y Keio con el streaming CDC cerrado pero sin
cerrar el juego (ver límites, dicho claro).

- **ASIC gráfico unificado (SoulStar + Batman Returns)**: la
  interpretación real de `$FF8058` es bit2 SMS (mapa 4096), bit1
  STS (sello 32×32), bit0 RPT (repetir mapa); sellos 16×16 o
  32×32 en celdas VDP por columnas, sello 0 transparente, entrada
  de mapa con flip horizontal y rotación, offset de línea/dot
  `$60`, prioridad PM underwrite/overwrite y traza X/Y con signo
  (SoulStar arranca en negativo; sin signo su plano principal
  salía recortado). Verificado: SoulStar gameplay limpio con
  enemigos escalados y lunas completas, Batman conducción con
  carretera texturizada en perspectiva y Batmobile sin caja negra.
- **Word RAM fiel al manual**: dos bancos físicos de 128 KiB,
  vista 2M entrelazada por palabra, bancos 1M/1M según RET,
  vista dot del sub (un píxel por byte con prioridad PM) y vista
  cell del principal (columnas de celdas 32/16/8/4/4), registro
  de modo con máscara por lado y DMA CDC al banco correcto.
  Probado con test unitario completo y regresiones de batería.
  Ojo: el contenido de Word RAM se reinterpreta, así que los
  estados Mega-CD anteriores quedan incompatibles (el programa
  los rechaza por tamaño, no los carga corruptos).
- **Backup RAM compatible Sega (`.brm`)**: la imagen interna de
  8 KiB ya es el formato real (directorio, bloques normales y
  protegidos con ECC Reed-Solomon + CRC), no el formato propio
  MCD1. El `.sav` automático pasa a ser un `.brm` compatible con
  otros emuladores y los `.sav` MCD1 anteriores se convierten
  solos al arrancar o importar (Shining, Sonic y Lunar probados
  con payload idéntico y parser independiente). Nuevo en
  escritorio **Juego > Exportar/Importar backup RAM Mega-CD** y
  en web botones **💾 Backup RAM** / **📥 Importar backup**:
  acepta `.brm` Sega de 8 KiB, `.brm` de cartucho RAM si cabe en
  la interna y `.sav` MCD1 anterior; lo no reconocido se rechaza
  sin tocar la partida. Importar exige reiniciar el juego para
  que relea el directorio. Sin cartucho RAM emulado: solo se
  importa si cabe en la interna.
- **Lunar Eternal Blue (USA) jugable**: CDBSTAT byte0 con el
  estado que el juego espera en pausa (5 parado/pausado, 1
  sonando, 0 tras ROMPAUSEON con música: Earthworm Jim lo
  exigía y quedó verificado sin regresión), CDC host data
  destino sub-CPU (DD=3) de 2052 bytes y backup Sega. Título,
  slots, gameplay en Dragon Ruins y continuar desde backup
  convertido verificados en la batería integrada; el guardado
  en backup interna se verificó en la ruta larga aislada (en la
  integrada el menú de guardado se alcanzó y el propio juego
  pidió más MAG EXP para guardar). Su ISO de prueba está
  truncado (declara más sectores de los presentes; probablemente
  faltan voces PCM tardías): no se afirma disco completo.
- **Snatcher: título, intro y gameplay con salto**: mismo
  CDBSTAT, tiempo relativo de pista CDBSTAT sin el +150 (los
  cues de la narración CD-DA sincronizan) y CDC host DD=3.
  Saltando la narración se llega a Junker Headquarters y al menú
  ENTER/INVESTIGATE. **Sin salto sigue en negro tras la
  narración** (la escena carga en VRAM pero se pierde el
  encendido de display): no se afirma juego completo y las
  voces PCM no están verificadas.
- **Keio Flying Squadron: streaming CDC cerrado, juego no
  cerrado**: la longitud host correcta es 2052 bytes (con 2340
  el drenaje pisaba el frame esperado y el streaming quedaba en
  un sector). Ahora consume sectores consecutivos con audio PCM
  correcto, pero la película de apertura sale sin imagen, la
  escena de título sale corrupta (mitad superior negra) y el
  atractivo no sube el fondo (planos VRAM a cero) ni Start
  inicia partida en la ventana probada. Queda como frente
  abierto DMA/ASIC/Word RAM, no como jugable.
- **Sonic CD fase especial**: accesible por sound test, pero al
  confirmar queda en pantalla blanca con la pista CD-DA sonando,
  igual que en la 1.55: límite HLE preexistente, no probada.
- Verificado en la integración: autoprueba OK, regresiones Mega
  Drive 9/9 exactas, SMS/Game Gear/Phantasy FM y los nueve 32X
  con imagen y audio, batería Mega-CD completa (Sonic opening+
  Palmtree+special, Final Fight JP/EU, Shining batalla y
  continuar con backup convertido, Earthworm Jim, Supreme 1→2,
  Road QTE, SoulStar, Batman, Lunar continuar/menú de guardado,
  Snatcher
  con salto, Keio alcance real) con capturas inspeccionadas, y
  web Chromium CHD por rangos/swap/rotación/multitouch e
  import/export de backup sin errores de página. Los
  ms/fotograma de la máquina compartida no son veredicto de fps:
  falta la prueba de Efren en su Windows y su iPhone.

## Novedades de la 1.55

- **Cambio de disco Mega-CD en caliente** en escritorio y web:
  **Juego > Cambiar disco Mega-CD…** / botón **Cambiar disco**,
  habilitado solo en juego Mega-CD/Mega-CD 32X, sin reiniciar y
  conservando estado, backup RAM e identidad del juego en la
  biblioteca. Verificado con Supreme Warrior: pantalla
  «PLEASE INSERT DISK 2», cambio 1→2 y gameplay FMV del disco 2
  con HUD (núcleo y web Chromium).
- **Shining Force CD: batalla controlable y continuar.** La
  BURAM HLE leía los bloques en el desplazamiento equivocado y
  truncaba la partida a 64 B; ahora respeta nombre+flag+bloques
  (bloques protegidos de 32 B), BRMSERCH/BRMREAD/BRMVERIFY/
  BRMDIR/BRMINIT corregidos y la BURAM principal sin cartucho ya
  no comparte almacén con la interna. Verificado: partida creada,
  batalla con movimiento en cuatro direcciones, menú STAY y
  cancelación, y continuar desde backup en proceso nuevo
  (INNERBACKUP, backup idéntico tras continuar). Los backups
  viejos truncados no se recuperan.
- **Road Avenger (USA) jugable**: barrera DMNA/RET en Word RAM
  1M/1M corregida (el hardware completa el intercambio y limpia
  DMNA) y handlers trap14/trap15 instalados por el juego ya no
  los intercepta el HLE. Intro FMV completa, título, menú y QTE
  con tres éxitos de dirección (marcador 0→400→700→900),
  explosión/continue al fallar y audio fuerte sin clipping.
- **CHD web por rangos**: el `.chd` ya no vive completo en un
  ArrayBuffer; se lee por rangos del fichero con caché cruda
  LRU ≤8 MiB, prefetch y contrato WOULD_BLOCK en el núcleo (el
  CDC/CD-DA espera el seek en vez de cancelar). Heap JS en
  Chromium con Sonic CD Europa: ~332 MB (1.54) → ~18 MB en
  gameplay, 40 sectores idénticos a la 1.54, cambio de disco por
  rangos y fallback a memoria si el navegador/WASM no soporta
  la vía. En escritorio el proveedor nunca devuelve WOULD_BLOCK:
  sin cambio de comportamiento.
- **Rotación de pantalla web**: botón **⟳ Girar** que entra en
  pantalla completa (vista ampliada en iPhone Safari) girando
  todo el escenario 0°/90°/180°/270° sin deformar, pad táctil y
  multitouch correctos tras girar, giro persistente y puntero
  de ratón/pistolas deshaciendo el giro. 83/83 comprobaciones
  en Chromium móvil; iPhone real pendiente.
- Verificado en la integración: autoprueba OK, regresiones Mega
  Drive 9/9 exactas, SMS/Game Gear/Phantasy FM y los nueve 32X
  con imagen y audio, batería Mega-CD completa (Sonic opening+
  Palmtree, Final Fight JP/EU, Shining batalla/continuar,
  Earthworm Jim, Supreme 1→2, Road QTE) con capturas
  inspeccionadas, y web Chromium CHD por rangos/swap/rotación/
  multitouch sin errores de página. Los ms/fotograma de la
  máquina compartida no son veredicto de fps: falta la prueba de
  Efren en su Windows y su iPhone.
- Límites: estados Mega-CD anteriores pueden ser incompatibles;
  backup RAM formato propio `MCD1`; HLE parcial, otros juegos
  pueden fallar (ver «Límites honestos»).

## Novedades de la 1.54

- **Final Fight CD (Japón y Europa), Shining Force CD (USA) y
  Earthworm Jim Special Edition (Europa) jugables** en la BIOS HLE:
  tabla baja BIOS principal `$340-$368` (comm, INT2, security,
  handler VBlank), INT2 habilitado al volver SP init, tabla de
  vectores RAM/trap, BURAM de CPU principal, bit7 CDC de fin de
  transferencia, frame CDC consumido liberable sin CDCACK, banco
  Word RAM 1M y USERCALL2 guardando registros.
- **Supreme Warrior (Europa, Disco 1) combinado Mega-CD+32X**:
  sistema «Mega-CD 32X» en biblioteca/filtro/etiqueta; el firmware
  SH-2 arranca por la señal `_CD_` con cabecera+programa en el
  framebuffer, sin cartucho. Disco 2 y cambio de disco fuera.
- **DMA VDP desde Word RAM con una palabra de retardo**, como el
  cartucho SVP: sin él Final Fight salía con tiles espejados y
  Earthworm Jim/Supreme con planos garabateados.
- **Botones web**: multitouch real por dedo (diagonales y
  dirección+A/B/C/Start a la vez), sin diálogo de copiar ni zoom al
  mantener, botones más grandes con feedback, y pantalla completa
  con fallback de vista ampliada en iPhone Safari (Safari no permite
  pantalla completa real de página; confirmación en iPhone pendiente).
- Verificado: los cinco discos con título/gameplay/audio, Sonic CD
  opening+Palmtree, regresiones Mega Drive 9/9, SMS/Game Gear/FM,
  nueve juegos 32X, autoprueba y web Chromium con CHD.
- Límites: estados Mega-CD anteriores incompatibles (estado CDC
  nuevo); backup RAM formato propio `MCD1`; vistas Word RAM
  cell/dot aproximadas; HLE parcial, otros juegos pueden fallar.

## Novedades de la 1.53

**Opening FMV de Sonic CD arreglado** (elección de Efren el
2026-12-16). Esperar en el título ya no deja el marco con el
interior negro y en silencio: la animación de apertura se ve,
avanza con su música PCM y al terminar vuelve al título y a la
demo attract; Start durante el opening sale al título, como en el
juego real. Tres causas raíz, todas en `megacd.c`:

- **Vídeo negro**: la rutina baja de BIOS principal `$2D4` (DMA
  VDP) que usa OPEN_M no ponía el bit DMA del comando VDP. Sin ese
  bit, el comando solo fijaba la dirección y no transfería ningún
  tile: el marco (escrito por CPU) se veía y el interior quedaba a
  cero en VRAM. El streaming, la Word RAM y la cola DMA del juego
  ya funcionaban; faltaba ese bit en la HLE.
- **Silencio**: los sectores CDC se entregaban al instante, así que
  CDCSTAT siempre decía «dato listo» y la librería de streaming del
  SP nunca cedía el sub-CPU en su handler INT2; OPEN_S no llegaba a
  copiar el audio PCM a la RF5C164. Ahora los sectores llegan a
  75/s (1x, como el hardware), la librería cede entre sectores y
  OPEN_S copia. Efecto lateral realista: las cargas Mega-CD tardan
  lo que tarda el disco (pantallas de carga como en consola).
- **Nivel PCM**: la ganancia de salida PCM era ×2 (pico ~260, casi
  inaudible frente al CD-DA); ahora ×64, a nivel comparable al
  CD-DA (opening RMS ~1400, pico ~8300 en escritorio).

Verificación: secuencia de capturas del opening en varios tiempos
(escritorio CHD y cue/bin, y web Chromium con CHD, sin errores de
página, audio web RMS ~1498); opening completo hasta volver a
título/demo; Start sale al título; NEW GAME → Palmtree Panic sigue
jugable (16 anillos en la prueba); título/menú y CD-DA intactos;
regresiones Mega Drive 9/9 exactas; autoprueba OK; sintaxis JS OK.
Los estados guardados Mega-CD de versiones anteriores pueden ser
incompatibles (el estado creció con el temporizador CDC).

## Novedades de la 1.52

**CHD en web** (pregunta de Efren el 2026-12-16: «CHD en web no
soportado? Se puede solucionar?» — sí):

- Lector CHD v5 en JavaScript puro dentro del HTML: mapa Huffman/RLE,
  codecs `cdlz` (LZMA1 propio), `cdzl` (deflate) y `cdfl` (FLAC
  propio para CD-DA), sin CHD padre, mismo alcance que escritorio.
  Los hunks se decodifican bajo demanda con caché LRU de 32 hunks;
  no se expande el `.bin` (~580 MB en Sonic CD).
- Probado en Chromium headless con el CHD real de Sonic CD (Europa,
  338 MB): título PRESS START, menú NEW GAME y gameplay en
  Palmtree Panic (Sonic corriendo, anillos, tiempo avanzando) con
  entrada por teclado; ~11 ms/fotograma PAL en la máquina de
  pruebas (presupuesto 20 ms) y heap JS ~347 MB tras cargar.
  Sectores CHD en JS idénticos a los del lector de escritorio en
  17 LBAs repartidos por datos y audio.
- Arreglado de paso un fallo del `.cue` web de la 1.51: INDEX/PREGAP
  no se parseaban por precedencia de operadores y todo `.cue` daba
  «no tiene INDEX 01». Ahora `.cue`+`.bin` carga y llega al título.
- Límite honesto: el `.chd` completo vive en memoria; en iPhone
  Safari un CHD grande puede agotar la memoria. Sin confirmar aún
  en el iPhone de Efren.
- Regresiones: Mega Drive 9/9 exactas y autoprueba OK (ver
  checkpoint de la versión para SMS/Game Gear/32X).

## Novedades de la 1.51

Mega-CD / Sega-CD con **BIOS HLE** (decisión de Efren: intentar HLE,
sin pedir ni incluir BIOS real), implementación propia desde
documentación pública de hardware y el comportamiento observado del
IP/SP de Sonic CD:

- **Núcleo Mega-CD** (`megacd.c`): sub-CPU 68000, PRG/Word RAM con
  propiedad DMNA/RET y modos 2M/1M, gate array completo (comm,
  flags, CDC, CDD, fader, stopwatch, timer, máscara IRQ), CDC con
  destinos CPU/PCM/PRG/Word, CD-DA con pregaps y fader, PCM
  RF5C164, ASIC de fuente y de sellos con INT1 retardada, backup
  RAM 8 KiB con API BURAM (formato propio MCD1; RAM virgen se
  presenta formateada para no exigir la pantalla de opciones de la
  BIOS real) y rutinas bajas de BIOS principal observadas.
  Causa raíz del último bloqueo: CDCTRN transfiere 2048 bytes
  útiles Mode1; con 2336, R11A.MMD (256 KiB exactos) envolvía sobre
  su cabecera MMD y el cargador principal volvía sin entrar al juego.
- **Sonic CD (Europa) jugable probado**: título y menú NEW GAME con
  Start, Right cambia a D.A. GARDEN, confirmar entra en Palmtree
  Panic Zone 1; con Right/salto llega a 16 anillos a los 0'48"23.
  CD-DA pista 26 en el título y pista 3 en Palmtree; WAV de
  84,5 s con RMS 2188 y pico 14934. Rendimiento en harness
  cue/bin ~6,8 ms/fotograma PAL (presupuesto 20 ms) y en web
  WebAssembly ~12,6 ms/fotograma en la máquina de pruebas.
- **Escritorio**: `.cue`+`.bin` (varios ficheros, pregaps en fichero
  o PREGAP, Mode1/Mode2/AUDIO), `.iso` y `.chd` v5 con lector
  propio (mapa Huffman/RLE, cdlz/cdzl y cdfl con decodificador FLAC
  propio; 95 sectores comparados cue contra CHD sin diferencias
  útiles). Biblioteca con sistema Mega-CD, filtro, etiqueta
  `MEGA-CD`, carátula por ejecución, estados y `.sav` de backup RAM.
- **Web**: mismo núcleo con Mega-CD; `.cue`+`.bin` e `.iso` en
  memoria con proveedor de sectores JS→WASM, filtro/etiqueta
  Mega-CD y backup RAM en IndexedDB. CHD web no soportado (aviso
  claro): el lector completo está en escritorio.
- Regresiones: Mega Drive 9/9 exactas; Sonic SMS/Game Gear y
  Phantasy Star (Japan) con imagen y audio; nueve juegos 32X con
  imagen/audio entre 10,2 y 17,4 ms/fotograma en máquina compartida
  cargada; autoprueba OK; GUI real (Xvfb) abre el CHD, lo lista en
  biblioteca como Mega-CD PAL 1993 y guarda/carga estado.

## Novedades de la 1.50

Reparación de todo lo pendiente que era reparable sin inventar
hardware ni copiar código de otros emuladores:

- **FM YM2413 Master System con sonido.** Nueve canales, instrumento
  de usuario, modo ritmo y envolventes según el manual de aplicación
  de Yamaha. La causa de que no sonara nada era doble: el puerto
  `$F1` se descartaba y la detección exigía región japonesa en
  cabecera y el bit 2 de `$3E`, que Phantasy Star (Japan) no cumple
  (declara región de exportación): ahora la unidad FM se modela como
  instalada y los juegos la detectan sondeando `$F2`, como en
  hardware. Verificado con Phantasy Star (Japan): antes solo PSG
  (RMS 997, pico 7403), después música FM (RMS 953, pico 6703, notas
  nuevas en el espectro) con la misma captura de pantalla. El audio
  SMS/GG además se genera por instrucción, no por línea entera.

![Phantasy Star (Japan) con FM](md2win_1.50_phantasy_fm.png)

- **Efectos mid-line SMS/Game Gear.** Render por segmentos: una
  escritura al VDP a mitad de línea pinta antes el tramo ya barrido,
  así que paleta, scroll X y máscara parten la línea en el píxel
  aproximado; las escrituras en HBlank aplican a la línea siguiente
  entera, como en hardware. Sonic SMS y Game Gear dan capturas
  idénticas a la 1.49.
- **Base de datos de ROMs por título.** EEPROM: Greatest Heavyweights
  y Sports Talk Baseball (Sega), Bill Walsh y Madden 93 (EA), NFL
  Quarterback Club / '96 y Frank Thomas (Acclaim, con su página de
  8 bytes; College Slam también), tamaños reales Codemasters
  (MM2/Military 24C08 de 1 KB, MM96 24C16, Brian Lara/Shane Warne
  24C64 modo 3), Rockman Mega World japonés con SRAM ya no se
  confunde con la EEPROM de Wily Wars, y Acclaim por defecto también
  con inicio `$200000`. Región: los J-Cart europeos (Micro Machines
  2/96/Military, Pete Sampras, Brian Lara, Shane Warne, Super
  Skidmarks) arrancan PAL aunque la cabecera diga JUE; el override
  manual sigue mandando. Mando: los juegos que exigen mando de
  3 botones (Forgotten Worlds, Golden Axe II, Ms. Pac-Man, etc.)
  lo reciben automáticamente si no hay ajuste propio del juego.

![Micro Machines 2 en PAL con J-Cart](md2win_1.50_mm2_pal.png)

- **Caché SH-2 32X, coherencia y decodificación.** CCR con semántica
  del SH7604 (CP se autoclear, reservado a 0, palabra con el byte
  alto), array de datos espejado en toda la partición 110, array de
  direcciones sin líneas válidas y guarda de partición: los alias
  011/110/111 ya no golpean SDRAM/ROM/framebuffer. Los nueve juegos
  siguen entre 9,6 y 14,2 ms/fotograma en la máquina de pruebas.
- **Paridad web.** Multitap (automático según el juego / Team Player
  / EA 4-Way) con jugadores 3/4 por gamepad Bluetooth/USB, teclado
  o pad táctil asignable a cualquier jugador (con seguimiento por
  dedo: soltar un dedo ya no apaga el botón de otro); Mega Mouse,
  Menacer y Justifier por puerto apuntando sobre la pantalla;
  trucos Game Genie / Pro Action Replay guardados por juego; visor
  de memoria y CPU; selector de mando 3/6 botones con automático
  desde la base de datos.
- **Shader CRT de escritorio más rápido.** La etapa de pantalla
  (curvatura + rejilla + scanlines + viñeta) pasa de 36 bandas
  Pillow + multiply a una sola pasada C con las mismas fórmulas:
  ~8,4 → ~6,3 ms a 960×672 en la máquina de pruebas, diferencia
  media de 1,1/255 por canal frente a la ruta anterior. El bloom
  fusiona umbral y escala en una LUT. Arriba la ruta anterior,
  abajo la nueva:

![Shader CRT antes y después](md2win_1.50_crt.png)

- **Coloco DX**: aviso claro cuando falta el OTP en el `.sav`
  (ver límites). **B.O.B.**: regresión visual sin franjas.

![B.O.B. en la 1.50](md2win_1.50_bob.png)

- Regresiones Mega Drive 9/9 exactas, Sonic SMS/Game Gear con
  capturas idénticas a la 1.49, nueve juegos 32X por debajo de
  16,7 ms/fotograma y autoprueba OK. Los estados guardados de SMS
  de versiones anteriores se rechazan (el estado creció con el FM).

## Novedades de la 1.49

Optimización 32X: de unos 30 fps a objetivo 60 fps. Ejecución SH-2
por lotes con sincronización en cada interacción observable, salto de
bucles de espera, rutas rápidas de bus y núcleo compilado con `-O3`.
Los nueve juegos probados bajan de 19–24 ms a 9,5–14,6 ms por
fotograma; gráficos idénticos por hash en Star Wars y Chaotix, audio
al mismo nivel con fase PWM ligeramente distinta.

## Historial de versiones

### 1.69 — DMA DREQ-PWM con ritmo, tiempo de firmware y SCI cruzado

Motocross jugable en harness (el HLE arrancaba el SH de usuario
antes de que el 68K acabara su init y su FM=1 era borrado; ahora
hay tiempo de firmware tras RES con M_OK/S_OK al final), Doom
Resurrection a título y menú New Game (DMA DREQ-PWM limitado al
espacio libre del FIFO PWM L/R/mono; menú congelado sin entrar
en partida, no jugable declarado) y SCI cruzado master↔slave
(X-Men despierta al slave y cae en debug por TRAPA #65 a vector
vacío; quirk por ROM no integrado sin aprobación de Efren).
Soulstar X cerrado racy/roto en hardware sin warmup, paneles ISS
sin corrupción de núcleo probada, After/FIFA sin causa ni
parche. Estados 32X de ≤1.68 rechazados (payload SCI+firmware).

### 1.68 — Caché SH-2 real y Team Player (ISS Start)

Caché SH7604 real siempre activa (4 KB, 4 vías, write-through,
CCR/purga/arrays, limpia en arranque/reset, en save states;
estados 32X ≤1.67 rechazados) sin regresión en la batería de
nueve con input y sin input; Soulstar sigue sin desbloquear y
el LRU exacto/arbitraje/prefetch quedaron fuera sin batería
completa. Team Player: habilitar TR con TH=0/TR=0 arranca el
paquete alineado (causa probada del desplazamiento de 2
nibbles en ISS Deluxe; Start aceptado e idéntico a sin
multitap, Gauntlet/RBI idénticos; menú/partido con TP y
banderas sin cerrar). Spider-Man no estaba atascado: Start
tardío a ciudad/menú/gameplay. Doom Resurrection, After
Burner, Motocross, X-Men, FIFA 96 y Soulstar X siguen sin
desbloquear, sin parches por juego. Regresiones completas y
verificador en Novedades.

### 1.67 — Residuales MD/SMS/GG: Skidmarks, Sports Pad, gafas 3D, link loopback

Plano inválido >4096 celdas envuelto (registro de Super
Skidmarks limpio, parche general con sintético y controles
idénticos); Gauntlet 4 y Winter Challenge cerrados sin parche
(transición de attract y divergencia de escena, no fallos);
ISS Deluxe sin causa probada y Start muerto con Team Player
(límite honesto). Sports Pad como trackball de ratón/toque en
los 3 juegos oficiales y gafas 3D en anaglifo/SBS reteniendo
el fotograma por ojo, en escritorio y web, con
signo/sensibilidad sin calibrar. Cable link GG solo en
loopback local etiquetado y apagado por defecto (no es 2
jugadores; diseño de dos instancias documentado). Guardar
real + continue probados en EEPROM/Nomo (4/4 con control),
16 estáticos SMS sin patrón y homebrew silenciosos que no
deben sonar. 32X sin toggles sin probar: diagnóstico por
título y desbloqueo en curso, no cerrado. Regresiones: MD
9/9 exactos + muestra, SMS/GG idéntico a 1.66 en muestra,
32X nueve idénticos, Mega-CD 28/28, GUI Xvfb y web Chromium
móvil sin errores.

### 1.66 — 32X fullset: barrido 38, detección $3C0, región, IO TH y DMAC

Barrido 38: ok-render 28→33, negro 8→1, PAL automático 4→2,
adaptador 35/38→38/38, hash/RMS idénticos a la 1.65 en 28/38.
Detección por cabecera SH-2 `$3C0` saneada + sistema 32X explícito,
con la detección real decidiendo región `-50`/SSF/SVP (Mega Drive
plana renombrada `.32x` exacta); `-50` ya no fuerza PAL en 32X
(MKII/Soulstar NTSC, Darxide/Shadow PAL); pull-up de TH y estado IO
que deja el BIOS Mega-CD (`ctrl=$40` al cargar/reiniciar disco, por
Silpheed/Popful/Road Avenger); SH-2 `pend_ret` PR solo con delay
slot `bsr`/`jsr`/`bsrf` (World Series Baseball); DMAC CHCR
TS/AR/DREQ por canal/DRCR (Sangokushi IV, WrestleMania); registros
VDP 32X gateados por FM. WWF Raw, WSB, Sangokushi IV y WrestleMania
salen del negro; FIFA título (menú corrupto), Spider-Man
logo/copyright. Sintéticos 11/11 + 38/38 + 12/12. Regresiones
MD/SMS/GG/32X/combinados/Mega-CD/GUI/web verificadas con la fase de
audio de Earthworm Jim declarada. Límites: Doom Resurrection negro,
After Burner blanco, Motocross estático, Soulstar/X-Men protos,
FIFA menú, Spider-Man sin gameplay, NBA Jam negro a 1800 en
dirigido, fps de Efren pendiente.

### 1.65 — Mega Drive fullset: barrido 859, open bus, TL, región, HINT, Lock-On y .7z

Barrido 859: ok-render 753→762 en resweep, negro 14→6, PAL automático 178→203. Open bus/BUSACK, Team Player TL latch, EUROPE/`-50` PAL y Japón, HINT +1 (Lemmings 2), EEPROM/J-Cart/SRAM, LCB/espejos VDP/ROM ventana baja/copier/V30/reset, estado con identidad (ruptura), EA ilegales con inmediato a An permisivo; regresiones S&K/Madden/Golden del resweep corregidas y muestra 49 sin ninguno peor. Lock-On con parche de 256 KB del usuario y Blue Sphere; `.7z` escritorio+web y `.rar` con error claro. Regresiones MD/SMS/GG/32X/combinados/Mega-CD/GUI/web verificadas con diferencias de fase declaradas. Límites: Winter RMS mitad, ISS banderas, Gauntlet ruta, Wonder Library, Mode 4 diferido.

### 1.64 — Game Gear fullset: barrido 373, modo SMS, Codemasters, EEPROM

Ver «Novedades de la 1.64». Barrido 373×2×1800: métrica de
ok-render 316/negro 13/corrupto 10/estático 14+11/silencioso 9 a
ok-render 327/negro 3/corrupto 10/estático 13+11/silencioso 9;
final de ok-render 350 a **373/373** en el alcance del barrido
(+23, regresiones de categoría 0, crash 0; ok-render no es jugable
al 100 %). Registros VDP power-on oficiales, modo SMS en Game Gear
(12, 256×192/224, Start = Pausa, sin FM, status persistente),
Codemasters completo, EEPROM 93C46 128 bytes, Ernie 8K, Nomo 256
bytes, quirk Shining [T-Eng] por sha, base de datos de 22 sha256
exactos, backup por juego y estados v5. SMS rebarrido 333: final
ok-render 315/estático 16/silencioso 2 idéntico a la 1.63, hash
330/333. Regresiones Mega Drive 9/9, 32X 9+5 y combinados
idénticos, Mega-CD 28/28 con PNG 410/410.

### 1.63 — Master System fullset: barrido 333, Codemasters, FM auto, paddle/phaser

Ver «Novedades de la 1.63». Barrido 333×2×1800: de ok-render
282/negro 14/estático 20+7/corrupto 7/silencioso 3 a ok-render
315/estático tardío 16/silencioso 2/negro 0/sin respuesta 0/
corrupto 0, mejora 36, igual 297, empeora 0, crash 0/333.
Post-BIOS SP/registro 10, firma Codemasters + selector, FM auto
Japón/siempre/nunca, contador V, overshoot, LSB $BF, status sin
render, fase IRQ/contador, phaser ±8 con `H=22+x/2`, paddle,
región auto PAL, detección Game Gear/copier, sin `.sav` vacío,
estados v4 que aceptan v3/v2. Regresiones Mega Drive 9/9, 32X
9+5 y combinados con hash idéntico, Mega-CD 28/28 y PNG 378/378.

### 1.62 — Muestra 32X ampliada: Doom, Metal Head, Tempo beta, MKII, NBA Jam T.E. y Corpse Killer

Ver «Novedades de la 1.62». EEPROM/SRAM con RV, handshake COMM,
pilas SH-2, PEN y cabecera de módulo por estructura; sintéticos
8/8 + 0/4001, 10/10 y 9/9; nueve 32X con hash idéntico a la 1.61;
batería Mega-CD 28/28. Tempo beta sin gameplay controlable
demostrado; Corpse Killer se juega con el mando en el puerto 2.

### 1.61 — Fase 32X: inventario de contrato y semántica SH-2/FRT

Ver «Novedades de la 1.61». Sintéticos 103/103 + 76/76, nueve 32X
con hash idéntico a la 1.60, batería Mega-CD 28/28.

### 1.60 — Surgical / Popful / Night Trap / Ecco

Ver «Novedades de la 1.60». Detección de combinado por volumen,
rama en delay slot de retorno, CDC primer sector y CDBSTAT.

### 1.58 — Keio cutscene, cartucho RAM, estados con disco

Ver «Novedades de la 1.58».

### 1.57 — Snatcher sin salto, Keio jugable, Sonic CD fase especial

HINT latcheado, rutinas bajas BIOS y seek CD-DA, ASIC Vdot/GRON.

### 1.56 — ASIC unificado, Word RAM fiel, backup Sega .brm, SoulStar/Batman/Lunar

Ver «Novedades de la 1.56». Snatcher jugable con salto; Keio con
streaming CDC cerrado pero juego sin cerrar, dicho claro.

### 1.55 — Cambio de disco, Shining batalla/continuar, Road Avenger, CHD web por rangos y rotación

Ver «Novedades de la 1.55».

### 1.54 — Final Fight, Shining, Earthworm, Supreme Mega-CD 32X y botones web

Ver «Novedades de la 1.54».

### 1.53 — Opening FMV de Sonic CD
Bit DMA en la rutina BIOS `$2D4`, sectores CDC a 75/s y ganancia
PCM a nivel CD-DA: el attract de apertura se ve y se oye entero,
con vuelta a título/demo y salida con Start.

### 1.52 — CHD en web
Lector CHD v5 en JS (LZMA/FLAC propios, hunks bajo demanda);
Sonic CD Europa jugable en navegador desde el .chd. Arreglo del
parseo INDEX/PREGAP del .cue web.

### 1.51 — Mega-CD con BIOS HLE
Sub-CPU, Word RAM, CDC/CD-DA, PCM RF5C164, ASIC, backup RAM y HLE
CDBIOS/BURAM; Sonic CD (Europa) jugable hasta Palmtree Panic.
Escritorio cue/bin/iso/CHD v5; web cue/bin/iso.

### 1.50 — Reparación completa
FM YM2413 con sonido, mid-line SMS/GG, base de datos de ROMs
(EEPROM/región/mando), caché SH-2 decodificada, paridad web
(multitap/gamepads/ratón/pistolas/trucos/visor), shader CRT en una
pasada C, aviso de OTP de Coloco DX y B.O.B. como regresión visual.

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

- Web: filas de la biblioteca responsive en iPhone; portada, nombre, sistema y botones ya no se cortan.
