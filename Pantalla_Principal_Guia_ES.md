# Guía de la Pantalla Principal y Resumen de Funciones de Varkeep

> Este documento es el manual oficial que describe la pantalla principal, el seguimiento de garantías, las herramientas y las funciones de seguridad de Varkeep. Última actualización: 24 de diciembre de 2026.

---

## 1. Visión General y Arquitectura Offline-First

Varkeep es un inventario digital y una caja fuerte independientes que controlan los periodos de garantía y devolución, las facturas y las pruebas de propiedad de lo que compra. La versión actual es gratuita: todas las funciones están disponibles sin límites y no hay anuncios ni compras dentro de la aplicación.

- **Sin conexión y almacenamiento local:** Sus registros, facturas y fotos nunca salen de su dispositivo; no existe un servidor de Varkeep, una cuenta de usuario ni una base de datos en la nube. La aplicación no incluye ningún SDK de Firebase, Crashlytics, publicidad ni análisis de terceros (consulte la Política de Privacidad).
- **Caja fuerte local cifrada:** Sus registros se guardan en una base de datos cifrada con AES-256 (SQLCipher). Las fotos de facturas, los documentos y los vídeos se guardan en el almacenamiento privado de la app en su dispositivo.
- **Responsabilidad del usuario y copias de seguridad:** Como sus datos solo existen en su dispositivo, usted es responsable de hacer copias periódicas. Si el dispositivo se pierde, se restablece o se daña, el desarrollador no puede recuperar sus datos. Use **Ajustes > Gestión de Datos > Copia de Seguridad (Exportar)** para guardar un archivo `.vcb` cifrado, con contraseña si lo desea, en el lugar que elija, y **Restaurar (Importar)** para recuperarlo en el mismo teléfono o en uno nuevo.

---

## 2. Barra Superior

- **Calendario:** El icono del calendario abre un calendario mensual con las fechas de vencimiento de las garantías. Toque un día para ver los artículos que vencen ese día. Los documentos y suscripciones que se repiten aparecen en cada periodo.
- **Guía del Usuario y FAQ:** El icono del signo de interrogación abre respuestas sobre copias de seguridad, privacidad, escaneo, informes y más.
- **Ajustes:** El icono del engranaje abre los ajustes (descritos al final de la Sección 8).
- **Modo de selección:** Mantenga pulsada cualquier tarjeta de garantía para empezar a seleccionar. La barra superior muestra cuántos artículos ha seleccionado y le permite moverlos todos a la papelera de una vez o cancelar.

---

## 3. Tarjeta de Productos Registrados

La tarjeta de la parte superior de la lista muestra el valor total de sus artículos registrados.

- **Totales por moneda:** Los importes se suman por separado para cada moneda (por ejemplo ₺, $, €, ¥); las monedas no se convierten entre sí.
- **Desglose:** Toque la tarjeta para mostrar u ocultar el desglose por moneda.

---

## 4. Búsqueda, Orden y Filtros

- **Barra de búsqueda:** Filtra la lista mientras escribe, por nombre de producto o categoría. Incluye un botón para borrar con un toque.
- **Chips de orden:** **Fecha de Adición**, **Fecha de Vencimiento** y **Nombre**. Toque de nuevo el chip activo para invertir el orden.
- **Filtro de moneda:** Muestra **Todos los Productos** o solo los artículos registrados en una moneda.

---

## 5. Tarjetas de Garantía

Cada tarjeta muestra la imagen o el icono del producto, su nombre, la categoría (Electrónica, Ropa y Moda, Hogar y Vida, Automotriz, Cuidado Personal, Otros), el precio y una insignia con la cuenta atrás:

- **Color del tema:** quedan 30 días o más.
- **Amarillo (ámbar oscuro en el tema claro):** quedan menos de 30 días.
- **Rojo:** quedan menos de 3 días. En las últimas 24 horas, la insignia cuenta hacia atrás en horas, minutos y segundos.
- **Rojo oscuro:** la garantía ha vencido.
- **Etiqueta gris «Recibo»:** un registro sin fecha de fin. No muestra cuenta atrás.

Toque una tarjeta para abrir el detalle del producto; manténgala pulsada para iniciar el modo de selección. Las fechas de fin de garantía incluyen el periodo de garantía adicional recibido mediante una transferencia por QR.

---

## 6. Añadir Artículos (Botón +)

El botón `+` de la esquina inferior derecha ofrece tres opciones:

- **Añadir Manualmente:** Un formulario con nombre del producto, icono, precio y moneda, categoría, fecha de vencimiento y **Derecho de Devolución** (de 1 a 90 días, 14 por defecto). Si deja vacía la fecha de fin, el registro se guarda como recibo: su precio cuenta en el valor total y el aviso de devolución funciona, pero no entra en el recuento de garantías, el calendario ni los avisos de vencimiento. Los demás campos son opcionales y están en los recuadros de **Detalles**. Allí, el recuadro **Factura** permite adjuntar hasta 5 fotos o PDF a la vez (las fotos grandes se reducen automáticamente; los PDF, hasta 50 MiB), además de una imagen del producto y un vídeo de prueba; también anota dónde guarda la copia física. El **Modo de Entrada Continua** mantiene el formulario abierto tras guardar para introducir varios artículos seguidos.
- **Añadir con una frase:** En el campo situado sobre el formulario, escriba lo que sepa en cualquier orden, p. ej. *Nevera 24 meses 1.200 €*. Varkeep reconoce el nombre, el precio, las fechas de compra y vencimiento, el plazo de devolución y el lugar donde lo guarda, y completa los campos mientras escribe. Revíselos antes de guardar. Este campo está en pruebas. También puede tocar **Dictar** y hablar; su voz se convierte en texto solo en su teléfono, y la función está desactivada en los teléfonos que no lo permiten.
- **Captura de garantía:** Fotografíe o elija un recibo, una factura o un documento de garantía. El texto se lee en su dispositivo y se sugieren el nombre del producto, el precio, la moneda y las fechas; los valores que no aparecen claramente se marcan como "Estimado". Compare siempre los campos con el original antes de guardar. La imagen escaneada se añade a los documentos del artículo.
- **Restaurador de Recibos Térmicos:** Hace más legibles los recibos térmicos desvaídos (elimina sombras y manchas y separa los trazos débiles del ruido de la foto antes de oscurecerlos; no puede recuperar el texto que ha desaparecido por completo) y guarda los resultados en su propio archivo.

Al desplazarse hacia abajo aparece un botón para volver al principio de la lista.

---

## 7. Detalle del Producto

- **Facturas y documentos:** Todas las fotos y PDF adjuntos; toque uno para verlo a tamaño completo o abrir el PDF.
- **Posible Devolución Activa:** Muestra los días que quedan del plazo de devolución que introdujo. Las condiciones de devolución varían según el país y la categoría.
- **Vídeo de prueba:** Reproduzca o descargue el vídeo de prueba con marca de tiempo.
- **Añadir al calendario:** Envía la fecha de vencimiento a la aplicación de calendario del teléfono como evento listo. También está en la página de edición de cada documento.
- **Historial de Servicio:** Añada registros de servicio técnico con título, descripción y coste.
- **Menú de opciones:** **Editar**, **Compartir / Anuncio de Venta** (copia un texto de venta listo para usar), **Crear Certificado PDF**, **Compartir Video de Prueba**, **Enviar por QR** (a otro teléfono), **¿Dónde está la copia física?** y **Eliminar** (mueve el artículo a la papelera).

---

## 8. Barra de Navegación Inferior

- **Garantías (Inicio):** Su lista de inventario y la tarjeta de Productos Registrados.
- **Documentos:** Controle documentos y fechas que vencen, como la ITV, el pasaporte, contratos o mantenimientos. Cada registro tiene título, categoría, etiqueta corta opcional, fecha de vencimiento, antelación del aviso, nota y hasta 5 fotos o PDF. Los registros mensuales y trimestrales, como las suscripciones, se renuevan solos. Mantenga pulsado un registro para seleccionar varios documentos y eliminarlos a la vez.
- **Análisis:** Valor Total de Productos, Vencimientos Próximos, número de artículos, Vida Promedio de Garantía, Artículo Más Valioso, Distribución por Categoría y Entradas Mensuales de los últimos 6 meses. Los recibos se cuentan aparte de las garantías. Todos los cálculos se hacen en su dispositivo.
- **Herramientas:**
  - **Recibir por QR:** Escanee el código QR del teléfono emisor para añadir el artículo. El código QR contiene, de forma legible, el nombre del producto, el precio, la moneda, las fechas, el periodo de garantía adicional y la categoría; las fotos y los documentos no se transfieren. El código vale 10 minutos; no está firmado y no demuestra quién lo envió. Añada solo códigos que le muestre alguien que conozca.
  - **Restaurador de Recibos Térmicos**
  - **Compartir la lista de productos:** Comparte todos sus productos en un archivo PDF o Excel (CSV).
  - **Vídeo de tus cosas** explica la función de vídeo de prueba; **Color de la aplicación** aplica al instante el color que toque.
  - **Calculadora de Plazos y Fechas:** Suma 14 días, 6 meses o 1, 2, 3, 5 o 10 años a una fecha de inicio y muestra la fecha final y los días restantes; puede guardar el resultado como nueva garantía o documento.
- **Ajustes (icono del engranaje, arriba a la derecha):**
  - **General:** Tema (predeterminado del sistema, claro, oscuro), Acento del Tema, Fondo Animado, Idioma, Notificaciones y Ajustes de recordatorios.
  - **Gestión de Datos:** Bloqueo de la aplicación (huella, rostro o bloqueo de pantalla), Copia de Seguridad (Exportar), Restaurar (Importar), Papelera de Reciclaje (restaurar o eliminar definitivamente) y Borrar Todos los Datos (pide confirmación dos veces).
  - **Acerca de:** Reportar error y comentarios, Términos Legales y Privacidad, y Versión.

---

## 9. Notificaciones y Widget de la Pantalla de Inicio

- **Recordatorios:** Con el permiso de notificaciones, Varkeep le avisa 30, 7, 3 y 1 día antes de que termine una garantía y el último día, 2 días antes de que termine un plazo de devolución y periódicamente para que haga una copia de seguridad. Los consejos y mensajes de temporada llegan como máximo dos veces por semana. Algunos teléfonos detienen las aplicaciones que no se abren durante mucho tiempo; **Ajustes > Ajustes de recordatorios** muestra qué está bloqueado y le lleva a la pantalla correcta.
- **Avisos de documentos:** Para los registros de Documentos, Varkeep le avisa con la antelación que elija, 7 días y 1 día antes y el día del vencimiento.
- **Widgets:** Puede añadir tres widgets a la pantalla de inicio: **Resumen** (cuántos artículos están seguros, próximos a vencer o vencidos), **Próximos Vencimientos** (los registros que vencen antes; toque una fila para abrirlo) y **Acciones Rápidas** (escanear un recibo, añadir una garantía o un documento). Usan el color elegido en la aplicación.

---

## 10. Notas de Seguridad

- **Dispositivos rooteados:** Si se detectan indicios de acceso root, Varkeep muestra una advertencia; puede continuar bajo su propio riesgo o salir.
- **Bloqueo de la aplicación:** Si está activado, Varkeep pide confirmación en cada inicio y tras más de un minuto en segundo plano. La comprobación la realiza Android. Los widgets de inicio no se bloquean.
- **Clave de cifrado perdida:** Si la clave de cifrado del teléfono deja de estar disponible, Varkeep conserva los registros ilegibles en una carpeta aparte y ofrece restaurar una copia de seguridad o empezar con una caja fuerte vacía.

---

## 11. Soporte y Comentarios

- Use **Ajustes > Acerca de > Reportar error y comentarios** para enviar un informe de error o una sugerencia (hasta dos al día). Su aplicación de correo se abre con su mensaje y datos básicos del dispositivo y de la versión de la app; desde allí usted lo envía al desarrollador.
- También puede contactar con el desarrollador a través de la ficha verificada de Google Play Store.
- *Para protegerse de rastreadores de spam y bots automáticos, esta guía no publica direcciones de correo en texto plano.*
