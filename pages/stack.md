---
title: Stack
description: Lenguajes, plataformas embebidas, cloud y herramientas con las que trabaja Jorge de la Flor.
permalink: /stack/
redirect_from:
  - /md_pages/stack/
---

# Stack

Mi foco es el **firmware y los sistemas embebidos en Rust y C**, con Python para herramientas, generación de código y servicios. También llevo sistemas a producción en Azure y AWS.

<ul class="tech-badges" aria-label="Lenguajes principales">
  <li class="tech-badge rust"><i class="fab fa-rust" aria-hidden="true"></i> Rust</li>
  <li class="tech-badge cpp"><i class="fas fa-microchip" aria-hidden="true"></i> C/C++</li>
  <li class="tech-badge python"><i class="fab fa-python" aria-hidden="true"></i> Python</li>
</ul>

---

## Sistemas embebidos

- **Microcontroladores:** ESP32 (incluidos los RISC-V C3/C6), STM32, Nordic nRF, RP2040, Arduino
- **Rust embebido:** embassy, esp-hal, rp2040-hal, embedded-hal, bare-metal, async y sin executor
- **C embebido:** C18, STM32Cube, ESP-IDF, pico-sdk, Arduino, PlatformIO
- **Buses y protocolos:** UART, I2C, SPI, MQTT
- **Calidad:** verificación de reglas MISRA C:2012 con Cppcheck, clippy, revisión de memoria dinámica en binarios
- **Generación de firmware multi-target**

## Sistemas ciberfísicos

- Integración software-hardware, sensores y actuadores
- Máquinas de estados
- Filtro de Kalman y estimación de estado
- Comunicación MCU → edge → cloud
- Edge computing con Raspberry Pi

## Cloud y backend

- **Azure:** Azure Functions, diseño serverless multi-tenant, Azure Table Storage
- **AWS:** Lambda con Rust (Cargo Lambda, arm64/Graviton, Function URLs), EC2, S3, IAM
- **Rust:** axum, SeaORM
- **Datos:** PostgreSQL, SQLite, SQLAlchemy
- **Operación:** REST APIs, CI/CD con GitHub Actions, contenedores (Podman/Docker)

## Ingeniería de lenguajes

- Python `ast` y transformación de AST
- Diseño de transpiladores bidireccionales (16 pares de lenguajes)
- Lexing, parsing e inferencia de tipos
- Análisis estático de doble motor
- PyO3 (FFI Rust ↔ Python)

## Seguridad

- Aislamiento multi-tenant
- Derivación de claves y cifrado de payload
- Sandboxing y endurecimiento anti-SSRF
- Hashing de tokens y auditoría encadenada con SHA-256
- IEC 62443-4-2

## Agentes de IA

- Diseño de servidores MCP (Model Context Protocol)
- Tool-use agéntico
- JSON-RPC 2.0

## Modelado de sistemas

- Teoría de colas (M/M/1) y ley de Little
- Simulación en tiempo discreto
- Modelado por DAG y análisis de capacidad

---

## Lenguajes de programación

| Lenguaje | Uso |
|---|---|
| **Rust** | Firmware embebido, sistemas, servicios web, tooling y FFI |
| **C/C++** | Firmware y sistemas embebidos |
| **Python** | Tooling, generación de código, AST, servicios cloud y automatización |
| **Java · Go · JavaScript** | Ingeniería de lenguajes (objetivos del transpilador OMNI-PY) |
| **SQL** | Persistencia y modelado de datos |
| **Bash** | Automatización en Linux |

## Herramientas

- **Control de versiones:** Git, GitHub
- **Build y toolchains:** Cargo, rustc, GCC/Clang, toolchains de compilación cruzada
- **Sistemas operativos:** Linux, Windows, macOS
- **Editores:** VS Code, Neovim

## Idiomas

Español (nativo) · Inglés (avanzado) · Chino (básico, HSK 2)

---

[← Volver al inicio]({{ '/' | relative_url }})
