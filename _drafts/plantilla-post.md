---
# ============================================================
# PLANTILLA DE ARTÍCULO (los archivos en _drafts/ NO se publican)
#
# Para publicar:
#   1. Copia este archivo a _posts/ con el nombre AAAA-MM-DD-titulo-corto.md
#      (ejemplo: _posts/2026-12-20-embassy-en-stm32.md).
#      La fecha del nombre es la fecha del post; si es futura, no se publica hasta ese día.
#   2. Cambia title, description y tags. Borra estas líneas de comentario si quieres.
#   3. git add, commit y push. GitHub Pages lo publica solo en jafa.dev/blog/.
#
# Copia en dev.to: pega el mismo Markdown allí y en el front matter de dev.to pon
#   canonical_url: https://jafa.dev/blog/titulo-corto/
# (la URL exacta es la que ves en jafa.dev cuando el post ya está publicado).
# Así Google cuenta el original como tuyo. Aquí, en jafa.dev, no pongas canonical_url.
# ============================================================
title: "Título del artículo"
description: "Una o dos frases que resumen el artículo. Se usan en Google, en redes y en el listado del blog."
tags: [rust, embebido]
# updated: 2026-12-21   # descomenta si actualizas el post después de publicarlo
# image: /assets/images/blog/imagen.jpg   # opcional: imagen para redes sociales
---

Primer párrafo: de qué trata el artículo y qué se lleva el lector.

## Sección

Texto normal en Markdown.

```rust
// Bloque de código con resaltado
fn main() {
    println!("Hola desde jafa.dev");
}
```

> Recuerda: de Pyperantio, solo interfaz y salidas. Nada de su arquitectura interna.
