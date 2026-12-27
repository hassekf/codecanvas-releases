---
slug: painel-rotinas
titulo: Rutinas y la bandeja
resumo: Órdenes con hora fija que la app entrega a un agente, a un comando o como recordatorio, y la bandeja de lo que encontraron.
area: paineis
nivel: basico
---

Ábrelo desde `⌘K` con `rotinas`. El panel muestra las rutinas de todos los proyectos abiertos y la
bandeja con lo que encontraron. Una rutina es una orden tuya con hora fija: a esa hora, CanvasCode la
entrega a un agente, ejecuta un comando o muestra un recordatorio.

Arriba hay dos pestañas. **Bandeja** muestra cuántas cosas te necesitan; **Rutinas** muestra cuántas
rutinas esperan tu aprobación.

## Crear una rutina

Pídeselo a cualquier agente ("crea una rutina que cada día hábil a las 8:30 arme el plan del día") o
a Nina. **Nueva rutina** abre la elección del agente, que pregunta qué hace la rutina y cuándo, y la
crea.

El archivo de cada rutina vive en `.codecanvas/rotinas/` dentro del proyecto, y puede entrar en git.

- **Cuándo**: en lenguaje común, como "días hábiles a las 8:30", "cada 15 minutos, de lunes a viernes
  de 9 a 19", "todos los lunes a las 10", "el día 5 de cada mes a las 9" o "mañana a las 15". Portugués
  e inglés también funcionan. Sin cuándo, la rutina solo se ejecuta cuando alguien la pide.
- **Comprobación**: un comando que se ejecuta antes del agente. El agente solo se llama cuando la
  comprobación encuentra algo nuevo. Si el comando imprime una lista en JSON, cada elemento se entrega
  al agente una sola vez.
- **Siempre el mismo agente**: la rutina puede usar un agente nuevo en cada ejecución o mantener el
  mismo agente entre ejecuciones.
- **Memoria**: el agente guarda lo que la próxima ejecución necesita saber, y ella lo recibe al
  empezar.

La rutina de fecha fija ("mañana a las 15") sale del proyecto después de ejecutarse.

## La bandeja

Las tarjetas se agrupan en tres: **Te necesita** (borradores, preguntas, rutinas nuevas), **No leídos**
(resúmenes, recordatorios y fallos aún no leídos) y **Resueltos**, plegado al final. Una ejecución sin
nada que decir no crea tarjeta: se vuelve una línea en el historial de la rutina.

- **El nombre de la rutina, en la tarjeta**: abre la rutina.
- **Borrador**: algo que iría a otra persona (un mensaje, un comentario), con el destinatario arriba.
  **Aprobar y enviar** devuelve el texto al agente de la rutina, que hace el envío; **Editar** permite
  cambiar el texto antes; **Descartar** lo cierra sin enviar. Nada sale hacia otra persona sin tu
  aprobación, salvo en la rutina escrita para enviar directo.
- **Pregunta**: las opciones del agente se vuelven botones, y el campo de abajo acepta una respuesta
  escrita.
- **Rutina nueva**: el resumen de qué hace y cuándo. Ver [Aprobación](#aprobación).
- **Fallo**: la ejecución pasó del límite de tiempo, el agente se detuvo sin terminar, o la
  comprobación o el comando fallaron. **Ejecutar de nuevo** repite la ejecución.
- **Ver agente**: trae al agente de esa ejecución al área en la que estás.
- **Marcar como leído** y **Marcar todo como leído**: sacan las tarjetas de la cuenta.

## Las rutinas

La lista agrupa las rutinas por proyecto. Cada línea muestra el cuándo, el resultado de la última
ejecución y, a la derecha, la próxima ejecución o el estado: ejecutándose, en cola, espera tu sí,
apagada, pausada, ya se ejecutó o archivo con problemas. Hacer clic en la línea abre el detalle. Con
el panel ancho, el detalle se abre junto a la lista.

En el detalle:

- **Ejecutar ahora**: ejecuta fuera de hora, con la comprobación. Es también la forma de probar.
  Mientras la rutina se ejecuta, el botón pasa a **Ver al agente trabajando**.
- **Editar**: cambia el nombre, el cuándo y la instrucción. El cuándo se comprueba mientras escribes.
- **El interruptor**: activa o desactiva la rutina en este Mac. El archivo del proyecto no cambia.
- **Qué hace**: la instrucción y el agente, el modo, el límite de tiempo y los avisos.
- **Antes de ejecutar**: la comprobación, cuando hay una.
- **Qué recuerda**: la memoria de la rutina. **Ver todo** la abre en un panel; **Olvidar** la borra,
  junto con lo que la comprobación ya había visto.
- **Historial**: las ejecuciones, con la hora, el resultado y el resumen del agente.
- **El menú `⋯`**: **Editar…**, **Copiar el comando que la dispara desde fuera**, **Abrir el archivo**
  y **Eliminar…**. Eliminar quita el archivo; el historial y la memoria siguen en este Mac.

## Aprobación

Una rutina que llega al proyecto por fuera de la app (un `git pull`, un archivo escrito a mano), o que
cambia en el disco, solo se ejecuta después de **Activar en este Mac**. Las rutinas creadas por Nina,
por el panel o por uno de tus agentes nacen activas. Las creadas por el agente de otra rutina esperan
la aprobación.

## Con la app cerrada

Las rutinas se ejecutan en todos los proyectos abiertos, visibles o no. Con la app cerrada o el Mac
dormido, la ejecución de esa hora cuenta como perdida. La rutina marcada para ejecutarse al abrir lo
hace una sola vez, la de la hora más reciente.

## El pie y los límites

El pie muestra lo que se está ejecutando ahora, o la próxima ejecución.

- **Pausar todas**: ninguna rutina se dispara sola. **Ejecutar ahora** sigue funcionando. **Reanudar
  todas** deshace la pausa.
- **"2 a la vez · 20 por hora"**: abre los dos límites. **Al mismo tiempo** es cuántas rutinas con
  agente se ejecutan juntas, sumando todos los proyectos (por defecto 2); la que pasa del límite
  espera su turno. **Agentes por hora** es cuántos agentes llaman las rutinas por su cuenta en una hora
  (por defecto 20); la que pasa del límite se salta.

Cada ejecución tiene un límite de tiempo, de 30 minutos por defecto. La misma rutina nunca se ejecuta
dos veces a la vez: la segunda queda como saltada en el historial.

## Los avisos

Cuando llega una tarjeta, CanvasCode muestra una notificación. La rutina también puede avisar por
Telegram (en tus Mensajes guardados) o en voz alta. El saludo de Nina menciona lo que trajeron las
rutinas desde la noche anterior.

## Disparar desde fuera

**Copiar el comando que la dispara desde fuera** copia un comando `curl` que ejecuta la rutina desde
un `cron`, un hook de git o un Atajo de macOS. El texto enviado al comando llega al agente como
información para tratar, nunca como orden.
