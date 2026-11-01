# CLAUDE.md — Portfolio Thomas Restrepo
# Stack: Astro + TypeScript + CSS
# Deploy: Vercel → portfolio-gamma-roan-67.vercel.app


---

## Contexto del proyecto

Portfolio profesional de Thomas Restrepo, Medellín, Colombia.
Repo: github.com/Thomasrr29/portfolio
Stack: Astro + TypeScript + CSS vanilla. NO migrar a otro framework.

Fuente de verdad del contenido: este archivo (actualizado nov 2026
con la información base de las hojas de vida). Si no está aquí, no existe.

---

## Posicionamiento

Título en el hero: "Product Engineer · Backend & IA"
Dos ángulos que el sitio combina:
· Backend: más de un año construyendo productos en startups con
  NodeJS, NestJS, TypeScript, PostgreSQL y Redis.
· IA: formación en machine learning y redes neuronales; sistemas de
  agentes basados en LLMs con supervisión humana. Python (FastAPI) y TypeScript.
Voz: "Aprendo por necesidad: primero entiendo el problema de negocio
y después construyo la solución."

NUNCA usar: Full Stack Developer.

---

## Experiencia — en este orden

### 1. ShareFlow — Cofundador y Líder Técnico
Oct 2025 – Actualidad · Medellín
Plataforma de publicidad DOOH programática que conecta pantallas con anunciantes.
· Marketplace de pantallas digitales (anunciantes encuentran y compran espacios)
· App móvil de venta de espacios publicitarios
· DSP: PostgreSQL (datos y configuración) + Redis (decisiones en tiempo real),
  estándares OpenRTB 2.6 y VAST
· Verificación de contenido con IA: analiza cada elemento de la pieza, calcula
  probabilidades por categoría y decide si es adecuada para la pantalla
· Sistema de recomendación de pantallas para campañas
· Negociaciones con empresas DOOH en Colombia, Chile y Uruguay
· Concurso Calle Viva de Ruta N: propuesta de ciudad inteligente con pantallas conectadas
NO inventar métricas de facturación o usuarios.

### 2. Freelance — Desarrollador Freelance · 2026 – Actualidad
· El Zar de la Noche: sitio web para el grupo de discotecas en Bello (Soho,
  Salvaje y 220 Voltios) + propuesta de integración de reservas, captura de
  datos y pantallas publicitarias
· Plataforma de cursos en línea: compra de cursos y visualización de clases
· Integración blockchain: backend conectado a tokenización de activos reales (RWA)

### 3. Funeraria San Gabriel — Desarrollador de Software · Jun 2025 – Jun 2026
· Pagos en línea con Wompi, arquitectura para alta demanda de transacciones
· CRM interno (NestJS, Prisma, PostgreSQL)
· Mensajería masiva con Callbell (API de WhatsApp Business)
· Transformación digital: mapeo de procesos por área para automatización

Kodland ya no se muestra en el portfolio.

---

## Proyectos con enlace (ProfessionalProjects.astro)
· Sistema de pagos — pagos.funerariasangabriel.com
· Cotizador funerario — membership-production-b533.up.railway.app/cotizacion
· Shareflow Ads — ads.shareflow.me
· Soluciones DOOH (administración y comercialización de espacios) — shareflow.me
· El Zar de la Noche — zar-de-la-noche.vercel.app
· Siendo Tres (centro integral de psicología, Envigado) — siendo-tres.vercel.app

---

## Proyectos de IA propios
· Sistema multiagente para creación de sitios web: agentes de investigación de
  marca, branding, UX/UI, textos y desarrollo, con aprobación humana en cada
  etapa. Claude Code, skills, archivos de agentes, Astro, Next.js.
· Sistema de agentes para edición de video: corta clips y agrega textos,
  animaciones y subtítulos. Claude Code, skills, archivos de agentes.
· Decabot (hackathon, ago 2026): prototipo de compra agéntica para Decathlon,
  agente conversacional que recomienda productos y se conecta vía MCP.

---

## Stack (categorías mostradas en Stack.astro)
· Inteligencia artificial: machine learning, redes neuronales, IA generativa,
  LLMs, agentes de IA, sistemas multiagente, MCP
· Herramientas de IA: Claude Code, Claude API, n8n, Langflow
· Backend: NodeJS, NestJS, TypeScript, Python, FastAPI, APIs REST
· Frontend: Next.js, Astro
· Bases de datos: PostgreSQL, MongoDB, DynamoDB, Redis, Prisma
· Integraciones: Wompi, Callbell, Google APIs, OpenRTB 2.6, VAST
· Nube (AWS): EC2, ECS, Lambda, S3, RDS, VPC, Route 53, IAM, CloudWatch
· Herramientas: Git, GitHub, Railway

---

## Educación y logros
· Administración Tecnológica — ITM. En curso, 3.er semestre.
· Bootcamp intensivo de desarrollo de software — Riwi. 2023 – 2024 (1 año).
· Fundamentos de Inteligencia Artificial — Talento Tech. 2024.
· Concurso Nacional Totto (2026): propuesta de innovación en equipo de tres.

## Idiomas
· Español: nativo
· Inglés: B1 general EF SET (oct 2026). Hablar B2, leer B2, escuchar B1, escribir A2.

---

## Contacto
Medellín, Colombia · thomasrr29@gmail.com · +57 305 333 3747
LinkedIn: linkedin.com/in/thomasrpo · GitHub: github.com/Thomasrr29

---

## Diseño — instrucciones exactas para Astro + CSS

Tipografía (importar desde Google Fonts):
- Display / nombres: DM Serif Display
- Body / UI: Outfit (weights: 300, 400, 500)
- Tags / labels / monospace: DM Mono (weights: 400, 500)

Variables CSS (definir en :root en un archivo global.css):
--accent: #1D9E75;
--accent-light: #E1F5EE;
--accent-dark: #085041;
--text-primary: inherit del sistema
--text-muted: color secundario del sistema
--border: 0.5px solid rgba(0,0,0,0.12)
--radius-md: 8px;
--radius-lg: 12px;

Estilo general:
· Editorial minimal. Sin gradientes. Sin glassmorphism. Sin sombras.
· Sin Inter, Roboto, Space Grotesk — son genéricos y diluyen la identidad.
· Layouts con asimetría intencional en el hero (nombre grande izquierda,
  contacto derecha). Grid limpio para proyectos y stack.
· Separadores de sección: línea 0.5px + label DM Mono uppercase 11px
  con color acento. Misma altura visual en todas las secciones.
· Tags de stack: DM Mono 10-11px · padding 4px 8px · fondo neutro
  claro · border 0.5px · border-radius 4px.
· Animaciones: SOLO fade-in + translateY(8px) → 0 en entrada,
  con stagger entre elementos. Nada más. Sin hover effects en exceso.
· Dark mode: soportar via prefers-color-scheme. Fondo oscuro neutro
  (no negro puro), acento #1D9E75 funciona en ambos modos.

Estructura de archivos Astro a crear:
src/
  components/
    Hero.astro
    Experience.astro
    ExperienceItem.astro
    Stack.astro
    Projects.astro
    ProjectCard.astro
    Education.astro
    Contact.astro
    SectionLabel.astro   ← componente reutilizable para labels de sección
  layouts/
    Layout.astro         ← ya existe, modificar head con fonts + meta
  pages/
    index.astro          ← importar todos los componentes en orden
  styles/
    global.css           ← variables CSS, reset, tipografía base

Orden de secciones en index.astro:
1. Hero
2. Experience
3. AIProjects
4. Stack
5. Projects
6. Education (incluye logros e idiomas)
7. Contact

---

---

## Reglas absolutas — no negociables

· CERO fabricación. Si no está en este CLAUDE.md, no existe.
· NUNCA presentar ShareFlow con métricas de facturación o usuarios.
· NUNCA usar "Full Stack Developer" en ninguna parte del sitio.
· Bullets de experiencia = ACCIÓN + ESPECIFICIDAD TÉCNICA.
· El portfolio debe poder leerse en 45 segundos y dejar claro:
  (1) quién es, (2) qué ha construido, (3) con qué stack.
