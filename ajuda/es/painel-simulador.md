---
slug: painel-simulador
titulo: El simulador de iPhone
resumo: Un iPhone funcionando dentro del lienzo, con toque y teclado, junto al agente que escribe la app.
area: paineis
nivel: basico
---

Se abre con `⌘K` (escribe "simulador" o "iphone"). Necesita **Xcode** instalado: el simulador viene
con él.

El panel abre mostrando los dispositivos de este Mac, con un punto verde en los que ya están
encendidos. Elegir uno apagado tarda unos segundos (arranca por completo, como lo haría desde Xcode);
uno ya encendido aparece al instante.

## Usar el dispositivo

- **Tocar**: haz clic en la pantalla.
- **Arrastrar y deslizar**: haz clic y arrastra. Los gestos del sistema funcionan: deslizar de abajo
  hacia arriba vuelve a la pantalla de inicio, desde arriba abre el Centro de notificaciones, desde
  el borde lateral retrocede una pantalla.
- **Escribir**: haz clic en la pantalla una vez y escribe. Lo que escribas va al dispositivo, no al
  lienzo. Los atajos con `⌘` siguen siendo de la app.
- **Mover el panel**: arrástralo por el **marco negro** alrededor de la pantalla. La pantalla es del
  dispositivo; el marco es el asa.

En el menú contextual están los botones físicos (**Inicio**, **Bloquear la pantalla**), el cambio de
dispositivo, **Abrir en el Simulador de Xcode** y **Apagar el dispositivo**.

## El dispositivo sigue encendido después

Cerrar el panel no apaga nada: el dispositivo sigue en pie, como seguiría si lo hubieras abierto
desde Xcode. Lo apagas tú, desde el menú del panel.

Lo mismo al revés: un dispositivo que ya habías encendido desde Xcode aparece aquí con el punto verde
y se abre al instante.

## Dentro o fuera

**Abrir en el Simulador de Xcode** entrega ese dispositivo a la ventana de siempre. Las dos muestran
el mismo dispositivo, así que no es una copia: es el mismo teléfono, visto desde otro lugar.

### Dónde abre un agente una app de iOS

Pide a un agente que ejecute una app de iOS y usa el **Simulador de Xcode**, fuera del lienzo. Este
panel entra cuando pides el simulador **aquí dentro**.

Para invertirlo: **Configuración › Simulador › El dispositivo se abre**, con las opciones *En el
Simulador de Xcode* (el predeterminado) y *En un panel del lienzo*. La elección solo decide qué hace
el agente cuando tú no lo dijiste — pedir el otro funciona siempre, en los dos modos.

## Suelto de la cuadrícula, queda el teléfono

Con el lienzo en disposición automática, la cabecera tiene el botón **Soltar de la cuadrícula**.
Fuera de la cuadrícula y sin selección, el panel pierde la cabecera y el borde, y queda solo el
dispositivo posado en el lienzo, con el fondo asomando alrededor.

## Quién lo está tocando

Junto al nombre del dispositivo, arriba del panel, aparece quién lo tocó por última vez. Los agentes
de este lienzo pueden ver la pantalla y tocarla por su cuenta: así sabes de quién es la mano que
mueve el dispositivo mientras miras. Ver [el agente maneja el lienzo](o-agente-mexe-no-canvas).

## Cuando no aparece nada

- **Xcode no está instalado**: las herramientas de línea de comandos por sí solas no bastan; el
  simulador viene con Xcode completo.
- **No se encontraron simuladores**: crea un dispositivo en Xcode, en Window › Devices and
  Simulators.
- **No se pudo hablar con el motor de simuladores**: ocurre cuando una versión nueva de Xcode mueve
  alguna pieza por dentro. El botón **Abrir en el Simulador de Xcode** sigue funcionando.
