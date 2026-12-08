# Generador de Sílabas

Herramienta de escritorio que genera al instante, con el nivel que elijas, secuencias de sílabas para practicar lectura. Texto grande, colores por vocal, sin conexión y sin guardar datos.

## El contexto, la idea y la solución

**Contexto.** Surgió durante mis prácticas como una de las actividades prácticas dentro de un taller de lectoescritura con personas adultas cuya trayectoria escolar se vio interrumpida o limitada por trabajo temprano, situaciones familiares o falta de acompañamiento. Aunque puede emplearse en otros espacios o con otras poblaciones, hasta ahora solo se ha usado en ese taller, como una dinámica más entre muchas otras.

**Problema.** Escribir ejemplos en la pizarra, borrar y ajustar cada ejercicio al ritmo de quien participaba consumía tiempo valioso de sesión, y el nivel de lectura variaba mucho entre participantes.

**Idea.** Pedir con una sola tecla una secuencia nueva adaptada a la persona que participa en el momento, usando combinaciones silábicas (en su mayoría pseudopalabras como `masoque`) para ejercitar cómo suenan las consonantes con cada vocal.

**Solución.** Una aplicación de escritorio de pantalla directa con la secuencia centrada y controles sencillos para variar la cantidad de sílabas y las consonantes al instante, sin borrar ni reescribir nada.

> Estado: versión 1.2.1. Probada en Windows. Lo indicado sobre su uso responde a observaciones de práctica, no a resultados de un estudio.

## Cómo se usó en el taller

Se avanzaba de forma gradual: desde 2 sílabas con consonantes simples hacia más sílabas o grupos consonánticos (`ch`, `ll`, `cr`, `tr`) según el avance de cada participante, volviendo a bases sencillas cuando hacía falta. El modo coloreado se usó como pista visual para asociar cada vocal con un color, y el modo balanceado ayudaba a variar las vocales dentro de una misma palabra. La participación fue activa, favorecida también por el atractivo de probar un recurso distinto a la pizarra habitual.

## Referencias visuales

Las capturas muestran distintos niveles de dificultad y modos. En todas se ven, arriba, los controles: cantidad de sílabas, modos y consonantes.

![Generador de Sílabas con la palabra «mamemi» en modo coloreado.](docs/silabas-1-coloreado.png)

**Modo coloreado.** Una palabra de 3 sílabas con una sola consonante (`m`): cada sílaba toma el color de su vocal (`ma` azul, `me` rojo, `mi` naranja).

![Generador de Sílabas con la palabra «mase», de dos sílabas.](docs/silabas-2-dos-silabas.png)

**Nivel inicial.** Palabras de 2 sílabas con consonantes simples (aquí `m` y `s`): `ma` en azul y `se` en rojo. Así se empezaba en el taller, y es el nivel al que se volvía cuando una persona tenía dificultad.

![Generador de Sílabas con la palabra «titutatote», de cinco sílabas.](docs/silabas-3-cinco-silabas.png)

**Modo balanceado con 5 sílabas.** Con una sola consonante (`t`), las cinco sílabas usan las cinco vocales sin repetir ninguna: `ti`, `tu`, `ta`, `to` y `te`.

![Generador de Sílabas con la palabra «guichagueko», con consonantes compuestas.](docs/silabas-4-consonantes-compuestas.png)

**Consonantes compuestas.** Cuatro sílabas con `ch`, `gu` y `k`: `gui`, `cha`, `gue` y `ko`. `gu` solo se combina con `e` o `i`, y cada grupo se colorea junto con su vocal.

![Generador de Sílabas con la palabra «traplique» en blanco, con el modo coloreado apagado.](docs/silabas-5-sin-color.png)

**Modo coloreado apagado.** Sin color, el texto se muestra en blanco. Aquí, tres sílabas con los grupos consonánticos `tr`, `pl` y `qu`: `tra`, `pli` y `que`.

## Descarga (Windows)

Si solo quieres usar el programa, sin instalar Python ni la fuente Andika:

1. Descarga el archivo `.zip` de la [última versión en Releases](https://github.com/begsbenny/generador-silabas/releases/latest).
2. Descomprime la carpeta `GeneradorSilabas` y abre `GeneradorSilabas.exe`. Mantén todos los archivos juntos dentro de la misma carpeta.

> **Nota:** Windows SmartScreen puede mostrar un aviso porque el ejecutable no tiene firma digital. Pulsa **Más información** y luego **Ejecutar de todas formas**. Si prefieres no hacerlo, puedes ejecutar el programa desde el código.

## Cómo se usa

- **Cantidad de sílabas:** cuántas sílabas tiene cada palabra (por defecto, 3).
- **Consonantes:** marca las que quieres practicar. Hay 35 opciones: simples, `ch`, `ll`, `ñ`, `qu`, `gu` y grupos como `cr`, `fr` o `tr`. Con pocas consonantes el ejercicio es más fácil. Si no marcas ninguna ni la vocal sola, se usa `m`.
- **Vocal sola (`a`):** además de consonante + vocal, pueden salir vocales sueltas.
- **Modo balanceado** (activo por defecto): dentro de una palabra evita repetir vocales mientras sea posible.
- **Modo coloreado** (activo por defecto): cada sílaba toma el color de su vocal (a azul, e rojo, i naranja, o verde, u morado). Apagado, el texto se muestra en blanco.
- **Generar:** botón o tecla Enter. Evita repetir la palabra anterior.
- **Zoom:** rueda del ratón para agrandar o reducir el texto (tamaño inicial 150).

**Privacidad:** el programa funciona sin conexión y no guarda ni envía datos de quienes participan.

## Detalles de diseño

- **Lógica separada de la interfaz.** Generar y segmentar palabras es Python puro (`logic.py`), sin ninguna dependencia visual, así que se prueba con tests automáticos sin abrir ventanas. La ventana (`gui.py`) solo recoge los controles, pide la palabra y la dibuja.
- **Reglas del español.** `qu` y `gu` solo se combinan con `e` o `i`. Al colorear, `qu`, `gu`, `ch`, `ll` y los grupos como `cr` se tratan como una sola unidad, junto con su vocal.
- **Modo balanceado.** En cada sílaba solo se consideran las opciones que todavía pueden aportar una vocal sin usar; si ya no queda ninguna, vuelven a considerarse todas.
- **Colores propios.** Los colores de cada vocal son una elección mía: no encontré un consenso sobre qué color corresponde a cada vocal.
- **Centrado exacto.** Cada letra o grupo se mide por separado (`bbox` del lienzo) y la palabra se centra con el ancho total, de modo que funciona con cualquier fuente. El zoom mantiene la palabra centrada.
- **Fuente incluida.** La palabra se dibuja con Andika, una fuente libre diseñada para materiales de alfabetización. Viaja dentro del programa y se carga al arrancar, sin instalarla en el equipo; si no pudiera cargarse, usa Verdana para que el programa siga funcionando.
- **Sin variables globales.** Todo el estado (palabra anterior, tamaño del texto) vive en la clase `SilabasApp`.
- **Datos del paquete.** El icono y la fuente están dentro del paquete, así que viajan también en el ejecutable.

## Instalación desde el código

Pensado para Windows. Requiere Python 3.10 o superior.

```bash
git clone https://github.com/begsbenny/generador-silabas.git
cd generador-silabas
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
python run.py                   # o: python -m silabas
```

## Pruebas

```bash
pytest
```

Las pruebas no abren ventanas: cubren la generación y la segmentación de palabras, los metadatos y los recursos incluidos (fuente, icono y empaquetado).

## Generar el ejecutable (Windows)

PyInstaller crea el ejecutable del sistema operativo donde se ejecuta, por eso debe hacerse en Windows:

```bash
python scripts/build_exe.py             # un solo archivo: dist/GeneradorSilabas.exe
python scripts/build_exe.py --carpeta   # carpeta dist/GeneradorSilabas/ (abre más rápido)
```

El script incluye el icono y los recursos, y copia `LICENSE` y `THIRD_PARTY_NOTICES.md` junto al ejecutable. Si compartes el ejecutable, entrégalo con esos dos archivos. Las versiones de Releases se publican con la opción `--carpeta`. Los ejecutables sin firma digital pueden provocar el aviso de Windows SmartScreen o de algunos antivirus; es habitual en programas hechos con PyInstaller.

## Estructura

```
src/silabas/
├── __init__.py   Versión, autor y fecha
├── config.py     Constantes, colores, tema y valores por defecto
├── logic.py      Generación de palabras y segmentación (Python puro)
├── gui.py        Clase SilabasApp (CustomTkinter)
├── recursos.py   Carga de la fuente Andika y del icono
├── __main__.py   Arranque
└── assets/       Icono y fonts/ (Andika Regular y Bold, con su licencia)
docs/             Capturas de pantalla
tests/            Pruebas
scripts/          build_exe.py
run.py            Lanzador (desarrollo y PyInstaller)
CHANGELOG.md · LICENSE · THIRD_PARTY_NOTICES.md · AGENTS.md
```

## Proyecto hermano

Nació en el mismo contexto el [Generador de Operaciones](https://github.com/begsbenny/generador-operaciones), para la parte de cálculo.

## Licencia

Copyright © 2025–2026 Benny Ronaldo Rojas Villadeza.

Código publicado bajo licencia [MIT](LICENSE). Los iconos son obra de este proyecto y llevan la misma licencia. El programa incluye la fuente Andika, © SIL International, bajo la SIL Open Font License 1.1 (`src/silabas/assets/fonts/OFL.txt`). Las bibliotecas de terceros que usa están en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Se ofrece «tal cual» y sin garantías (ver `LICENSE`). Es una herramienta de apoyo didáctico; no es un servicio ni un dispositivo de salud.

## Autor

Creado por **Benny Ronaldo Rojas Villadeza** ([@begsbenny](https://github.com/begsbenny)). El repositorio del proyecto es [begsbenny/generador-silabas](https://github.com/begsbenny/generador-silabas).
