# Kit de herramientas de GEM · v0

Propuesta de kit para crear, auditar, probar y mejorar archivos de contexto (AGENTS.md, CLAUDE.md y equivalentes) y skills con mejora supervisada. Es un borrador para revisión: no se ha diseñado ni implementado ninguna herramienta.

**Convenciones**

- Las páginas son páginas físicas del PDF en `Papers_PDF/`. En Harness Engineering la página 1 es la portada de Preprints.org.
- Todas las citas se confirmaron en el PDF.
- `[inferencia]`: decisión de diseño sin respaldo directo en la base.
- `[externa]`: herramienta fuera de la base, encontrada en la web y no verificada a fondo. No se añadió a la base.

**Claves de documentos**

| Clave | Documento (`Papers_PDF/`) |
| --- | --- |
| SWESB | SWE-Skills-Bench.pdf (arXiv 2603.15401v2) |
| SB | SkillsBench.pdf (arXiv 2602.12670v4) |
| AGMD | Evaluating AGENTS.md.pdf (arXiv 2602.11988v1) |
| SR | SkillReducer… Token Efficiency.pdf (arXiv 2603.29919v2) |
| WSI | Why Static Skill Inconsistencies… Risks.pdf (arXiv 2610.18927v1) |
| ASW | Agent Skills in the Wild.pdf (arXiv 2601.10338v1) |
| MSB | MalSkillBench.pdf (arXiv 2606.07131v1) |
| TSAS | Towards Secure Agent Skills.pdf (arXiv 2604.02837v2) |
| SG | SkillGen… Synthesis.pdf (arXiv 2605.10999v1) |
| WPDS | What Prompts Don't Say….pdf (Findings of ACL 2026) |
| PE | Promptware Engineering.pdf (arXiv 2503.02400v1) |
| SASE | Agentic Software Engineering.pdf (ACM TOSEM 2026) |
| PS | Papersmith.pdf (arXiv 2612.04686v1) |
| XY | Agent Skills for Large Language Models.pdf (arXiv 2602.12430v1) |
| AR | Agent READMEs.pdf (ACM TOSEM 35(11), 2026) |
| CAT | Configuring Agentic AI Coding Tools….pdf (arXiv 2602.14690v1) |
| HE | Harness Engineering for Language Agents.pdf (Preprints.org v2) |
| SOK | SoK Agentic Skills….pdf (arXiv 2602.20867v1) |

---

## 1. Tabla del kit

Nueve herramientas. Las columnas *Evidencia* remiten a la lista E1 a E26 que sigue a la tabla.

| # | Herramienta | Fase | Qué recibe | Qué produce | Determinista o LLM | Quién decide | Evidencia | Herramientas existentes que la cubren | Hueco que llena |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Diseñador de contratos** | Generar | Necesidad de la metodología; dominio; AGENTS.md y colección de skills ya existentes | Contrato (propósito, disparador, entradas y salidas, criterios de aceptación, límites, presupuesto de tokens). Casos de evaluación con verificador, divididos en desarrollo y reservados, que incluyen casos negativos ("no debe activarse") | LLM que asiste con una plantilla determinista | **Persona:** aprueba el contrato, los casos y los verificadores | E1, E2, E3, E4 | skill-creator de Anthropic, que redacta evals y consultas de activación `[externa]` | Nadie escribe los requisitos y los casos antes que el componente; el estándar Agent Skills no tiene contrato |
| T2 | **Generador guiado por contrato** | Generar | Contrato aprobado. Opcional: trayectorias de éxito y de fallo | Componente (SKILL.md con recursos, o AGENTS.md). **No** genera sus propios casos de evaluación `[inferencia]` | LLM, con generadores intercambiables | — Su salida va siempre a evaluación | E5, E6, E7, E8 | SkillGen (base, github.com/yccm/SkillGen); skill-creator `[externa]` | Generación limitada por contrato y por presupuesto; la salida nunca se da por buena sin medirla |
| T3 | **Validador estático** | Evaluar | Un componente y su contrato | Hallazgos con ubicación, tipo y severidad estática: formato y esquema; descripción ausente o corta; tokens frente al presupuesto; contenido no accionable; incoherencias entre documentación, scripts y configuración; rutas y comandos inexistentes en AGENTS.md | Determinista (formato, tokens, referencias) y LLM (coherencia semántica, contenido no accionable) | **Bloqueo automático** solo si el componente no se puede cargar. El resto no bloquea: se prioriza tras la ejecución (T7) | E9, E10, E11, E12, E13 | skills-ref y skref (validación del estándar); agnix; ctxlint; agents-lint `[externa]` | Auditoría frente al contrato, no solo frente al formato; un mismo validador para skills y archivos de contexto |
| T4 | **Auditor de colección** | Evaluar | Toda la colección: AGENTS.md, CLAUDE.md y todas las skills | Pares en conflicto: disparadores que se solapan, skills duplicadas, instrucciones de una skill que contradicen el AGENTS.md o a otra skill | LLM con similitud semántica | No decide. Sus hallazgos alimentan las pruebas de activación con distractores (T6) y T7 | E14, E15, E4 | agents-lint detecta discrepancias entre AGENTS.md y CLAUDE.md `[externa]`. Nada cubre conflictos entre skills | Los conflictos solo existen a nivel de conjunto; ninguna herramienta los mide `[inferencia en gran parte]` |
| T5 | **Auditor de seguridad** | Evaluar | Componente de terceros, o versión con scripts nuevos o modificados | Hallazgos de seguridad (inyección, exfiltración, escalada, cadena de suministro), comparación entre capacidades declaradas y usadas y, si hace falta, ejecución observada en sandbox | Determinista (patrones, análisis de scripts), LLM (instrucciones) y ejecución en sandbox | **Bloqueo automático** si hay un hallazgo crítico. **Persona:** acepta o rechaza el riesgo de los hallazgos no críticos | E16, E17, E18, E19 | SkillScan (base, ASW); Snyk Agent Scan (citado en MSB, p.14); skill-scanner (también revisa AGENTS.md y CLAUDE.md); SkillGuard `[externa]` | Razonar a la vez sobre el código y las instrucciones; hacer cumplir los límites del contrato; volver a auditar cuando cambia el contenido |
| T6 | **Banco de evaluación pareada** | Evaluar | Componente que pasó T3 y T5; casos del contrato; configuraciones de agente y modelo | Por configuración: (a) activación, solo para skills, con casos positivos, negativos y distractores de T4; (b) efecto pareado con y sin el componente; (c) reparaciones y regresiones por caso; (d) costo en tokens, tiempo y llamadas; (e) trazas guardadas | Determinista (verificadores, conteos, estadística). LLM solo como juez cuando no hay verificador | **Persona:** valida los verificadores y revisa una muestra de trazas | E20, E21, E22, E23, E7, E8 | Harbor (base: lo usa SB); modo benchmark de skill-creator `[externa]`; código de SWESB (base) | Un mismo protocolo para skills y archivos de contexto; resultados vinculados a cada caso del contrato y a cada versión |
| T7 | **Analizador de trazas y priorizador** | Evaluar → Mejorar | Hallazgos de T3, T4 y T5; trazas y resultados de T6 | Hallazgos priorizados por riesgo real: si se alcanzan en la ejecución, a qué casos y modelos afectan, y qué efecto medido tienen (§2.4) | LLM para leer trazas; reglas deterministas para priorizar | — Prepara evidencia; no decide | E24, E21, E7 | Ninguna conocida `[inferencia]` | Priorizar por riesgo real y no por número de hallazgos |
| T8 | **Proponente de mejoras** | Mejorar | Hallazgos priorizados; contrato; componente | Propuesta con: diff acotado, hallazgo que ataca, efecto esperado y cambio en tokens. Admite operaciones que **quitan** contenido. Toda propuesta vuelve a pasar por T3, T5 y T6 antes de llegar a la persona | LLM; técnicas autónomas solo como fuente de propuestas | — Propone; nunca aplica | E25, E10, E3, E5 | SkillReducer (base); optimización de descripciones de skill-creator `[externa]` | Propuestas atadas a evidencia y medidas antes de la revisión |
| T9 | **Compuerta de revisión y registro** | Decidir | Paquete de evidencia (§2.2) | Decisión (aceptar, rechazar, devolver, publicar o retirar) con justificación, autor y fecha, guardada en git con contrato, versión, configuración y resultados. Dispara una nueva evaluación cuando cambia el contenido, el modelo o el harness | Determinista | **Persona** | E26, E19, E12, E22 | git y revisión de PR `[inferencia]`; HarnessCard (HE) como ficha de configuración | Paquete de evidencia específico para componentes; trazabilidad entre hallazgo, cambio, efecto y decisión |

### Evidencia citada

**Requisitos y contrato**
- **E1** · WPDS p.1: «Underspecified prompts are 2x as likely to regress across model or prompt changes». → El contrato fija los requisitos para que una versión no dependa de que el modelo los adivine.
- **E2** · WPDS p.1: «a systematic process of proactive requirements discovery, evaluation, and monitoring». También PE p.1: «prompt requirements engineering, design, implementation, testing, debugging, and evolution». → Los requisitos van antes que el componente.
- **E3** · WPDS p.1: «simply specifying all requirements does not consistently help». → El contrato pide solo los requisitos necesarios, no todos los posibles.
- **E4** · AGMD p.1: «unnecessary requirements from context files make tasks harder» y «human-written context files should describe only minimal requirements».

**Generación**
- **E5** · SB p.1: «Focused Skills with at most three modules outperform larger or exhaustive bundles». → Límite de módulos y de tokens en el contrato y en el generador.
- **E6** · SG p.1: «a human-readable artifact that can be inspected before use».
- **E7** · SB p.7: «Self-generated Skills land below the no-Skills baseline on all three configurations» (−8,1 a −11,5 pp, confirmado en el PDF). → Lo que genera T2 nunca se publica sin pasar por T6.
- **E8** · SB p.7: «generated packs the solver never discovers». → Hay que probar la activación además del efecto.

**Validación estática**
- **E9** · SR p.3: «Descriptions are poorly calibrated: 26.4% are missing or too short, causing routing failure». El resumen (p.1) dice «lack routing descriptions entirely»; el cuerpo amplía a «missing or too short».
- **E10** · SR p.1: «over 60% of body content is non-actionable».
- **E11** · WSI p.1: «contractual conflicts are pervasive in practical skill ecosystems, impacting over 64% of all examined skills».
- **E12** · AR p.1: «evolve like configuration code through frequent, small additions». → Validar en cada versión, no una sola vez.
- **E13** · CAT p.1: «Skills predominantly rely on static instructions rather than executable workflows». → La mayoría de las skills son solo texto; el validador debe cubrir la prosa y no solo los scripts.

**Colección**
- **E14** · SOK p.11: ante varias skills aplicables, los sistemas actuales «lack an explicit conflict-resolution policy». El documento lo trata como problema abierto.
- **E15** · SWESB p.1: «harmful skills anchor the agent on their own templates and override the task's explicit instructions». → Un caso de conflicto entre una skill y las instrucciones vigentes.

**Seguridad**
- **E16** · ASW p.1: «26.1% of skills contain at least one vulnerability» y las skills con scripts son «2.12× more likely to contain vulnerabilities than instruction-only skills». → T5 se dispara siempre que haya scripts nuevos o cambiados.
- **E17** · MSB p.1: «Supply-chain scanners and prompt-injection defenses each see only one half of a skill». → T5 combina el análisis de código y de instrucciones.
- **E18** · MSB p.1: admite muestras solo si su conducta maliciosa «fires inside a Docker sandbox». → Algunas amenazas solo se confirman ejecutando.
- **E19** · TSAS p.1: «a capability declaration mechanism to which the specification attaches no enforcement semantics». TSAS p.23 propone «delta-based consent, in which re-approval is triggered only when a content diff exceeds a configurable behavioral threshold». → Los límites del contrato se verifican, y un cambio de contenido vuelve a pasar por la compuerta.

**Evaluación pareada**
- **E20** · SWESB p.1: «no standard procedure tests an individual skill before installation». SB p.1: SkillsBench «establishes paired evaluation as the foundation for rigorous measurement of Skill efficacy».
- **E21** · SWESB p.1: clasifica cada skill como «Golden (significantly helpful), Ineffective (no significant effect), or Harmful (significantly detrimental)». SG p.1: mide «repairs (cases where the skill fixes a baseline failure) and regressions (cases where the skill breaks a baseline success)».
- **E22** · SWESB p.3: «40 of 98 skills change sign between two harnesses running the same model». HE p.2: «many reported agent gains may be partly harness-sensitive rather than purely model-driven». → El resultado se informa por configuración y la configuración se registra.
- **E23** · SB p.7: «High Skill Invocation Rate does not guarantee high resolution». AGMD p.1: los archivos de contexto aumentan «inference cost by over 20%». → La activación, el efecto y el costo se miden por separado.

**Priorización**
- **E24** · WSI p.1: «static defect volume cannot reliably reflect real-world agent performance degradation»; el riesgo está «jointly determined by execution reachability and agent post-execution behavior»; además, «weaker models frequently follow erroneous skill specifications».

**Mejora**
- **E25** · SR p.1: «a less-is-more effect where removing non-essential content reduces distraction in the context window». WSI p.1: «Skill repairing consistently improves task success rates, yet the performance benefits exhibit strong model heterogeneity».

**Decisión humana**
- **E26** · SASE p.10: «a human reviewer should focus on auditing a structured Merge-Readiness Pack. This is a bundle of evidence». PS p.1: «each gate decision is recorded with its rationale and date». XY p.1: «a four-tier, gate-based permission model that maps skill provenance to graduated deployment capabilities».

---

## 2. Flujo entre herramientas

### 2.1 Diagrama

```
 Necesidad ──► T1 Diseñador de contratos ──► [H1] Persona aprueba contrato, casos y verificadores
                                                   │
                                                   ▼
                                     T2 Generador (o componente escrito a mano / de terceros)
                                                   │
                     ┌─────────────────────────────┼──────────────────────────┐
                     ▼                             ▼                          ▼
            T3 Validador estático       T5 Auditor de seguridad      T4 Auditor de colección
       (no carga → bloqueo automático)  (crítico → bloqueo automático;  (conflictos → distractores
                     │                   resto → [H2] persona)          para T6, y hallazgos a T7)
                     └──────────────┬──────────────┘                          │
                                    ▼                                         │
                    T6 Banco de evaluación pareada  ◄─────────────────────────┘
                    (casos de DESARROLLO; por configuración)
                    [H3] Persona valida verificadores y una muestra de trazas
                                    │
                                    ▼
                    T7 Analizador de trazas y priorizador
                                    │
                    ┌───────────────┴────────────────┐
              hallazgos P1–P2                   sin hallazgos que atacar
                    ▼                                ▼
          T8 Proponente de mejoras        Evaluación final en casos RESERVADOS (T6)
                    │                                ▼
       vuelve a T3 → T5 → T6 (desarrollo)   [H5] Persona: publicar, retirar o seguir
                    ▼                                │
       [H4] Persona: aceptar, rechazar o devolver    ▼
                    │                          T9 Registro
                    └──► T9 Registro ──► siguiente iteración (o [H6] parar)

 Disparadores de reentrada (T9): cambio de contenido, de modelo o de harness → T3/T5 → T6.
```

### 2.2 Puntos de decisión humana

| Punto | Qué decide la persona | Con qué evidencia | Respaldo |
| --- | --- | --- | --- |
| **H1** · Aprobar contrato | Si el propósito, el disparador, los criterios, los límites y el presupuesto son correctos y mínimos; si los casos y los verificadores representan el uso real | Contrato; casos con ejemplos; colección existente (para evitar duplicados) | E2, E3, E4 |
| **H2** · Aceptar riesgo de seguridad | Si un componente de terceros con hallazgos no críticos se puede ejecutar | Hallazgos de T5 con su ubicación; capacidades declaradas frente a usadas; resultado de sandbox si lo hubo | E16, E17, E19 |
| **H3** · Validar el evaluador | Si los verificadores y el juez LLM, cuando se usa, miden lo que el contrato pide | Muestra de trazas con veredictos; acuerdo entre el juez y las etiquetas humanas | E20 · protocolo de muestreo `[inferencia]` |
| **H4** · Revisar una propuesta | Aceptar, rechazar o devolver con una indicación | **Paquete de evidencia:** diff; hallazgo atacado y su prioridad; efecto pareado en desarrollo por configuración, con intervalo; reparaciones y regresiones caso por caso; cambio de tokens y costo; hallazgos nuevos de T3 y T5; 2 o 3 trazas representativas | E21, E22, E26 |
| **H5** · Publicar o retirar | Publicar la versión; o **retirar el componente** si en los casos reservados resulta Ineffective o Harmful | El paquete de H4 más el resultado en reservados (una sola vez por publicación) y la clasificación Golden / Ineffective / Harmful | E21, E4 |
| **H6** · Parar o reabrir el ciclo | Detener el ciclo o reabrirlo tras un cambio de modelo o de harness | Historial de T9: iteraciones, efecto acumulado, costo | E1, E22 |

Los casos reservados solo se usan en H5, porque si la persona los viera en cada iteración, elegiría cambios a la medida de esos casos `[inferencia]`.

### 2.3 Qué se detecta sin ejecutar y qué exige ejecución

| Sin ejecutar (T3, T4, T5 estático) | Exige ejecución (T5 sandbox, T6, T7) |
| --- | --- |
| Formato, esquema y campos obligatorios | Si la skill se activa cuando debe y no se activa cuando no debe (E8, E23) |
| Descripción ausente o demasiado corta (E9) | Si el componente mejora, no cambia o empeora el resultado (E20, E21) |
| Tokens frente al presupuesto; contenido no accionable (E10) | Regresiones: casos que pasaban y dejan de pasar (E21) |
| Incoherencias entre documentación, scripts y configuración (E11) | Si una incoherencia se alcanza en la ejecución y si el modelo la propaga (E24) |
| Rutas, comandos o archivos inexistentes citados en AGENTS.md | Si una skill anula las instrucciones de la tarea o del AGENTS.md (E15) |
| Descripciones solapadas, duplicados y contradicciones textuales entre componentes (E14) `[inferencia en parte]` | Cuál de dos skills en conflicto elige el agente (activación con distractores) |
| Patrones peligrosos en scripts; capacidades usadas que no se declararon (E16, E19) | Conducta maliciosa por inyección de prompt (E17, E18) |
| — | Costo real (tokens, tiempo, llamadas) (E23) |
| — | Dependencia del modelo y del harness (E22, E24) |

Regla general: **lo estático encuentra candidatos; la ejecución decide si importan.** Solo bloquean sin ejecutar los fallos que impiden cargar el componente y los hallazgos de seguridad críticos (E24, E16).

### 2.4 Priorización por riesgo real

T7 asigna a cada hallazgo una prioridad según dos preguntas, siguiendo E24: ¿se alcanza en la ejecución? y ¿qué efecto tiene?

| Prioridad | Condición | Acción |
| --- | --- | --- |
| **P0** | Hallazgo de seguridad crítico, o el componente no se puede cargar | Bloqueo; no se ejecuta en T6 |
| **P1** | Se alcanza en las trazas y está asociado a casos que fallan o a regresiones | Va a T8 primero |
| **P2** | Se alcanza, pero sin efecto medido; o solo afecta a algunos modelos | Va a T8 si la metodología usa esos modelos (E24: los modelos débiles propagan errores) |
| **P3** | No se alcanza en ninguna traza | Se registra; solo se corrige si reduce tokens sin perder efecto (E25) |

El número de hallazgos **no** se usa para priorizar ni como métrica de calidad (E24). Por eso se descarta una puntuación global (§3).

### 2.5 Cuándo se acepta un cambio y cuándo se detiene el ciclo

**Regla de aceptación (filtro antes de H4).** Una propuesta llega a la persona solo si, en los casos de desarrollo y en cada configuración objetivo, cumple todo lo siguiente:

1. **Efecto:** el efecto pareado no baja, y sube al menos δ si la propuesta añade contenido.
2. **Regresiones:** ningún caso que pasaba deja de pasar, salvo una tolerancia r declarada.
3. **Tokens y costo:** si aumentan, el aumento debe estar justificado por una mejora de al menos δ. Las propuestas que quitan contenido sin perder efecto siempre pasan (E25, E5, E4).
4. **Activación:** no empeora la activación, incluidos los distractores de T4.

δ, r y k se fijan en el piloto de la propuesta `[inferencia]`.

**Parada.** El ciclo se detiene con la primera de estas condiciones:

- no quedan hallazgos P1 o P2;
- hay dos iteraciones seguidas sin una propuesta aceptada;
- se alcanza el presupuesto de k iteraciones o de costo;
- la persona lo decide (H6).

Después se hace la evaluación única en reservados (H5) `[inferencia]`.

**Contra el crecimiento sin efecto.** Hay tres mecanismos:

- la regla 3;
- el presupuesto de tokens del contrato, que T3 verifica;
- la opción de **retirar** el componente en H5. Que retirarlo sea un resultado válido se apoya en E21 (Ineffective o Harmful) y en E4 (los archivos de contexto pueden empeorar el resultado).

**Reentrada.** T9 reabre la evaluación cuando cambia el contenido (E19, consentimiento por diferencias), el modelo o el harness (E22, E1).

---

## 3. Candidatos descartados o fusionados

| Candidato | Decisión | Por qué |
| --- | --- | --- |
| Auditor de consistencia de una skill | **Fusionado en T3** (Validador estático) | Recibe la misma entrada (un componente) en el mismo momento (antes de ejecutar). Separarlo duplicaría la lectura del componente. Se amplía a archivos de contexto: comandos y rutas del AGENTS.md frente al repositorio. Su salida no bloquea, porque E24 muestra que la cantidad de incoherencias no predice el daño. |
| Auditor de colección | **Conservado (T4)**, con su parte dinámica **fusionada en T6** | La entrada es distinta (el conjunto) y los conflictos no existen en un componente aislado (E14, E15). Pero solo la ejecución dice qué skill elige el agente: por eso T4 genera distractores y T6 los ejecuta. Es la herramienta con menos respaldo en la base (§4). |
| Auditor de seguridad | **Conservado (T5)**, separado de T3 | Se ejecuta antes de cualquier ejecución del componente; necesita sandbox (E18), combina código e instrucciones (E17) y tiene un decisor propio (H2). La propuesta lo tenía dentro del validador estático; se separa por estas tres diferencias. |
| Verificación de funcionamiento | **Conservada como T6**, fusionando las **pruebas de activación** y el **medidor de costo** | La activación, el efecto y el costo salen de las mismas ejecuciones; medirlos por separado multiplicaría el costo de ejecución. Se informan por separado porque una activación alta no garantiza el efecto (E23). Para archivos de contexto no hay prueba de activación, porque siempre se cargan. |
| Mejorador | **Conservado como T8**, con restricciones | No aplica cambios; toda propuesta se mide antes de llegar a la persona; admite quitar contenido (E25). |
| Medidor de costo | **Fusionado**: el conteo estático de tokens en T3 y el costo de ejecución en T6 | No necesita entrada ni momento propios. |
| Registro de decisiones | **Fusionado con el registro versionado en T9** | La decisión y la versión deben quedar en el mismo commit para que la trazabilidad no dependa de cruzar dos registros (E26). |
| Generador que también escribe sus casos de evaluación (así está en la propuesta) | **Modificado**: los casos pasan a T1 y los aprueba la persona | Si el generador escribe sus propias pruebas, puede ajustarlas a lo que generó `[inferencia]`. E7 muestra que lo que el modelo genera por sí solo no es fiable. |
| Puntuación global de calidad estática (un número por componente) | **Descartado** | E24: el volumen de defectos estáticos no refleja la degradación real. Un número único oculta qué se alcanza y qué no. |
| Optimizador autónomo como herramienta del kit | **Descartado como herramienta**; queda como fuente de propuestas de T8 y como línea base C5 | Va contra la mejora supervisada de la propuesta. Además, la base no tiene los trabajos necesarios para diseñarlo (§4). |
| Analizador de trazas | **Añadido (T7)** | Sin él no se puede priorizar por riesgo real (E24) ni explicar las regresiones a la persona (E15, E21). |
| Diseñador de contratos | **Añadido (T1)** | Hace falta para escribir los requisitos antes que el componente (E1, E2, E3). |

---

## 4. Preguntas abiertas y huecos de la base

### Preguntas abiertas (requieren tu decisión)

1. **Casos de evaluación fuera del generador.** El kit se aparta de la propuesta: los casos los escribe T1 y los aprueba la persona, no el generador. ¿Lo aceptas? Si es así, hay que actualizar la tabla de herramientas de la propuesta.
2. **Kit de 9 herramientas frente a 7 en la propuesta.** Se añaden el auditor de colección, el auditor de seguridad como herramienta separada y el analizador de trazas. ¿Se ajusta la arquitectura de la propuesta, o se agrupan como submódulos de las 7?
3. **Configuraciones objetivo.** E22 obliga a evaluar por configuración. ¿Qué combinaciones de agente y modelo usa tu metodología? Determinan el costo de T6 y si los hallazgos P2 se atacan.
4. **Fidelidad de los archivos de contexto.** AGMD p.1 dice que «coding agents tend to respect their instructions», pero no hay una medida de adherencia regla por regla. ¿Se mide la fidelidad leyendo las trazas en T7, o solo el efecto en T6?
5. **Umbrales δ, r y k y tamaño de la muestra de H3.** Se fijan en el piloto. Falta definir qué tareas forman ese piloto.
6. **Costo de la revisión humana.** No hay evidencia de cuántas propuestas puede revisar una persona ni de qué parte del paquete de evidencia usa (H3 de la propuesta). ¿Se limita el número de propuestas por iteración?

### Huecos de la base que bloquean el diseño

| Hueco | Bloquea | Documento faltante (citado en la propuesta, ausente en la base) |
| --- | --- | --- |
| Conflictos y selección entre muchas skills | T4 y las pruebas de activación con distractores de T6 | Liu et al. 2604.04323 (selección entre 34.000 skills). En la base solo está SOK p.11, que lo plantea como problema abierto. |
| Mejora autónoma y evolución de skills | T8 (qué técnicas usar como fuente de propuestas) y la línea base C5 | Meta-Harness, EvoSkill, CoEvoSkills, Meta Context Engineering |
| Evaluación continua de skills (CI) | Integrar T3 y T6 en CI y reevaluar cuando cambia el modelo | AEVAL, ACES, SkillTester |
| Generación de calidad garantizada | Alternativas a SkillGen para T2 | MIND-Skill, SkillFoundry, SkillCenter |
| Revisión humana con paquete de evidencia | El diseño de H4 y la hipótesis H3 | No hay estudios empíricos en la base: SASE es una visión y PS es cualitativo |
| Sesgo de los jueces LLM | H3 y el uso de jueces en T6 y T7 | Ninguno en la base ni en la propuesta |

### Herramientas externas consultadas `[externa]`

No verificadas a fondo; varias son proyectos recientes con nombres que se repiten entre proyectos distintos.

- **Validación del estándar Agent Skills:** skills-ref, https://github.com/agentskills/agentskills/tree/main/skills-ref · skref, https://docs.rs/crate/skref/latest
- **Linters de archivos de contexto:**
  - agnix, que también valida SKILL.md: https://github.com/agent-sh/agnix/wiki
  - ctxlint: https://github.com/YawLabs/ctxlint
  - agents-lint: https://giacomo.github.io/agents-lint/
- **Seguridad de skills:**
  - Snyk Agent Scan, citado en MSB: https://github.com/snyk/agent-scan
  - skill-scanner: https://pypi.org/project/skill-scanner/
  - SkillGuard: https://github.com/obielin/skillguard
  - skillscan-security, citado en MSB: https://github.com/kurtpayne/skillscan-security
- **Evaluación:**
  - Harbor, usado por SB: https://github.com/harbor-framework/harbor
  - skill-creator de Anthropic (evals, benchmark con y sin skill, optimización de descripciones): https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills
