<div align="center">

<img src="./assets/upc-logo.png" alt="Logo de la Universidad Peruana de Ciencias Aplicadas" width="90" />

<p>Universidad Peruana de Ciencias Aplicadas<br>
Carrera de Ingeniería de Software</p>

<p><strong>1ASI0730</strong><br>
<strong>Aplicaciones Web</strong><br>
NRC<br>
<strong>8093</strong></p>

<h3>Informe del Trabajo Final</h3>

<p>Docente<br>
<strong>Bautista Ubillús, Efrain Ricardo</strong></p>

<p>Equipo<br>
<strong>UniLink</strong><br>
Proyecto<br>
<strong>CompuCare</strong></p>

<p><strong>Integrantes</strong></p>

<table align="center">
<thead>
<tr><th align="left">Código</th><th align="left">Apellidos y Nombres</th></tr>
</thead>
<tbody>
<tr><td>u202419311</td><td>Okuhama Diaz, Matthew Shinko</td></tr>
<tr><td>u202214499</td><td>Yauri Barrios, Antony David</td></tr>
<tr><td>u20231B331</td><td>Miranda Romero, Sergio Luis</td></tr>
<tr><td>u202323911</td><td>Diaz Caruzo, Edgard Daniel</td></tr>
</tbody>
</table>

<p><strong>Período 202620</strong></p>

<p><strong>Diciembre 2026</strong></p>

</div>

---

# Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
| :---: | :---: | :--- | :--- |
| **1.0.0** | 20/09/2026 | Yauri Barrios, Antony | **Entrega 1 – AV1 (Sprint 1).** Primera versión del informe junto con la Landing Page v1.0.0: Capítulo I (startup, problemática y 5W2H, Lean UX Process y segmentos objetivo), Capítulo II (competidores, entrevistas y needfinding), Capítulo III (user stories y product backlog), Student Outcome y Sprint 1 (configuración de repositorios con GitFlow y Conventional Commits). |
| **2.0.0** | 10/10/2026 | Yauri Barrios, Antony | **Entrega 2 – TB1 (Sprint 2).** Se incorpora la Web App v1.0.0 (BC01 a BC05 con API de demostración) y la Landing Page v2.0.0. El informe agrega el Capítulo IV (guías de estilo, arquitectura de información, diseño UX/UI y arquitectura DDD) y el Sprint 2. |
| **3.0.0** | 15/11/2026 | Yauri Barrios, Antony | **Entrega 3 – AV2 (Sprint 3).** Se incorpora la RESTful API v1.0.0 junto con la Web App v2.0.0 y la Landing Page v3.0.0. El informe atiende las observaciones de la Entrega 2: carátula compacta, Bounded Contexts por dominios, Big Picture y Design-Level EventStorming, lenguaje ubicuo, C4, modelo de base de datos, Sprint Goals en español, repositorios, releases y despliegues en Azure, y el Sprint 3. |
| **4.0.0** | 02/12/2026 | Yauri Barrios, Antony | **Entrega 4 – TB2 (Sprint 4).** Pasarela de pagos Stripe en modo test en la RESTful API v2.0.0, la Web App v3.0.0 y la Landing Page v4.0.0. El informe alinea las user stories con la Web App y atiende las observaciones de la Entrega 3: carátula sin tabla, estadísticas de colaboración, Hypothesis Statements en español, diagramas de clases y ERD, Sprint 4, documentación de endpoints, guion de las entrevistas de validación, conclusiones y anexos con usuarios de prueba. Se incorporan las entrevistas de validación de los cuatro integrantes, el video About-the-Team y el repositorio pasa a llamarse `compucare-report`. Se incorpora Diaz Caruzo, Edgard al equipo. Tras la revisión del TB2: carátula con la estructura requerida; capturas de *Insights → Contributors*; Problem Statement y tabla de hipótesis según *Lean UX* (3.ª ed.); Ubiquitous Language en inglés; escenarios adicionales en las user stories; enlace del prototipo a la Web App; diagramas C4 de contexto, contenedores y componentes alineados a los Bounded Contexts; Sprint 3 Goal orientado al negocio; capturas de ejecución y despliegue en lugar de notas pendientes; duración y captura del video About-the-Product. |

---

# Project Report Collaboration Insights

El trabajo colaborativo se documenta a partir del historial de los cuatro repositorios de la organización **upc-pre-202620-1asi0730-8093-UniLink** en GitHub: ramas de trabajo, commits y Pull Requests.

**Método.** Las capturas corresponden a *Insights → Contributors* de GitHub (periodo *Last 3 months*, que cubre todo el desarrollo) al cierre del TB2, en la rama por defecto (`main`) de cada repositorio, e incluyen los commits del informe final integrados con el PR #29: [Landing Page](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/graphs/contributors), [Web Application](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/graphs/contributors), [RESTful API](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/graphs/contributors) e [Informe](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report/graphs/contributors). GitHub no cuenta los commits de merge. Cuentas de GitHub: `@KazeKesh` es Yauri Barrios, Antony; `@okudiaz124`, Okuhama Diaz, Matthew; `@SergioM1r` y `@dym4njiroo` (en el informe), Miranda Romero, Sergio, y `@Dan-trax`, Diaz Caruzo, Edgard. En las capturas también aparecen `@AldairRamos13` y `@LEFEROX`, personas que ya no integran el equipo.

### Insights → Contributors por repositorio

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

### Pull Requests verificables

| Evidencia | Repositorio | Autor de los commits | Aporte verificable |
| :--- | :--- | :--- | :--- |
| [PR #3](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/3) | Web Application | Yauri Barrios, Antony | BC01 Identity and Access: inicio de sesión, recuperación de contraseña, empleados y perfil |
| [PR #5](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/5) | Web Application | Miranda Romero, Sergio | BC02 Companies and Equipment: inventario de equipos y ubicaciones |
| [PR #6](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/6) | Web Application | Miranda Romero, Sergio | Traducciones ES/EN de todas las pantallas |
| [PR #8](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/8) | Web Application | Okuhama Diaz, Matthew | BC04 Service Requests: tickets, gestión y asignaciones |
| [PR #12](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/12) | Web Application | Diaz Caruzo, Edgard | Pago de suscripción y renovación en la pasarela de pruebas |
| [PR #20](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/20) | Web Application | Yauri Barrios, Antony | Pagos con Stripe en modo test |
| [PR #2](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/2) | RESTful API | Yauri Barrios, Antony | BC02 Companies: empresas, ubicaciones y equipos |
| [PR #5](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/5) | RESTful API | Okuhama Diaz, Matthew | BC04 Service Requests: ciclo de vida y línea de tiempo |
| [PR #7](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/7) | RESTful API | Diaz Caruzo, Edgard | Puerto y adaptador de la pasarela de pagos |
| [PR #11](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/11) | RESTful API | Miranda Romero, Sergio | BC01 IAM: JWT, BCrypt y autorización por roles |
| [PR #12](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/12) | RESTful API | Miranda Romero, Sergio | BC03 Subscriptions: planes, cobertura y mantenimientos |
| [PR #16](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/16) | RESTful API | Yauri Barrios, Antony | Cambio de Culqi a Stripe en modo test |
| [PR #1](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/pull/1) | Landing Page | Diaz Caruzo, Edgard | Acciones del hero, panel de demostración y footer |
| [PR #2](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/pull/2) | Landing Page | Miranda Romero, Sergio | Nuevo video About-the-Product |
| [PR #21](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report/pull/21) | Informe | Okuhama Diaz, Matthew | Documentación del Sprint 2, conclusiones y anexos |
| [PR #29](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report/pull/29) | Informe | Los cuatro integrantes | Informe final del TB2: perfiles, modelos por *Bounded Context*, Sprints 3 y 4, entrevistas de validación y anexos |

**Observación:** los cuatro integrantes registran commits en los cuatro repositorios. En el informe, cada integrante documentó su propio perfil, su entrevista de validación y las secciones de los *Bounded Contexts* y sprints que lideró. Los enlaces a *Insights → Contributors* de cada repositorio también se listan en el Anexo F.

---

# Contenido

## Tabla de Contenidos

- [Student Outcome](#student-outcome)

- [Capítulo I: Introducción](#capítulo-i-introducción)
    - [1.1. Startup Profile](#11-startup-profile)
        - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
        - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
    - [1.2. Solution Profile](#12-solution-profile)
        - [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
        - [1.2.2. Lean UX Process](#122-lean-ux-process)
            - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
            - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
            - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
            - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
    - [1.3. Segmentos objetivo](#13-segmentos-objetivo)

- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
    - [2.1. Competidores](#21-competidores)
        - [2.1.1. Análisis competitivo](#211-análisis-competitivo)
        - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    - [2.2. Entrevistas](#22-entrevistas)
        - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
        - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
        - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
    - [2.3. Needfinding](#23-needfinding)
        - [2.3.1. User Personas](#231-user-personas)
        - [2.3.2. User Task Matrix](#232-user-task-matrix)
        - [2.3.3. User Journey Mapping](#233-user-journey-mapping)
        - [2.3.4. Empathy Mapping](#234-empathy-mapping)
    - [2.4. Big Picture Event Storming](#24-big-picture-event-storming)
    - [2.5. Ubiquitous Language](#25-ubiquitous-language)

- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
    - [3.1. User Stories](#31-user-stories)
    - [3.2. Impact Mapping](#32-impact-mapping)
    - [3.3. Product Backlog](#33-product-backlog)

- [Capítulo IV: Product Design](#capítulo-iv-product-design)
    - [4.1. Style Guidelines](#41-style-guidelines)
        - [4.1.1. General Style Guidelines](#411-general-style-guidelines)
        - [4.1.2. Web Style Guidelines](#412-web-style-guidelines)
    - [4.2. Information Architecture](#42-information-architecture)
        - [4.2.1. Organization Systems](#421-organization-systems)
        - [4.2.2. Labeling Systems](#422-labeling-systems)
        - [4.2.3. SEO Tags and Meta Tags](#423-seo-tags-and-meta-tags)
        - [4.2.4. Searching Systems](#424-searching-systems)
        - [4.2.5. Navigation Systems](#425-navigation-systems)
    - [4.3. Landing Page UI Design](#43-landing-page-ui-design)
        - [4.3.1. Landing Page Wireframe](#431-landing-page-wireframe)
        - [4.3.2. Landing Page Mock-up](#432-landing-page-mock-up)
    - [4.4. Web Applications UX/UI Design](#44-web-applications-uxui-design)
        - [4.4.1. Web Applications Wireframes](#441-web-applications-wireframes)
        - [4.4.2. Web Applications Wireflow Diagrams](#442-web-applications-wireflow-diagrams)
        - [4.4.3. Web Applications Mock-ups](#443-web-applications-mock-ups)
        - [4.4.4. Web Applications User Flow Diagrams](#444-web-applications-user-flow-diagrams)
    - [4.5. Web Applications Prototyping](#45-web-applications-prototyping)
    - [4.6. Domain-Driven Software Architecture](#46-domain-driven-software-architecture)
        - [4.6.1. Design-Level Event Storming](#461-design-level-event-storming)
        - [4.6.2. Software Architecture Context Diagram](#462-software-architecture-context-diagram)
        - [4.6.3. Software Architecture Container Diagrams](#463-software-architecture-container-diagrams)
        - [4.6.4. Software Architecture Components Diagrams](#464-software-architecture-components-diagrams)
    - [4.7. Software Object-Oriented Design](#47-software-object-oriented-design)
        - [4.7.1. Class Diagrams](#471-class-diagrams)
    - [4.8. Database Design](#48-database-design)
        - [4.8.1. Database Diagrams](#481-database-diagrams)

- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
    - [5.1. Software Configuration Management](#51-software-configuration-management)
        - [5.1.1. Software Development Environment Configuration](#511-software-development-environment-configuration)
        - [5.1.2. Source Code Management](#512-source-code-management)
        - [5.1.3. Source Code Style Guide & Conventions](#513-source-code-style-guide--conventions)
        - [5.1.4. Software Deployment Configuration](#514-software-deployment-configuration)
    - [5.2. Landing Page, Services & Applications Implementation](#52-landing-page-services--applications-implementation)
        - [5.2.1. Sprint 1](#521-sprint-1)
            - [5.2.1.1. Sprint Planning 1](#5211-sprint-planning-1)
            - [5.2.1.2. Aspect Leaders and Collaborators](#5212-aspect-leaders-and-collaborators)
            - [5.2.1.3. Sprint Backlog 1](#5213-sprint-backlog-1)
            - [5.2.1.4. Development Evidence for Sprint Review](#5214-development-evidence-for-sprint-review)
            - [5.2.1.5. Execution Evidence for Sprint Review](#5215-execution-evidence-for-sprint-review)
            - [5.2.1.6. Services Documentation Evidence for Sprint Review](#5216-services-documentation-evidence-for-sprint-review)
            - [5.2.1.7. Software Deployment Evidence for Sprint Review](#5217-software-deployment-evidence-for-sprint-review)
            - [5.2.1.8. Team Collaboration Insights during Sprint](#5218-team-collaboration-insights-during-sprint)
        - [5.2.2. Sprint 2](#522-sprint-2)
            - [5.2.2.1. Sprint Planning 2](#5221-sprint-planning-2)
            - [5.2.2.2. Aspect Leaders and Collaborators](#5222-aspect-leaders-and-collaborators)
            - [5.2.2.3. Sprint Backlog 2](#5223-sprint-backlog-2)
            - [5.2.2.4. Development Evidence for Sprint Review](#5224-development-evidence-for-sprint-review)
            - [5.2.2.5. Execution Evidence for Sprint Review](#5225-execution-evidence-for-sprint-review)
            - [5.2.2.6. Services Documentation Evidence for Sprint Review](#5226-services-documentation-evidence-for-sprint-review)
            - [5.2.2.7. Software Deployment Evidence for Sprint Review](#5227-software-deployment-evidence-for-sprint-review)
            - [5.2.2.8. Team Collaboration Insights during Sprint](#5228-team-collaboration-insights-during-sprint)
        - [5.2.3. Sprint 3](#523-sprint-3)
            - [5.2.3.1. Sprint Planning 3](#5231-sprint-planning-3)
            - [5.2.3.2. Aspect Leaders and Collaborators](#5232-aspect-leaders-and-collaborators)
            - [5.2.3.3. Sprint Backlog 3](#5233-sprint-backlog-3)
            - [5.2.3.4. Development Evidence for Sprint Review](#5234-development-evidence-for-sprint-review)
            - [5.2.3.5. Execution Evidence for Sprint Review](#5235-execution-evidence-for-sprint-review)
            - [5.2.3.6. Services Documentation Evidence for Sprint Review](#5236-services-documentation-evidence-for-sprint-review)
            - [5.2.3.7. Software Deployment Evidence for Sprint Review](#5237-software-deployment-evidence-for-sprint-review)
            - [5.2.3.8. Team Collaboration Insights during Sprint](#5238-team-collaboration-insights-during-sprint)
        - [5.2.4. Sprint 4](#524-sprint-4)
            - [5.2.4.1. Sprint Planning 4](#5241-sprint-planning-4)
            - [5.2.4.2. Aspect Leaders and Collaborators](#5242-aspect-leaders-and-collaborators)
            - [5.2.4.3. Sprint Backlog 4](#5243-sprint-backlog-4)
            - [5.2.4.4. Development Evidence for Sprint Review](#5244-development-evidence-for-sprint-review)
            - [5.2.4.5. Execution Evidence for Sprint Review](#5245-execution-evidence-for-sprint-review)
            - [5.2.4.6. Services Documentation Evidence for Sprint Review](#5246-services-documentation-evidence-for-sprint-review)
            - [5.2.4.7. Software Deployment Evidence for Sprint Review](#5247-software-deployment-evidence-for-sprint-review)
            - [5.2.4.8. Team Collaboration Insights during Sprint](#5248-team-collaboration-insights-during-sprint)
    - [5.3. Validation Interviews](#53-validation-interviews)
        - [5.3.1. Diseño de Entrevistas](#531-diseño-de-entrevistas)
        - [5.3.2. Registro de Entrevistas](#532-registro-de-entrevistas)
        - [5.3.3. Evaluaciones según heurísticas](#533-evaluaciones-según-heurísticas)
    - [5.4. Video About-the-Product](#54-video-about-the-product)

- [Conclusiones](#conclusiones)
    - [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
    - [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

---

# Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:

**ABET – EAC - Student Outcome 5**

**Criterio:** La capacidad de funcionar efectivamente en un equipo cuyos miembros juntos proporcionan liderazgo, crean un entorno de colaboración e inclusivo, establecen objetivos, planifican tareas y cumplen objetivos. En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 5.

| Criterio específico | Acciones realizadas | Conclusiones |
| :--- | :--- | :--- |
| **Trabaja en equipo para proporcionar liderazgo en forma conjunta** | **Miranda Romero, Sergio**<br>*AV1*<br>• Coordinó la definición del problema de TI en PYMEs y redactó el análisis 5W2H.<br>• Delimitó el alcance del MVP a la aplicación web, sin componentes móviles.<br>*TB1*<br>• Actualizó las User Stories, agregó las Technical Stories y reformuló los Hypothesis Statements.<br>*AV2*<br>• Lideró el Big Picture Event Storming en sus cuatro fases y el lenguaje ubicuo.<br>*TB2*<br>• Lideró en la RESTful API los contextos BC01 Identity and Access y BC03 Subscriptions, y la migración inicial de la base de datos.<br><br>**Yauri Barrios, Antony**<br>*AV1*<br>• Participó en la definición y organización del análisis de competidores.<br>• Contribuyó en la elaboración de los apartados de entrevistas, needfinding y herramientas de análisis UX.<br>• Coordinó con el equipo la organización de la información y evidencias del Capítulo 2.<br>*TB1*<br>• Actualizó el registro de entrevistas del Capítulo 2 y los perfiles del equipo.<br>*AV2*<br>• Lideró la primera versión de la RESTful API y su despliegue en Azure App Service y Azure Static Web Apps.<br>• Elaboró el Design-Level Event Storming del BC02.<br>*TB2*<br>• Lideró el cambio de la pasarela de pagos de Culqi a Stripe en modo test y la publicación de los releases de cada entrega.<br><br>**Okuhama Diaz, Matthew**<br>*AV1*<br>• Asumió el rol de Aspect Leader en la publicación de la Landing Page del Sprint 1.<br>• Definió las convenciones de control de versiones con GitFlow y Conventional Commits.<br>*TB1*<br>• Lideró la documentación del Sprint 2, las conclusiones, la bibliografía y los anexos.<br>*AV2*<br>• Lideró la atención de las observaciones docentes sobre DDD, EventStorming, C4 y el modelo de base de datos.<br>*TB2*<br>• Lideró el *shared kernel* de la Web App y de la RESTful API, y el contexto BC04 Service Requests en ambos.<br><br>**Diaz Caruzo, Edgard**<br>*TB2*<br>• Lideró el puerto y el adaptador de la pasarela de pagos en la RESTful API y su integración en la Web App.<br>• Lideró las mejoras de la Landing Page v4.0.0: acciones del hero, panel de demostración y footer. | • El liderazgo compartido permitió acotar el proyecto a un MVP web enfocado y viable desde el AV1.<br><br>• Rotar el liderazgo por *Bounded Context* en el AV2 y el TB2 permitió que cada integrante sea responsable de una parte del dominio en la Web App y en la RESTful API.<br><br>• Separar la pasarela de pagos en un puerto permitió cambiar de proveedor en el TB2 sin afectar el trabajo de los demás. |
| **Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos.** | **Miranda Romero, Sergio**<br>*AV1*<br>• Planificó las entregas del Capítulo 1 y guió la elaboración de los supuestos e hipótesis Lean UX.<br>• Consolidó el Lean UX Canvas v2 priorizando los 2 segmentos de usuario clave.<br>• Elaboró los Impact Maps de ambos segmentos.<br>*TB1*<br>• Coordinó con el equipo el alineamiento de las historias del backlog con el Capítulo III.<br>*AV2*<br>• Documentó con fotos y descripciones cada fase del EventStorming para que el equipo validara el modelo del dominio.<br>*TB2*<br>• Implementó el BC02, la internacionalización ES/EN y la API de demostración de la Web App.<br>• Grabó y publicó el nuevo video About-the-Product en la Landing Page.<br>• Actualizó en el informe las user stories, el product backlog, los modelos de BC01 y BC03 y registró su entrevista de validación del Segmento 2.<br><br>**Yauri Barrios, Antony**<br>*AV1*<br>• Organizó y desarrolló contenido correspondiente a competidores, entrevistas y needfinding.<br>• Elaboró herramientas de análisis como User Personas, User Task Matrix, User Journey Mapping y Empathy Mapping.<br>• Coordinó la integración de los resultados obtenidos en las diferentes actividades del Capítulo 2.<br>*TB1*<br>• Integró los avances de los compañeros en el informe y en la Web App.<br>*AV2*<br>• Corrigió la carátula y actualizó los repositorios, releases y despliegues del informe.<br>• Enlazó la Landing Page con la aplicación web publicada.<br>*TB2*<br>• Implementó el BC01 y el BC03 en la Web App, y el BC02 y el BC05 en la RESTful API.<br>• Revisó e integró mediante Pull Requests los aportes de todos los integrantes.<br>• Integró el informe final: estadísticas de colaboración, repositorios y releases, Sprint 3, anexos y su entrevista de validación del Segmento 1.<br><br>**Okuhama Diaz, Matthew**<br>*AV1*<br>• Estructuró y documentó las tareas del Sprint Backlog 1, organizando las evidencias de ejecución y colaboración.<br>• Elaboró los diagramas del Capítulo IV: wireframes, mock-ups, user flows, C4, clases y base de datos.<br>• Facilitó el trabajo paralelo del equipo mediante GitFlow y la gestión de permisos en GitHub.<br>*TB1*<br>• Desarrolló el BC04 Service Requests en la Web App y actualizó la Landing Page v2.0.0.<br>*AV2*<br>• Integró la interfaz bilingüe de la Web App y el video About-the-Product en la Landing Page.<br>*TB2*<br>• Implementó el BC05 en la Web App y el contexto de notificaciones en la RESTful API.<br>• Redactó en el informe el guion de validación, la entrevista del técnico de soporte, los resultados por tarea, el Student Outcome y las conclusiones.<br><br>**Diaz Caruzo, Edgard**<br>*TB2*<br>• Se integró al equipo en el TB2 y desarrolló el pago de cotizaciones, renovación y registro en la pasarela de pruebas.<br>• Documentó la configuración de las llaves de prueba y los endpoints de pago.<br>• Documentó en el informe su perfil, el Sprint 4, el modelo de BC05, su entrevista de validación del Segmento 2 y los hallazgos según heurísticas. | • La planificación por entrega permitió cumplir los entregables del AV1, TB1, AV2 y TB2 con un release de cada producto.<br><br>• La estandarización temprana de los entornos de desarrollo y de GitFlow facilitó el cumplimiento de las metas técnicas sin conflictos de código.<br><br>• La revisión por Pull Requests en el TB2 permitió integrar al nuevo integrante y repartir los commits entre los cuatro miembros del equipo. |

---

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

UniLink es una startup académica orientada al desarrollo de soluciones digitales que faciliten la gestión de servicios
para empresas. Su propuesta actual se enfoca en el mantenimiento y reparación de computadoras mediante un modelo de
suscripción mensual.

La startup propone centralizar la contratación y organización del soporte técnico a través de una aplicación web. Desde
esta plataforma, las empresas podrán registrar solicitudes, consultar al técnico asignado, conocer el estado de las
atenciones y acceder al historial de sus equipos.

UniLink se encargará de seleccionar, capacitar y coordinar a los técnicos responsables de brindar el servicio. Asimismo,
gestionará su pago mediante los ingresos provenientes de las suscripciones y los servicios adicionales aprobados por las
empresas.

* **Misión:** Brindar a las empresas una forma organizada y accesible de gestionar el mantenimiento y reparación de sus
  computadoras, mediante una plataforma web que permita solicitar soporte técnico, dar seguimiento a las atenciones y
  conocer la cobertura de su suscripción.


* **Visión:** Consolidarnos como una alternativa de soporte técnico empresarial que destaque por la transparencia de sus
  planes, la organización de sus atenciones y el seguimiento del estado de los equipos informáticos.

### 1.1.2. Perfiles de integrantes del equipo

<div align="left">
  <img src="./assets/profiles/FotoMatthew.jpeg" alt="Matthew Shinko Okuhama Diaz" width="200">
</div>

**Matthew Shinko Okuhama Diaz**

* **Código de estudiante:** U202419311
* **Carrera:** Ingeniería de Software

Estudiante de pregrado de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Posee conocimientos en programación con C++, desarrollo web, bases de datos y herramientas de diseño y documentación como Figma, GitHub y PlantUML. Cuenta con experiencia en atención al cliente y trabajo en equipos, además de manejo del idioma inglés. En el proyecto CompuCare, participa en el diseño UX/UI, elaboración de wireframes, mockups, diagramas de arquitectura y documentación técnica del producto.

<br>

<div align="left">
  <img src="./assets/profiles/FotoAntony.jpg" alt="Antony Yauri" width="200">
</div>

**Yauri Barrios, Antony David**

* **Código de estudiante:** U202214499
* **Carrera:** Ingeniería de Software

Estudiante de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC), Tiene 22 años y trabaja con
los stacks MERN y PERN. Le gusta trabajar en equipo, compartir conocimientos y seguir aprendiendo de sus compañeros para
mejorar constantemente.
<br>

<br>

<div align="left">
  <img src="./assets/profiles/FotoSergio.jpeg" alt="Sergio Luis Miranda Romero" width="200">
</div>

**Miranda Romero, Sergio Luis**

* **Código de estudiante:** U20231B331
* **Carrera:** Ingeniería de Software

Estudiante de pregrado de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC).
Posee conocimientos en desarrollo de software utilizando lenguajes de programación como C++, C# y JavaScript, así como
en la gestión de bases de datos relacionales y no relacionales mediante MySQL y MongoDB. Cuenta con la certificación
Scrum Fundamentals Certified, lo que le permite aplicar marcos de trabajo ágiles y gestionar el flujo de tareas del
equipo. Aporta en el desarrollo de la solución, la estructuración de la base de datos y la organización del trabajo bajo
metodologías ágiles.

<br>

<br>

<div align="left">
  <img src="./assets/profiles/FotoEdgar.jpeg" alt="Edgard Daniel Diaz Caruzo" width="200">
</div>

**Diaz Caruzo, Edgard Daniel**

* **Código de estudiante:** U202323911
* **Carrera:** Ingeniería de Software

Estudiante de quinto ciclo de la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Entre sus cualidades destacan la responsabilidad y la puntualidad. Su objetivo en el equipo es apoyar a sus compañeros en cualquier tarea que se requiera. En el proyecto, se incorporó en la Entrega 4 y aporta en la configuración y documentación de la pasarela de pagos Stripe en modo test y en la revisión final del informe.

<br>

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

#### Análisis 5W2H

* **Who? (¿Quién?):** Pequeñas y medianas empresas en sectores administrativos, contables y de servicios que cuentan con entre 5 y 50 estaciones de trabajo informáticas  y que carecen de un departamento o personal interno dedicado a la gestión de infraestructura TI.
* **What? (¿Qué?):** Interrupción prolongada de las operaciones empresariales derivada de fallas no planificadas de hardware y software, acompañada de una falta de trazabilidad sobre las intervenciones realizadas, opacidad en la facturación de servicios/repuestos e ineficiencia en el mantenimiento preventivo de los equipos.
* **Where? (¿Dónde?):** En las sedes u oficinas operativas de las PYMEs donde se ubican los equipos físicos, gestionando todo el flujo de interacción de manera centralizada mediante una plataforma web.
* **When? (¿Cuándo?):** Ocurre de forma reactiva ante incidencias críticas que paralizan las funciones de un empleado, y de forma programada al requerir mantenimientos preventivos periódicos para mitigar el deterioro del hardware.
* **Why? (¿Por qué?):** Por la alta dependencia de servicios técnicos informales o eventuales, los cuales operan sin Acuerdos de Nivel de Servicio definidos, carecen de un registro histórico unificado por equipo y aplican esquemas de cobro no estandarizados ni auditables.
* **How? (¿Cómo?):** La gestión actual se realiza mediante canales desestructurados hacia técnicos independientes, lo que imposibilita monitorear el estado de la atención, validar las horas de trabajo reales o fiscalizar la necesidad de reemplazo de componentes.
* **How much? (¿Cuánto?):** Incurrimiento en sobrecostos directos por reparaciones no estandarizadas, gastos imprevistos en repuestos sin cotización previa y pérdidas económicas indirectas asociadas a las horas de inactividad laboral del personal afectado.

<br>

**Enunciado del problema:**

Las pequeñas y medianas empresas (PYMEs) que dependen de infraestructura informática sufren pérdidas de productividad y sobrecostos debido a la ausencia de un sistema centralizado e integral para gestionar el soporte técnico y mantenimiento de sus computadoras. Actualmente, la falta de visibilidad sobre los estados de atención, la ausencia de un historial por equipo y la informalidad en la cotización de repuestos generan desconfianza e ineficiencia operativa.

**Objetivo general:**

Desarrollar e implementar una aplicación web multi-rol que permita a las PYMEs gestionar el mantenimiento preventivo y correctivo de sus computadoras bajo un modelo de suscripción mensual, garantizando el seguimiento en tiempo real de las solicitudes, la transparencia en el consumo de bolsa de horas y la validación de cotizaciones adicionales.

**Restricciones de alcance:**

* **Exclusividad del Canal Web:** La solución tecnológica del proyecto se limita de forma estricta al desarrollo de una aplicación web responsiva accesible desde navegadores modernos. Se excluye el desarrollo de aplicaciones móviles nativas (Android/iOS) o de escritorio.
* **Atención en Horario Operativo:** No se ofrecerá soporte técnico ininterrumpido 24/7 en la versión inicial.
* **Delimitación Geográfica:** El soporte presencial estará restringido a una zona urbana de cobertura predefinida por la startup.
* **Procesamiento de Planillas:** La automatización de pagos salariales internos a los técnicos queda fuera del alcance funcional del software web.


### 1.2.2. Lean UX Process
#### 1.2.2.1. Lean UX Problem Statements

* **Estado actual:** el soporte técnico informático de las pequeñas y medianas empresas (PYMEs) se ha centrado principalmente en técnicos independientes y atenciones de emergencia, coordinados por canales informales. Hemos observado que los administradores no tienen visibilidad sobre el estado de sus reparaciones ni sobre el consumo exacto del plan contratado, lo que genera baja productividad y costos imprevistos.
* **Cómo atenderá la brecha nuestro producto:** CompuCare centralizará en una plataforma web de suscripción las solicitudes de soporte, el saldo de horas y mantenimientos del plan, la aprobación de cotizaciones adicionales y el historial técnico de cada equipo.
* **Enfoque inicial:** los responsables de las empresas suscriptoras (dueños, administradores y gerentes) y sus empleados, que reportan las fallas de sus equipos.
* **Criterios de éxito:** sabremos que tenemos éxito cuando veamos un incremento del 25% en la tasa de renovación mensual de suscripciones y una reducción del 40% en el tiempo promedio entre la emisión de una cotización adicional y su aprobación o rechazo.

**¿Cómo podríamos** ofrecer a las PYMEs una plataforma web transparente que centralice las atenciones técnicas y el saldo de su plan, de modo que renueven su suscripción y aprueben las cotizaciones adicionales en menos tiempo?

#### 1.2.2.2. Lean UX Assumptions

##### Business Assumptions
* Las PYMEs prefieren pagar una tarifa fija mensual por soporte técnico en lugar de asumir costos variables e imprevistos por emergencias.
* El modelo de bolsa de horas y mantenimientos preventivos empaquetados operado mediante una aplicación web permite mantener la rentabilidad del negocio.
* Las empresas están dispuestas a aprobar cotizaciones adicionales a través de la web si se les detalla con transparencia el diagnóstico y costo de componentes.

##### Business Outcome Assumptions
* Incrementar en un 25% la tasa de renovación mensual de suscripciones.
* Reducir en un 40% el tiempo promedio entre la emisión de una cotización adicional y su aprobación o rechazo por parte del cliente a través del panel web.

##### User Assumptions
* Los administradores de las empresas necesitan conocer con exactitud desde un panel web cuántas horas de soporte e intervenciones preventivas les quedan en el mes.
* Los empleados necesitan un portal web accesible y simple para reportar fallas en sus equipos indicando su ubicación y el problema observado.
* Los técnicos de soporte requieren una interfaz web clara para revisar solicitudes asignadas, registrar tiempos de trabajo y emitir diagnósticos técnicos.

##### User Outcome and Benefit Assumptions
* Los administradores reducen el tiempo dedicado a coordinar reparaciones con técnicos independientes gracias al autocontrol que ofrece la plataforma web.
* Los empleados minimizan el tiempo de inactividad de sus estaciones de trabajo al agilizar los reportes desde su navegador web.

##### Feature Assumptions
* **Landing Page y Panel de presentación:** Informa sobre los planes y permite el registro e inicio de sesión de las empresas.
* **Panel de control de consumo (Web Dashboard):** Muestra dinámicamente en tiempo real las horas y mantenimientos disponibles del plan contratado.
* **Módulo web de cotizaciones adicionales:** Permite revisar, aprobar o rechazar gastos de repuestos antes de ejecutar el trabajo.
* **Historial por equipo en entorno web:** Permite consultar las intervenciones pasadas asociadas al código o serie de cada computadora.

#### 1.2.2.3. Lean UX Hypothesis Statements

* **Hipótesis 1:**
  * **Creemos que** lograremos un aumento del 25% en la tasa de renovación mensual de suscripciones
  * **si** los administradores de las empresas
  * **obtienen** la posibilidad de conocer los planes de soporte y completar su registro e inicio de sesión sin fricciones
  * **con** una Landing Page y un panel de presentación.
* **Hipótesis 2:**
  * **Creemos que** lograremos una mayor retención de clientes y mantendremos la rentabilidad del negocio gracias a la transparencia del servicio
  * **si** los administradores de las empresas
  * **obtienen** un conocimiento exacto y en tiempo real de cuántas horas de soporte y mantenimientos preventivos les quedan en el mes
  * **con** un panel web de control de consumo (Dashboard).
* **Hipótesis 3:**
  * **Creemos que** lograremos una reducción del 40% en el tiempo promedio entre la emisión de una cotización adicional y su aprobación o rechazo por parte del cliente
  * **si** los administradores de las empresas
  * **obtienen** la posibilidad de revisar, aprobar o rechazar de forma transparente los gastos en repuestos antes de que se ejecute el trabajo técnico
  * **con** un módulo web de cotizaciones adicionales.
* **Hipótesis 4:**
  * **Creemos que** lograremos una atención técnica más rápida y una mayor satisfacción que impulse las renovaciones mensuales
  * **si** los técnicos de soporte y los administradores de las empresas
  * **obtienen** la posibilidad de consultar las intervenciones pasadas asociadas al código o número de serie de cada computadora, sin tener que explicar las fallas desde cero
  * **con** un historial web por equipo.

**Tabla de hipótesis.** Cada fila combina los cuadros 2 (*Business outcomes*), 3 (*Users*), 4 (*User benefits*) y 5 (*Solution ideas*) del Lean UX Canvas, según la plantilla *"Creemos que [resultado de negocio] se logrará si [usuario] obtiene [beneficio] con [funcionalidad]"*.

| N.° | Creemos que lograremos (resultado de negocio) | si (usuario) | obtiene (beneficio) | con (funcionalidad) |
| :---: | :--- | :--- | :--- | :--- |
| H1 | Un aumento del 25% en la tasa de renovación mensual de suscripciones | Los administradores de las empresas | Conocer los planes de soporte y completar su registro e inicio de sesión sin fricciones | Landing Page y panel de presentación |
| H2 | Mayor retención de clientes y rentabilidad sostenida por la transparencia del servicio | Los administradores de las empresas | Saber con exactitud y en tiempo real cuántas horas de soporte y mantenimientos preventivos les quedan en el mes | Panel web de control de consumo (Dashboard) |
| H3 | Una reducción del 40% en el tiempo entre la emisión de una cotización adicional y su aprobación o rechazo | Los administradores de las empresas | Revisar, aprobar o rechazar con transparencia los gastos en repuestos antes del trabajo técnico | Módulo web de cotizaciones adicionales |
| H4 | Una atención técnica más rápida y mayor satisfacción que impulse las renovaciones mensuales | Los técnicos de soporte y los administradores de las empresas | Consultar las intervenciones pasadas de cada computadora sin explicar las fallas desde cero | Historial web por equipo |

#### 1.2.2.4. Lean UX Canvas

![Lean UX Canvas](./assets/leanux.jpeg)

## 1.3. Segmentos objetivo

1. **Empresas Suscriptoras (Clientes - Rol Responsable/Administrador):**
   * **Perfil:** Pequeñas y medianas empresas (estudios contables, agencias de marketing, consultoras, oficinas administrativas) que disponen de entre 5 y 50 computadoras o laptops y no poseen departamento de TI propio.
   * **Necesidad:** Garantizar la operatividad de sus equipos con un costo mensual predecible y soporte técnico confiable, gestionando todo desde el panel web de su empresa.

2. **Empleados de las Empresas (Usuarios Finales):**
   * **Perfil:** Personal operativo de las empresas suscritas que utiliza diariamente un equipo informático para cumplir con sus funciones.
   * **Necesidad:** Reportar fallas de hardware o software de manera rápida ingresando a la aplicación web de UniLink para retomar sus labores lo antes posible.

3. **Técnicos de soporte independientes:**
    * **Perfil:** Técnicos informáticos que ofrecen servicios de mantenimiento y reparación de computadoras por cuenta propia o que trabajan en pequeñas organizaciones que no cuentan con una empresa especializada ni con una aplicación para gestionar las solicitudes de soporte técnico.
    * **Necesidad:** Organizar y gestionar sus solicitudes de servicio, registrar las atenciones realizadas, hacer seguimiento al estado de cada soporte y mantener un historial de los equipos atendidos desde una plataforma web centralizada.


# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

Para validar nuestra propuesta de valor enfocada en la tercerización y gestión de soporte técnico B2B, hemos
identificado a tres competidores (directos e indirectos) que resuelven parcial o totalmente el problema del
mantenimiento informático para las empresas.

1. Zendesk / Plataformas SaaS de HelpDesk (Competidor Indirecto): Es un software de gestión de tickets a nivel mundial.
   Representa a los competidores puramente de software que ofrecen la plataforma tecnológica, pero no proveen el
   personal técnico físico para realizar las reparaciones.
2. Agencias Tradicionales de Outsourcing TI (Competidor Directo): Empresas locales consolidadas que proveen técnicos y
   contratos de soporte a otras empresas. Su principal debilidad es la carencia de un producto digital transparente
   (SaaS) para que el cliente final autogestione sus horas.
3. HelloTech / Plataformas On-Demand (Competidor Indirecto): Plataformas digitales tipo Uber para técnicos informáticos.
   Se enfocan principalmente en el consumidor final (B2C) o en reparaciones por evento único, careciendo de un modelo
   robusto de suscripciones mensuales y mantenimientos preventivos para empresas.

### 2.1.1. Análisis competitivo

A continuación, presentamos el Landscape Competitivo siguiendo la estructura exigida para analizar el posicionamiento de
nuestra startup UniLink (producto TechSustain) frente al mercado.
<table>
  <tr>
    <th colspan="6">Competitive Analysis Landscape</th>
  </tr>
  <tr>
    <th>¿Por qué llevar acabo este análisis?</th>
    <td colspan="5">Entender cómo las MYPES solucionan actualmente sus problemas informáticos, identificando brechas entre la oferta de software puro (SaaS) y el servicio técnico tradicional, para posicionar a TechSustain como la solución híbrida ideal.</td>
  </tr>
  <tr>
    <th colspan="2"></th>
    <td align="center"><img width="100" height="100" style="object-fit: cover" src="assets/Capitulo%20II/competitor%20logos/TechSustain.png" /></td>
    <td align="center"><img width="100" height="100" style="object-fit: cover" src="assets/Capitulo%20II/competitor%20logos/Zendesk.png" /></td>
    <td align="center"><img width="100" height="100" style="object-fit: cover" src="assets/Capitulo%20II/competitor%20logos/Agencias%20Tradicionales%20de%20Outsourcing%20TI.png" /></td>
    <td align="center"><img width="100" height="100" style="object-fit: cover" src="assets/Capitulo%20II/competitor%20logos/HelloTech.png" /></td>
  </tr>
 <tr>
    <th rowspan="2">Perfil</th>
    <th>Overview</th>
    <td align="center"><b>TechSustain (Nuestra Startup)</b><br>Es una startup académica orientada al desarrollo de soluciones digitales para facilitar la gestión de servicios empresariales, enfocándose actualmente en el mantenimiento y reparación de computadoras mediante una plataforma web y un modelo de suscripción mensual.</td>
    <td align="center"><b>Zendesk (HelpDesk SaaS)</b><br>Plataforma SaaS de atención al cliente que permite gestionar tickets, consultas, agentes y canales de soporte desde un solo lugar.</td>
    <td align="center"><b>Agencias Tradicionales de Outsourcing TI</b><br>Empresas que brindan servicios tecnológicos a otras organizaciones, como desarrollo de software, soporte técnico, infraestructura y mantenimiento, mediante equipos especializados externos.</td>
    <td align="center"><b>HelloTech / Apps On-Demand</b><br>Plataformas que conectan clientes con técnicos de TI disponibles bajo demanda para realizar servicios como soporte, reparación, instalación y mantenimiento tecnológico.</td>
</tr>
<tr>
    <th>Ventaja competitiva ¿Qué valor ofrece a los clientes?</th>
    <td align="center">Solución híbrida: Plataforma web transparente integrada con una red de técnicos calificados. Centralizar la solicitud de soporte, el control de horas consumidas y la aprobación de cotizaciones en un solo portal web.</td>
    <td align="center">Software de clase mundial, altamente personalizable e integrado con múltiples canales. Ordenar las solicitudes internas de soporte mediante la creación de tickets digitales.</td>
    <td align="center">Cuentan con personal técnico en planilla y atienden problemas físicos de hardware. Delegar completamente la responsabilidad del área de TI a una empresa externa.</td>
    <td align="center">Red amplia de técnicos independientes disponibles inmediatamente. Encontrar un técnico rápido para resolver una emergencia informática puntual.</td>
</tr>
<tr>
    <th rowspan="2">Perfil de Marketing</th>
    <th>Mercado objetivo</th>
    <td align="center">Oficinas, estudios y agencias (MYPES) que usan computadoras, pero no tienen área de TI.</td>
    <td align="center">Desde MYPES hasta corporaciones transnacionales con departamento de TI propio.</td>
    <td align="center">Medianas y grandes empresas con presupuesto para contratos corporativos anuales.</td>
    <td align="center">Consumidores domésticos (B2C) y microempresarios.</td>
</tr>
<tr>
    <th>Estrategias de marketing</th>
    <td align="center">Ventas B2B consultivas, demostrando el ahorro de costos al prevenir paralizaciones operativas.</td>
    <td align="center">Inbound marketing corporativo, webinars, y pruebas gratuitas del software.</td>
    <td align="center">Ventas relacionales B2B, recomendaciones de boca a boca y contratos a largo plazo.</td>
    <td align="center">Publicidad en redes sociales, cupones de descuento y marketing digital enfocado en emergencias.</td>

</tr>
<tr>
    <th rowspan="3">Perfil de Producto</th>
    <th>Productos & Servicios</th>
    <td align="center">Aplicación web B2B de suscripción mensual con bolsas de horas y mantenimientos preventivos.</td>
    <td align="center">Sistema SaaS de ticketing, base de conocimientos y atención omnicanal.</td>
    <td align="center">Contratos de pólizas de soporte, visitas presenciales y mesa de ayuda telefónica.</td>
    <td align="center">Aplicación móvil/web para agendar la visita de un técnico a domicilio.</td>
</tr>
<tr>
    <th>Precios & Costos</th>
    <td align="center">Suscripción mensual escalonada (Planes Básico, Empresarial, Integral) con costos claros.</td>
    <td align="center">Pago mensual o anual por "agente" (usuario que atiende tickets).</td>
    <td align="center">Contratos fijos mensuales muy elevados, generalmente opacos en el conteo de horas.</td>
    <td align="center">Pago único por intervención (Pay-as-you-go), tarifas variables.</td>
</tr>
<tr>
    <th>Canales de distribución(Web y/o Móvil)</th>
    <td align="center">Aplicación Web (Cloud) responsiva, accesible para administradores y empleados.</td>
    <td align="center">Plataforma Web (Cloud) y aplicaciones móviles para agentes.</td>
    <td align="center">Canal tradicional (teléfono, correo electrónico, visitas presenciales).</td>
    <td align="center">Aplicación web y app móvil nativa.</td>
</tr>
<tr>
    <th rowspan="4">Análisis SWOT</th>
    <th>Fortalezas</th>
    <td align="center">Modelo transparente: el cliente sabe exactamente qué consume y aprueba repuestos antes de pagar.</td>
    <td align="center">Ecosistema maduro, escalable y con una interfaz de usuario impecable.</td>
    <td align="center">Experiencia técnica comprobada y resolución física de problemas de hardware.</td>
    <td align="center">Rapidez de atención y cobertura geográfica amplia debido al modelo gig economy.</td>
</tr>
<tr>
    <th>Debilidades</th>
    <td align="center">Al ser una startup nueva, existe el reto de reclutar, capacitar y fidelizar a la flota de técnicos.</td>
    <td align="center">No proveen técnicos. La empresa cliente debe contratar a su propio personal para usar el software.</td>
    <td align="center">Procesos manuales. El cliente no tiene un portal para ver su saldo de horas en tiempo real.</td>
    <td align="center">Ausencia de un historial clínico a largo plazo del hardware. No ofrecen mantenimiento preventivo continuo.</td>
</tr>
<tr>
    <th>Oportunidades</th>
    <td align="center">La gran mayoría de MYPES terceriza el soporte de forma informal y busca formalizarlo a bajo costo.</td>
    <td align="center">Transformación digital corporativa que exige a las empresas formalizar su mesa de ayuda.</td>
    <td align="center">Demanda constante de soporte presencial ante fallas físicas que no se pueden resolver remoto.</td>
    <td align="center">El auge del teletrabajo incrementa la necesidad de soporte técnico descentralizado.</td>
</tr>
<tr>
    <th>Amenazas</th>
    <td align="center">Resistencia al cambio tecnológico por parte de dueños de empresas acostumbrados a llamar técnicos informales.</td>
    <td align="center">Surgimiento de software de tickets gratuito u open-source.</td>
    <td align="center">Pérdida de clientes frente a alternativas más económicas y tecnológicas.</td>
    <td align="center">Riesgo legal y de calidad al depender de técnicos independientes sin capacitación estandarizada.</td>
</tr>
</table>

### 2.1.2. Estrategias y tácticas frente a competidores

Frente a la competencia actual en el sector de soporte y mantenimiento informático, TechSustain implementará las siguientes estrategias para capitalizar las debilidades del mercado:
1. Frente al software puro (Zendesk) - Estrategia de Servicio Integral: Mientras que las plataformas SaaS tradicionales solo otorgan la herramienta digital, obligando a la MYPE a contratar a sus propios ingenieros, TechSustain ofrecerá la solución completa. Nuestra táctica será promocionarnos como un "Departamento de TI as a Service", donde la plataforma web ya viene integrada con nuestra red de técnicos listos para ser asignados, ahorrándole a la empresa el costo de planillas de personal tecnológico.


2. Frente a las Agencias Tradicionales - Estrategia de Transparencia Absoluta: El mayor dolor al contratar una agencia de outsourcing tradicional es la falta de visibilidad ("¿Cuántas horas de soporte me quedan?" o "¿Por qué me facturan este repuesto?"). Nuestra táctica será convertir esta debilidad en nuestra mayor fortaleza: el panel del administrador en nuestra aplicación web mostrará el consumo de la bolsa de horas en tiempo real y bloqueará cualquier reparación extra hasta que el cliente apruebe explícitamente la cotización del repuesto en la plataforma.


3. Frente al mercado on-demand e informal - Estrategia de Prevención e Historial: A diferencia de contratar a un técnico informal solo cuando la computadora "ya no prende", TechSustain fomenta una cultura preventiva. Nuestra táctica será ofrecer mantenimientos preventivos fijos mensuales incluidos en los planes de suscripción (ej. Plan Empresarial incluye 2 equipos al mes). Además, la plataforma registrará el historial de intervenciones de cada máquina, agregando un valor corporativo a largo plazo que las apps on-demand no ofrecen.


## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

Para asegurar la recolección de información cualitativa de alto valor que nos permita construir nuestros User Personas (perfiles, comportamientos, frustraciones, habilidades, marcas e influencias) y validar nuestras hipótesis de negocio, hemos diseñado una batería de preguntas. Estas se dividen en un bloque general y bloques específicos adaptados a la realidad de nuestros dos segmentos objetivo (Responsables de Empresa y Empleados de Oficina).

**Preguntas Generales (Demografía, Tecnología, Marcas y Contexto): Estas preguntas aplican a los dos segmentos para perfilar el arquetipo del usuario.**
1. Demografía y Familia: ¿Cuál es tu nombre, edad, distrito de residencia, y con quién vives actualmente?


2. Perfil y Ocupación: ¿Cuál es tu rol actual en la empresa, cuánto tiempo llevas en él y cuál es tu formación profesional?


3. Tecnología y Canales: ¿Qué dispositivos utilizas más en tu trabajo diario (laptop, desktop, smartphone), y cuáles son tus canales favoritos para comunicarte y buscar servicios?


4. Marcas e Influencias: En tu vida profesional o personal, ¿qué marcas de tecnología o servicios admiras por su eficiencia y por qué?


5. Contexto: Descríbeme brevemente cómo es un día normal de trabajo para ti y qué tan indispensable es tu computadora para lograr tus metas.

**Preguntas de Problema y Competencia (Core del Negocio): Estas preguntas buscan validar la necesidad de soporte técnico centralizado.**


6. Dolor: Actualmente, cuando una computadora o equipo falla en la oficina, ¿cuál es el proceso exacto que siguen para repararlo?


7. Dolor: ¿Cuál es el mayor dolor de cabeza o problema que enfrentan al tratar con técnicos informáticos independientes o al no tener un área de TI?


8. Competencia: ¿Alguna vez han contratado pólizas de soporte mensuales o plataformas de tickets? Si es así, ¿qué les funcionó y qué no?


9. Expectativa ("Varita Mágica"): Si pudieras tener una solución ideal para gestionar las fallas informáticas de la oficina, ¿cómo te gustaría que funcionara?


10. Validación: Si te presentamos una plataforma web donde pagas una suscripción mensual fija, ves tus horas de soporte disponibles en tiempo real y gestionas mantenimientos preventivos, ¿estarías dispuesto a probarla?

**Preguntas Específicas por Segmento (Enfoque en Roles):**

**Para el Segmento 1 (Responsables de la Empresa: Dueños, Administradores, Gerentes):**


11. (Finanzas y Control): ¿Te ha pasado que apruebas la reparación de un equipo y al final te cobran repuestos o sobrecostos que no esperabas?


12. (Trazabilidad): ¿Llevas algún registro o historial clínico de cuántas veces se ha malogrado una misma laptop en el año para decidir si es mejor comprar una nueva?


13. (Productividad): ¿Cuánto dinero o tiempo calculas que pierde tu empresa cuando un empleado se queda sin computadora por varios días?

**Para el Segmento 2 (Empleados / Usuarios Afectados):**

14. (Carga operativa): Cuando tu equipo falla, ¿te resulta frustrante o burocrático tener que avisarle a tu jefe y esperar a que él consiga un técnico?


15. (Trazabilidad): ¿Sientes que cuando el técnico finalmente llega, tienes que volver a explicarle todo el problema desde cero porque la información se perdió en el camino?

**Para el Segmento 3 (Técnicos de Soporte Independientes)**

16. (Experiencia y especialización): ¿Qué tipo de equipos informáticos sueles reparar y qué tipos de fallas atiendes con mayor frecuencia?

17. (Organización de atenciones): Cuando una empresa te contacta para reportar una falla en uno de sus equipos, ¿cómo organizas la atención y haces seguimiento hasta resolver el problema?

18. (Dificultades operativas): ¿Cuál es la principal dificultad que encuentras al atender solicitudes de soporte técnico de empresas?

19. (Repuestos y costos): Cuando una reparación requiere un repuesto o accesorio adicional, ¿cómo coordinas su aprobación con el cliente y registras el costo?

20. (Registro e historial): ¿Cómo registras actualmente las reparaciones que realizas y la información de los equipos atendidos? ¿Puedes consultar fácilmente el historial de reparaciones anteriores?

21. (Necesidades tecnológicas): Si tuvieras una plataforma web para gestionar tus servicios de soporte técnico, ¿qué funcionalidades necesitarías para organizar tus atenciones y facilitar tu trabajo?

#### 2.2.2. Registro de entrevistas

<table>
    <thead>
        <tr>
            <th colspan="2">URL global de las entrevistas</th>
        </tr>
        <tr>
            <td colspan="2">
                <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202214499_upc_edu_pe/IQB_PpBP_KTJT6zFJaaVAW6ZAXopCF5K6xOX1tb9g9idoN4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=3cxzUN" target="_blank">Link de entrevista</a>
            </td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th colspan="2">Entrevista N.° 1 - Segmento 3</th>
        </tr>
        <tr>
            <th>Nombre</th>
            <td>Hikari</td>
        </tr>
        <tr>
            <th>Apellido</th>
            <td>Yamaguchi</td>
        </tr>
        <tr>
            <th>Edad</th>
            <td>21 años</td>
        </tr>
        <tr>
            <th>Distrito</th>
            <td>La Molina</td>
        </tr>
        <tr>
            <th>Screenshot del cuadro de video</th>
            <td><img src="./assets/Capitulo%20II/entrevistas/entrevista1.png" alt="Screenshot de la entrevista 1" width="300"></td>
        </tr>
        <tr>
            <th>Inicio de la entrevista</th>
            <td>00:22</td>
        </tr>
        <tr>
            <th>Fin de la entrevista</th>
            <td>03:05</td>
        </tr>
        <tr>
            <th>Resumen de la entrevista</th>
            <td>Hikari, de 21 años, reside en el distrito de La Molina y se dedica al mantenimiento y reparación de laptops y computadoras de escritorio. Atiende problemas de lentitud, fallas del sistema y cambios de componentes. Generalmente, recibe solicitudes por WhatsApp, donde consulta sobre las fallas y realiza un diagnóstico. Sin embargo, algunos clientes describen los problemas de manera poco clara o se comunican mediante terceros, lo que dificulta la comprensión y coordinación del servicio. Después, explica el diagnóstico, envía una cotización y espera la aprobación del responsable, pero no cuenta con una herramienta para generar cotizaciones ni organizar sus servicios. Por ello, necesita una plataforma sencilla y accesible desde el celular que le permita registrar los problemas reportados, la ubicación del equipo, los datos de contacto, el diagnóstico, el tiempo trabajado y los repuestos necesarios, además de gestionar las cotizaciones y aprobaciones.</td>
        </tr>
        <tr>
            <th colspan="2">Entrevista N.° 2 - Segmento 2</th>
        </tr>
        <tr>
            <th>Nombre</th>
            <td>Camila</td>
        </tr>
        <tr>
            <th>Apellido</th>
            <td>Torres</td>
        </tr>
        <tr>
            <th>Edad</th>
            <td>28 años</td>
        </tr>
        <tr>
            <th>Distrito</th>
            <td>Surquillo</td>
        </tr>
        <tr>
            <th>Screenshot del cuadro de video</th>
            <td><img src="./assets/Capitulo%20II/entrevistas/entrevista2.png" alt="Screenshot de la entrevista 2" width="300"></td>
        </tr>
        <tr>
            <th>Inicio de la entrevista</th>
            <td>03:22</td>
        </tr>
        <tr>
            <th>Fin de la entrevista</th>
            <td>09:50</td>
        </tr>
        <tr>
            <th>Resumen de la entrevista</th>
            <td>Camila Torres, de 28 años, reside en Surquillo y trabaja como diseñadora gráfica en una agencia de publicidad desde hace dos años. Estudió Diseño con especialización en Artes Digitales y utiliza una computadora de escritorio Mac como herramienta principal, además de WhatsApp, Instagram y Google. Admira a Apple por su ecosistema y las herramientas que facilitan su productividad. Su trabajo consiste en diseñar piezas gráficas para clientes y participar en reuniones de seguimiento; por ello, depende completamente de su computadora para cumplir con sus entregas. Cuando presenta fallas, intenta solucionarlas por su cuenta y, si no puede, informa al administrador para que contacte al área de soporte o a un técnico freelance. El principal problema es la lentitud del proceso, la pérdida de información durante la comunicación y la falta de seguimiento, llegando a pasar hasta tres días sin respuesta y recibiendo técnicos que desconocen el historial de la falla. Actualmente, su empresa no cuenta con una suscripción mensual de soporte ni un sistema formal para gestionar solicitudes. Por ello, considera ideal una plataforma web intuitiva y rápida que permita reportar fallas fácilmente, consultar el estado de las solicitudes y mantener organizada la información del soporte técnico. Además, está dispuesta a probar una suscripción si ofrece las funcionalidades que necesita.</td>
        </tr>
        <tr>
            <th colspan="2">Entrevista N.° 3 - Segmento 2</th>
        </tr>
        <tr>
            <th>Nombre</th>
            <td>Erick</td>
        </tr>
        <tr>
            <th>Apellido</th>
            <td>Huallullo</td>
        </tr>
        <tr>
            <th>Edad</th>
            <td>24 años</td>
        </tr>
        <tr>
            <th>Distrito</th>
            <td>San Isidro</td>
        </tr>
        <tr>
            <th>Screenshot del cuadro de video</th>
            <td><img src="./assets/Capitulo%20II/entrevistas/entrevista3.png" alt="Screenshot de la entrevista 3" width="300"></td>
        </tr>
        <tr>
            <th>Inicio de la entrevista</th>
            <td>10:07</td>
        </tr>
        <tr>
            <th>Fin de la entrevista</th>
            <td>13:15</td>
        </tr>
        <tr>
            <th>Resumen de la entrevista</th>
            <td>Erick Huallulo, de 24 años, reside en San Isidro y trabaja como QA en una empresa de software desde hace poco más de dos años. Es bachiller en Ingeniería de Software y utiliza principalmente su laptop y celular para trabajar, comunicándose mediante Teams, WhatsApp y correo electrónico. Valora marcas como Apple, Microsoft y Lenovo por su confiabilidad y calidad de soporte técnico. En su día a día, revisa tareas, realiza pruebas de software e identifica errores para reportarlos al equipo de desarrollo, por lo que su laptop es indispensable para cumplir sus funciones. Cuando presenta fallas que no puede resolver por su cuenta, debe comunicar el problema y esperar a que alguien gestione la asistencia técnica, lo que retrasa sus actividades. Además, en ocasiones debe explicar nuevamente la falla al técnico, aunque ya la haya reportado por otros canales. Por ello, considera importante contar con una plataforma que centralice los reportes y registre el historial de cada incidencia, permitiendo al técnico revisar la información previamente y agilizar la atención.</td>
        </tr>
    </tbody>
</table>

#### 2.2.3. Análisis de entrevistas

A partir de las entrevistas realizadas a técnicos de soporte y usuarios que dependen de sus equipos informáticos para desarrollar sus actividades laborales, se identificaron dificultades recurrentes en la gestión de incidencias, la comunicación entre las partes involucradas y el seguimiento de las solicitudes de soporte. Los testimonios evidencian que los procesos actuales, basados principalmente en herramientas de comunicación informales y coordinaciones manuales, pueden ocasionar pérdida de información, demoras en la atención y dificultades para organizar los servicios técnicos.

**Hallazgos principales:**

1. **Centralización de las solicitudes de soporte:** Los entrevistados señalaron que las incidencias suelen reportarse mediante WhatsApp, correo electrónico o a través de intermediarios, lo que dificulta la comunicación y puede ocasionar que la información se pierda o deba explicarse nuevamente. Frente a esta problemática, CompuCare propone un sistema de gestión de tickets que permita registrar cada incidencia con su descripción, datos de contacto y demás información relevante, facilitando la comunicación directa y organizada entre los usuarios y el personal de soporte.

2. **Gestión y aprobación de cotizaciones:** Desde la perspectiva del técnico de soporte, la elaboración y comunicación de cotizaciones, así como la espera de aprobación para realizar reparaciones o adquirir repuestos, representan dificultades para organizar y completar los servicios. Por ello, CompuCare busca incorporar funcionalidades para generar cotizaciones adicionales y gestionar su aprobación, permitiendo mantener un registro de los costos propuestos y de las decisiones tomadas por los responsables.

3. **Registro del historial de equipos e incidencias:** La ausencia de un registro centralizado dificulta consultar los problemas anteriores, los diagnósticos realizados y las acciones ejecutadas en cada equipo. Esta situación puede obligar a los técnicos a solicitar nuevamente información que ya había sido comunicada. Como respuesta, CompuCare permitirá mantener un historial de incidencias y servicios por equipo, facilitando el acceso a los antecedentes técnicos y contribuyendo a una atención más informada.

4. **Seguimiento y trazabilidad de las solicitudes:** Los usuarios entrevistados manifestaron dificultades para conocer el estado de sus solicitudes y los avances de la atención técnica. La dependencia de coordinaciones manuales con administradores o responsables retrasa la comunicación y genera incertidumbre durante la resolución de las incidencias. En consecuencia, CompuCare contempla el seguimiento del estado de los tickets para que los usuarios puedan consultar el progreso de sus solicitudes y los responsables tengan mayor visibilidad de los servicios pendientes.

5. **Reducción del tiempo improductivo:** Las fallas informáticas afectan directamente las actividades laborales de los usuarios, especialmente cuando dependen de sus computadoras para cumplir tareas y entregas. Las demoras en la coordinación y atención técnica pueden interrumpir su productividad durante periodos prolongados. Por ello, CompuCare busca organizar el flujo de atención desde el registro de la incidencia hasta su resolución, facilitando la coordinación entre usuarios, responsables y técnicos.

6. **Usabilidad y accesibilidad de la plataforma:** Los entrevistados destacaron la importancia de contar con herramientas fáciles de utilizar y accesibles desde sus dispositivos habituales. En particular, el técnico entrevistado manifestó la necesidad de una solución sencilla desde el celular, mientras que los usuarios valoraron la posibilidad de reportar problemas y consultar su estado sin depender de comunicaciones constantes con terceros. Esto respalda la necesidad de diseñar una plataforma web intuitiva, que simplifique el registro de incidencias y el acceso a la información.

En conclusión, las entrevistas permitieron identificar oportunidades de mejora en la gestión del soporte técnico, tanto desde la perspectiva de quienes brindan el servicio como de quienes dependen de los equipos informáticos para trabajar. Los principales problemas identificados se relacionan con la dispersión de la información, la falta de trazabilidad, las demoras en las aprobaciones y la dificultad para conocer el estado de las solicitudes. En respuesta, CompuCare propone centralizar la gestión de incidencias, facilitar el seguimiento de los servicios, registrar el historial de los equipos y organizar las cotizaciones y sus aprobaciones. Estas funcionalidades buscan mejorar la coordinación entre los involucrados y proporcionar una gestión del soporte técnico más ordenada y transparente.


## 2.3. Needfinding

En esta fase de Needfinding, hemos traducido los datos crudos y estadísticos obtenidos en nuestras entrevistas en artefactos de empatía y mapeo. Esto nos permite visualizar a nuestros usuarios objetivo, entender su día a día y alinear las funcionalidades de TechSustain con sus necesidades reales antes de iniciar el diseño de interfaces o la programación de la plataforma.

A continuación, presentamos nuestros User Personas, el User Task Matrix, los User Journey Maps y los Empathy Maps.


### 2.3.1. User Personas

Con base en el análisis de las 6 entrevistas, hemos construido dos arquetipos (User Personas) que representan fielmente a nuestros dos segmentos objetivo. Hemos considerado características demográficas, personalidad, canales digitales, frustraciones y metas. Estos perfiles serán el centro de todas las decisiones de diseño y arquitectura de información de CompuCare.

**User Persona 1: Martín Cárdenas - El "Administrador Sin Control" (Segmento 1: Responsables de Empresa)**
* UXPressia:

<img src="assets/Capitulo II/user-person/UXPressia-1.png" />

* **Quote (Frase):** "Pagaría lo que sea por un servicio que me diga exactamente en qué se gastan las horas de soporte técnico de mi oficina."


* **Demografía:** 45 años, casado, 2 hijos. Reside en San Isidro, Lima.


* **Ocupación:** Administrador de un estudio contable (MYPE).


* **Personalidad y Habilidades:** Pragmático, orientado a los números y al control de presupuestos. Nivel tecnológico medio-alto (gestiona software contable y plataformas bancarias).


* **Tecnología y Dispositivos:** Laptop Lenovo con Windows (trabajo pesado) y Smartphone Android (comunicación ágil).


* **Canales y Marcas:** Se informa por LinkedIn y diarios financieros (Gestión). Admira marcas de software corporativo seguro como Microsoft y SAP.


* **Gains (Metas/Objetivos):** Quiere tener visibilidad de su bolsa de horas de soporte, asegurar que todos los equipos reciban mantenimiento preventivo y aprobar digitalmente la compra de cualquier repuesto extra.


* **Pains (Frustraciones):** Sufre cuando llegan facturas sorpresa de técnicos informales. Le frustra perder tiempo buscando un técnico de confianza cada vez que falla una computadora.

**User Persona 2: Camila Torres - La "Empleada Paralizada" (Segmento 2: Empleados / Usuarios Afectados)**
* UXPressia:

<img src="assets/Capitulo II/user-person/UXPressia-2.png" />

* **Quote (Frase):** "Mi computadora es mi única herramienta de trabajo. Si se malogra y el técnico tarda tres días, mi semana se arruina."


* **Demografía:** 28 años, convive con su pareja, sin hijos. Reside en Surquillo, Lima.


* **Ocupación:** Diseñadora Gráfica / Empleada de agencia.


* **Personalidad y Habilidades:** Creativa, visual e impaciente ante la burocracia. Nivel tecnológico alto (nativa digital).


* **Tecnología y Dispositivos:** Utiliza una iMac en la oficina y un iPhone personal.


* **Canales y Marcas:** Consume contenido en Instagram y Behance. Confía en el ecosistema Apple y Adobe.


* **Gains (Metas/Objetivos):** Desea un sistema simple donde pueda reportar el problema de su computadora, indicar su ubicación en la oficina y ver en qué estado está su solicitud sin tener que preguntarle a su jefe.


* **Pains (Frustraciones):** La burocracia de la empresa para llamar a un técnico. Tener que volver a explicar el problema técnico desde cero cuando el reparador llega a su escritorio.


### 2.3.2. User Task Matrix

A continuación, presentamos la matriz de tareas de los usuarios. Aquí evaluamos las tareas clave que nuestros User Personas (Martín y Camila) realizan actualmente cuando enfrentan problemas informáticos en su empresa, independientemente de la existencia de CompuCare.

<table>
  <tr>
    <th colspan="1" rowspan="2">Tareas(User Tasks)</th>
    <th colspan="2">User Persona 1: Martín (Administrador)</th>
    <th colspan="2">User Persona 2: Camila (Empleada)</th>
  </tr>
  <tr>
    <th>Frecuencia</th>
    <th>Importancia</th>
    <th>Frecuencia</th>
    <th>Importancia</th>
  </tr>
  <tr>
    <th>1. Reportar falla de un equipo informático</th>
    <td align="center">Baja (Solo de su equipo)</td>
    <td align="center">Alta</td>
    <td align="center">Alta</td>
    <td align="center">Alta</td>
  </tr>
  <tr>
    <th>2. Buscar un técnico de confianza disponible</th>
    <td align="center">Media (Ante emergencias)</td>
    <td align="center">Alta</td>
    <td align="center">Rara vez (Depende de su jefe)</td>
    <td align="center">Baja</td>
  </tr>
  <tr>
    <th>3. Autorizar/Aprobar gastos de repuestos</th>
    <td align="center">Alta</td>
    <td align="center">Alta</td>
    <td align="center">Nula</td>
    <td align="center">Nula</td>
  </tr>
  <tr>
    <th>4. Preguntar por el estado de una reparación</th>
    <td align="center">Media</td>
    <td align="center">Media</td>
    <td align="center">Alta</td>
    <td align="center">Alta</td>
  </tr>
  <tr>
    <th>5. Programar mantenimientos preventivos</th>
    <td align="center">Baja (Suele olvidarlo)</td>
    <td align="center">Alta</td>
    <td align="center">Nula</td>
    <td align="center">Baja</td>
  </tr>
  <tr>
    <th>6. Revisar el presupuesto de gastos TI</th>
    <td align="center">Alta (Mensual)</td>
    <td align="center">Alta</td>
    <td align="center">Nula</td>
    <td align="center">Nula</td>
  </tr>
</table>

**Análisis del User Task Matrix:**

Al analizar la matriz, resaltan diferencias marcadas que guiarán la arquitectura de CompuCare:
* **Diferencias operativas:** La tarea más crítica y frecuente para Camila es "Reportar la falla" y "Preguntar por el estado de la reparación". Para Martín, estas tareas son de baja frecuencia; sin embargo, las tareas de "Buscar técnico", "Autorizar gastos" y "Revisar presupuestos" son de altísima importancia para él. Esto justifica interfaces radicalmente distintas: Camila necesita un formulario de tickets rápido e intuitivo, mientras que Martín requiere un Dashboard financiero donde vea su suscripción, sus horas y un panel de aprobación de cotizaciones.


* **Oportunidad de Mantenimiento Preventivo:** Ambos coinciden en que programar mantenimientos preventivos es importante, pero actualmente la frecuencia de esta tarea es bajísima (se olvida). Nuestra plataforma automatizará esta tarea consumiendo los cupos del plan mensual contratado.


### 2.3.3. User Journey Mapping

En esta sección presentamos los User Journey Maps en su versión "As-Is" (situación actual) para nuestros dos User Personas. El objetivo de estos diagramas es ilustrar el viaje de extremo a extremo que experimentan actualmente al enfrentar un problema informático sin CompuCare.

**User Journey Map 1: Martín Cárdenas (El "Administrador Sin Control")**
* **Escenario:** Una laptop importante de su equipo de contabilidad falla en pleno cierre de fin de mes.


* **Captura EXPressia:**

<img src="assets/Capitulo II/User%20Journey%20Map%201.png" />


* **Fases del Journey (Para UXPressia):**
> 1. **Reporte del problema (Ansiedad):** Su empleada le avisa que la laptop no enciende. Martín se estresa porque tiene que detener su propio trabajo administrativo.

> 2. **Búsqueda (Frustración):** Revisa sus contactos de WhatsApp buscando a un técnico informal. El técnico demora en contestar y dice que recién puede ir mañana.

> 3. **Reparación y Cotización (Desconfianza):** El técnico llega, revisa y le dice verbalmente que tiene que comprar un disco duro nuevo. Martín no sabe si el precio es justo y no tiene cómo llevar un registro.

> 4. **Pago (Enojo):** Paga la mano de obra y el repuesto sin recibir una factura detallada. Siente que perdió dinero y tiempo valioso.


* **Oportunidad para TechSustain:** Un plan mensual fijo. Si una laptop falla, el técnico ya está asignado. Si necesita un disco duro, la plataforma genera una cotización digital clara que Martín aprueba con un clic.


**User Journey Map 2: Camila Torres (La "Empleada Paralizada")**
* **Escenario:** Su programa de diseño se cierra inesperadamente repetidas veces por falta de mantenimiento en su computadora.


* **Captura EXPressia:**

<img src="assets/Capitulo II/User%20Journey%20Map%202.png" />


* **Fases del Journey (Para UXPressia):**
> 1. **La Falla (Bloqueo):** La computadora se congela. Camila se siente impotente porque tiene entregas urgentes para clientes.

> 2. **El Reporte (Burocracia):** Tiene que ir físicamente a la oficina del administrador para avisarle del problema.

> 3. **La Espera (Improductividad):** Pasan dos días hasta que llega un técnico. Durante ese tiempo, Camila no puede trabajar y se atrasa.

> 4. **La Explicación (Agotamiento):** Llega el técnico y Camila tiene que explicarle desde cero todo lo que pasó, repitiendo información.


* **Oportunidad para TechSustain:** Un panel donde Camila crea un ticket indicando su ubicación (ej. Escritorio 4) y el software que falla. El técnico llega con el contexto claro y ella puede ver el estado de su solicitud en tiempo real.


### 2.3.4. Empathy Mapping

Para profundizar en la psique de nuestros usuarios, realizamos una sesión de análisis basada en las entrevistas. Colocamos a cada User Persona al centro y respondimos preguntas clave sobre su entorno. A continuación, presentamos los Mapas de Empatía "As-Is".

**Empathy Map 1: Martín Cárdenas (Responsable de la Empresa)**
* **UXPressia:**

<img src="assets/Capitulo II/Empathy%20Map%201.png" />

* **¿Con quién empatizamos y qué necesita hacer?:** Martín, 45 años. Necesita que los equipos de su empresa funcionen sin que esto se vuelva un hoyo negro financiero.


* **¿Qué ve?:** Ve facturas de técnicos informales, computadoras viejas que fallan constantemente y empleados inactivos.


* **¿Qué escucha?:** "Jefe, mi compu está lenta", "El técnico dice que va a costar el doble", "Se borró el archivo del cliente".


* **¿Qué dice y hace?:** "Busca en Google algún técnico que venga hoy mismo". Delega la reparación de forma informal porque no tiene área de TI.


* **¿Qué piensa y siente?:** "Siento que me estafan cuando compran repuestos". Siente desconfianza y estrés por la falta de un soporte formal.


* **Pains (Dolores):** Sobrecostos imprevistos, falta de facturación clara, interrupción de la productividad de su oficina.


* **Gains (Beneficios esperados):** Un presupuesto fijo mensual para TI, control total sobre las cotizaciones adicionales y técnicos pre-filtrados y confiables.


**Empathy Map 2: Camila Torres (Empleada de la Empresa)**
* **UXPressia:**

<img src="assets/Capitulo II/Empathy%20Map%202.png" />

* **¿Con quién empatizamos y qué necesita hacer?:** Camila, 28 años. Necesita una computadora rápida para terminar su trabajo a tiempo.


* **¿Qué ve?:** Ve herramientas de diseño modernas, pero un hardware en su oficina que no recibe mantenimiento y se llena de polvo.


* **¿Qué escucha?:** "El técnico viene mañana, ten paciencia", "Trata de no abrir muchos programas a la vez".


* **¿Qué dice y hace?:** "Reiniciaré la máquina otra vez a ver si funciona". Se queja con sus compañeros por la lentitud tecnológica de su empresa.


* **¿Qué piensa y siente?:** "La empresa no valora mi tiempo si no me dan herramientas que sirvan". Siente frustración y atraso profesional.


* **Pains (Dolores):** Estar inactiva por fallas técnicas, la burocracia de tener que rogar por soporte, explicar la misma falla varias veces.


* **Gains (Beneficios esperados):** Poder reportar incidentes directamente desde un portal intuitivo y recibir mantenimientos preventivos constantes para no llegar al punto de quiebre.



## 2.4. Big Picture Event Storming

El *Big Picture EventStorming* permite identificar los eventos del negocio de CompuCare, su secuencia y los puntos de coordinación entre los participantes. El siguiente modelo de análisis se reconstruye a partir de las historias de usuario y los flujos de soporte documentados en este informe. **Queda pendiente adjuntar la evidencia del taller colaborativo (capturas, participantes y enlace al tablero), cuando el equipo la proporcione.** No debe confundirse este análisis con una sesión grupal ya acreditada.

### 2.4.1. Fase 1: Generación Abierta de Eventos (Open Space)

Los eventos se expresan en pasado para describir hechos del dominio. La identificación preliminar se agrupó por proceso:

| Flujo de negocio | Eventos del dominio identificados |
| :--- | :--- |
| Alta empresarial | Empresa registrada; responsable registrado; suscripción activada |
| Inventario | Equipo registrado; equipo asignado a empleado; ubicación actualizada |
| Mesa de ayuda | Solicitud de soporte registrada; técnico asignado; diagnóstico registrado; atención finalizada |
| Cobertura | Horas de soporte consumidas; umbral de cobertura alcanzado; mantenimiento preventivo agendado |
| Cotizaciones | Cotización generada; cotización aprobada o rechazada; pago de prueba registrado |

<img src="assets/Capitulo II/big-picture-assets/big-picture-event-storming-OPEN.PNG" />

### 2.4.2. Fase 2: Exploración y Línea de Tiempo (Explore)

Se ordenaron los eventos siguiendo tres escenarios representativos. En el **flujo principal**, un empleado registra una incidencia de un equipo asignado; el administrador de UniLink asigna un técnico; el técnico inicia el diagnóstico y documenta la atención. Si se requieren repuestos, se genera una cotización que el responsable de la empresa debe evaluar antes de continuar con el trabajo adicional.

| Escenario | Secuencia de referencia |
| :--- | :--- |
| Atención correctiva | Falla reportada → Ticket registrado → Técnico asignado → Diagnóstico iniciado → Atención registrada |
| Suscripción | Empresa registrada → Plan seleccionado → Suscripción activada → Cobertura consultada → Horas consumidas |
| Servicio adicional | Diagnóstico realizado → Cotización generada → Aprobación o rechazo → Pago con Stripe en modo test cuando corresponda |

La espera de aprobación de cotizaciones y los límites de cobertura son puntos de decisión del proceso, no simples elementos de interfaz.

<img src="assets/Capitulo II/big-picture-assets/big-picture-event-storming-EXPLORE.PNG" />

### 2.4.3. Fase 3: Consolidación y Definición de Triggers (Close Space)

En esta fase se distinguen actores, comandos y reglas que desencadenan los eventos:

| Actor o iniciador | Comando | Regla o condición relevante | Evento esperado |
| :--- | :--- | :--- | :--- |
| Empleado | Registrar incidencia | El equipo debe estar asignado al usuario | Solicitud registrada |
| Administrador UniLink | Asignar técnico | El ticket debe estar pendiente y el usuario seleccionado debe ser técnico | Técnico asignado |
| Técnico | Iniciar diagnóstico | La solicitud debe estar asignada al técnico | Diagnóstico iniciado |
| Técnico | Registrar intervención | Requiere diagnóstico, trabajo realizado y horas positivas | Atención registrada |
| Técnico | Generar cotización | Debe estar asignado al ticket | Cotización generada |
| Administrador empresarial | Aprobar/rechazar cotización | Debe pertenecer a su empresa y estar pendiente | Cotización resuelta |

**Regla de negocio identificada:** una solicitud no puede cerrarse mientras su cotización esté pendiente o rechazada. El servidor de demostración del Sprint 2 no la aplicaba; la RESTful API la aplica desde el Sprint 3 y responde `409 Conflict` (ver 5.2.3.5).

<img src="assets/Capitulo II/big-picture-assets/big-picture-event-storming-CLOSE.PNG" />

### 2.4.4. Fase 4: Modelo Final del Dominio (Final Landscape)

El resultado conceptual se organiza de acuerdo con los *Bounded Contexts* y sus dependencias. Primero se presentan los **Core Domains**, luego los **Supporting Domains** y finalmente el **Generic Domain**.

| Clasificación DDD | Bounded Context | Responsabilidad |
| :--- | :--- | :--- |
| **Core** | **BC04 — Service Requests** | Gestión de incidencias, asignación, diagnóstico e intervención |
| **Core** | **BC03 — Subscriptions and Coverage** | Planes, bolsa mensual de horas y consumo de cobertura |
| **Supporting** | **BC02 — Companies and Equipment** | Empresas, empleados vinculados, equipos y ubicaciones |
| **Supporting** | **BC05 — Quotations and Payments** | Cotizaciones de servicios adicionales y pagos con la pasarela Stripe en modo test |
| **Generic** | **BC01 — Identity and Access** | Identidad, autenticación, autorización y recuperación de acceso |
| **Generic** | **Notifications** | Avisos internos que BC04 y BC05 generan para los usuarios |

Esta clasificación expresa la diferenciación de negocio: la atención técnica y su cobertura por suscripción constituyen el núcleo del servicio. No modifica los códigos BC ni los identificadores de historias.

<img src="assets/Capitulo II/big-picture-assets/big-picture-event-storming-FINAL-LANDSCAPE.png" />

### 2.5. Ubiquitous Language

El *Ubiquitous Language* reúne los términos que el equipo debe utilizar consistentemente en los modelos, conversaciones, historias de usuario y código.

| Term | Significado dentro de CompuCare | Bounded Context |
| :--- | :--- | :--- |
| **User** | Cuenta de acceso a la plataforma, identificada por su correo y con un único rol. | BC01 Identity and Access |
| **Administrator** | Cuenta principal de la empresa, creada al registrarla en CompuCare. Gestiona equipos, ubicaciones y empleados, y aprueba o rechaza cotizaciones. | BC01 Identity and Access |
| **Company Manager** | Responsable de la empresa con los mismos permisos de gestión que el *Administrator*. | BC01 Identity and Access |
| **Employee** | Persona de la empresa que usa un equipo y registra *Service Requests* cuando falla. | BC01 Identity and Access |
| **Technician** | Técnico de UniLink que atiende solo los *Service Requests* que tiene asignados. | BC01 Identity and Access |
| **System Administrator** | Administrador de UniLink que gestiona a los técnicos y asigna los *Service Requests*. | BC01 Identity and Access |
| **Password Reset Token** | Código temporal enviado por correo para recuperar la contraseña. | BC01 Identity and Access |
| **Company** | Organización que contrata un plan de soporte y registra sus equipos. | BC02 Companies and Equipment |
| **Location** | Sede u oficina de la *Company* donde están instalados sus equipos. | BC02 Companies and Equipment |
| **Equipment** | Computadora registrada por la *Company*; su estado es *Operational* o *InRepair*. | BC02 Companies and Equipment |
| **Equipment Assignment** | Registro histórico de cada cambio de *Employee* responsable de un *Equipment*. | BC02 Companies and Equipment |
| **Plan** | Oferta de soporte con precio mensual, horas de soporte y visitas preventivas incluidas. | BC03 Subscriptions and Coverage |
| **Subscription** | Contratación de un *Plan* por una *Company*, con sus *Monthly Hours*, horas usadas y fecha de renovación. | BC03 Subscriptions and Coverage |
| **Monthly Hours** | Horas de soporte que incluye la *Subscription* en cada periodo mensual. | BC03 Subscriptions and Coverage |
| **Coverage Consumption** | Descuento de horas de la *Subscription* por un *Service Request* atendido. | BC03 Subscriptions and Coverage |
| **Maintenance Visit** | Visita de mantenimiento preventivo programada sobre uno o más equipos de la *Company*. | BC03 Subscriptions and Coverage |
| **Service Request** | Ticket que registra un *Employee* sobre un *Equipment*. Pasa por los estados *PendingAssignment*, *Assigned*, *InDiagnosis*, *Resolved* o *Cancelled*. | BC04 Service Requests |
| **Diagnosis** | Resultado de la evaluación técnica de la falla, registrado por el *Technician*. | BC04 Service Requests |
| **Work Hours** | Horas de trabajo que el *Technician* registra al atender un *Service Request*. | BC04 Service Requests |
| **Timeline Entry** | Paso del historial de un *Service Request*, con su estado y fecha. | BC04 Service Requests |
| **Quotation** | Propuesta de cobro por repuestos o servicios adicionales, formada por *Quotation Lines*. Sus estados son *Pending*, *Approved*, *Rejected* o *Paid*. | BC05 Quotations and Payments |
| **Approval** | Decisión del *Administrator* o del *Company Manager* de aprobar o rechazar una *Quotation*. | BC05 Quotations and Payments |
| **Test-mode Payment** | Pago de una *Quotation* con una tarjeta de prueba en la pasarela Stripe en modo test (llaves `pk_test_` / `sk_test_`), sin transacción bancaria real. | BC05 Quotations and Payments |
| **Notification** | Mensaje interno que recibe un *User* cuando cambia algo que le concierne. | Notifications |

# Capítulo III: Requirements Specification

## 3.1. User Stories

### Epics del Proyecto (9 Epics)

| Epic ID | Título del Epic | Descripción (Business Value) | Bounded Context Relacionado |
| :---: | :--- | :--- | :--- |
| **EP-01** | **Gestión de Identidad y Accesos** | Autenticación, autorización y seguridad para Administradores, Empleados y Técnicos. | Identity and Access |
| **EP-02** | **Gestión de Suscripciones y Planes** | Selección de planes, pago de la suscripción en la pasarela Stripe (modo test), control de periodos de facturación y límites mensuales. | Subscriptions and Coverage |
| **EP-03** | **Gestión de Empresas y Empleados** | Registro de clientes (PYMEs) y configuración de las cuentas de su personal. | Companies and Equipment |
| **EP-04** | **Inventario y Mapeo de Equipos** | Registro del hardware de la empresa, ubicaciones y trazabilidad de los dispositivos. | Companies and Equipment |
| **EP-05** | **Mesa de Ayuda y Tickets de Soporte** | Flujo completo de reporte de fallas por parte de los empleados y seguimiento. | Service Requests |
| **EP-06** | **Operaciones de Técnicos y Diagnósticos** | Recepción de tickets, registro de horas trabajadas y emisión de diagnósticos. | Service Requests |
| **EP-07** | **Mantenimiento Preventivo** | Agendamiento y consumo de visitas preventivas de la suscripción. | Subscriptions and Coverage |
| **EP-08** | **Cotizaciones y Pagos Adicionales** | Flujo de aprobación de repuestos no cubiertos y pago de cotizaciones aprobadas en la pasarela Stripe (modo test). | Quotations and Payments |
| **EP-09** | **Dashboards y Analíticas** | Visualización de consumo de horas, historial y métricas clave para el cliente. | Transversal |

### User Stories - Product Backlog (35 US)

| Epic / Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con |
| :--- | :--- | :--- | :--- | :--- |
| **US-01** | Registro de Admin MYPE | **Como** Admin MYPE,<br>**quiero** registrarme con mi correo corporativo,<br>**para** crear la cuenta de mi empresa. | **Escenario 1 (Registro de la empresa):**<br>- **Dado** un formulario válido,<br>- **Cuando** el usuario envía los datos,<br>- **Entonces** se crea la cuenta y recibe un correo de confirmación.<br><br>**Escenario 2 (Correo ya registrado):**<br>- **Dado** un correo ya registrado,<br>- **Cuando** intenta registrarse,<br>- **Entonces** el sistema muestra el error "El correo ya está en uso".<br><br>**Escenario 3 (RUC ya registrado):**<br>- **Dado** el RUC de una empresa que ya tiene cuenta en CompuCare,<br>- **Cuando** envía el formulario de registro,<br>- **Entonces** el sistema indica que el RUC ya está registrado y no crea la empresa.<br><br>**Escenario 4 (Contraseña muy corta):**<br>- **Dado** una contraseña de menos de seis caracteres,<br>- **Cuando** intenta registrarse,<br>- **Entonces** el sistema pide una contraseña de al menos seis caracteres. | EP-01 |
| **US-02** | Inicio de Sesión | **Como** Usuario,<br>**quiero** iniciar sesión con credenciales,<br>**para** acceder a mi panel según mi rol. | **Escenario 1 (Acceso según el rol):**<br>- **Dado** credenciales correctas,<br>- **Cuando** presiona "Ingresar",<br>- **Entonces** es redirigido al dashboard correspondiente a su rol.<br><br>**Escenario 2 (Credenciales inválidas):**<br>- **Dado** una contraseña incorrecta,<br>- **Cuando** intenta ingresar,<br>- **Entonces** ve el mensaje "Credenciales inválidas". | EP-01 |
| **US-03** | Recuperación de Password | **Como** Usuario,<br>**quiero** restablecer mi contraseña con un token al correo,<br>**para** recuperar mi acceso. | **Escenario 1 (Envío de enlace):**<br>- **Dado** un correo válido en el sistema,<br>- **Cuando** solicita recuperación,<br>- **Entonces** recibe un link seguro con vigencia de 15 min.<br><br>**Escenario 2 (Token expirado):**<br>- **Dado** un enlace de recuperación antiguo,<br>- **Cuando** intenta cambiar la clave,<br>- **Entonces** el sistema deniega el cambio por caducidad.<br><br>**Escenario 3 (Nueva contraseña inválida):**<br>- **Dado** un token de recuperación vigente,<br>- **Cuando** ingresa una nueva contraseña de menos de seis caracteres,<br>- **Entonces** el sistema no la acepta y pide al menos seis caracteres. | EP-01 |
| **US-04** | Visualizar Planes | **Como** Visitante,<br>**quiero** ver los planes en el Landing Page,<br>**para** evaluar costos y coberturas. | **Escenario 1 (Vista Desktop):**<br>- **Dado** que navega a la sección de precios,<br>- **Cuando** la pantalla carga,<br>- **Entonces** visualiza 3 tarjetas comparativas en paralelo.<br><br>**Escenario 2 (Interacción):**<br>- **Dado** un plan elegido,<br>- **Cuando** hace clic en "Comenzar",<br>- **Entonces** es redirigido al registro preseleccionando el plan. | EP-02 |
| **US-05** | Contratar Plan Mensual | **Como** Admin MYPE,<br>**quiero** suscribirme a un plan pagando con tarjeta en la pasarela Stripe (modo test),<br>**para** iniciar la cobertura de mis equipos. | **Escenario 1 (Pago aprobado en modo test):**<br>- **Dado** un plan elegido y datos de facturación válidos,<br>- **Cuando** paga en el campo de tarjeta de Stripe con la tarjeta de prueba 4242 4242 4242 4242 (cualquier fecha futura y cualquier CVC),<br>- **Entonces** la API cobra el precio del plan con la llave de prueba `sk_test_`, la suscripción queda "Activa" y se habilitan sus horas y visitas preventivas.<br><br>**Escenario 2 (Tarjeta rechazada):**<br>- **Dado** la tarjeta de prueba 4000 0000 0000 9995 (fondos insuficientes),<br>- **Cuando** intenta pagar el plan,<br>- **Entonces** el sistema muestra que Stripe rechazó la tarjeta y la suscripción no se activa ni cambia de plan.<br><br>**Escenario 3 (Pasarela no disponible):**<br>- **Dado** que la pasarela Stripe en modo test no responde o no está configurada,<br>- **Cuando** intenta pagar el plan,<br>- **Entonces** el sistema informa que la pasarela no está disponible y la suscripción no cambia. | EP-02 |
| **US-06** | Cancelar Suscripción | **Como** Admin MYPE,<br>**quiero** cancelar la renovación automática,<br>**para** dar de baja el servicio. | **Escenario 1 (Cancelación confirmada):**<br>- **Dado** una suscripción activa,<br>- **Cuando** solicita cancelar y confirma,<br>- **Entonces** el plan no se renueva el siguiente mes.<br><br>**Escenario 2 (Servicio remanente):**<br>- **Dado** una cancelación en curso,<br>- **Cuando** revisa su cuenta,<br>- **Entonces** aún puede usar el saldo de horas hasta el fin del ciclo. | EP-02 |
| **US-07** | Completar Perfil Empresa | **Como** Admin MYPE,<br>**quiero** registrar el RUC y dirección,<br>**para** formalizar los datos de facturación. | **Escenario 1 (Guardado exitoso):**<br>- **Dado** un RUC válido de 11 dígitos,<br>- **Cuando** actualiza el perfil,<br>- **Entonces** los datos se guardan en el sistema.<br><br>**Escenario 2 (Validación RUC):**<br>- **Dado** un RUC de 10 dígitos,<br>- **Cuando** intenta guardar,<br>- **Entonces** el formulario bloquea la acción indicando error. | EP-03 |
| **US-08** | Registrar Empleados | **Como** Admin MYPE,<br>**quiero** dar de alta a mis empleados con su nombre, correo y cargo,<br>**para** que puedan reportar fallas de sus equipos. | **Escenario 1 (Alta exitosa):**<br>- **Dado** un correo que no está registrado en CompuCare,<br>- **Cuando** el admin registra al empleado,<br>- **Entonces** el empleado aparece en la lista de empleados y recibe por correo una contraseña temporal para su primer ingreso.<br><br>**Escenario 2 (Correo duplicado):**<br>- **Dado** un correo ya registrado,<br>- **Cuando** intenta registrar al empleado,<br>- **Entonces** el sistema muestra que el correo ya está registrado y no crea la cuenta.<br><br>**Escenario 3 (Datos inválidos):**<br>- **Dado** un nombre vacío o un correo con formato inválido,<br>- **Cuando** intenta registrar al empleado,<br>- **Entonces** el sistema indica que el nombre o el correo no son válidos. | EP-03 |
| **US-09** | Desactivar Empleado | **Como** Admin MYPE,<br>**quiero** desactivar el acceso de un empleado,<br>**para** mantener la seguridad si es despedido. | **Escenario 1 (Desactivación):**<br>- **Dado** un empleado activo,<br>- **Cuando** el admin cambia su estado a inactivo,<br>- **Entonces** el empleado pierde acceso al portal inmediatamente.<br><br>**Escenario 2 (Historial intacto):**<br>- **Dado** un empleado desactivado,<br>- **Cuando** se revisan los tickets antiguos,<br>- **Entonces** el nombre del empleado sigue asociado a sus reportes. | EP-03 |
| **US-10** | Registrar Equipo (PC/Laptop) | **Como** Admin MYPE,<br>**quiero** registrar el número de serie de una PC,<br>**para** agregarla a la cobertura. | **Escenario 1 (Registro único):**<br>- **Dado** un número de serie no registrado,<br>- **Cuando** se guarda el equipo,<br>- **Entonces** aparece en el inventario activo de la empresa.<br><br>**Escenario 2 (Serie duplicada):**<br>- **Dado** un número de serie ya existente,<br>- **Cuando** intenta registrarlo,<br>- **Entonces** se muestra un mensaje de error por duplicidad.<br><br>**Escenario 3 (Campos obligatorios):**<br>- **Dado** que deja vacío el nombre, el número de serie o el tipo de equipo,<br>- **Cuando** intenta guardar,<br>- **Entonces** el sistema indica que esos tres datos son obligatorios.<br><br>**Escenario 4 (Sede no disponible):**<br>- **Dado** una sede desactivada o que no pertenece a la empresa,<br>- **Cuando** la elige para el equipo,<br>- **Entonces** el sistema rechaza el registro e indica que la ubicación no está disponible. | EP-04 |
| **US-11** | Gestionar Sedes y Ubicación de Equipos | **Como** Admin MYPE,<br>**quiero** registrar las sedes y escritorios de mi empresa y asignarlos a cada equipo,<br>**para** que el técnico encuentre rápido el equipo. | **Escenario 1 (Registro de sede):**<br>- **Dado** la sede "Sede Central" con el escritorio "Piso 2, Área Contabilidad",<br>- **Cuando** el admin guarda la sede,<br>- **Entonces** la sede queda activa y se puede elegir al registrar o filtrar equipos.<br><br>**Escenario 2 (Desactivación de sede):**<br>- **Dado** una sede que ya no se usa,<br>- **Cuando** el admin la desactiva,<br>- **Entonces** deja de ofrecerse para nuevos equipos y los equipos existentes conservan su ubicación.<br><br>**Escenario 3 (Sede duplicada):**<br>- **Dado** una sede y un escritorio que la empresa ya registró,<br>- **Cuando** intenta guardarlos de nuevo,<br>- **Entonces** el sistema indica que la ubicación ya existe y no la duplica. | EP-04 |
| **US-12** | Ver Historial Clínico de PC | **Como** Admin MYPE,<br>**quiero** ver las reparaciones pasadas de un equipo,<br>**para** decidir si debo comprar uno nuevo. | **Escenario 1 (Lista de servicios):**<br>- **Dado** un equipo con 3 reparaciones previas,<br>- **Cuando** hace clic en "Historial",<br>- **Entonces** ve un listado cronológico de las 3 atenciones.<br><br>**Escenario 2 (Equipo nuevo):**<br>- **Dado** un equipo recién registrado,<br>- **Cuando** consulta el historial,<br>- **Entonces** ve un mensaje de "Sin atenciones previas". | EP-04 |
| **US-13** | Crear Ticket de Soporte | **Como** Empleado,<br>**quiero** reportar una falla describiendo el problema,<br>**para** solicitar a un técnico. | **Escenario 1 (Ticket creado):**<br>- **Dado** un equipo seleccionado y descripción,<br>- **Cuando** envía el formulario,<br>- **Entonces** el ticket pasa a estado "Pendiente" y recibe un ID.<br><br>**Escenario 2 (Descripción insuficiente):**<br>- **Dado** una descripción vacía o de menos de diez caracteres,<br>- **Cuando** intenta enviar,<br>- **Entonces** el formulario resalta en rojo el campo obligatorio.<br><br>**Escenario 3 (Equipo no asignado):**<br>- **Dado** un equipo que no está asignado al empleado,<br>- **Cuando** se intenta registrar el ticket con ese equipo,<br>- **Entonces** el sistema rechaza la solicitud con el mensaje "Este equipo no está asignado a ti". | EP-05 |
| **US-14** | Ver Estado del Ticket | **Como** Empleado,<br>**quiero** ver si mi ticket está "Pendiente" o "En curso",<br>**para** saber cuándo seré atendido. | **Escenario 1 (Visualización de pipeline):**<br>- **Dado** un ticket asignado a un técnico,<br>- **Cuando** el empleado entra al detalle,<br>- **Entonces** ve el estado "Asignado" en la línea de tiempo del ticket.<br><br>**Escenario 2 (Detalle del técnico):**<br>- **Dado** un ticket en estado "Asignado" o "En Diagnóstico",<br>- **Cuando** revisa el ticket,<br>- **Entonces** puede ver el nombre del técnico que lo atenderá.<br><br>**Escenario 3 (Ticket atendido):**<br>- **Dado** un ticket en estado "Atendido",<br>- **Cuando** el empleado abre el detalle,<br>- **Entonces** ve el diagnóstico, el trabajo realizado y la fecha de cada cambio de estado. | EP-05 |
| **US-15** | Cancelar Ticket Propio | **Como** Empleado,<br>**quiero** cancelar un ticket no asignado,<br>**para** evitar la visita si solucioné el problema. | **Escenario 1 (Cancelación permitida):**<br>- **Dado** un ticket en estado "Pendiente",<br>- **Cuando** presiona cancelar,<br>- **Entonces** el ticket cambia a "Cancelado".<br><br>**Escenario 2 (Cancelación bloqueada):**<br>- **Dado** un ticket en estado "Técnico Asignado",<br>- **Cuando** intenta cancelar,<br>- **Entonces** el botón se deshabilita y pide contactar a soporte. | EP-05 |
| **US-16** | Buscar en Historial de Tickets | **Como** Empleado,<br>**quiero** buscar entre mis solicitudes anteriores,<br>**para** tener constancia de mis reportes. | **Escenario 1 (Búsqueda por texto):**<br>- **Dado** el nombre de un equipo o un estado como "Atendido",<br>- **Cuando** lo escribe en el buscador de "Mis tickets",<br>- **Entonces** solo ve las solicitudes cuyo número, equipo, categoría, estado o descripción coinciden.<br><br>**Escenario 2 (Sin coincidencias):**<br>- **Dado** un texto que no coincide con ninguna solicitud,<br>- **Cuando** realiza la búsqueda,<br>- **Entonces** la lista queda vacía y se indica que no hay solicitudes para mostrar. | EP-05 |
| **US-17** | Ver Tickets Asignados | **Como** Técnico,<br>**quiero** ver mi lista de visitas programadas,<br>**para** organizar mi ruta del día. | **Escenario 1 (Lista ordenada):**<br>- **Dado** que inicia sesión en su panel,<br>- **Cuando** accede a "Mis asignaciones",<br>- **Entonces** ve una lista ordenada por urgencia y fecha.<br><br>**Escenario 2 (Sin asignaciones):**<br>- **Dado** un día sin tickets,<br>- **Cuando** revisa su lista,<br>- **Entonces** ve el mensaje "No tienes tickets asignados hoy". | EP-06 |
| **US-18** | Iniciar Diagnóstico | **Como** Técnico,<br>**quiero** cambiar el estado del ticket a "En diagnóstico",<br>**para** informar que inicié el trabajo. | **Escenario 1 (Transición correcta):**<br>- **Dado** un ticket en estado "Asignado",<br>- **Cuando** presiona "Iniciar Trabajo",<br>- **Entonces** el estado cambia a "En Diagnóstico" y notifica al cliente.<br><br>**Escenario 2 (Transición inválida):**<br>- **Dado** un ticket ya cerrado,<br>- **Cuando** intenta reiniciarlo,<br>- **Entonces** el sistema bloquea la acción. | EP-06 |
| **US-19** | Registrar Falla Encontrada | **Como** Técnico,<br>**quiero** escribir el diagnóstico técnico en el sistema,<br>**para** dejar constancia del problema real. | **Escenario 1 (Diagnóstico guardado):**<br>- **Dado** que terminó de revisar el equipo,<br>- **Cuando** ingresa el texto del diagnóstico y guarda,<br>- **Entonces** el texto se anexa permanentemente al historial del ticket.<br><br>**Escenario 2 (Campo vacío):**<br>- **Dado** que intenta avanzar de estado,<br>- **Cuando** el diagnóstico está vacío,<br>- **Entonces** se exige llenar el campo antes de continuar. | EP-06 |
| **US-20** | Cerrar Ticket y Registrar Horas | **Como** Técnico,<br>**quiero** finalizar el ticket ingresando las horas invertidas,<br>**para** que se descuenten de la bolsa del cliente. | **Escenario 1 (Cierre normal):**<br>- **Dado** un ingreso de "2 horas",<br>- **Cuando** confirma el cierre,<br>- **Entonces** el ticket pasa a "Resuelto" y deduce 2h del saldo de la MYPE.<br><br>**Escenario 2 (Horas insuficientes):**<br>- **Dado** que el cliente solo tiene 1h de saldo,<br>- **Cuando** el técnico intenta registrar 2h,<br>- **Entonces** el sistema rechaza el cierre e indica que no hay horas suficientes en el periodo actual.<br><br>**Escenario 3 (Cotización sin resolver):**<br>- **Dado** un ticket con una cotización pendiente o rechazada,<br>- **Cuando** el técnico intenta cerrarlo,<br>- **Entonces** el sistema pide resolver la cotización antes de cerrar el ticket.<br><br>**Escenario 4 (Suscripción vencida):**<br>- **Dado** que el periodo de la suscripción de la empresa ya venció,<br>- **Cuando** el técnico intenta cerrar el ticket,<br>- **Entonces** el sistema indica que primero se debe renovar la suscripción. | EP-06 |
| **US-21** | Agendar Mantenimiento Preventivo | **Como** Admin MYPE,<br>**quiero** seleccionar una fecha, hora y los equipos a revisar,<br>**para** programar la limpieza de los equipos. | **Escenario 1 (Agendamiento exitoso):**<br>- **Dado** que tiene visitas preventivas disponibles en su plan,<br>- **Cuando** selecciona fecha, hora y equipos,<br>- **Entonces** se crea la visita y se descuenta una visita preventiva del periodo.<br><br>**Escenario 2 (Sin visitas disponibles):**<br>- **Dado** que ya usó todas las visitas preventivas del periodo,<br>- **Cuando** entra a "Mantenimientos",<br>- **Entonces** la opción de agendar se deshabilita e indica que no quedan visitas preventivas.<br><br>**Escenario 3 (Fecha pasada):**<br>- **Dado** una fecha anterior a la de hoy,<br>- **Cuando** intenta agendar la visita,<br>- **Entonces** el sistema indica que la fecha de mantenimiento no puede estar en el pasado. | EP-07 |
| **US-22** | Finalizar Mantenimiento | **Como** Técnico,<br>**quiero** marcar el mantenimiento como realizado,<br>**para** consumir las unidades preventivas del plan. | **Escenario 1 (Cierre de mantenimiento):**<br>- **Dado** una visita preventiva en curso,<br>- **Cuando** marca los checks de limpieza y finaliza,<br>- **Entonces** la visita se cierra y se genera el reporte.<br><br>**Escenario 2 (Cierre parcial):**<br>- **Dado** que un equipo no estaba disponible,<br>- **Cuando** cierra la visita,<br>- **Entonces** puede desmarcar ese equipo para no cobrarlo. | EP-07 |
| **US-23** | Generar Cotización de Repuesto | **Como** Técnico,<br>**quiero** enviar un costo extra por cambio de piezas,<br>**para** solicitar la aprobación de la empresa. | **Escenario 1 (Envío de cotización):**<br>- **Dado** un ticket "En Diagnóstico",<br>- **Cuando** el técnico agrega el ítem "Disco SSD 1TB - $50" y envía,<br>- **Entonces** el ticket pasa a "Esperando Aprobación".<br><br>**Escenario 2 (Validación de precio):**<br>- **Dado** que intenta enviar un ítem con precio 0,<br>- **Cuando** presiona enviar,<br>- **Entonces** el sistema exige que el valor sea mayor a 0.<br><br>**Escenario 3 (Estado no permitido):**<br>- **Dado** un ticket en estado "Pendiente de Asignación" o "Atendido",<br>- **Cuando** el técnico intenta crear una cotización,<br>- **Entonces** el sistema indica que el estado actual del ticket no permite cotizaciones. | EP-08 |
| **US-24** | Ver Cotización Pendiente | **Como** Admin MYPE,<br>**quiero** recibir una alerta de cotización,<br>**para** revisar el detalle del repuesto necesario. | **Escenario 1 (Visualización de alerta):**<br>- **Dado** que hay una nueva cotización,<br>- **Cuando** el Admin entra al Dashboard,<br>- **Entonces** ve una alerta roja de "Cotización Pendiente de Aprobación".<br><br>**Escenario 2 (Detalle del monto):**<br>- **Dado** que hace clic en la alerta,<br>- **Cuando** carga la vista,<br>- **Entonces** ve el desglose de piezas, IGV y total a pagar. | EP-08 |
| **US-25** | Aprobar Cotización | **Como** Admin MYPE,<br>**quiero** hacer clic en "Aprobar",<br>**para** autorizar el gasto y que el técnico proceda. | **Escenario 1 (Aprobación simple):**<br>- **Dado** una cotización en revisión,<br>- **Cuando** hace clic en "Aprobar y Continuar",<br>- **Entonces** el técnico es notificado para reanudar la reparación.<br><br>**Escenario 2 (Firma digital simulada):**<br>- **Dado** la aprobación de un monto alto,<br>- **Cuando** confirma,<br>- **Entonces** el sistema registra el ID del admin y la fecha/hora de la autorización (Auditoría).<br><br>**Escenario 3 (Cotización ya resuelta):**<br>- **Dado** una cotización que ya fue aprobada o rechazada,<br>- **Cuando** intenta aprobarla de nuevo,<br>- **Entonces** el sistema indica que solo se puede aprobar una cotización pendiente. | EP-08 |
| **US-26** | Rechazar Cotización | **Como** Admin MYPE,<br>**quiero** rechazar el presupuesto,<br>**para** detener la reparación si excede mis fondos. | **Escenario 1 (Rechazo con motivo):**<br>- **Dado** una cotización inaceptable,<br>- **Cuando** hace clic en rechazar y escribe "Muy caro",<br>- **Entonces** el técnico es notificado para cerrar el ticket sin reparación.<br><br>**Escenario 2 (Cierre automático):**<br>- **Dado** el rechazo,<br>- **Cuando** se procesa la acción,<br>- **Entonces** el ticket pasa al estado "Resuelto sin cambios". | EP-08 |
| **US-27** | Pagar Cotización | **Como** Admin MYPE,<br>**quiero** pagar una cotización aprobada con tarjeta en la pasarela Stripe (modo test),<br>**para** liquidar el costo adicional en la plataforma. | **Escenario 1 (Pago aprobado en modo test):**<br>- **Dado** una cotización en estado "Aprobada",<br>- **Cuando** paga en el campo de tarjeta de Stripe con la tarjeta de prueba 4242 4242 4242 4242 (cualquier fecha futura y cualquier CVC),<br>- **Entonces** la cotización pasa a "Pagada" y su comprobante es el identificador del pago de Stripe (`pi_...`).<br><br>**Escenario 2 (Pago rechazado):**<br>- **Dado** la tarjeta de prueba 4000 0000 0000 0002 (rechazo genérico),<br>- **Cuando** procesa el pago,<br>- **Entonces** el sistema muestra que Stripe rechazó la tarjeta y la cotización sigue "Aprobada".<br><br>**Escenario 3 (Cotización no aprobada):**<br>- **Dado** una cotización en estado "Pendiente" o "Rechazada",<br>- **Cuando** intenta pagarla,<br>- **Entonces** el sistema indica que solo se pagan cotizaciones aprobadas.<br><br>**Escenario 4 (Pasarela no disponible):**<br>- **Dado** que la pasarela Stripe en modo test no responde,<br>- **Cuando** intenta pagar la cotización,<br>- **Entonces** el sistema informa que la pasarela no está disponible y la cotización sigue "Aprobada". | EP-08 |
| **US-28** | Dashboard: Saldo de Horas | **Como** Admin MYPE,<br>**quiero** ver un gráfico con mis horas consumidas y restantes,<br>**para** controlar el uso de mi plan. | **Escenario 1 (Gráfico de barras/dona):**<br>- **Dado** que tiene 5h usadas de 10h totales,<br>- **Cuando** carga el dashboard,<br>- **Entonces** ve un gráfico circular marcando el 50% de consumo.<br><br>**Escenario 2 (Alerta de escasez):**<br>- **Dado** que le queda menos del 10% de horas,<br>- **Cuando** ingresa al panel,<br>- **Entonces** aparece un banner amarillo sugiriendo un Upgrade de plan. | EP-09 |
| **US-29** | Ver Top Problemas Frecuentes | **Como** Admin MYPE,<br>**quiero** ver qué tipo de fallas ocurren más,<br>**para** tomar acciones correctivas con el personal. | **Escenario 1 (Estadísticas por categoría):**<br>- **Dado** que tiene 10 tickets cerrados este mes,<br>- **Cuando** revisa las analíticas,<br>- **Entonces** ve un ranking (ej. 1º Hardware, 2º Software).<br><br>**Escenario 2 (Sin datos suficientes):**<br>- **Dado** una empresa recién registrada,<br>- **Cuando** va a analíticas,<br>- **Entonces** ve un *empty state* indicando "No hay data suficiente". | EP-09 |
| **US-31** | Renovar Suscripción | **Como** Admin MYPE,<br>**quiero** renovar mi plan pagando el nuevo mes en la pasarela Stripe (modo test),<br>**para** reiniciar mis horas de soporte y visitas preventivas. | **Escenario 1 (Renovación pagada):**<br>- **Dado** una suscripción vencida o próxima a vencer,<br>- **Cuando** confirma la renovación y paga con una tarjeta de prueba aprobada,<br>- **Entonces** se inicia un nuevo periodo con la bolsa de horas y las visitas preventivas completas.<br><br>**Escenario 2 (Pago rechazado):**<br>- **Dado** una tarjeta de prueba rechazada por Stripe,<br>- **Cuando** intenta renovar,<br>- **Entonces** el periodo actual no cambia y se muestra el motivo del rechazo. | EP-02 |
| **US-32** | Asignar Técnico a Ticket | **Como** Administrador UniLink,<br>**quiero** ver todas las solicitudes y asignar un técnico a las pendientes,<br>**para** que cada falla reportada sea atendida. | **Escenario 1 (Asignación):**<br>- **Dado** un ticket en estado "Pendiente de Asignación",<br>- **Cuando** selecciona un técnico activo y confirma,<br>- **Entonces** el ticket pasa a "Asignado" y aparece en "Mis asignaciones" del técnico.<br><br>**Escenario 2 (Filtro por estado):**<br>- **Dado** el filtro de estado "Pendiente de Asignación",<br>- **Cuando** lo aplica en "Gestión de tickets",<br>- **Entonces** solo ve los tickets que aún no tienen técnico.<br><br>**Escenario 3 (Ticket ya en atención):**<br>- **Dado** un ticket en estado "En Diagnóstico" o "Atendido",<br>- **Cuando** intenta asignarle otro técnico,<br>- **Entonces** el sistema indica que el ticket no permite esa operación en su estado actual. | EP-06 |
| **US-33** | Asignar Equipo a Empleado | **Como** Admin MYPE,<br>**quiero** asignar cada equipo a un empleado responsable,<br>**para** que el empleado pueda reportar fallas solo de sus equipos. | **Escenario 1 (Asignación):**<br>- **Dado** un equipo registrado en el inventario,<br>- **Cuando** el admin lo asigna a un empleado,<br>- **Entonces** el empleado ve el equipo en su lista "Equipos" y puede elegirlo al crear un ticket.<br><br>**Escenario 2 (Equipo ajeno):**<br>- **Dado** un equipo asignado a otro empleado,<br>- **Cuando** un empleado crea un ticket,<br>- **Entonces** ese equipo no aparece entre sus opciones.<br><br>**Escenario 3 (Empleado no válido):**<br>- **Dado** un empleado inactivo o de otra empresa,<br>- **Cuando** el admin intenta asignarle el equipo,<br>- **Entonces** el sistema indica que el equipo solo puede asignarse a un empleado activo de la empresa. | EP-04 |
| **US-34** | Gestionar Mi Perfil | **Como** Usuario,<br>**quiero** actualizar mi nombre y teléfono y cambiar mi contraseña,<br>**para** mantener mis datos y mi acceso seguros. | **Escenario 1 (Perfil actualizado):**<br>- **Dado** un nombre y teléfono válidos,<br>- **Cuando** guarda su perfil,<br>- **Entonces** los datos se actualizan y el nuevo nombre se muestra en la aplicación.<br><br>**Escenario 2 (Contraseña actual incorrecta):**<br>- **Dado** una contraseña actual que no coincide,<br>- **Cuando** intenta cambiar su contraseña,<br>- **Entonces** el sistema indica que la contraseña actual no coincide y no la cambia.<br><br>**Escenario 3 (Nueva contraseña muy corta):**<br>- **Dado** una nueva contraseña de menos de seis caracteres,<br>- **Cuando** intenta cambiar su contraseña,<br>- **Entonces** el sistema pide al menos seis caracteres y conserva la contraseña anterior. | EP-01 |
| **US-35** | Pagar Plan al Registrar la Empresa | **Como** Visitante,<br>**quiero** pagar el primer mes del plan elegido en la pasarela Stripe (modo test) al registrar mi empresa,<br>**para** empezar a usar la cobertura sin pasos adicionales. | **Escenario 1 (Registro con pago aprobado):**<br>- **Dado** un plan preseleccionado desde la Landing Page y datos de registro válidos,<br>- **Cuando** paga en el campo de tarjeta de Stripe con una tarjeta de prueba aprobada,<br>- **Entonces** se crean la empresa y su administrador con la suscripción activa.<br><br>**Escenario 2 (Pago rechazado):**<br>- **Dado** una tarjeta de prueba rechazada por Stripe,<br>- **Cuando** intenta registrarse,<br>- **Entonces** no se crea la empresa ni la cuenta y se muestra el motivo del rechazo.<br><br>**Escenario 3 (RUC ya registrado):**<br>- **Dado** el RUC de una empresa que ya tiene cuenta,<br>- **Cuando** intenta registrarse y pagar,<br>- **Entonces** no se realiza el cobro ni se crea la cuenta, y el sistema indica que el RUC ya está registrado. | EP-02 |
| **US-36** | Filtrar Inventario de Equipos | **Como** Admin MYPE,<br>**quiero** buscar y filtrar mis equipos por tipo, estado y sede,<br>**para** ubicar rápido los equipos que necesitan atención. | **Escenario 1 (Filtro por estado):**<br>- **Dado** el filtro de estado "En reparación",<br>- **Cuando** lo aplica en el inventario,<br>- **Entonces** solo ve los equipos que están en reparación.<br><br>**Escenario 2 (Búsqueda por serie):**<br>- **Dado** el número de serie de un equipo,<br>- **Cuando** lo escribe en el buscador,<br>- **Entonces** ve únicamente el equipo con esa serie. | EP-04 |


### Technical Stories - Engineering Backlog (27 TS)

| ID | Epic | Título de la Tarea Técnica | Descripción & Criterios de Aceptación | SP |
| :--- | :--- | :--- | :--- | :--- |
| **TSK-01** | Todos | Setup de Repositorios y GitFlow | **Descripción:** Configurar estructura de control de versiones.<br>**Escenario 1:** Un *push* directo a `main` es rechazado por políticas de protección.<br>**Escenario 2:** Un PR hacia `develop` requiere aprobación de al menos 1 reviewer para hacer merge. | 3 |
| **TSK-02** | Todos | Configurar CI/CD Pipeline | **Descripción:** Implementar GitHub Actions para automatización.<br>**Escenario 1:** Si el *build* en C# pasa sin errores, se ejecuta el despliegue automático.<br>**Escenario 2:** Si falla una prueba unitaria, la acción se detiene y notifica fallo. | 5 |
| **TSK-03** | Todos | Init ASP.NET Core Project | **Descripción:** Estructurar capas de DDD (Interfaces, Application, Domain, Infrastructure).<br>**Escenario 1:** El proyecto compila y levanta en `localhost`.<br>**Escenario 2:** Cada *Bounded Context* separa las carpetas `Domain`, `Application`, `Infrastructure` e `Interfaces`, y `Domain` no depende de `Infrastructure` (inversión de dependencias). | 5 |
| **TSK-04** | Todos | Init Vue 3 Project | **Descripción:** Crear andamiaje con Vite y PrimeVue.<br>**Escenario 1:** El comando `npm run dev` carga la aplicación base en el puerto 5173.<br>**Escenario 2:** El linter estricto de ESLint bloquea compilación si hay variables sin usar. | 3 |
| **TSK-05** | Todos | Configuración Base de Datos | **Descripción:** Conectar Azure SQL mediante Environment Variables.<br>**Escenario 1:** En modo *Development*, la app se conecta a la BD local o de pruebas.<br>**Escenario 2:** En modo *Production*, extrae las credenciales ocultas desde el App Service. | 3 |
| **TSK-06** | Todos | Setup Entity Framework Core | **Descripción:** Configurar el ORM y generar esquema inicial.<br>**Escenario 1:** El comando `dotnet ef database update` aplica las tablas exitosamente.<br>**Escenario 2:** Si hay un error de sintaxis en el ModelBuilder, la migración aborta y no ensucia la base de datos. | 5 |
| **TSK-07** | EP-01 | Configurar JWT Bearer | **Descripción:** Generar y validar tokens de sesión.<br>**Escenario 1:** Tras un login válido, el servidor retorna un JWT codificado con el rol del usuario.<br>**Escenario 2:** Peticiones HTTP con tokens expirados reciben un código 401. | 5 |
| **TSK-08** | EP-01 | Implementar RBAC Authorization | **Descripción:** Proteger endpoints por roles.<br>**Escenario 1:** Un Admin intenta acceder a `/api/reports` y el sistema le da un 200 OK.<br>**Escenario 2:** Un Empleado intenta acceder a `/api/reports` y el sistema le da un 403 Forbidden. | 3 |
| **TSK-09** | EP-01 | Encriptación de Contraseñas | **Descripción:** Configurar BCrypt.Net para proteger datos sensibles.<br>**Escenario 1:** Al registrar un usuario, la BD guarda un Hash salteado, no la contraseña plana.<br>**Escenario 2:** El método de verificación confirma correctamente la clave plana contra el Hash almacenado. | 2 |
| **TSK-10** | Todos | Configurar Swagger / OpenAPI | **Descripción:** Generar interfaz de pruebas del API.<br>**Escenario 1:** Navegar a `/scalar/v1` muestra la documentación interactiva (Scalar) generada desde OpenAPI.<br>**Escenario 2:** Los endpoints exigen inyectar el token JWT en el candado de seguridad superior para probarlos. | 2 |
| **TSK-11** | Todos | Global Exception Handling | **Descripción:** Middleware para captura de errores.<br>**Escenario 1:** Una entidad no encontrada en BD devuelve 404 estructurado.<br>**Escenario 2:** Un error de sintaxis (NullReference) devuelve un 500 limpio en formato ProblemDetails RFC 7807, ocultando el StackTrace en Producción. | 3 |
| **TSK-12** | Todos | Implementar Logging | **Descripción:** Integrar Serilog.<br>**Escenario 1:** Eventos HTTP se guardan en la consola indicando método y tiempo de respuesta.<br>**Escenario 2:** Excepciones críticas se guardan en un archivo `.txt` diario para trazabilidad. | 2 |
| **TSK-13** | EP-01 | Domain BC: Identity & Access | **Descripción:** Mapear clases de autenticación.<br>**Escenario 1:** La entidad `User` instancia correctamente con UUID/Int.<br>**Escenario 2:** Instanciar un correo inválido lanza un `DomainException`. | 5 |
| **TSK-14** | EP-03 | Domain BC: Companies & Equipment | **Descripción:** Mapear clases de clientes e inventario.<br>**Escenario 1:** Se crea una `Company` validando su RUC.<br>**Escenario 2:** Intentar asignar un equipo sin `CompanyId` válido arroja error. | 5 |
| **TSK-15** | EP-05 | Domain BC: Service Requests | **Descripción:** Mapear clase `Ticket` y lógica de estado.<br>**Escenario 1:** Un ticket "Nuevo" transita a "Asignado" exitosamente.<br>**Escenario 2:** Un ticket "Cerrado" rechaza el método `.AssignTechnician()`. | 8 |
| **TSK-16** | EP-02 | Domain BC: Subscriptions | **Descripción:** Lógica matemática de horas.<br>**Escenario 1:** Restar 2 horas de una bolsa de 10h deja el `Saldo` en 8h.<br>**Escenario 2:** Restar 5 horas de una bolsa de 2h lanza excepción de "Límite excedido". | 5 |
| **TSK-17** | EP-08 | Domain BC: Quotations | **Descripción:** Lógica de presupuestos.<br>**Escenario 1:** Cotización aprobada cambia su estado de enum y setea el `ApprovedDate`.<br>**Escenario 2:** Cotización caducada bloquea cambios. | 5 |
| **TSK-18** | Todos | Implementar Repository Pattern | **Descripción:** Interfaces e inyección de dependencias.<br>**Escenario 1:** `GetByIdAsync` retorna la entidad correspondiente de la BD.<br>**Escenario 2:** `AddAsync` inserta un nuevo registro usando Entity Framework Core. | 5 |
| **TSK-19** | EP-08 | Integración Stripe Test Mode | **Descripción:** Adaptador `StripePaymentGateway` (BC05) que confirma en Stripe, con la llave de prueba `sk_test_`, el PaymentMethod (`pm_...`) creado por Stripe.js en el navegador; no se almacenan datos de tarjeta.<br>**Escenario 1:** Con la tarjeta de prueba 4242 4242 4242 4242, Stripe devuelve un PaymentIntent `pi_...` en estado `succeeded` y la cotización o suscripción se registra como pagada.<br>**Escenario 2:** Si la llave configurada falta, no empieza con `sk_test_` o Stripe la rechaza, no se cobra nada y la API responde `503 Service Unavailable`. | 5 |
| **TSK-20** | EP-05 | Configurar Pinia Store | **Descripción:** Estado global en Vue.<br>**Escenario 1:** El store almacena el JWT en memoria.<br>**Escenario 2:** Al cerrar pestaña y volver, persiste mediante `localStorage`. | 3 |
| **TSK-21** | Todos | Configurar Vue Router Guards | **Descripción:** Bloqueo de rutas en Front.<br>**Escenario 1:** Usuario sin token intentando entrar a `/dashboard` es pateado a `/login`.<br>**Escenario 2:** Usuario con token entra a `/dashboard` exitosamente. | 3 |
| **TSK-22** | Todos | Implementar Interceptores Axios | **Descripción:** Adjuntar token HTTP.<br>**Escenario 1:** Toda petición GET/POST lleva `Authorization: Bearer xyz`.<br>**Escenario 2:** Si el Backend responde 401, Axios dispara función de cierre de sesión local. | 2 |
| **TSK-23** | Todos | Setup i18n (Internacionalización) | **Descripción:** Implementar `vue-i18n`.<br>**Escenario 1:** Seleccionar "EN" cambia todos los textos clave al inglés.<br>**Escenario 2:** Seleccionar "ES" retorna los textos al español usando los archivos JSON respectivos. | 5 |
| **TSK-24** | Todos | Layout Base del Sistema | **Descripción:** Crear Wrapper/Sidebar de Vue.<br>**Escenario 1:** Al achicar la pantalla (Mobile), el sidebar colapsa y muestra menú hamburguesa.<br>**Escenario 2:** Al navegar entre secciones, el header no parpadea gracias a `router-view`. | 5 |
| **TSK-25** | Todos | Configurar CORS | **Descripción:** Permitir tráfico entre Front/Back.<br>**Escenario 1:** Peticiones desde el dominio de Vercel son autorizadas.<br>**Escenario 2:** Peticiones desde dominios desconocidos son bloqueadas por política CORS. | 2 |
| **TSK-26** | Todos | Unit Testing de Dominio | **Descripción:** Pruebas con xUnit/Jest.<br>**Escenario 1:** Se ejecutan los test y el runner marca "Pass" en verde.<br>**Escenario 2:** El Code Coverage Analysis demuestra un cubrimiento > 70% en la capa de Domain. | 8 |
| **TSK-27** | EP-09 | Optimización de Consultas LINQ | **Descripción:** Mejorar performance de DB.<br>**Escenario 1:** Las consultas de solo lectura para el Dashboard usan `AsNoTracking()` para no cargar la memoria.<br>**Escenario 2:** La consulta devuelve DTOs en lugar de entidades complejas evitando bucles infinitos. | 3 |

## 3.2. Impact Mapping

**Segmento 1: Empresas Suscriptoras**

<img src="./assets/Impact-Map-Empresas-Suscriptoras.png" width="580" />

**Segmento 2: Empleados de las Empresas**

<img src="./assets/Impact-Map-Empleado-de-empresas.png" width="580"/>

## 3.3. Product Backlog

La siguiente tabla consolida el Product Backlog del proyecto CompuCare, priorizado según el valor de negocio y las dependencias técnicas. Las historias técnicas (TSK) se ubican en los primeros niveles de prioridad para asegurar la base arquitectónica y la infraestructura antes de desarrollar las historias de usuario (US).

| # Orden | ID (US/TSK) | Título | Descripción | Story Points |
| :---: | :---: | :--- | :--- | :---: |
| 1 | **TSK-01** | Setup de Repositorios y GitFlow | Configurar repositorios en GitHub para Frontend y Backend, estableciendo ramas `main`, `develop` y políticas de protección de ramas. | 3 |
| 2 | **TSK-02** | Configurar CI/CD Pipeline | Integrar GitHub Actions para automatizar el despliegue del API en Azure/Render y la Web App en Vercel. | 5 |
| 3 | **TSK-03** | Init ASP.NET Core Project | Inicializar solución Backend aplicando arquitectura en 4 capas (Interfaces, Application, Domain, Infrastructure). | 5 |
| 4 | **TSK-04** | Init Vue 3 Project | Crear andamiaje del Frontend con Vite, Vue 3, Composition API y PrimeVue. | 3 |
| 5 | **TSK-05** | Configuración Base de Datos | Crear la instancia de Azure SQL / PostgreSQL y enlazarla mediante connection strings seguros (Environment Variables). | 3 |
| 6 | **TSK-06** | Setup Entity Framework Core | Configurar el ORM, DbContext y generar la primera migración de esquema hacia la base de datos. | 5 |
| 7 | **TSK-10** | Configurar Swagger / OpenAPI | Configurar la interfaz de documentación interactiva para los endpoints del RESTful API. | 2 |
| 8 | **TSK-24** | Layout Base del Sistema | Construir los componentes estructurales reutilizables de Vue (Sidebar dinámico, Header, Footer). | 5 |
| 9 | **US-04** | Visualizar Planes | Como Visitante, quiero ver los planes en el Landing Page, para evaluar costos y coberturas. | 2 |
| 10 | **TSK-19** | Integración Stripe Test Mode | Implementar el adaptador de pagos con Stripe en modo test (llaves `pk_test_` / `sk_test_`) en la API y el campo de tarjeta de Stripe.js en la Web App, sin almacenar datos de tarjeta. | 5 |
| 11 | **US-05** | Contratar Plan Mensual | Como Admin MYPE, quiero suscribirme a un plan pagando con tarjeta en la pasarela Stripe (modo test), para iniciar la cobertura de mis equipos. | 5 |
| 12 | **US-35** | Pagar Plan al Registrar la Empresa | Como Visitante, quiero pagar el primer mes del plan elegido en la pasarela Stripe (modo test) al registrar mi empresa, para empezar a usar la cobertura sin pasos adicionales. | 5 |
| 13 | **TSK-07** | Configurar JWT Bearer | Implementar la generación y validación de JSON Web Tokens en el pipeline de ASP.NET Core. | 5 |
| 14 | **TSK-08** | Implementar RBAC Authorization | Configurar políticas de autorización basadas en roles (Admin, Employee, Tech) en los controladores. | 3 |
| 15 | **TSK-09** | Encriptación de Contraseñas | Implementar BCrypt.Net para el hasheo seguro de contraseñas antes de almacenarlas en DB. | 2 |
| 16 | **TSK-13** | Domain BC: Identity & Access | Mapear las entidades `User`, `Session` y Value Objects en código de C# según el diagrama de clases. | 5 |
| 17 | **US-01** | Registro de Admin MYPE | Como Admin MYPE, quiero registrarme con mi correo corporativo, para crear la cuenta de mi empresa. | 3 |
| 18 | **US-02** | Inicio de Sesión | Como Usuario, quiero iniciar sesión con credenciales, para acceder a mi panel según mi rol. | 3 |
| 19 | **US-03** | Recuperación de Password | Como Usuario, quiero restablecer mi contraseña con un token al correo, para recuperar mi acceso. | 5 |
| 20 | **US-34** | Gestionar Mi Perfil | Como Usuario, quiero actualizar mi nombre y teléfono y cambiar mi contraseña, para mantener mis datos y mi acceso seguros. | 2 |
| 21 | **TSK-14** | Domain BC: Companies & Equipment | Mapear entidades `Company`, `Equipment`, `Employee` en la capa de Domain. | 5 |
| 22 | **US-07** | Completar Perfil Empresa | Como Admin MYPE, quiero registrar el RUC y dirección, para formalizar los datos de facturación. | 2 |
| 23 | **US-08** | Registrar Empleados | Como Admin MYPE, quiero dar de alta a mis empleados con su nombre, correo y cargo, para que puedan reportar fallas de sus equipos. | 3 |
| 24 | **US-09** | Desactivar Empleado | Como Admin MYPE, quiero desactivar el acceso de un empleado, para mantener la seguridad si es despedido. | 3 |
| 25 | **US-10** | Registrar Equipo (PC/Laptop) | Como Admin MYPE, quiero registrar el número de serie de una PC, para agregarla a la cobertura. | 3 |
| 26 | **US-11** | Gestionar Sedes y Ubicación de Equipos | Como Admin MYPE, quiero registrar las sedes y escritorios de mi empresa y asignarlos a cada equipo, para que el técnico encuentre rápido el equipo. | 3 |
| 27 | **US-12** | Ver Historial Clínico de PC | Como Admin MYPE, quiero ver las reparaciones pasadas de un equipo, para decidir si debo comprar uno nuevo. | 5 |
| 28 | **US-33** | Asignar Equipo a Empleado | Como Admin MYPE, quiero asignar cada equipo a un empleado responsable, para que el empleado pueda reportar fallas solo de sus equipos. | 3 |
| 29 | **US-36** | Filtrar Inventario de Equipos | Como Admin MYPE, quiero buscar y filtrar mis equipos por tipo, estado y sede, para ubicar rápido los equipos que necesitan atención. | 2 |
| 30 | **TSK-15** | Domain BC: Service Requests | Mapear el Aggregate Root `Ticket` y la lógica de transición de estados (`TicketStatus`). | 8 |
| 31 | **TSK-20** | Configurar Pinia Store | Instalar y estructurar stores globales en Vue 3 para manejar el estado de autenticación y carga de tickets. | 3 |
| 32 | **US-13** | Crear Ticket de Soporte | Como Empleado, quiero reportar una falla describiendo el problema, para solicitar a un técnico. | 5 |
| 33 | **US-14** | Ver Estado del Ticket | Como Empleado, quiero ver si mi ticket está "Pendiente" o "En curso", para saber cuándo seré atendido. | 3 |
| 34 | **US-15** | Cancelar Ticket Propio | Como Empleado, quiero cancelar un ticket no asignado, para evitar la visita si solucioné el problema. | 2 |
| 35 | **US-16** | Buscar en Historial de Tickets | Como Empleado, quiero buscar entre mis solicitudes anteriores, para tener constancia de mis reportes. | 2 |
| 36 | **US-32** | Asignar Técnico a Ticket | Como Administrador UniLink, quiero ver todas las solicitudes y asignar un técnico a las pendientes, para que cada falla reportada sea atendida. | 3 |
| 37 | **US-17** | Ver Tickets Asignados | Como Técnico, quiero ver mi lista de visitas programadas, para organizar mi ruta del día. | 5 |
| 38 | **US-18** | Iniciar Diagnóstico | Como Técnico, quiero cambiar el estado del ticket a "En diagnóstico", para informar que inicié el trabajo. | 2 |
| 39 | **US-19** | Registrar Falla Encontrada | Como Técnico, quiero escribir el diagnóstico técnico en el sistema, para dejar constancia del problema real. | 3 |
| 40 | **US-20** | Cerrar Ticket y Registrar Horas | Como Técnico, quiero finalizar el ticket ingresando las horas invertidas, para que se descuenten de la bolsa del cliente. | 5 |
| 41 | **TSK-16** | Domain BC: Subscriptions | Mapear entidades `Subscription`, `Plan`, `Period` y lógica de deducción de horas. | 5 |
| 42 | **US-06** | Cancelar Suscripción | Como Admin MYPE, quiero cancelar la renovación automática, para dar de baja el servicio. | 3 |
| 43 | **US-31** | Renovar Suscripción | Como Admin MYPE, quiero renovar mi plan pagando el nuevo mes en la pasarela Stripe (modo test), para reiniciar mis horas de soporte y visitas preventivas. | 3 |
| 44 | **US-21** | Agendar Mantenimiento Preventivo | Como Admin MYPE, quiero seleccionar una fecha, hora y los equipos a revisar, para programar la limpieza de los equipos. | 8 |
| 45 | **US-22** | Finalizar Mantenimiento | Como Técnico, quiero marcar el mantenimiento como realizado, para consumir las unidades preventivas del plan. | 3 |
| 46 | **TSK-17** | Domain BC: Quotations | Mapear entidades `Quotation`, `Payment` y estados de facturación. | 5 |
| 47 | **US-23** | Generar Cotización de Repuesto | Como Técnico, quiero enviar un costo extra por cambio de piezas, para solicitar la aprobación de la empresa. | 5 |
| 48 | **US-24** | Ver Cotización Pendiente | Como Admin MYPE, quiero recibir una alerta de cotización, para revisar el detalle del repuesto necesario. | 3 |
| 49 | **US-25** | Aprobar Cotización | Como Admin MYPE, quiero hacer clic en "Aprobar", para autorizar el gasto y que el técnico proceda. | 3 |
| 50 | **US-26** | Rechazar Cotización | Como Admin MYPE, quiero rechazar el presupuesto, para detener la reparación si excede mis fondos. | 2 |
| 51 | **US-27** | Pagar Cotización | Como Admin MYPE, quiero pagar una cotización aprobada con tarjeta en la pasarela Stripe (modo test), para liquidar el costo adicional en la plataforma. | 8 |
| 52 | **TSK-27** | Optimización de Consultas LINQ | Aplicar `AsNoTracking()` y proyecciones explícitas en Entity Framework para agilizar la carga del Dashboard. | 3 |
| 53 | **US-28** | Dashboard: Saldo de Horas | Como Admin MYPE, quiero ver un gráfico con mis horas consumidas y restantes, para controlar el uso de mi plan. | 5 |
| 54 | **US-29** | Ver Top Problemas Frecuentes | Como Admin MYPE, quiero ver qué tipo de fallas ocurren más, para tomar acciones correctivas con el personal. | 5 |
| 55 | **TSK-11** | Global Exception Handling | Desarrollar un Middleware en C# para atrapar errores no controlados y estandarizar las respuestas HTTP (RFC 7807). | 3 |
| 56 | **TSK-12** | Implementar Logging | Integrar Serilog para escribir logs estructurados en consola y archivo durante la ejecución del API. | 2 |
| 57 | **TSK-18** | Implementar Repository Pattern | Programar las interfaces genéricas y sus implementaciones concretas en Entity Framework. | 5 |
| 58 | **TSK-21** | Configurar Vue Router Guards | Restringir el acceso a rutas del frontend verificando la existencia y validez del token JWT almacenado. | 3 |
| 59 | **TSK-22** | Implementar Interceptores Axios | Configurar Axios para inyectar automáticamente el header `Authorization: Bearer <token>` en cada petición. | 2 |
| 60 | **TSK-23** | Setup i18n (Internacionalización) | Configurar `vue-i18n` para soportar cambio de idioma en tiempo real (Español / Inglés) en la Web App. | 5 |
| 61 | **TSK-25** | Configurar CORS | Habilitar políticas de Cross-Origin Resource Sharing en el Backend para aceptar peticiones desde el dominio de Vercel. | 2 |
| 62 | **TSK-26** | Unit Testing de Dominio | Escribir pruebas unitarias (xUnit/NUnit) para verificar las validaciones del Aggregate Root de Tickets. | 8 |

# Capítulo IV: Product Design

En este capítulo se presenta el diseño del producto CompuCare, considerando los lineamientos visuales, la arquitectura de información, el diseño UX/UI de la Landing Page y la aplicación web, así como la arquitectura de software, diseño orientado a objetos y diseño de base de datos.

## 4.1. Style Guidelines

Los lineamientos de estilo de CompuCare permiten mantener una experiencia visual coherente entre la Landing Page y la aplicación web. Se busca transmitir confianza, claridad y profesionalismo, considerando que la solución está orientada principalmente a empresas que requieren gestionar el mantenimiento y soporte técnico de sus equipos.

### 4.1.1. General Style Guidelines

**Branding**

CompuCare es el producto desarrollado por UniLink para facilitar la gestión del mantenimiento y reparación de computadoras empresariales. Su identidad visual busca transmitir seguridad, organización y soporte tecnológico.

**Colors**

| Color | Código | Aplicación |
|---|---|---|
| Azul oscuro | `#112D35` | Encabezados, navegación y textos principales |
| Verde petróleo | `#087F75` | Botones principales y llamadas a la acción |
| Verde menta | `#C7F1C8` | Elementos secundarios y mensajes positivos |
| Blanco | `#FFFFFF` | Fondos y tarjetas |
| Gris claro | `#F6F8F7` | Fondos secundarios |
| Rojo oscuro | `#B42318` | Alertas y mensajes de error |

**Typography**

Se utiliza una tipografía sans-serif debido a su legibilidad en interfaces digitales. Los títulos presentan mayor tamaño y peso visual mientras que los textos secundarios mantienen una jerarquía clara.

| Elemento | Tamaño aproximado |
|---|---|
| Título principal | 48–56 px |
| Título de sección | 28–32 px |
| Subtítulo | 20–24 px |
| Texto general | 16 px |
| Texto secundario | 14 px |

**Spacing**

Se utiliza una escala de espaciado basada en múltiplos de 4 px y 8 px para mantener consistencia entre tarjetas, formularios, botones y secciones.

**Tone of Communication**

La comunicación de CompuCare es clara, profesional y directa. Se evita el uso innecesario de términos técnicos para que los usuarios puedan comprender fácilmente el estado de sus equipos y solicitudes.

### 4.1.2. Web Style Guidelines

La interfaz web de CompuCare se desarrolla bajo un enfoque responsive, permitiendo su correcta visualización tanto en computadoras como en dispositivos móviles.

Los principales criterios utilizados son:

- Diseño adaptable a diferentes tamaños de pantalla.
- Navegación simple y predecible.
- Botones claramente identificables.
- Formularios con etiquetas visibles.
- Uso consistente de colores y tipografía.
- Estados del sistema acompañados de texto y no únicamente de color.
- Contraste adecuado entre fondo y contenido.
- Retroalimentación visual después de realizar una acción.

Los botones principales se utilizan para acciones como solicitar soporte, registrar información o confirmar una operación, mientras que las acciones secundarias utilizan estilos menos destacados.

## 4.2. Information Architecture

La arquitectura de información de CompuCare organiza los contenidos y funcionalidades para que los usuarios puedan localizar rápidamente las acciones relacionadas con el soporte técnico, los equipos y las suscripciones.

### 4.2.1. Organization Systems

CompuCare utiliza principalmente una organización jerárquica y funcional.

En la Landing Page, la información se presenta de manera secuencial:

1. Presentación de CompuCare.
2. Propuesta de valor.
3. Beneficios.
4. Funcionamiento del servicio.
5. Planes disponibles.
6. Preguntas frecuentes.
7. Llamada a la acción.

En la aplicación web, el contenido se organiza mediante módulos como:

- Dashboard.
- Equipos.
- Solicitudes de soporte.
- Técnicos.
- Cotizaciones.
- Historial.
- Suscripción.
- Perfil.

### 4.2.2. Labeling Systems

Las etiquetas utilizadas buscan ser breves y fáciles de comprender.

Algunas de las etiquetas principales son:

- Inicio.
- Beneficios.
- Cómo funciona.
- Planes.
- Contacto.
- Mis equipos.
- Solicitudes.
- Técnicos.
- Cotizaciones.
- Historial.
- Suscripción.
- Perfil.

Para representar el estado de una solicitud se utilizan etiquetas como:

- Registrada.
- Asignada.
- En diagnóstico.
- Esperando aprobación.
- En atención.
- Resuelta.
- Cerrada.
- Cancelada.


### 4.2.3. SEO Tags and Meta Tags

La Landing Page utiliza etiquetas HTML orientadas a mejorar su identificación en motores de búsqueda y dispositivos.

Ejemplo:

```html
<title>CompuCare | Soporte técnico empresarial</title>

<meta
  name="description"
  content="CompuCare permite gestionar el mantenimiento y soporte técnico de computadoras empresariales."
>

<meta
  name="keywords"
  content="soporte técnico, mantenimiento de computadoras, soporte empresarial, CompuCare, UniLink"
>

<meta
  name="viewport"
  content="width=device-width, initial-scale=1.0"
>
```

### 4.2.4. Searching Systems
El sistema de búsqueda permite localizar información dentro de módulos que contienen varios registros.

Los principales criterios considerados son:

- Código de solicitud.
- Nombre o código del equipo.
- Estado de la solicitud.
- Técnico asignado.
- Fecha.
- Tipo de problema.

Cuando no existen coincidencias, el sistema informa al usuario y permite modificar los criterios utilizados.

### 4.2.5. Navigation Systems

La Landing Page utiliza una barra de navegación superior mediante la cual el usuario puede desplazarse entre las principales secciones.

La aplicación web utiliza una navegación lateral para acceder a los principales módulos.

En dispositivos móviles, esta navegación se adapta a un menú compacto.

También se utilizan botones de retorno y enlaces contextuales para facilitar el desplazamiento entre las diferentes pantallas.
## 4.3. Landing Page UI Design

La Landing Page de CompuCare tiene como objetivo presentar claramente la propuesta de valor del servicio y permitir que potenciales clientes conozcan sus principales características, beneficios y planes de suscripción.

La estructura visual busca guiar al usuario desde la presentación inicial del producto hasta una llamada a la acción, manteniendo una navegación simple y una jerarquía clara de información.
### 4.3.1. Landing Page Wireframe

El wireframe define la estructura inicial de la Landing Page antes de aplicar colores, imágenes y elementos visuales finales.

La estructura considera las siguientes secciones:

- Header con navegación principal.
- Hero Section con propuesta de valor.
- Beneficios principales.
- Explicación de cómo funciona el servicio.
- Planes disponibles.
- Preguntas frecuentes.
- Call to Action.
- Footer.

A continuación, se presenta el wireframe de escritorio elaborado para CompuCare.

![CompuCare Landing Page Wireframe](assets/CompuCare_Wireframe_Escritorio.svg)
### 4.3.2. Landing Page Mock-up

El mock-up representa la versión de alta fidelidad de la Landing Page de CompuCare.

En este diseño se aplican los colores, tipografía, botones, tarjetas y demás elementos visuales definidos en las Style Guidelines.

El mock-up permite visualizar la apariencia final de la página antes de iniciar su implementación.

![CompuCare Landing Page Mock-up](assets/CompuCare_Landing.svg)
**Landing Page desplegada:**  
https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/
## 4.4. Web Applications UX/UI Design

El diseño UX/UI de la aplicación web de CompuCare busca simplificar la gestión del soporte técnico y permitir que cada usuario encuentre rápidamente las funcionalidades relacionadas con su rol.

La interfaz prioriza la claridad de la información, la visibilidad de las acciones principales y la comprensión del estado de cada solicitud de soporte.
### 4.4.1. Web Applications Wireframes

Los wireframes de la aplicación web representan las principales pantallas y permiten definir la distribución de los elementos antes de desarrollar la versión visual definitiva.

Las principales vistas consideradas son:

- Inicio de sesión.
- Dashboard.
- Registro de equipos.
- Lista de equipos.
- Registro de solicitud de soporte.
- Seguimiento de solicitudes.
- Información del técnico.
- Cotizaciones.
- Historial de atención.
- Perfil del usuario.

Estos wireframes permiten validar la disposición de botones, formularios, tarjetas y elementos de navegación antes de aplicar el diseño visual definitivo.
### Dashboard Wireframe

![CompuCare Dashboard Wireframe](assets/04_panel_wireframe.svg)

### Support Requests Wireframe

![CompuCare Support Requests Wireframe](assets/05_solicitudes_wireframe.svg)

### New Support Request Wireframe

![CompuCare New Support Request Wireframe](assets/06_nueva_wireframe.svg)

### Support Request Detail Wireframe

![CompuCare Support Request Detail Wireframe](assets/07_detalle_wireframe.svg)
### 4.4.2. Web Applications Wireflow Diagrams

Los Wireflow Diagrams representan la relación entre las diferentes pantallas y las acciones que realiza el usuario para completar una tarea.

Uno de los principales flujos corresponde al registro de una solicitud de soporte:

**Dashboard → Mis equipos → Seleccionar equipo → Solicitar soporte → Describir problema → Confirmar solicitud → Seguimiento.**

También se considera el flujo de revisión de una atención:

**Solicitudes → Seleccionar solicitud → Revisar estado → Ver técnico asignado → Revisar diagnóstico → Finalizar atención.**

Estos diagramas permiten identificar la secuencia de navegación y detectar posibles puntos de confusión antes de la implementación.
#### Responsible User Wireflow

![CompuCare Responsible User Wireflow](assets/wireflow_responsable.svg)

#### Employee Wireflow

![CompuCare Employee Wireflow](assets/wireflow_empleado.svg)

#### Technician Wireflow

![CompuCare Technician Wireflow](assets/wireflow_tecnico.svg)

#### Administrator Wireflow

![CompuCare Administrator Wireflow](assets/wireflow_administrador.svg)

### 4.4.3. Web Applications Mock-ups

Los mock-ups muestran las pantallas de CompuCare en alta fidelidad e incorporan los elementos definidos en las Style Guidelines.

Estos diseños permiten visualizar cómo será la experiencia final antes de iniciar la implementación de la aplicación web.

Los mock-ups mantienen una estructura consistente en navegación, tipografía, botones, formularios, tarjetas y estados visuales.
#### Dashboard Mock-up

![CompuCare Dashboard Mock-up](assets/04_panel_mockup.svg)

#### Support Requests Mock-up

![CompuCare Support Requests Mock-up](assets/05_solicitudes_mockup.svg)

#### New Support Request Mock-up

![CompuCare New Support Request Mock-up](assets/06_nueva_mockup.svg)

#### Support Request Detail Mock-up

![CompuCare Support Request Detail Mock-up](assets/07_detalle_mockup.svg)
### 4.4.4. Web Applications User Flow Diagrams

Los User Flow Diagrams representan las decisiones que debe realizar el usuario para completar diferentes objetivos dentro de la plataforma.

Para solicitar soporte se considera el siguiente flujo:

**Inicio → Seleccionar equipo → Registrar problema → Validar información → Enviar solicitud → Confirmación → Seguimiento.**

Si la información ingresada es incorrecta o incompleta, el usuario permanece en el formulario hasta corregirla.

Otro flujo importante corresponde a la revisión de una solicitud:

**Inicio → Solicitudes → Seleccionar solicitud → Revisar estado → Revisar técnico asignado → Consultar diagnóstico → Finalizar proceso.**

Estos flujos ayudan a definir la lógica de navegación y las posibles decisiones del usuario.
#### Responsible User Flow

![CompuCare Responsible User Flow](assets/userflow_responsable.svg)

#### Employee User Flow

![CompuCare Employee User Flow](assets/userflow_empleado.svg)

#### Technician User Flow

![CompuCare Technician User Flow](assets/userflow_tecnico.svg)

#### Administrator User Flow

![CompuCare Administrator User Flow](assets/userflow_administrador.svg)
## 4.5. Web Applications Prototyping

El prototipo de CompuCare fue desarrollado a partir de los wireframes y mock-ups elaborados previamente.

Su objetivo es representar de manera interactiva la navegación entre las principales pantallas de la aplicación antes de iniciar su implementación funcional.

El prototipo permite validar aspectos como:

- Comprensión de la navegación.
- Distribución de la información.
- Visibilidad de las acciones principales.
- Secuencia de los formularios.
- Comprensión de los estados de las solicitudes.
- Acceso a las funcionalidades principales según el rol del usuario.

Entre los principales flujos representados se encuentran el registro de equipos, creación de solicitudes de soporte, seguimiento de atenciones, revisión de técnicos asignados y consulta de cotizaciones.

La validación del prototipo permite detectar problemas de navegación o usabilidad antes de iniciar el desarrollo de la aplicación web.
**Web Application desplegada:**  
https://white-hill-0d2509f1e.6.azurestaticapps.net

## 4.6. Domain-Driven Software Architecture

**Documento de referencia DDD:** [Mapa de contextos, agregados, capas y pruebas de aceptación](docs/ddd-architecture.md). Este documento distingue la arquitectura planeada del código actualmente implementado.

La arquitectura de CompuCare se organiza tomando como referencia los principios de Domain-Driven Design (DDD).

Este enfoque permite separar las responsabilidades del sistema según los principales procesos de negocio y facilita la organización de las funcionalidades de la plataforma.

Los principales dominios identificados son:

- Gestión de usuarios.
- Gestión de empresas.
- Gestión de equipos.
- Gestión de solicitudes de soporte.
- Gestión de técnicos.
- Gestión de suscripciones.
- Gestión de cotizaciones.
- Gestión del historial de atenciones.

Cada dominio agrupa las entidades, reglas y operaciones relacionadas con una responsabilidad específica del sistema.

### Clasificación estratégica de los Bounded Contexts

Siguiendo las observaciones de la revisión docente, el diseño se presenta en este orden: **Core → Supporting → Generic**. La clasificación se basa en el valor diferencial del servicio de soporte por suscripción, no en la numeración de los BC.

| Tipo | Bounded Context | Fundamentación |
| :--- | :--- | :--- |
| **Core Domain** | **BC04 — Service Requests** | Resuelve la atención de fallas, desde el ticket hasta la intervención técnica. |
| **Core Domain** | **BC03 — Subscriptions and Coverage** | Relaciona la atención con horas, coberturas y beneficios contratados. |
| **Supporting Domain** | **BC02 — Companies and Equipment** | Aporta el inventario de activos y el contexto empresarial necesario. |
| **Supporting Domain** | **BC05 — Quotations and Payments** | Gestiona excepciones comerciales y los pagos con tarjeta de prueba en la pasarela Stripe (modo test). |
| **Generic Domain** | **BC01 — Identity and Access** | Proporciona los mecanismos transversales de acceso y roles. |
| **Generic Domain** | **Notifications** | Registra los avisos internos que consultan los usuarios: ticket asignado al técnico, alerta del 80 % de horas y cotización emitida o aprobada. |

### 4.6.1. Design-Level Event Storming

El **Design-Level EventStorming** profundiza en el comportamiento de los procesos clave. Se identifican actores, comandos, agregados responsables de las invariantes de negocio, eventos de dominio, políticas y modelos de consulta. Para respetar el orden DDD se presenta primero el proceso central de atención, después el ciclo de suscripción y finalmente las cotizaciones de soporte.

**Convención del modelo:** un *comando* solicita una acción; un *agregado* aplica las reglas; un *evento* registra el hecho ocurrido; una *política* determina una consecuencia; un *read model* permite consultar el estado sin modificarlo.

| Contexto | Actor | Comando | Agregado | Evento resultante | Restricción o consecuencia |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BC04 Core** | Empleado | Registrar falla | Ticket | Ticket registrado | Equipo asignado al empleado |
| **BC04 Core** | Administrador UniLink | Asignar técnico | Ticket | Técnico asignado | Ticket pendiente y técnico válido |
| **BC04 Core** | Técnico | Iniciar diagnóstico | Ticket | Diagnóstico iniciado | Técnico asignado al ticket |
| **BC04 Core** | Técnico | Registrar atención | Ticket | Ticket atendido | Diagnóstico, trabajo y horas positivas |
| **BC03 Core** | Responsable empresarial | Contratar plan | Suscripción | Suscripción activada | Plan existente |
| **BC03 Core** | Servicio de soporte | Registrar horas | Suscripción | Horas de cobertura consumidas | Cálculo de consumo y alerta al 80 % |
| **BC02 Supporting** | Responsable empresarial | Registrar ubicación | Empresa | Ubicación registrada | Nombre de sede único dentro de la empresa |
| **BC02 Supporting** | Responsable empresarial | Registrar equipo | Equipo | Equipo registrado | Número de serie único y ubicación de la misma empresa |
| **BC02 Supporting** | Responsable empresarial | Asignar equipo a empleado | Equipo | Equipo asignado | Empleado y equipo de la misma empresa; se guarda en el historial |
| **BC02 Supporting** | Responsable empresarial | Cambiar ubicación | Equipo | Ubicación del equipo actualizada | La nueva ubicación pertenece a la empresa |
| **BC05 Supporting** | Técnico | Generar cotización | Cotización | Cotización emitida | Técnico vinculado al ticket |
| **BC05 Supporting** | Responsable empresarial | Aprobar o rechazar | Cotización | Cotización resuelta | Debe pertenecer a su empresa |

#### Core — Flujo de solicitudes de soporte (BC04)

```mermaid
flowchart LR
    E["Empleado"] --> C1["Comando: reportar falla"]
    C1 --> A1["Agregado: Ticket"]
    A1 --> V1(["Ticket registrado"])
    V1 --> C2["Comando: asignar técnico"]
    C2 --> A1
    A1 --> V2(["Técnico asignado"])
    V2 --> C3["Comando: iniciar diagnóstico"]
    C3 --> A1
    A1 --> V3(["Diagnóstico iniciado"])
    V3 --> C4["Comando: registrar atención"]
    C4 --> A1
    A1 --> V4(["Atención registrada"])
    V4 --> R["Modelo de lectura: estado e historial"]
```

**Reglas del agregado:** un ticket cancelado no recibe nuevas asignaciones; el empleado solo puede reportar un equipo que tiene asignado; el técnico solo actúa sobre sus asignaciones; y un ticket con una cotización pendiente o rechazada no puede cerrarse. La RESTful API aplica estas reglas en `ServiceRequest` y responde `409 Conflict` cuando se incumplen.

![CompuCare Support Attention Event Storming](assets/eventstorm_atencion.svg)

#### Core — Alta y renovación de suscripción (BC03)

La empresa selecciona un plan, se activa la suscripción y se asigna la cobertura mensual. El consumo de horas y los mantenimientos agendados se muestran en el Dashboard de la empresa. El cobro del plan y de cada renovación se realiza con tarjetas de prueba en la pasarela Stripe (modo test).

![CompuCare Company Registration Event Storming](assets/eventstorm_alta.svg)

#### Supporting — Inventario de equipos y ubicaciones (BC02)

El responsable empresarial registra las sedes de la empresa y los equipos que tendrán cobertura, y asigna cada equipo al empleado que lo utiliza. Cada asignación queda en el historial del equipo, y su estado (operativo o en atención) se deriva de los tickets abiertos en BC04, por lo que BC02 no modifica tickets: solo los consulta.

```mermaid
flowchart LR
    R["Responsable empresarial"] --> C1["Comando: registrar ubicación"]
    C1 --> A1["Agregado: Empresa"]
    A1 --> V1(["Ubicación registrada"])
    V1 --> C2["Comando: registrar equipo"]
    C2 --> A2["Agregado: Equipo"]
    A2 --> V2(["Equipo registrado"])
    V2 --> C3["Comando: asignar equipo a empleado"]
    C3 --> A2
    A2 --> V3(["Equipo asignado"])
    V3 --> P1["Política: registrar la asignación en el historial"]
    V3 --> E["Empleado puede reportar fallas del equipo (BC04)"]
    A2 --> RM["Modelo de lectura: inventario, historial y estado por tickets abiertos"]
```

**Reglas del agregado:** no se puede asignar un equipo a un empleado de otra empresa; un equipo no puede registrarse con un número de serie ya existente; la ubicación de un equipo debe pertenecer a la misma empresa; el estado del equipo no se edita a mano, se obtiene de sus tickets abiertos.

#### Supporting — Cotización de servicio adicional (BC05)

El técnico registra una cotización vinculada al ticket. El responsable empresarial puede aprobarla o rechazarla, y paga la cotización aprobada con una tarjeta de prueba en la pasarela Stripe (modo test). El ticket solo puede cerrarse cuando su cotización está aprobada o pagada.

![CompuCare Additional Service Event Storming](assets/eventstorm_adicional.svg)

El modelo parte del *Big Picture EventStorming* de la sección 2.4 y se contrastó con el código de la RESTful API: cada agregado, comando y regla de esta sección existe en `compucare-platform`.

### 4.6.2. Software Architecture Context Diagram

El diagrama de contexto (C4, nivel 1) muestra a CompuCare como el sistema central, rodeado de las personas que lo usan y de los sistemas externos con los que se integra.

- **Visitante:** conoce el servicio y los planes en la Landing Page.
- **Administrator / Company Manager:** registra la empresa, contrata y renueva el plan, gestiona sedes, equipos y empleados, y aprueba, rechaza o paga cotizaciones.
- **Employee:** reporta fallas de los equipos que tiene asignados y sigue el estado de sus tickets.
- **Technician:** diagnostica y resuelve los tickets que tiene asignados y emite cotizaciones.
- **System Administrator (UniLink):** asigna técnicos y supervisa todos los tickets y cotizaciones.
- **Stripe (modo test):** pasarela de pagos externa para el cobro de planes, renovaciones y cotizaciones con tarjetas de prueba.
- **Servidor de correo SMTP:** envía las contraseñas temporales y los correos de recuperación de acceso.

![CompuCare System Context Diagram](assets/c4_contexto.svg)

### 4.6.3. Software Architecture Container Diagrams

El diagrama de contenedores (C4, nivel 2) presenta las unidades de despliegue independientes de CompuCare y cómo se comunican. La Landing Page se publica por separado y sus llamados a la acción llevan al registro y al login de la Web Application. La Web Application y la RESTful API se organizan por los mismos *Bounded Contexts*, de modo que cada módulo del frontend consume los endpoints de su contexto en la API.

| Contenedor o sistema | Tecnología | Responsabilidad | Despliegue |
| :--- | :--- | :--- | :--- |
| Landing Page | HTML5, CSS3, JavaScript | Información del servicio, planes, video About-the-Product y enlaces de acceso | [GitHub Pages](https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/) (`compucare-website`) |
| Web Application | Vue 3, Vite, JavaScript, Pinia, PrimeVue | Módulos `iam`, `equipment`, `subscriptions`, `service-requests` y `quotations`, uno por *Bounded Context*, más `shared` | [Azure Static Web Apps](https://white-hill-0d2509f1e.6.azurestaticapps.net) (`compucare-webapp`) |
| RESTful API | ASP.NET Core 10, C# 14, EF Core | Seis *Bounded Contexts* (BC01 a BC05 y Notifications) más el núcleo compartido `Shared` | [Azure App Service](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1) (`compucare-platform`) |
| Base de datos | MySQL mediante EF Core | Persistencia de los agregados de cada *Bounded Context* | Azure; la cadena de conexión se inyecta por variable de entorno |
| Pasarela de pagos Stripe | Stripe.js y API de PaymentIntents en modo test | Cobro de planes, renovaciones y cotizaciones con tarjetas de prueba | Servicio externo; llaves `pk_test_` / `sk_test_`, sin almacenar datos de tarjeta |
| Servidor de correo SMTP | SMTP (`System.Net.Mail`) | Contraseñas temporales y recuperación de acceso | Servicio externo usado por `EmailService` en BC01 |

La Web Application se comunica con la RESTful API por HTTPS con JSON y un token JWT; el navegador nunca accede a la base de datos. Stripe.js crea en el navegador el PaymentMethod de prueba y la API confirma el cobro con la llave secreta de prueba.

![CompuCare Container Diagram](assets/c4_contenedores.svg)

### 4.6.4. Software Architecture Components Diagrams

Los diagramas de componentes (C4, nivel 3) descomponen cada contenedor. En la RESTful API se presenta un diagrama por *Bounded Context*, en orden **Core → Supporting → Generic**. Todos siguen las mismas capas DDD del repositorio `compucare-platform`:

- **Interfaces:** controladores REST y la fachada ACL (`I…ContextFacade`) que el contexto expone a los demás.
- **Application:** servicios de comandos y de consultas, y los servicios de salida (`External…Service`) que consumen la fachada de otro contexto.
- **Domain:** agregados, entidades y contratos de repositorio.
- **Infrastructure:** repositorios EF Core y adaptadores de servicios externos (JWT, BCrypt, SMTP, Stripe).

Los contextos solo se comunican por sus fachadas ACL y guardan las referencias a otros contextos como identificadores, nunca como objetos. `Shared` aporta el `AppDbContext`, la Unidad de Trabajo, los comportamientos del mediador y el manejador global de errores.

#### RESTful API — BC04 Service Requests (Core)

![CompuCare BC04 Service Requests Components Diagram](assets/c4_componentes_operacion.svg)

#### RESTful API — BC03 Subscriptions and Coverage (Core)

![CompuCare BC03 Subscriptions and Coverage Components Diagram](assets/c4_componentes_suscripcion.svg)

#### RESTful API — BC02 Companies and Equipment (Supporting)

![CompuCare BC02 Companies and Equipment Components Diagram](assets/c4_componentes_companies.svg)

#### RESTful API — BC05 Quotations and Payments (Supporting)

![CompuCare BC05 Quotations and Payments Components Diagram](assets/c4_componentes_quotations.svg)

#### RESTful API — BC01 Identity and Access (Generic)

![CompuCare BC01 Identity and Access Components Diagram](assets/c4_componentes_iam.svg)

#### RESTful API — Notifications (Generic)

![CompuCare Notifications Components Diagram](assets/c4_componentes_notifications.svg)

#### Web Application

El frontend tiene un módulo por *Bounded Context* con las capas `presentation` (vistas y rutas), `application` (stores de Pinia) e `infrastructure` (clientes de la API sobre `BaseApi`). Vue Router aplica guardas por rol y el módulo `quotations` carga Stripe.js para crear el PaymentMethod de prueba.

![CompuCare Web Application Components Diagram](assets/c4_componentes_webapp.svg)

#### Landing Page

El sitio estático separa el contenido (HTML y CSS responsive) de la interacción (cambio de idioma ES/EN con atributos ARIA y llamados a la acción hacia la Web Application). El video About-the-Product se incrusta desde YouTube.

![CompuCare Landing Page Components Diagram](assets/c4_componentes_landing.svg)

## 4.7. Software Object-Oriented Design
El diseño orientado a objetos de CompuCare representa las principales entidades del dominio y las relaciones existentes entre ellas.

Este enfoque permite organizar la lógica del sistema mediante clases con responsabilidades claramente definidas, facilitando el mantenimiento, reutilización y extensión del software.

Las principales entidades identificadas están relacionadas con usuarios, empresas, equipos, solicitudes de soporte, técnicos, suscripciones, planes, cotizaciones e historial de servicios.

### 4.7.1. Class Diagrams

Los diagramas de clases reflejan el modelo de dominio **implementado** en la RESTful API (`compucare-platform`, ASP.NET Core). Cada contexto muestra sus **raíces de agregado**, sus **entidades internas** (composición, rombo relleno), sus **enumeraciones** y las referencias a otros contextos, que se guardan solo como identificadores (`int`) y nunca como asociaciones directas. Los identificadores de cada agregado son *value objects* tipados (`ServiceRequestId`, `QuotationId`, etc.). Se presentan en orden estratégico DDD: Core → Supporting → Generic.

#### BC04 Service Requests (Core)

```mermaid
classDiagram
direction LR
class ServiceRequest {
  <<Aggregate Root>>
  +ServiceRequestId Id
  +int CompanyId
  +int EquipmentId
  +int RequesterId
  +int? TechnicianId
  +string Category
  +string Description
  +string Diagnosis
  +string WorkDone
  +decimal WorkHours
  +bool Paused
  +EServiceRequestStatus Status
  +bool IsOpen
  +bool AcceptsQuotations
  +AssignTo(int technicianId)
  +StartDiagnosis(int technicianId)
  +Resolve(int technicianId, decimal hours, bool hasUnresolvedQuotations, string diagnosis, string workDone)
  +Cancel(int requesterId)
  +SetPaused(bool paused)
}
class TimelineEntry {
  <<Entity>>
  +int Id
  +EServiceRequestStatus Status
  +DateTime At
}
class EServiceRequestStatus {
  <<enumeration>>
  PendingAssignment
  Assigned
  InDiagnosis
  Resolved
  Cancelled
}
ServiceRequest "1" *-- "1..*" TimelineEntry : registra
ServiceRequest ..> EServiceRequestStatus : estado
```

`ServiceRequest` protege las transiciones de estado: solo el técnico asignado puede iniciar el diagnóstico o resolver la solicitud, y no puede resolverla mientras exista una cotización pendiente o rechazada.

#### BC03 Subscriptions and Coverage (Core)

```mermaid
classDiagram
direction LR
class Plan {
  <<Aggregate Root>>
  +PlanId Id
  +string Code
  +string Name
  +decimal Price
  +decimal Hours
  +int PreventiveVisits
}
class Subscription {
  <<Aggregate Root>>
  +SubscriptionId Id
  +int CompanyId
  +PlanId PlanId
  +string PlanName
  +decimal MonthlyHours
  +decimal UsedHours
  +int PreventiveTotal
  +int PreventiveUsed
  +DateTime StartedAt
  +DateTime RenewsAt
  +string Status
  +decimal AvailableHours
  +decimal PercentUsed
  +bool IsExpired
  +Renew(Plan plan)
  +Consume(int serviceRequestId, decimal hours) bool
  +BookPreventive()
}
class CoverageConsumption {
  <<Entity>>
  +int Id
  +int ServiceRequestId
  +DateTime PeriodStartedAt
  +decimal Hours
}
class MaintenanceVisit {
  <<Aggregate Root>>
  +MaintenanceVisitId Id
  +int CompanyId
  +SubscriptionId SubscriptionId
  +string Date
  +string Time
  +List~int~ EquipmentIds
  +string Status
  +Includes(int equipmentId) bool
}
Subscription "1" *-- "0..*" CoverageConsumption : descuenta
Subscription "0..*" --> "1" Plan : contrata
MaintenanceVisit "0..*" --> "1" Subscription : consume visita
```

El descuento de horas es idempotente: `CoverageConsumption` es único por solicitud y periodo, de modo que una misma atención no se descuenta dos veces.

#### BC02 Companies and Equipment (Supporting)

```mermaid
classDiagram
direction LR
class Company {
  <<Aggregate Root>>
  +CompanyId Id
  +string Name
  +string TaxId
}
class Location {
  <<Aggregate Root>>
  +LocationId Id
  +int CompanyId
  +string Name
  +string Desk
  +bool Active
  +Rename(string name, string desk)
  +SetActive(bool active)
}
class Equipment {
  <<Aggregate Root>>
  +EquipmentId Id
  +int CompanyId
  +string Code
  +string Name
  +string SerialNumber
  +string Type
  +int? LocationId
  +int? AssignedEmployeeId
  +AssignTo(int employeeId, bool employeeBelongsToCompany)
  +Unassign()
  +IsAssignedTo(int employeeId) bool
}
class EquipmentAssignment {
  <<Entity>>
  +int Id
  +int? EmployeeId
  +DateTime AssignedAt
}
class EEquipmentStatus {
  <<enumeration>>
  Operational
  InRepair
}
Equipment "1" *-- "0..*" EquipmentAssignment : historial de asignaciones
Equipment "0..*" --> "0..1" Location : ubicado en
Company "1" <-- "0..*" Equipment : companyId
Company "1" <-- "0..*" Location : companyId
Equipment ..> EEquipmentStatus : estado calculado
```

Toda asignación de equipo comprueba que el empleado pertenezca a la misma empresa que el equipo. El estado del equipo se calcula a partir de sus solicitudes abiertas.

#### BC05 Quotations and Payments (Supporting)

```mermaid
classDiagram
direction LR
class Quotation {
  <<Aggregate Root>>
  +QuotationId Id
  +int ServiceRequestId
  +int CompanyId
  +int TechnicianId
  +decimal Total
  +EQuotationStatus Status
  +DateTime? PaidAt
  +string? Receipt
  +bool IsUnresolved
  +bool AcceptsPayment
  +Approve()
  +Reject()
  +RecordPayment(string chargeId)
}
class QuotationLine {
  <<Entity>>
  +int Id
  +string Description
  +decimal Cost
}
class EQuotationStatus {
  <<enumeration>>
  Pending
  Approved
  Rejected
  PaidSimulated
  Paid
}
class IPaymentGateway {
  <<interface>>
  +ChargeAsync(PaymentChargeRequest request) PaymentOutcome
}
class StripePaymentGateway {
  <<Infrastructure>>
  -StripeSettings settings
  +ChargeAsync(PaymentChargeRequest request) PaymentOutcome
}
class PaymentOutcome {
  <<Value Object>>
  +EPaymentOutcomeStatus Status
  +string? ChargeId
  +string? DeclineCode
}
Quotation "1" *-- "1..50" QuotationLine : contiene
Quotation ..> EQuotationStatus : estado
IPaymentGateway <|.. StripePaymentGateway : implementa
IPaymentGateway ..> PaymentOutcome : retorna
```

Los pagos se cobran en la pasarela **Stripe en modo test**: `StripePaymentGateway` solo acepta llaves de prueba `sk_test_`, confirma un PaymentIntent y la cotización guarda como comprobante su identificador (`pi_...`). `PaidSimulated` se conserva solo para las cotizaciones pagadas antes de la pasarela; ambos estados se muestran como `PAID`. El mismo puerto `IPaymentGateway` cobra los planes de BC03 mediante la fachada del contexto.

#### BC01 Identity and Access (Generic)

```mermaid
classDiagram
direction LR
class User {
  <<Aggregate Root>>
  +UserId Id
  +int? CompanyId
  +string Name
  +string Email
  -string PasswordHash
  +string Role
  +string Phone
  +string Position
  +bool Active
  +UpdateProfile(string name, string? phone)
  +UpdatePasswordHash(string passwordHash)
}
class PasswordResetToken {
  <<Aggregate Root>>
  +PasswordResetTokenId Id
  +int UserId
  -string TokenHash
  +DateTime ExpiresAt
  +DateTime? UsedAt
  +bool IsUsable
  +Consume()
}
class UserRoles {
  <<enumeration>>
  sysadmin
  technician
  admin
  company_manager
  employee
}
User "1" <-- "0..*" PasswordResetToken : userId
User ..> UserRoles : rol
```

El hash de contraseñas (BCrypt) y la emisión de tokens JWT son servicios de infraestructura (`HashingService`, `TokenService`), no operaciones de la entidad.

## 4.8. Database Design

El diseño de la base de datos de CompuCare corresponde al esquema **MySQL** que genera la migración `InitialCreate` de Entity Framework Core en la RESTful API. Cada *Bounded Context* es dueño de sus tablas; las entidades internas de un agregado se guardan en tablas propias con clave foránea hacia su raíz.

**Notación.** Los diagramas usan la notación de *pata de gallo* (crow's foot) de Mermaid:

| Símbolo | Cardinalidad |
| :---: | :--- |
| `\|\|` | exactamente uno |
| `o\|` | cero o uno |
| `\|{` | uno o muchos |
| `o{` | cero o muchos |

Las líneas continuas son **relaciones identificadoras** con clave foránea física (entidad interna del agregado). Las líneas punteadas son **referencias entre agregados o contextos**: se guardan como columna `*_id` indexada, sin restricción de clave foránea, para no acoplar los *Bounded Contexts*. `PK` es clave primaria, `FK` clave foránea y `UK` clave única.

### Diagrama integrado del modelo relacional

Para facilitar la lectura, el diagrama integrado muestra solo las claves de cada tabla; los diagramas por contexto de la sección 4.8.1 detallan todas las columnas.

```mermaid
erDiagram
    companies ||..o{ users : "emplea"
    companies ||..o{ locations : "tiene"
    companies ||..o{ equipment : "posee"
    locations |o..o{ equipment : "ubica"
    users |o..o{ equipment : "es responsable de"
    equipment ||--o{ equipment_assignments : "registra"
    users ||..o{ password_reset_tokens : "solicita"
    users ||..o{ notifications : "recibe"
    plans ||..o{ subscriptions : "define"
    companies ||..o| subscriptions : "contrata"
    subscriptions ||--o{ coverage_consumptions : "descuenta"
    subscriptions ||..o{ maintenance_visits : "cubre"
    companies ||..o{ service_requests : "recibe"
    equipment ||..o{ service_requests : "afectado en"
    users ||..o{ service_requests : "reporta"
    users |o..o{ service_requests : "atiende (técnico)"
    service_requests ||--|{ timeline_entries : "registra"
    service_requests ||..o{ coverage_consumptions : "consume"
    service_requests ||..o{ quotations : "genera"
    users ||..o{ quotations : "emite (técnico)"
    quotations ||--|{ quotation_lines : "contiene"

    companies {
        int id PK
        string tax_id UK "RUC, 11 dígitos"
    }
    users {
        int id PK
        int company_id FK "nulo para personal UniLink"
        string email UK
    }
    password_reset_tokens {
        int id PK
        int user_id FK
        string token_hash UK
    }
    notifications {
        int id PK
        int user_id FK
    }
    locations {
        int id PK
        int company_id FK
    }
    equipment {
        int id PK
        int company_id FK
        string code UK
        string serial_number "UK con company_id"
        int location_id FK
        int assigned_employee_id FK
    }
    equipment_assignments {
        int id PK
        int equipment_id FK
    }
    plans {
        int id PK
        string code UK
    }
    subscriptions {
        int id PK
        int company_id UK
        int plan_id FK
    }
    coverage_consumptions {
        int id PK
        int subscription_id FK
        int service_request_id "UK con periodo"
    }
    maintenance_visits {
        int id PK
        int company_id FK
        int subscription_id FK
    }
    service_requests {
        int id PK
        int company_id FK
        int equipment_id FK
        int requester_id FK
        int technician_id FK
    }
    timeline_entries {
        int id PK
        int service_request_id FK
    }
    quotations {
        int id PK
        int service_request_id FK
        int company_id FK
        int technician_id FK
    }
    quotation_lines {
        int id PK
        int quotation_id FK
    }
```

Las relaciones punteadas que cruzan contextos se resuelven en la capa de aplicación mediante las fachadas ACL (`IIamContextFacade`, `ICompaniesContextFacade`, `ISubscriptionsContextFacade`, `IServiceRequestsContextFacade`, `IQuotationsContextFacade`).

### 4.8.1. Database Diagrams

Los diagramas por *Bounded Context* muestran las tablas que pertenecen a cada contexto y las referencias hacia otros contextos. Se presentan en orden estratégico DDD: Core → Supporting → Generic.

#### Service Requests Database (BC04)

Una solicitud pertenece a un equipo y a la empresa que la reporta; su línea de tiempo registra cada cambio de estado.

```mermaid
erDiagram
    service_requests ||--|{ timeline_entries : "registra"

    service_requests {
        int id PK
        int company_id FK
        int equipment_id FK
        int requester_id FK
        int technician_id FK
        string category
        string description
        string status
        bool paused
        string diagnosis
        string work_done
        decimal work_hours
        datetime created_at
    }
    timeline_entries {
        int id PK
        int service_request_id FK
        string status
        datetime at
    }
```

#### Subscriptions and Coverage Database (BC03)

Cada empresa tiene como máximo una suscripción (`company_id` único). El consumo de horas se registra una sola vez por solicitud y periodo.

```mermaid
erDiagram
    plans ||..o{ subscriptions : "define"
    subscriptions ||--o{ coverage_consumptions : "descuenta"
    subscriptions ||..o{ maintenance_visits : "cubre"

    plans {
        int id PK
        string code UK
        string name
        decimal price
        decimal hours
        int preventive_visits
    }
    subscriptions {
        int id PK
        int company_id UK
        int plan_id FK
        string plan_name
        decimal monthly_hours
        decimal used_hours
        int preventive_total
        int preventive_used
        datetime started_at
        datetime renews_at
        string status
        string version "control de concurrencia"
    }
    coverage_consumptions {
        int id PK
        int subscription_id FK
        int service_request_id "UK con periodo"
        datetime period_started_at
        decimal hours
    }
    maintenance_visits {
        int id PK
        int company_id FK
        int subscription_id FK
        string date
        string time
        string equipment_ids "JSON"
        string status
    }
```

#### Companies and Equipment Database (BC02)

El número de serie es único dentro de cada empresa y el código del equipo es único en toda la plataforma.

```mermaid
erDiagram
    companies ||..o{ locations : "tiene"
    companies ||..o{ equipment : "posee"
    locations |o..o{ equipment : "ubica"
    equipment ||--o{ equipment_assignments : "registra"

    companies {
        int id PK
        string name
        string tax_id UK "RUC, 11 dígitos"
    }
    locations {
        int id PK
        int company_id FK
        string name
        string desk
        bool active
    }
    equipment {
        int id PK
        int company_id FK
        string code UK
        string name
        string serial_number "UK con company_id"
        string type
        int location_id FK
        int assigned_employee_id FK
    }
    equipment_assignments {
        int id PK
        int equipment_id FK
        int employee_id
        datetime assigned_at
    }
```

#### Quotations and Payments Database (BC05)

Una cotización tiene entre 1 y 50 líneas. Al pagarse en Stripe (modo test) guarda la fecha de pago y el identificador del pago (`pi_...`); no se almacena ningún dato de tarjeta.

```mermaid
erDiagram
    quotations ||--|{ quotation_lines : "contiene"

    quotations {
        int id PK
        int service_request_id FK
        int company_id FK
        int technician_id FK
        decimal total
        string status
        datetime paid_at
        string receipt "id del pago Stripe"
        datetime created_at
    }
    quotation_lines {
        int id PK
        int quotation_id FK
        string description
        decimal cost
    }
```

#### Identity and Access Database (BC01)

El correo es único. Los tokens de recuperación se guardan como hash y caducan; las notificaciones pertenecen al contexto genérico de Notifications.

```mermaid
erDiagram
    users ||..o{ password_reset_tokens : "solicita"
    users ||..o{ notifications : "recibe"

    users {
        int id PK
        int company_id FK "nulo para personal UniLink"
        string name
        string email UK
        string password_hash
        string role
        string phone
        string position
        bool active
        datetime created_at
        datetime updated_at
    }
    password_reset_tokens {
        int id PK
        int user_id FK
        string token_hash UK
        datetime expires_at
        datetime used_at
    }
    notifications {
        int id PK
        int user_id FK
        string message
        bool read
        datetime created_at
    }
```

# Capítulo V: Product Implementation, Validation & Deployment

### 5.1. Software Configuration Management
La Gestión de Configuración de Software (SCM) comprende las prácticas utilizadas para identificar, controlar, versionar y mantener los diferentes componentes de software de **CompuCare** durante el ciclo de vida del proyecto.

#### 5.1.1. Software Development Environment Configuration
Para cubrir el ciclo de vida completo del proyecto (ideación, diseño, desarrollo, pruebas y despliegue), el equipo ha estandarizado el siguiente entorno de desarrollo:

| Herramienta / Producto | Propósito en el Ciclo de Vida del Proyecto |
| :--- | :--- |
| **UXPressia & Figma** | *UX/UI & Prototyping:* Elaboración de User Personas, Journey Maps, Wireframes y maquetas interactivas en alta fidelidad. |
| **LucidChart / PlantUML** | *Software Architecture:* Modelado visual de diagramas C4, diagramas de clases y arquitectura de base de datos. |
| **Trello / GitHub Projects** | *Agile Project Management:* Tablero Kanban para gestionar el Product Backlog, Sprints y asignación de tareas diarias. |
| **GitHub** | *Source Code Management & CI/CD:* Alojamiento de repositorios, control de versiones distribuido y automatización mediante GitHub Actions. |
| **JetBrains Rider** | *Backend Development IDE:* Entorno principal para el desarrollo del RESTful API en C#, elegido por su fuerte integración con arquitecturas limpias y DDD. |
| **Visual Studio Code** | *Frontend Development IDE:* Editor principal para la Single Page Application (SPA) con Vue.js, Vite y PrimeVue. |
| **ASP.NET Core 8 & Entity Framework** | *Backend Stack:* Framework robusto para la construcción del API y ORM para la persistencia de datos. |
| **Vue 3 (Composition API)** | *Frontend Stack:* Framework progresivo para el desarrollo de la interfaz web responsiva. |
| **Swagger UI (OpenAPI)** | *API Documentation:* Documentación automatizada e interactiva de los endpoints del backend. |

#### 5.1.2. Source Code Management

El equipo usa GitHub para el seguimiento de cambios, la revisión de aportes y la documentación de la solución. Se han verificado los siguientes repositorios de la organización UniLink:

| Producto | Repositorio | Estado observado |
| :--- | :--- | :--- |
| Landing Page | [UniLink/compucare-website](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website) | Código público disponible; versión actual v4.0.0 |
| Frontend Web Application | [UniLink/compucare-webapp](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp) | Repositorio de equipo activo; versión actual v3.0.0 |
| Project Report | [UniLink/compucare-report](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report) | Documentación del proyecto; versión actual v4.0.0 |
| RESTful API | [UniLink/compucare-platform](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform) | Repositorio de equipo activo; versión actual v2.0.0 |
| Curso de desarrollo web | [UniLink/webdev-course-unilink](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/webdev-course-unilink) | Lecciones 1 a 6; versión v1.0 |
| Historial de la Web Application (TB1 y AV2) | [UniLink/compucare-web-app-old](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old) | Repositorio anterior; conserva los commits citados en 5.2.2.4 y 5.2.3.4 |
| Historial de la RESTful API (AV2) | [UniLink/compucare-platform-old](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform-old) | Repositorio archivado; conserva los commits citados en 5.2.3.4 |

**GitFlow y convenciones:** el frontend utiliza `main`, `dev` y ramas `feature/*`; la API utiliza `main`, `develop` y una rama `feature/*` por *Bounded Context*; el informe utiliza `main`, `dev` y ramas `docs/*`. La integración debe realizarse mediante Pull Requests y revisiones de compañeros cuando corresponda. La existencia de estas ramas no demuestra por sí sola que se esté aplicando efectivamente una política de aprobación obligatoria.

- **`main`:** versión estable de referencia.
- **`dev`:** rama de integración del equipo.
- **`feature/*`:** implementación de una funcionalidad o un Bounded Context.
- **`docs/*`:** trabajo editorial del informe.
- **`release/*`:** preparación de cada versión antes de integrarla en `main` y etiquetarla.
- **`hotfix/*`:** convención reservada para correcciones urgentes sobre `main`.

Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/). Cada producto publica **una versión mayor por entrega** (v1.0.0, v2.0.0, v3.0.0, v4.0.0) como GitHub Release etiquetado; en el TB2, la Web App v3.0.0 y la RESTful API v2.0.0 incluyen la pasarela Stripe en modo test. Todos los releases los publica **Yauri Barrios, Antony**. Cada producto empieza en v1.0.0 en la entrega en que se incorpora:

| Entrega | Sprint | Landing Page | Web Application | RESTful API | Informe |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Entrega 1 – AV1 | Sprint 1 | v1.0.0 | — | — | v1.0.0 |
| Entrega 2 – TB1 | Sprint 2 | v2.0.0 | v1.0.0 | — | v2.0.0 |
| Entrega 3 – AV2 | Sprint 3 | v3.0.0 | v2.0.0 | v1.0.0 | v3.0.0 |
| Entrega 4 – TB2 | Sprint 4 | v4.0.0 | v3.0.0 | v2.0.0 | v4.0.0 |

Los releases de cada repositorio se consultan en su página de GitHub Releases: [Landing Page](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/releases), [Web Application](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/releases), [RESTful API](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/releases) e [informe](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report/releases).

#### 5.1.3. Source Code Style Guide & Conventions
Para mantener un código legible y mantenible, aplicamos convenciones estrictas:
* **C# & ASP.NET Core:** Se siguen las *C# Coding Conventions* y *Microsoft ASP.NET Core Coding Guidelines*. Uso de PascalCase para clases y métodos, camelCase para variables locales.
* **Vue.js & JavaScript/TypeScript:** Se sigue la *Vue Style Guide* y *Google JavaScript Style Guide*.
* **HTML & CSS:** Se aplican los estándares de W3C, nombres de clases descriptivos y semántica web enfocada en accesibilidad (*a11y*).

#### 5.1.4. Software Deployment Configuration
El despliegue de CompuCare se distribuye de la siguiente manera:

| Producto | Plataforma | URL pública | Publicación |
| :--- | :--- | :--- | :--- |
| Landing Page | GitHub Pages | [https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/](https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/) | Se publica desde la rama `main` del repositorio `compucare-website`. |
| Frontend Web Application | Azure Static Web Apps | [https://white-hill-0d2509f1e.6.azurestaticapps.net](https://white-hill-0d2509f1e.6.azurestaticapps.net) | GitHub Actions compila con `npm run build` y publica la carpeta `dist` en cada actualización de la rama `dev` del repositorio `compucare-webapp`. |
| RESTful API | Azure App Service | `https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/api/v1` | API ASP.NET Core 10 de `compucare-platform`, con documentación interactiva en [Scalar](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1). |
| Base de datos | MySQL | No pública | La API se conecta mediante una cadena de conexión definida como variable de entorno (`DATABASE_URL`), sin credenciales en el repositorio. |

El frontend toma la dirección de la API desde `VITE_UNILINK_API_URL` en `.env.production`, valor que Vite inserta durante la compilación.

---

### 5.2. Landing Page, Services & Applications Implementation
Esta sección evidencia el trabajo iterativo e incremental del equipo organizado mediante la metodología Scrum.

#### 5.2.1. Sprint 1
El Sprint 1 corresponde a la **Entrega 1 (AV1)** (Landing Page v1.0.0 e informe v1.0.0). Su objetivo fue la construcción y despliegue del Landing Page para iniciar la validación comercial del modelo de suscripción.

##### 5.2.1.1. Sprint Planning 1

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | Durante esta reunión, el equipo revisó el Product Backlog y priorizó las historias de usuario relacionadas a la propuesta de valor y planes de suscripción. |
| **Date** | **2026-08-22** |
| **Time** | **09:30 AM** |
| **Location** | **Reunión Presencial UPC Monterrico** |
| **Prepared By** | Miranda Romero, Sergio Luis (Team Leader) |
| **Attendees (to planning meeting)** | Okuhama Diaz, Matthew / Miranda Romero, Sergio / Yauri Barrios, Antony |
| **Sprint 0 Review Summary** | N/A (Primer sprint). Se definieron los lineamientos iniciales de la Landing Page y la configuración de repositorios. |
| **Sprint 0 Retrospective Summary** | N/A. Se establecieron acuerdos de comunicación interna y revisión de código (Pull Requests). |
| **Sprint 1 Goal** | **Nuestro enfoque** es publicar la Landing Page de CompuCare. **Creemos que aporta** una comprensión clara de nuestra propuesta de valor B2B a los administradores de pequeñas empresas. **Lo confirmaremos cuando** los visitantes puedan consultar los planes de suscripción y utilizar los formularios de contacto. |
| **Sprint 1 Velocity** | 2 Story Points |
| **Sum of Story Points** | 2 Story Points (US-04) |

##### 5.2.1.2. Aspect Leaders and Collaborators
| Team Member (Last Name, First Name) | GitHub Username | Aspect: Landing Page UI/UX Leader (L) / Collaborator (C) | Aspect: Env & Repo Setup Leader (L) / Collaborator (C) |
| :--- | :--- | :--- | :--- |
| Miranda Romero, Sergio Luis | @SergioM1r | L | C |
| Okuhama Diaz, Matthew Shinko | @okudiaz124 | C | C |
| Yauri Barrios, Antony David | @AntonyYauri | C | L |

##### 5.2.1.3. Sprint Backlog 1
| Sprint # | Sprint 1 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **User Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US-04 | Visualizar Planes | US04-T1 | Maquetar HTML5/CSS3 | Estructurar Hero Section y Tabla de Planes. | 4 | Okuhama Diaz, Matthew | Done |
| US-04 | Visualizar Planes | US04-T2 | Implementar Responsividad | Adaptar vistas a Mobile y Tablets. | 3 | Miranda Romero, Sergio | Done |
| US-04 | Visualizar Planes | US04-T3 | Publicar Landing Page | Configurar el despliegue en GitHub Pages desde la rama `main`. | 1 | Yauri Barrios, Antony | Done |

##### 5.2.1.4. Development Evidence for Sprint Review
En el Sprint 1 solo se implementó la Landing Page, en el repositorio `compucare-website`. Los commits no tienen cuerpo de mensaje; la columna indica los archivos que incorpora cada uno.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| UniLink/compucare-website | `main` | [`e558a13`](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/commit/e558a13) | Initial commit | — (crea `README.md`) | 2026-09-19 |
| UniLink/compucare-website | `main` | [`2c0a788`](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/commit/2c0a788) | Add files via upload | — (agrega `index.html` con la primera versión de la Landing Page) | 2026-09-20 |
| UniLink/compucare-website | `main` | [`17b13b9`](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/commit/17b13b9) | chore: create assets folder | — (crea `assets/`) | 2026-09-20 |
| UniLink/compucare-website | `main` | [`32c7f48`](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/commit/32c7f48) | Add files via upload | — (agrega los wireframes y mock-ups de escritorio y móvil en `assets/`) | 2026-09-20 |

##### 5.2.1.5. Execution Evidence for Sprint Review
Durante este Sprint se alcanzó el objetivo de publicar la versión inicial de la Landing Page en GitHub Pages, con la propuesta de valor y los planes de suscripción.

<p align="center">
  <img src="./assets/evidencias/s1-landing.png" alt="Landing Page de CompuCare en su versión del Sprint 1" width="820" />
</p>

<p align="center"><em>Landing Page v1.0.0 (commit <code>32c7f48</code> de <code>compucare-website</code>, 20/09/2026) en un navegador de escritorio.</em></p>

##### 5.2.1.6. Services Documentation Evidence for Sprint Review
En el Sprint 1 no se publicaron servicios web: el alcance fue la Landing Page, un sitio estático sin endpoints. La documentación OpenAPI de la RESTful API, con Scalar, se presenta desde el Sprint 3 (ver 5.2.3.6).

##### 5.2.1.7. Software Deployment Evidence for Sprint Review
El repositorio del Landing Page se publicó en **GitHub Pages** a partir de la rama `main`: cada commit integrado en esa rama vuelve a desplegar automáticamente el sitio estático.
* URL pública: [https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/](https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/)

##### 5.2.1.8. Team Collaboration Insights during Sprint
Capturas de *Insights → Contributors* de los repositorios del proyecto:

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

---

### 5.2.2. Sprint 2

El Sprint 2 corresponde a la **Entrega 2 (TB1)** (Web App v1.0.0, Landing Page v2.0.0 e informe v2.0.0). El Sprint 2 de **CompuCare**, proyecto de la startup **UniLink**, se enfocó en el desarrollo e integración de las funcionalidades principales de la aplicación web. El frontend se implementó con **Vue 3, Vite, JavaScript, Pinia, PrimeVue y Axios**, organizado por *Bounded Contexts*. Durante el periodo se incorporaron mecanismos de autenticación y autorización, vistas para distintos roles, gestión de solicitudes de soporte, asignación de técnicos, registro de intervenciones y conexión con cotizaciones.

El equipo utilizó GitHub para trabajar mediante ramas de funcionalidades, commits y *Pull Requests*, con integración de avances a `dev` y posteriormente a `main`. Las pruebas ejecutadas con una API de demostración permitieron verificar los principales flujos de solicitudes, así como detectar asuntos pendientes de integración y despliegue.

#### 5.2.2.1. Sprint Planning 2

| Campo | Descripción |
| :--- | :--- |
| **Sprint #** | Sprint 2 |
| **Sprint Planning Background** | Priorización de las historias de usuario para la aplicación web: autenticación, solicitudes de soporte, gestión de horas y coordinación de atenciones. |
| **Date** | 2026-09-05 |
| **Time** | 09:30 AM |
| **Location** | UPC Monterrico |
| **Prepared By** | Miranda Romero, Sergio Luis |
| **Attendees** | Okuhama Diaz, Matthew; Miranda Romero, Sergio; Yauri Barrios, Antony |
| **Sprint 1 Review Summary** | Revisión de la Landing Page publicada en GitHub Pages y de la configuración inicial de los repositorios. |
| **Sprint 1 Retrospective Summary** | Necesidad de fortalecer las revisiones de código y la coordinación antes de integrar cambios compartidos. |
| **Sprint 2 Goal** | **Nuestro enfoque** es entregar los módulos principales de tickets, control de acceso y panel empresarial. **Creemos que aporta** autonomía a los empleados para reportar fallas y visibilidad a los administradores sobre las atenciones. **Lo confirmaremos cuando** los usuarios puedan iniciar sesión, crear tickets, asignar técnicos y registrar intervenciones técnicas. |
| **Sprint 2 Velocity** | 104 Story Points |
| **Sum of Story Points** | 104 Story Points (las 28 historias del Sprint Backlog 2) |

#### 5.2.2.2. Aspect Leaders and Collaborators

La asignación de responsabilidades por aspectos de desarrollo, según la matriz de planificación incluida originalmente en el informe, fue la siguiente:

| Team Member (Last Name, First Name) | GitHub Username | Vue Frontend | API / Backend | Database Design |
| :--- | :--- | :---: | :---: | :---: |
| Miranda Romero, Sergio Luis | @SergioM1r | C | L | L |
| Okuhama Diaz, Matthew Shinko | @okudiaz124 | L | C | C |
| Yauri Barrios, Antony David | @AntonyYauri | C | C | C |

**Leyenda:** L = Leader; C = Collaborator.

Como aporte de desarrollo verificable, Matthew Okuhama integró **BC01 — Identity and Access** y **BC04 — Service Requests**, comprendiendo interfaces para diferentes roles, manejo de rutas protegidas, registro de tickets, asignación de técnicos e intervenciones técnicas. Los módulos se integraron mediante Pull Requests al repositorio compartido.

#### 5.2.2.3. Sprint Backlog 2

Cada historia del Sprint 2 se descompone en tareas. Todas las tareas quedaron integradas en la rama `main` del repositorio `compucare-web-app-old` y su estado es **Done**.

| Sprint # | Sprint 2 | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **User Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Status** |
| US-01 | Registro de Admin MYPE | US01-T1 | Formulario de registro | Vista `sign-up` con razón social, RUC de 11 dígitos y datos del administrador. | 4 | Done |
| US-01 | Registro de Admin MYPE | US01-T2 | Plan preseleccionado | Leer el plan elegido en la Landing Page (`/sign-up?plan=`) y mostrar su detalle. | 2 | Done |
| US-02 | Inicio de Sesión | US02-T1 | Vista de inicio de sesión | Formulario `sign-in` con validación y mensajes de error. | 3 | Done |
| US-02 | Inicio de Sesión | US02-T2 | Sesión en Pinia | Guardar token y usuario en el store IAM con persistencia en `localStorage`. | 2 | Done |
| US-02 | Inicio de Sesión | US02-T3 | Redirección por rol | Enviar a cada rol a su pantalla de inicio. | 1 | Done |
| US-03 | Recuperación de Password | US03-T1 | Solicitud de código | Enviar el correo y recibir el código de recuperación. | 2 | Done |
| US-03 | Recuperación de Password | US03-T2 | Restablecer contraseña | Registrar la nueva contraseña con el código recibido. | 2 | Done |
| US-34 | Gestionar Mi Perfil | US34-T1 | Editar perfil | Actualizar nombre y teléfono del usuario. | 2 | Done |
| US-34 | Gestionar Mi Perfil | US34-T2 | Cambiar contraseña | Validar la contraseña actual y registrar la nueva. | 2 | Done |
| US-08 | Registrar Empleados | US08-T1 | Listado de empleados | Tabla de empleados con búsqueda. | 2 | Done |
| US-08 | Registrar Empleados | US08-T2 | Alta de empleado | Registrar empleado con contraseña temporal y error por correo duplicado. | 3 | Done |
| TSK-21 | Configurar Vue Router Guards | TSK21-T1 | Rutas protegidas | Exigir sesión en rutas privadas y redirigir a `/login`. | 2 | Done |
| TSK-21 | Configurar Vue Router Guards | TSK21-T2 | Rutas por rol | Restringir cada ruta a los roles autorizados. | 2 | Done |
| TSK-22 | Implementar Interceptores Axios | TSK22-T1 | Cabeceras de la API | Adjuntar `Authorization: Bearer` y `Accept-Language` a cada petición. | 1 | Done |
| TSK-22 | Implementar Interceptores Axios | TSK22-T2 | Sesión vencida | Cerrar la sesión local ante una respuesta `401`. | 1 | Done |
| TSK-23 | Setup i18n (Internacionalización) | TSK23-T1 | Selector ES/EN | Configurar Vue I18n y conservar el idioma elegido. | 3 | Done |
| TSK-23 | Setup i18n (Internacionalización) | TSK23-T2 | Traducción de vistas | Traducir textos de las vistas y etiquetas del dominio. | 4 | Done |
| US-13 | Crear Ticket de Soporte | US13-T1 | Formulario Vue de solicitud | Formulario de creación de tickets para empleados con componentes de interfaz. | 5 | Done |
| US-13 | Crear Ticket de Soporte | US13-T2 | Integración de creación | Registrar la solicitud en la API (`POST /api/v1/tickets`). | 4 | Done |
| US-14 | Ver Estado del Ticket | US14-T1 | Estado en la lista | Mostrar el estado de cada ticket con etiquetas de color. | 2 | Done |
| US-14 | Ver Estado del Ticket | US14-T2 | Línea de tiempo | Mostrar el historial de eventos del ticket. | 3 | Done |
| US-15 | Cancelar Ticket Propio | US15-T1 | Acción cancelar | Cancelar un ticket pendiente con confirmación (`PUT /tickets/:id/cancel`). | 2 | Done |
| US-15 | Cancelar Ticket Propio | US15-T2 | Bloqueo de cancelación | Ocultar la acción cuando el ticket ya tiene técnico asignado. | 1 | Done |
| US-16 | Buscar en Historial de Tickets | US16-T1 | Buscador de tickets | Filtrar por número, equipo, categoría, estado o descripción. | 2 | Done |
| US-16 | Buscar en Historial de Tickets | US16-T2 | Estado vacío | Mostrar mensaje cuando no hay coincidencias. | 1 | Done |
| US-32 | Asignar Técnico a Ticket | US32-T1 | Gestión de tickets | Vista del Administrador UniLink con búsqueda y filtro por estado. | 3 | Done |
| US-32 | Asignar Técnico a Ticket | US32-T2 | Asignación | Elegir un técnico activo y asignarlo (`PUT /tickets/:id/assign`). | 2 | Done |
| US-17 | Ver Tickets Asignados | US17-T1 | Mis asignaciones | Lista de tickets del técnico con indicadores por estado. | 3 | Done |
| US-17 | Ver Tickets Asignados | US17-T2 | Actualización automática | Refrescar la lista mientras la vista está abierta. | 1 | Done |
| US-18 | Iniciar Diagnóstico | US18-T1 | Acción iniciar | Pasar el ticket a "En Diagnóstico" (`PUT /tickets/:id/start`). | 1 | Done |
| US-18 | Iniciar Diagnóstico | US18-T2 | Validación de estado | Permitir la acción solo en tickets asignados. | 1 | Done |
| US-19 | Registrar Falla Encontrada | US19-T1 | Informe técnico | Formulario con diagnóstico y trabajo realizado. | 3 | Done |
| US-19 | Registrar Falla Encontrada | US19-T2 | Campos obligatorios | Impedir el cierre sin diagnóstico ni trabajo realizado. | 1 | Done |
| US-20 | Cerrar Ticket y Registrar Horas | US20-T1 | Registro de horas | Enviar horas y cerrar la atención (`PUT /tickets/:id/diagnosis`). | 2 | Done |
| US-20 | Cerrar Ticket y Registrar Horas | US20-T2 | Bloqueo por cotización | Impedir el cierre si hay una cotización pendiente o rechazada. | 2 | Done |
| US-23 | Generar Cotización de Repuesto | US23-T1 | Formulario de cotización | Ítems con descripción y costo mayor a 0 desde la vista técnica. | 3 | Done |
| US-23 | Generar Cotización de Repuesto | US23-T2 | Envío de cotización | Registrar la cotización en la API y mostrar su estado `PENDING`. | 2 | Done |
| US-24 | Ver Cotización Pendiente | US24-T1 | Alerta en el panel | Mostrar las cotizaciones pendientes en el Dashboard. | 2 | Done |
| US-24 | Ver Cotización Pendiente | US24-T2 | Detalle de cotización | Ver ítems y total de la cotización. | 2 | Done |
| US-25 | Aprobar Cotización | US25-T1 | Acción aprobar | Aprobar con confirmación y notificar al técnico. | 2 | Done |
| US-26 | Rechazar Cotización | US26-T1 | Acción rechazar | Rechazar con confirmación y pausar el ticket. | 2 | Done |
| US-27 | Pagar Cotización | US27-T1 | Pago de cotización | Primera versión con pago simulado; reemplazada por Stripe en modo test (TSK-19). | 3 | Done |
| US-10 | Registrar Equipo (PC/Laptop) | US10-T1 | Inventario | Tabla de equipos con indicadores por estado. | 3 | Done |
| US-10 | Registrar Equipo (PC/Laptop) | US10-T2 | Alta de equipo | Registrar nombre, número de serie, tipo y sede. | 2 | Done |
| US-11 | Gestionar Sedes y Ubicación de Equipos | US11-T1 | Registro de sedes | Crear sedes con escritorio o área. | 2 | Done |
| US-11 | Gestionar Sedes y Ubicación de Equipos | US11-T2 | Activar/desactivar sede | Cambiar el estado de una sede. | 1 | Done |
| US-12 | Ver Historial Clínico de PC | US12-T1 | Historial del equipo | Mostrar las atenciones y mantenimientos del equipo. | 3 | Done |
| US-33 | Asignar Equipo a Empleado | US33-T1 | Asignación de equipo | Elegir el empleado responsable de un equipo. | 2 | Done |
| US-33 | Asignar Equipo a Empleado | US33-T2 | Vista del empleado | Mostrar al empleado solo sus equipos. | 1 | Done |
| US-36 | Filtrar Inventario de Equipos | US36-T1 | Filtros de inventario | Buscar por texto y filtrar por tipo, estado y sede. | 2 | Done |
| US-28 | Dashboard: Saldo de Horas | US28-T1 | Dashboard de horas | Vista de administración y visualización de información de suscripciones. | 5 | Done |
| US-28 | Dashboard: Saldo de Horas | US28-T2 | Alerta de consumo | Resaltar la barra de consumo al superar el 80% y el 90%. | 1 | Done |
| US-05 | Contratar Plan Mensual | US05-T1 | Planes y facturación | Elegir plan e ingresar datos de facturación (primera versión con pago simulado). | 3 | Done |
| US-31 | Renovar Suscripción | US31-T1 | Acción renovar | Renovar el periodo con confirmación (primera versión sin cobro). | 2 | Done |
| US-21 | Agendar Mantenimiento Preventivo | US21-T1 | Agenda de mantenimientos | Listar visitas y agendar fecha, hora y equipos. | 3 | Done |
| US-21 | Agendar Mantenimiento Preventivo | US21-T2 | Control de cupos | Deshabilitar el agendamiento sin visitas preventivas disponibles. | 1 | Done |

Los pagos con tarjeta de US-05, US-27, US-31 y US-35 se completaron en el Sprint 4 con la pasarela Stripe en modo test (TSK-19).

#### 5.2.2.4. Development Evidence for Sprint Review

El control de versiones se realizó en GitHub mediante ramas de trabajo, commits descriptivos y solicitudes de incorporación de cambios a las ramas de integración.

| Repository | Branch / Pull Request | Commit ID | Commit Message / Evidence | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `compucare-web-app-old` | Integración BC01 a `dev` | `9dbfca2` | Integración de Identity and Access | Integrado |
| `compucare-web-app-old` | `feature/bc01-route-guards` | `7dab54c` | Protección de rutas por roles | Integrado |
| `compucare-web-app-old` | `feature/bc04-service-requests` | `4fec95f` | `feat(bc04): implement service requests and ticket management` | Integrado |
| `compucare-web-app-old` | PR #3 hacia `dev` | `5ce54b2` | Integración de BC04 al equipo | Fusionado |
| `compucare-web-app-old` | PR #5 hacia `main` | `fce459d` | `feat(i18n): add Spanish and English language switcher` | Fusionado |

**Enlaces de evidencia:**

- Repositorio: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old
- PR #3 (Service Requests): https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old/pull/3
- PR #5 (internacionalización): https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old/pull/5

Se integraron archivos de módulos como `src/iam/`, `src/service-requests/`, `src/equipment/`, `src/quotations/`, `src/router/index.js`, `src/App.vue` y `src/i18n/`.

#### 5.2.2.5. Execution Evidence for Sprint Review

Las pruebas funcionales del incremento se realizaron en un entorno local con usuarios de demostración y la API bajo `/api/v1`.

| Prueba | Procedimiento | Resultado observado |
| :--- | :--- | :--- |
| Autenticación y navegación | Iniciar sesión con distintos roles | Visualización de opciones de navegación según el usuario |
| Creación de solicitud | Registrar incidencia de **PC Contabilidad** desde una cuenta de empleado | Ticket **#1** creado, inicialmente pendiente de asignación |
| Asignación técnica | Ingresar como administrador de UniLink y seleccionar un técnico | Asignación realizada correctamente |
| Gestión del técnico | Acceder a **Mis asignaciones** | Ticket asignado visible en la pantalla técnica |
| Cotización | Enviar cotización asociada al ticket | Estado **`PENDING`** visible |
| Informe técnico | Registrar intervención desde el perfil técnico | Ticket mostrado en estado **`Atendido`** |
| Compilación | Ejecutar `npm run build` | Compilación Vite exitosa |
| Idiomas | Alternar selector ES/EN | Selector operativo y preferencia conservada; traducciones de vistas aún incompletas |

**Incidencia detectada:** el ticket podía quedar en estado `Atendido` aunque su cotización siguiera `PENDING`. La regla entre BC04 y BC05 se implementó en la RESTful API del Sprint 3, que rechaza ese cierre con `409 Conflict` (ver 5.2.3.5).

Las vistas de este incremento evolucionaron en los Sprints 3 y 4; sus capturas con la RESTful API están en las secciones 5.2.3.5 y 5.2.4.5.

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

El frontend utiliza **Axios** y clases de infraestructura para comunicarse con una API REST. La lógica de consulta y actualización se encapsula en servicios y stores de **Pinia**.

Los siguientes endpoints se emplearon en las pruebas del módulo BC04:

| Method | Endpoint | Function |
| :---: | :--- | :--- |
| GET | `/api/v1/tickets` | Consultar tickets |
| POST | `/api/v1/tickets` | Registrar ticket |
| PUT | `/api/v1/tickets/:id/cancel` | Cancelar ticket |
| PUT | `/api/v1/tickets/:id/assign` | Asignar técnico |
| PUT | `/api/v1/tickets/:id/start` | Iniciar diagnóstico |
| PUT | `/api/v1/tickets/:id/diagnosis` | Registrar informe técnico y atención |

Estos endpoints fueron revisados en `src/service-requests/infrastructure/ticket-api.js` y probados con el servidor de demostración. En este sprint los servicios se simularon con JSON Server; la RESTful API en ASP.NET Core y su documentación OpenAPI (Scalar) se implementaron en el Sprint 3 (ver 5.2.3.6).

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

En el Sprint 2 la aplicación web se compiló con `npm run build` (carpeta `dist`) y cada Pull Request generó una vista previa en Netlify (regla de reescritura `_redirects` del 10/10/2026). Esa vista previa consumía la API de demostración en JSON Server, por lo que no se considera un despliegue de producción. La publicación definitiva en Azure se realizó en el Sprint 3 (ver 5.2.3.7).

| Deployment Item | Value |
| :--- | :--- |
| Framework | Vue 3 |
| Build tool | Vite |
| Build command | `npm run build` |
| Publish directory | `dist` |
| Vista previa | Netlify (Pull Requests de `compucare-web-app-old`) |
| API consumida | JSON Server de demostración (`server/server.js`) |

#### 5.2.2.8. Team Collaboration Insights during Sprint

El Sprint 2 evidenció la utilidad del trabajo colaborativo mediante **GitHub Flow / ramas de funcionalidad y Pull Requests**. La integración de los Bounded Contexts exigió coordinar servicios, rutas, dependencias e interfaces compartidas, particularmente entre identidad, equipos, solicitudes y cotizaciones.

La revisión e integración de BC01 y BC04 permitieron consolidar una aplicación con navegación condicionada por roles y con procesos fundamentales de soporte técnico. Los avances fueron incorporados mediante Pull Requests y posteriormente compartidos en la rama principal para facilitar el trabajo del resto del equipo.

También se identificó una dificultad de integración derivada de repositorios y ramas con historiales no relacionados. El equipo de desarrollo evitó forzar la fusión: se creó una rama nueva desde el `main` actualizado y se recuperaron los archivos de internacionalización desde un respaldo de Git, sin sobrescribir el código de los compañeros.

Esta experiencia reforzó buenas prácticas de colaboración: mantener ramas actualizadas, preservar respaldos locales, hacer revisiones antes de fusionar, ejecutar pruebas de compilación y separar los cambios de desarrollo de las configuraciones y datos de demostración.

Capturas de *Insights → Contributors* de los repositorios del proyecto:

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

---


### 5.2.3. Sprint 3

El Sprint 3 (11/10/2026 – 15/11/2026) corresponde a la **Entrega 3 (AV2)**, la primera que incluye la RESTful API. Se enfocó en construir la **RESTful API en ASP.NET Core** por *Bounded Contexts*, conectar la Web App a esa API, completar la internacionalización y publicar los tres productos en la nube. Cerró con los releases RESTful API v1.0.0, Web App v2.0.0, Landing Page v3.0.0 e informe v3.0.0.

#### 5.2.3.1. Sprint Planning 3

| Campo | Descripción |
| :--- | :--- |
| **Sprint #** | Sprint 3 |
| **Sprint Planning Background** | Con las vistas de los cinco contextos listas en la Web App, el equipo priorizó las Technical Stories del backend (TS-13 a TS-18), la seguridad (JWT, BCrypt, RBAC), la base de datos y el despliegue. |
| **Date** | 11/10/2026 (inicio del sprint según el historial de los repositorios) |
| **Time** | Horario de la sesión de clase del curso |
| **Location** | Aula de la UPC, reunión presencial del equipo durante la clase (ver la foto de la sección Video About-the-Team) |
| **Prepared By** | Miranda Romero, Sergio Luis |
| **Attendees** | Okuhama Diaz, Matthew; Miranda Romero, Sergio; Yauri Barrios, Antony |
| **Sprint 2 Review Summary** | Se revisaron las vistas de BC01 a BC05 contra la API de demostración. Quedó pendiente la regla entre BC04 y BC05: un ticket no debía cerrarse con una cotización pendiente. |
| **Sprint 2 Retrospective Summary** | Acordar los contratos de la API antes de integrar, evitar historiales de Git no relacionados y revisar los Pull Requests antes de fusionar. |
| **Sprint 3 Goal** | **Nuestro enfoque** es que las PYMEs puedan conocer CompuCare y usar su servicio de soporte de principio a fin desde internet, en español o en inglés. **Creemos que aporta** confianza a las empresas suscriptoras, que ven siempre al día sus tickets, cotizaciones y horas de soporte disponibles, y rapidez a los técnicos para atender cada falla. **Lo confirmaremos cuando** una empresa llegue desde la Landing Page al registro, su empleado reporte una falla y el técnico la resuelva con las horas descontadas del plan, sin intervención del equipo de UniLink. |
| **Sprint 3 Velocity** | 70 Story Points |
| **Sum of Story Points** | 70 Story Points (TSK-02, TSK-03, TSK-05 a TSK-18 y TSK-25; las tareas de continuación de TSK-22, TSK-23, US-04, US-17 y US-24 no vuelven a sumar puntos) |

#### 5.2.3.2. Aspect Leaders and Collaborators

| Team Member (Last Name, First Name) | GitHub Username | RESTful API | Web App (integración e i18n) | Despliegue en Azure | Informe |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Miranda Romero, Sergio Luis | @SergioM1r (dym4njiroo) | C | — | — | C |
| Okuhama Diaz, Matthew Shinko | @okudiaz124 | C | L | — | L |
| Yauri Barrios, Antony David | @AntonyYauri (KazeKesh) | L | C | L | C |

**Leyenda:** L = Leader; C = Collaborator; — = sin contribuciones registradas en los repositorios durante el sprint.

#### 5.2.3.3. Sprint Backlog 3

Todas las tareas del Sprint 3 quedaron integradas en `main` (Web App y Landing Page) y en `develop` (RESTful API, release v1.0.0); su estado es **Done**. Cada tarea indica el commit que la evidencia.

| Sprint # | Sprint 3 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **User Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TSK-13 | Domain BC: Identity & Access | TSK13-T1 | Agregados IAM | Agregados `User` y `PasswordResetToken` con sus identificadores y roles (`9ae383a`). | 3 | Yauri Barrios, Antony | Done |
| TSK-13 | Domain BC: Identity & Access | TSK13-T2 | Comandos y consultas IAM | Inicio de sesión, registro, empleados, perfil y contraseña (`0f8da3d`, `fe91d33`). | 4 | Yauri Barrios, Antony | Done |
| TSK-13 | Domain BC: Identity & Access | TSK13-T3 | Controladores IAM | Autenticación, empleados, técnicos y usuarios (`aad951c`, `7bb3786`). | 3 | Yauri Barrios, Antony | Done |
| TSK-07 | Configurar JWT Bearer | TSK07-T1 | Servicio de tokens | Emisión y validación de JWT con el rol del usuario (`31fc3fe`). | 2 | Yauri Barrios, Antony | Done |
| TSK-09 | Encriptación de Contraseñas | TSK09-T1 | Hash BCrypt | Servicio `HashingService` con BCrypt.Net (`31fc3fe`). | 1 | Yauri Barrios, Antony | Done |
| TSK-08 | Implementar RBAC Authorization | TSK08-T1 | Middleware de autorización | Middleware y atributo `Authorize` por roles (`a015021`). | 3 | Yauri Barrios, Antony | Done |
| TSK-14 | Domain BC: Companies & Equipment | TSK14-T1 | Dominio Companies | Agregados `Company`, `Location` y `Equipment` (`76b2615`). | 3 | Miranda Romero, Sergio | Done |
| TSK-14 | Domain BC: Companies & Equipment | TSK14-T2 | Aplicación Companies | Servicios de comandos y consultas, y fachada ACL (`553545e`). | 3 | Miranda Romero, Sergio | Done |
| TSK-14 | Domain BC: Companies & Equipment | TSK14-T3 | Infraestructura e interfaces | Repositorios EF Core y controladores REST (`30c305b`, `47a0ba0`). | 3 | Miranda Romero, Sergio | Done |
| TSK-15 | Domain BC: Service Requests | TSK15-T1 | Agregado ServiceRequest | Agregado con línea de tiempo, estados e identificador (`bbcc6e8`). | 3 | Yauri Barrios, Antony | Done |
| TSK-15 | Domain BC: Service Requests | TSK15-T2 | Comandos del ticket | Reportar, asignar, iniciar, resolver y cancelar (`df583fb`, `bad6f3c`). | 4 | Yauri Barrios, Antony | Done |
| TSK-15 | Domain BC: Service Requests | TSK15-T3 | Persistencia y controlador | Fachada, repositorio y endpoints `/api/v1/tickets` (`1750413`, `e608900`). | 3 | Yauri Barrios, Antony | Done |
| TSK-16 | Domain BC: Subscriptions | TSK16-T1 | Contexto Subscriptions | Planes, suscripción, consumo de horas y mantenimientos (`c6bc2b3`). | 4 | Okuhama Diaz, Matthew | Done |
| TSK-17 | Domain BC: Quotations | TSK17-T1 | Contexto Quotations | Cotizaciones, líneas, aprobación y pago (`b3d6fb7`). | 4 | Okuhama Diaz, Matthew | Done |
| US-24 | Ver Cotización Pendiente | US24-T1 | Contexto Notifications | Notificaciones de cotización pendiente y alerta del 80% de horas (`2f823e6`, `6928255`, `ee98961`, `6a08964`). | 4 | Miranda Romero, Sergio | Done |
| TSK-18 | Implementar Repository Pattern | TSK18-T1 | Repositorio base y unidad de trabajo | Contratos y `BaseRepository` con EF Core (`7b719bc`, `c324db9`). | 3 | Yauri Barrios, Antony | Done |
| TSK-11 | Global Exception Handling | TSK11-T1 | ProblemDetails | Manejador global de excepciones y fábrica de ProblemDetails localizados (`276431e`, `0b2a403`). | 2 | Yauri Barrios, Antony | Done |
| TSK-12 | Implementar Logging | TSK12-T1 | Comportamientos del mediador | Logging, manejo de excepciones y transacciones en Cortex Mediator (`4f22949`). | 2 | Yauri Barrios, Antony | Done |
| TSK-06 | Setup Entity Framework Core | TSK06-T1 | Migración inicial | Migración `InitialCreate` del esquema MySQL (`a1a3633`). | 2 | Yauri Barrios, Antony | Done |
| TSK-06 | Setup Entity Framework Core | TSK06-T2 | Datos de demostración | Seeder de cuentas y datos ficticios para desarrollo (`70ef29d`). | 2 | Yauri Barrios, Antony | Done |
| TSK-03 | Init ASP.NET Core Project | TSK03-T1 | Solución del Backend | Proyecto ASP.NET Core 10 organizado por *Bounded Context*, cada uno con las capas Domain, Application, Infrastructure e Interfaces, y el núcleo `Shared`. | 3 | Okuhama Diaz, Matthew | Done |
| TSK-10 | Configurar Swagger / OpenAPI | TSK10-T1 | Documentación de la API | Documento OpenAPI con esquema de seguridad Bearer y Scalar en `/scalar/v1` (`2e316a2`). | 2 | Okuhama Diaz, Matthew | Done |
| TSK-25 | Configurar CORS | TSK25-T1 | Arranque de la API | Registro de servicios, CORS y Scalar en `Program.cs` (`2e316a2`). | 2 | Yauri Barrios, Antony | Done |
| TSK-05 | Configuración Base de Datos | TSK05-T1 | Contenedores | Dockerfile y docker compose para entorno local y producción (`5f50691`). | 2 | Yauri Barrios, Antony | Done |
| TSK-02 | Configurar CI/CD Pipeline | TSK02-T1 | Workflow de Azure Static Web Apps | Despliegue automático del frontend desde `main` (`7fecfab`). | 2 | Yauri Barrios, Antony | Done |
| TSK-02 | Configurar CI/CD Pipeline | TSK02-T2 | API en Azure App Service | Publicación del contenedor de la API con su base de datos en Azure. | 3 | Yauri Barrios, Antony | Done |
| TSK-22 | Implementar Interceptores Axios | TSK22-T1 | URL de la API de producción | Variable `VITE_UNILINK_API_URL` para Azure (`c88f22b`). | 1 | Yauri Barrios, Antony | Done |
| TSK-22 | Implementar Interceptores Axios | TSK22-T2 | Idioma de la interfaz | Envío de `Accept-Language` para recibir errores localizados (`307bad8`). | 1 | Yauri Barrios, Antony | Done |
| TSK-23 | Setup i18n (Internacionalización) | TSK23-T1 | Traducción BC04 | Mensajes, acciones y diálogos de tickets en ES/EN (`6e28127`, `a9b938f`). | 3 | Okuhama Diaz, Matthew | Done |
| TSK-23 | Setup i18n (Internacionalización) | TSK23-T2 | Traducción BC02, BC03 y BC05 | Equipos, sedes, suscripción, mantenimientos y cotizaciones (`b6210e8`, `e0cd8e9`, `4f9ccdb`, `2b93214`). | 4 | Okuhama Diaz, Matthew | Done |
| TSK-23 | Setup i18n (Internacionalización) | TSK23-T3 | Revisión de traducciones | Revisión de las vistas traducidas por BC (`78a40b9`, `d37b70e`, `d389c10`, `dc78996`). | 3 | Yauri Barrios, Antony | Done |
| US-17 | Ver Tickets Asignados | US17-T1 | Actualización entre usuarios | Refresco automático de colas de tickets entre roles (`5cfbbdc`). | 2 | Okuhama Diaz, Matthew | Done |
| US-04 | Visualizar Planes | US04-T1 | Enlace a la aplicación | Enlace de la Landing Page a la Web App publicada (`76cd0f7`). | 1 | Yauri Barrios, Antony | Done |
| US-04 | Visualizar Planes | US04-T2 | Video About-the-Product | Video incrustado en la Landing Page (`1b9026d`). | 1 | Okuhama Diaz, Matthew | Done |
| US-04 | Visualizar Planes | US04-T3 | Idioma inicial | Conservar ES/EN e iniciar en inglés (`b289baf`). | 1 | Okuhama Diaz, Matthew | Done |

#### 5.2.3.4. Development Evidence for Sprint Review

| Repository | Branch | Commit ID | Commit Message | Committed on (Date) |
| :--- | :--- | :--- | :--- | :--- |
| `compucare-platform-old` | `feature/iam` | `9ae383a` | `feat(iam): add user and password reset token aggregates, with their ids and roles.` | 2026-11-15 |
| `compucare-platform-old` | `feature/iam` | `a015021` | `feat(iam): add request authorization middleware with role-aware authorize attribute.` | 2026-11-15 |
| `compucare-platform-old` | `feature/service-requests` | `bbcc6e8` | `feat(service-requests): add service request aggregate with its timeline, status, and id.` | 2026-11-15 |
| `compucare-platform-old` | `feature/service-requests` | `e608900` | `feat(service-requests): add service request resources, assemblers, and controller.` | 2026-11-15 |
| `compucare-platform-old` | `feature/companies` | `76b2615` | `feature/companies: add Domain files` | 2026-11-15 |
| `compucare-platform-old` | `feature/notifications` | `6928255` | `feature/notifications: add Domain Files` | 2026-11-15 |
| `compucare-platform-old` | `feature/quotations` | `b3d6fb7` | `chore(quotations): import supplied Quotations folder unchanged` | 2026-11-15 |
| `compucare-platform-old` | `feature/subscriptions` | `c6bc2b3` | `chore(subscriptions): import supplied Subscriptions folder unchanged` | 2026-11-15 |
| `compucare-platform-old` | `develop` | `a1a3633` | `feat: add initial create migration.` | 2026-11-15 |
| `compucare-platform-old` | `develop` | `5f50691` | `feat: add dockerfile and docker compose files for local and production deployments.` | 2026-11-15 |
| `compucare-web-app-old` | `dev` | `5cfbbdc` | `feat(frontend): integrate bilingual UI, DDD screens and cross-user queue refresh` | 2026-11-13 |
| `compucare-web-app-old` | `dev` | `6e28127` | `feat(bc04): finish bilingual dynamic ticket messages and actions` | 2026-11-13 |
| `compucare-web-app-old` | `feature/azure-deployment` | `c88f22b` | `feat(environments): add the api base url for production.` | 2026-11-14 |
| `compucare-web-app-old` | `feature/azure-deployment` | `7fecfab` | `ci: add Azure Static Web Apps workflow file` | 2026-11-14 |
| `compucare-website` | `feature/app-navigation` | `76cd0f7` | `feat: link the landing page to the published web application.` | 2026-11-15 |
| `compucare-website` | `main` | `1b9026d` | `feat: embed About-the-Product video on landing page` | 2026-11-15 |

Releases de la Entrega 3 (15/11/2026), publicados por Yauri Barrios, Antony: RESTful API v1.0.0, Web App v2.0.0, Landing Page v3.0.0 e informe v3.0.0.

#### 5.2.3.5. Execution Evidence for Sprint Review

Las pruebas se realizaron sobre las URL públicas con las cuentas y datos de prueba del Anexo G.

| Prueba | Procedimiento | Resultado esperado |
| :--- | :--- | :--- |
| Flujo completo de un ticket | `sysadmin` asigna el ticket #5; el técnico lo inicia, cotiza y, tras la aprobación y el pago, lo cierra con 1 h | Ticket **Atendido** y saldo de horas de la empresa reducido |
| Cotización pendiente | El técnico intenta cerrar el ticket #2 con la cotización #2 pendiente | La API responde `409 Conflict` |
| Ticket pausado | Cerrar el ticket #3, cuya cotización #3 fue rechazada | `409 Conflict`; el técnico emite una nueva cotización |
| Alerta del 80% | Cerrar tickets hasta superar 6,4 h de 8 h | Los administradores reciben la notificación |
| Aislamiento entre empresas | `gerencia@andina.pe` consulta equipos y tickets | No ve datos de la otra empresa; un empleado que asigna técnicos recibe `403` |
| Idiomas | Cambiar la interfaz a ES/EN | Textos y errores de la API en el idioma elegido |

Las capturas siguientes se tomaron con la Web App y la RESTful API de los repositorios ejecutadas en un entorno local (MySQL en Docker), con datos de prueba: la empresa de demostración tiene el plan Básico (4 h), tres tickets y una cotización.

<p align="center">
  <img src="./assets/evidencias/s3-login.png" alt="Inicio de sesión de CompuCare en español" width="820" />
</p>

<p align="center"><em>Inicio de sesión con selector ES/EN y el video About-the-Product.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-empleado-tickets.png" alt="Mis solicitudes del empleado" width="820" />
</p>

<p align="center"><em>Employee: sus solicitudes con los estados Pendiente de asignación, En diagnóstico y Atendido.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-admin-tickets.png" alt="Gestión de tickets del administrador de UniLink" width="820" />
</p>

<p align="center"><em>System Administrator: todas las solicitudes y la asignación de técnico al ticket #3.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-tecnico.png" alt="Mis asignaciones del técnico" width="820" />
</p>

<p align="center"><em>Technician: el ticket #2 está en diagnóstico con su cotización pendiente, por eso la acción Cerrar está bloqueada.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-scalar-409.jpg" alt="Respuesta 409 Conflict en Scalar" width="820" />
</p>

<p align="center"><em>Scalar: <code>PUT /api/v1/tickets/2/diagnosis</code> con la cotización pendiente responde <code>409 Conflict</code> con el mensaje en español.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-dashboard.png" alt="Panel de la empresa con la alerta de horas" width="820" />
</p>

<p align="center"><em>Administrator: tras cerrar el ticket #1 con 3,5 h, el panel alerta que se consumió el 88 % de la bolsa de horas (umbral del 80 %).</em></p>

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

La RESTful API expone su documentación OpenAPI en **Scalar**: [compucare-platform/scalar/v1](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1). Para probar un endpoint protegido se ejecuta `POST /api/v1/auth/login`, se copia el `token` y se pega en **Authentication → Bearer**.

Convenciones comunes:

- URL base: `https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/api/v1`.
- Formato JSON con nombres en *camelCase*; todos los identificadores son enteros.
- Autenticación con `Authorization: Bearer <token>`, salvo en los endpoints públicos.
- Los errores siguen RFC 9457 (`ProblemDetails`: `type`, `title`, `status`, `detail`) y se traducen según `Accept-Language` (`en` por defecto, `es`).
- Un rol no autorizado recibe `403 Forbidden`; un token ausente o vencido, `401 Unauthorized`.

| Método | Endpoint | Roles | Cuerpo de la solicitud | Respuestas |
| :---: | :--- | :--- | :--- | :--- |
| POST | `/api/v1/auth/login` | Público | `{ email, password }` | `200` `{ token, tokenType, user }` · `401` credenciales inválidas |
| POST | `/api/v1/auth/register` | Público | `{ company: { name, ruc }, admin: { name, email, password }, planId?, payment?: { token } }` | `201` `{ user, company }` · `400` datos inválidos · `402` tarjeta rechazada · `404` plan inexistente · `409` RUC o correo registrado · `503` pasarela no disponible |
| POST | `/api/v1/auth/forgot-password` | Público | `{ email }` | `200` `{ message, devToken }` (`devToken` solo en Development) |
| POST | `/api/v1/auth/reset-password` | Público | `{ token, password }` | `200` · `400` token inválido o vencido |
| GET | `/api/v1/auth/me` | Autenticado | — | `200` usuario · `401` |
| PATCH | `/api/v1/users/{id}` | Autenticado (solo su cuenta) | `{ name, phone? }` | `200` usuario · `403` otra cuenta |
| PUT | `/api/v1/users/{id}/password` | Autenticado (solo su cuenta) | `{ currentPassword, newPassword }` | `200` · `400` contraseña actual incorrecta · `403` |
| GET | `/api/v1/employees` | admin, company_manager | — | `200` empleados de su empresa |
| POST | `/api/v1/employees` | admin, company_manager | `{ name, email, position? }` | `201` empleado · `400` · `409` correo registrado |
| GET | `/api/v1/technicians` | sysadmin | — | `200` técnicos activos |
| GET | `/api/v1/locations` | admin, company_manager, employee | — | `200` sedes de su empresa |
| POST | `/api/v1/locations` | admin, company_manager | `{ name, desk }` | `201` sede · `400` · `409` sede duplicada |
| PATCH | `/api/v1/locations/{id}` | admin, company_manager | `{ active?, name?, desk? }` | `200` sede · `404` |
| GET | `/api/v1/equipments` | admin, company_manager, employee | Filtros opcionales por query | `200` equipos (el empleado solo ve los suyos) |
| POST | `/api/v1/equipments` | admin, company_manager | `{ name, serialNumber, type, locationId? }` | `201` equipo · `400` · `409` serie duplicada |
| PUT | `/api/v1/equipments/{id}/assign` | admin, company_manager | `{ employeeId }` (`null` para liberar) | `200` equipo · `400` empleado de otra empresa · `404` |
| GET | `/api/v1/equipments/{id}/history` | admin, company_manager | — | `200` tickets, asignaciones y mantenimientos · `404` |
| GET | `/api/v1/plans` | Público | — | `200` planes |
| GET | `/api/v1/subscriptions/balance` | admin, company_manager | — | `200` saldo de horas y visitas · `404` sin suscripción |
| POST | `/api/v1/subscriptions` | admin, company_manager | `{ planId, billing: { name, email }, payment: { token } }` | `201` saldo · `400` · `402` tarjeta rechazada · `404` plan · `503` pasarela no disponible |
| POST | `/api/v1/subscriptions/renew` | admin, company_manager | `{ token, email }` | `200` saldo del nuevo periodo · `400` · `402` · `404` · `503` |
| GET | `/api/v1/maintenances` | admin, company_manager | — | `200` visitas de su empresa |
| POST | `/api/v1/maintenances` | admin, company_manager | `{ date, time, equipmentIds }` | `201` visita · `400` fecha pasada o equipo ajeno · `409` sin visitas o suscripción vencida |
| GET | `/api/v1/tickets` | Autenticado | — | `200` tickets según el rol (propios, de la empresa, asignados o todos) |
| POST | `/api/v1/tickets` | employee | `{ equipmentId, category, description }` | `201` ticket · `400` · `403` equipo no asignado al empleado |
| PUT | `/api/v1/tickets/{id}/cancel` | employee | — | `200` · `404` · `409` ya asignado |
| PUT | `/api/v1/tickets/{id}/assign` | sysadmin | `{ technicianId }` | `200` · `400` técnico inválido · `404` |
| PUT | `/api/v1/tickets/{id}/start` | technician | — | `200` · `404` · `409` estado inválido |
| PUT | `/api/v1/tickets/{id}/diagnosis` | technician | `{ diagnosis, workDone, hours }` | `200` ticket atendido y horas descontadas · `400` · `409` cotización pendiente o rechazada |
| GET | `/api/v1/quotes` | admin, company_manager, technician, sysadmin | — | `200` cotizaciones según el rol |
| POST | `/api/v1/quotes` | technician | `{ ticketId, items: [{ description, cost }] }` | `201` cotización `PENDING` · `400` · `404` · `409` ticket que no admite cotizaciones |
| PUT | `/api/v1/quotes/{id}/status` | admin, company_manager | `{ status: "APPROVED" \| "REJECTED" }` | `200` · `400` · `404` · `409` no pendiente |
| POST | `/api/v1/quotes/{id}/pay` | admin, company_manager | `{ token, email }` | `200` cotización `PAID` con `receipt` = id del pago de Stripe (`pi_...`) · `400` · `402` tarjeta rechazada · `404` · `409` no aprobada · `503` pasarela no disponible |
| GET | `/api/v1/notifications` | Autenticado | — | `200` notificaciones del usuario |
| PUT | `/api/v1/notifications/{id}/read` | Autenticado | — | `200` · `404` |

**Ejemplo — reportar una falla (empleado):**

```http
POST /api/v1/tickets
Authorization: Bearer <token>
Content-Type: application/json

{ "equipmentId": 1, "category": "Hardware", "description": "La pantalla parpadea al encender." }
```

Respuesta `201 Created`: el ticket con `status` **Pendiente de Asignación** y su línea de tiempo inicial.

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

| Deployment Item | Landing Page | Web Application | RESTful API |
| :--- | :--- | :--- | :--- |
| Tecnología | HTML, CSS y JavaScript | Vue 3 + Vite | ASP.NET Core (.NET 10) + MySQL |
| Hosting | GitHub Pages | Azure Static Web Apps | Azure App Service (contenedor Docker) |
| Release | v3.0.0 | v2.0.0 | v1.0.0 |
| Rama de origen | `main` | `main` | `main` |
| Automatización | Despliegue de GitHub Pages | Workflow de Azure Static Web Apps (`7fecfab`) | Imagen definida en `Dockerfile` y `docker-compose.prod.yml` |
| URL pública | [Landing Page](https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/) | [Web App](https://white-hill-0d2509f1e.6.azurestaticapps.net) | [API (`GET /plans`)](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/api/v1/plans) · [Scalar](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1) |
| Estado | Publicado | Publicado y operativo (verificado el 15/11/2026) | Publicado y operativo (verificado el 15/11/2026) |

La Web App lee la URL de la API desde `VITE_UNILINK_API_URL` (`.env.production`) y Azure Static Web Apps aplica una regla de reescritura para que las rutas de la SPA funcionen al recargar.

<p align="center">
  <img src="./assets/evidencias/s3-actions-webapp.png" alt="Workflow de Azure Static Web Apps en GitHub Actions" width="820" />
</p>

<p align="center"><em>GitHub Actions: el workflow <em>Azure Static Web Apps CI/CD</em> compila y publica la Web App en cada push a <code>dev</code>.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-actions-landing.png" alt="Despliegue de GitHub Pages de la Landing Page" width="820" />
</p>

<p align="center"><em>GitHub Actions: <em>pages build and deployment</em> publica la Landing Page en GitHub Pages.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-webapp-azure.png" alt="Web App publicada en Azure Static Web Apps" width="820" />
</p>

<p align="center"><em>Web App publicada en Azure Static Web Apps (idioma inicial: inglés).</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-api-azure.png" alt="Documentación Scalar de la API publicada en Azure App Service" width="820" />
</p>

<p align="center"><em>RESTful API publicada en Azure App Service, con su documentación en Scalar.</em></p>

#### 5.2.3.8. Team Collaboration Insights during Sprint

| Integrante | Landing Page | Web Application | RESTful API | Informe | Total Sprint 3 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Okuhama Diaz, Matthew | 2 | 79 | 2 | 17 | 100 |
| Yauri Barrios, Antony | 1 | 19 | 38 | 5 | 63 |
| Miranda Romero, Sergio | 0 | 0 | 8 | 6 | 14 |

El backend se organizó con una rama `feature/*` por *Bounded Context* (`feature/iam`, `feature/companies`, `feature/service-requests`, `feature/subscriptions`, `feature/quotations` y `feature/notifications`) que se fusionó en `develop` y luego en `main` con el release v1.0.0. En la Web App, las vistas de BC01, BC02, BC03 y BC05 se entregaron como *handoff* para revisión entre pares (`chore(team-bc0X)`), antes de su traducción e integración.

Capturas de *Insights → Contributors* de los repositorios del proyecto:

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

---

### 5.2.4. Sprint 4

El Sprint 4 (16/11/2026 – 01/12/2026) corresponde a la **Entrega 4 (TB2)**, la entrega final, y atendió las observaciones del docente: incorporar una **pasarela de pagos en modo de prueba** con tarjetas virtuales, alinear las user stories con la Web App y completar el informe.

#### 5.2.4.1. Sprint Planning 4

| Campo | Descripción |
| :--- | :--- |
| **Sprint #** | Sprint 4 |
| **Sprint Planning Background** | El docente pidió agregar un sandbox de pasarela de pagos con tarjeta virtual de prueba. El equipo implementó primero **Culqi** (pasarela peruana), pero su afiliación exige RUC, por lo que no fue posible obtener llaves de prueba. Se reemplazó por **Stripe en modo test**, que entrega llaves de prueba (`pk_test_` / `sk_test_`) con solo registrarse y cobra en soles. El diseño por puerto (`IPaymentGateway`) permitió cambiar de proveedor sin modificar el dominio. |
| **Date** | 16/11/2026 (inicio del sprint según el historial de los repositorios) |
| **Time** | Horario de la sesión de clase del curso |
| **Location** | Aula de la UPC, reunión presencial del equipo durante la clase (ver la foto de la sección Video About-the-Team) |
| **Prepared By** | Yauri Barrios, Antony David |
| **Attendees** | Okuhama Diaz, Matthew; Miranda Romero, Sergio; Yauri Barrios, Antony; Diaz Caruzo, Edgard |
| **Sprint 3 Review Summary** | Se publicaron la RESTful API v1.0.0, la Web App v2.0.0 y la Landing Page v3.0.0 enlazada a la aplicación. Los pagos de planes y cotizaciones seguían siendo simulados (titular y cuatro dígitos). |
| **Sprint 3 Retrospective Summary** | Repartir los commits entre todos los integrantes, documentar mejor los endpoints y mantener el informe alineado con lo implementado. |
| **Sprint 4 Goal** | **Nuestro enfoque** es cobrar los planes y las cotizaciones aprobadas con una pasarela de pagos real en modo de prueba. **Creemos que aporta** un flujo de pago verificable y seguro, sin que CompuCare reciba datos de tarjeta. **Lo confirmaremos cuando** un administrador pague un plan y una cotización con una tarjeta de prueba de Stripe y reciba el identificador del pago como comprobante. |
| **Sprint 4 Velocity** | 26 Story Points |
| **Sum of Story Points** | 26 Story Points (TSK-19, US-05, US-27, US-31 y US-35) |

#### 5.2.4.2. Aspect Leaders and Collaborators

| Team Member (Last Name, First Name) | GitHub Username | Pasarela de pagos (API) | Pasarela de pagos (Web App) | Informe |
| :--- | :--- | :---: | :---: | :---: |
| Miranda Romero, Sergio Luis | @SergioM1r | C | — | C |
| Okuhama Diaz, Matthew Shinko | @okudiaz124 | — | L | C |
| Yauri Barrios, Antony David | @KazeKesh | L | C | L |
| Diaz Caruzo, Edgard Daniel | @Dan-trax | C | C | C |

**Leyenda:** L = Leader; C = Collaborator.

#### 5.2.4.3. Sprint Backlog 4

Las tareas del Sprint 4 están integradas en las ramas `dev` (Web App) y `develop` (RESTful API) y publicadas en Azure; su estado es **Done**.

| Sprint # | Sprint 4 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **User Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TSK-19 | Integración Stripe Test Mode | TSK19-T1 | Puerto de pagos | Interfaz `IPaymentGateway` y resultado `PaymentOutcome` en BC05. | 2 | Yauri Barrios, Antony | Done |
| TSK-19 | Integración Stripe Test Mode | TSK19-T2 | Adaptador de pagos | Primera versión con Culqi; reemplazada por `StripePaymentGateway`, que confirma un PaymentIntent en `POST /v1/payment_intents` con la llave `sk_test_` y rechaza llaves que no sean de prueba. | 4 | Yauri Barrios, Antony | Done |
| TSK-19 | Integración Stripe Test Mode | TSK19-T3 | Configuración segura | Sección `Stripe` en `appsettings` vacía; la llave secreta se carga con *user secrets* o `Stripe__SecretKey` y nunca se versiona. | 1 | Diaz Caruzo, Edgard | Done |
| TSK-19 | Integración Stripe Test Mode | TSK19-T4 | Pago con tarjeta en la Web App | Campo de tarjeta de Stripe.js con `VITE_STRIPE_PUBLISHABLE_KEY` (`pk_test_`), que devuelve un PaymentMethod (`pm_...`). | 3 | Okuhama Diaz, Matthew | Done |
| TSK-19 | Integración Stripe Test Mode | TSK19-T5 | Cambio de proveedor | Reemplazo de Culqi por Stripe al no poder obtener llaves de prueba de Culqi sin RUC. | 3 | Yauri Barrios, Antony | Done |
| US-27 | Pagar Cotización | US27-T1 | Endpoint de pago | `POST /api/v1/quotes/{id}/pay` con `token` y `email`; valida que esté aprobada antes de cobrar. | 2 | Yauri Barrios, Antony | Done |
| US-27 | Pagar Cotización | US27-T2 | Diálogo de pago | Vista de cotizaciones con correo del pagador, nota de tarjetas de prueba y pago con tarjeta de Stripe. | 2 | Diaz Caruzo, Edgard | Done |
| US-05 | Contratar Plan Mensual | US05-T1 | Cobro del plan | `POST /api/v1/subscriptions` cobra el precio del plan antes de activar la suscripción. | 2 | Miranda Romero, Sergio | Done |
| US-05 | Contratar Plan Mensual | US05-T2 | Diálogo de facturación | Datos de facturación seguidos del pago con tarjeta de Stripe en la vista Suscripción. | 2 | Okuhama Diaz, Matthew | Done |
| US-31 | Renovar Suscripción | US31-T1 | Cobro de renovación | `POST /api/v1/subscriptions/renew` con `token` y `email` cobra el nuevo mes. | 2 | Miranda Romero, Sergio | Done |
| US-31 | Renovar Suscripción | US31-T2 | Confirmación de renovación | Confirmación que abre el pago con tarjeta de Stripe con el precio del plan actual. | 1 | Diaz Caruzo, Edgard | Done |
| US-35 | Pagar Plan al Registrar la Empresa | US35-T1 | Cobro en el registro | `POST /api/v1/auth/register` cobra el plan antes de crear la empresa y su administrador. | 2 | Yauri Barrios, Antony | Done |
| US-35 | Pagar Plan al Registrar la Empresa | US35-T2 | Registro con pago | Formulario de registro sin campos de tarjeta; abre el pago con tarjeta de Stripe al enviar. | 2 | Okuhama Diaz, Matthew | Done |
| US-35 | Pagar Plan al Registrar la Empresa | US35-T3 | Simulador local | JSON Server acepta solo PaymentMethods de prueba (`pm_...`) en registro, suscripción, renovación y pago. | 1 | Diaz Caruzo, Edgard | Done |

#### 5.2.4.4. Development Evidence for Sprint Review

| Repository | Branch / Pull Request | Commit ID | Commit Message | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `compucare-platform` | `feature/stripe-test-payments` · [PR #16](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/16) | `456a126` | `feat(quotations): replace Culqi with a Stripe test-mode payment gateway` | Fusionado en `develop` |
| `compucare-platform` | `feature/stripe-test-payments` | `2ed7e9a` | `feat: configure Stripe test secret key settings` | Fusionado en `develop` |
| `compucare-platform` | `feature/stripe-test-payments` | `fdeffdb` | `docs(api): document Stripe test-mode payments and test cards` | Fusionado en `develop` |
| `compucare-webapp` | `feature/stripe-test-payments` · [PR #20](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/20) | `24956df` | `feat(bc05): add Stripe test-mode card payment adapter` | Fusionado en `dev` |
| `compucare-webapp` | `feature/stripe-test-payments` | `d9e06d1` | `feat: pay quotations, subscriptions and sign-up with Stripe test mode` | Fusionado en `dev` |
| `compucare-webapp` | `feature/stripe-publishable-key` · [PR #21](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/21) | `48d1eaf` | `feat(environments): add Stripe publishable test key for production` | Fusionado en `dev` |

La primera versión de la pasarela, con Culqi, también quedó registrada en los repositorios (ramas `feature/culqi-*`) antes del cambio de proveedor.

#### 5.2.4.5. Execution Evidence for Sprint Review

Las pruebas se hicieron primero en un entorno local con Docker (API v2.0.0 y MySQL) y luego en la versión publicada en Azure, con las cuentas del Anexo G y las tarjetas de prueba del Anexo H.

| Prueba | Procedimiento | Resultado |
| :--- | :--- | :--- |
| Compilación | `dotnet build` y `npm run build` | 0 errores y 0 advertencias en la API; compilación Vite exitosa |
| Pago aprobado | Pagar una cotización aprobada con la tarjeta 4242 4242 4242 4242 | `200 OK`: la cotización pasa a **PAID** con un comprobante `pi_...` |
| Pago rechazado | Pagar con la tarjeta 4000 0000 0000 9995 (fondos insuficientes) | `402 Payment Required`: Stripe rechaza la tarjeta y la cotización sigue **APPROVED** |
| Renovación pagada | Renovar la suscripción con la tarjeta 4242 4242 4242 4242 | `200 OK`: se inicia un nuevo periodo con la bolsa de horas completa |
| Llave inválida o ausente | Pagar con una llave secreta que Stripe rechaza | `503 Service Unavailable`: "La pasarela de pagos de Stripe (modo test) no está configurada o no responde"; no se cobra nada |
| Pago sin tarjeta | Pagar sin PaymentMethod | `400 Bad Request` |
| Versión publicada | Pagar una cotización aprobada en la Web App de Azure con la tarjeta 4242 4242 4242 4242 | Pago aprobado (verificado por el equipo el 30/11/2026) |

Capturas del flujo de pago tomadas en el entorno local de prueba:

<p align="center">
  <img src="./assets/evidencias/s4-cotizacion-pendiente.png" alt="Cotización pendiente de aprobación" width="820" />
</p>

<p align="center"><em>La cotización #1 del ticket #2 espera la aprobación del administrador.</em></p>

<p align="center">
  <img src="./assets/evidencias/s4-aprobar-cotizacion.png" alt="Confirmación para aprobar la cotización" width="820" />
</p>

<p align="center"><em>Confirmación antes de aprobar la cotización por S/ 280.00.</em></p>

<p align="center">
  <img src="./assets/evidencias/s4-pago-stripe.png" alt="Diálogo de pago con Stripe en modo test" width="820" />
</p>

<p align="center"><em>Cotización aprobada: el diálogo indica el pago con Stripe en modo test y las tarjetas de prueba permitidas.</em></p>

<p align="center">
  <img src="./assets/evidencias/s4-campo-tarjeta.png" alt="Campo de tarjeta de Stripe" width="820" />
</p>

<p align="center"><em>Campo de tarjeta de Stripe.js abierto desde CompuCare; los datos de la tarjeta solo viajan a Stripe.</em></p>

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

El cobro sigue este flujo: el número de tarjeta solo viaja a Stripe y CompuCare recibe un PaymentMethod de prueba (`pm_...`).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Admin MYPE
    participant Web as Web App (Vue)
    participant StripeJS as Stripe.js (pk_test_)
    participant API as RESTful API (BC05)
    participant Stripe as API de Stripe (sk_test_)
    Admin->>Web: Pagar cotización aprobada
    Web->>StripeJS: Mostrar campo de tarjeta
    Admin->>StripeJS: Tarjeta de prueba
    StripeJS-->>Web: PaymentMethod pm_...
    Web->>API: POST /api/v1/quotes/{id}/pay { token: pm_..., email }
    API->>Stripe: POST /v1/payment_intents (confirm=true, sk_test_...)
    alt Pago aprobado
        Stripe-->>API: payment_intent pi_... (succeeded)
        API-->>Web: 200 OK, status PAID, receipt pi_...
    else Tarjeta rechazada
        Stripe-->>API: card_error (decline_code)
        API-->>Web: 402 Payment Required
    end
```

| Método | Endpoint | Cuerpo | Cobro en Stripe | Respuestas |
| :---: | :--- | :--- | :--- | :--- |
| POST | `/api/v1/quotes/{id}/pay` | `{ token, email }` | Total de la cotización | `200` `PAID` · `402` · `409` no aprobada · `503` |
| POST | `/api/v1/subscriptions` | `{ planId, billing: { name, email }, payment: { token } }` | Precio del plan | `201` · `402` · `503` |
| POST | `/api/v1/subscriptions/renew` | `{ token, email }` | Precio del plan actual | `200` · `402` · `503` |
| POST | `/api/v1/auth/register` | `{ ..., planId, payment: { token } }` | Precio del plan, antes de crear la empresa | `201` · `402` · `503` |

En todos los casos `token` es el id del PaymentMethod de prueba (`pm_...`). Configuración: la llave secreta de prueba se guarda con `dotnet user-secrets set "Stripe:SecretKey" "sk_test_..."` o en la variable `Stripe__SecretKey`; la llave publicable, en `VITE_STRIPE_PUBLISHABLE_KEY`. La llave secreta nunca se versiona en Git. Los cobros se hacen en soles (`Stripe:Currency = pen`).

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

| Deployment Item | Web Application | RESTful API |
| :--- | :--- | :--- |
| Repositorio | `compucare-webapp` (rama `dev`) | `compucare-platform` (rama `develop`) |
| Hosting | Azure Static Web Apps (despliegue automático con GitHub Actions) | Azure App Service con imagen Docker del Azure Container Registry |
| Configuración de pagos | `VITE_STRIPE_PUBLISHABLE_KEY` (`pk_test_`) en `.env.production` | `Stripe__SecretKey` (`sk_test_`) en la configuración de App Service |
| URL pública | [Web App](https://white-hill-0d2509f1e.6.azurestaticapps.net) | [API (`GET /plans`)](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/api/v1/plans) · [Scalar](https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1) |
| Estado | Publicado y operativo (30/11/2026) | Publicado y operativo (30/11/2026) |

La base de datos MySQL no requirió migraciones nuevas: el esquema es el mismo de la Entrega 3.

#### 5.2.4.8. Team Collaboration Insights during Sprint

En el Sprint 4 (TB2) los cuatro integrantes registraron commits en `compucare-webapp`, `compucare-platform`, `compucare-website` y `compucare-report`, mediante ramas `feature/*` fusionadas con Pull Requests. Diaz Caruzo, Edgard aportó las piezas de la pasarela de pagos y las mejoras de la Landing Page; Miranda Romero, Sergio, el nuevo video About-the-Product, y Yauri Barrios, Antony, el cambio de proveedor a Stripe y la publicación en Azure. En el informe, las secciones se registraron en la rama `docs/final-report`, integrada con el PR #29; Yauri Barrios, Antony subió también las secciones de Miranda Romero, Sergio. Capturas de *Insights → Contributors* al cierre del TB2:

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

---


### 5.3. Validation Interviews
En esta sección se documenta el proceso de validación final con usuarios reales de nuestros dos segmentos objetivos: Responsables de la empresa y Empleados.

#### 5.3.1. Diseño de Entrevistas

Las entrevistas de validación comprueban si la Web Application y la Landing Page de CompuCare resuelven los problemas detectados en las entrevistas de needfinding (sección 2.2). Combinan una **prueba de usabilidad moderada**, en la que el entrevistado realiza tareas reales en la aplicación, con una **entrevista semiestructurada** sobre su experiencia.

**Condiciones de la sesión**

| Aspecto | Detalle |
| :--- | :--- |
| Duración | Entre 5 y 10 minutos por entrevistado (promedio de 7 minutos) |
| Modalidad | Presencial o remota (Google Meet / Microsoft Teams), con pantalla compartida |
| Registro | Grabación en video con consentimiento del entrevistado y notas del moderador |
| Entorno | Landing Page y Web Application publicadas, con las cuentas de prueba del Anexo G. Los pagos se hacen con las tarjetas de prueba de Stripe del Anexo H (modo test; nunca con tarjetas reales) |
| Participantes | Al menos un entrevistado por segmento: Responsable de empresa (Segmento 1), Empleado (Segmento 2) y Técnico de soporte |
| Roles del equipo | Un moderador guía la sesión y lee las tareas; un observador registra tiempos, errores y comentarios |

**Métricas registradas por tarea**

- **Éxito:** la tarea se completa sin ayuda, con ayuda o no se completa.
- **Tiempo:** minutos y segundos desde que se lee la tarea hasta que se termina.
- **Errores:** acciones equivocadas o pantallas visitadas por error.
- **Facilidad percibida:** del 1 (muy difícil) al 5 (muy fácil), preguntada al final de cada tarea.

**Preguntas de apertura (todos los segmentos)**

1. ¿Cuál es tu rol en la empresa y cuánto tiempo llevas en él?
2. Cuando una computadora de tu oficina falla, ¿cómo se resuelve hoy el problema?
3. Al ver la Landing Page por primera vez, ¿qué crees que ofrece CompuCare y para quién es?

**Segmento 1 — Responsable de empresa** (cuenta `admin@mype.pe`)

*Escenario:* "Eres el administrador de una pequeña empresa que contrató CompuCare para el mantenimiento de sus computadoras."

| N.° | Tarea | User Stories validadas |
| :---: | :--- | :--- |
| T1 | En la Landing Page, compara los planes y elige el que mejor se ajusta a una empresa de 10 computadoras. | US-04 |
| T2 | Inicia sesión y dime cuántas horas de soporte y visitas preventivas te quedan este mes. | US-02, US-28 |
| T3 | Revisa la cotización pendiente, apruébala y págala con la tarjeta de prueba de Stripe. | US-24, US-25, US-27 |
| T4 | Registra una nueva laptop, ubícala en una sede y asígnala a un empleado. | US-10, US-11, US-33 |
| T5 | Consulta el historial de atenciones de la impresora Epson. | US-12 |
| T6 | Agenda un mantenimiento preventivo para la próxima semana. | US-21 |

Preguntas posteriores:

4. ¿La información de horas y visitas disponibles es suficiente para controlar el uso de tu plan? ¿Qué agregarías?
5. Antes de aprobar una cotización, ¿tenías claro qué se iba a cambiar y cuánto costaba? ¿Qué te daría más confianza?
6. ¿Te pareció seguro y claro pagar dentro de la plataforma? ¿Preferirías otro medio de pago?
7. ¿El historial del equipo te ayudaría a decidir cuándo reemplazar una computadora? ¿Por qué?

**Segmento 2 — Empleado** (cuenta `empleada@mype.pe`)

*Escenario:* "Trabajas en una empresa que usa CompuCare. Tu computadora no enciende la pantalla desde esta mañana."

| N.° | Tarea | User Stories validadas |
| :---: | :--- | :--- |
| T1 | Inicia sesión y reporta la falla de tu computadora. | US-02, US-13 |
| T2 | Indica en qué estado está tu solicitud y quién la atenderá. | US-14 |
| T3 | Busca una solicitud anterior que ya fue atendida. | US-16 |
| T4 | Cancela una solicitud que todavía no tiene técnico asignado. | US-15 |
| T5 | Cambia tu número de teléfono en tu perfil. | US-34 |

Preguntas posteriores:

8. ¿Reportar la falla fue más rápido que avisarle a tu jefe o buscar un técnico por tu cuenta? ¿Por qué?
9. ¿Sentiste que el técnico tendría toda la información necesaria sin volver a preguntarte?
10. ¿Te enteraste a tiempo de lo que pasaba con tu solicitud? ¿Cómo te gustaría recibir esos avisos?

**Técnico de soporte** (cuenta `tecnico@unilink.pe`)

| N.° | Tarea | User Stories validadas |
| :---: | :--- | :--- |
| T1 | Revisa tus asignaciones e inicia el diagnóstico de la solicitud más antigua. | US-17, US-18 |
| T2 | Envía una cotización por un repuesto de S/ 150. | US-23 |
| T3 | Registra el informe técnico y cierra la solicitud con 1 hora de trabajo. | US-19, US-20 |

Preguntas posteriores:

11. ¿El informe técnico pide la información que normalmente registras? ¿Falta o sobra algo?
12. ¿Enviar la cotización desde la plataforma agiliza la aprobación del cliente frente a hacerlo por WhatsApp o llamada?

**Preguntas de cierre (todos los segmentos)**

13. Del 1 al 5, ¿qué tan fácil fue usar CompuCare en general?
14. ¿Qué fue lo más útil y qué fue lo más confuso?
15. Si pudieras cambiar una sola cosa, ¿cuál sería?
16. ¿Recomendarías CompuCare a otra empresa? ¿Por qué?

#### 5.3.2. Registro de Entrevistas

Cada entrevista se registra con la misma ficha. Los problemas de usabilidad detectados se consolidan en la sección 5.3.3.

**Entrevista 1 — Segmento 2: Empleado (Mariano Sanchez)**

| Campo | Detalle |
| :--- | :--- |
| Entrevistado | Favio Mariano Sanchez Borda, analista de operaciones en una MYPE |
| Entrevistador | Miranda Romero, Sergio |
| Segmento | Segmento 2 — Empleado |
| Fecha y duración | 30/11/2026 · 6:54 minutos |
| Modalidad | Virtual |
| Evidencia | [Ver entrevista en YouTube](https://youtu.be/ieqd-MLM1io) |
| Tareas realizadas | Comprensión de la propuesta en la Landing Page, reporte de una falla, seguimiento del estado y del técnico asignado, cancelación de una solicitud sin técnico y consulta del historial de atenciones |

**Resumen de validación:** El entrevistado comprendió con claridad la propuesta de CompuCare desde la Landing Page y valoró su rapidez frente al proceso informal actual: reportar una falla le tomó menos de un minuto, frente a las horas que hoy se pierden coordinando por WhatsApp o llamadas. Calificó la facilidad de uso entre 4,5 y 5 sobre 5, y destacó que puede ver el estado de la solicitud y el técnico asignado, así como cancelar rápidamente una solicitud que aún no tiene técnico. Como oportunidades de mejora señaló hacer más visible el filtro del historial de atenciones, enviar notificaciones proactivas por WhatsApp o correo y permitir adjuntar fotos o clips cortos, además de pedir datos más precisos del equipo (especificaciones y cables) para mejorar el diagnóstico previo.

**Entrevista 2 — Segmento 2: Empleado (Ingrid Torres)**

| Campo | Detalle |
| :--- | :--- |
| Entrevistado | Ingrid Torres, empleada de una empresa |
| Entrevistador | Diaz Caruzo, Edgard |
| Segmento | Segmento 2 — Empleado |
| Fecha y duración | 30/11/2026 · 10:03 minutos |
| Modalidad | Virtual |
| Evidencia | [Ver entrevista en YouTube](https://youtu.be/Y35zWBgc14w) |
| Tareas realizadas | Comprensión de la propuesta, reporte de una falla, registro de la información del problema y consulta del estado de la solicitud |

**Resumen de validación:** La entrevistada comprendió la propuesta de CompuCare y comentó su experiencia con los problemas técnicos que se presentan en el uso cotidiano de una computadora. Se abordó la importancia de reportar una falla rápidamente, registrar bien la información del problema y consultar después el estado de la solicitud. También se evaluó la utilidad de conocer al técnico asignado, contar con un historial de problemas y reparaciones, y tener toda la información de soporte centralizada en una sola plataforma. Finalmente, dio su opinión sobre la facilidad de usar una plataforma web frente a medios tradicionales como llamadas o mensajes, y sobre características que podrían mejorar el servicio.

**Entrevista 3 — Segmento 1: Responsable de empresa (Keyla Suarez)**

| Campo | Detalle |
| :--- | :--- |
| Entrevistado | Keyla Suarez, administradora de una pequeña empresa |
| Entrevistador | Yauri Barrios, Antony |
| Segmento | Segmento 1 — Responsable de empresa |
| Fecha y duración | 30/11/2026 · 5:24 minutos |
| Modalidad | Virtual |
| Evidencia | [Ver entrevista en YouTube](https://youtu.be/ZXdyg9CuKzs) |
| Tareas realizadas | Elección de un plan en la Landing Page, consulta de horas y visitas disponibles, aprobación y pago de una cotización con la tarjeta de prueba de Stripe, registro y asignación de una laptop, historial de un equipo y programación de un mantenimiento preventivo |

**Resumen de validación:** La entrevistada explicó que su empresa no tiene un área de TI: depende de técnicos que tardan días en atender y conoce el costo de los repuestos recién al final. En la prueba eligió sin dificultad el plan Empresarial para una empresa de diez computadoras, encontró en el Panel las horas de soporte y visitas preventivas disponibles, aprobó y pagó una cotización con la tarjeta de prueba, registró una laptop y la asignó a un empleado, revisó el historial de la impresora y agendó un mantenimiento preventivo. Calificó la facilidad de uso con 4 sobre 5 y destacó tener equipos, técnicos y gastos en un solo lugar; dijo que recomendaría CompuCare. Como mejoras sugirió hacer más visible el botón para asignar equipos, agregar un resumen mensual del consumo de horas, mostrar el diagnóstico o una foto de la pieza en las cotizaciones y aceptar pagos con Yape con emisión de factura.

**Entrevista 4 — Técnico de soporte (Paul Mendoza)**

| Campo | Detalle |
| :--- | :--- |
| Entrevistado | Paul Mendoza, técnico de soporte informático |
| Entrevistador | Okuhama Diaz, Matthew |
| Segmento | Técnico de soporte |
| Fecha y duración | 30/11/2026 · 5:09 minutos |
| Modalidad | Virtual |
| Evidencia | [Ver entrevista en YouTube](https://www.youtube.com/watch?v=97puUqYqoVA) |
| Tareas realizadas | Revisión de las asignaciones e inicio del diagnóstico (T1), envío de una cotización por un repuesto (T2) y registro del informe técnico con cierre de la solicitud (T3) |

**Resumen de validación:** La entrevista evaluó la facilidad de uso de CompuCare desde la perspectiva del técnico que atiende a las pequeñas empresas suscritas. Se validó la organización de las solicitudes de soporte asignadas, la claridad de los planes y del control de las horas disponibles de cada empresa, y el seguimiento de las reparaciones. Asimismo, se consideró la importancia de que el cliente apruebe las cotizaciones desde la plataforma, lo que mejora el control de los gastos de mantenimiento informático y evita coordinar los precios por mensajes o llamadas.

**Resultados por tarea**

| Segmento | Tarea | Éxito | Tiempo | Errores | Facilidad (1-5) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Responsable de empresa | T1 a T6 | 6 de 6 tareas completadas sin ayuda | ≈ 3 min en total | 1 (búsqueda del botón para asignar el equipo en T4) | 4 |
| Empleado | T1 a T5 | 5 de 5 tareas completadas sin ayuda | Menos de 1 min para reportar la falla (T1); ≈ 3 min en total | 1 (filtro del historial poco visible en T3) | 4,5 |
| Técnico de soporte | T1 a T3 | 3 de 3 tareas completadas sin ayuda | ≈ 2 min en total | 0 | 4,5 |

Resultados consolidados de las entrevistas 1 a 4: el Segmento 1 corresponde a la entrevista 3; el Segmento 2, a las entrevistas 1 y 2, y el técnico de soporte, a la entrevista 4. Las mejoras sugeridas (botón de asignación más visible, filtro del historial, notificaciones por correo o WhatsApp, fotos adjuntas al reporte y resumen mensual de horas) se priorizan en la sección 5.3.3.

#### 5.3.3. Evaluaciones según heurísticas

Para evaluar la usabilidad de la plataforma Web de CompuCare durante las entrevistas de validación, hemos aplicado las 10 Heurísticas de Jakob Nielsen. Los problemas encontrados fueron clasificados según la siguiente escala de severidad:
* **0:** No es un problema de usabilidad.
* **1:** Problema cosmético (se soluciona si hay tiempo).
* **2:** Problema menor (baja prioridad).
* **3:** Problema mayor (alta prioridad, debe solucionarse).
* **4:** Catástrofe de usabilidad (imperativo solucionarlo antes del lanzamiento).

**Tabla de Evaluación de User Experience según Heurísticas (Anexo D):**

| ID | Problema de Usabilidad Encontrado (Fricción) | Heurística Violada | Nivel de Severidad (0-4) | Solución Propuesta (Acción a tomar) |
| :---: | :--- | :--- | :---: | :--- |
| **01** | Tras registrar un nuevo ticket de soporte, la pantalla se recargaba sin mostrar un mensaje claro de éxito, dejando al empleado con la duda de si se envió. | #1: Visibilidad del estado del sistema. | **3** | Implementar un componente *Toast* o *Snackbar* (Notificación flotante) de color verde que confirme: "Ticket #1042 creado con éxito". |
| **02** | Al momento de crear un ticket, si el empleado se equivocaba de equipo, no tenía un botón visible para "Cancelar" o retroceder sin perder todo el texto redactado. | #3: Control y libertad del usuario. | **3** | Agregar un botón secundario de "Cancelar" o "Descartar cambios" junto al botón principal de "Enviar Ticket". |
| **03** | En el dashboard del Administrador, el botón para "Aprobar" o "Rechazar" una cotización adicional era muy pequeño y del mismo color que el texto normal. | #8: Diseño estético y minimalista. | **2** | Cambiar el diseño de las acciones de cotización usando botones primarios (Verde para Aprobar, Rojo para Rechazar) según el *Style Guide*. |
| **04** | Algunos mensajes de error del formulario de tickets mostraban códigos técnicos (ej. "Error 400: Bad Request") en lugar de lenguaje claro. | #2: Relación entre el sistema y el mundo real. | **2** | Mapear las respuestas del API para mostrar alertas amigables al usuario final, como: "Por favor, completa la ubicación del equipo". |
| **05** | Los administradores tenían que recordar el número de serie exacto de la computadora para buscar su historial, lo cual era difícil de memorizar. | #6: Reconocimiento antes que recuerdo. | **2** | Implementar un menú desplegable con los nombres asignados a los equipos (ej. "Laptop de Camila - Diseño") además del número de serie. |
| **06** | En la vista de equipos, el botón para asignar una laptop a un empleado no se encontraba a primera vista (entrevista 3). | #6: Reconocimiento antes que recuerdo. | **2** | Mostrar la acción "Asignar" directamente en la fila de cada equipo, junto a "Historial". |
| **07** | El filtro del historial de atenciones pasadas era poco visible para el empleado (entrevista 1). | #7: Flexibilidad y eficiencia de uso. | **1** | Ubicar el filtro de estado encima de la lista de solicitudes y marcar el filtro activo. |
| **08** | El usuario solo conoce los cambios de su solicitud si entra a la plataforma (entrevistas 1 y 2). | #1: Visibilidad del estado del sistema. | **2** | Enviar avisos por correo o WhatsApp cuando se asigna el técnico, se emite una cotización o se cierra la solicitud. |
| **09** | El reporte de una falla no permite adjuntar fotos ni datos precisos del equipo, lo que obliga al técnico a volver a preguntar (entrevistas 1 y 4). | #5: Prevención de errores. | **2** | Permitir adjuntar fotos o clips cortos y mostrar las especificaciones del equipo en el reporte. |
| **10** | El responsable no tiene un resumen mensual para comparar el consumo de horas entre meses (entrevista 3). | #8: Diseño estético y minimalista. | **1** | Agregar al Panel un resumen mensual de horas y visitas consumidas. |

Las filas 01 a 05 provienen de la primera ronda de entrevistas; las filas 06 a 10, de las entrevistas de validación del TB2 (sección 5.3.2).

---

### 5.4. Video About-the-Product
El video **About-the-Product** es una presentación comercial dirigida a nuestros clientes objetivo. Explicamos de manera dinámica la propuesta de valor de CompuCare, mostrando escenarios reales donde las computadoras fallan y cómo nuestra plataforma soluciona el problema.

* **YouTube:** [Ver video About-the-Product](https://www.youtube.com/watch?v=krseuLSyXZ0). Está incrustado en la [Landing Page](https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/) y en el inicio de sesión de la [Web App](https://white-hill-0d2509f1e.6.azurestaticapps.net/login).
* **Duración:** 2:33 min.
* **Versión del Sprint 3:** [YouTube](https://www.youtube.com/watch?v=J7qtlBXiPPU) (5:12 min).

<p align="center">
  <img src="./assets/about-the-product.jpg" alt="Captura del video About-the-Product: Landing Page de CompuCare con los planes Básico, Empresarial e Integral" width="560" />
</p>

---

# Conclusiones

## Conclusiones y recomendaciones

**Conclusiones**

1. CompuCare cubre de extremo a extremo el ciclo de soporte técnico por suscripción: el registro de la empresa y la contratación del plan, el reporte de fallas, la asignación de técnicos, el diagnóstico, las cotizaciones adicionales, el descuento de horas y el historial de cada equipo. Las 35 user stories del backlog están alineadas con lo que la Web App implementa; solo cinco (US-06, US-07, US-09, US-22 y US-29) siguen pendientes.
2. Organizar el frontend y la RESTful API por *Bounded Contexts* permitió repartir el trabajo por contexto y proteger las reglas del negocio en el servidor. Un ejemplo es la regla entre BC04 y BC05 detectada en el Sprint 2: hoy la API impide cerrar un ticket con una cotización pendiente o rechazada (`409 Conflict`).
3. Con la publicación en Azure (Static Web Apps y App Service) y GitHub Pages, los tres productos son accesibles desde internet y pueden validarse con las cuentas de prueba de cada segmento (Anexo G).
4. La pasarela Stripe en modo test reemplaza el pago simulado por un cobro real de prueba. La tarjeta solo viaja a Stripe y CompuCare guarda el identificador del pago como comprobante, lo que reduce el riesgo de manejar datos de tarjetas. Separar la pasarela en un puerto (`IPaymentGateway`) permitió cambiar de Culqi a Stripe sin modificar el dominio.
5. La internacionalización ES/EN cubre todas las vistas y los mensajes de error de la API, que llegan en el idioma elegido por el usuario.

**Recomendaciones**

1. Renovar periódicamente las llaves de prueba de Stripe y mantener la llave secreta solo en la configuración de Azure, nunca en el repositorio.
2. Guardar un registro de pagos por suscripción (tabla de pagos con el identificador del cargo) para que los cobros de planes también tengan comprobante consultable.
3. Ampliar los reportes del Dashboard con el consumo de horas por sede y por equipo, para que el administrador anticipe la renovación del plan.
4. Repartir el desarrollo para que todos los integrantes registren commits en la Web App y la RESTful API, y mantener la revisión por Pull Requests antes de fusionar.
5. Monitorear la entrega de los correos SMTP (contraseñas temporales y recuperación de acceso) para detectar rebotes a tiempo.

## Video About-the-Team

El video **About-the-Team** presenta al equipo UniLink, el proceso de trabajo por sprints y la demostración de las funcionalidades de cada integrante.

* **YouTube:** [Ver video About-the-Team](https://www.youtube.com/watch?v=2y2DW9pUyg8).
* **Reunión del equipo:** sesión de trabajo del equipo UniLink en clase.

<p align="center">
  <img src="./assets/reunion-equipo.webp" alt="Reunión de trabajo del equipo UniLink en clase" width="480" />
</p>

# Bibliografía

- GitHub. (s. f.). *GitHub Docs*. https://docs.github.com/
- Gothelf, J. y Seiden, J. (2021). *Lean UX: Creating Great Products with Agile Teams* (3.ª ed.). O'Reilly Media.
- Microsoft. (s. f.). *ASP.NET Core documentation*. https://learn.microsoft.com/aspnet/core/
- Microsoft. (s. f.). *Entity Framework Core documentation*. https://learn.microsoft.com/ef/core/
- Microsoft. (s. f.). *Azure Static Web Apps documentation*. https://learn.microsoft.com/azure/static-web-apps/
- Netlify. (s. f.). *Netlify Documentation*. https://docs.netlify.com/
- Pinia. (s. f.). *Pinia Documentation*. https://pinia.vuejs.org/
- PrimeVue. (s. f.). *PrimeVue Documentation*. https://primevue.org/
- Stripe. (s. f.). *Stripe Documentation: PaymentIntents, Stripe.js y tarjetas de prueba*. https://docs.stripe.com/
- Vite. (s. f.). *Vite Documentation*. https://vite.dev/
- Vue.js. (s. f.). *Vue.js Guide*. https://vuejs.org/
- Vue I18n. (s. f.). *Vue I18n Documentation*. https://vue-i18n.intlify.dev/
- Vue Router. (s. f.). *Vue Router Documentation*. https://router.vuejs.org/
- UniLink. (2026). *CompuCare Landing Page* [Repositorio de software]. GitHub. https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website
- UniLink. (2026). *CompuCare Web Application* [Repositorio de software]. GitHub. https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp
- UniLink. (2026). *CompuCare Platform* [Repositorio de software]. GitHub. https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform
- UniLink. (2026). *CompuCare Project Report* [Repositorio de documentación]. GitHub. https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report

# Anexos

**Anexo A. Repositorios de código**  
Frontend: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp  
RESTful API: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform  
Landing Page: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website  
Informe: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report

**Anexo B. Pull Requests de Service Requests (BC04)**  
Web App: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/8  
RESTful API: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/pull/5  
Versión del Sprint 2: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old/pull/3

**Anexo C. Pull Requests de internacionalización ES/EN**  
Web App: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/pull/6  
Versión del Sprint 2: https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-web-app-old/pull/5

**Anexo D. Pruebas funcionales**  
Capturas del entorno local de prueba (creación del ticket, asignación, cotización e intervención) y de la compilación en GitHub Actions.

<p align="center">
  <img src="./assets/evidencias/anx-crear-ticket.png" alt="Formulario para reportar una falla" width="760" />
</p>

<p align="center"><em>Creación de ticket: el empleado elige el equipo, la categoría y describe la falla.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-admin-tickets.png" alt="Asignación de técnico" width="760" />
</p>

<p align="center"><em>Asignación: el administrador de UniLink elige el técnico del ticket pendiente.</em></p>

<p align="center">
  <img src="./assets/evidencias/anx-cotizar.png" alt="Formulario de cotización de repuestos" width="760" />
</p>

<p align="center"><em>Cotización: el técnico registra los repuestos y su costo.</em></p>

<p align="center">
  <img src="./assets/evidencias/anx-intervencion.png" alt="Informe técnico del ticket" width="760" />
</p>

<p align="center"><em>Intervención: con la cotización aprobada, el técnico registra el diagnóstico, el trabajo y las horas.</em></p>

<p align="center">
  <img src="./assets/evidencias/s3-actions-webapp.png" alt="Compilación de la Web App en GitHub Actions" width="760" />
</p>

<p align="center"><em>Compilación: el job <em>Build and Deploy</em> de la Web App termina con éxito.</em></p>

**Anexo E. Despliegue**  
Landing Page: https://upc-pre-202620-1asi0730-8093-unilink.github.io/compucare-website/  
Frontend Web Application: https://white-hill-0d2509f1e.6.azurestaticapps.net  
RESTful API (URL base): `https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/api/v1`  
Documentación de la API (Scalar): https://compucare-platform-f0brhkh5eff7b5d4.westus-01.azurewebsites.net/scalar/v1

**Anexo F. Colaboración**  
*Insights → Contributors* de los cuatro repositorios: [Landing Page](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-website/graphs/contributors) · [Web Application](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-webapp/graphs/contributors) · [RESTful API](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-platform/graphs/contributors) · [Informe](https://github.com/upc-pre-202620-1asi0730-8093-UniLink/compucare-report/graphs/contributors)  

**Landing Page** (`compucare-website`)

<p align="center"><img src="./assets/insights/insights-compucare-website.png" alt="Insights → Contributors de compucare-website" width="400"></p>

**Web Application** (`compucare-webapp`)

<p align="center"><img src="./assets/insights/insights-compucare-webapp.png" alt="Insights → Contributors de compucare-webapp" width="490"></p>

**RESTful API** (`compucare-platform`)

<p align="center"><img src="./assets/insights/insights-compucare-platform.png" alt="Insights → Contributors de compucare-platform" width="490"></p>

**Informe** (`compucare-report`)

<p align="center"><img src="./assets/insights/insights-compucare-report.png" alt="Insights → Contributors de compucare-report" width="400"></p>

**Anexo G. Usuarios de prueba por segmento**  
Todas las cuentas son ficticias y existen en la base de datos de Azure usada por la versión publicada ([Web App](https://white-hill-0d2509f1e.6.azurestaticapps.net)). Contraseña común: `Demo-i5kXZpR9aB!`.

| Segmento / rol | Rol en la API | Correo | Nombre | Empresa | Para probar |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Segmento 1 — Responsable de empresa | `admin` | `admin@mype.pe` | María Fernández | CompuCare demo company (RUC 20123456789) | Sedes, equipos, empleados, suscripción, mantenimientos, aprobar y pagar cotizaciones |
| Segmento 1 — Responsable de empresa | `admin` | `gerencia@andina.pe` | Rosa Mendoza | Bodega Andina S.A.C. (RUC 20601234567) | Lo mismo, con aislamiento respecto a la otra empresa |
| Segmento 2 — Empleado | `employee` | `empleada@mype.pe` | Ana Quispe | CompuCare demo company | Reportar fallas de sus equipos y seguir sus tickets |
| Segmento 2 — Empleado | `employee` | `carlos.ramos@mype.pe` | Carlos Ramos | CompuCare demo company | Ídem (tickets #2 y #6) |
| Segmento 2 — Empleado | `employee` | `lucia.torres@mype.pe` | Lucía Torres | CompuCare demo company | Ídem (ticket #3, pausado) |
| Segmento 2 — Empleado | `employee` | `jorge.salas@mype.pe` | Jorge Salas | CompuCare demo company | Ídem (tickets #4 y #5) |
| Segmento 2 — Empleado | `employee` | `pedro.huaman@andina.pe` | Pedro Huamán | Bodega Andina S.A.C. | Ídem, en la segunda empresa |
| UniLink — Técnico | `technician` | `tecnico@unilink.pe` | Diego Paredes | UniLink | Iniciar diagnóstico, cotizar y cerrar sus tickets |
| UniLink — Administrador | `sysadmin` | `soporte@unilink.pe` | Soporte UniLink | UniLink | Ver todos los tickets y cotizaciones, asignar técnicos |
| Visitante | — | — | — | — | Landing Page y registro de una empresa nueva (por ejemplo, Ferretería El Sol E.I.R.L., RUC 20512345678) |

**Anexo H. Tarjetas de prueba de Stripe (modo test)**
Solo funcionan con las llaves de prueba de Stripe (`pk_test_` / `sk_test_`); nunca se usan tarjetas reales. Para todas se puede usar cualquier fecha de vencimiento futura (por ejemplo, 12/34) y cualquier CVC de 3 dígitos.

| Resultado | Tarjeta |
| :--- | :--- |
| Aprobada (Visa) | 4242 4242 4242 4242 |
| Aprobada (Mastercard) | 5555 5555 5555 4444 |
| Rechazada: fondos insuficientes | 4000 0000 0000 9995 |
| Rechazada: rechazo genérico | 4000 0000 0000 0002 |

Fuente: Stripe, *Testing* (https://docs.stripe.com/testing).
