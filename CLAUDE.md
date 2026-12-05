# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Wiki de memoria (segundo cerebro)

**Antes de cualquier tarea, revisa la wiki**: la página de este proyecto es
`C:\Repositorios\Jc Master\wiki\proyectos\jorgemuro.md` (`wiki\index.md` lista el resto). Es un sitio
cliente de Soluciones Takana (Dr. Jorge Muro), no un proyecto personal. No empieces desde cero
en algo ya documentado.

Al cerrar una sesión de trabajo importante, registra la página del proyecto y `wiki\log.md` según
la skill `C:\Repositorios\Jc Master\.claude\skills\wiki-update\SKILL.md`. Si el vault no está
disponible (otra máquina o CI), omite el registro.

## Qué es este repo

Sitio web estático (HTML/CSS/JS vanilla, sin build tooling, sin `package.json`, sin framework) para
el Dr. Jorge Muro — físico, especialista en liderazgo y negociación (credencial Harvard). Deploy en
`https://www.jorgemuro.net`. No hay comandos de build/lint/test: se edita el HTML/CSS/JS directamente.

## Despliegue y migración a Hostinger (2026-10-23)

- Hostinger importa `juankal/jorgemuro`, rama `main`, directamente en `public_html`, con
  implementación automática activa. No hay build step ni subida manual de un ZIP.
- Vista previa del nuevo alojamiento: `https://limegreen-deer-833586.hostingersite.com/`.
- El dominio público ya se sirve desde Hostinger detrás de Cloudflare. Los registros A de `@` y
  `www` apuntan a `147.93.14.104`, ambos con proxy activo; Cloudflare usa `Full (strict)` y el
  Lifetime SSL de Hostinger está activo. `.htaccess` redirige el dominio sin `www` a
  `https://www.jorgemuro.net`, conserva ruta/query y excluye `.well-known` para validar certificados.
- El formulario cuenta con un endpoint puente en PHP (`contacto.php`) que valida
  los envíos y los despacha a Netlify Forms mediante cURL. De este modo funciona tanto
  en Hostinger como en Netlify sin requerir credenciales SMTP locales ni alterar el
  destinatario. Pruebas de validación y transporte en `tests/contacto_test.py`
  (protegido contra acceso público vía `.htaccess` y `_redirects`).
- Conservar el sitio de Netlify y Forms mientras este puente siga en uso. En producción se
  comprobó transporte con honeypot (`200 {"ok":true}`), validación y bloqueos; la recepción de un
  correo real sigue sin comprobarse. La migración a SMTP directo es un trabajo posterior.

Para previsualizar cambios localmente, sirve el directorio con cualquier servidor estático (p. ej.
`npx serve .` o la extensión Live Server) y abre `index.html`.

## Arquitectura

**Antes de editar HTML, `script.js`, cabeceras, footer, artículos, documentos o modelos, lee completo
[Arquitectura del sitio](docs/arquitectura.md): sus reglas son obligatorias.** Siempre:

- Un artículo nuevo o editado se toca en 4 archivos en sync: `script.js`, `script.min.js`, la tarjeta
  `<noscript>` de `index.html` y `sitemap.xml`. Cada cambio de `script.min.js` sube el `?v=N` de
  `index.html`; `index.css` y `critical.css` dependen de purga manual en Cloudflare.
- Cabeceras, CSP y bloqueos van en `_headers`/`_redirects` y en `.htaccess` a la vez. Un recurso
  externo nuevo exige actualizar la CSP o se bloquea en producción.
- Hostinger publica el repo entero en `public_html`: todo archivo interno nuevo necesita su bloqueo
  404 en `.htaccess` y `_redirects`, comprobado con `curl` tras el deploy.
- Verifica con `python tests/local_downloads_test.py` y `python tests/contacto_test.py`.
