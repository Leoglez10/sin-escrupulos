# Sin escrúpulos

Juego de fiesta en español sobre dilemas morales. De 3 a 10 personas, un solo celular.

En tu turno recibes una predicción secreta: sí, no o depende. Elige un dilema y a quien creas que va a responder justo eso. Esa persona puede mentir, y cualquiera puede retarla. Gana quien se quede sin dilemas.

Trae 362 dilemas en 12 temas y tres niveles: niños, familiar y adultos.

**Jugar:** https://sin-escrupulos.netlify.app

## Usarlo

Abre `public/index.html` en el navegador. Es un solo archivo, sin instalación ni servidor.

## Agregar dilemas

En `public/index.html`, busca el bloque `id="mazo"` y agrega una línea debajo de su tema (`#`) y su nivel (`##`):

```
# Dinero
## familiar
- Tu dilema nuevo, terminado en pregunta. ¿Lo harías?
```

## Probar

Abre `public/index.html#test`. Simula 2,000 configuraciones de partida, revisa el mazo y muestra el resultado en el título de la pestaña.

## Nota

Proyecto independiente, inspirado en los juegos de mesa de dilemas morales. No tiene relación con *A Question of Scruples* ni con sus titulares. Los dilemas y las ilustraciones son propios.
