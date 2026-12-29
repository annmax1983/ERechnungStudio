# E-Rechnung Studio

**XRechnung y PDF de factura, hechos en tu navegador.**

[English](../README.md) | [中文](README_zh.md) | [Deutsch](README_de.md) | Español | [日本語](README_ja.md) | [Français](README_fr.md)

E-Rechnung Studio es una extensión para Chrome / Edge (Manifest V3) que crea facturas directamente en el navegador: XML **XRechnung 3.0 (UBL 2.1, EN 16931)** estructurado y un **PDF A4** legible. Los datos de empresa, clientes, facturas y archivos generados permanecen en tu dispositivo. Sin cuenta, sin subidas, sin telemetría.

## Qué hace

- **Datos de empresa y cuenta bancaria** — emisor, persona de contacto, número fiscal / NIF-IVA, IBAN/BIC, condiciones de pago y formato del número de factura.
- **Clientes** — crea, edita y busca clientes; al emitir, sus datos se copian como instantánea en la factura. Cada cliente muestra historial de facturas e importes pendientes.
- **Plantillas de servicio** — guarda líneas recurrentes una vez e insértalas en el editor con un clic.
- **Editor de facturas** con vista previa A4 en vivo, vista previa real del PDF y totales en vivo:
  - Líneas con descripción, cantidad (admite decimales), unidad, precio unitario e IVA del 19 %, 7 % o 0 %.
  - Fecha de servicio o periodo de servicio, vencimiento, referencia de pedido, referencia del comprador / Leitweg-ID.
  - **Régimen de pequeños empresarios (§ 19 UStG)**: IVA 0 %, categoría E, nota automática y campo opcional de facturación del año anterior para la comprobación del límite legal.
  - **Inversión del sujeto pasivo (B2B UE / § 13b UStG)**: IVA 0 %, categoría AE con `VATEX-EU-AE`, comprueba ambos NIF-IVA.
  - **Facturas de anulación (Storno)** — tipo 381, cantidades e importes negativos, referencia a la factura original y nota propia. La original no cambia y queda marcada como anulada. Las anulaciones no consumen cuota gratuita.
- **Emitir y descargar** — asigna el número (salta números ya usados y avanza el contador tras un número manual), escribe `<número>_Rechnung_<cliente>.xml` y `.pdf`, y guarda ambos de forma inmutable en tu dispositivo.
- **GiroCode en el PDF** — código QR de pago SEPA (EPC069-12) con importe y concepto, escaneable por apps bancarias.
- **Recordatorio de pago** — para facturas abiertas, un PDF de una página con referencia a la factura, importe pendiente, nuevo vencimiento a siete días, datos bancarios y GiroCode.
- **Validación antes de emitir** — campos obligatorios (§ 14 UStG / XRechnung), fechas, números duplicados, suma de control IBAN, formato y dígito de control del NIF-IVA alemán (ISO 7064 MOD 11,10), totales y redondeo.
- **Lista de facturas** — búsqueda, filtros (Abiertas / Vencidas / Pagadas / Emitidas / Borradores), estado pagado, vencidas en rojo y resumen anual (neto, bruto, importes abiertos y vencidos; progreso del límite § 19, con facturación del año anterior si se indica). Los borradores se editan y eliminan; las facturas emitidas no cambian y pueden copiarse o anularse como nuevos borradores.
- **Archivo anual y exportación** — ZIP por año con XML, PDF y resumen CSV; exportación CSV completa de todas las facturas para tu asesor (21 columnas, UTF-8 con BOM); copia de seguridad JSON completa con XML y PDF, con recordatorio si no se ha hecho copia en 30 días.
- **Seis idiomas de interfaz** — alemán, inglés, español, francés, japonés y chino. Los documentos de factura (PDF y XML) siguen en alemán, conforme al texto legal.

## Privacidad y permisos

| Permiso | Para qué se usa |
|---|---|
| `storage` | Guardar datos de empresa, clientes, contadores, ajustes y estado de licencia en local |
| `unlimitedStorage` | Registros de facturas locales más grandes y el logotipo de empresa |
| `downloads` | Descargar XML, PDF, recordatorio, CSV, archivo ZIP y copia JSON |
| `https://api.annmax1983.com/*` | Solo activación y validación de licencia |

- Sin content scripts, sin acceso a las páginas que visitas, sin permisos `tabs` ni `scripting`.
- Sin analíticas, sin telemetría, sin cuenta. Las funciones gratuitas no hacen ninguna petición de red.
- Sin código remoto: todos los scripts y `pdf-lib` van incluidos en el paquete (CSP `script-src 'self'`).

## Gratis vs Pro

- **Gratis** — hasta 3 facturas emitidas por mes natural (Europe/Berlin). Incluye todas las funciones principales: editor, XML XRechnung y PDF, GiroCode, Storno, recordatorio de pago, exportación CSV, archivo anual y copia de seguridad. Los borradores son ilimitados y las anulaciones no consumen cuota.
- **Pro** — facturas ilimitadas y logotipo de empresa en la factura y el PDF. Licencia única, sin suscripción.

La licencia se comprueba como máximo cada dos horas. Sin clave de licencia no se hace ninguna petición de red; si el servidor no responde, una licencia en caché no caducada sigue funcionando.

## Compilación

```bash
npm install
npm test                  # node --test tests/*.test.mjs — 75 pruebas
npm run locales           # regenerar _locales/<lang>/messages.json desde scripts/locales-data.mjs
npm run locales:check     # comprobar los seis idiomas (claves, marcadores, longitudes)
npm run icons             # generar icons/icon{16,32,48,128,220}.png
npm run build             # minificar, comprobar y escribir publish/erechnung-studio-v<version>.zip
```

`npm run build` se niega a crear el paquete si las versiones no coinciden, si falta un archivo referenciado por el manifest o una página empaquetada, si a un idioma le falta una clave o si una clave `data-i18n` usada en HTML/JS no tiene mensaje.

## Capturas para la tienda

```bash
node tools/shoot.js
```

Genera cinco capturas de 1280×800 (tamaño de Chrome Web Store y Edge Add-ons), `promo.png` de 1400×560 y `erechnung-promo.png` de 440×280. Cada captura es la página real del espacio de trabajo con `chrome.*` respondido por `tools/harness/mock-chrome.js`; Chrome 137+ rechaza `--load-extension` desde la línea de comandos, así que la extensión nunca se instala de verdad. `promo.html` es la pieza de 1400×560.

## Páginas

`index.html` (página de presentación) y `privacy-policy.html` se publican con la ficha de la tienda. Ambos llevan su propio modelo en seis idiomas y un pequeño renderizador. Los textos están en `tools/make-pages.js`; ejecuta `node tools/make-pages.js` para regenerarlas desde `tools/templates/`: edita los datos, no el marcado generado. `promo.html` es la pieza promocional de 1400×560.

## Estructura

```
manifest.json         manifest MV3 (permisos, iconos, popup, service worker)
background.js         service worker: abre la pestaña del espacio de trabajo
license.js            cliente de licencia (activar / validar / caché)
lib/format.js         formato y análisis alemán, importes en céntimos enteros
lib/iban.js           validación, formato y normalización de IBAN
lib/calc.js           cálculo de líneas e impuestos, redondeo, § 19, inversión del sujeto pasivo, Storno
lib/numbering.js      formato de numeración y contadores por año
lib/validate.js       campos obligatorios, fechas, reglas fiscales, IBAN y NIF-IVA
lib/vatid.js          formato y dígito de control del NIF-IVA alemán (ISO 7064 MOD 11,10)
lib/xml-ubl.js        serialización XRechnung 3.0 UBL 2.1
lib/pdf.js            PDF con pdf-lib, GiroCode y recordatorio de pago
lib/insights.js       vencimiento, resúmenes de clientes, recordatorio de copia, límites § 19
lib/storage.js        chrome.storage.local + IndexedDB para facturas y archivos
lib/backup.js         copia y restauración JSON completa
lib/csv.js            exportación CSV de todas las facturas
lib/quota.js          cuota mensual gratuita (Europe/Berlin)
lib/girocode.js       carga útil GiroCode EPC069-12
lib/zip-store.js      escritor ZIP para el archivo anual
lib/i18n.js           interfaz en seis idiomas con chrome.i18n y respaldo en alemán
lib/vendor/           pdf-lib y qrcode-generator incluidos
app/                  espacio de trabajo: lista, editor, clientes, ajustes, licencia, ayuda
popup/                popup de barra: entrada, cuota, facturas recientes, licencia
_locales/             seis idiomas de interfaz (generados desde scripts/locales-data.mjs)
icons/                iconos de la extensión
scripts/              build, iconos, datos y generador de idiomas
tests/                pruebas node --test
store-listing/        seis descripciones de tienda
screenshots/          capturas y piezas promocionales
tools/                harness de capturas, plantillas y generador de páginas
languages/            README_de / es / fr / ja / zh
```

## Límites conocidos

- Los documentos de factura (PDF y XML) siguen en alemán independientemente del idioma de la interfaz.
- Esta versión genera XML XRechnung y un PDF separado. ZUGFeRD (PDF/A-3 con XML CII incrustado) no está incluido.
- No se incluye el validador KoSIT y XRechnung 4.0 aún no está implementado; revisa tus XML con tu asesor o el validador oficial si necesitas validación formal.
- La extensión no envía facturas por correo ni las guarda en la nube; escribe archivos en tu carpeta de descargas.
- Chrome y Microsoft Edge de escritorio (Manifest V3, Chrome 116+). Sin relación con Google ni Microsoft.
- E-Rechnung Studio ayuda a crear y comprobar facturas; no es asesoramiento fiscal ni jurídico. La conservación y el archivo legal de las facturas siguen siendo tu responsabilidad.

Más herramientas y soporte: https://annmax1983.com/extensions/erechnung
