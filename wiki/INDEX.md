# joelsuro.com — Wiki

Sitio personal de Joel Suro Villalobos. Perfil público trilingüe (ES / EN / 中文) — de consultor de IA a investigador y arquitecto de AI Safety.

**Estado:** activo, en mantenimiento continuo.
**Última revisión wiki:** 2026-12-12
**Stack:** Next.js 15 (App Router), Tailwind CSS, desplegado en Vercel. Rutas `app/[lang]/` con proxy para `/en` y `/zh`.
**Repositorio:** `/Users/joelsurovillalobos/Desa/JOEL/joelsuro.com`

## Cambio de identidad (nov 2026)

El sitio pasó de ser una **landing de ventas B2B** a un **perfil público editorial**. Motivación: Joel combina ahora consultoría (OMNA) con investigación académica (AI Safety México, Iberamia, Apart Research).

**Antes:** landing de una sola página con secciones de dolor operativo, ROI, casos reales y CTA WhatsApp.
**Ahora:** perfil de autor con secciones Sobre mí / Qué hago / Investigación / Contacto, en 3 idiomas.

## Arquitectura del sitio (actual)

Rutas:
- `/` → `app/[lang]/page.tsx` (lang = `es` por defecto)
- `/en` → proxy hacia `app/[lang]/page.tsx?lang=en`
- `/zh` → proxy hacia `app/[lang]/page.tsx?lang=zh`
- `hreflang` declarado en `app/[lang]/layout.tsx`

Componente principal: `app/[lang]/landing.tsx`. Diccionarios: `app/[lang]/dictionaries.ts`.

**Secciones (orden actual):**
1. Encabezado oscuro de marca — ilustración isométrica SVG + nombre + tagline trilingüe
2. Sobre mí — foto (`public/joel-2026.jpg`), bio
3. Qué hago — OMNA (`public/logos/omna.png`) + AI Safety México (`public/logos/aismx.png`)
4. Investigación — paper Iberamia (revisado por pares), Right by Luck (Apart Research), arXiv, charla YouTube, GitHub
5. Contacto — WhatsApp + email

## Ilustración de marca

Generada con `scripts/escena.mjs`. Tres SVGs en `/public/`:
- `escena.svg` — escena principal (fábrica + circuito + AI safety)
- `escena-fabrica.svg` — variante fábrica
- `escena-escudo.svg` — variante escudo AI Safety

Tokens de diseño (Fraunces + Inter, palette marino/noche/signal/safety) documentados en `docs/DESIGN.md`.

## Open Graph

`public/og.png` (124 KB) — imagen para compartir en redes, basada en la ilustración isométrica de marca.

## Contexto de negocio

Joel es AI Solutions Architect en [OMNA](https://www.omna.club/) e investigador asociado en AI Safety México y Apart Research. El sitio funciona como presencia pública académico-profesional, no como funnel de ventas.

## Páginas principales

- [[certificaciones]] — certificaciones técnicas en progreso y planeadas
