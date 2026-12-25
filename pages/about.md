---
title: Sobre mí
description: "Experiencia, formación y forma de trabajar de Jorge de la Flor, Software & Cyber-Physical Systems Engineer: firmware y software embebido en Rust, C y Python."
permalink: /about/
redirect_from:
  - /md_pages/about/
---

# Sobre mí

## Perfil

Soy **Jorge de la Flor**, Software & Cyber-Physical Systems Engineer. Trabajo con **Rust, C y Python** en firmware embebido, servicios cloud y herramientas de lenguajes.

Construí y mantengo la plataforma con la que opera una empresa de administración de propiedades, en producción desde 2023. En paralelo desarrollo productos propios: un motor que genera firmware nativo en Rust y C para microcontroladores, un runtime de automatización multi-tenant publicado en PyPI sobre Azure y un transpilador bidireccional entre cuatro lenguajes. Cada uno se verifica compilando y ejecutando su salida con toolchains reales.

Hoy mi foco es el **firmware y los sistemas embebidos en Rust**: ESP32 (incluidos los RISC-V C3/C6), STM32, Nordic nRF y RP2040, con embassy, esp-hal y rp2040-hal, y C sobre STM32Cube, ESP-IDF, pico-sdk y Arduino.

También soy instructor técnico, mentor open-source y ponente invitado.

---

## Experiencia

### Lead Software Engineer — CR Solutions

*sep 2023 – presente*

- Levanté requerimientos con gerencia y agentes y los convertí en funcionalidades y prioridades. Creé desde cero la plataforma con la que opera la empresa (10+ propiedades) y soy dueño de la arquitectura y el código: backend Python, base de datos y web.
- La plataforma cubre contratos y cobranzas, agentes y cálculo de comisiones, reportes para gerencia y avisos automáticos. Reemplazó Excel y papel, redujo errores y morosidad, y dio a gerencia el estado de la empresa al instante.
- Elegí stack y proveedores al menor costo operativo viable (por ejemplo, la web pasó de hosting pago a GitHub Pages + Cloudflare), llevé los sistemas a producción estable y capacité al personal con documentación.
- Asumí toda la tecnología de la empresa, del software al soporte diario, con mínimo privilegio: cuentas individuales, sin contraseñas compartidas y accesos revocados al salir o cambiar de rol.

### Systems & Cloud Software Engineer — Independiente

*ago 2024 – presente*

- Servicios embebidos a pedido para laboratorios automotrices; por ejemplo, hice que una ECU de Hyundai se comunicara con un módulo Mitsubishi.
- Productos propios: **Apider** (en producción sobre Azure y publicado en PyPI, validado por una suite end-to-end de 61 checks contra producción), **Pyperantio** (firmware para 33 targets de MCU en Rust y C, compilado en cada cambio con cada toolchain real) y **OMNI-PY** (transpilador 16/16 entre Java, Go, JavaScript y Rust). Los detalles están en [Proyectos]({{ '/projects/' | relative_url }}).

### Instructor Técnico y Mentor Open-Source — Latinoamérica

*ene 2024 – presente*

- Mentoré a desarrolladores y estudiantes de cinco países (Perú, Colombia, Venezuela, Argentina y Bolivia) en Python, Rust y sistemas de bajo nivel, en clases pagadas y en comunidades open-source. En Perú, con estudiantes de UPC, Universidad del Pacífico y Cayetano Heredia.
- Enseñé gestión de memoria, desarrollo bare-metal, concurrencia y paralelismo, y patrones type-safe en Rust.

### Especialista Técnico y en Logística de Importación — UNEX DIESEL SAC

*ago 2023 – jul 2024*

- Coordiné operaciones de importación de extremo a extremo con proveedores internacionales y entidades regulatorias, y diseñé iniciativas de automatización que redujeron los tiempos de documentación y la carga operativa.
- Negocié con el proveedor en China el flete de $80 a $32 (−60 % neto, tras un recargo por feriado no previsto).

---

## Charlas y escritura

- **BoyaConf 2026** (Tunja, Colombia, nov 2026): *"De Python a Bare-Metal: Repensando la Abstracción en Sistemas Embebidos"*.
- **Road to AWS Community Day Perú 2026** (AWS User Group Perú, sep 2026): *"Rust en AWS Lambda: tu primera función serverless con Cargo Lambda"*.
- **CSWeek Perú 2026** (Lima, ago 2026): *"Aislamiento y Límites de Confianza en Producción"*.
- **Microsoft Build 2026 Community Event** (Azure User Group Latam, IDAT Lima, jun 2026): *"Building a Multi-Tenant Python Runtime on Azure Functions"*.
- **Libro:** *The Agnostic Engineer: Architecture Beyond Infrastructure* (manuscrito completo, sin publicar), sobre diseñar sistemas que sobreviven a cambios de infraestructura, lenguaje y proveedor.

[Ver todas las charlas →]({{ '/talks/' | relative_url }})

---

## Cómo trabajo

> **Una arquitectura no debería estar innecesariamente limitada por la infraestructura sobre la que se ejecuta.**

Esa idea, que desarrollo como **Agnosticismo por Transformación** en mi libro, la aplico igual en la nube y en el firmware: separar lo que el sistema debe hacer de la plataforma concreta que lo ejecuta, y verificar el resultado contra el entorno real (toolchains, hardware y producción) en lugar de confiar solo en pruebas sobre representaciones intermedias.

---

## Educación

**Licenciatura en Negocios Internacionales, doble titulación**
Universidad San Ignacio de Loyola (Lima, Perú) y San Ignacio University (Miami, EE. UU.) · 2019–2024

- Tercio superior.
- 1.er lugar, Ferias Internacionales USIL–SIU (2020).

## Certificaciones

- **Arduino Intermedio** (C/C++ para microcontroladores) — Instituto Wernher von Braun (2024)
- **Microsoft Applied Skills:** Creación de un agente de IA (2026)
- **Solana Developer Bootcamp** — Encode Club (2026)

## Idiomas

Español (nativo) · Inglés (avanzado) · Chino (básico, HSK 2)

---

[← Volver al inicio]({{ '/' | relative_url }})
