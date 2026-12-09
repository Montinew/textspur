# Textspur — Manual

[Deutsch](HANDBUCH.md) · [English](MANUAL.en.md) · **Español** · [Polski](MANUAL.pl.md)

Textspur convierte grabaciones en texto legible. Todo se ejecuta en tu propio
equipo, sin nube y sin cuenta.

Este manual describe la versión 1.5.0 para Windows y macOS.

---

## Contenido

1. [Qué hace Textspur](#1-qué-hace-textspur)
2. [Instalación](#2-instalación)
3. [La primera transcripción](#3-la-primera-transcripción)
4. [El flujo de trabajo](#4-el-flujo-de-trabajo)
5. [Las pestañas una a una](#5-las-pestañas-una-a-una)
6. [Configuración](#6-configuración)
7. [Qué se obtiene al final](#7-qué-se-obtiene-al-final)
8. [Reconocer y nombrar hablantes](#8-reconocer-y-nombrar-hablantes)
9. [Mejorar el reconocimiento: el vocabulario](#9-mejorar-el-reconocimiento-el-vocabulario)
10. [Contenido de pantalla de los vídeos](#10-contenido-de-pantalla-de-los-vídeos)
11. [Traducción](#11-traducción)
12. [Dónde guarda Textspur sus datos](#12-dónde-guarda-textspur-sus-datos)
13. [Si algo falla](#13-si-algo-falla)

---

## 1. Qué hace Textspur

Textspur toma archivos de audio y vídeo y genera a partir de ellos una
transcripción. Del reconocimiento de voz se encarga
[WhisperX](https://github.com/m-bain/whisperX), que se ejecuta en local en la
CPU. Ningún dato sale a internet.

El resultado va más allá del texto:

- **Quién habló y cuándo.** Si quieres, Textspur separa a los hablantes y te
  deja ponerles nombre.
- **Marcas de tiempo palabra por palabra.** De ahí salen los subtítulos, y en la
  pestaña Hablantes puedes escuchar directamente cualquier pasaje.
- **Contenido de pantalla.** En las videoconferencias, Textspur encuentra las
  diapositivas que se mostraron y las coloca en el documento en su momento.
- **Traducciones**, si hay configurado un servicio adecuado.

**Lo que Textspur no es:** ni una transcripción en tiempo real ni un programa de
grabación. Trabaja con archivos ya terminados.

### Cuánto tarda

En una CPU de oficina normal, un proceso tarda más o menos lo mismo que la propia
grabación; medido, unas 1,1 veces su duración con separación de hablantes. Una
hora de grabación está lista, por tanto, en poco más de una hora. En Windows no
hace falta procesador gráfico, y tampoco se usa.

En un Mac con chip de Apple (M1 o posterior), Textspur calcula en la GPU y es
bastante más rápido: medido en un Mac mini M2 Pro con `large-v3` y separación de
hablantes, una reunión de 66 minutos tardó algo más de 15 minutos, y una de casi
tres horas, unos 40 minutos.

---

## 2. Instalación

### Textspur

El instalador está en
[Releases](https://github.com/Montinew/textspur/releases/latest) como
`Textspur-<Version>-Setup.exe`. Se instala para el usuario actual en
`%LocalAppData%\Programs\Textspur` y **no necesita permisos de administrador**.

El instalador no está firmado digitalmente, por eso Windows SmartScreen muestra
un aviso la primera vez. Para continuar, haz clic en «Más información» y luego
en «Ejecutar de todas formas». Si quieres ir sobre seguro, comprueba la suma de
verificación publicada en la versión:

```
certutil -hashfile Textspur-<Version>-Setup.exe SHA256
```

### En el Mac

Para Mac está `Textspur-<Version>-macOS-AppleSilicon.dmg`. Al hacer doble clic se
abre una ventana con Textspur y la carpeta Aplicaciones; arrastra Textspur a
Aplicaciones y listo. A partir de ahí, Textspur se abre como cualquier otro
programa; lo más rápido es pulsar ⌘ + barra espaciadora y escribir «Textspur».

La versión para Mac **todavía no está notarizada por Apple**. Por eso macOS
bloquea el primer arranque con el aviso de que la aplicación no se puede abrir.
Para seguir:

1. Cierra el aviso con «Hecho».
2. Abre **Ajustes del Sistema → Privacidad y seguridad** y desplázate hasta el
   final.
3. Junto al aviso de que se ha bloqueado Textspur, haz clic en **Abrir
   igualmente** y confirma con tu contraseña.

Solo hace falta una vez. Desde macOS 15 ya no basta con hacer clic derecho en la
aplicación y elegir «Abrir».

Para la vista previa de vídeo integrada, Textspur necesita el reproductor VLC
([videolan.org](https://www.videolan.org)) instalado en la carpeta Aplicaciones.
Sin VLC, todo lo demás funciona con normalidad.

### Qué más necesita Textspur

| Herramienta | Para qué | Cómo se consigue |
|---|---|---|
| ffmpeg | Leer el audio, extraer imágenes | El instalador ofrece instalarlo con winget |
| WhisperX | El reconocimiento de voz propiamente dicho | Textspur lo configura solo en el primer proceso |
| Token de Hugging Face | Separación de hablantes | Gratuito, ver más abajo |
| Tesseract | Leer el texto de las diapositivas capturadas | Opcional, `winget install UB-Mannheim.TesseractOCR` |

**ffmpeg** es el único requisito que tiene que estar instalado sí o sí. En
Windows, la página de requisitos del instalador lo comprueba y ofrece instalarlo
con winget. En el Mac, Textspur descarga ffmpeg por su cuenta en el primer
proceso, junto con WhisperX; si ya hay uno instalado (por ejemplo, con Homebrew),
tiene prioridad. Si prefieres gestionarlo tú, ponlo en el `PATH` o indica la ruta
completa en la configuración.

**WhisperX** no tienes que instalarlo tú. En el primer proceso, Textspur te
pregunta si debe configurar un entorno propio y, si aceptas, descarga Python 3.12
con WhisperX en `runtime`, dentro de la carpeta de datos (sección 12). Es una
descarga única de casi un gigabyte. Si ya tienes un Python con WhisperX, indica
su ruta en la configuración y te ahorras este paso.

---

## 3. La primera transcripción

1. Abre Textspur.
2. En la pestaña **Origen y salida**, haz clic en **Añadir...** y elige una
   grabación.
3. Arriba, en la barra de herramientas, haz clic en **▶ Iniciar transcripción**.

La primera vez pasan bastantes cosas en segundo plano. Textspur configura el
entorno de WhisperX y descarga el modelo de voz: en total, unos dos gigabytes.
El registro en directo, en la parte inferior de la ventana, muestra lo que está
ocurriendo. A partir de la segunda vez, esto ya no es necesario.

Cuando termina el proceso, la transcripción está en la carpeta de salida y la
pestaña **Transcripción** muestra el texto.

### Activar la separación de hablantes

Sin separación de hablantes, toda la transcripción se atribuye a un único
hablante genérico. Para separarlos hace falta un acceso gratuito a Hugging Face:

1. Crea una cuenta en [huggingface.co](https://huggingface.co).
2. En la página
   [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1),
   acepta las condiciones de uso.
3. En la configuración de tu cuenta, crea un token de acceso con permiso de
   lectura.
4. En Textspur, introduce el token en **⚙ Configuración** y activa la
   diarización.

---

## 4. El flujo de trabajo

Textspur gira en torno a una tabla. Cada fila es una grabación, y en la fila está
todo lo que se aplica a esa grabación.

### Por separado o combinadas

A la derecha, encima de la tabla, está el interruptor **Modo por lotes**.

**El lote es el modo predeterminado y el habitual.** Cada grabación se convierte
en una transcripción propia, con su propia carpeta y su propio nombre. Cada
archivo terminado se marca en verde al momento y ya se puede editar en la
pestaña Hablantes mientras los demás siguen en marcha. Si un archivo falla, los
demás continúan; el que ha fallado se queda en la lista marcado en rojo. Si quitas
un archivo de la tabla durante el proceso, el lote se lo salta sin contarlo como
error.

**Combinar** es la excepción. Todas las grabaciones se encadenan en **una sola**
transcripción, lo que tiene sentido, por ejemplo, con una sesión grabada en
varios archivos. En ese caso manda la **primera fila** para todo el proceso: su
nombre de exportación y sus opciones. Las demás filas quedan bloqueadas, y
precisamente así se reconoce en qué modo estás.

### Qué hay en una fila

| Columna | Significado |
|---|---|
| Archivo | El nombre del archivo. Fondo verde con marca de verificación: transcrito y editable en la pestaña Hablantes. Un símbolo de advertencia rojo indica que el archivo falló en el último proceso; la información emergente explica el motivo. |
| Nombre de exportación | El nombre base para la carpeta y los archivos. Si se deja vacío, se usa el nombre del archivo. |
| Idioma | El idioma de la grabación, con el valor predeterminado de la configuración. Al hacer clic se abre la selección: un idioma o **multilingüe** (ver más abajo). |
| Duración, Formato, Tamaño | Leídos del archivo. Si pone «n/a», falta ffprobe. |
| Audio | Conservar solo la pista de audio. **La única acción que elimina algo.** |
| Copia | Dejar el original en su sitio en lugar de moverlo a la carpeta del trabajo. |
| Diapositivas | Capturar del vídeo el contenido de pantalla que se presentó. |

### Qué pasa con el archivo de origen

Esto merece un apartado propio, porque aquí se mueven archivos.

**Predeterminado:** cuando la transcripción termina bien, la grabación se
**mueve** a la carpeta del trabajo. A partir de entonces está junto a la
transcripción y ya no en su ubicación original. Así se mantiene junto lo que va
junto.

**Copia:** el original se queda donde estaba y, además, se copia a la carpeta
del trabajo.

**Audio:** en los vídeos, después de la transcripción se extrae una pista de
audio y el vídeo se **elimina**. Es la única acción de Textspur que borra algo.
Solo se ejecuta cuando está comprobado que la pista de audio se ha escrito, se
elige archivo por archivo y, antes de empezar, una pregunta de confirmación
enumera por su nombre los archivos afectados. Después de cada proceso, la opción
vuelve al valor predeterminado seguro.

### Grabaciones en varios idiomas

Con un idioma fijo, Whisper transcribe **todo** en ese idioma. Los pasajes en
otro idioma se traducen sin avisar, se omiten o se sustituyen por disparates, a
menudo por palabras del vocabulario que se repiten sin fin. Para estas
grabaciones, la columna **Idioma** ofrece la opción **multilingüe**, en dos
variantes:

**Marcar varios idiomas fijos** (por ejemplo, `de` y `en`): Textspur transcribe
la grabación una vez por idioma y luego, para cada fragmento, se queda con la
versión cuyas palabras encajan mejor acústicamente con lo que se dice. El texto
traducido encaja mal con el audio y sale perdiendo. Es la variante más fiable,
pero cuesta un proceso completo por idioma.

**Marcar `auto`:** un solo proceso; el idioma se detecta por separado en cada
fragmento de voz (de unos segundos a 15 segundos). Es más rápido, pero si el
idioma cambia en mitad de un fragmento, todo el fragmento se queda con un solo
idioma, y las intervenciones breves pueden perderse.

En la transcripción terminada, cada segmento indica en qué idioma se reconoció.
La selección se mantiene después del proceso. **Usar como predeterminado para
archivos nuevos**, en la ventana de selección, la convierte en el valor
predeterminado; ese mismo valor se puede cambiar en la configuración.

---

## 5. Las pestañas una a una

### Origen y salida

Arriba, la tabla; en el centro, una vista previa con reproductor integrado;
abajo, el registro en directo. El registro se puede ocultar, y Textspur recuerda
esta opción. Ante cualquier problema es el primer sitio que mirar, porque ahí
también aparece con qué configuración se inició el proceso.

El orden de las filas se cambia con los botones de flecha. Al combinar, ese orden
determina en qué secuencia se encadenan las grabaciones.

### Transcripción

El texto terminado, organizado por hablantes y con búsqueda. Un doble clic en una
línea lleva el reproductor al punto correspondiente.

**📂 Abrir transcripción** vuelve a abrir transcripciones terminadas, una o
muchas a la vez. Se elige una **carpeta**, no un archivo: una o varias carpetas
de trabajo (varias con Ctrl+clic o ⌘+clic) o la carpeta que contiene las
carpetas de trabajo. Después, todo queda como tras un proceso por lotes: una
fila verde en la tabla por grabación y, en la pestaña Hablantes, un selector
para cambiar entre las transcripciones. El registro indica las carpetas sin
transcripción.

### Hablantes

Aquí reciben su nombre las voces reconocidas. Se explica en detalle en la
sección 8.

### Diapositivas

El contenido de pantalla capturado del vídeo, en una cuadrícula de miniaturas
para marcar. Se explica en detalle en la sección 10.

### Vocabulario

Términos técnicos y siglas que Textspur debe conocer en el próximo proceso. Se
explica en detalle en la sección 9.

### Recortar archivo

Acorta una grabación por delante y por detrás, por ejemplo cuando se olvidó
detener la grabación, o la divide en dos archivos. Puedes elegir entre los
archivos de la tabla; con **Añadir archivo…** también puedes recortar otra
grabación. La forma de onda no se carga hasta que abres la pestaña, porque con
grabaciones largas tarda un poco.

Textspur propone el inicio y el fin a partir del nivel de audio: cuenta como voz
lo que se oye durante varios segundos dentro de un minuto. Así, un único sonido
del sistema en media hora de silencio no desplaza el final. Los dos marcadores
amarillos se pueden arrastrar en la forma de onda o escribir como tiempo. La
rueda del ratón amplía, Mayús+arrastrar desplaza la vista y un doble clic vuelve
a mostrarlo todo. **▶ Escuchar** reproduce los segundos que siguen al inicio o
los que preceden al final.

- **✂ Recortar** extrae lo que queda entre los marcadores, que es lo que se
  conserva.
- **Dividir en la posición actual** convierte la grabación en dos archivos,
  «… (parte 1)» y «… (parte 2)». Antes, haz clic en la forma de onda donde
  quieras dividir. Textspur no corta nunca un trozo del centro de un archivo, y
  es a propósito: para eso, divide y recorta cada parte por separado.

El corte es **sin pérdida**, sin volver a codificar, por eso tarda solo unos
segundos incluso con archivos grandes. Como consecuencia, un vídeo empieza en el
último fotograma clave anterior al marcador, es decir, quizá unos segundos antes.
La pregunta de confirmación previa indica el inicio real. Los formatos de audio
sin pérdida (FLAC, WAV) se cortan con precisión de muestra.

**Conservar solo el audio** (solo en vídeos) hace que el resultado sea un archivo
de audio (M4A) en lugar de un vídeo. Funciona también sin recortar nada. Una
grabación de pantalla de 41 minutos y 151 MB se quedó así en poco menos de 20 MB.

**Reemplazar original** decide qué pasa con el archivo de origen:

- **Desactivado** (predeterminado): el resultado se crea como copia
  «… (recortado)» junto al original. El original y las transcripciones no
  cambian.
- **Activado**: el resultado sobrescribe el original, pero solo después de que
  Textspur lo haya comprobado. Las transcripciones del archivo se ajustan:
  tiempos, palabras, traducciones y diapositivas se desplazan según el inicio
  eliminado, y lo que queda fuera se descarta. Con **Conservar solo el audio**,
  el vídeo se elimina después y las transcripciones apuntan al archivo de audio.
  **La parte eliminada se pierde definitivamente.**

El valor predeterminado de «Reemplazar original» se fija en la configuración. Si
el archivo pertenece a una transcripción combinada de varias grabaciones,
Textspur se niega a reemplazarlo. Un archivo ya transcrito solo se puede dividir
como copia.

---

## 6. Configuración

Desde **⚙ Configuración**, arriba a la derecha. Todo lo que hay aquí es global,
es decir, vale para todas las grabaciones. Lo que puede variar de una grabación a
otra está en la tabla.

**Idioma**: alemán, inglés, español o polaco para la interfaz y los documentos
exportados. «Automático (idioma del sistema)» usa el idioma del sistema
operativo si Textspur lo conoce y, si no, inglés. El nuevo idioma se aplica a
partir del siguiente arranque. El registro (registro en directo, `session.log`)
está en alemán si la interfaz está en alemán y, en los demás casos, en inglés,
para que se pueda compartir al buscar errores. Este manual está disponible en los
mismos cuatro idiomas; el botón **❓ Ayuda** abre la versión en el idioma de la
interfaz.

**Salida**: la carpeta de salida, donde se crean las carpetas de trabajo.

**Calidad del modelo**: de `tiny` a `large-v3`. `large-v3` es bastante más
preciso y bastante más lento. Para trabajar en serio es la opción correcta; los
modelos pequeños sirven para hacer pruebas.

**Idioma de origen**: el valor predeterminado para las filas nuevas de la tabla;
en cada grabación se puede cambiar en la columna «Idioma». Un idioma fijo es más
rápido y más fiable que `auto`. Con `auto`, Whisper detecta el idioma una sola
vez a partir de los primeros 30 segundos, lo que lleva tiempo y falla en las
grabaciones que empiezan en otro idioma. Para las grabaciones en varios idiomas
existe **multilingüe** (sección 4, «Grabaciones en varios idiomas»).

**Tamaño de lote**: cuántos fragmentos de audio se procesan a la vez. En la CPU,
un valor más alto apenas aporta velocidad, pero consume memoria. Medido con dos
minutos de audio y `large-v3`:

| Tamaño de lote | Pico de memoria | Duración |
|---|---|---|
| 8 (predeterminado) | 4837 MB | 115 s |
| 4 | 4357 MB | 119 s |
| 1 | 3562 MB | 123 s |

En un equipo con poca memoria compensa bajarlo. Si un proceso se interrumpe con
un mensaje de falta de memoria, Textspur repite de todos modos el archivo una vez
de forma automática con tamaño de lote 1.

**Reconocimiento en la GPU (mlx-whisper)**: solo visible en Mac con chip de Apple,
donde está activado de forma predeterminada. El reconocimiento de voz, la
búsqueda de fragmentos de voz y la separación de hablantes se ejecutan entonces
en la GPU en lugar de en la CPU, con un resultado prácticamente idéntico.
Desactivarlo solo tiene sentido para comparar.

**Pasar el vocabulario al reconocimiento**: desactivado de forma predeterminada;
ver la sección 9.

**Formatos**: qué archivos se generan. Los subtítulos SRT y el documento HTML se
pueden desactivar; JSON y TXT se generan siempre.

**Diarización**: separación de hablantes activada o desactivada, junto con el
token de Hugging Face.

**Traducción**: ver la sección 11.

**Muestras por hablante**: cuántas muestras de audio ofrece la pestaña Hablantes
por cada voz.

**Personas conocidas**: las voces y caras recordadas (sección 8). Cada persona se
puede desplegar: las caras aparecen con miniatura, origen y fecha; las voces, con
origen y duración del habla. Puedes quitar cada muestra por separado, por ejemplo
una cara que se guardó con un nombre equivocado, o eliminar la persona entera.
Encima está la casilla **Nombrar a los hablantes automáticamente al transcribir**
(desactivada de forma predeterminada).

**Recortar archivo**: si al recortar se reemplaza el original de forma
predeterminada (sección 5, «Recortar archivo»). Está desactivado de forma
predeterminada, y entonces se crea una copia.

**Herramientas externas**: Python, ffmpeg y Tesseract, si no están en el `PATH`.
Al lado, el botón con el que Textspur configura su propio entorno de WhisperX.

**La alineación de palabras** ya no existe como opción. Se ejecuta siempre,
porque, según las mediciones, no cuesta tiempo, no cambia el texto reconocido y
es la base de las marcas de tiempo por palabra, de unos límites de frase limpios
y de la corrección de hablantes.

---

## 7. Qué se obtiene al final

Por cada grabación se crea una carpeta con el nombre de exportación y una marca
de tiempo:

```
<carpeta de salida>\
  Teammeeting_20260904_105034\
    Teammeeting.normalized.json     <- la transcripción, el archivo de referencia
    Teammeeting.txt                 <- texto corrido por hablantes
    Teammeeting.srt                 <- subtítulos
    Teammeeting.html                <- documento legible con diapositivas
    screens\                        <- el contenido de pantalla capturado
    01-of-01_Aufnahme_20260904_105034\
      Aufnahme.mkv                  <- el archivo de origen
      Aufnahme.json                 <- la salida en bruto de WhisperX
```

**El archivo JSON es el original.** Lo contiene todo: texto, marcas de tiempo por
palabra, hablantes, diapositivas, traducciones. Los demás archivos se derivan de
él y se pueden volver a generar en cualquier momento.

**El documento HTML** trae sus propias reglas de impresión. Si necesitas un PDF,
ábrelo en el navegador e imprímelo en PDF. Una exportación a PDF propia supondría
una biblioteca externa más para un resultado que cualquier navegador ya ofrece.

**La carpeta es autónoma y se puede mover.** Las referencias al archivo de origen
son relativas. Incluso las transcripciones antiguas con rutas absolutas vuelven a
encontrar su grabación, siempre que esté en la misma carpeta.

### Reexportar

El botón **⤴ Reexportar** de la barra de herramientas, también accesible con
Ctrl+S, vuelve a generar TXT, SRT y HTML a partir del estado actual. Si has
cambiado el nombre de exportación, la reexportación también renombra los archivos
y la carpeta del trabajo. Después aparece durante unos segundos, junto al botón,
un aviso verde con la hora, el nombre y la carpeta. Puedes reexportar incluso
durante un proceso por lotes, para cada archivo que ya esté terminado.

---

## 8. Reconocer y nombrar hablantes

Con la diarización activada, Textspur separa las voces y al principio las llama
`Hablante 1`, `Hablante 2`, etc. La pestaña Hablantes sirve para convertirlas en
nombres.

Para cada voz, Textspur ofrece unas cuantas muestras de audio. Se eligen de forma
que sean útiles: al menos dos segundos de habla real, medio segundo de distancia
con otras voces y un mínimo de treinta segundos entre una muestra y otra. Los
pasajes en los que dos hablantes comparten el tiempo solo se usan cuando las
muestras claras no bastan.

**La forma más rápida:** escucha la primera muestra, escribe el nombre en el
campo y pasa a la siguiente voz. El nombre se guarda al instante; no hay botón de
guardar.

### Reconocer nombres automáticamente

El botón **👤 Reconocer nombres del vídeo** rellena los campos que aún están
vacíos. Usa tres fuentes:

- **Etiquetas de nombre en el vídeo de Teams.** Teams escribe el nombre abajo a
  la izquierda en cada mosaico, incluso con la cámara apagada. Quien está
  hablando recibe un marco violeta, y gracias a él Textspur asocia nombre y voz.
  En las llamadas individuales, Teams no enmarca a nadie; ahí ayuda la voz (ver
  más abajo). Para las etiquetas hace falta Tesseract.
- **Voces recordadas.** A quien se ha recordado una vez se le reconoce por la voz
  en grabaciones posteriores, incluso sin vídeo.
- **Caras recordadas.** Indican quién aparece en la imagen. Una cara no se puede
  asignar a un hablante, pero así una etiqueta difícil de leer bajo una cara
  conocida recibe el nombre correcto. Las caras muy pequeñas, como el mosaico de
  tu propia cámara abajo a la derecha, se omiten: son demasiado pequeñas para un
  reconocimiento fiable.

Si al final quedan exactamente un hablante sin nombre y un nombre en la imagen,
se asignan el uno al otro («por descarte»). Es la típica llamada individual: la
voz te reconoce a ti y la etiqueta da el nombre de la otra persona.

Un nombre escrito a mano nunca se sobrescribe.

Si la imagen no permite asignar a alguien, el registro explica por qué: un nombre
nunca apareció enmarcado, apareció enmarcado sin que nadie hablara, o el mejor
candidato se quedó justo por debajo de los umbrales, con los valores medidos. El
texto de pantalla que Textspur tomó por una etiqueta (menús, diálogos de
archivos, marcadores de posición como «Teilnehmer», el «Participante» de Teams en
alemán) se descarta. En los seminarios web, donde la presentación ocupa la imagen
y el ponente rara vez aparece enmarcado, bastan menos imágenes enmarcadas, siempre
que casi todas coincidan con la misma voz.

### Recordar personas

**🎙 Recordar personas** guarda las voces de todos los hablantes con nombre y, si
una etiqueta de nombre lo confirma, también sus caras. Antes, un diálogo muestra
línea por línea qué se guardará y con qué nombre; las personas nuevas aparecen
marcadas. Si un nombre no es correcto, cancela y corrige el campo. Si recuerdas
la misma transcripción una segunda vez, sus muestras sustituyen a las anteriores.

Son datos biométricos. Se quedan exclusivamente en este equipo y se pueden
revisar y eliminar uno a uno en la configuración, en **Personas conocidas**.
Úsalo solo con el consentimiento de las personas afectadas.

**Automáticamente al transcribir:** con la casilla **Nombrar a los hablantes
automáticamente al transcribir** (Configuración, Personas conocidas), Textspur
busca etiquetas y caras mientras WhisperX trabaja y, tras la separación de
hablantes, compara las voces. La transcripción terminada ya lleva entonces los
nombres. En este modo no se recuerda nada; eso queda reservado al botón.

### Si una asignación no es correcta

Un doble clic en una tarjeta de muestra abre el editor de límites. Ahí puedes
arrastrar el inicio y el fin de un fragmento; si mantienes pulsada la tecla
Ctrl, el marcador se ajusta a décimas de segundo.

Textspur ya corrige por sí mismo la asignación de hablantes al cargar. WhisperX
asigna la etiqueta de hablante según el solapamiento temporal, de modo que una
sola palabra mal medida puede hacer que un segmento entero pase a la voz
equivocada. Textspur, en cambio, toma la etiqueta de la mayoría de las palabras.
En una transcripción real de 287 segmentos, esto corrigió once asignaciones.

### Varias transcripciones a la vez

En un lote, cada resultado aparece en el selector de la parte superior de la
pestaña Hablantes en cuanto el archivo está terminado, no al final del proceso.
Así puedes ir nombrando a los primeros hablantes mientras las siguientes
grabaciones aún se transcriben. Al lado está el campo del nombre de exportación.
Es el único lugar donde se puede cambiar el nombre de una transcripción ya
generada. El mismo selector aparece cuando abres varias transcripciones
terminadas con **📂 Abrir transcripción** (sección 5).

**👥 Reconocer voces en todas las transcripciones** aparece en cuanto hay más de
una transcripción abierta. El botón compara, en todas las transcripciones, los
hablantes sin nombre con las voces recordadas y escribe los nombres reconocidos.
JSON, TXT, SRT y HTML se actualizan en su sitio, sin renombrar nada y sin tocar
el archivo de origen. El vídeo no se analiza. Tarda unos 15 segundos por
transcripción y se puede cancelar. Al final, Textspur enumera dónde quedan
hablantes sin nombre. Las voces muy breves, por debajo del 1 % del tiempo de
habla, no cuentan como pendientes: son restos de la separación de hablantes.

---

## 9. Mejorar el reconocimiento: el vocabulario

Los términos técnicos, las siglas, los nombres y los tecnicismos en inglés son
los tropiezos típicos. El vocabulario de la pestaña **Vocabulario** se encarga de
que aparezcan bien escritos en la transcripción.

El camino es a la inversa, y es a propósito. Mantener una lista por adelantado es
inviable, porque de antemano no se sabe dónde va a fallar el modelo. En cambio,
al revisar el texto salta a la vista enseguida.

**El procedimiento:**

1. Abre la transcripción en Textspur.
2. Abre el archivo TXT correspondiente en un editor de texto, revísalo y
   guárdalo.
3. En la pestaña Vocabulario, haz clic en **📄 Comparar archivo de texto
   corregido…** y elige el archivo.

Textspur compara el archivo con la transcripción abierta, añade a la lista las
palabras útiles y ofrece aplicar las frases corregidas a la transcripción.

**Las palabras cotidianas se descartan.** Si se dijo «aber» («pero») y se
entendió «oder» («o»), es un error de oído, no una palabra de vocabulario. Esas
correcciones no van a la lista, sino a la vista de propuestas descartadas, a la
derecha, cada una con su motivo. En cambio, las siglas, las palabras con
mayúsculas internas y todo lo que lleve números pasan siempre.

**Los errores de reconocimiento conocidos se sustituyen después de cada
proceso.** Si en la columna «Reconocido como» de un término figura la grafía
incorrecta, Textspur la sustituye en toda la transcripción después del proceso,
antes de escribir los archivos. Solo se sustituyen palabras completas, sin
distinguir mayúsculas de minúsculas; el registro en directo indica cada
sustitución. Si la grafía incorrecta es una palabra cotidiana o tiene menos de
tres letras, Textspur no la sustituye, porque si no también sobrescribiría pasajes
correctos. También eso aparece en el registro.

**Cuidado con los términos que suenan parecido.** Si hay dos términos reales que
suenan igual (por ejemplo, dos nombres de empresa), una regla sustituye todas las
apariciones por igual y se equivoca en los lugares donde se quería decir el otro.
Es mejor volver a escuchar esos pasajes en la pestaña Hablantes y corregirlos a
mano.

Cada entrada se puede desactivar: entonces sigue guardada, pero no se sustituye.
O se puede borrar.

**De forma predeterminada, los términos no se pasan al reconocimiento.** Antes,
Whisper recibía la lista como pauta. Resultó perjudicial: Whisper toma esa pauta
por texto ya dicho. En una reunión de tres horas, el proceso con lista se saltó
unos 40 pasajes y en cuatro sitios escribió solo términos de la lista en bucle, mientras que el proceso sin lista tenía ahí
el texto real. En **⚙ Configuración → Pasar el vocabulario al reconocimiento**
puedes volver a activar el comportamiento anterior. En ese caso, el espacio en el
modelo es limitado y los términos con más apariciones entran primero. Después de
cada proceso, Textspur cuenta qué términos aparecieron de verdad.

---

## 10. Contenido de pantalla de los vídeos

En las videoconferencias grabadas, lo que se mostró se pierde en el texto. La
columna **Diapositivas** de la lista de archivos lo recupera: Textspur encuentra
los pasajes en los que se presenta algo y hace capturas de pantalla.

La detección busca **imagen quieta**, no cambios de escena. Una diapositiva está
quieta; una persona, nunca. Dentro de una fase de presentación, los picos de
cambio en la imagen marcan después los cambios de diapositiva.

**La detección prioriza no dejarse nada y acepta falsos positivos.** Es normal
que aparezcan pantallas vacías, vistas de cámara e imágenes de fondo. La
selección la hace una persona: en la pestaña **Diapositivas** están todos los
hallazgos como miniaturas para marcar. Un doble clic abre ese punto del vídeo en
una ventana aparte. Solo las imágenes marcadas pasan al documento HTML.

Si Tesseract está instalado, Textspur lee además el texto de las imágenes. Eso
ayuda a clasificar: las diapositivas reales dan frases con sentido; los falsos
positivos, solo caracteres sueltos, y la vista previa del texto aparece en la
miniatura.

La captura se hace en paralelo a la transcripción y por eso apenas añade tiempo.
El botón **🔍 Capturar contenido de pantalla ahora** la añade a una transcripción
ya terminada, sin repetir el reconocimiento de voz.

---

## 11. Traducción

Textspur puede hacer traducir la transcripción terminada. Es el único paso en el
que los datos salen del equipo, y está desactivado de forma predeterminada.

Hacen falta un endpoint compatible con OpenAI para chat completions, un nombre de
modelo y una clave. Puede ser un servicio en internet o un servidor que tengas en
local. Puedes elegir varios idiomas de destino a la vez; por cada idioma se
genera un conjunto propio de archivos de salida.

---

## 12. Dónde guarda Textspur sus datos

Todo está en `%LocalAppData%\Textspur`; en el Mac, en
`~/Library/Application Support/Textspur` (en el Finder: ⌘ + ⇧ + G y escribe la
ruta):

| Ruta | Contenido |
|---|---|
| `settings.json` | la configuración |
| `vocabulary.json` | el vocabulario |
| `people.json`, `people-faces\` | voces y caras recordadas, con miniaturas (biométricas, solo en local) |
| `session.log` | el registro de la sesión actual, nuevo en cada arranque |
| `crash.log` | por si Textspur se cierra inesperadamente |
| `runtime\` | el entorno de WhisperX configurado por Textspur y los modelos; en el Mac, también ffmpeg |
| `tessdata\` | archivos de idioma propios para Tesseract |

La carpeta `runtime` crece mucho, normalmente varios gigabytes. Ahí están los
modelos de voz. Se puede borrar sin riesgo; en el siguiente proceso, Textspur
vuelve a descargar lo que necesite.

Las transcripciones **no** están aquí, sino en la carpeta de salida configurada.

---

## 13. Si algo falla

**El primer sitio que mirar es el registro en directo**, abajo en la pestaña
Origen y salida. Antes de cada archivo aparece una línea con la configuración
usada. Las mismas líneas están en `%LocalAppData%\Textspur\session.log`, aunque
solo de la sesión actual; al reiniciar, el archivo se sobrescribe.

### Casos frecuentes

**«No se encontró ffmpeg»**: falta ffmpeg o no está en el `PATH`. En Windows,
ejecuta `winget install Gyan.FFmpeg`; en el Mac, haz clic en **Configurar entorno
de WhisperX** en la configuración (descarga también ffmpeg), o indica la ruta
completa en la configuración. Textspur se detiene a propósito de inmediato, en
lugar de fallar después de descargar el modelo durante minutos.

**«No hay ningún entorno de WhisperX que funcione»**: usa el botón de
configuración del entorno en la configuración o indica la ruta de un Python
adecuado.

**«Error 448, punto de montaje que no es de confianza»**: Windows deniega al
programa el acceso a su propio entorno de Python. Ocurría cuando Textspur se
abría directamente al final de la instalación; ahora, en ese caso, Textspur se
reinicia brevemente por sí solo y el error ya no aparece. Si aun así ves el
mensaje: el entorno está bien y no se toca. Cierra Textspur y vuelve a abrirlo
desde el menú Inicio o el acceso directo del escritorio.

**El archivo no tiene pista de audio**: Textspur lo comprueba antes y lo
rechaza. Sin esa comprobación, WhisperX terminaría el proceso y devolvería una
transcripción vacía.

**Al final aparece «Untertitelung des ZDF, 2020»** («Subtítulos de la ZDF,
2020», una cadena de televisión alemana): es una invención típica de Whisper en
silencios o con sonidos del sistema. Textspur elimina ya después del proceso los
segmentos que solo contienen esas frases hechas conocidas («Untertitel im Auftrag
des ZDF», «Vielen Dank fürs Zuschauen», es decir, «Gracias por vernos», y
similares). Un segmento en el que la frase hecha es solo parte de la oración se
mantiene. Si después queda mucho silencio al final, la pestaña **Recortar
archivo** te ayuda.

**Una interrupción con un mensaje de falta de memoria**: Textspur repite
automáticamente el archivo una vez con tamaño de lote 1. Si ocurre a menudo, fija
el tamaño de lote en 4 o 1 de forma permanente.

**Todos los hablantes se llaman igual**: la diarización estaba desactivada o el
token de Hugging Face no tiene acceso al modelo de pyannote. Hay que haber
aceptado las condiciones en la página del modelo.

**Los vídeos no aparecen en la pestaña Hablantes**: ocurre cuando el archivo de
origen se ha movido a mano a otro sitio después del proceso. Si sigue en la
carpeta del trabajo, Textspur lo encuentra incluso después de mover la carpeta
entera.

**Las diapositivas no tienen texto**: falta Tesseract. Sin Tesseract, las
imágenes se crean igualmente, solo que sin texto reconocido. Para alemán hace
falta además `deu.traineddata`; el instalador
de Windows solo incluye inglés. El archivo se puede guardar sin permisos de
administrador en `%LocalAppData%\Textspur\tessdata\`.

### Informar de un error

Abre un [issue](https://github.com/Montinew/textspur/issues), a ser posible con
la versión de Textspur que aparece en la ventana Acerca de, la versión de Windows
o macOS y el fragmento correspondiente del registro. El registro no contiene el
token de Hugging Face, así que se puede compartir sin riesgo.

---

Textspur es freeware de [David Bachmann](https://david-bachmann.de).
