<h1 align="center">Quick Order para Shopify</h1>

<p align="center">
  <strong>Compra rápida dentro de la ficha del producto: ofertas por cantidad, formulario visual, checkout contraentrega u online, upsell, analítica y post-compra</strong>
</p>

<p align="center">
  <img alt="Shopify App embebida" src="https://img.shields.io/badge/Shopify-App_embebida-95BF47?logo=shopify&logoColor=white">
  <img alt="Theme App Extension" src="https://img.shields.io/badge/Theme_App_Extension-Liquid-95BF47?logo=shopify&logoColor=white">
  <img alt="React Router 7" src="https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white">
  <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white">
  <img alt="Prisma 6 y PostgreSQL" src="https://img.shields.io/badge/Prisma_6-PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="639 pruebas automatizadas" src="https://img.shields.io/badge/node%3Atest-639_pruebas-2EA44F">
  <img alt="Integraciones" src="https://img.shields.io/badge/integraciones-Meta_·_GA4_·_TikTok_·_Sheets_·_Webhooks-6B4EFF">
  <img alt="Capturas con datos de demostración" src="https://img.shields.io/badge/capturas-datos_de_demostración-5A0FC8">
</p>

> **Caso de estudio técnico · Aplicación privada para Shopify.** Este repositorio documenta el producto como portafolio. El código fuente, las configuraciones y los datos operativos permanecen en repositorios privados.
>
> Las capturas usan datos de demostración: producto, precios, clientes y pedidos ficticios. No contienen información real de comercios ni de compradores.

<p align="center">
  <img src="assets/quick-order-flujo.gif" alt="Animación del flujo actual de Quick Order: constructor en el admin de Shopify, tienda con botón o widget flotante, App Proxy que valida y recalcula todo, pedido contraentrega u online y seguimiento post-compra con carritos abandonados, webhooks, Google Sheets y analítica." width="900">
</p>

<p align="center"><em>Flujo actual de Quick Order. La animación es un GIF local incluido en el repositorio.</em></p>

---

## Índice

- [Visión general](#visión-general)
- [El problema](#el-problema)
- [Funcionalidades actuales](#funcionalidades-actuales)
  - [Constructor visual de ofertas y formulario](#constructor-visual-de-ofertas-y-formulario)
  - [Storefront y checkout](#storefront-y-checkout)
  - [Operación post-compra](#operación-post-compra)
  - [Analítica e integraciones](#analítica-e-integraciones)
- [Confiabilidad, seguridad y privacidad](#confiabilidad-seguridad-y-privacidad)
- [Arquitectura general](#arquitectura-general)
- [Stack tecnológico](#stack-tecnológico)
- [Planes y funcionalidades](#planes-y-funcionalidades)
- [Galería visual](#galería-visual)
- [Relación con otros sistemas](#relación-con-otros-sistemas)
- [Estado del proyecto y alcance](#estado-del-proyecto-y-alcance)

---

## Visión general

**Quick Order** es una aplicación para **Shopify** que añade a la ficha de producto un flujo de compra alternativo, configurable y orientado a **pago contraentrega (COD)**. El comerciante diseña la oferta, el formulario, la apariencia y las pantallas de salida desde el admin de Shopify; el comprador elige cantidad y variantes, completa sus datos y confirma el pedido sin salir de la tienda o pasa al checkout online de Shopify.

El producto actual combina tres superficies:

- **App embebida en el admin de Shopify:** ofertas, constructor visual, apariencia, mercados y cobertura, estadísticas, carritos abandonados, integraciones y configuración.
- **App Proxy:** fuente de verdad para configuración pública del storefront, cotización de envío, captura de intenciones y creación de pedidos.
- **Theme App Extension en Liquid + JavaScript nativo:** botón embebido y widget flotante dentro de la ficha del producto.

El servidor recalcula precios, descuentos, envío y total antes de crear el pedido; la idempotencia evita duplicados y los eventos posteriores alimentan carritos abandonados, webhooks, Google Sheets y analítica.

---

## El problema

En una tienda que vende contraentrega, el checkout estándar no siempre cubre lo que necesita el negocio:

- Formularios propios y ofertas por cantidad con precios, ahorros y beneficios.
- Validación de cobertura por país, departamento y municipio antes de confirmar.
- Cotización de envío con Shopify y verificación del total final.
- Creación de pedidos contraentrega pendientes de pago, sin pasarela tradicional.
- Captura de intenciones de compra y recuperación de carritos abandonados.
- Medición de conversión y automatizaciones posteriores mediante webhooks.

**Quick Order** resuelve ese flujo dentro de la ficha de producto y mantiene al comerciante en control de la experiencia.

---

## Funcionalidades actuales

### Constructor visual de ofertas y formulario

- **Ofertas por cantidad:** varias opciones por producto con precio total, precio anterior, ahorro, título, subtítulo, badge, etiqueta, beneficios, imagen y opción predeterminada.
- **Variantes de Shopify por unidad:** sincronización con el selector de variantes del tema y modo por unidad o por paquete.
- **Una oferta por producto:** crear, editar, duplicar, cambiar de producto, activar o desactivar y ordenar opciones arrastrando y soltando.
- **Constructor de 4 pantallas:** Formulario, Intento de salida (exit intent), Upsell COD y Pedido completado, con vista previa en vivo junto a la configuración.
- **16 tipos de bloque:** oferta por cantidad, formulario, order bump, upsell COD, contacto, dirección de entrega, sección de campos, texto enriquecido, icono + texto, botón/enlace, imagen, contador de urgencia, resumen del pedido, CTA contraentrega, CTA pago online y garantía/confianza.
- **Campos de sistema y personalizados:** etiqueta, tipo, placeholder, obligatoriedad, visibilidad, ancho, icono y orden.
- **Estilos por bloque y apariencia global:** presets, paleta completa, tipografía, radio, espaciado, colores independientes para tarjetas, precios, badges, ahorro y botones.
- **Estilos de los widgets externos:** colores independientes para el botón embebido, el botón flotante y la barra flotante de cada oferta.
- **Vista previa fiel al storefront:** el editor reutiliza el mismo modelo de bloques, estilos y ofertas que consume la tienda.

### Storefront y checkout

- **Botón embebido y widget flotante** (modo botón o barra), con carga diferida de la configuración mediante App Proxy, estados de esqueleto y degradación segura si la oferta no está disponible.
- **Formulario responsive** con validación en cliente y servidor; el comprador ve la oferta, variantes, campos, resumen y CTAs en una sola experiencia.
- **Cobertura geográfica:** catálogo **DIVIPOLA** con 33 departamentos y 1.122 municipios de Colombia; cobertura configurable por departamento y municipio y alineada con los mercados activos de Shopify. No permite habilitar zonas que Shopify no cubra.
- **Cotización de envío con Shopify** antes de confirmar, selección entre múltiples tarifas, detección de envío gratuito nacional e invalidación/recotización cuando cambia la dirección, la tarifa o el total.
- **Pedido contraentrega:** se crea con estado financiero pendiente y transacción descriptiva `Quick Order Contraentrega`, sin marcar la orden como pagada. El cliente se crea o actualiza por teléfono.
- **Checkout online:** genera un **Draft Order** de Shopify y devuelve su `invoiceUrl`, con descuento opcional por pago en línea.
- **Captura progresiva de intenciones:** mientras el comprador completa el formulario se guarda el intento para recuperación y analítica, con cifrado y control de revisiones.
- **Order Bump:** producto adicional opcional antes de confirmar, con precio especial.
- **Intento de salida:** modal configurable que aparece una sola vez por apertura cuando el comprador intenta cerrar el formulario; nunca después de completar el pedido.
- **Upsell COD:** oferta adicional después de confirmar el pedido contraentrega.
- **Pedido completado:** confirmación con número de pedido, resumen, CTA de WhatsApp con variables dinámicas y opción de seguir comprando.
- **Atribución UTM:** persistida por 30 días y enviada a la orden como información adicional.

### Operación post-compra

- **Carritos abandonados:** panel con métricas de abandonados, valor potencial, ventas recuperadas y valor recuperado; búsqueda, filtros por estado y período, paginación y detalle del intento.
- **Abandono automático** tras un período de inactividad configurable (15 minutos por defecto) y conciliación de conversiones con los webhooks de Shopify `orders/create` y `orders/paid`.
- **Pedidos de recuperación:** creación de pedido recuperado y recuperación asistida cuando el plan incluye `abandonedRecovery`.
- **Webhooks salientes configurables** para `intent.captured`, `intent.abandoned` e `intent.converted`, con firma **HMAC-SHA256**, deduplicación, outbox cifrado, reintentos con backoff, historial de entregas, envío de prueba y rotación de la clave de firma.
- **Exportación automática a Google Sheets:** cada pedido etiquetado `quick-order` se añade a la pestaña `Quick Order` con OAuth 2.0 + PKCE, Google Picker, permisos acotados (`drive.file`), reintentos, deduplicación por pedido y estado visible por pedido. Disponible en todos los planes.
- **Estadísticas:** aperturas, pedidos creados, pedidos pagados, ingresos, valor promedio, series diarias y atribución por campaña/UTM. La conversión solo se muestra cuando hay un vínculo fiable entre aperturas y pedidos; no se inventan tasas.

### Analítica e integraciones

| Integración | Qué hace | Consentimiento y notas |
|---|---|---|
| **Meta Pixel** | Eventos personalizados de apertura/cierre del modal, `InitiateCheckout` y `Purchase` al crear el pedido COD, con `eventID` para deduplicación local. | Requiere permisos de analítica **y** marketing; falla de forma cerrada si la API de privacidad no está disponible. |
| **Google Analytics 4** | `view_item`, `begin_checkout`, `add_shipping_info` y `purchase`; envía valor y envío separados cuando puede conciliar el desglose. | Requiere permiso de analítica. Si los datos no cuadran, no inventa un `value`. |
| **TikTok Pixel** | `ViewContent`, `InitiateCheckout` y el evento personalizado `QuickOrderCreated`. | Requiere permisos de analítica, marketing y venta/compartición de datos. `QuickOrderCreated` significa pedido creado, no necesariamente pagado. |
| **Google Sheets** | Exporta pedidos Quick Order a una hoja del comerciante. | OAuth 2.0 + PKCE con scope `drive.file`; no lista ni accede al resto del Drive. |
| **Webhooks** | Envía eventos de intención y conversión a endpoints HTTPS del comerciante o a n8n. | Firma HMAC-SHA256, protección SSRF con DNS fijado y reintentos seguros. |

> El estado «configurado» no garantiza la recepción de eventos. No hay deduplicación garantizada entre distintas aplicaciones o píxeles que envíen al mismo destino; conviene revisar quién es dueño de cada evento y validar en las herramientas de cada plataforma.

---

## Confiabilidad, seguridad y privacidad

- **El servidor es la fuente de verdad:** el navegador no envía precios ni descuentos; el backend recalcula todo desde la configuración guardada y Shopify.
- **Idempotencia de pedidos y checkouts:** huella de solicitud versionada con HMAC, estado persistido, token de intento y recuperación por etiqueta técnica en Shopify para evitar duplicados ante respuestas perdidas.
- **Validación de envío y total:** verifica que la tarifa seleccionada siga existiendo y que el total coincida con lo cotizado antes de crear la orden.
- **Protección de datos:** cifrado AES-256-GCM de datos personales, hashes HMAC para búsqueda y buckets de rate limit sin IPs ni identificadores de cliente.
- **Aislamiento multi-tenant:** las consultas del admin y del storefront se filtran por la tienda autenticada.
- **Webhooks salientes seguros:** HTTPS obligatorio, validación contra direcciones privadas, resolución DNS fijada a la dirección validada, firma HMAC-SHA256, timeout y backoff.
- **Privacidad y GDPR:** webhooks `customers/data_request`, `customers/redact` y `shop/redact`, limpieza de datos al desinstalar y auditoría de accesos a PII, exportaciones y detalle de webhooks.
- **Pruebas:** suite con `node:test` de **639 casos, sin fallos** (87 archivos de prueba en `app/lib`), más un script de integración del App Proxy.

---

## Arquitectura general

```mermaid
flowchart LR
    subgraph Shopify["Shopify"]
        ADMIN["Admin de Shopify<br/>app embebida"]
        TEMA["Ficha de producto<br/>Theme App Extension"]
        API["Shopify Admin GraphQL<br/>Products · Orders · Draft Orders"]
        WH["Webhooks Shopify<br/>orders/create · orders/paid"]
    end

    subgraph App["Quick Order · React Router 7"]
        PROXY["App Proxy<br/>/apps/quick-order"]
        CORE["Lógica de dominio<br/>ofertas · envío · pedidos · intenciones"]
        OUTBOX["Outbox de webhooks<br/>HMAC · reintentos"]
        SCHED["Mantenimiento<br/>abandono · reintentos · retención"]
    end

    subgraph Datos["Persistencia e integraciones"]
        DB[(PostgreSQL<br/>Prisma)]
        SHEETS["Google Sheets"]
        PIXELS["Meta · GA4 · TikTok"]
        DEST["Webhooks del comerciante / n8n"]
    end

    ADMIN --> CORE
    TEMA --> PROXY --> CORE
    CORE <--> API
    WH --> CORE
    CORE --> DB
    CORE --> OUTBOX --> DEST
    CORE --> SHEETS
    TEMA --> PIXELS
    SCHED --> DB
    SCHED --> OUTBOX
    SCHED --> SHEETS
```

**Flujo de un pedido contraentrega:**

1. El storefront solicita la configuración del producto al App Proxy.
2. El comprador elige oferta y variantes; el formulario captura la intención de forma progresiva.
3. Al completar la dirección, el storefront solicita una cotización de envío.
4. El servidor valida producto, variantes, disponibilidad, moneda, cobertura, precio y envío.
5. Recalcula el envío con Shopify, valida la tarifa y confirma el total.
6. Toma una clave de idempotencia y crea la orden con pago pendiente.
7. Actualiza la intención, emite eventos, registra la conversión y encola integraciones posteriores.

---

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Admin | React 18, React Router 7.18, TypeScript 5.9, Vite 6, Shopify Polaris web components, App Bridge, Lucide |
| Backend | React Router loaders/actions, Node.js 22, Prisma 6, PostgreSQL |
| Shopify | Admin GraphQL API 2026-07, App Proxy, webhooks, App Bridge intents, Draft Orders, Orders, Customers y Files |
| Storefront | Theme App Extension en Liquid, JavaScript y CSS nativos, API de privacidad del cliente de Shopify |
| Seguridad | `node:crypto` con AES-256-GCM y HMAC-SHA256, validación de URLs, DNS fijado |
| Pruebas | `node:test`, 639 casos, más integración del App Proxy |
| Despliegue | Docker multi-stage, migraciones separadas, endpoint `/healthz` |

---

## Planes y funcionalidades

Quick Order contempla cuatro planes comerciales definidos en el código:

| Plan | Qué añade |
|---|---|
| **Free** | Ofertas, formulario, checkout COD y online, carritos abandonados (consulta), Google Sheets e integraciones base. |
| **Starter** | Intento de salida, Upsell COD y Order Bump. |
| **Growth** | Recuperación de carritos (pedidos de recuperación) y webhooks salientes. |
| **Unlimited** | Todas las funcionalidades y soporte prioritario. |

---

## Galería visual

Todas las capturas corresponden a la interfaz actual de Quick Order con datos de demostración.

### Panel y mercados

![Panel actual de Quick Order con accesos a ofertas, carritos abandonados, apariencia y estadísticas](screenshots/01-panel.webp)

![Configuración de mercados y cobertura por país, departamento y municipio](screenshots/02-mercados.webp)

### Editor y constructor visual

![Editor de una oferta con ofertas por cantidad, precios, badges y variantes](screenshots/04-editor-ofertas.webp)

![Configuración detallada de una oferta por cantidad: precio, precio anterior, título, subtítulo, badge, mensaje de ahorro, beneficios e imagen](screenshots/17-configuracion-oferta.webp)

![Constructor visual con estructura de bloques, vista previa en vivo y propiedades del bloque](screenshots/05-constructor-formulario.webp)

![Constructor de la pantalla de intento de salida con vista previa y configuración](screenshots/06-intento-salida.webp)

![Constructor de la pantalla de Upsell COD con producto y precio especial](screenshots/07-upsell-cod.webp)

![Constructor de la pantalla de pedido completado con resumen y CTA de WhatsApp](screenshots/08-pedido-completado.webp)

![Estilos independientes para botón embebido, widget flotante y barra flotante](screenshots/09-estilos-widgets.webp)

![Apariencia global con presets, colores, tipografía y vista previa](screenshots/10-apariencia.webp)

### Integraciones y configuración

![Catálogo de integraciones de Quick Order: Meta Pixel, Google Analytics 4, TikTok Pixel, Google Sheets y Webhooks](screenshots/18-integraciones.webp)

<p align="center">
  <img src="screenshots/19-integracion-meta.webp" alt="Configuración de Meta Pixel con ID de píxel, estado activo y eventos enviados" width="49%">
  <img src="screenshots/20-integracion-ga4.webp" alt="Configuración de Google Analytics 4 con ID de medición y eventos enviados" width="49%">
</p>

<p align="center">
  <img src="screenshots/21-integracion-tiktok.webp" alt="Configuración de TikTok Pixel con ID de píxel y eventos enviados" width="49%">
  <img src="screenshots/22-integracion-google-sheets.webp" alt="Configuración de Google Sheets con cuenta conectada, hoja de destino y últimos envíos" width="49%">
</p>

![Webhooks de Quick Order con eventos de intención y estado de entrega](screenshots/03-webhooks.webp)

<sub>Las capturas de integraciones usan identificadores y cuentas de demostración (`G-DEMO12345`, `PIXELDEMO123`, `tienda-demo@ejemplo.com`).</sub>

### Storefront y experiencia de compra

<p align="center">
  <img src="screenshots/11-checkout-cod.webp" alt="Formulario de checkout contraentrega con ofertas por cantidad, campos, order bump, resumen y CTA de pago contraentrega u online" width="390">
</p>

![Formulario de Quick Order en móvil con ofertas, campos y resumen](screenshots/12-checkout-movil.webp)

<p align="center">
  <img src="screenshots/13-intento-salida-storefront.webp" alt="Modal de intento de salida en el storefront" width="390">
  <img src="screenshots/14-upsell-cod-storefront.webp" alt="Pantalla de Upsell COD después de confirmar el pedido" width="390">
</p>

<p align="center">
  <img src="screenshots/15-pedido-recibido.webp" alt="Pantalla de pedido recibido con resumen, pago contraentrega pendiente y CTA de WhatsApp" width="390">
  <img src="screenshots/16-pedido-recibido-movil.webp" alt="Confirmación de pedido recibido en móvil" width="270">
</p>

---

## Relación con otros sistemas

Quick Order forma parte de un ecosistema de comercio electrónico junto con:

- El **[Administrador de dropshipping Saviafem](https://github.com/Cristian9518/administrador-dropshipping-saviafem)**, plataforma privada que centraliza pedidos, logística Dropi, rentabilidad, WhatsApp y automatizaciones, y consume eventos de Quick Order para recuperación de carritos y seguimiento.
- Un **plugin de Quick Order para WooCommerce** con ofertas por cantidad y compra contraentrega (privado).
- Flujos de mensajería y automatización en **n8n** mediante webhooks firmados.

El código de estos sistemas permanece privado.

---

## Estado del proyecto y alcance

- Es una **presentación pública de portafolio**, no un paquete instalable ni una distribución open source.
- **No incluye** código fuente, instrucciones de despliegue, variables de entorno, secretos, datos de clientes ni código propietario.
- Las capturas y cifras son de demostración y no representan métricas generales del producto.
- El producto se encuentra en evolución activa; las funcionalidades descritas corresponden al código revisado para esta presentación.

---

**Desarrollado por [Cristian Andrés Loaiza Flórez](https://github.com/Cristian9518)** · [LinkedIn](https://linkedin.com/in/cristian-loaiza-florez-64ba83246)
