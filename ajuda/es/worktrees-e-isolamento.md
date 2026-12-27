---
slug: worktrees-e-isolamento
titulo: Cada agente en su copia
resumo: El aislamiento por worktree, el texto que instruye a los agentes, la barra de trabajos y la entrega de lo que quedó listo.
area: agentes
nivel: avancado
---

## El aislamiento

En **Ajustes → Agentes → Aislamiento por worktree**, activado de forma predeterminada.

- **Aislamiento por worktree**: instruye a cada agente a crear su propio worktree del repositorio y a
  hacer commit en su propia rama antes de escribir cualquier archivo. Desactivado, todos los agentes
  escriben en el mismo directorio.
- **La instrucción vale para los próximos agentes.** Entra en el prompt de sistema al nacer el
  proceso, y ningún agente que ya esté en pie cambia de comportamiento cuando guardas.
- **Es una instrucción, no una traba de la app.** Un agente decide seguirla, y el protocolo se salta
  el worktree en las tareas de solo lectura y en los proyectos sin repositorio Git.

## El texto que leen los agentes

- **Personalizar instrucciones…**: abre el editor del protocolo, justo debajo del
  interruptor. Una vez editado, el botón pasa a decir **Editar instrucciones…**.
- **{nome}**: el marcador que se convierte en el identificador de cada agente, y por lo tanto en su
  rama y su carpeta. Sin él, el editor avisa y aun así permite guardar, y los agentes se
  disputan la misma rama.
- **Restaurar predeterminado**: repone el texto de fábrica en el editor, y queda no disponible cuando
  lo que hay ahí ya es el predeterminado.
- **Concluir** con el texto vacío, o idéntico al predeterminado, deshace la personalización: el
  proyecto vuelve a seguir el texto predeterminado en lugar de guardar una copia de él.

Cada proyecto puede discrepar del ajuste de la app, en **Editar el proyecto → Agentes → Aislamiento
por worktree**:

- **Seguir el ajuste global**, **Activado en este proyecto** o **Desactivado en este proyecto**.
- **Instrucciones propias de este proyecto**: aparece con el aislamiento activado y sustituye el
  texto global solo en este canvas.

## La barra de trabajos

`⌘⇧F` abre y cierra la barra de la izquierda. La tecla se cambia en Ajustes → Atajos.

- **Arriba en la lista** está lo que te necesita: una pregunta del agente, un permiso, una PR lista o un
  problema que no resolvió. El botón de cada tarjeta es el próximo paso.
- **Debajo de la línea** está lo que avanza solo, con una palabra sobre el momento: *trabajando*, *espera
  las pruebas*, *comprobaciones 5 de 8*, *espera al equipo*.
- **Espera las pruebas**, **espera la compilación** y similares: el agente terminó su turno, pero dejó
  algo en ejecución y vuelve cuando acabe. Mientras tanto su trabajo no se integra. Solo Claude Code
  informa qué quedó en ejecución.
- **Hacer clic en un trabajo** abre su detalle.
- **El botón junto a los tres puntos** alterna entre una sola lista y un bloque por área de trabajo.
- **El menú de los tres puntos** ancla la barra al lateral, relee el repositorio desde cero y limpia las
  carpetas de los trabajos ya entregados.
- **El menú contextual de un trabajo** lleva hasta el agente o llama a uno, copia el nombre de la rama y
  la ruta del worktree, y abre la carpeta en el Finder.

Al final de la lista, plegados: **Mismo archivo en dos trabajos**, **Tus PR sin agente**, **Parados** y
**Entregados hoy**. En un repositorio grande entran las ramas con worktree y las más recientes; la barra
dice cuántas quedaron fuera.

## Lo que muestra el detalle

- **Lo que se comprobó**, punto por punto: el agente, las comprobaciones, la revisión, los comentarios y
  los conflictos, con el tiempo desde la última consulta a GitHub.
- **Hacer merge**: solo aparece cuando todos los puntos están bien. Una comprobación opcional que falló
  aparece en la lista y no lo impide. Al hacer clic, la app consulta GitHub de nuevo; si entró otro
  commit, no hace el merge y te pide que lo revises.
- **Ver qué cambió** abre la revisión de los archivos, y **Abrir la PR** abre su página en el canvas.

## PR sin agente

**Tus PR sin agente** lista las PR que abriste en este proyecto y en las que nadie está trabajando,
aunque la rama no exista en este ordenador.

**Llamar a un agente** abre un agente responsable de esa PR. Lee en qué punto está, sigue con lo que
falta y pregunta cuando la decisión es tuya. La flecha de al
lado entrega la PR a un agente que ya está abierto.

Al abrir una PR en la barra, el comienzo de la descripción aparece debajo del título. **Leer la
descripción** muestra el texto completo.


## Lo que la barra lista

En **Ajustes → Interfaz → Barra de trabajos**.

- **Separar por área de trabajo**: lo mismo que el botón de arriba de la barra.
- **Mostrar mis PR sin agente**, activado.
- **Mostrar ramas sin worktree**, activado: en Parados aparecen también las ramas cuya carpeta ya fue
  eliminada.
- **Mostrar todo lo entregado**, desactivado: solo quedan en la lista los de hoy.
- **Ocultar las pestañas de área cuando esté anclada**, desactivado: las pestañas de arriba
  desaparecen y la barra pasa a cambiar de área, renombrar y crear. Solo vale con la barra anclada y
  separada por área.
- **Agrupar los agentes en pestañas**: en un área con más de un agente, comparten un panel con
  pestañas arriba. El menú contextual de cada área puede decidir por su cuenta.

## Entregar un trabajo sin PR

Cuando el agente terminó y aún no hay PR, la tarjeta dice *Terminó, falta entregar*.

- **El botón no integra nada**: manda un mensaje al agente que está dentro de ese worktree.
- **El detalle** dice el destino y permite cambiar el modo: merge, pull request o solo avisar. La
  elección vale para ese destino y queda guardada.

En **Ajustes → Interfaz**:

- **Cómo entregar un trabajo listo**: el modo predeterminado de todos los destinos de todos los
  proyectos. Deducir de cada destino mira cómo entró el trabajo en esa rama antes y sugiere lo mismo.
- **Editar el mensaje…**: reescribe el texto que envía el botón. Los tres marcadores se convierten en
  el nombre de la rama, el destino y el verbo del modo elegido, y sin el marcador de la acción el
  mensaje no dice qué hacer.

## Limpiar lo que ya terminó

La carpeta de un trabajo entregado sigue en el disco. **Limpiar la carpeta y la rama…**, en el menú
contextual, borra las dos y antes dice qué se pierde. El menú de los tres puntos limpia de una vez las que
no pierden nada.

El canvas nunca fuerza: un trabajo con archivos sin commit, o que no llegó a la base, no se borra, y el
motivo aparece en pantalla.

## La limpieza cada tanto

En **Ajustes → Agentes → Limpiar worktrees parados**, activado por defecto, preguntando antes. La app
busca en todos los proyectos los worktrees que los agentes dejaron atrás, y solo muestra la lista
cuando hay algo que limpiar.

- **Frecuencia**: todos los días, o cada 3, 7, 14 o 30 días. Viene en 7, y la primera búsqueda ocurre
  justo después de activarlo.
- **Cómo limpiar**: **Preguntar antes** muestra la lista y solo limpia lo que confirmes. **Sin
  preguntar, solo los seguros** limpia solo los seguros y avisa cuántos salieron.
- **Análisis manual → Buscar ahora**: busca en el momento y muestra la lista, incluso con la limpieza desactivada.

Nunca entran en la lista el worktree principal, los bloqueados, los que creaste a mano (solo entran
los de rama `agente/…`), los que tienen un panel de agente abierto en cualquier proyecto y los que
alguien tocó en las últimas 24 horas.

En la lista:

- **Seguros** vienen marcados: no hay archivos sin commit, y los commits están en otra rama, en un
  remoto o en una etiqueta.
- **Con trabajo sin integrar** vienen desmarcados, cada uno diciendo lo que tiene: los commits que
  solo existen ahí, el último de ellos, los archivos sin commit y el asunto del agente. Antes de borrar
  uno de ellos, la app guarda una copia de todo en el propio repositorio, en
  `refs/codecanvas/guardadas/`. Para recuperarlo: `git branch recuperada <copia>`.
- **El tamaño** de cada uno aparece a la derecha, sumando su carpeta de compilación de Xcode, y el
  pie de la lista dice cuánto liberan los marcados.
- **Limpiar** borra la carpeta, la rama y la carpeta de compilación de Xcode de ese worktree, cuando
  la hay. Lo que git rechace queda como está, y el motivo aparece al final.
- **Configurar la limpieza**, en el pie de la lista, abre este ajuste.

## Cuando varios terminan a la vez

Un agente que acaba de integrar puede pasar el turno al siguiente de la fila, y el siguiente recibe
en su panel el aviso de que llegó su turno. Esto solo alcanza a agentes vivos de este canvas: quien
fue despedido o está en otro canvas no es despertado.

## Configurado en otra pantalla

- Las áreas de trabajo que son las secciones de la barra: [áreas de trabajo](areas-de-trabalho).
- El estado de cada agente: [saber qué están haciendo](saber-o-que-fazem).
- El repositorio en el canvas: [el agente y el repositorio](o-agente-e-o-git).
