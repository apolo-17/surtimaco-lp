# Surtimaco — Landing Page

Sitio web oficial de Surtimaco, empresa de soluciones hidráulicas y neumáticas con 41 años en el mercado, ubicada en Oaxaca de Juárez, México.

---

## Archivos del proyecto

| Archivo | Descripción |
|---|---|
| `index.html` | Página completa (HTML + CSS + JS en un solo archivo) |
| `fondo-hero.jpeg` | Foto del equipo y fachada de la tienda, usada como fondo del hero |
| `surtimaco750x182.jpeg` | Logo original (fondo blanco), usado en el preloader |
| `logo-nav.png` | Logo con fondo transparente y letras blancas, usado en el navbar |

---

## Estructura de la página

1. **Navbar** — Logo transparente + links de navegación (Nosotros, Servicios, Contacto)
2. **Hero** — Foto de la tienda de fondo con overlay oscuro, badge "41 años", título y CTAs
3. **Trust bar** — Contador animado de años, tipo de servicio y horario
4. **Nosotros** — Descripción de la empresa y quote destacado
5. **Servicios** — 6 cards con animación al hacer scroll
6. **Contacto** — Teléfono, email, dirección, horario y CTA de correo
7. **Mapa** — Google Maps embebido con la ubicación exacta de la tienda
8. **Footer** — Créditos, email y links a redes sociales

---

## Tecnología

- HTML + CSS + JavaScript puro (sin frameworks, sin dependencias externas)
- Preloader con logo animado y barra de progreso
- Animaciones fade-up al hacer scroll (IntersectionObserver)
- Contador animado de 0 a 41 en el trust bar
- Google Maps embed con coordenadas exactas: `17.0695351, -96.7007363`

---

## Despliegue

| Servicio | Detalle |
|---|---|
| **Hosting** | [Netlify](https://netlify.com) — plan gratuito |
| **Sitio temporal** | https://sage-cactus-aaee83.netlify.app |
| **Dominio** | surtimaco.com (registrado en Hostinger) |
| **Repositorio** | https://github.com/apolo-17/surtimaco-lp |
| **Deploy automático** | Cada push a `main` actualiza el sitio en vivo |

---

## DNS (Hostinger)

Registros configurados para apuntar `surtimaco.com` a Netlify:

| Tipo | Nombre | Valor |
|---|---|---|
| `A` | `@` | `75.2.60.5` |
| `CNAME` | `www` | `sage-cactus-aaee83.netlify.app` |

> Los registros MX, TXT y CNAME de correo no se modificaron para preservar el email `Ventas@surtimaco.com`.

---

## Cómo hacer cambios

1. Editar los archivos en local
2. `git add .`
3. `git commit -m "descripción del cambio"`
4. `git push origin main`
5. Netlify despliega automáticamente en menos de 1 minuto

---

## Accesos

| Servicio | Usuario |
|---|---|
| GitHub (repositorio) | apolinar.morales.a@gmail.com |
| Netlify (hosting) | apolinar.morales.a@gmail.com |
| Hostinger (dominio) | monselramos@gmail.com |

---

## Contacto del negocio

- **Email:** Ventas@surtimaco.com
- **Teléfono:** +52 951 515 7186
- **Dirección:** Carretera Internacional 1809-A, Oaxaca de Juárez, Oax.
- **Horario:** Lunes a Viernes 9:00am – 6:30pm
- **Facebook:** [SurtimacoOax](https://www.facebook.com/SurtimacoOax)
- **Instagram:** [@surtimaco](https://www.instagram.com/surtimaco/)
