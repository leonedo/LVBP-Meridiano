# CLAUDE.md

Base de templates HTML para gráficos Lottie en CasparCG (webcg-framework).

## Este repo: LVBP para Meridiano TV

Dieciséis gráficos Lottie en League Gothic (cada carpeta trae su `font/`; `fPath` = `font/LeagueGothic-Regular.otf`),
más uno en 3D (`zonacaliente/`, ver *Zona caliente 3D*).
Las keys del UPDATE de cada uno están en su `data.md`.

| Carpeta | Qué es | Flujo | Salida |
|---|---|---|---|
| `score/` | Pizarra: escudos, carreras, inning, conteo, outs, bases y barra de bateador/lanzador | `play` (0–106) → stages `marcador` → `jugadores` → `sinjugadores`, los tres `pause` | `salida`: la entrada al revés (3,5 s); desde `jugadores`, `salida_jugadores` baja antes la barra (4,5 s) |
| `defensiva/` | Campo con las 9 posiciones, escudo y nombre del equipo, línea de información. Grande, al centro: el cambio que pidió el canal | stage `play` pause (0–104) | `salida`: la entrada al revés (3,5 s) |
| `defensiva_lateral/` | La defensiva original: el mismo gráfico, más chico y a la derecha. El canal quiere tener las dos; mismas claves que `defensiva` | stage `play` pause (0–78) | `salida`: la entrada al revés (2,6 s) |
| `lanzador/` | Tabla del lanzador: escudo, nombre, mano, temporada y 6 estadísticas | stage `play` pause (0–35) | `salida`: la entrada al revés (1,2 s) |
| `bateador/` | Barra baja del bateador: escudo, número, posición, nombre, 4 estadísticas y temporada | stage `play` pause (0–36) | `salida`: la entrada al revés (1,2 s) |
| `bateador_informacion/` | La misma barra con una línea de texto libre (`texto`) en lugar de las estadísticas; el uso todavía no está definido | stage `play` pause (0–36) | `salida`: la entrada al revés (1,2 s) |
| `ofensiva/` | Lineup: escudo y nombre del equipo, 9 filas (posición, jugador, valor) y línea de información. Va arriba del score, en la misma columna | stage `play` pause (0–41) | `salida`: la entrada al revés (1,4 s) |
| `3enlinea/` | Los próximos tres bateadores (nombre y valor) y la publicidad a la derecha (`publicidad`, una imagen). Va arriba del score, en el mismo lugar que `ofensiva` | stage `play` pause (0–59) | `salida`: la entrada al revés (2 s) |
| `parcial/` | Score de fin de inning: escudos, C H E de los dos equipos, inning con su flecha, los tres bateadores del próximo inning y la publicidad (`publicidad`, una imagen). Abajo al centro, a la izquierda del score | stage `play` pause (0–32) | `salida`: la entrada al revés (1,1 s) |
| `prevenido/` | El bateador en el círculo: una fila (nombre y valor) y la publicidad a la derecha (`publicidad`, una imagen). El mismo armado que `3enlinea`, en el mismo lugar | stage `play` pause (0–48) | `salida`: la entrada al revés (1,6 s) |
| `final/` | Score final (line score): escudos, carreras por inning (la columna 9 es la del último inning), C H E y, abajo, ganador, perdedor y MVP; esa barra se apaga con `barra_opacidad` para usarlo a mitad de juego. Abajo al centro, en el lugar de `parcial` | stage `play` pause (0–33) | `salida`: la entrada al revés (1,1 s) |
| `placa_juego/` | JUEGO DE HOY, **versión preliminar**: la placa de pantalla completa antes del juego, con los dos escudos y nombres, la liga arriba y el estadio abajo. Trae MAGALLANES y TIBURONES en el diseño (el juego del 2026-10-13); los escudos son imágenes (`escudovisita`/`escudolocal`), cada una la mitad entera de la caja (fondo del equipo, marca de agua y escudo, 465 × 419), y en `images/` están los ocho como `<equipo>.png` (`aguilas`, `bravos`, `cardenales`, `caribes`, `leones`, `magallanes`, `tiburones`, `tigres`); `img_1`/`img_0`, las rutas de v0.0.17, quedan como copia de Magallanes y Tiburones. El VS va en una caja roja, como en `duelo_lanzadores` | stage `play` pause (0–74) | `salida`: la entrada al revés (2,5 s) |
| `duelo_lanzadores/` | EL DUELO, el vs de lanzadores: armado sobre la placa de juego (la misma caja, el título que sube y las medias placas como escudos, `escudovisita`/`escudolocal` con los mismos ocho `<equipo>.png`, entintados de azul), con la foto de cada lanzador delante de su escudo (`fotolanzadorvisita`/`fotolanzadorlocal`, por defecto transparentes), el VS en una caja roja, la barra de los nombres y abajo la tabla blanca de 5 estadísticas (visita a la izquierda, local a la derecha, rótulos en la columna roja del centro). Al centro, gráfico solo | stage `play` pause (0–75) | `salida`: la entrada al revés (2,5 s) |
| `himno_nacional/` | Lowbar del himno nacional: la barra del bateador con la bandera (`bandera`, una imagen) en lugar del escudo, el país (`texto`) en la barra blanca y HIMNO NACIONAL (`titulo`) en la pestaña negra. Por defecto, Venezuela. Va en el mismo segmento que `placa_juego`, como segunda opción (pedido de Leon, 2026-10-26); abajo a la izquierda, en el lugar de las barras de bateador | stage `play` pause (0–31) | `salida`: la entrada al revés (1 s) |
| `posiciones/` | Tabla de posiciones, pantalla completa: una caja roja con POSICIONES, una blanca con el logo de Meridiano que sube y destapa la tabla (8 filas: barra del equipo, nombre, JJ, JG, JP y DIF). Las claves son las de `posiciones` de LVBP-Venevision sin AVE (`equipo<n>`, `JJequipo<n>`… y en cada fila las 8 barras apiladas, `<SIGLAS><n>_opacidad`), para que el controlador arme las dos igual (2026-10-28) | stage `play` pause (0–57) | `salida`: la entrada al revés (1,9 s) |
| `arbitros/` | Los cuatro árbitros: un panel gris con el nombre y la posición de cada uno (`UMPIREHOME`, `UMPIREPRIMERA`, `UMPIRESEGUNDA`, `UMPIRETERCERA`, las claves del gráfico de árbitros de IVC) y la pestaña negra con ARBITROS. Entra una tarjeta negra con ARBITROS espaciado que sube y destapa el panel. Abajo a la derecha (x 1350–1727, y 667–882) | stage `play` pause (0–41) | `salida`: la entrada al revés (1,4 s) |
| `zonacaliente/` | **Zona caliente 3D** (Three.js, no Lottie): la copia compilada de `zonacaliente-mtv/` del repo `leonedo/3d-gx-poc`. El campo visto desde detrás del home con las tres zonas (porcentaje, conexiones y promedio en un cartel sobre cada una), la barra del bateador abajo y la pantalla gigante con el logo de Meridiano o el sponsor (`publicidad.js`). Las claves de IVC (`porcentaje1..3`) sirven tal cual; las demás en su `data.md`. **Necesita CasparCG con GPU** (la 2.5.1 con el arreglo de #1834 que instala cue-qs-beisbol, o la 2.6.0; `enable-gpu` + `d3d11`); sin WebGL muestra un aviso rojo y la API responde igual. En el 2.3.2 de LVBP-Stats **no sale** (Leon, 2026-11-03: los `PRINT` salen transparentes, el bug #1834 también está ahí): es sólo para cue-qs-beisbol | `play`: entrada (3,8 s) y queda quieto; sin stages, `next` no hace nada | `stop`: la entrada al revés (3 s) y suelta la capa |

### Zona caliente 3D (`zonacaliente/`)

No es un Lottie y no pasa por nada de este repo: no carga `../index.js`, `lottie.js` ni
`webcg-framework.umd.js`, y `prep.js` y `lint.py` lo saltean solos (no tiene `data.json`). Son tres
archivos: `zonacaliente-mtv.js` (todo embebido: Three.js, la escena GLB, el logo, la League Gothic y
el mapa de entorno, 1,2 MB; 0,4 MB en el zip), `publicidad.js` (el sponsor de la pantalla gigante;
`null` = sin sponsor, queda el logo) e `index.html` (el `zonacaliente-mtv.html` del POC, renombrado
para seguir la convención de las otras carpetas: el controlador lo llama
`LVBP-Meridiano/zonacaliente/index`). Lo pidió Leon el 2026-11-03, después de aprobar el diseño del
POC (PR #2 de `3d-gx-poc`).

**Cualquier cambio va en `leonedo/3d-gx-poc`, `zonacaliente-mtv/`** (`src/main.js`,
`blender/build_scene.py`), y de ahí se copia lo compilado: `npm run build` en ese repo y copiar
`templates/zonacaliente-mtv/zonacaliente-mtv.js` (y `publicidad.js` si cambió) acá. Esta copia es del
commit `dfec0c6` de ese repo (rama del PR #2). Su README tiene el contrato entero, la receta de
Blender, las herramientas de preview (`tools/preview.mjs`, por software, sin GPU) y lo que se sabe
de CasparCG con GPU (`docs/casparcg_1834.md`: la 2.5.1 oficial de Windows sale transparente con
`enable-gpu`; va la 2.5.1 con el arreglo de #1834, la que instala cue-qs-beisbol desde el
2026-11-04, la 2.6.0 de build propia o la 2.5.0).

El bundle está compilado para Chrome 79 (`target` de esbuild en `tools/build.mjs` del POC): el
CasparCG 2.3.2 de LVBP-Stats trae CEF 79, que no parsea `??` ni `?.`. Si se recompila con otro
target, en ese server falla entero con un SyntaxError, sin aviso.

Probada por Leon en Windows el 2026-11-03 (Intel Iris Xe) con esta misma copia: en la 2.6.0 propia
(la 2.5.1 con el arreglo, la que instala cue-qs-beisbol) sale bien, 56,6 fps en la pausa y 40 en
la entrada, y el `stop` suelta la capa a los 2,75 s; en el CasparCG 2.3.2 de LVBP-Stats carga sin
errores pero el canal sale transparente, con o sin `enable-gpu`. Por eso no va en LVBP-Stats
(Leon, 2026-11-04). El detalle, en el README del POC, *Probado en Windows*.

Las claves: las de IVC (`porcentaje1..3`) sirven tal cual, y con ellas solas el gráfico ya se ve
bien (los carteles, sin la barra negra). cue-qs-beisbol manda además las nuevas desde su PR #18
(2026-11-04): `conexiones1..3` (el TC de la API, las veces que bateó hacia esa zona),
`promedio1..3`, `conexiones` y `promedio` (el total y el promedio de las tres), `jugador`,
`subtitulo` e `inclinacion`. `inclinacion` es el ajuste del operador antes del `play` (un slider
en el cliente, de −4 a +10 desde el 2026-11-04, antes de −8; el template acepta de −10 a +20). Medido en la pausa: la pantalla
gigante entra entera hasta −4; desde −5 asoma por arriba del cuadro y a −8 se pierden el borde y
la punta del logo (igual en CasparCG, medido por Leon). El sponsor lo escribe la app en
`publicidad.js` (base64: con `file://` no se puede mandar una ruta).

Cómo se ve cada uno, en [capturas/](capturas/): `<gráfico>.png` es la pantalla completa con data de
ejemplo (muestra dónde cae en el cuadro) y `<gráfico>_equipos.png`, todos los equipos (en `score`,
los 56 cruces `visita_vs_local`, igual que en `parcial` y `final`; `3enlinea` y `prevenido` no tienen equipos: `<gráfico>_publicidad.png` muestra la
publicidad vacía, con logos de distintas proporciones y con una ruta que no carga; `placa_juego`
y `duelo_lanzadores` muestran los ocho de visita y de local, en cruces de a uno). Son de v0.0.7
(las de `ofensiva`, de v0.0.9; las de `defensiva_lateral`, del 2026-10-06; las de `3enlinea`,
`3enlinea_publicidad.png` del 2026-10-06 y `3enlinea.png` del 2026-10-24, con la publicidad por
defecto; las de
`prevenido`, del 2026-10-07; las de `final`, del 2026-10-10; las de `placa_juego`, del
2026-10-24, con la caja del VS; las de `parcial`, `parcial_equipos.png` del 2026-10-07 y `parcial.png` del 2026-10-21,
con la publicidad por defecto; las de `duelo_lanzadores`, del 2026-10-24, con la foto de ejemplo en
`duelo_lanzadores.png`; las de `himno_nacional`, del 2026-10-26 (`himno_nacional.png`, del 2026-12-04, con REPÚBLICA), sacadas de CasparCG 2.5.1: `himno_nacional_variantes.png`
muestra minúsculas, textos largos, una bandera de otra proporción, una ruta que no carga y `""`; las de
`posiciones`, del 2026-10-28, con `posiciones_equipos.png` en 8 casos que ponen cada equipo en las 8 filas); las de `arbitros`, del 2026-11-04: `arbitros_variantes.png` muestra minúsculas, un nombre largo, `""` y otro título; la de
`zonacaliente`, del 2026-11-03, la pausa con el ejemplo de su `data.md`, renderizada por software en
Chromium sobre un fondo oscuro, no en CasparCG: si un
gráfico cambia, hay que regenerarlas. No entran al zip (`.gitattributes`).

Textos: salen en mayúsculas aunque lleguen en minúsculas (ver *Mayúsculas* en Convenciones del
Lottie). En `ofensiva` los nombres van como `NOMBRE APELLIDO` hasta 18 caracteres y como
`N. APELLIDO` si pasan de eso: más largos encogen a la vista (21 caracteres, un 20 %). En
`3enlinea` el mismo formato entra siempre al tamaño del diseño (el lugar alcanza para unos 25). En `prevenido` el
nombre es más grande: `N. APELLIDO` entra al tamaño del diseño hasta unos 15 caracteres.

Video de referencia del diseñador: `GRAPHICS FINAL LISTO.mp4` (2026-10-04, 23,976 fps, en Descargas
del usuario), con todos los gráficos al aire. Ahí score y defensiva son la versión **original**: una
diferencia con lo nuestro puede ser un cambio decidido después, no un error. Lo que confirmó: todas las
salidas son la entrada al revés (score incluido). Muestra JUEGO DE HOY, que llegó después como
versión preliminar (`placa_juego`): ahí el logo de Meridiano sale recortado por la caja; el video es
otra revisión (sin la línea de la liga arriba, y el logo termina más abajo: queda una punta adentro
de la caja). El PARCIAL del video es una versión anterior: con el logo de Gatorade, sin la columna de
los próximos bateadores y con la flecha del inning amarilla. El SCORE FINAL del video (LINESCORE)
no tiene la barra de ganador, perdedor y MVP, y su columna 9 dice 9 (el export trae X). Pendiente con el diseñador: en lanzador y bateador el video es otra revisión
(encabezado del lanzador corrido, "TEMPORADA" espaciado, nombre del bateador más grande y sin el
triángulo amarillo). En `ofensiva` la línea de información va centrada, como en el video.

Escudos: en las dos defensivas, `ofensiva`, `lanzador` y las dos barras de bateador son
`AGUI/ANZ/BRAVOS/CARD/LEO/MAGA/TIBUS/TIGRES_opacidad` y arrancan ocultos por CSS en `index.html`
(en `ofensiva` cada escudo trae el color del encabezado); en `score`, `parcial` y `final` son
`<SIGLAS>LOCAL_opacidad` y `<SIGLAS>VISITA_opacidad`, arrancan visibles y el controlador apaga los
que no van. `parcial` usa a propósito las mismas claves que `score` (escudos, `inning`, flechas y
carreras), y arranca igual: el controlador puede mandarle la misma data. `final`, las de `parcial`
(escudos, carreras, hits y errores), y las carreras de cada inning en el mismo estilo
(`INNINGVISITA1–9`, `INNINGLOCAL1–9`). En `placa_juego` y `duelo_lanzadores` son imágenes
(`escudovisita`/`escudolocal`, la media placa de cada equipo) y los dos gráficos traen los mismos
ocho PNG en su `images/`.

Estadísticas: en `lanzador` y `bateador` los casilleros son genéricos, `etiquetaN` (rótulo) y
`valorN` (número), para poner cualquier estadística en cualquiera. Todas las cajas de rótulo tienen
el mismo ancho, y las de valor también, para que cualquier texto entre en cualquier casillero. En
`ofensiva` y `3enlinea`, `valorN` es la columna sin rótulo de cada fila, y en `prevenido`, `valor`
(el diseño muestra el average). En `duelo_lanzadores`, cada fila es `etiquetaN` (la columna del
centro) y los valores de los dos lanzadores, `valorvisitaN` y `valorlocalN`.

Fotos: en `duelo_lanzadores`, `fotolanzadorvisita`/`fotolanzadorlocal`, delante de la media placa
de su equipo. Las dos capas comparten el asset (600 × 436, `pr` `xMidYMax meet`): una foto de
cualquier proporción entra entera, centrada en su mitad y apoyada en la barra de los nombres. Por
defecto es `images/foto.png`, transparente: sin foto queda el escudo solo. La del diseño (un recorte
sin fondo, un jugador con gorra de Cleveland) queda en `images/foto_ejemplo.png` para probar.

Publicidad: en `3enlinea`, `parcial` y `prevenido` el cuadro de la derecha es la capa de imagen
`publicidad` (107 × 110, 217 × 168 y 81 × 65). El cliente manda la ruta del logo y entra entero, de cualquier proporción (ver *Reemplazo de
imágenes*). En `prevenido`, por defecto es `images/publicidad.png`, transparente: sin logo no sale
nada. En `parcial` y `3enlinea` sale un logo: Pepsi en `parcial` (`images/pepsi.png`; pedido de
Leon, 2026-10-21) y Speed Stick en `3enlinea` (`images/speedstick.png`, 2026-10-24, de la imagen que
mandó Leon, de 106 × 112: llevada a 107 × 110 sin deformarla, recortando 1,5 px arriba y abajo del
fondo azul), los dos del tamaño exacto del cuadro; la `publicidad.png` transparente queda en la
carpeta sin usar. El
diseñador la mandó primero como un rectángulo verde de forma y después como un PNG verde: si otro
gráfico con Gatorade llega con el rectángulo, se puede convertir en `prep.js` en una capa de imagen
como esta, sin pedírselo.

Banderas: en `himno_nacional`, `bandera` (129 × 86 en pantalla, 3:2). El asset conserva el tamaño
del export (3840 × 2560) y el archivo por defecto es `images/venezuela.jpg` a 258 × 172: Lottie
escala cualquier archivo a esa caja. Recorta (`slice`, el default): una bandera de otra proporción
llena la caja, cortada a los lados.

⚠ Las dos barras de bateador y `parcial` llevan la clase `titulo` en **dos capas a propósito**: son las dos mitades de la cortina
de entrada (en `parcial`, la cortina antes y después de que se abra el panel), y así una sola clave
cambia el título (`AL BATE`, `PREVENIDO`…). En `final`, `barra_opacidad` también va en dos capas:
la barra de JG, JP y MVP y la franja del fondo del panel que queda debajo (ver *Barra apagable*).
En `himno_nacional`, `meridianotv` va en las dos mitades de la cortina de MERIDIANO TELEVISION, igual.
El audit del editor lo marca como clase duplicada: es esperado, no "arreglarlo".

### Cuando llega un export nuevo del diseñador

Cada export de AE trae los nombres crudos y hay que repetir la preparación. Buscar las capas por
`nm` (los índices cambian) y comparar contra `git show HEAD:<carpeta>/data.json`:

- **Clases:** las de la versión publicada. El logo llega siempre como `png` (es `logomeridiano`).
  Ya se repitieron: en `score`, `nlanxamientos`, `INININGabajo/arriba` sin `_opacidad`,
  `outs`/`lvbp`/`meridiano televisión` sin punto y `SEGUNDOOUT_opacidad` con un `\n`; en
  `defensiva`, `.lanzador 2` (es `catcher`), `equiponombre_opacidad` (es `equipo`) y los escudos
  como `*VISITA`/`*EFENSIVA`. Las estadísticas llegan con nombres por estadística
  (`juegoslanzados`/`numerosjuegoslanzados`, `average`/`numeroaverage`…): pasan a
  `etiquetaN`/`valorN`. En las barras de bateador, `al bate` y `al bate 2` pasan las dos a
  `titulo`, y `leadinbarrainformacion` (el triángulo amarillo) pierde la clase: no es una clave.
  En `bateador_informacion` la línea libre llega como `numeroaverage` (quedó de la otra barra):
  pasa a `texto`. En `ofensiva`, `NOMBREEQUIPO` pasa a `equipo` (como en defensiva),
  `ofensiva 4`/`ofensiva 3` a `titulo`/`titulo_entrada`, `POSICIONn` a `posicionN` y `averagejN`
  a `valorN`; `numeros` (los turnos 1–9, fijos) llega sin clase y se le pone, como a los textos
  fijos de `score`. En `3enlinea`, `PREVENIDOn` y `AVERAGEn` pasan a `jugadorN`/`valorN` (como en
  ofensiva), `3 EN LíNEA`/`3 en linea` a `titulo`/`titulo_entrada` (la cortina llega sin la tilde
  y se le pone) y la imagen `PUBLICIDAD 3 EN LINEA.png` (clase `png`) a `publicidad`, con el asset
  en `images/publicidad.png` (transparente: el `img_0.png` del export es el relleno verde y no se
  copia) y `pr` meet. Sale el texto de la versión del video (`JOSÉ RONDÓN…`, clase `300 256 167`),
  tapado por su máscara `mask6`. En `parcial` (el zip es `score parcial`), las claves de `score`
  donde dicen lo mismo: `numeroinning` a `inning`, `inningarriba`/`inningabajo` a
  `INNINGarriba_opacidad`/`INNINGabajo_opacidad`, `carrerasvisita`/`carreraslocal` a
  `CARRERASVISITA`/`CARRERASLOCAL` (hits y errores, en el mismo estilo) y los escudos `TIBU` a
  `TIBUS`, `AGUIDEFENSIVA` a `AGUIVISITA` y `LEEO` a `LEO`. `parcial` y `parcial 2` pasan los dos a
  `titulo`; `a.monasterios`/`c.rodriguez`/`j.martinez` (clases `monasterios`…) a `jugador1–3`; y
  `3enlineaproxinning` (clase inválida) a `titulo_jugadores`, sin la tilde: el acento se sale de la
  barra. La publicidad, como en `3enlinea` (`publicidad()` en `prep.js`). En `prevenido`,
  `nombreprevenido`/`avergaeprevenido` a `jugador`/`valor`; las dos `prevenido` (sin clase) a
  `titulo_entrada` (la cortina, va primero) y `titulo` (la pestaña roja, la que tiene opacidad
  animada); y `PULBLICIDAD PREVENIDO.png` a `publicidad`, como en `3enlinea`. En `final` (el zip es `score
  final`), los escudos como en `parcial` (`escudosDeScore()` en `prep.js`), las carreras, hits y
  errores en mayúsculas como allá, `inningvisitaN`/`inninlocalN` a `INNINGVISITAN`/`INNINGLOCALN`,
  `score final` y `FINAL` (sin clase) a `titulo_entrada`/`titulo`, y los rótulos fijos `innnings` y
  `CHE` a `innings`/`carrerashitserrores`. El rótulo `juegoperdido` llegó `JP:H:`: la `H:` partía
  a una segunda línea debajo de la barra, queda `JP:`. En `placa_juego` (el zip es `placa de
  juego`), todo llega sin clase: `NAVEGANTES DEL MAGALLANES 2`/`TIBURONES DE LA GUAIRA` a
  `equipovisita`/`equipolocal`, `MAGALLANES.png`/`TIBURONES.png` a `escudovisita`/`escudolocal`
  (con los assets de `img_1`/`img_0` a `magallanes.png`/`tiburones.png`), `juego de hoy` a
  `titulo`, y la liga, el estadio y el `vs` a `liga`/`estadio`/`vs`. El logo llega en dos capas:
  queda una sola (ver *Capas ocultas*). En `duelo_lanzadores` (el zip es `duelo de lanzadores`),
  lo de la placa (`el duelo` a `titulo`, `vs`, el logo y `MAGALLANES.png`/`TIBURONES.png` a
  `escudovisita`/`escudolocal` con los PNG de la placa); las fotos y los nombres llegan con clases
  que sirven (`fotolanzadorvisita`/`local`, `lanzadorvisita`/`local`) y quedan; las estadísticas,
  de arriba abajo, a `etiqueta1–5` (`ganadosyperdidos`, `ponches`, `basexbolas`, `whip`,
  `efectividad`) y `valorvisita1–5`/`valorlocal1–5` (`recordvisitante`/`recordlocal`,
  `ponchesvisitante`, `basesxbolasvisita`…). En `himno_nacional` (el zip es `himno nacional`, armado
  sobre la barra del bateador), `.nombrejugador` a `texto` (el país), `.informacionbarranegra` a
  `titulo`, la bandera `Flag_of_Venezuela.svg.webp` (clase `svg webp`, inválida) a `bandera`, con
  el asset en `images/venezuela.jpg`, y las dos `meridiano television` (sin clase) a `meridianotv`.
  `Null 7` no es padre de nada y sale: su keyframe del 31 estiraba la entrada. En `posiciones` (el
  zip es `TABLA DE POSICIONES`), los nombres (`.AGUILAS`…, por fila de arriba abajo) a `equipo1–8`,
  `JUEGOSJUGADOS/GANADOS/PERDIDOS/DIFERENCIAPOSn` a `JJ/JG/JP/DIFequipon` (las claves de la tabla de
  LVBP-Venevision), y las barras (imágenes con el mismo nombre que los textos, la de Tigres con
  coma) pasan a 64 capas: en cada fila las 8, `<SIGLAS><n>_opacidad`, con la y de la barra del
  diseño y ésa arriba de la pila. `POSICIONES`, `tabla de posiciones` y los rótulos `jj … dif`, a
  `titulo_entrada`/`titulo`/`columnas`. La caja del nombre termina 8 px antes del final de la barra
  (llegaba a 2), y los números de cada fila van a la mediana de su y (JG de la fila 1 llegaba 2,4
  px más abajo). El logo de Meridiano tenía de mate el `ind` 42, que no viene (ver *Capas
  ocultas*): se veía sobre la caja roja y sobre la tabla; su mate es una copia de `FONDO Outlines
  4`, la caja blanca que sube con él.
  En `arbitros` (el zip es `ARBITROS`), los nombres llegan con clases que sirven
  (`UMPIRETERCERA`…) salvo `UMPIREPRINCIPAL`, que pasa a `UMPIREHOME` (la clave de IVC); las
  posiciones (`HOME`, `1B`, `2B`, `3B`: las de dígito no son clases válidas) a
  `rotulohome`/`rotuloprimera`/`rotulosegunda`/`rotulotercera`, y los dos `arbitros` (sin clase) a
  `titulo` (la pestaña) y `titulo_entrada` (la tarjeta de la entrada). Los dos llegan con mates
  que no se exportaron (`ind` 9 y 11): el de la pestaña es una copia de su máscara (`Shape Layer
  5`); el de la tarjeta, un rectángulo que es la tarjeta (`Shape Layer 2`) recortada por su máscara
  (`Shape Layer 4`), con los mismos keyframes y curvas (Lottie no anida mates). La pestaña y la
  tarjeta llegaban gris claro con el texto blanco encima, que no se leía: van con el mismo
  degradado oscuro (`ARB_OSCURO`, 0.2 → 0.02). Las posiciones, centradas en su columna (de la raya
  del medio al borde del panel); los nombres, hasta 8 px antes de la raya, y todos con `lh` 36. Las filas llegaban corridas a
  ojo (HOME 3 px más abajo que su nombre, 3B 3 px más arriba y la fila 2 entera 3 px más abajo):
  cada rótulo va a la altura de su nombre y la fila 2 sube 3 (`ARB_FILAS`), a 2 px del centro de su fila.
- **Mate corrido:** en `duelo_lanzadores` la tabla (`BASE Outlines 3`, el panel que baja con las
  estadísticas) llegó entre el fondo oscuro de la caja (`BASE Outlines`, con `tt`) y su mate
  (`BASE Outlines 2`). Lottie toma de mate la capa de arriba: el fondo se recortaba con la tabla,
  que no existe hasta el 44, y la caja quedaba vacía (se veía el fondo de la pantalla entre el
  título y los escudos). `prep.js` sube la tabla arriba del mate; lo que se ve queda en el mismo
  orden. Pista: un `td` sin `tt` debajo y un `tt` sin `td` arriba (el lint lo marca).
- **Escudos de la placa:** el diseñador los manda aparte, un PNG por equipo (`AGUILAS.png`…, ~880
  × 795), con el mismo encuadre pero cada uno con su borde de 1 a 5 px transparente o a medias, y
  alguna raya suelta. Los mates de las dos mitades (`Shape Layer 1` y `2`) llegaban más grandes que
  la imagen, así que ese borde hacía de marco: disparejo (de 1,5 a 6 px) y distinto con cada equipo.
  `herramientas/mediaplaca.py` deja el área opaca de cada uno, a 872 × 787 y sin alfa (y las copias
  `img_0`/`img_1`), y `mitades()` en `prep.js` achica los mates a la caja menos un marco de 4 px y
  una línea de 2 px en el centro, como en el video del diseñador. Se ve igual con todos los equipos.
- **Colores:** en `lanzador` el export trae `BASE BLANCA` y `BASE ROJA` con el mismo degradado
  naranja. La tabla va blanca y roja para todos los equipos (confirmado por el diseñador): se les
  copia el degradado de la cortina de entrada (`Shape Layer 2` el blanco, `Shape Layer 1` el rojo).
  En `duelo_lanzadores` el export trae la tabla roja (los números gris oscuro casi no se leían) y la
  columna del centro y la barra de los nombres en un rojo oscuro vertical. Cómo va lo dio una
  captura de la comp de AE que mandó Leon (2026-10-24, "así se debería ver"): la tabla es la caja
  blanca de `placa_juego` (`BLANCO_PLACA` en `prep.js`: medido, 254 arriba y 198 abajo, idéntico) y
  la columna y la barra, el mismo rojo vivo en diagonal en el rectángulo de cada una
  (`ROJO_DIAGONAL`: las cuatro esquinas, medidas en la captura; un plano con error medio de 2 a 5
  niveles). Con eso el render y la captura coinciden salvo en el tinte de los escudos (ver *Tinte*).
- **Trazados perdidos:** en `duelo_lanzadores`, `base animada 6` y `7` (copias de `base animada`, la
  caja roja de EL DUELO) llegan con el grupo sin su trazado (`np` 3, pero sólo el degradado y el
  transform; en AE seguramente lo toman de la original por expresión). La 7 es la caja del VS, que en
  la comp de AE se ve; la 6, el mate de `base animada 5`, la caja que sube con el logo (30–44). Sin
  trazado no se veían; `trazadoDeLaCaja()` en `prep.js` les copia el de `base animada`. Con eso la
  caja roja sube con el logo, se angosta hasta ser una barra al centro y termina en la caja del VS.
  `placa_juego` trae las mismas dos capas sin trazado y lleva el mismo arreglo (pedido de Leon,
  2026-10-24, sin captura de AE de la placa: se da por hecho que va como en el duelo).
- **Tinte:** los escudos de `duelo_lanzadores` llevan el efecto Tint de AE (Map Black/White a dos
  azules, Amount 0 → 61 del 55 al 74). El filtro de Lottie no lo dibuja como AE: además del color del
  tinte le suma la luminancia en gris, y los escudos salían grises (Magallanes 42 59 92 en vez del 9
  51 101 de la comp). `tinteComoAE()` en `prep.js` saca el efecto y pone encima de cada escudo un
  rectángulo del color del tinte a luminancia 0.2 (la del fondo de los escudos), con el Amount de
  opacidad, colgado del escudo y recortado por una copia de su mate. Contra la captura de AE, el
  error medio en los escudos bajó de 86 a 23 (suma de R, G y B; lo que queda es del escalado de la
  captura). Probado con 0.2, 0.35 y 0.5.
- **All Caps:** `ca: 1` en todas las capas de texto, que es lo que `index.js` mira para pasar a
  mayúsculas. Llegó apagado en `ofensiva` (nombres, valores e información) y en el `titulo` de
  `defensiva` y `lanzador`: `prep.js` lo prende y el lint lo controla. Lottie tampoco lo aplica
  al texto por defecto: `prep.js` lo pasa a mayúsculas (`3enlinea` traía `3 EN LíNEA`) y el lint
  también lo controla.
- **Glifos:** `prevenido` llegó exportado con los glifos (`chars`): Lottie dibuja con ellos en vez
  de la fuente y sólo trae las letras del diseño, así que un nombre cualquiera sale sin la mitad de
  las letras. `prep.js` los saca y el lint lo controla.
- **Mate anidado:** en `final`, el texto de la cortina tenía de mate el precomp de la cortina, que
  adentro tiene su propio mate invertido. Lottie no dibuja un mate anidado en la fuente de otro: el
  texto quedaba entero encima del panel. `prep.js` saca ese mate y le pone al texto las dos formas
  del precomp como máscaras de capa (suma y resta); la entrada queda igual que la cortina.
- **Barra apagable:** en `final`, la barra de abajo (`Layer 19 Outlines`) pasa a `barra_opacidad`.
  El fondo del panel (`Layer 6 Outlines`, un rectángulo con degradado) seguía por debajo y al
  apagarla quedaba una franja gris: `barraApagable()` en `prep.js` corta el rectángulo en el borde
  de arriba de la barra y pasa la franja a una capa propia con la misma clase, 1 px más alta para
  que no quede costura. Mismo degradado opaco en las mismas coordenadas: con la barra prendida se ve
  igual (medido contra v0.0.15 en CasparCG 2.3.2: sólo el borde exterior antialiaseado difiere, ≤ 4
  niveles salvo 2 px de 17 en la unión).
- **Capas ocultas en AE** no se exportan (quedan `ind` salteados): `TIBUSVISITA` y su máscara en
  `score`, `AGUI` y su máscara en `lanzador`. Se trasplantan de la versión publicada.
  ⚠ Si la oculta era el **matte** de otra capa, esa capa llega sin matte y se ve entera. En
  `placa_juego` faltan los `ind` 18 y 21: el logo de Meridiano quedaba cortado contra el borde de
  la pantalla durante toda la pausa, y el JUEGO DE HOY seguía de largo sobre el fondo cuando su
  caja roja salía recortada. Los dos van recortados por la caja (confirmado con el video del
  diseñador): `enLaCaja()` en `prep.js` les pone una copia de `mask`, el área fija del panel que
  ya recorta la base roja. El otro logo (`ind` 20) tenía de matte al primero, que no existe hasta
  el frame 31: no se veía nunca, y sale. Pista para reconocerlo: un `ind` salteado justo arriba
  de una capa que se ve donde no debería. En `duelo_lanzadores`, lo mismo con los `ind` 55 y 58
  (el logo y EL DUELO): `unLogo()` y `enLaCaja()`.
- **Degradado con paradas repetidas:** en `posiciones` la columna de los números llega con tres
  paradas en el 0 (gris 0.294, 0.647 y blanco) y una gris en el 0.466. Lottie toma la última del 0
  y la columna salía blanca arriba, con los números blancos casi sin leerse; AE toma la primera y
  va en línea recta a negro (captura de la comp que mandó Leon, 2026-10-28: 72 arriba, 38 en el
  medio, 3 abajo). `prep.js` pone las del 0 en `POS_GRIS` (0.294) y la del 0.466 sobre la recta:
  en CasparCG queda igual que la captura. Si el diseñador lo arregla, `prep.js` falla: sacar el
  arreglo.
- **Markers:** los del diseñador (`start`, `loop`, `hold`…) se reemplazan por los de la tabla de
  arriba. Si cambia la duración de la entrada, `play` y `salida` van al último keyframe real, no
  al `start` del diseñador. `prevenido` llegó sin markers y con la comp de 32 s: queda en 90 frames
  como los demás. En `placa_juego` la entrada termina en el 73 (el VS); el aviso de `prep.js` por
  el 75 es falso: `BASE Outlines` repite ahí el valor del 38 y no mueve nada (73, 74 y 75 dan
  los mismos píxeles). En `duelo_lanzadores` la entrada termina en el 74 (el tinte de los
  escudos), y el aviso por el 75 es el mismo falso.
- **Textos de caja propios** ([textos-de-caja.md](textos-de-caja.md)): en `lanzador`,
  `informacionbarranegra` (centrada en la barra), el ancho de `nombrelanzador` (222, no 230) y las
  cajas de estadísticas igualadas (rótulos 71.75, valores 87.5); en las dos barras de bateador,
  el ancho de `nombrejugador` (260, no 275.4); en `ofensiva`, `informacion` centrada en la barra y
  con `lh` 26.4 (el export trae 0.01), `jugadorN` a 183 y `valorN` a 40.6 (el export trae 222 en
  las dos columnas, una encima de la otra); en `3enlinea`, las cajas del export tal cual, con `lh`
  30 (traen 0.01); en `parcial`, `jugadorN` a 191 (no 202) y el `inning` sin tracking (traía el
  1600 del "C H E": un 10 se abría en dos); en `prevenido`, `valor` a 52 (no 57.5: entraba 1,6 px
  en la publicidad) y `titulo` alineado a la izquierda (llegaba centrado en x 1415, y uno más largo
  se salía de la pestaña por la izquierda); en `final`, los números (innings y C H E) centrados en
  su columna sobre el eje del `20` del diseño (llegaban a la izquierda), `ultimoinning` con `lh` 1.2
  (traía 0.01) y `titulo` alineado a la izquierda (tapaba el ►); en `placa_juego`, los nombres de
  los equipos con las cajas del export y `lh` 1.2 del cuerpo (traían 0.01); en `duelo_lanzadores`,
  los nombres y los valores con las cajas del export, y los rótulos (de punto) a cajas de 228, 10
  px de aire a cada lado en la columna del centro; en `himno_nacional`, `texto` sin el espacio con
  que llega adelante (` REPUBLICA…`, sin tilde: el defecto pasa a REPÚBLICA, Leon, 2026-12-04) y la caja corrida ese ancho (7.234: el texto del diseño queda en
  el mismo píxel), terminando a 57 px del final de la barra blanca, el aire que deja la bandera
  (613.34), y `titulo` centrado en la pestaña negra (Leon, 2026-10-26: llegaba alineado a la izquierda desde la x 610 y un título corto quedaba corrido), con la caja a 10 px de cada borde (400.36; llegaba 31 px afuera). Los anchos de nombre dejan el mismo aire a los dos lados.
- **`defensiva_lateral`** no está en `prep.js`: es el export del 2026-09-26 ya preparado
  (`git show 0fd3d66:defensiva/`), con el All Caps prendido y `play`/`salida` en el 78 (ahí termina
  la entrada; el export la pausaba en el 90). Si el diseñador la vuelve a exportar, es la receta
  de `defensiva` tal cual (mismas clases; el arreglo de la barra de LF ahí no cambia nada) con
  `play`/`salida` al último keyframe real.

### QA

- Juzgar con el runtime real y la fuente cargada (`<carpeta>/index.html` en el browser o con
  Playwright). `lottie_render` del editor usa una fuente de reemplazo: los textos parten en dos y
  se separan, no sirve para revisar textos.
- Todos los equipos (en `score`, los 56 cruces visita × local), entrada frame a frame, data al
  aire con el gráfico pausado, `next` y `stop` desde cada stage, y que el layer se suelte.
- Textos: nombres largos (que encojan dentro de su lugar) y textos en minúsculas (que salgan en
  mayúsculas).
- Imágenes: logos de otra proporción, `""` y una ruta que no existe (que quede vacía, sin el ícono
  de imagen rota).

### Herramientas

En [herramientas/](herramientas/), fuera del zip. Los scripts de render necesitan un server estático
en la raíz del repo (`python3 -m http.server 5510`) y el Playwright del Lottie Layer Editor (o
`PLAYWRIGHT=<ruta a index.mjs>`).

| Script | Para qué |
|---|---|
| `prep.js` | La receta de arriba, ejecutable: prepara los exports del diseñador. Instrucciones en su encabezado |
| `mediaplaca.py` | Los escudos de `placa_juego` (ver *Escudos de la placa*): `python3 herramientas/mediaplaca.py <carpeta con los PNG> placa_juego/images`, y los ocho `<equipo>.png` se copian a `duelo_lanzadores/images` (las copias `img_*` no). Necesita ImageMagick |
| `shot.mjs` | Frames de un gráfico con data: `node herramientas/shot.mjs <url> <salida> '<json>' <frames> [x,y,w,h]`; `JSON=<archivo>` sirve otro data.json para comparar versiones |
| `matrix.mjs` | Muchas variantes de data en una carga (todos los equipos…), con reporte de textos y consola |
| `onair.mjs` | Un flujo al aire (update, play, next, stop) con capturas en cada paso |
| `lifecycle.mjs` | Tiempos de play → pausa → stop → salida, y que el layer se suelte |
| `sheet.py` | Hojas de contacto con etiqueta (así se arman las de `capturas/`) |
| `lint.py` | Chequeo estructural de todos los gráficos |
| `dump.py`, `kf.py`, `deepdiff.py` | Analizar un export: capas, keyframes y diferencias contra lo publicado |

Para comparar con un video del diseñador: `ffmpeg -i video.mp4 -vf fps=29.97 frames/%05d.png` y
renderizar los mismos momentos con `shot.mjs`.

## Modelo del proyecto

El root contiene los **archivos compartidos** que todos los gráficos consumen vía `../`:

- [index.js](index.js) — lógica principal de todos los gráficos (NO se modifica salvo bug fix general).
  Es el de `HTML-templates` tal cual, idéntico al de `LVBP-Venevision` (copiado el 2026-10-13).
  Un arreglo general va a la plantilla y de ahí se copia: antes de tocarlo, comparar con el
  `origin/main` de la plantilla, que puede tenerlo ya
- [lottie.js](lottie.js) — librería Lottie
- [webcg-framework.umd.js](webcg-framework.umd.js) — runtime de CasparCG webcg
- [webcg-devtools.umd.js](webcg-devtools.umd.js) — devtools para testear localmente con UI gráfica
- [index.html](index.html) — plantilla de referencia, se copia en cada gráfico
- [.gitattributes](.gitattributes) — qué NO entra al zip del release. Viaja a cada repo derivado, ver "Deploy"

Cada gráfico vive en una **subcarpeta hermana** con su `MiAnim.json` y un `index.html` propio que apunta a `../index.js`, `../lottie.js`, `../webcg-framework.umd.js`. Si un gráfico necesita lógica muy particular, se copia el `index.js` localmente y se edita ahí.

## Convenciones del Lottie

El nombre de la capa en AE → clase CSS del SVG renderizado. Es el contrato entre el Lottie y el `index.js`.

**Capas de texto reemplazables:** la key del data de CasparCG debe matchear el nombre de la capa.
El valor puede ser texto o número: un `0` (carreras, outs) sale `0`, no vacío. Lo que no es texto
ni número (`null`, un booleano) deja la capa vacía.

**Texto que puede no entrar** (una fecha, un número, un nombre): pasarlo a **texto de caja**
—`sz` + `ps` en `t.d.k[i].s`— para que encoja en vez de salirse. `index.js` ya llama a
`canResizeFont(true)`. Se hace a mano en el JSON y, siguiendo la receta, queda idéntico al
píxel con el texto del diseño: [textos-de-caja.md](textos-de-caja.md).

**Mayúsculas:** Lottie no aplica el All Caps de After Effects (`ca: 1` en `t.d.k[i].s`): un texto
que llega en minúsculas saldría en minúsculas aunque en AE la capa se vea en mayúsculas.
`index.js` pasa a mayúsculas el texto del UPDATE en las capas que lo tienen; en las que no, lo deja
como llega.

**Fuentes:** las `origin: 0` (archivo aparte, como la League Gothic de este repo) y las
`origin: 3` (URL o base64 en el JSON) las registra `index.js` y las **espera antes** de
`lottie.loadAnimation` (`cargarFuentes()`), porque Lottie mide cada letra una sola vez y una
fuente que llega tarde deja medidas de la de reserva para siempre. Tope `FONT_WAIT_MS` (2,5 s):
una fuente más lenta que eso, o rota, sale con la de reserva y deja un `[fuentes]` en la
consola. Las `origin: 1/2` (CSS de Google o Typekit) las registra y espera Lottie (hasta 5 s).

Cada `@font-face` declara el peso y el estilo que Lottie pide en el `<text>`, con su misma
tabla (`propiedadesDeFuente()`), así conviven varios pesos de una familia. Dos cosas que eso le
pide al Lottie:

- ⚠ La tabla de Lottie sólo distingue Bold, Black, Medium, Regular/Normal, Light/Thin e
  Italic, como **palabras sueltas** del `fStyle`. Dos estilos de la **misma familia** que no
  distingue (SemiBold, ExtraBold, Book, Heavy, `BoldItalic` junto) se pintan los dos con el
  último. Arreglo: darle a cada cara su propio `fFamily` en el JSON (p. ej. su `fName`).
- ⚠ El `fStyle` tiene que decir la verdad sobre el archivo: se pinta el archivo tal cual, sin
  la negrita ni la oblicua sintéticas con que Chrome compensaba antes.

**Capas reservadas (clase obligatoria):**
- `time` → reloj automático
- `date` → fecha automática

**Keys reservadas en data (matching por substring, case-insensitive):**
- cualquier key que contenga `color` → cambia el `fill` CSS de `.{key}`
- cualquier key que contenga `opacidad` → cambia el `opacity` CSS de `.{key}`

Esas keys son **sólo CSS**: el contenido de la capa no se toca. Una capa de imagen o de texto con
clase `*_opacidad` se prende y se apaga, pero no cambia su imagen ni su texto. Una capa de forma
(los escudos, las bases, `barra_opacidad`) tampoco pasa por el reemplazo de texto: antes cada
clave `_opacidad` dejaba un `TypeError: canResizeFont` en el log con cada UPDATE.

⚠ **El nombre de la capa tiene que ser un identificador CSS válido.** Se interpola en un
selector de clase, así que no puede tener espacios ni arrancar con dígito. `Logo induveca 4`
no funciona: Lottie escribe `cl` al atributo `class` y eso son en realidad tres clases
sueltas (`Logo`, `induveca`, `4`), con lo cual ningún selector la alcanza. Peor: sin la
guarda de `classSelector()` el selector inválido tira `DOMException` y —como color y opacidad
corren sincrónicos dentro del handler de `data`— se lleva puesto el **UPDATE entero**, no sólo
esa capa. `classSelector()` degrada eso a "no encontrado", pero el arreglo de fondo es
renombrar. El audit del Lottie Layer Editor lo reporta como `invalid-class`.

## Markers

Los markers se generan a mano o con una tool externa, no desde AE.

`index.js` pre-procesa el JSON antes de pasárselo a Lottie: si un marker tiene un campo `payload` que es **objeto**, lo serializa a `cm` por debajo (`m.cm = JSON.stringify(m.payload)`). Esto permite **dos formas equivalentes** de declarar markers:

- **Forma limpia (recomendada):** `payload` como objeto, `cm` opcional (puede llevar el nombre o ser ignorado).
- **Forma compacta:** todo va serializado dentro de `cm` (la usaba la versión anterior).

Lottie en runtime siempre reconstruye `marker.payload` parseando el `cm` final — primero intenta `JSON.parse(cm)`, después `key:value\r\nkey:value`, y como fallback `{name: cm}`. Lo que recibe `index.js` desde `anim.markers` es siempre `payload` ya armado.

### Markers básicos (regulares)

`cm` es solo el nombre. Lottie produce `payload = {name: cm}`.

```json
{ "tm": 0, "dr": 300, "cm": "play" }
```

Markers reservados por nombre (invocados desde CasparCG o usados internamente):
- `play` — entrada (CALL `play`)
- `stop` — salida (CALL `stop`)
- `bola1`..`bola6` — usados por handlers custom `entrada1`..`entrada6` (gráfico de bingo/lotería)

Cualquier otro marker regular puede invocarse vía `playAnimation <name>` o referenciarse desde un stage como su `update`.

### Stage markers

Definen segmentos del flujo donde el operador puede pausar/loopear y avanzar.

**Forma limpia (recomendada):**

```json
{ "tm": 0, "dr": 300, "cm": "play", "payload": { "name": "play", "type": "pause", "order": 1, "update": "update" } }
```

**Forma compacta (equivalente, retrocompatible):**

```json
{ "tm": 0, "dr": 300, "cm": "{\"name\":\"play\",\"type\":\"pause\",\"order\":1,\"update\":\"update\"}" }
```

Las dos formas producen el mismo `marker.payload` en runtime.

| Campo del payload | Valores | Notas |
|---|---|---|
| `name` | string libre | Identificador. Usado para `goto <name>` desde CasparCG y para `goToAndPlay` interno |
| `type` | `"loop"` o `"pause"` | Comportamiento al final del segmento |
| `order` | `1`, `2`, `3`, ... | Orden secuencial para el evento `next`. Único entre stages |
| `update` | `"<markerName>"` (opcional) | Marker que se reproduce cuando llega data en este stage. Si no está, fallback al marker global `update` (si existe). Si tampoco, silent replacement |
| `updateDelay` | número (opcional) | Frames a esperar dentro del update segment antes de aplicar text replacement. Default `0` |
| `stop` | `"<markerName>"` (opcional) | Marker que se reproduce cuando llega `stop` mientras este stage está activo. Self-contained (`playSegments` sobre `tm → tm+dr`). Si no está o el marker no existe, fallback al marker global `stop` |

**Comportamiento de stages:**

Ambos tipos usan el segmento `tm → tm + dr` simétricamente. Lo que cambia es qué pasa al final:
- `loop`: salta de vuelta a `tm` (loopea)
- `pause`: ejecuta `anim.pause()` y queda detenido. Para pausar exacto en `tm`, `dr: 0`

Pauses y loops se pueden mezclar libremente en el mismo gráfico.

**Comportamiento del `update`:**

El update marker solo se dispara si **la animación está pausada** cuando llega la data. Si está reproduciéndose (loop, transición entre stages, o un update ya en curso), se hace silent replacement — el próximo frame ya muestra el cambio.

Cuando llega data y `anim.isPaused === true`, `index.js` resuelve el update marker en este orden:
1. **Dentro de un stage:** stage.update si existe, else marker global `update` como fallback. Reproducción con `goToAndPlay` — la pause action del stage corta al final del segmento del stage
2. **Sin stage activo (gráfico sin stages, o pausado entre stages):** marker global `update`. Reproducción con `playSegments([tm, tm+dr])` — aislado al segmento del marker, no continúa al resto del timeline
3. **Si no hay update aplicable:** silent replacement + `renderFrame()` para repintar el frame congelado

Cuando hay update marker resuelto, text/color/image replacement se aplica a `framesMilliseconds * updateDelay` (el delay viene del stage; en modo sin stage, default 0).

Implicación práctica: un loop nunca se interrumpe por data, aunque tenga `update` definido en el payload (el campo se ignora silenciosamente porque el loop está siempre playing). Si querés interrumpir un loop visualmente al cambiar data, usá un stage `pause` en su lugar.

Un mismo update marker puede ser referenciado por múltiples stages, o servir como fallback global.

**Comportamiento del `stop` custom:**

Cuando llega el evento `stop` desde CasparCG:
1. Si el stage actual tiene `stop: "<name>"` y existe ese marker → reproduce solo el segmento `tm → tm+dr` con `playSegments` (queda en el último frame, sin pasar al resto del timeline)
2. Si no → reproduce el marker global `stop` con `goToAndPlay`. Con `dr > 0` es también sólo `tm → tm+dr`: Lottie 5.13 convierte `goToAndPlay` sobre un marker con duración en `playSegments`. Con `dr: 0` no anima: suelta el layer al instante

Útil para gráficos donde la salida visual depende del estado actual (ej. cada stage tiene su propia animación de cierre).

## Eventos de CasparCG

| Evento | Comportamiento |
|---|---|
| `play` | Arranca, reproduce el segmento `play`, activa state machine de stages |
| `stop` | Reproduce el segmento `stop`, resetea state |
| `next` | Salta al siguiente stage por `order` usando `goToAndPlay(<nombre>)`. Si no hay siguiente, warn y no-op. Funciona igual en pause y loop |
| `goto <name>` | Salta al stage con ese nombre |
| `playAnimation <name>` | Salta a cualquier marker (no necesariamente stage) |
| `data {...}` | Reemplaza textos/colores/opacidad/imágenes; dispara update marker si el stage actual lo define |
| `entrada1..6` | Custom: salta a markers `bola1..bola6` |
| `startclock` / `stopclock` | Control manual del reloj automático |

### ⚠ El contrato de salida — `window.remove()`

**`stop` no termina cuando termina la animación: termina cuando el gráfico suelta el
layer.** Lo hace `index.js` solo, en `releaseLayer()`; ningún gráfico escribe la llamada.

Por qué hace falta, medido contra **CasparCG 2.6.0** el 2026-08-13:

- `CG STOP` es literalmente `producer->call("stop()")` — una llamada JS a una página que el
  servidor no introspecciona. **CasparCG no se entera de que el template paró.**
- Después de un `CG STOP` el layer sigue reportando `producer=html` con el mismo
  `file/path`, indefinidamente. `INFO <ch>-<layer>` devuelve un XML **idéntico byte a
  byte** antes y después, y `CG INFO` ni siquiera existe (`400 ERROR`).
- `window.remove()` —que CasparCG inyecta en toda página— cierra el navegador y vacía el
  estado del productor: el servidor **deja de publicar `foreground/file/path` a los 43 ms**.
  Esa ausencia es la única señal con la que un controlador puede saber que el layer quedó
  libre.

Consecuencia práctica: un gráfico que no suelta el layer se queda cargado aunque no se vea,
y en un controlador con **layer compartido** —varios gráficos por el mismo layer, que es el
caso de ZFX La Suerte— eso deja al operador sin saber qué hay al aire.

Cómo se cumple:

| Pieza | Qué hace |
|---|---|
| `webcg.on('stop')` | Levanta `exiting` y arma el respaldo de `EXIT_FALLBACK_MS` (5 s) |
| `completeHandler()` | Primera rama: si `exiting`, suelta el layer. Va primero a propósito |
| `releaseLayer()` | Llama a `window.remove()` si existe; fuera de CasparCG deja un `console.info` |
| `cancelExit()` | Sólo `play` cancela la salida: volver al aire antes de que termine la animación **no** suelta el layer. `next` / `goto` / `playAnimation` / el global de un stage se **ignoran** durante una salida |

⚠ **Los 5 s de `EXIT_FALLBACK_MS` son contrato con los controladores, no un detalle de
`index.js`.** Un controlador puede asumir que un gráfico que cumple el contrato suelta el
layer, como mucho, 5 s después de que su salida **empieza**, y de ahí saca su margen tras
una salida (cue-qs-beisbol: `SALIDA_MAXIMA_TEMPLATE_MS`). Dos consecuencias:

- **La salida dura ≤ 4,5 s**: el `dr / fr` del marker `stop` y de cada `stop` custom de
  stage. Una más larga **la corta el respaldo**: suelta el layer a mitad de la animación y al
  aire se ve el corte. Con 5 s justos compiten `complete` y el respaldo.
  ⚠ En este repo la más larga es `salida_jugadores` de `score` (136 frames, 4,54 s): medida
  el 2026-10-13, suelta el layer a los 4,56 s por `complete`, con 0,44 s de margen. Si el
  diseñador la alarga, la corta el respaldo.
- **Sin marker `stop` o con `dr: 0` no hay animación de salida.** Sin marker, el layer se
  suelta al terminar el segmento en curso (al instante si estaba en pausa). Con `dr: 0`, al
  instante siempre: corta lo que se esté viendo, también una entrada a medias.
- **Cambiar `EXIT_FALLBACK_MS` es cambiar el contrato con todos los controladores**, no
  ajustar un gráfico. Un gráfico que necesita una salida más larga no cabe en esta plantilla.

Los 5 s cuentan desde que la salida **corre**, no desde el `CG STOP`. Un `stop` que llega
con el gráfico todavía cargando espera la carga (JSON y fuentes) y entonces tiene sus 5 s:
hasta ~10 s desde el `CG STOP`. Si la carga pasa de 5 s, el respaldo que se armó al llegar
el `stop` suelta el layer sin animar.

El respaldo además es la red de un gráfico roto: si el JSON no carga no hay animación que
termine, y sin él el layer se quedaría ocupado para siempre.

⚠ **`remove` es nombre global reservado.** Un gráfico que declare su propia
`function remove()` pisa la que inyecta CasparCG: deja de soltarse el layer **y** se rompe
`CG REMOVE`.

**Prueba de salida** — todo gráfico nuevo la pasa antes de publicarse: ponerlo al aire,
mandarle `stop`, y comprobar que el controlador ve el layer libre solo, sin forzar nada. Si
hay que forzarlo, el gráfico no está terminado.

### Invocación directa de stages (shortcut)

Cada stage marker queda expuesto como función global en `window`, así que desde CasparCG se puede invocar directo en vez de pasar por `goto`.

Sintaxis CasparCG: `CG <channel>-<videoLayer> INVOKE <cg_layer> "<method>"` — en este setup `cg_layer` siempre es `1`.

```
CG 1-10 INVOKE 1 "intro()"       # equivalente a INVOKE 1 "goto('intro')"
```

Reglas:
- Solo aplica a stages (markers con `type` y `order`). Markers regulares siguen vía `playAnimation`.
- No se exponen los nombres reservados: `play`, `stop`, `next`, `update`, `goto`, `playAnimation`, `startclock`, `stopclock`.
- Nombres que no son identificadores JS válidos (espacios, guiones, empieza con dígito) se saltean con warning — usar `goto('<name>')` en ese caso.
- Si el nombre colisiona con un global existente (ej. un stage llamado `anim`), se saltea con warning.
- Los `()` son obligatorios — `INVOKE 1 "intro"` solo lee la referencia, no la ejecuta.
- ⚠ El global no existe hasta que cargan el JSON **y sus fuentes** (hasta `FONT_WAIT_MS` más). Un `INVOKE 1 "intro()"` justo después del `CG ADD` se pierde con un `ReferenceError`; `goto('intro')` existe desde el principio y espera a la carga. Un controlador que manda el stage pegado al ADD usa `goto`.

## Reemplazo de imágenes

Si una capa con clase (`cl`) tiene `refId` que incluye `image`, `index.js` reemplaza el `href` del `<image>` SVG con el valor del data.

Si la ruta no carga (mal escrita, o el archivo no está), la imagen queda vacía: sin eso, el navegador
muestra al aire su ícono de imagen rota. `""` también la deja vacía.

Lottie dibuja la imagen en el tamaño del asset (`w` × `h`) y por defecto recorta (`xMidYMid slice`)
una de otra proporción. Para un logo que tiene que entrar entero, `"pr": "xMidYMid meet"` en el
asset: así está `publicidad` en `3enlinea`.

## Audio

Para SFX one-shot por entrada (uno o varios clips):
1. Agregar un `<audio id="sfx_<i>" src="../audio/aud_<i>.mp3" preload="auto">` por clip en `<head>` (índice 0-based)
2. Definir `let audio_clips = [{ src: '../audio/aud_0.mp3', inframe: 5 }, ...]` antes de cargar `../index.js`

Cada clip se dispara una vez al cruzar su `inframe`; todos los flags se resetean en cada `play`. El `src` en `audio_clips` es informativo (el `<audio id="sfx_<i>">` es el que efectivamente se reproduce).

## Reloj/fecha

- `window.ENABLE_CLOCK = true` antes de cargar `../index.js` para arrancar al cargar
- `window.CLOCK_SECONDS = true` para incluir segundos (intervalo 1s vs 60s alineado al minuto)
- Control manual: CALL `startclock` / `stopclock` (stop deja los textos vacíos)
- Formato: `time` → `02:45 PM` en-US, `date` → `dd/mm/yyyy` es-DO

## Testeo local

Cada `<gráfico>/index.html` carga `../webcg-devtools.umd.js` —una UI de control en el browser— cuando se abre en el puerto 5500, el de Live Server de VSCode, o en cualquier puerto con `?debug=true` en la URL (ej. `python3 -m http.server 5510` y `http://localhost:5510/lanzador/index.html?debug=true`). El panel acepta el payload en modo JSON. Sin panel, desde la consola: `play()`, `update('{"clave":"valor"}')`, `next()`, `stop()`.

## Cómo llegan los cambios a `main`

Por pull request (Leon, 2026-10-16). Cada sesión trabaja en una rama `claude/<tema>`, la pushea y
abre un PR hacia `main`; lo mergea Leon en GitHub, o la sesión cuando Leon se lo pide (con
*rebase*, para que `main` siga lineal: desde la nube, mergear un PR sí se puede). GitHub borra la
rama al mergear (*Automatically delete head branches*, en Settings → General). No pushear directo
a `main`. Para publicar, después del merge: volver a `main`, `git pull` y `release.sh` (ver
*Releases*).

## Releases

Tags semver gestionados con [release.sh](release.sh):
- `./release.sh` → patch estable
- `./release.sh minor` / `major`
- `./release.sh patch pre` → pre-release `vX.Y.Z-pre.N`

Tasks de VSCode en [.vscode/tasks.json](.vscode/tasks.json) cubren Mac y Windows (Git Bash).

**No correr `release.sh` sin pedir confirmación** — crea un release público en GitHub.

`release.sh` trae los tags de GitHub (`git fetch --tags`, para no repetir una versión), calcula la
siguiente y pushea `main` a la rama `release/<versión>`; exige estar en `main`, sin cambios sin
commitear y con `main` igual a `origin/main`. GitHub Actions
([.github/workflows/release.yml](.github/workflows/release.yml)) crea en ese commit el tag y el
release (título el tag, notas generadas, pre-release si es `-pre.N`) y borra la rama, en unos
segundos. Después `release.sh` espera a que el release aparezca (si hay `gh`). El workflow
también corre con un tag `v*` pusheado a mano, y si el release ya existe no lo toca. Es el
`release.sh` y el workflow de `HTML-templates` tal cual (2026-10-16).

Va por una rama para poder publicar desde una sesión de Claude Code en la nube: su proxy de GitHub
deja pushear ramas, pero rechaza pushear tags (`HTTP 403` en el `git push`) y crear releases
(`Creating, editing, or deleting releases is not permitted for this session type`), y no deja leer
la API de Actions ni GraphQL (`gh release view`): el release se comprueba por REST (`gh api
repos/{owner}/{repo}/releases/tags/<versión>`), que sí pasa. Probado en LVBP-Venevision (v0.0.5,
2026-10-16). Si el workflow falla, la rama `release/<versión>` queda en GitHub y el próximo
`release.sh` no puede pushearla: ver la pestaña Actions y borrar la rama. El workflow (`/.github`)
no entra al zip.

Desde una sesión en la nube tampoco se pueden borrar ramas en GitHub (ni por `git push --delete` ni
por la API): las ramas de trabajo las borra GitHub al mergear su PR (ver *Cómo llegan los cambios a
`main`*), y las `release/<versión>`, el workflow. Una que llegó a `main` sin PR hay que borrarla a
mano, en GitHub, *Branches*.

## Deploy: qué entra al zip del release

El artefacto que se copia al server de playout es el **"Source code (zip)"** que GitHub genera del tag — `release.sh` no empaqueta nada: el tag y el release los crea el workflow (ver *Releases*). Lo único que controla el contenido de ese zip es [.gitattributes](.gitattributes) con `export-ignore`. El porqué de cada línea, las cinco trampas del mecanismo y los ejemplos están en el README, sección "Qué entra al zip de un Release". Acá van las reglas de uso.

### Este repo es la plantilla: el `.gitattributes` viaja a cada paquete derivado

- El bloque genérico (`*.md` menos README, `/.vscode`, `/.claude`, `/.github`, `/release.sh`, `/webcg-devtools.umd.js`, `/samples`) es interno en **cualquier** repo de gráficos. No se toca ni acá ni en el derivado.
- Lo interno de UN proyecto va **sólo** en la sección marcada del final, y en el repo derivado — nunca subirlo al bloque genérico de la plantilla. Si dudás de si algo es genérico o específico, es específico.
- Al arrancar un paquete nuevo desde esta plantilla, la única línea a revisar es `/samples`: si ese repo usa `samples/` para gráficos reales y no para ejemplos, hay que borrarla. Es la única del bloque genérico que puede morder.
- Y en GitHub, en el repo nuevo (desde una sesión en la nube no se puede, lo hace Leon): Actions habilitadas (Settings → Actions → General), para que el workflow de release corra, y *Automatically delete head branches* prendido (Settings → General → Pull Requests), para que las ramas de los PR se borren al mergear.

### Antes de agregar una exclusión

1. `git ls-files` — sólo lo trackeado puede entrar al zip. Lo que ya está en `.gitignore` no necesita línea (sería decoración).
2. Comprobar que ningún `.html`/`.js` la referencia, sin confiar en un grep literal: hay rutas armadas por concatenación en runtime (así carga `webcg-framework.umd.js` a los devtools) y puede haber diferencias de mayúsculas entre lo que pide el HTML y el nombre real del archivo.
3. Anclar con `/` inicial, y en directorios **sin** barra final. Un patrón suelto matchea en cualquier nivel y se lleva homónimos de otras carpetas.
4. Rutas con tilde o ñ: guardar el patrón en **NFC** (git usa NFC, macOS escribe NFD) o no matchea nunca.

**Nunca excluir un gráfico ni un asset de gráfico** aunque hoy no se use — otra versión del controlador puede invocarlo. Si parece que sobra, preguntar antes de sacarlo.

### Verificar antes de decir que está listo

```bash
git check-attr export-ignore -- README.md <la ruta nueva>
git archive --worktree-attributes --format=zip -o /tmp/t.zip HEAD && unzip -l /tmp/t.zip
```

- `--worktree-attributes` es obligatorio si todavía no commiteaste: `git archive HEAD` lee el `.gitattributes` **del commit**, y sin eso parece que la lista entera no sirve.
- `git check-attr` reporta `unspecified` para archivos dentro de un directorio con `export-ignore`, aunque `git archive` sí saltee el subárbol entero. **Verificar contra el archive real, no contra `check-attr`.**
- Asserts concretos, no "se ve bien": cero entradas que matcheen los patrones excluidos, `README.md` presente y el resto de los `.md` ausente, todos los HTML de entrada dentro con todo lo que cargan, y md5 idéntico worktree↔zip en los archivos CRLF (`index.html`, `webcg-framework.umd.js`) — ese último atrapa una regla `text` metida sin querer.

### Dos límites conocidos, no son bugs

- `export-ignore` sólo aplica al commit que se taggea: los releases ya publicados siguen generando el zip completo, el primero recortado es el próximo tag.
- No es seguridad: lo excluido sigue en la historia del repo y en cualquier clon.

## Cosas que NO hay que hacer

- No modificar `index.js` del root para resolver una necesidad de UN gráfico — copiarlo a la subcarpeta del gráfico y editar ahí.
- No cambiar nombres de markers/clases reservados (`play`, `stop`, `time`, `date`, `bola1..6`) — rompen el contrato con CasparCG y el index.js.
- **No declarar una `function remove()` global** — pisa la `window.remove()` que inyecta CasparCG y con ella el contrato de salida (ver *Eventos de CasparCG*).
- No llamar a `window.remove()` desde un gráfico: lo hace `index.js` al terminar la animación de salida. Llamarla antes corta la salida en seco.
- No cambiar `EXIT_FALLBACK_MS` ni hacer una salida de más de 4,5 s: los 5 s son el contrato con los controladores (ver *Eventos de CasparCG*).
- No reusar nombres de stages — cada `payload.name` debe ser único.
- No repetir `order` entre stages.
- No tocar `lottie.js` ni `webcg-framework.umd.js` (son vendors).
- **No usar `fetch()` para leer archivos del template** (el JSON del Lottie, etc.). CasparCG abre los templates como `file://`, y en **CasparCG 2.3.x** su Chromium rechaza `fetch` sobre ese esquema (`URL scheme "file" is not supported`, visto con LVBP-Stats). En 2.6.0 `fetch` sí funciona (el server unificado de CueCore lo carga sin errores), así que el problema solo aparece en clientes con el server viejo. `index.js` usa `loadJSON()` con `XMLHttpRequest`, que funciona en las dos versiones. Con Live Server (`http://`) los dos funcionan, así que al testear en el browser no se ve.
- No agregar al bloque genérico del `.gitattributes` una exclusión que sea específica de un proyecto — va en la sección marcada del final, y en el repo derivado.
- No meter reglas `text`, `eol` ni `* text=auto` en `.gitattributes` — `index.html` y `webcg-framework.umd.js` están en CRLF y una normalización los reescribe enteros. Ese archivo lleva sólo `export-ignore`.

## Pendiente / a futuro

- **External loops** (`loopExternal` legacy con `loop.json` separado) se eliminó en la reescritura. Si vuelve a hacer falta, se reimplementará con un diseño propio integrado al modelo de stages.
- **`loopDelay`** (frames muertos entre iteraciones de loop) tampoco se migró. Se puede emular agregando frames "muertos" al final del segmento del loop en el Lottie.

---

## Spec completa de markers (referencia para tools)

Esta sección es la fuente de verdad para cualquier tool que genere markers. Documenta exactamente qué soporta el `index.js` actual y qué NO.

### Forma base de cualquier marker

```json
{ "tm": <frame inicio>, "dr": <duración en frames>, "cm": "<string>", "payload": { ... } (opcional) }
```

| Campo | Tipo | Notas |
|---|---|---|
| `tm` | number | Frame absoluto donde arranca el segmento. Obligatorio |
| `dr` | number | Duración del segmento en frames. Obligatorio. Para "punto" usar `0` |
| `cm` | string | Comment field. Si el marker no trae `payload` objeto, este campo se parsea para producir el payload. Obligatorio |
| `payload` | object | Opcional. Si está y es objeto, `index.js` lo serializa a `cm` antes de pasárselo a Lottie. Forma recomendada para stages |

### Cómo `index.js` arma el `payload` final

1. Pre-procesa el JSON antes de cargar: si `marker.payload` es objeto, sobrescribe `marker.cm = JSON.stringify(marker.payload)`.
2. Le pasa el JSON a Lottie como `animationData`.
3. Lottie parsea `cm` para producir el `marker.payload` definitivo:
   - **`JSON.parse(cm)`** — si es JSON válido, `payload = parsed`.
   - **`key:value\r\nkey:value`** — si tiene al menos un `clave: valor` separado por `\r\n`, parsea key/value (valores quedan como strings).
   - **Fallback**: `payload = { name: cm }` — para markers simples cuyo nombre es literalmente el contenido de `cm`.

Resultado neto: emitir `payload: {...}` (forma limpia) y emitir `cm: "{...JSON...}"` (forma compacta) son **equivalentes**.

### Categoría 1: Markers regulares (no-stage)

`payload` es solo `{ name: "..." }`. Se usan para:
- Trigger desde CasparCG por nombre conocido (`play`, `stop`, etc.)
- Target de `playAnimation <name>` desde CasparCG
- Ser referenciados como `update` desde un stage marker

**Forma simple (recomendada para regulars):**
```json
{ "tm": 0, "dr": 100, "cm": "play" }
```

Lottie produce `payload = { name: "play" }`.

**Forma JSON (también válida pero innecesaria para regulars):**
```json
{ "tm": 0, "dr": 100, "cm": "{\"name\":\"play\"}" }
```

#### Nombres reservados (no reusar para otra cosa)

| Nombre | Uso |
|---|---|
| `play` | Disparado por evento `play` desde CasparCG. Puede ser stage. |
| `stop` | Disparado por evento `stop` desde CasparCG. **No** debería ser stage. |
| `bola1`, `bola2`, ..., `bola6` | Disparados por `entrada1`..`entrada6` (custom bingo). |

### Categoría 2: Stage markers

Definen el state machine multi-etapa. Llevan `name`, `type` y `order`.

**Forma limpia (recomendada para tools nuevas):**
```json
{ "tm": 0, "dr": 100, "cm": "play", "payload": { "name": "play", "type": "pause", "order": 1, "update": "update1" } }
```

**Forma compacta (equivalente, retrocompatible):**
```json
{ "tm": 0, "dr": 100, "cm": "{\"name\":\"play\",\"type\":\"pause\",\"order\":1,\"update\":\"update1\"}" }
```

`index.js` acepta cualquiera de las dos. Si `payload` es objeto, lo serializa a `cm` antes de pasárselo a Lottie.

#### Schema del payload

| Campo | Tipo | Requerido | Validación |
|---|---|---|---|
| `name` | string | Sí | Único entre TODOS los markers (no solo stages). Usado para `goto <name>` y para `goToAndPlay` interno |
| `type` | string | Sí | Exactamente `"loop"` o `"pause"` |
| `order` | number | Sí | Entero positivo. **Único entre stages**, secuencial recomendado (1, 2, 3, ...) |
| `update` | string | No | Nombre de otro marker (regular). Si está, se reproduce ese marker cuando llega data. Si no está, fallback al marker global `update` (si existe) |
| `updateDelay` | number | No | Frames a esperar dentro del update segment antes del text replacement. Default `0` |
| `stop` | string | No | Nombre de otro marker (regular). Si está, se reproduce ese cuando llega `stop` mientras este stage está activo (con `playSegments`, self-contained). Si no está, fallback al marker global `stop` |

#### Comportamiento al final del segmento (`tm + dr`)

- `loop`: salta a `tm` (loopea hasta `next`/`goto`).
- `pause`: ejecuta `anim.pause()` (queda detenido hasta `next`/`goto`).

Para pausar **exacto en `tm`** (sin reproducir un segmento previo), usar `dr: 0`.

#### Stage marker que también es `play`

El marker `play` puede ser un stage. Se invoca normalmente con el evento `play` desde CasparCG, y al terminar el segmento ejecuta el comportamiento de stage. Es el patrón recomendado cuando el primer stage del flujo coincide con la entrada.

```json
{ "tm": 0, "dr": 100, "cm": "play", "payload": { "name": "play", "type": "pause", "order": 1, "update": "update1" } }
```

### Categoría 3: Update markers

Son markers regulares (sin `type`/`order`) que se referencian desde un stage:

```json
{ "tm": 200, "dr": 30, "cm": "update1" }
```

- El `name` debe matchear el campo `update` de algún stage.
- Un mismo update marker puede ser referenciado por varios stages.
- Cuando termina la reproducción, la animación queda en el último frame del segmento (no vuelve al stage marker).

### Reglas de validación que el tool debería enforcear

✅ **Hacer:**
- Generar `tm`, `dr`, `cm` para todo marker
- Para regulars: `cm = "<name>"` (string simple, sin payload)
- Para stages: emitir `payload: { name, type, order, update?, updateDelay? }` como objeto (forma limpia). `cm` puede ser el nombre o irrelevante. Alternativamente `cm = JSON.stringify(payload)` sin campo `payload` (forma compacta) — `index.js` acepta ambas
- `payload.name` único en todo el set de markers
- `payload.order` único entre stages, idealmente secuencial sin huecos
- `dr >= 0` siempre
- Si un stage define `update`, el marker referenciado debe existir
- Asegurarse de incluir al menos el marker `play` y `stop` (no son obligatorios para que el index.js no crashee, pero CasparCG espera poder mandar play/stop)

❌ **NO hacer:**
- No reusar nombres entre markers
- No repetir `order` entre stages
- No usar `type` distinto de `"loop"` o `"pause"`
- No declarar `type` en update markers (los convertiría en stages, lo cual no querés)
- No declarar `update` apuntando a otro stage marker (debería apuntar a uno regular)
- No usar nombres reservados (`stop`, `bola1..6`) como name de stages
- No emitir un `payload` con `cm` también stringificado del mismo payload — usar uno o el otro

### Lo que NO está soportado (pre-eliminado o futuro)

| Feature | Estado | Workaround actual |
|---|---|---|
| `loopExternal: true` (loop en archivo separado) | Eliminado | No hay; pendiente de re-diseño |
| `loopDelay` (frames muertos entre iteraciones de loop) | Eliminado | Agregar frames "muertos" al final del segmento del loop |
| `prev` (navegación hacia atrás) | No implementado | Usar `goto <stageName>` para saltar atrás |
| Multiple updates por stage | No implementado | Un solo `update` por stage |

### Ejemplos completos

**Gráfico simple (entrada con pausa + salida) — forma limpia:**
```json
"markers": [
    { "tm": 0, "dr": 100, "cm": "play", "payload": { "name": "play", "type": "pause", "order": 1, "update": "update1" } },
    { "tm": 200, "dr": 30, "cm": "update1" },
    { "tm": 500, "dr": 100, "cm": "stop" }
]
```

**Gráfico multi-etapa (entrada → loop → pausa → salida) — forma limpia:**
```json
"markers": [
    { "tm": 0, "dr": 50, "cm": "play" },
    { "tm": 50, "dr": 60, "cm": "intro", "payload": { "name": "intro", "type": "loop", "order": 1 } },
    { "tm": 200, "dr": 100, "cm": "detalle", "payload": { "name": "detalle", "type": "pause", "order": 2, "update": "update_detalle" } },
    { "tm": 350, "dr": 40, "cm": "update_detalle" },
    { "tm": 500, "dr": 100, "cm": "stop" }
]
```

**Update marker compartido entre stages — forma limpia:**
```json
"markers": [
    { "tm": 0, "dr": 50, "cm": "play", "payload": { "name": "play", "type": "pause", "order": 1, "update": "fade" } },
    { "tm": 100, "dr": 50, "cm": "detalle", "payload": { "name": "detalle", "type": "pause", "order": 2, "update": "fade" } },
    { "tm": 200, "dr": 30, "cm": "fade" },
    { "tm": 400, "dr": 100, "cm": "stop" }
]
```

**Equivalente compacto (todo en `cm` stringificado):**
```json
"markers": [
    { "tm": 0, "dr": 100, "cm": "{\"name\":\"play\",\"type\":\"pause\",\"order\":1,\"update\":\"update1\"}" },
    { "tm": 200, "dr": 30, "cm": "update1" },
    { "tm": 500, "dr": 100, "cm": "stop" }
]
```
