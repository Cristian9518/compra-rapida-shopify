<h1 align="center">Quick Order para Shopify</h1>

<p align="center">
  <strong>Aplicación de compra rápida para Shopify: formularios configurables, ofertas por cantidad, contraentrega y automatizaciones</strong>
</p>

<p align="center">
  <img alt="Shopify" src="https://img.shields.io/badge/Shopify-App-95BF47?logo=shopify&logoColor=white">
  <img alt="React Router" src="https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
  <img alt="Webhooks y n8n" src="https://img.shields.io/badge/webhooks-n8n-EA4B71">
  <img alt="Capturas de demostración" src="https://img.shields.io/badge/capturas-demostración-5A0FC8">
</p>

> **Caso de estudio técnico · Aplicación privada para Shopify.** Este repositorio documenta el proyecto como portafolio. El código fuente, las configuraciones y los datos operativos permanecen en repositorios privados.

**Quick Order** es una aplicación para **Shopify** enfocada en simplificar la compra y dar a las tiendas mayor control sobre sus formularios, ofertas y flujos de conversión, especialmente en operaciones que trabajan con **pago contraentrega (COD)**.

---

## Índice

- [El problema](#el-problema)
- [Qué construí](#qué-construí)
- [Stack tecnológico](#stack-tecnológico)
- [Arquitectura general](#arquitectura-general)
- [Flujo de un pedido contraentrega](#flujo-de-un-pedido-contraentrega)
- [Desafíos técnicos](#desafíos-técnicos)
- [Galería del proyecto](#galería-del-proyecto)
- [Relación con otros sistemas](#relación-con-otros-sistemas)
- [Alcance de este repositorio](#alcance-de-este-repositorio)

---

## El problema

En operaciones de e-commerce, un checkout genérico no siempre se adapta a la forma de vender: ofertas por cantidad, formularios configurables, compra contraentrega, medición de eventos y automatización posterior a la intención de compra.

**Quick Order** reúne estas necesidades en una solución integrada con **Shopify**.

## Qué construí

- **Constructor visual de formularios:** edición de estructura, bloques, propiedades y apariencia.
- **Ofertas por cantidad:** múltiples opciones de compra con imágenes, precios, beneficios y selección predeterminada.
- **Checkout contraentrega (COD):** captura de datos, validaciones y creación de pedidos bajo un flujo de pago contraentrega.
- **Experiencia de compra configurable:** formularios, componentes y widget flotante integrados al storefront.
- **Medición de conversiones:** eventos de Meta Pixel, parámetros UTM y señales de intención de compra.
- **Recuperación y automatización:** captura de intenciones, detección de abandono y webhooks para sistemas externos.
- **Integración operativa:** conexión con flujos posteriores de mensajería y automatización mediante n8n.
- **Cobertura geográfica configurable:** departamentos y municipios habilitados para aceptar pedidos.

Las funciones de checkout online se integran respetando los flujos correspondientes de Shopify.

## Stack tecnológico

| Capa | Tecnologías |
| --- | --- |
| Aplicación | React Router, JavaScript/TypeScript |
| Datos | Prisma, PostgreSQL |
| Shopify | App Proxy, Theme App Extension, APIs y eventos |
| Integraciones | Webhooks, Meta Pixel, n8n |
| Infraestructura | Linux, VPS, Docker |

## Arquitectura general

```mermaid
flowchart TD
    A[Cliente en tienda Shopify] --> B[Formulario Quick Order]
    B --> C[App Proxy / Backend]
    C --> D[(PostgreSQL / Prisma)]
    C --> E[APIs de Shopify]
    C --> F[Eventos y webhooks]
    F --> G[n8n / Automatizaciones]
    B --> H[Eventos de analítica]
```

*Diagrama conceptual de alto nivel; omite deliberadamente detalles internos de implementación.*

## Flujo de un pedido contraentrega

1. El cliente abre el formulario desde la tienda.
2. Selecciona una oferta y completa sus datos.
3. El sistema valida la información y procesa la solicitud.
4. Se registra el pedido confirmado mediante la integración con Shopify.
5. Los eventos y webhooks permiten continuar con los procesos operativos.

## Desafíos técnicos

- **Consistencia de precios y ofertas:** mantener alineados los importes presentados en el formulario y los datos que procesa el backend.
- **Idempotencia y control de duplicados:** reducir el riesgo de registrar acciones repetidas ante reintentos.
- **Integración de COD sin pasarela tradicional:** adaptar el proceso de compra al modelo contraentrega y sus necesidades operativas.
- **Seguridad de integraciones:** proteger información sensible y revisar riesgos asociados con solicitudes externas y webhooks.
- **Paridad entre editor y tienda:** reflejar de forma consistente la experiencia configurada en el constructor.

## Desarrollo asistido por IA

Utilicé **OpenCode, Codex y Claude Code** como parte de un flujo de orquestación de agentes de IA para explorar implementaciones, generar cambios, depurar, revisar y mejorar componentes. Las decisiones de arquitectura, integración y validación forman parte del proceso de ingeniería; no atribuyo funcionalidades individuales a una herramienta específica.

## Galería del proyecto

Capturas de **Quick Order** integrada en el administrador de Shopify. Muestran las herramientas de configuración, el proceso de compra y las integraciones de la solución.

### 1. Panel de la aplicación en Shopify

![Panel de Quick Order en Shopify](01-panel-app.jpg)

Vista de acceso a ofertas, carritos abandonados, integraciones y configuración dentro del administrador de Shopify.

### 2. Gestión de ofertas

![Listado de ofertas configuradas en Quick Order para Shopify](02-ofertas.jpg)

Administración de ofertas por producto y acceso a las acciones de edición y duplicación.

### 3. Constructor visual

![Editor visual de formularios Quick Order para Shopify](07-constructor.jpg)

Editor de la experiencia de compra con previsualización del resultado y controles de personalización.

### 4. Ofertas por cantidad

![Configuración de ofertas por cantidad en Quick Order](06-ofertas-cantidad.jpg)

Configuración de opciones de compra, precios, beneficios y orden de presentación.

### 5. Checkout contraentrega para Shopify

<p align="left">
  <img src="08-checkout-cod.jpg" alt="Formulario de compra contraentrega de Quick Order en la tienda Shopify" width="420">
</p>

Experiencia de compra para el cliente final, con selección de oferta y captura de datos de entrega.

### 6. Carritos abandonados

![Panel de recuperación de carritos abandonados de Quick Order](03-carritos-abandonados.jpg)

Panel para consultar intentos de compra no finalizados y su estado.

### 7. Webhooks e integraciones

![Integraciones y webhooks de Quick Order para Shopify](04-webhooks.jpg)

Configuración de webhooks para enviar eventos de intención, abandono y conversión a sistemas externos como n8n.

### 8. Cobertura geográfica en Colombia

![Configuración de departamentos y municipios en Quick Order](05-cobertura-colombia.jpg)

Selección de departamentos y municipios habilitados para aceptar pedidos.

> Algunas pantallas reflejan configuraciones y datos de una operación comercial de demostración; no representan métricas generales de rendimiento del producto.

## Relación con otros sistemas

Quick Order para Shopify forma parte de una operación de e-commerce más amplia junto con:

- Un **plugin de Quick Order para WooCommerce** con ofertas por cantidad y compra contraentrega (privado).
- El **[Administrador de dropshipping Saviafem](https://github.com/Cristian9518/administrador-dropshipping-saviafem)**, plataforma privada que centraliza pedidos, logística, mensajería, automatizaciones y rentabilidad.
- Flujos de mensajería y seguimiento en **n8n** y **WhatsApp**.

El código de estos sistemas permanece privado.

## Alcance de este repositorio

Este repositorio es una **presentación pública del proyecto**, no un paquete instalable ni una distribución open source. No incluye instrucciones de despliegue interno, variables de entorno, secretos, datos de clientes ni código propietario.

---

**Desarrollado por [Cristian Andrés Loaiza Flórez](https://github.com/Cristian9518)** · [LinkedIn](https://linkedin.com/in/cristian-loaiza-florez-64ba83246)
