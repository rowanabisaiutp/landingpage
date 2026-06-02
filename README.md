# 🏡 Inmobiliaria Premium — Landing Page

> Landing page para una inmobiliaria de propiedades premium en México. Desarrollada con **WordPress.com** usando el editor de bloques Gutenberg (Block Editor).

🔗 **Demo en vivo:** [https://edejem.wordpress.com](https://edejem.wordpress.com)

---

## 📋 Descripción general

Página de presentación y captación de leads para una inmobiliaria especializada en propiedades de alto valor. Cubre desde la presentación de propiedades destacadas hasta un formulario de contacto directo con asesores.

---

## 🗂️ Estructura de secciones

### 1. Hero (`#inicio`)
- Imagen de fondo a pantalla completa (100vh)
- Headline principal: *"Tu hogar ideal te está esperando"*
- Subtítulo descriptivo del servicio
- Dos CTAs: **"Ver propiedades"** → `#propiedades` | **"Contactar asesor"** → `#contacto`

### 2. Barra de estadísticas
- Fondo oscuro (`#0f0f0f`) con 4 métricas en columnas:

| Métrica | Valor |
|---|---|
| Propiedades vendidas | +500 |
| Clientes satisfechos | +1,200 |
| Años de experiencia | 15 |
| Ciudades disponibles | 12 |

### 3. Propiedades destacadas (`#propiedades`)
Grid de 3 tarjetas con propiedades de ejemplo:

| Propiedad | Ubicación | Tipo | Precio |
|---|---|---|---|
| Residencia moderna · 4 recámaras | Mérida, Yucatán · 320 m² | En venta | $4,800,000 MXN |
| Villa frente al mar · 3 recámaras | Cancún, Q. Roo · 210 m² | En renta | $28,000 / mes |
| Penthouse de lujo · 2 recámaras | CDMX, Polanco · 180 m² | En venta | $12,500,000 MXN |

### 4. Quiénes somos
- Layout de dos columnas: imagen + texto
- Descripción de la empresa: *"Expertos en propiedades premium desde 2009"*
- Dos puntos diferenciadores:
  - ✅ Asesoría personalizada
  - ✅ Trámites sin complicaciones

### 5. CTA intermedio
- Sección oscura con imagen de fondo (overlay 80%)
- Headline: *"Encuentra tu propiedad ideal hoy mismo"*
- Botón único: **"Solicitar asesoría gratuita"** → `#contacto`

### 6. Contacto (`#contacto`)
- Layout dos columnas: info de contacto + formulario
- Datos de contacto:
  - 📞 +52 999 000 0000
  - ✉️ contacto@inmobiliaria.com
  - 📍 Calle Principal 123, Mérida, Yucatán
- Formulario con campos:
  - Nombre completo (requerido)
  - Correo electrónico (requerido)
  - Teléfono / WhatsApp
  - ¿Qué tipo de propiedad buscas?
  - Botón: **"Enviar solicitud"**

### 7. Footer
- Copyright: *© 2026 Inmobiliaria Premium*
- Redes sociales: Facebook · Instagram · WhatsApp

---

## 🧭 Navegación

| Ítem | Destino |
|---|---|
| Inicio | `/` |
| Sobre nosotros | `/37-2/` |
| Clientes | `/37-2/` |
| Objetivo | `/37-2/` |
| Contáctanos | `/37-2/` |

---

## 🎨 Diseño & estilo

| Elemento | Valor |
|---|---|
| Paleta principal | `#ffffff`, `#0f0f0f`, `#f5f5f3` |
| Tipografía de cuerpo | Sistema WordPress.com |
| Acento / bordes | `#e8e8e8`, `#2a2a2a` |
| Texto secundario | `#888888`, `#aaaaaa`, `#666666` |
| Border-radius | `0px` (estilo cuadrado/minimalista) |
| Espaciado | `clamp()` responsivo en todas las secciones |

**Estética general:** Minimalista de lujo. Fondos blancos y negros, tipografía ligera (`font-weight: 300`), espaciado generoso, sin bordes redondeados.

---

## 🛠️ Tecnología

| Tecnología | Uso |
|---|---|
| **WordPress.com** | Plataforma de hosting administrado |
| **Gutenberg Block Editor** | Constructor de páginas (bloques nativos + Jetpack) |
| **Jetpack Contact Form** | Formulario de contacto con integración CRM |
| **Unsplash** | Imágenes de stock vía CDN |
| **WordPress Social Links** | Iconos de redes sociales en el footer |

---

## 📦 Bloques de Gutenberg utilizados

- `wp:cover` — Secciones hero con imagen de fondo
- `wp:group` — Contenedores y layouts
- `wp:columns` / `wp:column` — Grids responsivos
- `wp:heading` — Títulos H1–H4
- `wp:paragraph` — Textos y descripciones
- `wp:buttons` / `wp:button` — CTAs
- `wp:image` — Imágenes de propiedades
- `wp:social-links` / `wp:social-link` — Footer social
- `wp:jetpack/contact-form` — Formulario de captación de leads

---

## 📱 Responsividad

El layout utiliza `clamp()` en todos los valores de espaciado y tipografía para adaptarse a cualquier tamaño de pantalla. Las tarjetas de propiedades se apilan verticalmente en móvil (se eliminó `is-not-stacked-on-mobile` intencionalmente).

---

## 🚀 Despliegue

Hosteado en **WordPress.com** (plan administrado). No requiere configuración de servidor.

Para migrar a WordPress autohospedado (VPS):
1. Exportar contenido desde `Herramientas > Exportar` en el panel de WP
2. Importarlo en una instalación de WordPress.org
3. Replicar los bloques vía editor Gutenberg o usar el XML de exportación

---

## 📸 Screenshots

| Sección | Vista |
|---|---|
| Hero | Imagen pantalla completa con CTA |
| Propiedades | Grid 3 columnas con tarjetas |
| Contacto | Formulario + datos de contacto |

---

## 📬 Contacto del proyecto

- **Sitio:** [edejem.wordpress.com](https://edejem.wordpress.com)
- **Email:** contacto@inmobiliaria.com
- **WhatsApp:** [wa.me/529990000000]()
