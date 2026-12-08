# Generador de Sílabas

**Herramienta de escritorio que genera, al instante y con la dificultad que elijas, palabras formadas por sílabas al azar para practicar la lectura con personas adultas.** Letras grandes, un color por vocal, sin conexión y sin guardar datos de nadie.

## El contexto, la idea y la solución

**El contexto.** Lo desarrollé durante mis prácticas para usarlo en un taller de lectoescritura con personas adultas que tuvieron una escolaridad deficiente o que nunca fueron a la escuela. El taller tenía muchas actividades; esta herramienta cubre solo una de ellas, la de practicar la lectura de sílabas y lograr que todas las personas participaran. No sustituye a las demás actividades ni pretende ser la única forma de trabajar.

**El problema.** Practicar con la pizarra obliga a pensar un ejemplo, escribirlo, borrarlo y esperar a que alguien lo lea, y eso consumía parte del poco tiempo de cada sesión. Además, el nivel no era el mismo para todas las personas: algunas apenas reconocían las combinaciones más básicas y otras ya leían sílabas más complejas.

**La idea.** Poder pedir, con una sola tecla, una palabra nueva ya ajustada a la persona que participa en ese momento. Para practicar cómo suenan las consonantes al combinarse con cada vocal, la herramienta genera *pseudopalabras*: palabras que casi siempre no existen (por ejemplo, `masoque`), formadas por sílabas al azar.

**La solución.** Una aplicación de escritorio con una pantalla muy simple: una palabra grande y centrada, y unos pocos controles para cambiar la dificultad. Elegir cuántas sílabas tiene la palabra y qué consonantes pueden aparecer permite subir o bajar el nivel en segundos, sin borrar ni volver a escribir nada.

> **Estado: versión 1.2.1.** Desarrollada y probada en Windows. Lo que cuento sobre su uso en el taller son observaciones de la práctica, no resultados de un estudio.

## Cómo se usó en el taller

Se avanzaba de menos a más. Se empezaba con palabras de 2 sílabas y consonantes simples. Si la persona avanzaba, se subía a 3 o 4 sílabas y se añadían consonantes compuestas (`ch`, `ll`, `cr`, `tr`…). Si tenía dificultad, se volvía a 2 sílabas con consonantes simples. El nivel se ajustaba según quién fuera a participar.

Se usó siempre el modo coloreado: cada sílaba toma el color de su vocal, como una pista visual para asociar cada vocal con un color y, quizá, hacer la lectura un poco más fácil. El modo balanceado evitaba repetir vocales dentro de una palabra, para que cada ejemplo practicara vocales distintas.

La participación fue buena: todas las personas intervenían. Creo que parte de ese interés se debió a la novedad de usar una herramienta tecnológica, algo distinto de la pizarra de siempre. Es una observación de la práctica, y los colores son una ayuda que decidimos probar, no una técnica con eficacia demostrada.

## Referencias visuales

![Generador de Sílabas en modo coloreado: una palabra grande en la que cada sílaba tiene el color de su vocal, con los controles de dificultad en la parte superior.](docs/captura.png)

<details>
<summary>Ver otra captura</summary>

![Generador de Sílabas con el modo coloreado apagado y con grupos consonánticos seleccionados.](docs/captura-avanzado.png)

</details>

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

Del mismo taller nació el [Generador de Operaciones](https://github.com/begsbenny/generador-operaciones), para la parte de cálculo.

## Licencia

Copyright © 2025–2026 Benny Ronaldo Rojas Villadeza.

Código publicado bajo licencia [MIT](LICENSE). Los iconos son obra de este proyecto y llevan la misma licencia. El programa incluye la fuente Andika, © SIL International, bajo la SIL Open Font License 1.1 (`src/silabas/assets/fonts/OFL.txt`). Las bibliotecas de terceros que usa están en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Se ofrece «tal cual» y sin garantías (ver `LICENSE`). Es una herramienta de apoyo didáctico; no es un servicio ni un dispositivo de salud.

## Autor

Creado por **Benny Ronaldo Rojas Villadeza** ([@begsbenny](https://github.com/begsbenny)). El repositorio del proyecto es [begsbenny/generador-silabas](https://github.com/begsbenny/generador-silabas).
