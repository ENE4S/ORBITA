# ÓRBITA

Generador de cuadros de **Canal de Ene** para juegos de PC. Funciona solo, sin OptiScaler.

![El programa](imagenes/programa.png)

## Descargar

**[Descargar ORBITA.exe](https://github.com/ENE4S/ORBITA/releases/latest/download/ORBITA.exe)**

Es la última descarga que tienes que hacer a mano. Desde la 0.6.0, cuando sale una versión nueva, el programa te avisa y la instalas desde ahí con un botón.

¿Tienes la 0.5.1 de Discord? Esa no se actualiza sola: descarga esta, ábrela y pulsa **Actualizar** en tu juego. Tus ajustes se quedan como están.

## Qué hace

- **X2:** un cuadro generado por cada cuadro real.
- **X3:** dos generados por cada real.
- **Dinámico:** el juego va suelto y ÓRBITA rellena hasta los Hz de tu monitor.
- **Overlay** básico, medio o avanzado, que se quita y se pone con un botón.
- **Latencia por colores:** blanco hasta 15 ms, verde hasta 35, amarillo hasta 55, naranja hasta 80 y rojo por encima. No cuenta lo que tarda el monitor.
- **Panel dentro del juego** con la tecla Insert.

## Qué necesita

- Windows 10 u 11 de 64 bits.
- Un juego de DirectX 12 que ya traiga la generación de cuadros de **FSR 3.1 o superior**.
- **Solo para juegos de un jugador.** Nunca en línea: te pueden expulsar.

Probada sobre todo en una RX 7900 XTX (RDNA 3). También hay un informe bueno en una RTX 3060. En RDNA 1, RDNA 2 y RDNA 4 todavía faltan pruebas.

## Instalar

1. Cierra el juego y abre `ORBITA.exe`. Los juegos compatibles salen solos.
2. Elige el juego arriba a la derecha y pulsa **Instalar**.
3. En el juego, activa la generación de cuadros de FSR.

Se cambia un solo archivo y se guarda el original. Con **Quitar**, el juego queda como estaba.

El programa no lleva certificado de pago, así que Windows puede avisar la primera vez que lo abres.

## Teclas

| Tecla | Qué hace |
|---|---|
| F7 / F8 / F9 / F10 | X2 / X3 / Dinámico / Apagado |
| F11 | Cambia el overlay |
| Insert | Abre el panel |

Se pueden cambiar todas.

![El panel y el overlay dentro del juego](imagenes/panel.png)

## Si algo falla

En la pestaña **Informe** puedes grabar un texto con los FPS y los datos de tu equipo. Ese archivo se manda junto con lo que viste. No graba vídeo ni sonido y no se envía solo.

## Actualizaciones y privacidad

Al abrirse, el programa pregunta a GitHub cuál es la última versión. No envía nada tuyo y no instala nada sin que lo pulses. Cada versión va firmada: si el archivo no es el auténtico, no se instala. El aviso se puede apagar en **Acerca de**.

## Cambios

En [CAMBIOS.md](CAMBIOS.md). Las licencias de terceros están en [LICENCIAS.txt](LICENCIAS.txt).

© Canal de Ene. Uso gratuito.
