---
title: Proyectos
description: Firmware multi-target, sistemas ciberfísicos, seguridad OT, runtimes cloud e ingeniería de lenguajes.
permalink: /projects/
redirect_from:
  - /md_pages/projects/
---

# Proyectos

Proyectos propios en **firmware embebido, sistemas ciberfísicos, seguridad industrial, cloud e ingeniería de lenguajes**. Todos comparten una regla: el resultado se verifica contra el entorno real (toolchains, hardware o producción), no solo contra tests sobre representaciones intermedias.

---

## Firmware y sistemas embebidos

### Pyperantio — Firmware nativo multi-MCU desde Python

`Python` · `Rust` · `embassy` · `esp-hal` · `rp2040-hal` · `C18` · `MISRA C`

Una sola API tipada en Python (**IOConfig**) describe un programa embebido una vez y genera un proyecto nativo completo por target:

- **Rust** sobre embassy (STM32, Nordic nRF), esp-hal (ESP32, incluidos los RISC-V C3/C6) y rp2040-hal, async o sin executor.
- **C** para STM32Cube, Arduino, ESP-IDF y pico-sdk.
- Cubre GPIO, interrupciones, ADC/DAC, PWM, UART/SPI/I2C (con DMA en STM32), tiempos, drivers y C heredado. 33 targets.

Todo uso inválido de pines o periféricos se rechaza antes de generar, con diagnósticos estilo rustc en el idioma del usuario. El modo crítico solo se admite donde el chip tiene manual de seguridad del fabricante, el SDK declara MISRA y no hay memoria dinámica (hoy, STM32Cube).

**Verificado, no supuesto:** 100 % de cobertura de sentencias y ramas, un banco que compila cada riel con el toolchain fijado de su SDK y 0 warnings (en Rust, un chip de 22 de las 24 familias STM32, sin avisos de clippy), cada binario Rust revisado por memoria dinámica, cada `unsafe` con su comentario `SAFETY` exigido por clippy, verificación de reglas MISRA C:2012 con Cppcheck y una auditoría completa archivo por archivo. Ya corre en hardware real.

🔒 *Proyecto propietario: los detalles internos de arquitectura y generación no se publican.*

---

### Plataforma de Sensado Distribuido — Sistema ciberfísico

`ESP32` · `Raspberry Pi` · `Filtro de Kalman` · `MQTT` · `SQLite` · `SSE`

Sistema ciberfísico sobre tres nodos:

- Filtrado de Kalman en tiempo discreto sobre el microcontrolador.
- Pipeline multi-sensor (PIR + ultrasónico) controlado por una máquina de estados.
- Distribución `UART → MQTT → edge`.
- Persistencia en SQLite, API REST y dashboard en vivo con Server-Sent Events.

---

## Seguridad industrial (OT)

### Refrendo — Remediación gobernada para servidores de planta

`Rust` · `Windows/Linux` · `TLS 1.3` · `IEC 62443-4-2 (SL 2)`

Remediación gobernada para servidores de planta en entornos OT (historiadores, SCADA, gateways). Detecta fallas reales y convierte cada corrección en un permiso de un catálogo cerrado de acciones, firmado según su riesgo, con auditoría a prueba de manipulación y operación sin internet.

**Estado:** v0.1 en preproducción, sin certificar. El diseño y la evidencia están mapeados a IEC 62443-4-2 nivel SL 2, con modelo de amenazas y guía de endurecimiento.

---

## Cloud y backend

### Apider SDK — Runtime serverless multi-tenant

`Python` · `Azure Functions` · `PyPI` · `MCP` · `Paddle`

Runtime serverless multi-tenant en producción sobre Azure: un SDK Python para Email, Telegram, WhatsApp, Discord, Slack, Google Sheets, HTTP, webhooks y tareas programadas, más un módulo de IA (tool-use agéntico, extracción estructurada, RAG) sobre su catálogo de herramientas MCP.

La lógica de integración y los secretos quedan del lado servidor; la facturación va con Paddle. Lo valida una suite end-to-end de **61 checks contra producción**.

[Ver en PyPI →](https://pypi.org/project/apider/)

---

### FrostCloud — Plano de control en Rust

`Rust` · `axum` · `SeaORM` · `PostgreSQL` · `SQLite`

Plano de control íntegramente en Rust para cuentas, identidad, catálogo de servicios y activaciones, fuera del camino de datos. Las fronteras arquitectónicas se imponen por crate y los tokens se guardan solo como hash.

---

## Ingeniería de lenguajes y modelado

### OMNI-PY — Transpilador bidireccional

`Python (ast)` · `Rust/PyO3` · `Java` · `Go` · `JavaScript` · `Rust`

Transpilador bidireccional entre Java, Go, JavaScript y Rust (los 16 pares) con un AST de Python como pivote. Un análisis de seguridad estático con núcleo Rust/PyO3 bloquea mutaciones de tipo, nulabilidad y división por cero antes de emitir, y la salida en Rust respeta el ownership.

**372 tests** compilan, ejecutan y comparan la salida con Python en javac, go, rustc y node. Versión v0.4.

---

### Pycaudal — Modelado de capacidad de pipelines

`Python` · `solo stdlib` · `CLI` · `Generador de ADR`

Modela pipelines como etapas con capacidad y latencia para hallar el cuello de botella, el throughput sostenible y la estabilidad. Prescribe el cambio mínimo para alcanzar una tasa objetivo y emite un Architecture Decision Report compartible. Cero dependencias; las asunciones del modelo siempre se explicitan.

---

## Código abierto

Parte del trabajo experimental y open-source está en mi [GitHub](https://github.com/{{ site.contacto.github }}).

---

[← Volver al inicio]({{ '/' | relative_url }})
