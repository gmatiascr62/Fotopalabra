# Fotopalabra — Estilo visual oficial: Cartoon moderno

![Lámina de referencia del estilo](referencia_estilo.png)

Imagen de referencia: [`docs/referencia_estilo.png`](referencia_estilo.png). Descargala y adjuntala en ChatGPT junto con el prompt.

## Prompt maestro
Ilustración digital 2D de estilo cartoon moderno para un juego móvil de adivinar palabras. Formas redondeadas y expresivas, contornos oscuros de grosor uniforme, colores vivos y alegres, sombreado suave con luces delicadas, acabado limpio y profesional, proporciones caricaturescas, objetos fácilmente reconocibles en pantallas pequeñas. Composición centrada, fondo blanco puro, sin texto, sin letras, sin marcas de agua. Formato cuadrado 1:1 de 1024×1024 píxeles, con el dibujo ocupando alrededor del 85 % y un margen blanco parejo alrededor, sin que nada toque los bordes. Mantener exactamente el mismo lenguaje visual, paleta, contornos y sombreado que la imagen de referencia de Fotopalabra. Evitar fotorrealismo, acuarela, bocetos y renderizado 3D.

## Tamaño de las imágenes
- **Siempre cuadradas (1:1).** Pedirlas a 1024×1024 px, que es el tamaño cuadrado que generan ChatGPT y otras IA.
- **Tamaño final en el juego: 512×512 px.** Antes de subirla al repositorio, reducirla a 512×512 (si se la pasás a Claude, lo hace al cargarla).
- Formato JPG o WebP, idealmente de menos de 150 KB cada una.
- Margen blanco parejo alrededor del dibujo: nada debe tocar los bordes.
- Una imagen por archivo. Si salen varias en una sola lámina, hay que recortarlas por separado.

## Reglas de consistencia
- Contornos oscuros, limpios, redondeados y de grosor uniforme.
- Colores vivos, alegres y saturados; sombreado suave y luces discretas.
- Objetos reconocibles en pantallas pequeñas; composición clara y centrada.
- Fondo blanco puro o transparente; sin texto ni marcas de agua.
- Dibujar solo las pistas del acertijo, nunca la respuesta.
- Adjuntar siempre la misma imagen de referencia cuando el generador lo permita.
- La lámina de referencia contiene textos y una solución: es guía visual, **no** imagen lista para un nivel.

## Excepción: niveles con letras
Algunos niveles usan letras como pista (por ejemplo **mala + GA = MÁLAGA** o **par + IS = PARÍS**).
En esos casos la regla "sin texto, sin letras" no aplica a las letras de la pista:

- Dibujar **solo** las letras indicadas, nunca la palabra completa ni letras de más.
- Letras grandes, redondeadas y gruesas, con el mismo contorno oscuro, colores vivos y sombreado suave del estilo oficial.
- Si expresan algo (enojo, sueño, etc.), agregarles ojos y cara, en estilo tierno.
- Agregar al prompt: *"Las únicas letras permitidas en la imagen son: [LETRAS]. No escribir ninguna otra letra ni palabra."*

Los niveles 21 a 26 ya están dibujados en este estilo oficial (incluidas las letras de MÁLAGA y PARÍS).

## Plantilla para niveles
**Elementos:** [DESCRIBIR LOS OBJETOS QUE FORMAN LA PALABRA]

[PEGAR PROMPT MAESTRO]

**Composición:** [UBICACIÓN DE OBJETOS SIN REVELAR LA RESPUESTA]

## Ejemplo — CAN + DADO = CANDADO
Dibujar un perro simpático a la izquierda y un dado blanco de seis caras a la derecha, claramente separados y en el estilo cartoon moderno oficial. No dibujar un candado ni escribir CANDADO.
