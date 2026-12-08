# CLAUDE.md — Portfolio Thomas Restrepo
# Stack: Astro + TypeScript + CSS (sin React ni librerías de animación)
# Deploy: Vercel → www.thomasrestrepo.com (también portfolio-gamma-roan-67.vercel.app)


---

## Contexto del proyecto

Portfolio profesional de Thomas Restrepo, Medellín, Colombia.
Repo: github.com/Thomasrr29/portfolio
Stack: Astro + TypeScript + CSS vanilla. NO migrar a otro framework.

Fuente de verdad del contenido: este archivo (actualizado el 8 dic 2026
con el CV del 18 nov 2026). Si no está aquí, no existe. Si el CV cambia,
primero se actualiza este archivo y después los componentes.

---

## Posicionamiento

Título en el hero: "Product Engineer · Backend & IA"
Mensaje central (del resumen del CV): construye desde la necesidad del
cliente hasta el producto en producción. Primero entiende el problema
(psicología de quien compra, jobs to be done, lógica del negocio), después
prioriza lo que genera impacto y lo lanza rápido como MLP, con desarrollo
asistido por IA. Base técnica en backend, sistemas en tiempo real,
automatización y agentes de IA.

NUNCA usar: Full Stack Developer.

---

## Experiencia — en este orden

### 1. ShareFlow — Líder Técnico
Oct 2025 – Nov 2026 · Medellín
Plataforma DOOH programática que conecta pantallas digitales con anunciantes.
· Entrevistó a más de 10 dueños de pantallas y redefinió el producto: de
  software de publicidad a infraestructura de pantallas propia, con venta
  programática y lugares de entretenimiento como frentes clave
· DSP con subastas en tiempo real sobre OpenRTB + reproductor de pantallas
  en Rust (Redis para decisiones en caliente, PostgreSQL como plano de
  control); respondió por la estabilidad de la plataforma en producción
· Lanzó el marketplace de pantallas y la app de venta; entregó verificación
  de contenido con IA y recomendación de pantallas
NO inventar métricas de facturación o usuarios.

### 2. Funeraria San Gabriel — Desarrollador de Software · Jun 2025 – Jun 2026
· Recordatorios de pago automatizados a partir del proceso de cartera
  mapeado; los usaba un equipo de 6 personas
· Mensajería masiva (hasta 1.000 mensajes) con colas, caché e idempotencia
  para proteger la base heredada en Firebird y al proveedor (Callbell)
· Pagos de membresías en línea con Wompi y automatización de cotizaciones
  (cientos de pagos de cuotas mensuales); arrancó un CRM para el equipo
  de servicios (NestJS, Prisma, PostgreSQL)

### 3. El Zar de la Noche — Desarrollador freelance · Oct – Nov 2026 · Bello
· Sitios web para el ecosistema de discotecas (Soho, Salvaje y 220 Voltios)
  + propuesta de reservas, captura de datos y pantallas publicitarias

La plataforma de cursos y la integración blockchain salieron del CV en
nov 2026; no se muestran. Kodland tampoco.

---

## En producción (Projects.astro, con captura en src/assets/projects)
· Sistema de pagos (Funeraria San Gabriel) — pagos.funerariasangabriel.com
· Cotizador funerario (Funeraria San Gabriel) — membership-production-b533.up.railway.app/cotizacion
· ShareFlow Ads — ads.shareflow.me
· Soluciones DOOH (ShareFlow) — shareflow.me
· El Zar de la Noche — zar-de-la-noche.vercel.app
· Siendo Tres (centro integral de psicología, Envigado) — siendo-tres.vercel.app
Prototipos (solo texto): Belts Party, Essential Inventory (Odoo).

---

## Proyectos propios (OwnProjects.astro)
· Lupi (en curso, Medellín): ecosistema de puntos compartido entre negocios
  familiares (tenis, morrales y café); bot de WhatsApp con memoria de
  conversación sobre el Claude SDK y una base de datos vectorial
· Constructor de sitios multiagente (en curso): marca, storytelling, UX/UI,
  textos, animaciones y construcción, con base en psicología del consumidor
  y aprobación humana en cada etapa
· Agentes de edición de video (en curso): cortan clips y agregan textos,
  animaciones y subtítulos
· Decabot (hackathon, ago 2026): compra agéntica para Decathlon, agente
  conversacional que recomienda productos y se conecta vía MCP
· Goinn (Medellín): app social para descubrir eventos; enseñó a mantener
  el alcance de un MVP en lo que más importa

---

## Habilidades (Stack.astro, mismas categorías del CV)
· Producto: descubrimiento con clientes, jobs to be done, priorización,
  definición de MLP, KPIs de producto, integración a procesos del negocio
· Desarrollo con IA: Claude Code con spec y plan primero, Claude SDK,
  agentes con tool use y manejo de contexto, MCP, n8n, Langflow
· Backend: NestJS (guards, interceptors, pipes, decoradores), TypeScript,
  Python (FastAPI), Rust, PostgreSQL, Prisma, MongoDB, Redis, colas,
  idempotencia, sistemas en tiempo real
· Nube y DevOps: AWS (EC2, ECS, Lambda, S3, RDS, DynamoDB, EventBridge, SNS,
  IAM, CloudWatch), Docker, CI/CD, Railway
· Frontend: Next.js, React
· Negocio: ventas a clientes, alianzas, Meta y TikTok Ads

---

## Formación
· Administración Tecnológica — ITM. Jul 2025 – actualidad, grado esperado dic 2029.
· Bootcamp de desarrollo de software — Riwi. Oct 2023 – 2024.
Cursos:
· Cloud Computing — estudIA. Ago – dic 2026.
· Inteligencia Artificial — Talento Tech. Feb – jul 2025.
Logros:
· Concurso Nacional Totto (2026): propuesta de innovación en equipo de tres.
· Calle Viva · Ruta N: propuesta de ciudad inteligente con pantallas conectadas (ShareFlow).

## Idiomas
· Español: nativo
· Inglés: conversacional

---

## Contacto
Medellín, Colombia · thomasrr29@gmail.com · +57 305 333 3747
LinkedIn: linkedin.com/in/thomasrpo · GitHub: github.com/Thomasrr29
Instagram: instagram.com/thomasrpo_

---

## Diseño

Tipografía (Google Fonts, cargadas en Layout.astro):
- DM Serif Display: solo el nombre del hero y la frase de contacto
- Outfit 400/500: todo el texto
- DM Mono 400/500: rótulos, fechas, metadatos y tags

Tokens en src/styles/global.css (claro por defecto, oscuro con
prefers-color-scheme). Tres niveles de texto (primary, secondary, muted).
El acento (#1D9E75; #0B6B4F como texto en claro) va SOLO en el botón
"Escríbeme" y en los rótulos de sección.

Distribución:
· Cada sección es una cuadrícula de dos columnas: rótulo a la izquierda
  (DM Mono 11px, raya 24px, fijo al hacer scroll), contenido a la derecha.
  En pantallas de menos de 860px se apila.
· Secciones separadas por una línea 0.5px y el mismo espacio vertical.
· Experiencia: empresa, rol, fechas a la derecha, máximo 3 viñetas, tags.
· En producción: capturas reales en dos columnas; prototipos como lista.
· Proyectos propios: tarjetas con borde 0.5px; Lupi ocupa el ancho completo.

Estilo:
· Editorial minimal. Sin gradientes, glassmorphism, sombras ni palabras
  gigantes de fondo. Una sola apariencia en toda la página.
· Foto: la del CV, en color natural, sin filtros.
· Animaciones: SOLO fade-in + translateY(8px) → 0 al entrar, y se
  desactivan con prefers-reduced-motion. Sin JavaScript, todo se ve.
· Imágenes con <Image> de astro:assets (salen en webp y al tamaño justo).

Orden de secciones en index.astro:
1. Hero
2. Experience (Experiencia)
3. Projects (En producción)
4. OwnProjects (Proyectos propios)
5. Stack (Habilidades)
6. Education (Formación, cursos, logros e idiomas)
7. Contact

---

## Reglas absolutas — no negociables

· CERO fabricación. Si no está en este CLAUDE.md, no existe.
· NUNCA presentar ShareFlow con métricas de facturación o usuarios.
· NUNCA usar "Full Stack Developer" en ninguna parte del sitio.
· Bullets de experiencia = ACCIÓN + ESPECIFICIDAD TÉCNICA.
· El portfolio debe poder leerse en 45 segundos y dejar claro:
  (1) quién es, (2) qué ha construido, (3) con qué stack.
