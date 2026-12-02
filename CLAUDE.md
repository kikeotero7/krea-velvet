# Velvet Contour · forma de trabajar

- Web de **Velvet Contour** (maquillaje a domicilio para novias, invitadas, madrinas y eventos). Cliente de KREAVANCE. La titular de la web es la clienta (Bea), no KREAVANCE: sus datos van en el aviso legal y la privacidad, nunca datos personales de clientas en el repo.
- Web estática en GitHub Pages (`CNAME` → `velvet.kreadigitalstudio.es`). Sin servidor, sin base de datos, sin pagos. `prueba/`, `propuesta-b/` y `propuesta-b2/` solo redirigen a la web oficial (`noindex`).
- Fuentes alojadas en la propia web (`fonts/`), nada de Google Fonts ni CDN. `video/` es un proyecto base de Remotion (no se publica en la web).
- Antes de publicar: repasar la sección «Legal» (skill `krea-legal-apps`) y enseñar captura a Kike.

## Legal

Revisión con la skill `krea-legal-apps` (secciones 2, 3 y 3 bis) el 02-12-2026. Rama `legal/revision-3bis`. **No sustituye a un abogado.**

### Qué es y qué datos toca

- **Datos que recoge:** ninguno en un servidor. El formulario de cita y el asistente solo preparan un mensaje en el dispositivo de la visitante, que ella envía por WhatsApp si quiere (nombre, servicio, fecha, localidad, personas, estilo y detalles). Después llegan por WhatsApp o Gmail a la clienta.
- **Datos sensibles:** fotos de clientas (derechos de imagen) cuando se publique el portfolio; posibles menores (comuniones); alergias o piel sensible si la clienta lo cuenta por WhatsApp (dato de salud, fuera de la web).
- **A quién vende:** particulares en España. No vende en línea: presupuesto cerrado por WhatsApp.
- **Proveedores:** GitHub Pages (EE. UU.), Unsplash (Canadá, imágenes enlazadas), WhatsApp (Meta) y Gmail (Google).
- **Cookies:** solo técnicas en el almacenamiento del navegador (`vc-look`, `va-hint`).
- **IA:** no hay. El «Asistente Velvet» es de reglas con respuestas preparadas.

### Estado

| # | Punto | Estado | Nota / propuesta |
|---|---|---|---|
| 1 | Aviso legal (LSSI art. 10) | ❌ | Faltan nombre y apellidos o razón social, **NIF** y **domicilio** de la titular. Pedirlos a la clienta y añadirlos (no inventar). |
| 2 | Política de privacidad | ✅ | Responsable, finalidades, bases, plazos, destinatarios, derechos y AEPD. Falta el mismo NIF y domicilio del punto 1. |
| 3 | Condiciones de uso de la web | ✅ | En el aviso legal («Condiciones de uso», «Precios y presupuestos»). |
| 4 | Condiciones de contratación del servicio | ❓ | Decide la clienta: señal, cancelación, cambios de fecha, qué incluye el presupuesto. Propuesta: una página «Condiciones del servicio» que se manda con cada presupuesto. |
| 5 | Política de cookies | ✅ | Solo técnicas. Arreglado: faltaba `va-hint` (almacenamiento de sesión del aviso del asistente). |
| 6 | Desistimiento, cancelación y reembolsos | ❓ | El servicio se contrata a distancia (WhatsApp) con particulares. Si aplican los 14 días o la excepción de servicios con fecha concreta (LGDCU art. 103) lo decide un abogado; la política de señal y reembolso, la clienta. Propuesta: incluirla en el presupuesto antes de pagar la señal. |
| 7 | Información sobre la IA (RIA art. 50) | ➖ | No hay IA. Aun así el asistente dice ahora que es automático y no es una persona ni IA. |
| 8 | Versión y fecha en cada documento | ✅ | Arreglado: «Versión de diciembre de 2026» en aviso legal, privacidad y cookies. |
| 9 | Casillas separadas y sin marcar | ✅ | Una sola casilla de privacidad, sin marcar. No hay comunicaciones comerciales que pedir. |
| 10 | Registro trazable de la aceptación | ✅ | Sin servidor no se guarda nada; arreglado: el mensaje de WhatsApp lleva «He leído y acepto la política de privacidad (versión de diciembre de 2026)», que queda en el chat. |
| 11 | Nada cargado antes de aceptar cookies | ✅ | No hay cookies ni rastreo que necesiten aviso. |
| 12 | Minimización | ✅ | Solo lo necesario para la cita; teléfono y correo llegan solo si la visitante escribe. |
| 13 | Derechos (acceso, borrado, etc.) | ✅ | Por correo, explicado en la privacidad. No hay cuentas de usuario. |
| 14 | Contrato de encargado con proveedores (RGPD art. 28) | ❓ | WhatsApp y Gmail personales no dan contrato de encargado. Propuesta: WhatsApp Business y, si crece, Google Workspace (con su DPA). Decide la clienta. |
| 15 | Fuentes con licencia | ✅ | Cormorant Garamond y Montserrat (SIL Open Font License 1.1), alojadas en `fonts/`. Sin conexión con Google. |
| 16 | Imágenes con licencia y origen apuntado | ❓ | Unsplash: licencia de Unsplash (uso comercial permitido, ver lista abajo). Sin origen apuntado: `foto-portada.webp`, `cierre-brocha.jpg`, `og-velvet.jpg`, `logotipo.webp` y `sello-*.webp`. Propuesta: que Kike confirme de dónde salen; si alguna es generada con IA, decirlo en el aviso legal. Mejor aún: alojar las de Unsplash en la web (deja de pasar la IP a Unsplash) y cambiarlas por trabajos propios. |
| 17 | IA declarada en la web | ➖ | No hay IA. |
| 18 | Edad mínima y menores | ✅ | La privacidad pide que la solicitud de menores de 14 años la haga su madre, padre o tutor. |
| 19 | Auditoría de seguridad (`krea-auditoria-seguridad`) | ➖ | Web estática sin backend ni formularios que envíen a un servidor. |
| 20 | Registro de actividades de tratamiento | ❓ | La clienta trata datos de clientas de forma habitual. Propuesta: hacerlo con la herramienta gratuita «Facilita RGPD» de la AEPD. |
| 21 | EIPD | ➖ | No hay tratamiento a gran escala ni datos de salud en la web. |
| 22 | Baja de correos de marketing | ➖ | No se envían correos comerciales. Si se empiezan a mandar, casilla propia y enlace de baja. |
| 23 | Plazo de conservación y borrado programado | ❓ | La privacidad dice «solicitudes sin reserva: máximo un año». El borrado de chats de WhatsApp y correos es a mano. Propuesta: recordatorio cada 3 meses para borrar lo que pase del plazo; los plazos los decide la clienta. |
| 24 | Datos de usuarios y la IA | ➖ | No hay IA. |
| 25 | Lista pública de servicios con su país | ✅ | Arreglado: la privacidad lista WhatsApp, Gmail, GitHub Pages y Unsplash con su país y garantías. |
| 26 | SDK y rastreo de terceros | ✅ | Ninguna librería de analítica, publicidad ni errores. Solo imágenes de Unsplash (dicho en privacidad y cookies). |
| 27 | Menores | ✅ | Ver punto 18. Para fotos de menores, ver punto 40. |
| 28 | Plan ante brechas de seguridad | ❓ | Plan abajo. Falta decidir quién lo lleva (la clienta o KREAVANCE por encargo). |
| 29 | Cancelar tan fácil como contratar · botón de desistimiento | ➖ | No hay contratación ni suscripción en línea. |
| 30 | Renovación automática | ➖ | No hay suscripciones. |
| 31 | Temporizadores u ofertas falsas | ✅ | No hay. |
| 32 | Aceptar / Rechazar igual de visibles, sin premarcadas | ✅ | La casilla de privacidad va sin marcar. Las opciones marcadas del orientador no son consentimientos. |
| 33 | Reseñas reales | ➖ | No hay reseñas ni valoraciones. Si se añaden: solo de clientas reales y diciendo cómo se comprueba. |
| 34 | Promesas que se cumplen | ✅ | Arreglado: quitados «garantizando un acabado impecable», «garantizar máxima durabilidad», «garantizando absoluta tranquilidad» y «máximas garantías de higiene» (web y asistente). Kike puede revisar el tono. |
| 35 | Marcas de otras empresas | ❓ | «Marcas con las que trabajamos»: MAC, NARS, Sephora, Estée Lauder y Bobbi Brown, escritas con las letras de la web (no son sus logos). Nombrarlas es válido solo si la clienta las usa de verdad. Propuesta: que la clienta lo confirme; nunca poner sus logos oficiales ni dar a entender patrocinio. |
| 36 | Código de terceros en la web | ✅ | Ninguna librería: todo el código es propio. |
| 37 | Remotion en `video/` | ❓ | Remotion tiene licencia propia: gratis para personas y empresas de hasta 3 trabajadores; si no, licencia de empresa de pago. Propuesta: que Kike confirme que KREAVANCE entra en la gratuita antes de usarlo para la clienta. |
| 38 | Contenido que suben los usuarios | ➖ | La web no deja subir nada. |
| 39 | Accesibilidad | ✅ | Revisión básica: `lang="es"`, textos alternativos, campos con etiqueta, pestañas con teclado, `prefers-reduced-motion`. Microempresa de servicios: exenta de la Ley Europea de Accesibilidad. |
| 40 | Fotos de clientas (derechos de imagen) | ❓ | El portfolio está vacío («Próximamente»). Antes de subir ninguna foto: consentimiento **por escrito** de cada clienta (y de padre, madre o tutor si es menor), diciendo dónde se publica (web, Instagram) y que puede retirarlo. Propuesta: preparar un modelo de autorización para la clienta, revisado por abogado. |

**Resumen:** 19 ✅ · 1 ❌ · 10 ❓ · 10 ➖

### Origen de las imágenes

- Unsplash (licencia de Unsplash, uso comercial sin atribución obligatoria), enlazadas desde `images.unsplash.com`: `photo-1774814304885-bb5cc796a6c3`, `photo-1709477542170-f11ee7d471a0`, `photo-1646335940347-819e906aee46`, `photo-1758613656229-d7434bf4b7ea`, `photo-1764269719546-afc8567db7c6`, `photo-1677001458966-de3f79363c12`, `photo-1512496015851-a90fb38ba796`, `photo-1677001458801-5dd67e594b77`, `photo-1677001458909-76d7d788b004`, `photo-1596704017254-9b121068fb31`, `photo-1636023730877-233b9237d4ec`. Son fotos de ambiente, no trabajos de Velvet Contour (lo dice el aviso legal).
- Logotipo y sellos (`logotipo.webp`, `sello-*.webp`): subidos por Kike el 17-10-2026. Origen por confirmar.
- `foto-portada.webp`, `cierre-brocha.jpg`, `og-velvet.jpg`: origen por confirmar.

### Plan ante una brecha de datos

Los datos están en el WhatsApp y el Gmail de la clienta, no en la web. Si se pierde o roban el móvil, o alguien entra en esas cuentas:
1. Cerrar sesiones abiertas y cambiar contraseñas (Google y WhatsApp), activar verificación en dos pasos.
2. Apuntar qué pasó, cuándo y qué datos de quién pueden estar afectados.
3. Si hay riesgo para las personas, avisar a la AEPD en 72 horas (sede.aepd.es) y, si el riesgo es alto, a las clientas afectadas.
4. Quién lo lleva: **[por decidir: la clienta, con ayuda de KREAVANCE]**.
