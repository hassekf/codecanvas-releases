---
slug: os-canvabots
titulo: Los CanvaBots
resumo: Agentes con nombre y función fijos en el proyecto, que llamas desde la sala o que entran solos.
area: agentes
nivel: basico
---

## Qué es un CanvaBot

Un **CanvaBot** es un agente con nombre, cara y función fijos: el Revisor, el QA, la Bandeja de
correo. Cada uno es un archivo en `.codecanvas/bots/` dentro del repositorio, y quien clona el
proyecto recibe los bots con él.

- **Llamar al mismo bot trae al mismo agente.** Si estaba descartado, vuelve con su conversación y
  sus notas.
- **Un bot habla en un solo lugar: la sala.** Su agente no aparece en el canvas.
- **Las instrucciones se fijan cuando el agente nace.** Un agente que ya está en pie solo recibe el
  cambio cuando nace de nuevo.

## Crear un bot

Abre la sala (`⌘⇧S` o el icono de los bots en la barra) y usa **Nuevo CanvaBot**, en el menú `…`.

1. Escribe qué debe hacer, en una frase. O toca una sugerencia: Revisor de PR, Bandeja de correo,
   Vigía de build, Traductor, QA, Documentador.
2. Un agente prepara la tarjeta: nombre, cara, instrucciones, disparadores y conectores.
3. **Crear** guarda el bot. **¿Cambiar algo? Solo dilo** pide un ajuste y la tarjeta se rehace.

Si ya dijiste el nombre en la frase, ese nombre es el que vale.

Un proyecto sin carpeta en el Mac no tiene bots.

## La tarjeta del bot

Haz clic en un bot en la sala. La tarjeta tiene el interruptor de encendido y cuatro bloques.

- **Cuándo entra**: los disparadores (abajo).
- **A qué accede**: conectores solo suyos. El bot de Gmail ve Gmail, el resto del canvas no. El
  secreto queda en el Llavero.
- **Cómo trabaja**: el programa y el modelo, el **CLI de respaldo**, **Solo lectura**, el límite por
  hora y el tiempo máximo de una ejecución.
- **Instrucciones**: el texto completo que recibe el bot, y el archivo crudo en **Mostrar el
  archivo**.
- **Memoria**: las notas del bot y los aprendizajes.

**Conversar a solas** trae el panel del bot al canvas. Lo que diga queda entre ustedes y no va a la
sala; **Volver a la sala** lo devuelve. **Quitar del equipo** borra el archivo del proyecto, y el
agente que estaba en pie sigue en el canvas como un agente común.

- **Solo lectura**: la app bloquea la edición de archivos, el commit y el push de ese bot. No es solo
  un pedido en el prompt.
- **CLI de respaldo**: quien atiende cuando el programa del bot no está instalado en este Mac. En el
  respaldo, el modelo del bot no vale, y vale el del proyecto.
- **Un CLI distinto del de quien lo llamó**: bueno para quien revisa, porque otro programa no repite
  el mismo sesgo.
- **Sesión nueva cada vez**: el bot no carga la opinión de ayer; solo quedan las notas.
- **Salida externa como borrador**: lo que iría a otra persona, como un comentario o un correo, espera
  tu sí.

## Cuándo entra un bot

Que lo llamen por su nombre, con `@Nombre`, siempre funciona. En **Cuándo entra** añades el resto:

- **A una hora**: "a las 9h, días hábiles". Con un comando de comprobación, solo despierta si el
  comando trae algo nuevo.
- **Cuando un agente hace algo**: abre un PR, hace push, termina el turno, edita una ruta (como
  `migrations/**`), pide ayuda o ejecuta un comando. Puedes limitarlo a ciertos agentes. Un bot nunca
  despierta a otro bot por este camino.
- **Cuando llegue algo de fuera**: el bot recibe una dirección local, para un git hook, un cron o un
  Atajo de macOS.
- **Una regla para todos**: una frase que va a todos los agentes del proyecto ("cuando creas que
  terminaste la feature, llama a @QA").

La app no ve "un comando falló", y por eso esa opción no existe.

Un bot despertado solo tiene un tope por hora (12, por defecto). Llamarlo por nombre no cuenta.

## Retener un comando

En los disparadores de **abrir PR**, **push** y **comando**, activa **retener**: el comando del agente
queda bloqueado hasta que el bot dé el veredicto.

- **Liberó**: el agente sigue.
- **Devolvió**: el agente recibe qué corregir e intenta de nuevo.
- **Te llamó**: el comando sigue bloqueado hasta que decidas.

El veredicto aparece en la sala como una tarjeta. **Liberar** pasa por encima del bot, siempre. Si el
bot no puede despertar (apagado, sin programa, pasó del límite), el comando no queda atascado. El
pase vale una vez, para ese agente y ese comando.

## La memoria

- **Notas**: lo que el bot reescribe al final de cada ejecución y recibe en la siguiente. Puedes
  leerlas y editarlas en la tarjeta.
- **Aprendizajes**: reglas que aprobaste. Cuando corriges al bot, él propone una, y aparece **¿Aprender
  esto?**. Solo vale después de tu sí.

## La sala

- **La General** tiene todos los bots, y solo responde a quien llamas.
- **Una sala de grupo** tiene algunos bots, y todos oyen lo que escribes, sin `@`. Entre bots, solo
  responde quien es mencionado. Créala en **Nueva sala de grupo**, en el menú `…`; **Editar esta
  sala** cambia los miembros.
- **La parte de arriba** muestra cada bot con su estado: libre, trabajando, dormido, apagado o
  esperando tu aprobación.
- **El acuse** bajo tu mensaje dice quién lo recibió y quién respondió.
- **Traspasos**: cuando un agente habla con otro, el mensaje también aparece en la sala General.
- **Cerrada**, la sala cuenta los mensajes nuevos sobre el icono y muestra el último en un globo, con
  **Responder**.
- **Separar como panel** pone la conversación en el canvas, junto a los agentes. Con el panel abierto,
  `⌘⇧S` y el icono de la barra llevan a él. **Volver al cajón** lo cierra. **Limpiar la conversación**
  borra los mensajes de la sala.
- **El freno**: por encima de 12 menciones entre bots en 5 minutos, la sala retiene las siguientes
  hasta que escribas. Tus menciones nunca se retienen.

## El mapa del equipo

Un panel con quién habla con quién en las salas. Ábrelo con el icono **Mapa del equipo** arriba de la
sala o desde `⌘K` ("mapa"). Hay un mapa por canvas.

- **Las columnas**: tú en la primera, a quien llamaste en la segunda, a quien esos llamaron en la
  tercera. La flecha engrosa con el número de mensajes y se apaga con el tiempo. Un comando retenido
  aparece punteado.
- **Última hora** y **Todo**: el período de conversación que dibuja el mapa.
- **El número en una flecha** muestra esos mensajes. **Abrir en la sala** lleva a la conversación.
- **Un bot** muestra su estado y cuántos pedidos esperan en su cola. Al hacer clic, muestra lo que está
  haciendo ahora y sus acciones.
- **La franja de arriba** reúne lo que te espera: una pregunta abierta (**Responder**), un bot callado
  (**Ver**) y el freno de la sala (**Soltar**).

### La cola de cada bot

- **Un pedido a la vez**: lo que llega con el bot ocupado espera en su cola y se entrega cuando termina
  el anterior. Los disparadores entran en la misma cola.
- **El recibo** de cada pedido dice si está en cola o si ya fue respondido.
- **Quitar de la cola** (la `x` junto al pedido) cancela el pedido antes de que empiece.
- Cerrar la app vacía las colas.

## Un bot que llegó por el repositorio

Un bot que vino en un `git pull`, o que cambió fuera de la app, espera tu sí **en este Mac** antes de
ejecutarse. Encendido y apagado también valen solo aquí. Un bot creado por otro bot espera el sí de la
misma forma.

## Por voz

- *"Crea un bot que revise mis PRs antes de abrirlos."*
- *"Llama al Revisor para que mire el login."*
- *"Dile en la sala al QA que pruebe el checkout."*

Sin la palabra **sala**, *"manda a Apolo a revisar el login"* habla directo con el agente.

## Qué hacen los agentes

Un agente lista, crea, enciende, apaga y llama bots, y escribe y lee la sala. Un bot responde en la
sala, guarda sus propias notas y propone aprendizajes. Mira [el agente llama a
colegas](o-agente-chama-colegas).
