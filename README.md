# jafa.dev — Jorge de la Flor

Sitio personal de Jorge de la Flor (Software & Cyber-Physical Systems Engineer), hecho con Jekyll y publicado en GitHub Pages.

No necesitas instalar nada: GitHub Pages compila el sitio solo en cada push a `main`.
Si algo falla, el error aparece en la pestaña **Actions** del repositorio.

## Publicar un post en el blog

1. Copia `_drafts/plantilla-post.md` a `_posts/` con el nombre `AAAA-MM-DD-titulo-corto.md`
   (ejemplo: `_posts/2026-12-20-embassy-en-stm32.md`). La fecha del nombre es la fecha del post.
2. Cambia `title`, `description` y `tags` y escribe el artículo en Markdown.
3. `git add`, `git commit` y `git push`. En uno o dos minutos aparece en https://jafa.dev/blog/titulo-corto/,
   en el listado de `/blog/`, en el inicio y en el feed RSS (`/feed.xml`).

Los archivos de `_drafts/` nunca se publican: sirven de borrador.

### Copia en dev.to

Pega el mismo Markdown en dev.to y, en el front matter de dev.to, añade:

```yaml
canonical_url: https://jafa.dev/blog/titulo-corto/
```

Así los buscadores cuentan jafa.dev como el original. En jafa.dev no pongas `canonical_url`.

## Estructura

| Ruta | Qué es |
|---|---|
| `_config.yml` | Configuración. `tagline` es tu título (se ve en todo el sitio), `busco` el rol que buscas (aviso del inicio; vacío lo oculta) y `modalidad` cómo quieres trabajar (remoto, híbrido, reubicación; vacío la oculta). |
| `_data/charlas.yml` | Lista de charlas (la usan el inicio, /talks/ y /cv/). |
| `index.html` | Página de inicio. |
| `pages/` | Páginas: about, projects, stack, services, contact, cv, blog (layout `page`). |
| `pages/talks/` | Índice de charlas y una página por charla (layout `talk`). |
| `_posts/` | Artículos del blog (`AAAA-MM-DD-titulo.md`, layout `post`). |
| `_drafts/` | Borradores y la plantilla de post. No se publican. |
| `_layouts/`, `_includes/` | Plantillas: `default` (base), `page`, `post`, `talk`. |
| `_sass/main.scss` | Todos los estilos (colores en las variables del inicio del archivo). |
| `assets/` | Imágenes, favicon y materiales de las charlas (slides, video). |
| `portfolio/` | Mini portafolio de clientes (páginas HTML independientes). |

## Materiales de charlas

Slides, videos y fotos van en `assets/talks/<charla>/` y `assets/images/talks/<charla>/`,
y se enlazan desde el front matter de cada charla (`materiales`, `video`, `galeria`).
GitHub acepta archivos de hasta 100 MB; para algo más grande, usa YouTube o un Release.

## Probar en local (opcional)

Solo si algún día quieres verlo antes del push. Necesita Ruby:

```
bundle install
bundle exec jekyll serve
```

Luego abre http://localhost:4000.
