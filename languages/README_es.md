# E-Rechnung Studio — XRechnung y PDF

[English](../README.md) | [Deutsch](README_de.md) | Español | [Français](README_fr.md) | [日本語](README_ja.md) | [中文](README_zh.md)

Extensión de Chrome (Manifest V3) para crear **XRechnung 3.0 (UBL 2.1 / EN 16931)** y **PDF de facturas** legibles directamente en el navegador. Todos los datos —datos de la empresa, clientes, facturas, archivos XML y PDF— permanecen en tu dispositivo. Sin cuenta, sin subidas, sin telemetría.

Para freelancers, autónomos y pequeñas empresas que facturan a clientes empresariales y organismos públicos, sin suscribirse a un software de contabilidad mensual.

> Chrome / Edge · Manifest V3 · Procesamiento local · Permisos mínimos

## Funciones

- **Datos de empresa y datos bancarios**: remitente, persona de contacto, número fiscal/NIF-IVA, IBAN/BIC, condiciones de pago, formato de numeración
- **Gestión de clientes**: crear, editar y buscar clientes; al emitir se copian como instantánea en la factura; historial de facturas e importes pendientes y vencidos por cliente
- **Plantillas de servicios**: guarda una vez las líneas habituales e insértalas en el editor con un clic
- **Editor de facturas** con vista previa en vivo (A4), vista previa real del PDF («Ver PDF») y totales en vivo
  - Líneas con descripción, cantidad (valores decimales), unidad, precio unitario, tipo de IVA (19 %, 7 %, 0 %)
  - Fecha o periodo de servicio, fecha de vencimiento, referencia del pedido, referencia del comprador/Leitweg-ID
  - Régimen de pequeños empresarios (§ 19 UStG): IVA 0 %, categoría fiscal E, nota automática
  - Reverse charge (B2B UE / § 13b UStG): IVA 0 %, categoría fiscal AE con VATEX-EU-AE, comprueba el NIF-IVA propio y el del cliente
  - **Factura de anulación (Storno)**: anula una factura emitida (tipo de factura 381, cantidades/importes negativos, referencia a la factura original, nueva nota); la factura original no cambia y se marca como «Anulada». Las anulaciones no consumen cupo Free.
- **Emitir y descargar**: asigna el número de factura (omite números ya usados y actualiza el contador al introducir un número manualmente), genera `<número>_Rechnung_<cliente>.xml` (XRechnung 3.0 UBL) y `<número>_Rechnung_<cliente>.pdf`, y guarda ambos localmente de forma inalterable
- **GiroCode en el PDF**: código QR de pago SEPA (EPC069-12) con importe y concepto, escaneable por apps bancarias
- **Recordatorio de pago**: para facturas pendientes, en un PDF de una página con referencia de factura, importe pendiente, nuevo plazo de pago (7 días), datos bancarios y GiroCode, sin afectar a la factura electrónica
- **Comprobaciones antes de emitir**: campos obligatorios (§ 14 UStG / XRechnung), lógica de fechas, unicidad de números, suma de control IBAN, formato y dígito de control del NIF-IVA (NIF-IVA alemán, ISO 7064 MOD 11,10), comprobación de totales y redondeo
- **Lista de facturas** con búsqueda, filtros (Pendientes / Vencidas / Pagadas / Emitidas / Borradores) y resumen anual (neto/bruto, importes pendientes y vencidos; con § 19 UStG, progreso hacia el límite de 100.000 € y —si se indica la facturación del año anterior— hacia el de 25.000 €); las facturas vencidas sin pagar se marcan en rojo; los borradores se pueden editar y eliminar, las facturas emitidas no cambian (se puede copiar o anular como nuevo borrador)
- **Copia de seguridad**: exportación/importación JSON completa (datos de empresa, clientes, plantillas de servicios, facturas con XML y PDF), recordatorio tras 30 días sin copia y **archivo anual** en ZIP (XML, PDF y resumen CSV por año)
- **Seis idiomas de interfaz** (alemán, inglés, español, francés, japonés y chino): sigue el idioma del navegador y, si no hay traducción, usa el alemán; los documentos de factura (PDF/XML) permanecen en alemán; procesamiento local y permisos mínimos

## Free y Pro

- **Free**: hasta 3 facturas por mes natural, con todas las funciones principales incluidas.
- **Pro**: facturas ilimitadas y logotipo de la empresa en la factura y el PDF. Activación con clave de licencia.

## Dos archivos de salida locales

| Archivo | Contenido |
|---|---|
| `RE-2026-0001_Rechnung_Muster_AG.xml` | Estructura conforme a XRechnung 3.0, UBL 2.1 y EN 16931, con desglose de impuestos, datos de pago y direcciones electrónicas |
| `RE-2026-0001_Rechnung_Muster_AG.pdf` | PDF A4 legible con tabla de líneas, totales, información de pago y números de página (varias páginas) |

Nota: ZUGFeRD (PDF/A-3 con XML CII incrustado) está previsto para una versión futura; esta versión genera el XML XRechnung y un PDF separado.

## Privacidad y permisos

| Permiso | Finalidad |
|---|---|
| `storage` | Guardar localmente datos de empresa, clientes, contador de números y ajustes |
| `unlimitedStorage` | Mayores volúmenes de datos locales (logotipo, datos de facturas) |
| `downloads` | Descargar XML/PDF/copia de seguridad |
| `host_permissions: https://api.annmax1983.com/*` | Exclusivamente para activar y validar la licencia |

- Sin content scripts, sin acceso a sitios web, sin permisos `tabs`/`scripting`
- Ninguna petición de red salvo la validación de la licencia (solo con clave de licencia; los usuarios Free no generan ninguna)
- Sin código remoto; todos los scripts y `pdf-lib` van empaquetados localmente (CSP `script-src 'self'`)

## Aviso legal

El software ayuda a crear facturas y comprueba campos obligatorios y totales. No sustituye el asesoramiento fiscal o jurídico. Los plazos legales de conservación y el archivo correcto de los archivos XML son responsabilidad del usuario. En caso de duda, revisa las facturas con tu asesor fiscal.

## Contacto

- Sitio web: <https://annmax1983.com/extensions/erechnung>
- Comentarios: <mailto:support@annmax1983.com>
