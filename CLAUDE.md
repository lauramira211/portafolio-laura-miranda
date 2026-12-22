# CLAUDE.md — Portafolio de Laura Miranda

Idioma de trabajo: **español**.

## Qué es
Portafolio personal de una sola página de **Laura Miranda** (Bogotá, Colombia): automatiza negocios con IA,
emprendedora, +1 año con automatizaciones de IA, fundadora de **Somosscarlett** (framework local para construir software sobre CLIs de IA).

- Archivo único: `index.html` (HTML + CSS + JS en el mismo archivo, sin frameworks ni build).
- Ubicación fija de clones: `C:\Users\Usuario\Documents\pagina web\Link pagina web\portafolio-forja\`.
- Referencia de diseño: sitio de Carlos Domínguez (analizado con REA). Se copió **estructura y estilo**,
  nunca textos, marca, cifras, video ni imágenes. Todo el contenido es de Laura.

## Estructura de la página
1. Menú fijo: logo "✦ Laura **Miranda**", Portafolio, Recurso gratis, botón "Hablemos".
2. Portada (`#top`): "El código improvisado falla en silencio; el código **seguro escala**." + brasas animadas.
3. Sobre mí (`#sobre-mi`): foto con insignia "L", dos párrafos, ubicación, 2 botones.
4. Portafolio (`#portafolio`): solo Somosscarlett (framework, somosscarlett.com); el otro proyecto está en proceso y no se muestra (pedido de Laura).
   La tarjeta de Scarlett CRM se quitó a pedido.
5. Cómo trabajo (`#proceso`): Diagnóstico, Blueprint, Construcción.
6. Llamado a la acción (`#guia`): botón a somosscarlett.com (reemplazó el recurso gratis con formulario, a pedido).
7. Pie de página: © 2026 Laura Miranda, TikTok y LinkedIn.

Secciones **eliminadas a pedido**: Servicios, Contacto (y el título "Lo que he forjado" del portafolio).

## Idiomas
- Español e inglés (botón EN/ES del menú; por defecto según el navegador; `?lang=en` fuerza inglés). Las traducciones están en el objeto `EN` del script: todo texto nuevo o cambiado necesita la suya.

## Diseño
- Paleta **morada** tomada de sus sitios: `#a78bfa` (acento), `#c4b5fd` (claro), `#7c3aed` (final de degradado),
  `#6d28d9` (profundo). Fondos: `#110f0d`, `#151210`, líneas `#272320`. Variables en `:root`
  (los nombres `--amber/--orange/--red` se conservan, pero ahora son morados).
- Tipografías (Google Fonts): **Fraunces** (títulos, cursiva + negrita) y **Geist** (texto).
- Animaciones: brasas en la portada, pulso, aparición al hacer scroll (`.rv` → `.in`). Respeta `prefers-reduced-motion`.
- Tarjetas de proyecto grandes: clase `.feat`; la de "en construcción": `.feat.soon`.

## Reglas de trabajo
- Mantener un solo `index.html`; assets (foto, capturas) en `assets/`.
- Antes de dar un cambio por hecho, verlo en el navegador. Servir con `py -m http.server 8791 --bind 127.0.0.1`
  desde esta carpeta y abrir `http://127.0.0.1:8791/index.html`.
- No inventar datos de Laura (cifras, clientes, tecnologías): si falta algo, preguntar o dejar `[placeholder]`.
- No escribir llaves, contraseñas ni datos privados en este archivo ni en commits.

## Pendiente
- [ ] Foto de Laura (sección Sobre mí; hay un `<img>` comentado listo en `assets/laura.jpg`).
- [ ] WhatsApp o enlace de agenda para "Hablemos" y "Escríbeme por WhatsApp" (hoy apuntan a `#contacto`, que ya no existe).
- [ ] Enlaces reales de TikTok y LinkedIn (hoy `href="#"`).
- [ ] Capturas de los proyecto 01 (opcional) y nombre/detalle del proyecto 02.
- [ ] Descripción para buscadores (`<meta name="description">` sigue con placeholder).
- [x] Publicado en https://portafolio-laura-miranda.vercel.app (2026-12-22, `vercel deploy --prod` subiendo solo `index.html`; faltan foto y correo).
- Visitas: Umami (https://stats.somosscarlett.com), sitio «Portafolio Laura»; la línea de `script.js` va antes de `</head>`. El clic en «Ir a somosscarlett.com» se cuenta como evento `clic-ir-a-web`.
