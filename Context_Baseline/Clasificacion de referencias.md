# Base de contexto: clasificación de referencias

Revisión de los 18 artículos de la base (14 dic. 2026): originales en `Papers_PDF/` y versión en Markdown en `Context_Baseline/Markdown/`. Para cada uno se comprobó en el PDF el título, la versión y el resumen, y se clasificó según lo que aporta al marco GEM, ya acotado a archivos de contexto y skills.

## Categorías

| # | Categoría | Para qué sirve en la propuesta |
| --- | --- | --- |
| 1 | Motivación y posicionamiento | Planteamiento del problema; marcos de ingeniería en los que se apoya GEM |
| 2 | Evidencia empírica | Afirmaciones de la Justificación: los componentes sin evaluar no ayudan o perjudican |
| 3 | Caracterización de componentes | Objetivo 1: qué contienen los archivos de contexto y las skills, cómo se usan y cómo fallan |
| 4 | Diseño del marco y compuerta humana | Objetivo 2: ciclo de vida, roles, compuertas, paquete de evidencia, trazabilidad |
| 5 | Generación y diseño de componentes | Diseñador de contratos y generador: cómo escribir un buen archivo de contexto o una buena skill |
| 6 | Auditoría estática y seguridad | Validador estático y escaneo de componentes de terceros |
| 7 | Protocolo de evaluación pareada | Banco de evaluación, diseño experimental, benchmarks y métricas |
| 8 | Mejora y optimización | Proponente de mejoras y líneas base de mejora (C4, C5) |

## Matriz de clasificación

● uso principal · ○ uso secundario

| Documento | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Promptware Engineering | ● | | | ○ | ○ | | | |
| Agentic Software Engineering (SASE) | ● | | | ○ | | | | |
| Harness Engineering for Language Agents | ● | | | | | | ○ | |
| SoK: Agentic Skills | ● | | ○ | | | ○ | ○ | |
| Agent Skills for LLMs (Xu y Yan) | ● | | | ○ | | ○ | | |
| SkillsBench | | ● | | | ○ | | ● | ○ |
| SWE-Skills-Bench | | ● | | | ○ | | ● | |
| Evaluating AGENTS.md | | ● | | | ○ | | ● | |
| What Prompts Don't Say | | ○ | | | ● | | | ○ |
| Configuring Agentic AI Coding Tools | ○ | | ● | | | | | |
| Agent READMEs | | ○ | ● | | ○ | | | |
| Papersmith | ○ | | | ● | | | | |
| SkillGen | | | | | ● | | ● | ○ |
| SkillReducer | | | ○ | | ○ | ○ | | ● |
| Why Static Skill Inconsistencies… | | ○ | | | | ● | ○ | ○ |
| Agent Skills in the Wild | | ○ | | | | ● | | |
| Towards Secure Agent Skills | | | | ○ | | ● | | |
| MalSkillBench | | | | | | ● | ○ | |

## Fichas

### 1 · Motivación y posicionamiento

**Promptware Engineering: Software Engineering for LLM Prompt Development**
Chen, Z., Wang, C., Sun, W., Yang, G., Liu, X., Zhang, J. M. y Liu, Y. arXiv:2503.02400v1 (mar. 2025).
- *Propósito:* adaptar la ingeniería de software al desarrollo de prompts, frente a la "crisis del promptware" (desarrollo ad hoc por ensayo y error).
- *Aporte:* ciclo de requisitos, diseño, implementación, pruebas, depuración y evolución de prompts.
- *Uso en GEM:* marco conceptual del que GEM es una concreción para archivos de contexto y skills; justifica tratarlos como software con ciclo de vida.

**Agentic Software Engineering: Foundational Pillars and a Research Roadmap**
Hassan, A. E., Li, H., Lin, D., Adams, B., Chen, T.-H., Kashiwa, Y. y Qiu, D. *ACM TOSEM* (2026). DOI 10.1145/3861334.
- *Propósito:* visión SASE (Structured Agentic Software Engineering), con la dualidad "SE para humanos" y "SE para agentes".
- *Aporte:* el Agent Command Environment, donde las personas supervisan agentes mediante paquetes como los Merge-Readiness Packs.
- *Uso en GEM:* posicionamiento; los Merge-Readiness Packs son el antecedente directo del **paquete de evidencia** de la compuerta de revisión.

**Harness Engineering for Language Agents: The Harness Layer as Control, Agency, and Runtime**
He, C., Zhou, X., Wang, D., Xu, H., Liu, W. y Miao, C. Preprints.org 202603.1756.v2 (abr. 2026). Sin revisión por pares.
- *Propósito:* tratar el harness como objeto de estudio y descomponerlo en control, agencia y runtime (CAR).
- *Aporte:* auditoría de 63 trabajos; muchas ganancias reportadas dependen del harness y no solo del modelo; propone HarnessCard como ficha de reporte.
- *Uso en GEM:* sitúa los archivos de contexto y las skills en la capa de control; justifica fijar el harness entre condiciones; HarnessCard puede adoptarse para reportar los experimentos.

**SoK: Agentic Skills — Beyond Tool Use in LLM Agents**
Jiang, Y., Li, D., Deng, H., Ma, B., Wang, X., Wang, Q. y Yu, G. arXiv:2602.20867v1 (feb. 2026).
- *Propósito:* sistematizar la capa de skills a lo largo de su ciclo de vida (descubrimiento, práctica, destilación, almacenamiento, composición, evaluación y actualización).
- *Aporte:* siete patrones de diseño, taxonomía representación × alcance, caso ClawHavoc (~1.200 skills maliciosas) y revisión de evaluación determinista.
- *Uso en GEM:* posicionamiento y vocabulario; etapas de ciclo de vida que GEM operacionaliza.

**Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward**
Xu, R. y Yan, Y. arXiv:2602.12430v1 (feb. 2026).
- *Propósito:* revisión del paradigma de skills: arquitectura (SKILL.md, divulgación progresiva), adquisición, despliegue y seguridad.
- *Aporte:* Skill Trust and Lifecycle Governance Framework, un modelo de permisos en cuatro niveles basado en compuertas; siete retos abiertos.
- *Uso en GEM:* posicionamiento; antecedente de compuertas por nivel de confianza.
- *Ojo:* el dato del 26,1% de skills vulnerables lo toma de Liu et al. (*Agent Skills in the Wild*); hay que citar la fuente primaria.

### 2 y 7 · Evidencia empírica y protocolo de evaluación pareada

**SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks**
Li, X., Liu, Y., Chen, W., You, B. et al. arXiv:2602.12670v4 (jun. 2026).
- *Propósito:* medir si las skills ayudan, con 87 tareas en 8 dominios y verificadores deterministas.
- *Hallazgos (v4):* las skills curadas suben la tasa de aprobación de 33,9% a 50,5% (+16,6 pp) en 18 configuraciones. Las skills focalizadas (≤3 módulos) superan a los paquetes grandes. Las skills autogeneradas quedan **por debajo** de no usar skills (−8,1 a −11,5 pp en 3 configuraciones).
- *Uso en GEM:* evidencia central (H1); benchmark para los dominios de software y ciencia; su condición autogenerada es el antecedente de C1; "menos módulos, mejor" es una pauta para el generador.

**SWE-Skills-Bench: Do Agent Skills Actually Help in Real-World Software Engineering?**
Han, T., Zhang, Y., Song, W., Shang, Y., Fang, C., Chen, Z., Sun, Y. y Hu, L. arXiv:2603.15401v2 (oct. 2026).
- *Propósito:* probar skills individuales antes de instalarlas, con 98 skills públicas y requisitos reales por repositorio.
- *Hallazgos (v2):* 3.920 evaluaciones pareadas en 4 configuraciones. 92 de 98 skills no tienen efecto significativo; la tasa media pasa de 76,6% a 76,9%. Las útiles aportan pasos que el agente omitiría (hasta +17,7 pp); las dañinas lo anclan a sus plantillas y anulan las instrucciones de la tarea (hasta −17,0 pp).
- *Uso en GEM:* evidencia (la utilidad es empírica y depende de la configuración); benchmark del dominio de software; su perfil por skill (Golden, Ineffective, Harmful) sirve como criterio de decisión en la compuerta.

**Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?**
Gloaguen, T., Mündler, N., Müller, M., Raychev, V. y Vechev, M. arXiv:2602.11988v1 (feb. 2026). ICLR 2026.
- *Propósito:* medir si los archivos de contexto ayudan a los agentes de programación.
- *Hallazgos:* los archivos de contexto, generados por LLM o escritos por desarrolladores, tienden a **reducir** la tasa de éxito y suben el costo más de un 20%; los agentes sí siguen sus instrucciones; los requisitos innecesarios hacen las tareas más difíciles.
- *Uso en GEM:* evidencia central para archivos de contexto; **AGENTbench** (138 instancias, 12 repositorios con archivos de contexto de desarrolladores) es el benchmark para ese tipo de componente; pauta de diseño: solo requisitos mínimos.

### 3 · Caracterización de componentes

**Configuring Agentic AI Coding Tools: An Exploratory Study**
Galster, M., Mohsenimofidi, S., Lulla, J. L., Abubakar, M. A., Treude, C. y Baltes, S. arXiv:2602.14690v1 (feb. 2026).
- *Propósito:* identificar los mecanismos de configuración de Claude Code, Copilot, Cursor, Gemini y Codex, y medir su adopción en 2.926 repositorios.
- *Hallazgos:* ocho mecanismos; los archivos de contexto dominan y a menudo son el único; AGENTS.md se vuelve estándar entre herramientas; las skills y los subagentes se adoptan poco y las skills son sobre todo instrucciones estáticas.
- *Uso en GEM:* base del objetivo 1 y **respaldo directo del acotamiento** a archivos de contexto y skills.

**Agent READMEs: An Empirical Study of Context Files for Agentic Coding**
Chatlatanagulchai, W., Li, H., Kashiwa, Y., Reid, B. et al. *ACM TOSEM* 35(11), art. 374 (nov. 2026). DOI 10.1145/3840295.
- *Propósito:* caracterizar 2.303 archivos de contexto de 1.925 repositorios: estructura, mantenimiento y contenido.
- *Hallazgos:* evolucionan como código de configuración, con pequeños añadidos frecuentes; priorizan pruebas (75,9%), implementación (70,8%) y arquitectura (68,1%); rara vez especifican seguridad (14,8%) o rendimiento (14,5%).
- *Uso en GEM:* taxonomía de 16 tipos de instrucción para el contrato de archivos de contexto; modos de fallo (requisitos no funcionales ausentes).

### 4 · Diseño del marco y compuerta humana

**Papersmith: Agent Tutors and Workspace Orchestration for Researcher-Led Scientific Paper Production**
Pérez-Rosero, D. A., Pérez-Aguirre, C. A., Iturriago-Salas, L. M. et al. arXiv:2612.04686v1 (dic. 2026).
- *Propósito:* un marco en que los agentes apoyan al investigador en lugar de reemplazarlo durante la producción de un artículo.
- *Aporte:* compuertas de aprobación con decisión registrada (justificación y fecha), evidencia verificable de forma determinista (citas literales) y orquestación de skills como espacios de trabajo separados.
- *Uso en GEM:* antecedente de diseño para la compuerta de revisión y el registro de decisiones.
- *Ojo:* la validación es un informe cualitativo sin métricas; sirve como referencia de diseño, no como evidencia.

### 5 · Generación y diseño de componentes

**SkillGen: Verified Inference-Time Agent Skill Synthesis**
Ma, Y., Huang, Y., Bao, H., Zhuang, H., Shukla, S., Galley, M., Zhang, X. y Feuerriegel, S. arXiv:2605.10999v1 (may. 2026).
- *Propósito:* sintetizar una skill auditable a partir de trayectorias del agente.
- *Aporte:* inducción contrastiva entre trayectorias exitosas y fallidas; modela la skill como intervención y mide **reparaciones y regresiones** con y sin ella; mejora en casos reservados y se transfiere entre modelos.
- *Uso en GEM:* generador candidato; la métrica de reparaciones y regresiones del banco de evaluación viene de aquí.

**What Prompts Don't Say: Understanding and Managing Underspecification in LLM Prompts**
Yang, C., Shi, Y., Ma, Q., Liu, M. X., Kästner, C. y Wu, T. *Findings of ACL 2026*, pp. 9072–9101.
- *Propósito:* analizar la subespecificación de requisitos en prompts.
- *Hallazgos:* los prompts subespecificados tienen el doble de probabilidad de regresar al cambiar el modelo o el prompt; especificar todo tampoco ayuda siempre, porque los requisitos compiten; los optimizadores estándar aportan poco; la optimización consciente de requisitos mejora un 4,8%.
- *Uso en GEM:* fundamento del **contrato** (escribir los requisitos antes que el componente) y de vigilar regresiones al cambiar de modelo.

### 6 · Auditoría estática y seguridad

**Agent Skills in the Wild: An Empirical Study of Security Vulnerabilities at Scale**
Liu, Y., Wang, W., Feng, R., Zhang, Y., Xu, G., Deng, G., Li, Y. y Zhang, L. arXiv:2601.10338v1 (ene. 2026).
- *Propósito:* primer análisis de seguridad a gran escala de skills (31.132 de dos mercados) con la herramienta SkillScan.
- *Hallazgos:* el 26,1% tiene al menos una vulnerabilidad en 14 patrones; las skills con scripts tienen 2,12 veces más probabilidad de ser vulnerables; el 5,2% sugiere intención maliciosa.
- *Uso en GEM:* fuente primaria del dato del 26,1%; taxonomía y detector para el validador estático.

**Towards Secure Agent Skills: Architecture, Threat Taxonomy, and Security Analysis**
Li, Z., Wu, J., Ling, X., Cui, X. y Luo, T. arXiv:2604.02837v2 (oct. 2026).
- *Propósito:* sistematizar la seguridad del estándar Agent Skills.
- *Aporte:* ciclo de vida en cuatro fases (creación, distribución, despliegue, ejecución); 7 categorías y 19 escenarios de amenaza. Las amenazas más graves son estructurales: no hay frontera entre datos e instrucciones, la confianza es persistente tras una sola aprobación y la declaración de capacidades no se hace cumplir.
- *Uso en GEM:* reglas de seguridad del validador; justifica que los "límites" del contrato se verifiquen y no solo se declaren.

**Why Static Skill Inconsistencies Do Not Equate to Runtime Risks: A Behavioral Analysis of LLM Agent Execution**
Fan, F., Wang, H., Fang, J., Hu, Y., Wu, Y. y Zou, D. arXiv:2610.18927v1 (oct. 2026).
- *Propósito:* medir si las inconsistencias estáticas entre documentación, scripts y configuración de una skill afectan la ejecución.
- *Hallazgos:* 1.182 inconsistencias validadas en 575 skills (más del 64% afectadas). Repararlas mejora el éxito, pero el efecto varía mucho por modelo: los modelos débiles siguen la especificación errónea y los fuertes la corrigen.
- *Uso en GEM:* justifica que el validador estático **no basta** y que toda versión pase por evaluación pareada; su diseño NoSkill / OriginalSkill / FixedSkill es un modelo para medir una mejora.

**MalSkillBench: A Runtime-Verified Benchmark of Malicious Agent Skills**
Guo, W., Zeng, W., Liu, C., Jia, X., Xu, Y., Tang, L., Fang, Y. y Liu, Y. arXiv:2606.07131v1 (jun. 2026).
- *Propósito:* primer benchmark de skills maliciosas verificadas en ejecución (3.944 maliciosas y 4.000 benignas).
- *Hallazgos:* los detectores fallan ante la inyección de prompt y los ataques al plano de control del agente; los escáneres de cadena de suministro y las defensas contra inyección ven cada uno solo la mitad de una skill.
- *Uso en GEM:* banco para validar el escaneo de seguridad del validador estático; su ciclo generar-verificar-retroalimentar es análogo al de GEM.

### 8 · Mejora y optimización

**SkillReducer: Optimizing LLM Agent Skills for Token Efficiency**
Gao, Y., Li, Z., Yuan, Y., Ji, Z., Ma, P. y Wang, S. arXiv:2603.29919v2 (jun. 2026).
- *Propósito:* reducir el costo en tokens de las skills sin perder calidad.
- *Hallazgos:* en 55.315 skills, el 26,4% no tiene descripción de enrutamiento y más del 60% del cuerpo no es accionable. Comprimir descripciones (48%) y cuerpos (39%) **mejora** la calidad un 2,8% ("menos es más") y se transfiere a cinco modelos.
- *Uso en GEM:* técnica de mejora acotada que puede actuar como fuente de propuestas; chequeos estáticos (descripción ausente, contenido no accionable); pauta de divulgación progresiva para el generador.

## Contraste con la propuesta

Datos de la propuesta que no coinciden con la versión del PDF en la base:

| En la propuesta | En el PDF | Acción |
| --- | --- | --- |
| SWE-Skills-Bench: "39 de 49 skills no mejoraron; ganancia media +1,2%" | v2: 92 de 98 sin efecto significativo; 76,6% → 76,9% | Actualizar a v2 |
| "Más de 84.000 skills en 136 días (Han et al.)" | v2 no trae ese dato; cita Skills.sh: más de 90 mil a inicios de 2026 y más de 1,55 millones en sept. 2026 | Actualizar o buscar la fuente original |
| SkillsBench: curadas +16,2 pp; autogeneradas −1,3 pp | v4: +16,6 pp; autogeneradas −8,1 a −11,5 pp en 3 configuraciones | Actualizar a v4 |
| 26,1% de skills vulnerables citado a Xu y Yan | Fuente primaria: Liu et al., arXiv:2601.10338 | Citar la fuente primaria |
| SkillGen enlazado a Microsoft Research | arXiv:2605.10999 | Añadir el identificador arXiv |
| Agentic SE (Hassan et al., 2025, arXiv) | Publicado en *ACM TOSEM* (2026), DOI 10.1145/3861334 | Actualizar |
| Agent READMEs (2025, arXiv) | *ACM TOSEM* 35(11), art. 374 (2026) | Actualizar |
| Promptware: "…for Prompt-Enabled Systems", ACM TOSEM | El PDF (v1) se titula "…for LLM Prompt Development" | Confirmar el título de la versión aceptada |

Documentos de la base que la propuesta todavía no cita: Agent Skills in the Wild, Towards Secure Agent Skills, MalSkillBench, Why Static Skill Inconsistencies…, SkillReducer, What Prompts Don't Say y Papersmith.

## Huecos de la base

Referencias citadas en la propuesta que aún no están en la base, por fase:

- **Mejora (la fase más débil de la base):** Meta-Harness, EvoSkill, CoEvoSkills, Meta Context Engineering. Se necesitan para definir la línea base autónoma C5.
- **Evaluación en CI:** AEVAL, ACES, SkillTester.
- **Generación:** MIND-Skill, SkillFoundry, SkillCenter.
- **Evidencia y seguridad:** Liu et al. 2604.04323 (skills en uso realista), Liu et al. 2602.06547 (skills maliciosas).
- **Ciclo de vida y harness:** Dynamic Agent Skills (Li), NLAH, Zhong y Zhu.
- **Dominios:** Trace2Skill y CVDP (hardware), Scientific Agent Skills (ciencia).
