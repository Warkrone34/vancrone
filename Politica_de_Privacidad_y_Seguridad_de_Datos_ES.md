# Política de Privacidad y Seguridad de Datos

> Este documento es la declaración completa en español sobre los principios de tratamiento de datos, medidas de seguridad y estándares de privacidad de la aplicación Varkeep. Última actualización: 25 de diciembre de 2026.

**Nota de versión:** Varkeep se llamaba antes Vancrone. Este documento describe la versión 1.2.0 y posteriores. La versión 1.1.7 y anteriores tienen permiso de internet y contienen Google Firebase Crashlytics: cuando se produce un error, la traza de pila, el modelo del dispositivo, la versión de Android y de la app, un identificador aleatorio de instalación y la hora del error se recopilan automáticamente para corregir errores y se envían a Google (Google Ireland Limited / Google LLC), que también tiene servidores en el extranjero; se conservan 90 días y no incluyen sus registros. En esas versiones puede desactivarlo en Ajustes > Acerca de, con el interruptor de informes de fallos; al actualizar a 1.2.0, esta recopilación termina por completo.

## 1. Introducción

Esta Política de Privacidad describe el tratamiento de la información en relación con la aplicación Varkeep para Android. Hemos fundamentado esta política en una premisa incuestionable: Nosotros, el Desarrollador, no vemos, no recopilamos ni almacenamos su inventario personal, recibos, garantías o fotografías. Esta política detalla el alcance de dicho principio, los datos técnicos limitados que se recopilan a través de los servicios de Google integrados en la app y la información que usted decide enviar mediante el formulario de comentarios.

Responsable del Tratamiento: Varkeep ha sido desarrollada y publicada por Ömer Faruk SAĞLAM, desarrollador independiente individual (en adelante, el "Desarrollador") y responsable del tratamiento. Puede contactar con el Desarrollador en vancrone.app@gmail.com; los datos verificados de publicación se encuentran en la ficha de Varkeep en Google Play Store. Dado que sus registros de garantía, facturas y fotos se conservan exclusivamente en el almacenamiento local sin conexión de su propio dispositivo, el Desarrollador nunca recibe este contenido ni actúa como responsable del tratamiento del mismo. El Desarrollador solo actúa como responsable respecto a los datos limitados descritos en la Sección 7: los mensajes que envíe por correo de comentarios.

## 2. Nuestro Enfoque: Privacidad y Funcionamiento Local por Diseño (Offline-First)

Varkeep ha sido concebida bajo una arquitectura "offline-first". No existe ningún servidor central de Varkeep que guarde, clasifique o tenga acceso a los productos, importes, fechas, notas, fotos de facturas o vídeos de prueba que usted registre. Esta es una decisión de diseño técnico orientada a la privacidad ("privacidad desde el diseño").

## 3. Datos que No Recopilamos

Bajo ninguna circunstancia recopilamos, transmitimos, visualizamos, vendemos ni alquilamos:

- Registros de inventario y garantías (artículos, precios, plazos, periodos de devolución, registros de servicio, notas);
- Registros de documentos y vencimientos (por ejemplo ITV, pasaporte, contratos o mantenimiento) y sus archivos adjuntos;
- Fotografías de facturas, tiques o vídeos probatorios de la caja fuerte;
- Resúmenes de valor total, categorías y fechas de vencimiento calculados por la app en su dispositivo.

Estos datos son creados exclusivamente por usted y residen en su dispositivo hasta que decida exportarlos o compartirlos por su cuenta.

## 4. Datos Almacenados Localmente en su Dispositivo

Sus registros (nombres de productos, precios, fechas, periodos de devolución, registros de servicio, registros de documentos y vencimientos, y notas sobre dónde guarda los documentos físicos) se almacenan en una base de datos local cifrada con AES-256 mediante SQLCipher. La clave de la base de datos se genera en su dispositivo y se guarda en EncryptedSharedPreferences, protegida por una clave del Android Keystore (respaldada por hardware en los dispositivos compatibles). Las fotos de facturas, imágenes de productos y vídeos de prueba se guardan en el almacenamiento privado de la app, que Android aísla de otras apps y protege con el cifrado de almacenamiento del propio dispositivo; Varkeep no aplica una capa de cifrado adicional a estos archivos multimedia. En un dispositivo rooteado, otras apps podrían eludir estas protecciones. La sección Documentos no solicita números de identidad, información de salud ni otros datos sensibles, y desaconsejamos introducirlos. Si lo hace, permanecen únicamente en su dispositivo.

Bloqueo de la aplicación y calendario: Si activa el bloqueo en Ajustes, la comprobación la realiza Android. Varkeep nunca ve ni guarda su huella, su rostro ni su bloqueo de pantalla; solo sabe si la comprobación fue correcta. «Añadir al calendario» abre la aplicación de calendario del teléfono con el nombre y la fecha de vencimiento del registro; Varkeep no puede leer su calendario. Si guarda el evento, se rige por las normas de la aplicación de calendario elegida y puede copiarse a la nube si ese calendario está sincronizado.

Cámara y micrófono: La cámara se usa solo cuando usted inicia una foto, un escaneo de documento o de código QR o un vídeo de prueba; el micrófono, solo mientras graba un vídeo de prueba o cuando toca «Dictar» en el campo «¿Qué has comprado?». El dictado usa el reconocimiento de voz en el dispositivo de Android: Varkeep no graba ni guarda su voz y solo recibe el texto resultante. Si su teléfono no ofrece reconocimiento en el dispositivo (versiones anteriores a Android 12 y algunos modelos), Varkeep no recurre a un reconocimiento en línea y mantiene el dictado desactivado. Si un idioma necesita un paquete de voz sin conexión, lo descarga el propio Android. El botón de micrófono de su teclado pertenece a la aplicación de teclado y se rige por las normas de privacidad de esta.

## 5. Copia de Seguridad Manual Cifrada mediante Storage Access Framework (SAF)

Varkeep no contiene integración con la API de Google Drive ni dispone de servidores en la nube. En su lugar, proporciona un mecanismo de copia de seguridad local a través de Storage Access Framework (SAF) de Android:

- Exportación Cifrada Manual: Al crear una copia de seguridad en Ajustes, su base de datos, los archivos multimedia de sus garantías (fotos de facturas, imágenes de productos, vídeos de prueba) y las imágenes guardadas con el Restaurador de Recibos Térmicos se empaquetan y cifran en un único archivo (.vcb) con AES-256-GCM.
- Contraseña de Copia Opcional: Si establece una contraseña, la clave de cifrado se deriva de ella (PBKDF2-HMAC-SHA256, 600.000 iteraciones) y el archivo no puede abrirse sin ella. El Desarrollador no puede recuperar una contraseña olvidada. Si no establece contraseña, el archivo se cifra con una clave integrada en la app: podrá restaurarlo en cualquier dispositivo, pero cualquier persona que obtenga tanto el archivo como la app Varkeep también podrá abrirlo. Recomendamos usar una contraseña, sobre todo si guarda la copia en una ubicación compartida o en la nube.
- Control Absoluto del Usuario: Este archivo se guarda estrictamente en la ubicación seleccionada por usted mediante el selector SAF de Android (memoria interna, tarjeta SD, memoria USB u ordenador).
- Cero Acceso del Desarrollador: Varkeep nunca envía este archivo a servidores del Desarrollador ni a nubes externas. La custodia, traslado y conservación de esta copia corresponde por entero al usuario.

## 6. Servicios de Terceros Utilizados por Varkeep

Varkeep no solicita el permiso de internet de Android, por lo que la app en sí no puede enviar ni recibir datos por la red. De los componentes de Google siguientes, las funciones que ofrecen los servicios de Google Play se ejecutan aparte de Varkeep, en un proceso propio de Google.

- Informes de fallos / análisis de terceros (NINGUNO desde v1.2.0): A partir de la versión 1.2.0, Google Firebase Crashlytics y el complemento google-services se han eliminado por completo de la aplicación. La app no contiene SDK de informes de fallos, análisis ni publicidad de terceros.
- Google ML Kit y servicios de Google Play — Escaneo de Facturas en el Dispositivo (OCR), Escáner de Documentos y de QR: El modelo de reconocimiento de texto para español, inglés, alemán y turco está incluido en la app y funciona en su teléfono. El escáner de documentos, el escáner de QR y el modelo que se descarga solo si elige chino o japonés los proporcionan los servicios de Google Play. Sus imágenes y textos se procesan en su teléfono y no se suben a servidores de Google. Los servicios de Google Play pueden enviar a Google información limitada del dispositivo y de diagnóstico sobre el uso de estas funciones (como el modelo, identificadores del dispositivo o de instalación y métricas de rendimiento y errores) conforme a la Política de Privacidad de Google; no incluye sus imágenes ni textos y no llega al Desarrollador.
- Anuncios y compras (NINGUNO): Varkeep no muestra anuncios, no contiene SDK publicitarios, no ofrece compras dentro de la app y no se conecta a la Facturación de Google Play.
- Ventana de valoración de Google Play: Tras un tiempo de uso puede aparecer la ventana de valoración del propio Google Play. Su puntuación y su comentario van directamente a Google Play; Varkeep no sabe qué hizo usted en esa ventana.

## 7. Ausencia de Infraestructura de Servidores; Formulario de Comentarios

Varkeep no dispone de servidores propios. El Desarrollador no mantiene ningún backend, cuentas de usuario ni bases de datos remotas para sus registros. Aparte de los servicios de Google descritos en la Sección 6, los datos solo salen de su dispositivo cuando usted lo inicia:

- Comentarios: Cuando toca Enviar en Ajustes > "Reportar error y comentarios", la app no transmite nada por sí misma; abre su propia aplicación de correo con un correo preparado para vancrone.app@gmail.com que contiene su mensaje, el fabricante y modelo del dispositivo, la versión de Android y la versión de la app. Puede revisarlo y editarlo antes de enviarlo; solo llega al buzón de Gmail (Google) del Desarrollador, junto con su dirección de correo, si usted lo envía desde su propia cuenta de correo. Esta información se usa solo para responderle y corregir el problema notificado, y se conserva únicamente el tiempo necesario para ello. No incluya datos personales sensibles en sus mensajes.
- Exportación y Uso Compartido: Los informes PDF/CSV, las copias de seguridad y los archivos que comparta solo llegan al destino que usted elija.
- Enviar por QR: El código contiene el nombre del producto, el precio, la moneda, las fechas, el periodo de garantía adicional y la categoría, y se crea solo cuando usted abre esa pantalla. Cualquiera que vea el código puede leerlo; por eso vale 10 minutos y se bloquean las capturas de pantalla mientras se muestra.

## 8. Medidas de Seguridad

Además del cifrado local AES-256 de la base de datos, Varkeep utiliza consultas parametrizadas para evitar inyecciones SQL, decodifica y reduce las imágenes en el dispositivo antes de pasarlas al motor OCR local, verifica la integridad de las copias antes de restaurarlas (cifrado autenticado AES-GCM y sumas de comprobación SHA-256 de los archivos) y le avisa si detecta indicios de acceso root. Ningún sistema de seguridad es infalible, y usted sigue siendo responsable de la seguridad de su dispositivo.

## 9. Conservación de Datos y Control del Usuario

Dado que los datos radican en su terminal, el control es exclusivamente suyo:

- Opción "Borrar Todos los Datos": Elimina de forma permanente e irreversible todos los registros de garantía, servicio, documentos y vencimientos de la base de datos cifrada junto con sus fotos de facturas, imágenes de productos y vídeos de prueba. También elimina las imágenes guardadas con el Restaurador de Recibos Térmicos, así como los archivos multimedia sin registro asociado y las capturas temporales de la cámara que queden en el almacenamiento privado de la aplicación.
- Desinstalación de la Aplicación: Ocasiona el borrado íntegro y definitivo de los directorios de datos de la aplicación en el dispositivo.
- El Desarrollador no conserva copias de sus registros; la recuperación de información borrada es técnicamente imposible. Las copias de seguridad exportadas permanecen donde las guardó hasta que usted las elimine.
- Los mensajes de comentarios se conservan solo durante el plazo indicado en la Sección 7.

## 10. Privacidad de Menores

Varkeep no está dirigida a menores de 13 años y no recopila datos de menores de forma intencionada.

## 11. Opciones del Usuario

- Anuncios e ID de publicidad: La versión actual no muestra anuncios ni recopila su ID de publicidad.
- Informes de fallos (v1.2.0): Al haberse eliminado Firebase Crashlytics, ya no se necesita un interruptor dentro de la app. Los diagnósticos de Android Vitals dependen únicamente de sus ajustes de Android y Google Play.
- Copias de seguridad: Puede exportar, proteger con contraseña o restaurar una copia cifrada (.vcb) en cualquier momento mediante SAF desde el menú de Ajustes.
- Supresión de datos: Accesible en cualquier momento mediante Ajustes > "Borrar Todos los Datos".

## 12. Transferencias Internacionales de Datos

La app en sí no transfiere datos al extranjero. Si nos escribe un correo, su mensaje se guarda en el buzón de Gmail del Desarrollador, en la infraestructura de Google, cuyos servidores pueden estar fuera de su país (incluidos los Estados Unidos); el nivel de protección allí puede no ser equivalente al de su país. Esto se limita a la correspondencia ocasional que usted inicia y a lo que usted escribe. Si no lo desea, no envíe ningún correo: todas las funciones de la app están disponibles sin contactarnos. Los datos que tratan Google Play y los servicios de Google Play se rigen por las condiciones de Google.

## 13. Derechos de Privacidad

En virtud del RGPD y normativas similares, le asisten derechos de acceso, rectificación, supresión y oposición. Al encontrarse sus registros únicamente en su teléfono, puede ejercer dichos derechos sobre ese contenido directamente desde la aplicación. Para mensajes de comentarios, escriba a vancrone.app@gmail.com.

## 14. Disposiciones Específicas por Región

- EEE, Reino Unido y Suiza: La base jurídica para responder a los comentarios que envíe es el interés legítimo (Art. 6.1.f del RGPD). Puede oponerse al tratamiento basado en el interés legítimo y acudir a su autoridad de control.
- Estados Unidos: No se realiza venta ni intercambio de datos personales en los términos de la CCPA.
- Turquía: Sus derechos con arreglo al Art. 11 de la KVKK pueden ejercerse por correo en vancrone.app@gmail.com; las solicitudes se resuelven gratuitamente en un máximo de 30 días. Los detalles figuran en el Aviso de Privacidad KVKK.

Varkeep es administrada por un desarrollador individual; las consultas generales por correo electrónico se atienden de buena fe y en plazos razonables según la disponibilidad de desarrollo.
