# Cómo agregar imágenes y niveles

Agregar contenido **no requiere tocar código Kotlin**. Solo hay dos cosas:

1. Subir las imágenes a `app/src/main/assets/niveles/`.
2. Agregar (o editar) los datos del nivel en `app/src/main/assets/niveles/niveles.json`.

Al hacer push, GitHub Actions valida los niveles, compila y publica el APK.

---

## 1. Imágenes

Carpeta: `app/src/main/assets/niveles/`

| Nivel con… | Nombres de archivo |
|---|---|
| 1 imagen | `nivel_001.png` |
| 2 imágenes | `nivel_008_a.png`, `nivel_008_b.png` |
| 3 imágenes | `nivel_018_a.png`, `nivel_018_b.png`, `nivel_018_c.png` |

- Formatos: `.png`, `.jpg`, `.jpeg` o `.webp` (webp ocupa menos). Conviene que cada imagen pese menos de 300 KB: si ChatGPT entrega un PNG de varios MB, reducilo o guardalo como JPG.
- Tamaño estándar: **cuadrada, 512×512 px** (se pide a la IA en 1024×1024 y se reduce). Así todas se ven del mismo tamaño. Detalles en [`docs/ESTILO_VISUAL.md`](docs/ESTILO_VISUAL.md#tamaño-de-las-imágenes).
- La app también acepta imágenes apaisadas o verticales en niveles de una sola imagen, pero para mantener la uniformidad se recomienda usar siempre cuadradas.
- Sin espacios ni tildes en el nombre del archivo.
- La nomenclatura `nivel_XXX` es una convención: lo que manda es el nombre escrito en `niveles.json`.

Mientras una imagen no exista, el juego muestra un **marcador temporal** rayado con el
cartel `IMAGEN PENDIENTE`, el nombre del archivo esperado y la descripción de lo que
debe dibujarse. Apenas subís el archivo con ese nombre, el marcador desaparece.

En **Configuración → Imágenes de niveles → Ver imágenes pendientes** la app lista todas
las imágenes que faltan con su descripción (útil como lista de tareas para ChatGPT).

Para ver un nivel nuevo sin resolver los anteriores, activá **Configuración → Modo prueba →
Desbloquear todos los niveles**. Al apagarlo, el progreso real sigue intacto.

### Imágenes que faltan para los 20 niveles de prueba

| Archivo | Qué dibujar |
|---|---|
| nivel_001.png | Un sol amarillo y brillante con rayos |
| nivel_002.png | Un gato sentado |
| nivel_003.png | Una casa con techo rojo, puerta y ventanas |
| nivel_004.png | Una luna en cuarto creciente en el cielo nocturno |
| nivel_005.png | Un árbol grande con tronco marrón y copa verde |
| nivel_006.png | Una pelota de colores |
| nivel_007.png | Una manzana roja con una hoja |
| nivel_008_a.png / _b.png | Un sol / Un dado de seis caras → SOLDADO |
| nivel_009_a.png / _b.png | Una cara sonriente / Una col (repollo) → CARACOL |
| nivel_010_a.png / _b.png | Un rollo de tela / Una araña → TELARAÑA |
| ~~nivel_011.jpg~~ ✔ | Ya cargada: un pan y un pie de costado → PANTALÓN (pan + talón) |
| ~~nivel_012.jpg~~ ✔ | Ya cargada: un león durmiendo en una cama → CAMALEÓN (cama + león) |
| nivel_013_a.png / _b.png | Un arco con flecha / El iris de un ojo → ARCOÍRIS |
| nivel_014_a.png / _b.png | Un balón / Un cesto de mimbre → BALONCESTO |
| nivel_015_a.png / _b.png | El mar con olas / Una taza de té → MARTE |
| ~~nivel_016.jpg~~ ✔ | Ya cargada: π + una rata → PIRATA (pi + rata) |
| ~~nivel_017.jpg~~ ✔ | Ya cargada: una nota musical + un mate → REMATE (re + mate) |
| nivel_018_a/_b/_c.png | Bufanda / Copo de nieve / Muñeco de nieve → INVIERNO |
| nivel_019_a/_b/_c.png | Pizarrón con tiza / Mochila / Lápiz y cuaderno → ESCUELA |
| nivel_020_a/_b/_c.png | Casco rojo / Manguera / Camión rojo con escalera → BOMBERO |
| ~~nivel_021.jpg~~ ✔ | Ya cargada: una gran hada sobre un pueblo → GRANADA (gran + hada) |
| ~~nivel_022.jpg~~ ✔ | Ya cargada: un limón con antiparras nadando → LIMONADA (limón + nada) |
| ~~nivel_023.jpg~~ ✔ | Ya cargada: una chica tomando una taza de té → TOMATE (toma + té) |
| ~~nivel_024.jpg~~ ✔ | Ya cargada: una flor y una boca mostrando las encías → FLORENCIA (flor + encía) |
| ~~nivel_025.jpg~~ ✔ | Ya cargada: las letras G y A enojadas → MÁLAGA (mala + GA) |
| ~~nivel_026.jpg~~ ✔ | Ya cargada: un par de "IS" → PARÍS (par + IS) |
| ~~nivel_027.jpg~~ ✔ | Ya cargada: una rata catando vino → CATARATA (cata + rata) |
| ~~nivel_028.jpg~~ ✔ | Ya cargada: un cartón "Late" que choca → CHOCOLATE (choca + late) |
| ~~nivel_029.jpg~~ ✔ | Ya cargada: una letra O corriendo → CORREO (corre + O) |
| ~~nivel_030.jpg~~ ✔ | Ya cargada: alguien comiéndose las letras T y A → COMETA (come + TA) |
| ~~nivel_031.jpg~~ ✔ | Ya cargada: una O gigante junto a una chiquita → GRANO (gran + O) |
| ~~nivel_032.jpg~~ ✔ | Ya cargada: las letras ERO saliendo de una casa → SALERO (sale + ERO) |
| ~~nivel_033.jpg~~ ✔ | Ya cargada: las letras NO rogando de rodillas → NORUEGA (NO + ruega) |
| ~~nivel_034.jpg~~ ✔ | Ya cargada: el mar sellando un papel → MARSELLA (mar + sella) |
| ~~nivel_035.jpg~~ ✔ | Ya cargada: un monte y un casete de video → MONTEVIDEO (monte + video) |
| ~~nivel_036.jpg~~ ✔ | Ya cargada: un bar con el cartel CELONA → BARCELONA (bar + celona) |
| ~~nivel_037_a.jpg~~ ✔ | Ya cargada: una flor de lis → LISBOA (lis + boa) |
| ~~nivel_037_b.jpg~~ ✔ | Ya cargada: una boa → LISBOA (lis + boa) |
| ~~nivel_038_a.jpg~~ ✔ | Ya cargada: un sombrero de gala → GALÁPAGOS (gala + pagos) |
| ~~nivel_038_b.jpg~~ ✔ | Ya cargada: un hombre pagando → GALÁPAGOS (gala + pagos) |
| ~~nivel_039.jpg~~ ✔ | Ya cargada: ¡guarda, la jarra! → GUADALAJARA (guarda la jarra) |
| ~~nivel_040.jpg~~ ✔ | Ya cargada: una botella de la marca Dina → DINAMARCA (Dina + marca) |
| ~~nivel_041.jpg~~ ✔ | Ya cargada: una pasa y un reloj → PASATIEMPO (pasa + tiempo) |
| ~~nivel_042.jpg~~ ✔ | Ya cargada: una T que arde → TARDE (T + arde) |
| ~~nivel_043.jpg~~ ✔ | Ya cargada: una monja presa → SORPRESA (sor + presa) |
| ~~nivel_044.jpg~~ ✔ | Ya cargada: un mapa y el Che → MAPACHE (mapa + Che) |
| ~~nivel_045.jpg~~ ✔ | Ya cargada: un hombre prende la luz → ANDALUZ (anda la luz) |
| ~~nivel_046.jpg~~ ✔ | Ya cargada: Alí que se cayó → ALICAÍDO (Alí + caído) |

> **Estilo de las ilustraciones:** seguí la guía oficial [`docs/ESTILO_VISUAL.md`](docs/ESTILO_VISUAL.md),
> que tiene el prompt maestro, la imagen de referencia para adjuntar en ChatGPT y la plantilla
> para cada nivel. Nunca dibujar ni escribir la respuesta.

---

## 2. Datos del nivel (`niveles.json`)

```json
{
  "version": 1,
  "niveles": [
    {
      "id": 21,
      "respuesta": "Girasol",
      "dificultad": "intermedio",
      "imagenes": [
        { "archivo": "nivel_021_a.png", "descripcion": "Una flecha girando en círculo" },
        { "archivo": "nivel_021_b.png", "descripcion": "Un sol" }
      ]
    }
  ]
}
```

| Campo | Obligatorio | Descripción |
|---|---|---|
| `id` | sí | Número único mayor que 0. **Define el orden** de los niveles. No reutilizar ids: el progreso guardado se asocia al id. |
| `respuesta` | sí | La palabra. Puede tener tildes y Ñ (`"Camaleón"`, `"Telaraña"`). Para jugar se usa en mayúsculas y sin tildes (la Ñ se conserva). Espacios y guiones se ignoran. Máximo 16 letras. |
| `dificultad` | no | `facil` (10 monedas), `intermedio` (15) o `dificil` (25). Por defecto `facil`. Resolver sin pistas suma 5 extra. |
| `imagenes` | sí | Una o más imágenes. Cada una puede ser un objeto `{ "archivo", "descripcion" }` o simplemente el nombre: `"nivel_021.png"`. |
| `descripcion` | no | Qué debe mostrar la imagen. Se ve en el marcador temporal y en la lista de pendientes. |
| `fichas` | no | Cantidad total de letras disponibles (entre el largo de la respuesta y 24). Por defecto se calcula según el largo. |

### Cientos o miles de niveles

La app carga **todos** los archivos `.json` de `assets/niveles/`, así que podés dividir
los niveles en varios archivos para que sea más fácil editarlos:

```
assets/niveles/niveles.json          (1–20)
assets/niveles/niveles_021_100.json  (21–100)
assets/niveles/niveles_101_200.json  (101–200)
```

Todos se combinan y se ordenan por `id`. Cada archivo tiene el mismo formato
(`{ "niveles": [ ... ] }`).

### Validación automática

Si un nivel tiene un error (id repetido, respuesta con números, imagen sin nombre,
dificultad desconocida…):

- En GitHub Actions falla el paso **Tests**, con el mensaje del error, y no se genera el APK.
- En el teléfono, ese nivel se omite y el error aparece en **Configuración**.

Podés probar localmente con `./gradlew testDebugUnitTest`.
