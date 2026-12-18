# Manual para quien configura VeuTV

*[Versió en català](ca/MANUAL-CUIDADOR.md)*

Este manual es para ti si preparas la aplicación para otra persona: un familiar o alguien a
quien cuidas. Quien ve la televisión no necesita entrar nunca en la configuración.

## 1. Entrar en la configuración

1. En la pantalla de canales, **mantén pulsado** el botón «Configuración» medio segundo (se
   puede cambiar, mira el apartado 6). Mientras lo mantienes, el botón se va rellenando. Un
   toque normal no hace nada.
2. Aparece la frase «Para entrar en la configuración, pulse el número N» con tres números.
   Pulsa el número que se pide. Si te equivocas, aparece otra pregunta; si te equivocas tres
   veces seguidas, se vuelve a los canales. Esta pregunta se puede desactivar (apartado 6).
3. Elige la parte que quieres cambiar: **Canales**, **Programas grabados** (apartado 5),
   **Funcionamiento** o **Idioma y catálogo**. **Acerca de** muestra la versión de la aplicación (con su número de
   compilación), el contacto y el enlace para apoyar el proyecto en Ko-fi; está aquí y no
   en la ayuda para que la persona usuaria no salga de la aplicación por accidente. «Volver
   a los canales» regresa a la pantalla principal.

La pregunta no es una contraseña: solo evita que se entre por accidente.

<p>
  <img src="img/tablet-confirmacion-v.png" alt="Pregunta para entrar en la configuración: «Para entrar en la configuración, pulse el número N», con tres botones de colores con números y el botón Volver." width="320">
  <img src="img/tablet-configuracion-v.png" alt="Configuración: el botón Volver a los canales y los botones Canales, Programas grabados, Funcionamiento, Idioma y catálogo y Acerca de." width="320">
  <img src="img/tablet-acerca-v.png" alt="Acerca de: la versión y el número de compilación, una frase sobre VeuTV, el autor, el contacto y los botones Escribir un correo, Página del autor e Invítame a un café en Ko-fi." width="320">
</p>

> Las capturas de este manual son de una configuración de ejemplo en una tablet, con
> cuatro canales públicos y sin logotipos.

## 2. La lista de canales

En **Canales**:

- Arriba, «Volver» regresa a la elección de la parte de la configuración.
- Cada canal aparece como un botón con su color. **Tócalo para cambiarlo.**
- Junto a cada canal (debajo, en un teléfono), las **flechas** lo suben o lo bajan una
  posición y la **papelera** lo elimina, después de preguntar. El orden de esta lista es el
  orden de los botones en la pantalla principal (de izquierda a derecha y de arriba abajo).
- «Buscar» (en el catálogo) y «Añadir» (a mano) añaden un canal (mira los apartados 3 y 4).
  Puedes tener hasta **12 canales**; te recomiendo al menos 3. Con 12, para añadir otro
  tienes que eliminar uno.

En **Idioma y catálogo**:

- El **idioma**: «Castellano» o «Català». El elegido aparece marcado.
- **Catálogo**: si se muestran u ocultan (por defecto) los canales del catálogo que no se
  pueden ver en VeuTV.

<p>
  <img src="img/tablet-config-canales-v.png" alt="Canales de la configuración: el botón Volver, el título Canales: 4 de 12, la lista de canales con flechas y papelera, y los botones Buscar y Añadir." width="320">
</p>

## 3. Añadir un canal desde el catálogo

1. Pulsa «Buscar». La primera vez se descarga la lista de canales de
   [TDTChannels](https://www.tdtchannels.com/), que tarda unos segundos, y se guarda una
   copia en el dispositivo. Las veces siguientes se usa esa copia, también sin internet;
   se indica de qué día es.
2. Escribe parte del nombre en «Buscar un canal» (no hace falta poner tildes) o desplázate
   por la lista. También puedes buscar por zona, por ejemplo «Cataluña».
3. Toca el canal. Se abre el formulario ya relleno: revísalo, elige la posición y el color,
   pulsa «Probar el canal» y después «Añadir». El canal no se añade hasta que pulsas
   «Añadir».

<p>
  <img src="img/tablet-catalogo-v.png" alt="Catálogo de canales: la fecha de la copia, el botón Buscar actualizaciones, el desplegable Categoría o zona, el campo Buscar un canal y la lista de canales; los que ya están añadidos aparecen en verde claro." width="320">
  <img src="img/tablet-formulario-v.png" alt="Formulario de un canal nuevo, relleno desde el catálogo: nombre, dirección de la emisión, direcciones alternativas, logotipo, posición, color e identificación del reproductor." width="320">
</p>

**Buscar actualizaciones** comprueba si TDTChannels ha cambiado la lista (canales nuevos o
direcciones nuevas) y, solo si es así, descarga la nueva y dice cuántos canales nuevos
hay. Los canales que ya tienes añadidos no cambian.

Para acotar la lista, elige una **categoría o zona** en el desplegable (por ejemplo
«Generalistas», «Informativos» o «Cataluña»); entre paréntesis, cuántos canales tiene.

En la lista:

- Los canales que ya tienes aparecen en **verde claro** con «Ya está en sus canales»; puedes
  añadirlos igualmente. Los demás, en gris oscuro.
- «No se puede ver en VeuTV»: el canal no tiene ninguna emisión que la aplicación pueda
  reproducir (por ejemplo, solo está en YouTube o no emite por internet). Estos canales
  solo aparecen si has elegido «Mostrar» en el apartado «Catálogo» de la configuración, y
  no se pueden elegir.
- Los avisos de zona («solo funciona desde Cataluña» o «desde España») significan que
  alguna dirección solo se ve desde esa zona. Si el dispositivo está fuera, usa otra
  dirección del canal o pruébalo antes de guardarlo.

Algunas emisiones solo funcionan si la aplicación se identifica de una forma concreta (una
cabecera `User-Agent`). Cuando el catálogo lo indica, VeuTV lo configura solo al añadir el
canal.

Si el catálogo no se puede descargar (la primera vez, sin internet), pulsa «Reintentar» o
«Añadir a mano».

## 4. Añadir a mano o cambiar un canal

El formulario tiene estos campos:

| Campo | Obligatorio | Qué poner |
|---|---|---|
| Nombre | Sí | El nombre que verá la persona, corto y claro (máximo 40 caracteres). |
| Dirección de la emisión | Sí | La dirección HLS del canal; empieza por `https://` o `http://` y suele acabar en `.m3u8`. |
| Dirección alternativa 1 y 2 | No | Otras direcciones del mismo canal. Si la principal falla, «Reintentar» prueba la siguiente. |
| Dirección del logotipo | No | Una imagen PNG, JPEG o WebP. Se descarga al guardar y se guarda en el dispositivo. |
| Posición en la lista | Sí | Dónde aparece el botón. Al añadir, se propone el final. Si eliges una posición ocupada, ese canal y los siguientes bajan una posición. |
| Color | Sí | Uno de los 12 colores, en una lista desplegable. Junto a cada color se indica qué canal lo usa: conviene que cada canal tenga uno distinto. |
| Identificación del reproductor (User-Agent) | No | Solo si la emisión no se ve sin ella. «Ninguna» (la normal), «Navegador Chrome en Windows», «Chrome con Chromecast» (las dos que usa TDTChannels) u «Otra», para escribirla. Si la cambias, se aplica a todas las direcciones del canal. Los canales del catálogo ya la traen puesta. |

- **Probar el canal** abre la reproducción tal como la verá la persona usuaria. Al pulsar
  «Salir» (o Atrás) vuelves al formulario con todo lo escrito.
- **Añadir** (o **Guardar**, si el canal ya existía) lo guarda y vuelve a la lista. Mientras
  falte el nombre o la dirección, o haya una dirección no válida, el botón aparece en gris
  y no hace nada; encima se indica qué falta. «Probar el canal» funciona en cuanto hay una
  dirección válida.
- **Cancelar** sale sin guardar; si has cambiado algo, pregunta antes.
- **Eliminar el canal** (solo en un canal ya guardado) pide confirmación.

Si el logotipo no se puede descargar, el canal se guarda igualmente y se avisa. La
aplicación vuelve a intentarlo cada vez que se abre.

> **Importante:** VeuTV no comprueba si una dirección es legítima. Añade solo emisiones
> públicas de las propias cadenas o que tengas derecho a ver.

## 5. Programas grabados

Además de los canales en directo, VeuTV puede mostrar **programas completos que las propias
cadenas publican en YouTube** en listas de reproducción (por ejemplo, todos los episodios de
un concurso). Se configuran en **Programas grabados**, igual que los canales:

- Puedes tener hasta **10 programas**. La lista funciona como la de canales: un toque en un
  programa para cambiarlo, flechas para moverlo y papelera para eliminarlo.
- «Buscar» muestra un catálogo de programas de canales oficiales de las cadenas, incluido en
  la aplicación. Su botón **Buscar actualizaciones** comprueba si he publicado en la web de
  VeuTV una lista más nueva (programas o episodios nuevos) y, si es así, la descarga y dice
  cuántos programas nuevos hay. Solo se conecta cuando lo pulsas. Si no hay conexión o la
  lista no es válida, sigue la que había.
- «Añadir» pide el **enlace de la lista de YouTube**: en YouTube, abre la lista de
  reproducción del programa y copia su enlace con «Compartir». Debe contener «list=». Como en
  los canales, eliges el nombre, el color y la posición.
- «Probar el programa» lo reproduce sin guardarlo.
- Con algún programa añadido, en la pantalla principal aparece el botón **Grabados**, después
  de los canales.

**Aviso de YouTube.** La primera vez que añades un programa aparece la pantalla «Programas
grabados y YouTube». Explica que los programas se ven con el reproductor oficial de YouTube
y que Google recibe datos del reproductor (como la dirección IP y qué vídeo se ve), y tiene
enlaces a las condiciones de YouTube, a la privacidad de Google y a la de VeuTV. Para
seguir, toca **Acepto**. Solo se pregunta una vez.

Al verlos:

- VeuTV recuerda por dónde va cada programa y sigue donde se dejó.
- Al acabar un episodio empieza el siguiente. «Anterior» y «Siguiente» cambian de episodio.
- Los botones «− 1 min», «Inicio» y «+ 1 min» se activan en Funcionamiento (apartado 6).
- YouTube puede mostrar anuncios, y VeuTV no los puede saltar.

> **Importante:** VeuTV no comprueba quién publica la lista. Añade solo listas de los
> canales oficiales de las cadenas.

## 6. Funcionamiento

Ajustes para adaptar la aplicación a la persona que la usa. Cada cambio se guarda al
momento; no hace falta pulsar «Guardar».

<p>
  <img src="img/tablet-funcionamiento-v.png" alt="Funcionamiento: la pregunta Pedir un número para entrar en la configuración con Sí y No, los tiempos de Configuración, Salir y Ayuda con los botones menos y más, y el apartado Reproducción." width="320">
</p>

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| Pedir un número para entrar en la configuración | Sí | Con «No», tras mantener pulsado «Configuración» se entra directamente. |
| Tiempo para mantener pulsado «Configuración» | 0,5 segundos | De 0,5 a 5 segundos, en pasos de una décima, con «−» y «+». Si los mantienes pulsados, el valor avanza solo. |
| Tiempo para mantener pulsado «Salir» (cerrar la aplicación) | 0,5 segundos | Igual que el anterior. |
| Tiempo para mantener pulsado «Ayuda» | Medio segundo | Igual que el anterior. Evita que un toque sin querer abra la ayuda. |
| Mostrar el volumen en grande al subirlo o bajarlo | Sí | Al cambiar el volumen (con «−» y «+» o con los botones del aparato) aparece unos segundos el nivel en porcentaje, sobre la imagen. Si la aplicación ya estaba instalada antes, conserva el valor que tenía. |
| Reforzar el volumen de los canales | No | Para los canales que se oyen bajos con el volumen del aparato al máximo: «Un poco» o «Mucho». Con «Mucho», en algunos canales el sonido puede distorsionarse. No cambia los programas grabados. |
| En los programas grabados, botones para retroceder o avanzar 1 minuto y volver al inicio | No | Añade «− 1 min», «Inicio» y «+ 1 min» debajo de la imagen. Vienen desactivados para que la pantalla tenga menos botones. |
| Mostrar el programa que se emite al poner un canal | Sí | Al empezar a verse la imagen, aparecen unos segundos abajo el título del programa y su horario. Usa la guía de programación de TDTChannels, que se descarga como mucho una vez al día. Solo funciona con canales añadidos desde el catálogo y que tengan guía. |
| En horizontal, ocultar los botones y ampliar la imagen | 10 segundos | Tiempo sin tocar la pantalla tras el que la imagen ocupa toda la pantalla: de 3 a 60 segundos, de uno en uno, o «Nunca», que deja los botones siempre a la vista. En vertical no se ocultan nunca. |
| Esquina del botón de menú | Arriba a la derecha | Dónde aparece el botón de las tres líneas que vuelve a mostrar los botones. El altavoz tachado (sin sonido) sale en la otra esquina del mismo borde. |
| Color del botón de menú | Rojo | Rojo, amarillo, verde, azul o blanco. |

Con TalkBack activado, los botones no se ocultan nunca.

La primera vez que la imagen se amplía, Android puede mostrar un aviso propio sobre la
pantalla completa («Para salir, desliza…»). Ciérralo una vez y no vuelve a salir.

La **ayuda** de la aplicación muestra los tiempos elegidos y, si la imagen se amplía, explica
el botón de menú.

## 7. Medidas contra los toques sin querer

Muchas personas mayores tocan la pantalla sin querer, con temblores o con más de un dedo.
VeuTV tiene estas protecciones:

| Protección | Cómo funciona | Se puede ajustar |
|---|---|---|
| **Mantener pulsado** «Configuración», «Salir» y «Ayuda» | Un toque normal no hace nada. Mientras se mantiene pulsado, el botón se llena de color; si se levanta el dedo antes de que se llene, no pasa nada. | Sí: el tiempo de cada botón, de 0,5 a 5 segundos (apartado 6). |
| **Pregunta del número** | Para entrar en la configuración hay que pulsar el número que se pide entre tres. Tres fallos seguidos vuelven a los canales. | Sí: se puede desactivar (apartado 6). |
| **Toques repetidos** | Después de poner un canal, salir de él, silenciar, reintentar o abrir la ayuda, durante un segundo no se tiene en cuenta ningún otro toque. Así, un temblor o un doble toque no pone un canal y lo quita con el mismo gesto. | No. |
| **Botón Atrás** | Mientras se ve un canal, hace lo mismo que «Salir»: vuelve a los canales. En la configuración vuelve a la pantalla anterior. | No. |
| **Configuración aparte** | La persona usuaria no ve ningún menú: «Acerca de», los enlaces externos y los ajustes están en la configuración. | No. |

Si a la persona le cuesta mantener pulsado un botón, reduce el tiempo. Si abre la
configuración o cierra la aplicación sin querer, auméntalo.

## 8. Uso diario (para explicárselo a la persona usuaria)

El [manual de uso](MANUAL-USO.md) lo explica con capturas y puedes imprimirlo. En resumen:

- Al abrir la aplicación aparecen los canales. **Un toque** en un canal lo pone.
- Mientras se ve un canal:
  - «Silenciar» quita el sonido y el botón pasa a decir «Activar sonido»;
  - «−» y «+» bajan y suben el volumen; también los botones de volumen del dispositivo;
  - «Salir» vuelve a los canales. El botón Atrás del dispositivo hace lo mismo.
  - En horizontal, los botones se ocultan tras un rato sin tocar la pantalla; el botón
    de menú los vuelve a mostrar (apartado 6).
- Si hay programas grabados, el botón «Grabados» abre su lista. Un toque en un programa lo
  pone donde se dejó; «Anterior» y «Siguiente» cambian de episodio.
- Si un canal no se puede ver, aparece «No se puede ver este canal» y el botón
  «Reintentar».
- Para cerrar la aplicación, hay que mantener pulsado «Salir» en la pantalla de canales (medio
  segundo, o el tiempo elegido en el apartado 6).
- El botón **«Ayuda»** (con un interrogante) muestra este resumen en la propia aplicación,
  con frases cortas y letra grande.

## 9. Gratuita y privada

- **Gratuita:** sin compras, suscripciones ni anuncios (en los programas grabados, YouTube
  puede poner los suyos). Si te resulta útil, puedes apoyar el
  proyecto desde «Acerca de», de forma voluntaria.
- **Sin cuenta:** no hace falta registrarse ni iniciar sesión.
- **Sin recoger datos:** no tiene analíticas, rastreadores ni informes automáticos de
  errores. No recibo ninguna información de cómo se usa.
- **Sin servidores propios:** los canales, los ajustes y la copia del catálogo se guardan en el
  dispositivo, y se borran de él al desinstalar la aplicación. Si tienes activada la copia de
  seguridad de Android, Google puede guardar una copia en tu cuenta para recuperarlos en otro
  dispositivo. Puedes desactivarla en los ajustes de Android.
- **Solo el permiso de internet:** no accede a la ubicación, los contactos, la cámara, el
  micrófono ni los archivos.
- Solo se conecta a los servidores de las emisiones y de los logotipos configurados, a
  TDTChannels para el catálogo y la guía de programación y, si hay programas grabados, a
  YouTube.
- **Programas grabados:** se ven con el reproductor de YouTube, y mientras tanto Google
  recibe datos del reproductor según su propia política de privacidad. Si no añades
  programas grabados, VeuTV no se conecta a YouTube.

Más detalles en la [política de privacidad](https://gabimarti.github.io/veutv/es/privacidad.html).

## 10. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| «No se puede ver este canal» | Comprueba la conexión a internet. Prueba el canal desde la configuración. Algunas emisiones solo se ven desde una zona geográfica o han cambiado de dirección: busca la dirección actual en la web oficial de la cadena. |
| El canal no tiene logotipo | Revisa la dirección del logotipo. Debe ser una imagen PNG, JPEG o WebP (no SVG) de menos de 1 MB. |
| En horizontal desaparecen los botones | Es la imagen ampliada: toca el botón de menú. Para que no pase, elige «Nunca» en Funcionamiento (apartado 6). |
| Los textos salen en otro idioma | Elige el idioma en «Idioma y catálogo». En Android 13 o superior también puedes elegirlo en los ajustes de Android, en el apartado de idioma de la aplicación. |
| La pantalla de canales no gira | Respeta el bloqueo de rotación de Android: desactívalo si quieres usarla en horizontal. La reproducción gira siempre. |
