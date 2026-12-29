<p align="center"><img src="assets/readme/icon-v2.png" width="88" height="88" alt="NFC Studio"></p>

<h1 align="center">NFC Studio</h1>

<p align="center"><strong>Lee. Comprende. Escribe.</strong></p>
<p align="center">Herramientas NFC prácticas para Android.</p>

<p align="center"><a href="https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=read_write_es">Descargar en Google Play</a> · <a href="https://apps.51cloud.de/nfc-studio/">Sitio web</a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · Español · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.ar.md">العربية</a> · <a href="README.ru.md">Русский</a></p>

<p align="center">
  <a href="assets/readme/en-US/read.png"><img src="assets/readme/en-US/read.png" width="31%" alt="NFC Studio — read tags on phone"></a>
  <a href="assets/readme/en-US/write.png"><img src="assets/readme/en-US/write.png" width="31%" alt="NFC Studio — write tags on phone"></a>
  <a href="assets/readme/en-US/tools.png"><img src="assets/readme/en-US/tools.png" width="31%" alt="NFC Studio — tools on phone"></a>
</p>

<p align="center"><a href="assets/readme/en-US/tablet.png"><img src="assets/readme/en-US/tablet.png" width="72%" alt="NFC Studio — write tags on tablet"></a></p>

<p align="center"><sub>Vista previa en móvil y tableta. Pulsa para ampliar; el aspecto y la disponibilidad pueden variar según la versión.</sub></p>

## Trabaja con tus etiquetas

NFC Studio muestra tecnologías, capacidad, estado de escritura y registros NDEF. Escribe texto, enlaces, Wi-Fi o contactos en etiquetas compatibles y verifica el resultado mediante una nueva lectura. El historial, las plantillas y las etiquetas con nombre se guardan en el dispositivo, sin crear una cuenta. Importa contenido QR compatible y mueve datos locales con JSON.

> **Solo con autorización**
>
> La lectura de memoria no elude protecciones. El JSON de diagnóstico puede incluir NDEF sin procesar y, si se elige, el UID completo. Lee sectores autorizados de MIFARE Classic (Pro) y páginas NTAG213/215/216 con tus credenciales. Compara dos lecturas y revisa la exportación en texto sin cifrar. Consulta bloques NFC-V y páginas Ultralight EV1. Confirma cada APDU ISO-DEP solo en tarjetas de prueba autorizadas. Los comandos pueden modificar o bloquear la tarjeta.
>
> La lectura autorizada de páginas NTAG no requiere Pro. La escritura autenticada requiere Pro, credenciales válidas y una etiqueta compatible.

**EN** · [Wi-Fi para invitados](https://apps.51cloud.de/nfc-studio/#section-2-en) · [Menú mediante URL](https://apps.51cloud.de/nfc-studio/#section-3-en) · [Tarjeta de visita](https://apps.51cloud.de/nfc-studio/#section-4-en) · [Problemas de escritura](https://apps.51cloud.de/nfc-studio/#section-5-en)

[Escritura por lotes con Pro · Google Play](https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=batch_es)

## Primeros pasos

1. Instala la aplicación en un dispositivo con NFC y Android 7.0 o posterior.
2. Activa NFC, abre la aplicación en primer plano y acerca la etiqueta a la antena.
3. Revisa el contenido. Para escribir, utiliza una etiqueta compatible y escribible, sin moverla hasta terminar la verificación.

La compatibilidad depende de la versión, el hardware, la capacidad y las restricciones de acceso. No clona UID, extrae claves ni elude la autenticación. Copiar datos compatibles no reproduce una credencial protegida.

## Gratis y Pro

La lectura, escritura NDEF estándar, verificación, historial, plantillas y copias JSON son gratuitas. Pro añade escritura por lotes, comparación, informes CSV/PDF, escritura autenticada compatible y herramientas NTAG21x/MIFARE Classic. No muestra banners mientras Pro está activo.

La aplicación principal ofrece una prueba de siete días que tú activas y una compra permanente de pago único. La prueba no requiere pago ni cobra al finalizar. La suscripción anual se renueva automáticamente salvo cancelación en Google Play. Los planes disponibles y precios locales se muestran antes de comprar. Restaura compras con la cuenta original de Play.

## Datos y ayuda

El contenido NFC se procesa localmente. Mostrar el UID completo y guardar todo el contenido están desactivados por defecto. El historial se conserva 30 días y se limpia al iniciar; las plantillas y etiquetas guardadas permanecen hasta que las elimines. Los análisis de uso e informes de fallos son opcionales y están desactivados por defecto. Publicidad, pagos y diagnósticos de ML Kit pueden utilizar servicios de Google; Pro no elimina todos los SDK.

La interfaz y las introducciones admiten inglés, chino, japonés, alemán, español, portugués, indonesio, árabe y ruso. Guías en [inglés](docs/getting-started.md) y [chino simplificado](docs/zh-CN/getting-started.md); preguntas frecuentes en [inglés](docs/faq.md) y [chino simplificado](docs/zh-CN/faq.md).

[Informa de un problema](https://github.com/hienao/NFC-Studio/issues/new?template=bug_report.yml) o [sugiere una función](https://github.com/hienao/NFC-Studio/issues/new?template=feature_request.yml) en inglés o chino. No publiques UID, contenido personal, contraseñas, claves ni copias reales. [Contribuir (EN/ZH)](CONTRIBUTING.md) · [Cambios (EN/ZH)](CHANGELOG.md).

Este repositorio contiene presentación, documentación y comentarios. El código de la aplicación es privado; no concede una licencia de código abierto para la aplicación ni sus recursos.

[Sitio web (EN/ZH/JA/DE)](https://apps.51cloud.de/nfc-studio/) · [Privacidad (EN/ZH/JA/DE)](https://hienao-apps.pages.dev/nfc-studio/privacy/) · [Soporte](mailto:shiwentao666@gmail.com)
