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

![Cuatro pantallas del juego: portada, elección secreta del dilema, resultado del turno y una mentira descubierta](docs/capturas.png)

## Cómo se juega

Todos empiezan con 3, 4 o 5 dilemas. **Gana quien se quede sin ninguno.**

1. **Recibe tu predicción.** El celular te muestra en secreto *sí*, *no* o *depende*.
2. **Elige.** Escoge un dilema y a la persona que creas que va a responder justo eso.
3. **Escucha.** Esa persona responde en voz alta. Puede mentir para arruinarte el turno. Si dice *depende*, tiene que explicar de qué.
4. **Revela.** Si acertaste, te deshaces del dilema. Si no, lo cambias por otro.
5. **Reta.** Si alguien huele una mentira, cada parte tiene 20 segundos para convencer al grupo y luego votan todos con el pulgar.

Quien gana la votación le pasa uno de sus dilemas a quien pierde. Con un empate no pasa nada, y con un solo dilema no puedes retar ni ser retado.

## Niveles y temas

Son **483 dilemas**, más 3 comodines para inventar el tuyo.

| Nivel | Dilemas | Qué incluye |
|---|---:|---|
| Niños | 101 | Dilemas sencillos, sin temas de adultos |
| Familiar | 253 | Los de niños y otros para todas las edades |
| Adultos | 382 | Los familiares, más infidelidades, fiesta y preguntas picantes |

Puedes activar o quitar cada tema:

Día a día · Dinero · Amor · Trabajo · Familia y amigos · Escuela · Internet y celular · Viajes y comida · ¿Y si…? · Animales y planeta · Fiesta · Picante (solo en Adultos)

## Preguntas frecuentes

**¿Se pierde la partida si cierro la página?**
No. Se guarda en ese navegador y puedes continuarla desde la portada. Se borra si limpias los datos del navegador.

**¿Adónde van los nombres y las respuestas?**
A ningún servidor: el juego los guarda solo en tu celular.

**¿Puedo tenerlo como una app?**
Sí. En el menú de tu navegador, elige la opción para agregarlo a la pantalla de inicio. Para abrirlo necesitas internet.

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
├── index.html             el juego completo: mazo, reglas, dibujos y pantallas
├── tarjeta.png            imagen al compartir el enlace
├── favicon.svg, *.png     íconos
├── manifest.webmanifest   datos para la pantalla de inicio
└── robots.txt, sitemap.xml
docs/                      imágenes de este README
netlify.toml               indica que se publica la carpeta public/
```

**Probar.** Abre `public/index.html#test`. El juego simula hasta 2,000 partidas al azar y revisa que no se pierdan ni se dupliquen cartas, que toda partida termine y que el mazo sea válido. Si todo va bien, el título de la pestaña empieza con `ok:`. Si algo falla, el error sale en la consola.

**Publicar.** El sitio está en Netlify y **no** se actualiza al hacer push:

```bash
npx netlify-cli deploy --prod --dir public
```

Las tipografías, Lilita One y Figtree, se cargan desde Google Fonts. Sin conexión, el juego usa las del sistema.

## Créditos

Inspirado en los juegos de mesa de dilemas morales, en especial *A Question of Scruples*, creado por Henry Makow en 1984. Este es un proyecto independiente, sin relación con ese juego ni con sus titulares. Los dilemas y las ilustraciones son propios.

## Licencia

[MIT](LICENSE). Puedes usar, modificar y compartir el juego, incluidos sus dilemas e ilustraciones, si conservas el aviso de licencia.
