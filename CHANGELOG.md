# PRISMA Inteligente · CHANGELOG

## v2.10 — Nombres en español y correo comercial (2026-12-02)

- «PRISMA Budget Intelligence» pasa a «PRISMA Presupuestos y control» y «PRISMA Cost Intelligence» a «PRISMA Costos y rentabilidad», como en la propuesta comercial: tarjetas de Tecnología, vitrina de capturas (título, pestañas y textos alternativos) y opciones del formulario.
- Contacto: nueva tarjeta «Correo comercial» con comercial@prismainteligente.com (enlace mailto). Datos estructurados: se agrega `email`.

## v2.9 — Nombre «Melissa» (2026-12-01)

- «Meliza Alvarado» pasa a «Melissa Alvarado» en Socios, Contacto, datos estructurados, nota de WhatsApp del formulario y aviso de privacidad (responsable).
- Aviso AP-1.3: fecha corregida a diciembre de 2026.

## v2.8 — Correo empresarial (2026-12-01)

- Aviso de privacidad AP-1.3: el correo para asuntos de privacidad pasa de mjalvar@gmail.com a melissa@prismainteligente.com. El formulario registra AP-1.3.

## v2.7.1 — Experiencia (2026-12-01)

- República Dominicana: se retira la nota «uno de los socios trabajó en el sector bananero dominicano como gerente financiero».

## v2.7 — Francisco Barboza Cardenas deja de aparecer en el sitio (2026-12-01, pendiente de aprobación)

- «Socios»: se retira su perfil y su foto (`assets/francisco.*.webp`). Queda solo el perfil de Meliza, con un título nuevo en lugar de «Dos trayectorias complementarias».
- Contacto: se retira su tarjeta de WhatsApp. El botón flotante de WhatsApp pasa al número de Meliza (+506 8421 5705).
- Datos estructurados: se retira de `founder`.
- Aviso de privacidad AP-1.2: Meliza Alvarado Ugalde vuelve a ser la responsable, con el correo mjalvar@gmail.com. El formulario registra AP-1.2.

## v2.6 — Actualización comercial (2026-11-26, pendiente de aprobación; depende del PR #8)

- «Nuestras soluciones»: tres servicios nuevos (Automatización de procesos administrativos; Planificación financiera y solicitudes de crédito, con aclaración de que PRISMA no es intermediario financiero ni garantiza la aprobación; Auditorías agronómicas de campo), con íconos propios y el mismo estilo. Los cuatro existentes se conservan.
- Formulario: 9 servicios. Cultivos: se agregan Plátano (separado de Banano), Palma y Tubérculos; Arroz ya estaba. El simulador suma los mismos tres cultivos, con una unidad sugerida y editable.
- Terminología: «período» pasa a «mensual» o «mes» en los textos de Budget y Cost Intelligence. Las capturas reales no se modifican.
- Cobertura: «Costa Rica y Latinoamérica» en el título, la descripción, las palabras clave, los datos estructurados (areaServed), la portada, la presencia regional y la imagen para redes.

## v2.5 — Bloque 5: sistema de captación comercial (2026-11-25, pendiente de aprobación)

- Formulario comercial único (Netlify Forms, `solicitud-comercial`) en lugar de «Escríbanos en un minuto». Servicio preseleccionado según el botón: diagnóstico (portada y oferta), demostración, simulador y «Agendar una reunión».
- Campos obligatorios: servicio, nombre y apellido, empresa, país, correo o teléfono internacional y autorización. Opcionales: cargo, cultivo o actividad, necesidad.
- Registro con referencia única estable en los reintentos (PRI-AAAAMMDD-XXXXXX), origen, evidencia de consentimiento, versión del aviso (AP-1.0) y autorización de cifras.
- La confirmación aparece solo si Netlify responde con éxito. WhatsApp con Meliza es opcional y se ofrece después del registro, con un mensaje estructurado.
- Autorización de cifras del simulador independiente y coherente entre simulador, formulario, registro y WhatsApp. Sin ella, las cifras no se envían.
- Nueva página `privacidad.html` (aviso AP-1.0). Datos del responsable pendientes de confirmación: no publicar hasta completarlos.
- Antispam: honeypot y Akismet de Netlify, sin reCAPTCHA. Sin analítica ni dependencias nuevas.
- Botón flotante y WhatsApp de cada socio sin cambios.

## v2.4 — Bloque 4: optimización del rendimiento (2026-11-25, pendiente de aprobación)

- Imágenes y fuentes extraídas del HTML (antes en Base64) a `assets/`, con huella de contenido en el nombre y caché de un año (`immutable`) en `netlify.toml`. El HTML pasa de 796 KB a 87 KB.
- La versión de mayor tamaño de cada fotografía es el mismo archivo aprobado, copiado byte a byte. Se añadieron versiones reducidas (solo escaladas, sin recorte) con `srcset`/`sizes` para portada en celular, franja, casos y logos.
- Precarga de la imagen de portada según el tamaño de pantalla (`fetchpriority="high"`); `decoding="async"` en imágenes fuera de la primera pantalla.
- Capturas de Budget Intelligence (`img/`): caché de un día.
- Sin cambios en textos, CSS, simulador, formularios, WhatsApp, etiqueta de Google Search Console, canonical, robots.txt, sitemap ni redirecciones.

## v2.3 — Bloque 3: exhibición tecnológica (2026-11-25, pendiente de aprobación)

- Sección Tecnología: vitrina de **PRISMA Budget Intelligence** con 5 capturas reales de la aplicación (v0.5.1-beta) tomadas con datos ficticios de demostración (empresa «Agrícola Demo S.A.», fincas DEMO-N/S/E/O). Pestañas accesibles: Consolidado, Por finca, Por actividad, Actividad × finca, Escenarios.
- Problema que resuelve, beneficios por público, lista «Funciona hoy» / «En desarrollo» y nota de carga por Excel y CSV (sin integraciones ERP).
- **PRISMA Cost Intelligence** pasa a «En desarrollo y validación», con sus capacidades de análisis y sin capturas (el prototipo usa datos reales).
- Tarjeta Budget: «control» → «aprobación» (el control presupuestario aún no está implementado).
- Frase de la tarjeta Budget: «Validado con datos presupuestarios reales de operaciones agroindustriales, mediante pruebas de conciliación con los archivos de origen».
- Imágenes WebP en `img/` (760 px y tamaño completo: 1400 o 1130 px según la captura; el nombre indica el ancho real), `sizes` ajustado al ancho mostrado, carga diferida. Sin cambios en las demás secciones, la etiqueta de Google Search Console ni el canonical.

## v2.0 — Activos, flota y tecnología operacional (2026-09-27)

**Alcance de esta versión.** v2.0 cubre los tres materiales que existen hoy: la página web (este repositorio), el video animatic y el documento de storyboard/producción. La metodología maestra, el catálogo comercial, el portafolio, la especificación de PRISMA Intelligence y las presentaciones no se revisaron, porque no estaban disponibles. Cuando se incorporen, deben alinearse con la terminología de este archivo.

**Principio.** Activos, flota y tecnología operacional son una dimensión del sistema de Performance Management, con su propio módulo (M3), y no un producto aparte. PRISMA no se presenta como empresa de maquinaria, GPS ni telemetría.

### Página web

| Tipo | Cambio |
| --- | --- |
| MODIFY | "Todo está conectado": la cadena de 7 nodos (Campo → … → Valor) pasa a ser la arquitectura del sistema operacional. Resultado ↑ Procesos ↑ Personas + Activos + Materiales ↑ Plan + Estándares ↑ Datos + Tecnología, con Finanzas (costo + caja + valor) como banda transversal. |
| MODIFY | Texto de la misma sección: "Personas, activos, materiales, procesos, finanzas y datos están conectados." |
| MODIFY | Capacidades: "Ocho disciplinas" → "Nueve disciplinas. Una visión integrada.", en cuadrícula 3×3. |
| ADD | Capacidad M3 · Assets, Fleet & Telematics / Activos, Flota & Telemetría: "Maquinaria, vehículos y tecnología operacional convertidos en capacidad productiva medible." Incluye la imagen `assets/img/cap-activos.jpg`. |
| ADD | Códigos M1–M9 con nombre de módulo en inglés en cada capacidad, para unificar la terminología con la metodología. |
| RENAME | "Finanzas & Liquidez" → "Finanzas, Caja & Capital de trabajo" (M8). "Datos & Control" → "Datos, Control & Gestión" (M9). |
| MODIFY | Descripciones de M1, M2, M5, M6, M7, M8 y M9 alineadas con el alcance de cada módulo (TCO, drivers, calidad de datos, etc.). |
| ADD | Sección "Activos, flota y tecnología operacional" (`#activos`). Contiene la pregunta central de M3; las cuatro dimensiones (disponibilidad, utilización, desempeño, calidad de ejecución), sin índice combinado; la cadena de desempeño de activos (Necesidad → … → Resultado) con definiciones; los frameworks por tipo de activo (tractor/maquinaria, camión, vehículo liviano, combustible); telemetría como evidencia; y el enfoque independiente de marcas. |
| MODIFY | Programas: 6 → 7. Se agrega Asset & Fleet Performance ("Convierta maquinaria y flota en capacidad productiva medible"). |
| ADD | Módulos que combina cada programa (p. ej. Asset & Fleet = M3 + M2 + M6 + M9) y leyenda M1–M9. |
| ADD | Servicios: las cinco formas de intervención aplicadas a activos y flota (Radiografía Focalizada — Fuel Performance / Machinery Utilization; Diseño de Soluciones — Fleet Control System; Implementation & Performance — Telematics Management; Integrated Performance Management — Asset Performance). |
| MODIFY | Maqueta de PRISMA Intelligence: menú con Control Tower, Producción, Agronomía, Activos & Flota, Mano de obra, Materiales, Costos, Caja, Excepciones, Acciones y Valor. KPIs de utilización de flota, ralentí y L/ha junto a los financieros. Excepción de ralentí en estado "en investigación", con valor "potencialmente evitable, aún no es ahorro". |
| ADD | PRISMA Data Hub: ERP, Excel/CSV, sistemas de producción y financieros, GPS, telemetría, combustible, mantenimiento, controladores de aplicación, apps de operadores y sensores/IoT. |
| ADD | Medición de valor: ejemplo de ralentí (identificado → combustible potencialmente evitable → capacidad liberada → mecanismo de monetización → resultado observado → validación financiera → valor capturado). Aclara que capacidad liberada no equivale a ahorro. |
| MODIFY | Hero: entradas del prisma Campo · Personas · Activos · Datos. El hero sigue centrado en PRISMA, no en maquinaria. |
| MODIFY | SEO: palabras clave, `og:description` y `knowsAbout` incluyen flota, telemetría y desempeño de activos. |
| KEEP | Metodología de 5 etapas, cadena Dato → Valor, cinco formas de intervención, estados de valor (Identificado → Sostenido), Nosotros, Insights, contacto y configuración central. |

### Video animatic (89,5 s)

| Tipo | Cambio |
| --- | --- |
| MODIFY | Escena 1: tarjetas de Flota, Combustible, Telemetría · GPS y Maquinaria reemplazan Logística, Ventas, Calidad y Cadena de suministro. |
| ADD | Escena 2: pregunta "¿Cuánto trabajo productivo sale de nuestra flota?". |
| MODIFY | Escena 3: entradas del prisma Campo → Personas → Máquinas y flota → Materiales → Procesos → Costos → Caja → Datos. |
| MODIFY | Escena 5: "Seis líneas de trabajo" → "Nueve disciplinas" (M1–M9). Resuelve también la inconsistencia v1.0 entre las 6 líneas del video y los 5 servicios de la web. |
| ADD | Escena 6: nodos Maquinaria y flota y Telemetría & GPS; nuevo desafío "Flota con baja utilización y alto consumo" (4 desafíos). |
| REMOVE | Escena 6: nodo genérico "Tecnología", reemplazado por el más específico "Telemetría & GPS". |
| ADD | Escena 8: resultado "Maquinaria y flota más productivas" (sin cifras). |
| MODIFY | Timing: HUB 12,5 → 14 s; escenas 2 y 4, 8,5 → 8 s; cierre 16 → 15,5 s. La duración total no cambia. |
| KEEP | Metáfora del prisma, metodología, República Dominicana, cierre y llamado a conectar. El archivo v1.0 se conserva aparte. |

### Documento de storyboard

| Tipo | Cambio |
| --- | --- |
| ADD | Sección "Versión 2.0" con este changelog resumido. |
| MODIFY | Tabla de timing, beats y encabezados de escena con los nuevos tiempos. |
| MODIFY | Storyboard de las escenas 1, 2, 3, 5, 6 y 8 (VO, texto en pantalla, visual). |
| MODIFY | Prompts visuales de las escenas 1 y 5 (tractor con pulverizadora, camión, surtidor, pantalla de guiado GPS como un fragmento más). |
| MODIFY | Concepto: "6 líneas" → "9 disciplinas"; 4 desafíos en el HUB. |

## Matriz de consistencia (v2.0)

| Concepto | Web | Video | Storyboard |
| --- | --- | --- | --- |
| Arquitectura Personas + Activos + Materiales / Procesos / Resultado | Sí (Todo está conectado) | Parcial (entradas del prisma) | Parcial (escena 3) |
| Nueve disciplinas M1–M9 | Sí | Sí (escena 5) | Sí |
| M3 Activos, Flota & Telemetría como módulo propio | Sí | Sí | Sí |
| Siete programas, incl. Asset & Fleet Performance | Sí | No aplica (el video no muestra programas) | No aplica |
| Cadena de desempeño de activos | Sí | No (fuera del alcance de 90 s) | No |
| Disponibilidad / Utilización / Desempeño / Calidad sin índice único | Sí | No aplica | No aplica |
| Telemetría como evidencia, no mapa | Sí | Sí (Telemetría & GPS como especialidad dentro del HUB) | Sí |
| Combustible conectado con actividad y resultado | Sí (framework y ejemplo de valor) | Parcial (L/ha en escena 1) | Parcial |
| Diferencia tractor / camión / vehículo liviano | Sí | No aplica | No aplica |
| Capacidad ≠ ahorro | Sí (maqueta y ejemplo de valor) | Sí (resultados sin cifras) | Sí |
| Independiente de marcas | Sí (no se nombra ninguna marca) | Sí | Sí |
| PRISMA Intelligence con Activos & Flota | Sí | No aplica | No aplica |
| Data Hub con GPS, telemetría, combustible y mantenimiento | Sí | No aplica | No aplica |
| Metodología de 5 etapas | Sí | Sí | Sí |

Pendientes fuera del alcance: metodología maestra, catálogo comercial, portafolio, especificación de PRISMA Intelligence (entidades, pantallas, roadmap) y presentaciones.

## Auditoría final

- Búsqueda de "8 capacidades", "ocho capacidades", "8 disciplinas", "ocho disciplinas", "6 programas" y "seis programas" en web, video y storyboard: sin coincidencias.
- Listas de módulos sin Activos & Flota: ninguna. Revisados capacidades, programas, maqueta, Data Hub, escena 3, escena 5 y escena 6.
- Marcas de tecnología: no aparece ninguna en los materiales.
- Cifras: todas las de la web y del video están marcadas como ilustrativas; no hay ahorros ni resultados atribuidos a clientes.

## v1.0 (2026-09-26 / 27)

Primera versión del sitio (8 capacidades, 6 programas), del video animatic y del paquete de producción.
