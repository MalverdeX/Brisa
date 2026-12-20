# Brisa 6.3 · Voz, pantalla y chat para Windows

[**Descargar Brisa.exe para Windows x64**](https://github.com/MalverdeX/Brisa/releases/latest/download/Brisa.exe) · [Versiones](https://github.com/MalverdeX/Brisa/releases)

Habla con tus amigos desde casa. Las salas permanecen disponibles aunque el creador cierre Brisa.

## Primer inicio

1. Descarga Brisa.exe y guárdalo en una carpeta donde tengas permiso de escritura.
2. Cierra la versión anterior, abre el archivo y elige tu alias.
3. Para entrar como invitado solo necesitas el código de la sala.

## Cristal azul en Brisa 6.3

La nueva interfaz usa paneles de azul oscuro, bordes finos y reflejos celestes. El efecto de cristal se dibuja dentro de Brisa. No necesitas habilitar las transparencias de Windows.

## Ventana adaptable

Arrastra los bordes o las esquinas para cambiar el tamaño de la ventana. Al maximizar o pulsar **F11**, las barras laterales se mantienen en los extremos y el chat aprovecha el ancho y la altura disponibles. La letra conserva su tamaño para la escala de Windows. El cuadro de escritura permanece abajo. En una ventana más alta caben más mensajes, canales y participantes.

La transmisión se adapta al panel central y conserva las proporciones de la imagen. Si el vídeo y el panel tienen formas diferentes, puede quedar espacio alrededor del vídeo para evitar recortes.

## Pantalla completa y volumen

- **Toda la aplicación**. Pulsa **F11** para ocultar los bordes y ocupar el monitor. Pulsa F11 otra vez para volver. También puedes maximizar la ventana desde la barra de título.
- **Solo la transmisión**. Haz doble clic sobre la imagen o pulsa **Pantalla completa**. El vídeo conserva sus proporciones. Mueve el ratón para mostrar los controles. Pulsa **Esc** o vuelve a hacer doble clic para regresar a la vista anterior. **Ampliar** mantiene el vídeo dentro de la ventana de Brisa.
- **Volumen del directo**. Haz clic derecho sobre el vídeo y arrastra el deslizador entre 0 y 150 %. Puedes usar la rueda con el menú abierto. **Restablecer** vuelve al 100 %. Pulsa Esc o haz clic fuera para cerrar el menú. El cambio es local y las voces mantienen su propio volumen.

## Compartir pantalla en Brisa 6.0

Actualiza tanto el equipo que comparte como los que van a mirar. Puedes seguir hablando y escribiendo con quienes usen versiones anteriores.

1. Entra en un canal de voz y pulsa **Compartir pantalla** encima del micrófono. Elige un monitor o una ventana abierta. Usa **Siguiente** para ver más fuentes.
2. Elige la calidad y pulsa **Iniciar directo**. Empieza con 720p a 30 FPS. Si la conexión tiene poca subida o se corta la voz, detén el directo y vuelve a compartir en 480p a 15 FPS. También puedes elegir 1080p a 30 o 60 FPS. Son objetivos que dependen del equipo y la red.
3. Cada compañero del canal decide si pulsa **EN DIRECTO · Ver** bajo tu nombre. Solo se envía vídeo a quienes lo solicitan. El contador junto a **Detener** muestra cuántos están mirando.
4. El vídeo ocupa el centro. **Ampliar** aprovecha la ventana de Brisa. Ajusta el volumen del directo con el botón derecho sobre la imagen o con **−** y **+**. Para recuperar los mensajes y tu borrador, pulsa **Volver al chat** o elige un canal de texto. La llamada continúa.
5. Quien transmite puede pulsar **Detener** en cualquier momento. Salir del canal de voz o cambiar de canal también corta la transmisión. Si minimizas la ventana compartida, la imagen puede quedar en pausa. Usa **Detener** para terminar.

**Privacidad.** Al compartir un monitor se puede ver todo lo que aparece en él. Algunas ventanas protegidas o aceleradas pueden aparecer en negro. Si usas **Incluir el sonido del PC**, se comparte también el sonido de otras aplicaciones y avisos, aunque elijas una sola ventana. Brisa solicita a Windows excluir su propio audio. El sonido del PC empieza desactivado y es independiente de tu micrófono.

**Rendimiento.** Brisa usa H.264 de Windows, con codificación por hardware cuando está disponible y respaldo por software. Necesitas Media Foundation. La captura del audio del PC requiere una versión de Windows compatible con la captura por proceso. El vídeo se envía por la conexión de cada participante, directa o mediante retransmisión según la red. El consumo de subida crece con cada espectador. Cloudflare sigue gestionando las salas. No hace falta cambiar el servidor para usar el vídeo.

## Actualizar desde Brisa 5.6

Pulsa **Actualizaciones** en Inicio o abre el engranaje junto a tu alias y pulsa **Actualizaciones**. Verás qué versión tienes en uso. Con **Buscar actualizaciones** puedes comprobar si hay una nueva sin abrir el navegador ni iniciar sesión en GitHub.

Si hay una versión nueva, Brisa muestra el progreso, comprueba el archivo y lo prepara automáticamente. Pulsa **Reiniciar Brisa ahora** para usarla o **Más tarde** para continuar. Si estás en una sala, se te pedirá confirmación antes de cerrar la llamada. Un punto verde en el engranaje indica que hay una actualización lista. Si la descarga falla, usa **Reintentar**.

Las versiones 5.1.1 a 5.5 ya descargan actualizaciones automáticamente. Si usas una de ellas, abre Brisa con Internet, espera a que termine la descarga y vuelve a abrirla para acceder al nuevo panel.

### Comprobación automática

Desde la versión 5.1.1, Brisa comprueba la última versión estable en GitHub al abrirse y cada seis horas. Si hay una más reciente, descarga Brisa.exe y comprueba su tamaño y su SHA-256 con los datos que publica GitHub. La actualización se activa al volver a abrir Brisa. La llamada en curso continúa.

Si la red o los permisos impiden actualizar, puedes descargar la última versión desde el enlace de arriba. Cierra Brisa antes de sustituir el archivo. El alias y las salas se guardan por separado. Se conserva una copia del ejecutable anterior con la extensión .brisa-backup.

## Perfil e interfaz

**Editar nombre.** Pulsa tu alias o el lápiz junto a tu foto, abajo a la izquierda. También puedes pulsar tu propio nombre en la sala. Escribe el nuevo alias y pulsa Enter o Guardar nombre. Si está ocupado, elige otro. El cambio se refleja en la sala sin desconectar la voz. Los mensajes anteriores mantienen su autor original.

**Cambiar foto.** Elige una foto cuadrada de al menos 384 × 384 píxeles. Brisa centra el recorte y guarda una copia JPEG de hasta 384 × 384. Si elegiste la foto en una versión anterior, vuelve a seleccionar el archivo original para mejorar la calidad. Haz clic derecho o izquierdo sobre el nombre de un participante para ver su foto ampliada a 96 × 96 encima del nombre y los controles de volumen.

La interfaz se adapta a la escala de Windows al iniciar. Para ver todo el detalle de las fotos, ambos participantes y el servidor necesitan Brisa 5.7. En servidores antiguos puedes editar tu nombre desde Inicio.

## Configuración de audio

Pulsa el engranaje junto a tu alias, abajo a la izquierda. Puedes cambiar dispositivos tanto desde el inicio como durante una llamada. La selección se guarda en este perfil de Windows.

- **Entrada** permite elegir el micrófono. Al cambiarlo se apaga la transmisión hasta que la reactives. Con el micro apagado, pulsa **Probar micrófono** y habla para ver el nivel. Esta prueba es local y termina al pulsar Detener prueba o cerrar el panel.
- **Salida** permite elegir auriculares o altavoces. **Probar sonido** reproduce dos tonos en la salida elegida, incluso si has silenciado la llamada en Brisa. Baja el volumen antes de probar.
- **Voz recibida** muestra la señal de los participantes antes del silencio y el volumen individual. Si se mueve y no escuchas, revisa la salida, el mezclador de Windows y los controles de silencio de Brisa. Si no se mueve, confirma que ambos estén en el mismo canal y que la otra persona tenga activo su micrófono.
- Si conectas un dispositivo, vuelve a abrir la lista para actualizarla. Si el elegido se desconecta, selecciona otro o vuelve a **Predeterminado de Windows**. La reproducción puede recuperarse sin reiniciar la aplicación.

## Chat y volumen individual

Los canales de voz aparecen a la izquierda, debajo de **Mensajes**. El chat de texto permanece en el centro al unirte a voz, cambiar de canal o salir de la llamada. Usa la rueda sobre la lista de voz para recorrer los canales. La columna derecha muestra a los miembros conectados.

Haz clic izquierdo o derecho sobre el nombre de otra persona conectada, en la lista de miembros, bajo un canal de voz o en el encabezado de uno de sus mensajes. En el menú puedes:

- Arrastrar el control entre 0 y 200 %, pulsar los botones de menos y más o usar la rueda del ratón.
- **Silenciar** solo a esa persona y recuperar el nivel anterior con **Quitar silencio**.
- **Restaurar** el volumen normal al 100 %. Cierra con Esc o haciendo clic fuera del menú.

Estos cambios solo afectan a tu reproducción. Se guardan en tu perfil local por sala y alias. Si otra persona usa el mismo alias en esa sala, heredará ese ajuste. Los niveles superiores al 100 % pueden distorsionar el sonido.

## Salas y voz

- **Crear sala** abre el espacio con un canal General. Pulsa **+** junto a **Canales de voz** para añadir otros y el lápiz para cambiar un nombre. Con **Copiar invitación** puedes invitar a tus amigos.
- Al abrir una sala entras en **Solo texto**. La columna derecha muestra a todos los conectados y el canal de cada persona.
- Pulsa el nombre de un canal para entrar con el micrófono apagado. Las personas aparecen debajo del canal y un aro verde indica quién está hablando en el tuyo. El reloj cuenta tu tiempo en ese canal.
- **Salir de voz** corta el audio y te deja en la sala. **Salir de la sala** desconecta también el chat. Puedes volver desde Mis salas.
- **Cambiar foto**, debajo del alias, permite elegir una imagen JPG, PNG o BMP. Si ya tienes foto, también puedes quitarla. Los participantes reciben una foto de 384 × 384 píxeles (96 × 96 o 24 × 24 en versiones anteriores) mientras estás conectado. La foto original queda en tu equipo.

Los servidores creados con Brisa 5.1 en otras cuentas necesitan actualizar su Worker para admitir fotos y desconexión de voz. Los servidores nuevos desde 5.2 ya incluyen estos cambios.

## Para conversar
Pulsa Unirme a una sala, pega la invitación BRISA51- completa y elige Entrar. No necesitas una cuenta. Pide un código nuevo si usabas uno BRISA5- en otro PC. La lista de salas de la versión anterior solo se importa automáticamente en el perfil vinculado al servidor original. El archivo antiguo se conserva.

La invitación incluye el identificador público del servidor y permite entrar a quien la tenga. Compártela en privado. El servidor aloja el texto y los canales. Usa Ctrl+M para activar o silenciar el micrófono.

## Para crear salas
Si ves Crear sala, tu perfil ya está vinculado. Dale un nombre a la sala y pulsa Copiar invitación. Los amigos pueden volver aunque hayas cerrado Brisa.

Si ves Vincular Cloudflare, crea o usa tu propia cuenta en https://dash.cloudflare.com/ y habilita workers.dev en Workers & Pages. Puedes usar Workers Free. Brisa no cambia tu plan. Si ya tienes un plan de pago, se aplican sus tarifas.

1. Pulsa Vincular Cloudflare y después Vincular. Deja abierta la aplicación. Descarga temporalmente Node.js y Wrangler, que usan memoria y disco adicionales.
2. Aprueba Wrangler en tu navegador predeterminado. Necesita leer la cuenta y el usuario y publicar Workers. Comprueba que usas tu propia cuenta.
3. Confirma la cuenta de destino en la ventana de Windows. Si hay varias, No pasa a la siguiente. Cancelar detiene la selección.
4. Brisa publica un Worker nuevo con nombre aleatorio. Cuando termine, pulsa Crear sala. Si falla después de publicar, revisa Workers & Pages antes de volver a intentarlo porque puede haber quedado un Worker sin vincular.

Cada perfil de Windows admite un servidor propio y salas invitadas de muchos servidores. El permiso de creación está cifrado para ese perfil en %LOCALAPPDATA%\Brisa\hosting51.dat. El perfil y las claves de administración de las salas están en perfil51.dat. No compartas esos archivos ni borres el perfil. Otra persona que use tu misma sesión de Windows también podrá crear salas. No hay recuperación automática tras reinstalar Windows.

Los invitados consumen parte de la cuota de la cuenta que aloja la sala. Los límites se describen en https://developers.cloudflare.com/durable-objects/platform/pricing/

## Componentes

Brisa utiliza Opus para la voz. [Licencia de Opus](OPUS-LICENSE.txt).
