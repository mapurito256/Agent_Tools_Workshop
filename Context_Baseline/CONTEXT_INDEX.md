# Índice de contexto de la investigación GEM

Punto de entrada al contexto de la investigación. Dice qué hay, en qué orden leerlo y para qué sirve cada parte. Léelo antes que cualquier otro archivo, tanto si eres una persona como un agente.

Última actualización: 14 dic. 2026.

## Estructura

```
Agent_Tools_Workshop/
├── Propuesta de investigación … .md    ← la propuesta (nivel 1)
├── Context_Baseline/                   ← contexto de la investigación
│   ├── CONTEXT_INDEX.md                ← este índice (nivel 0)
│   ├── Clasificacion de referencias.md ← fichas y matriz de referencias (nivel 2)
│   └── Markdown/*.md                   ← 18 artículos en Markdown (nivel 3)
└── Papers_PDF/*.pdf                    ← 18 artículos originales, fuera del contexto (verificación)
```

Las rutas de este índice son relativas a la raíz del repositorio. `Papers_PDF/` no forma parte del contexto de lectura: se abre solo para verificar.

## Niveles y autoridad

Cada nivel responde una pregunta distinta. Cuando dos niveles se contradicen en un dato, manda el indicado en la columna *Autoridad sobre*.

| Nivel | Archivo | Responde | Autoridad sobre |
| --- | --- | --- | --- |
| 0 | `Context_Baseline/CONTEXT_INDEX.md` | ¿Qué hay y por dónde empiezo? | La estructura del contexto y las reglas de uso |
| 1 | `Propuesta de investigación … .md` | ¿Qué se investiga y qué está decidido? | Alcance, preguntas, hipótesis, objetivos y diseño del marco |
| 2 | `Context_Baseline/Clasificacion de referencias.md` | ¿Qué dice cada fuente y para qué sirve? | La categoría y el uso de cada referencia |
| 3 | `Context_Baseline/Markdown/*.md` | ¿Qué dice el autor? | El contenido de los artículos, para leerlos y buscar en ellos |
| — | `Papers_PDF/*.pdf` | ¿Qué dice exactamente la versión publicada? | Cifras, tablas, citas textuales, títulos y versiones |

Regla principal: **toda cifra o afirmación atribuida a un artículo se toma del artículo (nivel 3)**, no de la propuesta ni de la ficha. Antes de llevar una cifra, una tabla o una cita textual a la propuesta, compruébala en el PDF, porque la conversión a Markdown puede alterar tablas y números. La versión del PDF (por ejemplo, arXiv v2) es la que se cita.

## Cómo leerlo

Primero lee este índice. Después lee, de la propuesta, el *Resumen*, el *Planteamiento del problema* y *Alcance, limitaciones y riesgos*. Con eso ya conoces el problema y el alcance. Luego elige la ruta según la tarea:

| Tarea | Categorías | Sección de la propuesta |
| --- | --- | --- |
| Entender la investigación o explicarla | 1 | Resumen, Planteamiento, Estado del arte |
| Escribir o defender la justificación | 2, 3 | Justificación |
| Definir el modelo de componente y el contrato | 3, 5 | Marco conceptual |
| Diseñar el ciclo, los roles y la compuerta humana | 1, 4 | Marco conceptual, Arquitectura |
| Diseñar el generador o escribir un componente | 5 | Arquitectura (diseñador y generador) |
| Diseñar el validador estático o la revisión de seguridad | 6 | Arquitectura (validador), Consideraciones éticas |
| Diseñar los experimentos y las métricas | 2, 7 | Diseño experimental |
| Diseñar el proponente de mejoras o las líneas base C4 y C5 | 8 | Arquitectura (proponente), Diseño experimental |

En cada categoría, abre primero la ficha del documento en `Clasificacion de referencias.md`. Ve al artículo en `Markdown/` cuando necesites un detalle de método o de resultados, y al PDF cuando vayas a citar una cifra o un texto.

## Categorías de contexto

Cada categoría alimenta una parte de GEM. La *cobertura* indica si la base actual basta para esa parte.

### 1 · Motivación y posicionamiento
- **Propósito:** situar GEM dentro de la ingeniería de software para agentes y explicar por qué el problema importa.
- **Pregunta que responde:** ¿en qué marcos se apoya GEM y qué concreta de ellos?
- **Alimenta:** Planteamiento, Estado del arte (marcos integradores).
- **Documentos:** Promptware Engineering · Agentic Software Engineering (SASE) · Harness Engineering for Language Agents · SoK: Agentic Skills · Agent Skills for LLMs (Xu y Yan).
- **Cobertura:** suficiente.

### 2 · Evidencia empírica
- **Propósito:** respaldar con datos que un componente sin evaluar puede no ayudar o perjudicar.
- **Pregunta que responde:** ¿por qué la evaluación no puede ser opcional?
- **Alimenta:** Justificación; hipótesis H1.
- **Documentos:** SkillsBench · SWE-Skills-Bench · Evaluating AGENTS.md.
- **Cobertura:** suficiente. Falta Liu et al. 2604.04323 (skills en uso realista), que la propuesta cita.

### 3 · Caracterización de componentes
- **Propósito:** describir qué contienen los archivos de contexto y las skills, cómo se adoptan y cómo fallan.
- **Pregunta que responde:** ¿qué elementos comunes tienen ambos tipos? (subpregunta 1)
- **Alimenta:** Objetivo 1, modelo de componente, justificación del alcance.
- **Documentos:** Configuring Agentic AI Coding Tools · Agent READMEs.
- **Cobertura:** suficiente.

### 4 · Diseño del marco y compuerta humana
- **Propósito:** dar antecedentes para el ciclo de vida, las compuertas de decisión, el paquete de evidencia y el registro de decisiones.
- **Pregunta que responde:** ¿cómo decide una persona con evidencia, y cómo queda trazado?
- **Alimenta:** Objetivo 2; compuerta de revisión y registro versionado; hipótesis H3.
- **Documentos:** Papersmith · SASE (Merge-Readiness Packs) · Xu y Yan (compuertas por nivel de confianza) · Towards Secure Agent Skills (fases del ciclo de vida).
- **Cobertura:** parcial. Son visiones o validaciones cualitativas; no hay evidencia empírica sobre la revisión humana de componentes.

### 5 · Generación y diseño de componentes
- **Propósito:** reunir métodos de generación y pautas para escribir buenos archivos de contexto y skills.
- **Pregunta que responde:** ¿cómo se genera un componente útil a partir de un contrato? (subpregunta 2)
- **Alimenta:** contrato, diseñador de contratos y generador; condiciones C1 y C3.
- **Documentos:** SkillGen · What Prompts Don't Say. Pautas de diseño en las fichas de SkillsBench, Evaluating AGENTS.md, SWE-Skills-Bench, Agent READMEs y SkillReducer.
- **Cobertura:** parcial. Faltan MIND-Skill, SkillFoundry y SkillCenter, que la propuesta cita.

### 6 · Auditoría estática y seguridad
- **Propósito:** definir qué revisa el validador estático y cómo se escanean los componentes de terceros.
- **Pregunta que responde:** ¿qué se puede detectar sin ejecutar, y qué no?
- **Alimenta:** validador estático; Consideraciones éticas y de seguridad.
- **Documentos:** Agent Skills in the Wild · Towards Secure Agent Skills · MalSkillBench · Why Static Skill Inconsistencies Do Not Equate to Runtime Risks.
- **Cobertura:** suficiente.

### 7 · Protocolo de evaluación pareada
- **Propósito:** fundamentar el banco de evaluación: condiciones con y sin componente, verificadores, repeticiones, métricas y benchmarks.
- **Pregunta que responde:** ¿cómo se mide el efecto de un componente de forma reproducible?
- **Alimenta:** banco de evaluación pareada; Diseño experimental (condiciones, métricas, dominios).
- **Documentos:** SkillsBench · SWE-Skills-Bench · Evaluating AGENTS.md (AGENTbench) · SkillGen (reparaciones y regresiones) · Why Static Skill Inconsistencies (diseño NoSkill / OriginalSkill / FixedSkill).
- **Cobertura:** parcial. Faltan la evaluación en CI (AEVAL, ACES, SkillTester) y los benchmarks de hardware (CVDP, Trace2Skill) y ciencia (Scientific Agent Skills).

### 8 · Mejora y optimización
- **Propósito:** reunir técnicas que convierten evidencia en cambios, tanto supervisadas como autónomas.
- **Pregunta que responde:** ¿cómo se propone una mejora y con qué se compara la mejora supervisada? (subpregunta 3)
- **Alimenta:** proponente de mejoras; condiciones C4 y C5; hipótesis H2.
- **Documentos:** SkillReducer.
- **Cobertura:** **insuficiente**. Faltan Meta-Harness, EvoSkill, CoEvoSkills y Meta Context Engineering; sin ellos no se puede definir la línea base autónoma C5.

## Decisiones vigentes

Las decisiones de la propuesta que condicionan cómo se usa todo el contexto:

- **Alcance:** solo archivos de contexto (AGENTS.md, CLAUDE.md y equivalentes) y skills. Subagentes, hooks, herramientas MCP y entornos se tratan como infraestructura fija del harness. Una referencia sobre esos componentes solo entra si aporta método o evidencia transferible.
- **Mejora supervisada:** los agentes proponen y las personas deciden. Las técnicas autónomas se usan como fuente de propuestas y como línea base (C5), nunca como resultado final.
- **Evidencia pareada:** un componente se juzga por su efecto con y sin él, sobre casos reservados.

## Reglas de uso

- Cita la fuente primaria de cada dato. Por ejemplo, el 26,1% de skills vulnerables es de Liu et al. (2601.10338), no de las revisiones que lo repiten.
- Indica la versión del artículo y si está revisado por pares. La mayoría de la base son preprints de 2026.
- No tomes cifras de los resúmenes de la propuesta; compruébalas en el artículo y, si vas a citarlas, en el PDF.
- Un documento de una categoría puede servir a otra. La matriz de `Clasificacion de referencias.md` marca los usos secundarios.

## Cómo añadir un documento

1. Guarda el PDF en `Papers_PDF/` y su versión en Markdown en `Context_Baseline/Markdown/`, con el mismo nombre corto, sin saltos de línea ni dos puntos.
2. Añade su ficha en `Clasificacion de referencias.md`: referencia completa con versión, propósito, hallazgos y uso en GEM.
3. Márcalo en la matriz con su categoría principal y las secundarias.
4. Agrégalo a su categoría en este índice y actualiza la cobertura si cambia.
5. Si contradice un dato de la propuesta, regístralo en *Contraste con la propuesta* de `Clasificacion de referencias.md`.

## Pendientes

- Actualizar en la propuesta las cifras desactualizadas y las referencias ya publicadas. La lista está en *Contraste con la propuesta*, en `Clasificacion de referencias.md`.
- Completar la categoría 8 y las coberturas parciales de 4, 5 y 7. La lista está en *Huecos de la base*, en `Clasificacion de referencias.md`.
- Renombrar los tres artículos cuyo nombre tiene saltos de línea o dos puntos (SkillReducer, Why Static Skill Inconsistencies, What Prompts Don't Say), tanto el PDF como el Markdown.
