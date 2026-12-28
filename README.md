# NuAnda Custos

**Seguridad del correo en Outlook.** NuAnda Custos revisa los correos de Outlook y te avisa de los que parecen un engaño: remitentes que se hacen pasar por otros, enlaces que llevan a otro sitio, adjuntos disfrazados y facturas con la cuenta bancaria cambiada. Verás un riesgo de 0 a 100, los motivos y qué hacer.

[Página del programa y prueba gratis de 3 días](https://nuanda.es/software/nuanda-custos/) · En catalán: [README.ca.md](README.ca.md) · En italiano: [README.it.md](README.it.md)

> En este repositorio está la documentación de NuAnda Custos: qué hace, preguntas frecuentes y avisos de errores. Aquí no se descarga el programa.

![NuAnda Custos](https://nuanda.es/img/nuanda-custos-portada-es.webp)

## Qué es un detector de phishing

El phishing es un correo que se hace pasar por alguien de confianza para que des una contraseña, abras un archivo o pagues donde no debes. Un **detector de phishing** revisa ese mensaje y busca las señales que a simple vista se escapan: una letra cambiada en la dirección, un enlace que dice una cosa y abre otra, una prisa que no toca.

NuAnda Custos hace esa revisión dentro de Outlook. No se limita a poner una etiqueta: te explica qué ha visto, para que puedas decidir tú.

## Facturas falsas y cuentas bancarias cambiadas

Es uno de los engaños más caros para una empresa. Llega la factura de un proveedor de siempre, con el importe correcto y un aviso: «hemos cambiado de banco». La cuenta es del estafador.

Custos lee los datos de pago en el texto, en los PDF y en las imágenes. Cuando confirmas la cuenta de un proveedor, la recuerda. Si más adelante llega otra distinta, te lo dice antes de que pagues.

![Resumen de NuAnda Custos: riesgo crítico y señales de pago desviado en un correo con una factura](https://nuanda.es/img/nuanda-custos-frode-es.webp)

![Pagos y facturas en NuAnda Custos: cambio de cuenta anunciado e IBAN nunca verificado](https://nuanda.es/img/nuanda-custos-pagamenti-es.webp)

Antes de pagar a una cuenta nueva, llama siempre al proveedor a un número que ya tenías, nunca al que aparece en ese correo.

## Remitentes que imitan a otros y enlaces trampa

Un nombre conocido no demuestra nada: cualquiera puede escribirlo. Lo que cuenta es la dirección real y si el mensaje supera los controles de autenticación. Custos mira las dos cosas y te avisa cuando un dominio se parece demasiado a otro, como rnicrosoft.com, con erre y ene en lugar de eme.

![Remitente e identidad en NuAnda Custos: el dominio imita a otro y el remitente no está autenticado](https://nuanda.es/img/nuanda-custos-mittente-es.webp)

![Enlaces de un correo de phishing en NuAnda Custos, con la dirección que abren de verdad](https://nuanda.es/img/nuanda-custos-collegamenti-es.webp)

También lee por ti los códigos QR de las imágenes, sin visitarlos, y te enseña la dirección que esconden.

## Cómo se lee el riesgo

El resultado es un número de 0 a 100. Debajo están los motivos, del más grave al más leve, y cada uno dice qué hacer.

![Un correo normal revisado con NuAnda Custos, sin señales de fraude](https://nuanda.es/img/nuanda-custos-email-normale-es.webp)

Si tú sabes que un remitente es de fiar, puedes indicarlo y Custos lo tiene en cuenta.

## En qué Outlook funciona

- **Outlook clásico para Windows.** Se instala un programa. Revisa los correos cuando llegan y antes de enviarlos, con cualquier cuenta que tengas en Outlook.
- **Outlook web, el nuevo Outlook y Outlook para Mac.** Se añade como complemento. Revisa el correo que tienes abierto, en buzones de Microsoft 365 y Outlook.com.
- **Outlook para Android.** Es el mismo complemento: lo añades en Outlook web y, a los pocos minutos, aparece en el teléfono con el mismo buzón de Microsoft 365 u Outlook.com. Abre el correo, toca los tres puntos y elige «Comprobar con Custos».
- **Programa para Mac.** Va aparte. Conectas tus buzones IMAP y, mientras está abierto, revisa la bandeja de entrada de todos y te avisa cuando llega un correo peligroso. También abre correos guardados como archivos .eml. Los buzones de Microsoft 365 y Outlook.com no se conectan aquí: para ellos se usa el complemento, buzón por buzón. Necesita un Mac con procesador Apple (M1 o posterior) y macOS 13 o posterior.

En el programa para Mac, los buzones se conectan así:

1. Abre **NuAnda Custos** desde la carpeta Aplicaciones, no desde Outlook: es un programa aparte.
2. Pulsa **«Conectar tus buzones»**.
3. Escribe la dirección y la contraseña del buzón y pulsa **«Conectar»**. Gmail, iCloud y Yahoo piden una contraseña de aplicación.
4. Para los demás buzones, pulsa **«+ Añadir cuenta»** en la columna de la izquierda.

Los correos aparecen solos: primero los últimos 60 de cada buzón y después los nuevos, con una comprobación cada minuto. Haz clic en un correo para ver el resultado.

Está en español, catalán, italiano e inglés.

## Cómo empezar en cinco minutos

1. **Pide la prueba** con tu correo o elige un plan.
2. **Abre el enlace** que te enviamos e instala Custos en tu Outlook. La página te guía según la versión que uses.
3. **Pega el código** en la página «Licencia» de Custos.
4. **Abre un correo** y mira el resultado.

Si en tu empresa los complementos los gestiona un administrador, tendrá que añadirlo esa persona. Si hace falta, le ayudamos.

## Qué no hace Custos

Ninguna herramienta reconoce todos los engaños, y conviene decirlo claro:

- Un riesgo bajo no es una garantía. Si algo no te cuadra, confirma por teléfono.
- No sustituye al antivirus ni a las copias de seguridad.
- En Outlook web, el nuevo Outlook, Outlook para Mac y Outlook para Android, el control empieza cuando abres el panel: no revisa el buzón por su cuenta.
- En Outlook para Android no comprueba la autenticación del remitente (SPF, DKIM y DMARC), y puede que tampoco los adjuntos ni los códigos QR. Custos te dice qué no ha podido revisar: antes de pagar, comprueba ese correo en el ordenador.
- El texto dentro de las imágenes se lee con un modelo en inglés, así que puede fallar con acentos y letras especiales.

Si quieres proteger también la web, los accesos y las copias, lo hacemos nosotros con el servicio de ciberseguridad para empresas. Y si gestionas webs como profesional, mira NuAnda Vigil.

## Tus correos se quedan contigo

Custos analiza los mensajes en tu dispositivo. Lo que necesita recordar, como los remitentes conocidos y las cuentas aprobadas, lo guarda allí, cifrado, y puedes borrarlo cuando quieras.

Para comprobar la licencia, NuAnda recibe solo el código, la versión del programa y un identificador que no permite saber cuál es tu dirección.

## Qué hace

- **Remitente e identidad.** Compara el nombre con la dirección real, descubre los dominios que imitan a otros y lee los resultados SPF, DKIM y DMARC.
- **Facturas y cuentas bancarias.** Busca los IBAN en el texto, en los PDF y en las imágenes, y te avisa si un proveedor cambia de cuenta.
- **Enlaces y códigos QR.** Enseña adónde llevan de verdad, sin que tengas que abrirlos.
- **Adjuntos disfrazados.** Detecta los archivos que ocultan lo que son, por ejemplo un programa que parece un PDF.
- **Motivos claros.** Cada aviso dice qué ha encontrado, qué gravedad tiene y qué conviene hacer.
- **Análisis en tu dispositivo.** Los correos y los adjuntos no salen de tu equipo para analizarse.

## Para quién es

Para empresas, despachos, comercios y administraciones que reciben facturas y pagos por correo, y para cualquiera que use Outlook y quiera una segunda opinión antes de hacer clic. No hace falta saber de informática.

## Sistemas

Windows, macOS, Android, Web

## Preguntas frecuentes

**¿Funciona con Gmail u otros correos?**  
En Outlook clásico para Windows, sí: revisa cualquier cuenta que tengas configurada. En Outlook web, el nuevo Outlook, Outlook para Mac y Outlook para Android funciona solo con buzones de Microsoft: Microsoft 365 y Outlook.com, también Hotmail, Live y MSN. En esas versiones no revisa cuentas de Gmail ni otras que hayas añadido a Outlook. En el Mac puedes conectar esas otras cuentas por IMAP en el programa aparte; Gmail, iCloud y Yahoo piden una contraseña de aplicación.

**¿Puedo usar Custos en el móvil?**  
Sí, en Outlook para Android. No es una aplicación aparte: es el complemento que añades en Outlook web, y usa la misma licencia del buzón. Las cuentas que apruebas en el ordenador no aparecen en el teléfono, porque se guardan en cada dispositivo.

**¿NuAnda puede leer mis correos?**  
No. El análisis se hace en tu dispositivo, y ni el contenido ni los adjuntos se envían a NuAnda.

**¿Sustituye al antivirus?**  
No. El antivirus protege el ordenador de los programas dañinos. Custos te ayuda a reconocer los correos que intentan engañarte. Se complementan.

**Si el riesgo es bajo, ¿puedo fiarme?**  
Significa que Custos no ha encontrado señales importantes, no que el correo sea seguro. Antes de pagar a una cuenta nueva, confirma siempre por teléfono.

**¿Qué pasa cuando terminan los 3 días de prueba?**  
Custos deja de revisar los correos y te lo dice. No se cobra nada. Si quieres seguir, compras un plan y pegas el código nuevo.

**¿Cómo se cuentan los buzones y los ordenadores?**  
Con el complemento cuenta cada buzón, una sola vez, aunque lo uses en varios equipos y también en el teléfono. Con el programa para Windows o Mac cuenta cada ordenador.

**¿Puedo pasar la licencia a otro ordenador?**  
Sí. Escríbenos y liberamos el anterior.

**¿Qué diferencia hay entre los planes?**  
Solo el número de buzones u ordenadores. Las funciones son las mismas en todos.

**Windows o Mac muestran un aviso al instalar, ¿es normal?**  
Sí. Los instaladores todavía no llevan la firma de Microsoft ni la de Apple, y la primera vez el sistema puede pedirte confirmación. Descárgalos siempre desde el enlace que te enviamos por correo. Con el complemento para Outlook web, el nuevo Outlook y Outlook para Mac no hay que descargar ningún programa.

**¿Es un producto de Microsoft?**  
No. Lo desarrolla NuAnda y funciona con Outlook. Microsoft y Outlook son marcas de Microsoft.

## Novedades

**Versión actual: 0.5.0.** Todas las versiones: [CHANGELOG.md](CHANGELOG.md).

### 0.5.0

- En el Mac conectas tus buzones IMAP y Custos revisa la bandeja de entrada de todos, con un aviso cuando llega un correo peligroso. Las contraseñas se guardan cifradas en tu Mac.
- El control sigue mientras el programa está abierto, también con la ventana cerrada. Los buzones de Microsoft 365 y Outlook.com se revisan con el complemento de Outlook.
- Antes de actualizar en el Mac, sal de Custos con Cmd+Q.

### 0.4.0

- Outlook para Windows: eliminas un correo con un solo clic, sin confirmación. El botón está en la parte superior del panel, bajo los avisos de riesgo y en la ventana que avisa de un correo peligroso.
- El correo no se queda en la carpeta de elementos eliminados. Con Microsoft 365, el servidor puede conservarlo unos días más.

### 0.3.9

- El resultado del control antispam se ve siempre, y la página «Antispam» muestra los detalles.
- Outlook para Windows: puedes eliminar el correo abierto sin que se quede en la papelera. Custos te pide antes una confirmación. Con Microsoft 365, el servidor puede conservarlo unos días más.

## ¿Has encontrado un error o quieres una función?

Abre un aviso en [Issues](../../issues) indicando versión del programa, sistema y qué ha pasado. No pongas contraseñas ni datos de acceso. No publiques en Issues correos, direcciones ni cuentas bancarias reales.

---

© NuAnda SEO Consulting S.L. · [nuanda.es](https://nuanda.es)
