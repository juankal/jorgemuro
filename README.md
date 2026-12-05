# jorgemuro.net

Sitio web estático y bilingüe (ES/EN) del Dr. Jorge Muro, físico especialista en liderazgo y negociación: [www.jorgemuro.net](https://www.jorgemuro.net). Es HTML, CSS y JavaScript sin framework, sin build ni `package.json`. Lo mantiene Soluciones Takana.

## Estructura

| Ruta | Contenido |
|---|---|
| `index.html`, `index.css`, `script.js` → `script.min.js` | Portada, estilos y lógica (el `.min.js` es el que se carga) |
| `articulos/` | Páginas de artículos autocontenidas |
| `modelos.html`, `models.html`, `modelos-del-libro/` | Catálogos de modelos del libro por edición |
| `documentos/` | PDF públicos enlazados desde el sitio |
| `contacto.php` | Puente del formulario de contacto hacia Netlify Forms |
| `.htaccess`, `_headers`, `_redirects` | Cabeceras, CSP, redirecciones y bloqueos (Hostinger y Netlify) |
| `tests/`, `docs/` | Pruebas y documentación interna (bloqueadas al público) |

## Cómo se comprueba

```powershell
python tests/local_downloads_test.py
python tests/contacto_test.py
```

Para ver el sitio en local, sirve la carpeta con cualquier servidor estático (por ejemplo `npx serve .`) y abre `index.html`.

## Antes de publicar

Un push a `main` lo despliega Hostinger directamente en `public_html`, detrás de Cloudflare. Todo archivo versionado queda público salvo que `.htaccess` y `_redirects` lo bloqueen: un archivo interno nuevo necesita su regla 404 en ambos y una comprobación con `curl` tras el deploy. Al cambiar `script.min.js` sube su `?v=N` en `index.html`. No guardes secretos en el repo.

Las reglas de trabajo están en [CLAUDE.md](CLAUDE.md) (idéntico a `AGENTS.md`) y el detalle de arquitectura en [docs/arquitectura.md](docs/arquitectura.md).
