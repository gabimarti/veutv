# Manual para quien configura VeuTV

Este manual es para la persona que prepara la aplicación: un familiar o una persona
cuidadora. Quien ve la televisión no necesita entrar nunca en la configuración.

## 1. Entrar en la configuración

1. En la pantalla de canales, **mantenga pulsado** el botón «Configuración» unos 2
   segundos. Mientras lo mantiene, el botón se va rellenando. Un toque normal no hace nada.
2. Aparece la frase «Para entrar en la configuración, pulse el número N» con tres números.
   Pulse el número que se pide. Si se equivoca, aparece otra pregunta; si se equivoca tres
   veces seguidas, se vuelve a los canales.

Esto no es una contraseña: solo evita que se entre por accidente.

<p>
  <img src="img/tablet-confirmacion-v.png" alt="Pregunta para entrar en la configuración: «Para entrar en la configuración, pulse el número N», con tres botones de colores con números y el botón Volver." width="320">
</p>

> Las capturas de este manual son de una configuración de ejemplo en una tablet, con
> cuatro canales públicos y sin logotipos.

## 2. La lista de canales

- Arriba, «Volver a los canales» regresa a la pantalla principal.
- Cada canal aparece como un botón con su color. **Tóquelo para cambiarlo.**
- Junto a cada canal (debajo, en un teléfono), las **flechas** lo suben o lo bajan una
  posición y la **papelera** lo elimina, después de preguntar. El orden de esta lista es el
  orden de los botones en la pantalla principal (de izquierda a derecha y de arriba abajo).
- «Buscar» (en el catálogo) y «Añadir» (a mano) añaden un canal (ver los apartados 3 y 4).
  Se pueden tener hasta **12 canales**; se recomiendan al menos 3. Con 12, para añadir otro
  hay que eliminar uno.
- Después, el **idioma**: «Castellano» o «Català». El elegido aparece marcado.
- Al final, **Catálogo**: si se muestran u ocultan (por defecto) los canales del catálogo
  que no se pueden ver en VeuTV.

<p>
  <img src="img/tablet-configuracion-v.png" alt="Configuración: el botón Volver a los canales, el título Canales: 4 de 12, la lista de canales con flechas y papelera, los botones Buscar y Añadir y el apartado Idioma." width="320">
</p>

## 3. Añadir un canal desde el catálogo

1. Pulse «Buscar». La primera vez se descarga la lista de canales de
   [TDTChannels](https://www.tdtchannels.com/), que tarda unos segundos, y se guarda una
   copia en el dispositivo. Las veces siguientes se usa esa copia, también sin internet;
   se indica de qué día es.
2. Escriba parte del nombre en «Buscar un canal» (no hace falta poner tildes) o desplácese
   por la lista. También se puede buscar por zona, por ejemplo «Cataluña».
3. Toque el canal. Se abre el formulario ya relleno: revíselo, elija la posición y el
   color, pulse «Probar el canal» y después «Añadir». El canal no se añade hasta pulsar
   «Añadir».

<p>
  <img src="img/tablet-catalogo-v.png" alt="Catálogo de canales: la fecha de la copia, el botón Buscar actualizaciones, el desplegable Categoría o zona, el campo Buscar un canal y la lista de canales; los que ya están añadidos aparecen en verde claro." width="320">
  <img src="img/tablet-formulario-v.png" alt="Formulario de un canal nuevo, relleno desde el catálogo: nombre, dirección de la emisión, direcciones alternativas, logotipo, posición, color y el botón Probar el canal." width="320">
</p>

**Buscar actualizaciones** comprueba si TDTChannels ha cambiado la lista (canales nuevos o
direcciones nuevas) y, solo si es así, descarga la nueva y dice cuántos canales nuevos
hay. Los canales que ya tiene añadidos no cambian.

Para acotar la lista, elija una **categoría o zona** en el desplegable (por ejemplo
«Generalistas», «Informativos» o «Cataluña»); entre paréntesis, cuántos canales tiene.

En la lista:

- Los canales que ya tiene aparecen en **verde claro** con «Ya está en sus canales»; se
  pueden añadir igualmente. Los demás, en gris oscuro.
- «No se puede ver en VeuTV»: el canal no tiene ninguna emisión que la aplicación pueda
  reproducir (por ejemplo, solo está en YouTube o no emite por internet). Estos canales
  solo aparecen si se ha elegido «Mostrar» en el apartado «Catálogo» de la configuración, y
  no se pueden elegir.
- Los avisos de zona («solo funciona desde Cataluña» o «desde España») significan que
  alguna dirección solo se ve desde esa zona. Si el dispositivo está fuera, use otra
  dirección del canal o pruébelo antes de guardarlo.

Algunas emisiones solo funcionan si la aplicación se identifica de una forma concreta (una
cabecera `User-Agent`). Cuando el catálogo lo indica, VeuTV lo configura solo al añadir el
canal.

Si el catálogo no se puede descargar (la primera vez, sin internet), pulse «Reintentar» o
«Añadir a mano».

## 4. Añadir a mano o cambiar un canal

El formulario tiene estos campos:

| Campo | Obligatorio | Qué poner |
|---|---|---|
| Nombre | Sí | El nombre que verá la persona, corto y claro (máximo 40 caracteres). |
| Dirección de la emisión | Sí | La dirección HLS del canal; empieza por `https://` o `http://` y suele acabar en `.m3u8`. |
| Dirección alternativa 1 y 2 | No | Otras direcciones del mismo canal. Si la principal falla, «Reintentar» prueba la siguiente. |
| Dirección del logotipo | No | Una imagen PNG, JPEG o WebP. Se descarga al guardar y se guarda en el dispositivo. |
| Posición en la lista | Sí | Dónde aparece el botón. Al añadir, se propone el final. Si elige una posición ocupada, ese canal y los siguientes bajan una posición. |
| Color | Sí | Uno de los 12 colores, en una lista desplegable. Junto a cada color se indica qué canal lo usa: conviene que cada canal tenga uno distinto. |

- **Probar el canal** abre la reproducción tal como la verá la persona usuaria. Al pulsar
  «Salir» (o Atrás) vuelve al formulario con todo lo escrito.
- **Añadir** (o **Guardar**, si el canal ya existía) lo guarda y vuelve a la lista. Mientras
  falte el nombre o la dirección, o haya una dirección no válida, el botón aparece en gris
  y no hace nada; encima se indica qué falta. «Probar el canal» funciona en cuanto hay una
  dirección válida.
- **Cancelar** sale sin guardar; si ha cambiado algo, pregunta antes.
- **Eliminar el canal** (solo en un canal ya guardado) pide confirmación.

Si el logotipo no se puede descargar, el canal se guarda igualmente y se avisa. La
aplicación vuelve a intentarlo cada vez que se abre.

> **Importante:** VeuTV no comprueba si una dirección es legítima. Añada solo emisiones
> públicas de las propias cadenas o que tenga derecho a ver.

## 5. Uso diario (para explicárselo a la persona usuaria)

El [manual de uso](MANUAL-USO.md) lo explica con capturas y se puede imprimir. En resumen:

- Al abrir la aplicación aparecen los canales. **Un toque** en un canal lo pone.
- Mientras se ve un canal:
  - «Silenciar» quita el sonido y el botón pasa a decir «Activar sonido»;
  - «+» y «−» suben y bajan el volumen; también los botones de volumen del dispositivo;
  - «Salir» vuelve a los canales. El botón Atrás del dispositivo hace lo mismo.
- Si un canal no se puede ver, aparece «No se puede ver este canal» y el botón
  «Reintentar».
- Para cerrar la aplicación, mantenga pulsado «Salir» en la pantalla de canales (1
  segundo).
- El botón **«Ayuda»** (con un interrogante) muestra este resumen en la propia aplicación,
  con frases cortas y letra grande.

## 6. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| «No se puede ver este canal» | Compruebe la conexión a internet. Pruebe el canal desde la configuración. Algunas emisiones solo se ven desde una zona geográfica o han cambiado de dirección: busque la dirección actual en la web oficial de la cadena. |
| El canal no tiene logotipo | Revise la dirección del logotipo. Debe ser una imagen PNG, JPEG o WebP (no SVG) de menos de 1 MB. |
| Los textos salen en otro idioma | Elija el idioma en la configuración. En Android 13 o superior también se puede elegir en los ajustes de Android, en el apartado de idioma de la aplicación. |
| La pantalla de canales no gira | Respeta el bloqueo de rotación de Android: desactívelo si quiere usarla en horizontal. La reproducción gira siempre. |
