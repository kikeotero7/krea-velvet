# Velvet Contour · ficha

- **Qué es y para quién:** web de Velvet Contour, maquillaje a domicilio para novias, madrinas, invitadas y eventos, para particulares en España. Titular: la clienta (Velvet Contour); KREAVANCE la hace y la mantiene. NIF y domicilio solo en los textos legales.
- **Dirección pública:** `https://velvet.kreadigitalstudio.es` (GitHub Pages, `CNAME`). Web estática: sin servidor, sin base de datos, sin pagos. `prueba/`, `propuesta-b/` y `propuesta-b2/` solo redirigen a la oficial (`noindex`).

## Funciones

| Función | Estado |
|---|---|
| Portada, servicios, cómo trabajamos, técnicas, marcas y preguntas frecuentes | hecha |
| Orientador «¿Cuál es tu look?» | hecha |
| Formulario de cita: prepara el mensaje y abre WhatsApp en el móvil de la visitante | hecha |
| «Asistente Velvet» (reglas con respuestas preparadas, sin IA) | hecha |
| Modo claro / oscuro (se recuerda en el navegador, `vc-look`) | hecha |
| Portfolio de trabajos propios | pendiente («Próximamente»: faltan fotos con autorización de cada clienta) |
| Aviso legal, privacidad y cookies | a medias (faltan NIF y domicilio de la titular) |
| Vídeo con Remotion (`video/`, no se publica en la web) | a medias |

## Usuarios y roles

No hay cuentas. Cualquiera ve la web; la clienta recibe las solicitudes por WhatsApp o Gmail.

## Datos que recoge

Ninguno en un servidor. El formulario y el asistente solo preparan un mensaje en el dispositivo de la visitante, que lo envía por WhatsApp si quiere. Detalle en la sección «Legal» del [CLAUDE.md](CLAUDE.md).

## Servicios de fuera

| Servicio | Para qué | País | Se conecta sin pulsar nada |
|---|---|---|---|
| GitHub Pages | alojamiento | EE. UU. | sí (es el propio servidor) |
| Unsplash (`images.unsplash.com`) | 11 fotos de ambiente | Canadá | **sí**: recibe la IP de la visitante (dicho en privacidad y cookies) |
| WhatsApp (Meta) | solicitudes de cita | Irlanda / EE. UU. | no: solo si la visitante pulsa enviar |
| Gmail (Google) | correos de la clienta | Irlanda / EE. UU. | no: la web no conecta con Google |
| Instagram | enlace al perfil | Irlanda / EE. UU. | no: solo un enlace |

Fuentes (Cormorant Garamond y Montserrat, OFL 1.1) alojadas en `fonts/` con su licencia. Sin Google Fonts, mapas, vídeos incrustados, analítica, píxeles ni librerías de CDN.

## Cobros

No cobra en la web. Presupuesto cerrado por WhatsApp.

## Estado de alta (skill `krea-alta-proyecto`)

Comprobado el 05-12-2026.

| Sección | Punto | Estado |
|---|---|---|
| 1 | Sección «Legal» en el CLAUDE.md | ✅ |
| 1 | Nada de fuera desde el navegador (fuentes, librerías, iconos) | ✅ fuentes en `fonts/`, sin librerías de fuera. Solo las fotos de Unsplash (ver pendiente) |
| 2 | Entrada y cuentas, borrar cuenta, descargar datos | no aplica (no hay cuentas) |
| 2 | Formulario: información básica y casilla de privacidad sin marcar | ❌ casilla sin marcar ✅; debajo solo dice la finalidad. Falta «Responsable, Legitimación, Destinatarios, Derechos» (necesita el nombre de la titular) |
| 2 | IA declarada | no aplica (el asistente es de reglas y lo dice) |
| 2 | Correos automáticos | no aplica (no envía correos) |
| 2 | Copias de seguridad | no aplica (sin base de datos; el código está en GitHub) |
| 3 | Aviso legal con titular, NIF, dirección y correo en el pie | ❌ faltan NIF y domicilio de la titular |
| 3 | Privacidad con datos, plazos y proveedores con país | ✅ (falta el mismo NIF y domicilio) |
| 3 | Condiciones de uso | ✅ en el aviso legal |
| 3 | Cookies: solo técnicas | ✅ (`vc-look`, `va-hint`) |
| 3 | Red en ventana privada: nada a Google, Meta, YouTube, CDN o analítica | ✅ comprobado el 05-12-2026: solo la propia web e `images.unsplash.com`. `grep fonts.googleapis/fonts.gstatic` sin resultados |
| 3 | Desistimiento y reembolso antes de pagar | no aplica en la web (no se paga en línea). La señal y la cancelación, en el presupuesto (decide la clienta) |
| 3 | Licencias y origen de imágenes, fuentes y código | ❌ falta el origen de `foto-portada.webp`, `cierre-brocha.jpg`, `og-velvet.jpg`, logotipo y sellos. Fuentes ✅ con OFL en `fonts/` |
| 3 | Sin reseñas inventadas, promesas, temporizadores ni logos ajenos | ✅ (marcas nombradas como texto: falta que la clienta confirme que las usa) |
| 3 | Edad mínima y menores | ✅ menores de 14, a través de madre, padre o tutor |
| 3 | Seguridad: RLS, claves, validación | no aplica (sin backend) |
| 3 | HTTPS y cabeceras | ❌ por revisar: GitHub Pages no deja poner cabeceras propias (CSP, marcos) |
| 3 | Límite de intentos | no aplica (el formulario no envía a ningún servidor) |
| 3 | Chequeo de seguridad de KREAVANCE Clients (`chequeo_web`) | ❌ pendiente de pasar en la dirección publicada |
| 3 | Móvil, tableta, ordenador y modo oscuro | ✅ |
| 3 | Accesibilidad básica | ✅ |
| 3 | Velocidad (Lighthouse móvil ≥ 85) | ❌ por medir |
| 3 | SEO básico (`robots.txt`, `sitemap.xml`, datos estructurados) | ❌ faltan `robots.txt` y `sitemap.xml` |
| 3 | Formularios probados | ✅ abre WhatsApp con el mensaje |
| 3 | Revisión de Codex y OK de Kike con captura | en cada PR |
| 4 | Tiendas | no aplica (es una web) |
| 5 | Presupuesto firmado con la clienta | ❓ |
| 5 | Contrato de encargado (RGPD art. 28) | no aplica de momento: KREAVANCE no toca datos de sus clientas (llegan a su WhatsApp y Gmail) |
| 5 | Textos legales con los datos de la clienta y revisados por ella | ❌ faltan NIF y domicilio |
| 5 | Dominio a nombre de la clienta | ❌ vive en un subdominio de KREAVANCE (`kreadigitalstudio.es`) |
| 5 | Guía corta para la clienta | ❌ |
| 5 | Autorización de fotos propias | ❌ antes de publicar el portfolio |
| 6 | Camino de la visitante (llega, pide cita, se va) | ✅ nada de Google; Unsplash sí |

## Pendiente de Kike

- Pedir a la clienta **nombre o razón social, NIF y domicilio** para el aviso legal y la privacidad.
- Confirmar el **origen** de `foto-portada.webp`, `cierre-brocha.jpg`, `og-velvet.jpg`, `logotipo.webp` y `sello-*.webp` (y si alguna es de IA).
- Decidir si se **alojan en la web las 11 fotos de Unsplash** (así la visita no pasa la IP a Unsplash) o, mejor, se cambian por trabajos propios con autorización.
- Que la clienta confirme que usa de verdad las marcas nombradas (MAC, NARS, Sephora, Estée Lauder, Bobbi Brown).
- Dominio propio de la clienta y presupuesto firmado con mantenimiento.
- Confirmar que KREAVANCE entra en la licencia gratuita de Remotion antes de usar `video/` para la clienta.
