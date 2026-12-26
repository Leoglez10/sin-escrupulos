<p align="center">
  <a href="https://sin-escrupulos.netlify.app"><img src="public/tarjeta.png" alt="Sin escrúpulos: una cara de nariz larguísima de la que cuelgan tres cartas, sí, no y depende" width="640"></a>
</p>

<h1 align="center">Sin escrúpulos</h1>

<p align="center">
  Un juego de fiesta sobre dilemas morales, para 3 a 10 personas con un solo celular.<br>
  <strong><a href="https://sin-escrupulos.netlify.app">Jugar ahora</a></strong>
</p>

> El cajero automático te da el doble de lo que pediste y tu saldo no cambia. ¿Devuelves la diferencia?

Adivina qué respondería cada quien, miente cuando te convenga y descubre a los demás. A quien atrapan mintiendo **le crece la nariz** durante toda la partida.

Es gratis, en español, y funciona en el navegador sin instalar nada ni crear una cuenta.

![Cuatro pantallas del juego: la respuesta secreta, el turno de quien responde, un acierto y una mentira descubierta](docs/capturas.png)

## Cómo se juega

Cada quien elige su cara entre 16. Todos empiezan con 3, 4 o 5 cartas, cada una con un dilema. No son vidas: **gana quien se quede sin ninguna.** Nadie queda eliminado.

1. **Mira tu respuesta secreta.** El celular te muestra *sí*, *no* o *depende*.
2. **Elige.** Escoge una de tus cartas y a la persona que creas que va a responder justo eso. Pásale el celular.
3. **Responde.** Esa persona lee el dilema en voz alta y contesta. Puede mentir para arruinarte el turno. Si dice *depende*, tiene que explicar de qué.
4. **Revela.** Si dijo lo que buscabas, sueltas la carta. Si no, la cambias por otra.
5. **Reta.** Si alguien huele una mentira, cada parte tiene 20 segundos para convencer al grupo y luego votan todos con el pulgar.

**¿Para qué mentir?** Te eligieron porque creen saber qué vas a contestar. Si aciertan, sueltan una carta y se acercan a ganarte; mentir les arruina el plan. El riesgo es que te descubran y te caiga una carta.

Quien gana la votación le pasa una de sus cartas a quien pierde. Con un empate no pasa nada, y con una sola carta no puedes retar ni ser retado.

La primera vez, el juego explica todo esto en siete pasos animados. Puedes volver a verlos en **Reglas**.

## Niveles y temas

Son **3,877 dilemas**, más 3 comodines para inventar el tuyo.

| Nivel | Dilemas | Qué incluye |
|---|---:|---|
| Niños | 870 | Dilemas sencillos, sin temas de adultos |
| Familiar | 2,143 | Los de niños y otros para todas las edades |
| Adultos · Suave | 3,007 | Los familiares mezclados con los de adultos |
| Adultos · Atrevido | 1,734 | Solo dilemas de adultos, de todos los temas |
| Adultos · Sin filtro | 764 | Puro morbo y polémica; la mitad son picantes |

Puedes activar o quitar cada tema:

Día a día · Vecinos y ciudad · Dinero · Amor · Familia y amigos · Secretos y mentiras · Escuela · Trabajo · Internet y celular · Tecnología y futuro · Viajes y comida · Salud y cuerpo · Deportes y juegos · Animales y planeta · ¿Y si…? · Fama y poder · Fiesta · Polémica y Picante (solo en Adultos)

## Preguntas frecuentes

**¿Se pierde la partida si cierro la página?**
No. Se guarda en ese navegador y puedes continuarla desde la portada. Se borra si limpias los datos del navegador.

**¿Adónde van los nombres y las respuestas?**
A ningún servidor: el juego los guarda solo en tu celular.

**¿Puedo tenerlo como una app?**
Sí. En el menú de tu navegador, elige la opción para agregarlo a la pantalla de inicio. Para abrirlo necesitas internet.

**¿Por qué no se oye nada?**
Sube el volumen y revisa el ícono de la bocina en el juego. En iPhone, quita también el modo silencio.

**¿Cada quien puede usar su propio celular?**
Por ahora no. Se juega pasando uno solo.

## Agregar tus dilemas

No necesitas saber programar. Todos están en [`public/index.html`](public/index.html), dentro del bloque `id="mazo"`:

```text
# Dinero
## familiar
- Un amigo olvidó que te prestó dinero hace un año. ¿Se lo recuerdas tú?
- Escribe aquí tu dilema nuevo. ¿Lo harías?
```

- `#` es el tema. Para crear uno, agrega otro con al menos un dilema.
- `##` es el nivel: `niños`, `familiar` o `adultos`.
- `-` es el dilema. Debe terminar en pregunta, no repetirse y poder contestarse con *sí*, *no* o *depende*.

Después de cambiar el mazo, las partidas a medias se descartan, pero los nombres se conservan.

## Para desarrolladores

HTML, CSS y JavaScript en un solo archivo, sin dependencias ni compilación.

```bash
git clone https://github.com/Leoglez10/sin-escrupulos.git
cd sin-escrupulos
open public/index.html   # en macOS; en otros sistemas, ábrelo con tu navegador
```

```text
public/
├── index.html             el juego completo: mazo, reglas, dibujos, sonidos y pantallas
├── tarjeta.png            imagen al compartir el enlace
├── favicon.svg, *.png     íconos
├── manifest.webmanifest   datos para la pantalla de inicio
└── robots.txt, sitemap.xml
docs/                      imágenes de este README
netlify.toml               indica que se publica la carpeta public/
```

**Probar.** Abre `public/index.html#test`. El juego simula hasta 300 partidas al azar y revisa que no se pierdan ni se dupliquen cartas, que toda partida termine y que el mazo sea válido. Si todo va bien, el título de la pestaña empieza con `ok:`. Si algo falla, el error sale en la consola.

**Publicar.** El sitio está en Netlify y **no** se actualiza al hacer push:

```bash
npx netlify-cli deploy --prod --dir public
```

Las tipografías, Lilita One y Figtree, se cargan desde Google Fonts. Sin conexión, el juego usa las del sistema.

## Créditos

Inspirado en los juegos de mesa de dilemas morales, en especial *A Question of Scruples*, creado por Henry Makow en 1984. Este es un proyecto independiente, sin relación con ese juego ni con sus titulares. Los dilemas y las ilustraciones son propios.

## Licencia

[MIT](LICENSE). Puedes usar, modificar y compartir el juego, incluidos sus dilemas e ilustraciones, si conservas el aviso de licencia.
