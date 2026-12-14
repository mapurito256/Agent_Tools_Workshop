# Marco metodológico para la generación, evaluación y mejora supervisada de archivos de contexto y skills en metodologías asistidas por agentes de IA

Dec 13, 2026 · @Oscar

## Resumen

Esta investigación propone GEM (Generación, Evaluación y Mejora), un marco metodológico con un conjunto de herramientas que reúne en un solo ciclo trazable las tres fases de vida de los dos componentes que el agente lee y sigue como instrucciones: los archivos de contexto (AGENTS.md, CLAUDE.md) y las skills. Son los componentes que el agente consume directamente, los que más determinan su comportamiento y los que más margen de mejora ofrecen. Subagentes, hooks, servidores MCP y entornos de ejecución quedan fuera del marco.

La literatura de 2026 trata estas fases por separado. Unas herramientas generan skills, otras las evalúan y otras las hacen evolucionar, cada una con su propia representación y sin conexión entre la evidencia y las decisiones de cambio. Al mismo tiempo, los estudios muestran que un componente sin verificar puede no aportar nada o empeorar el desempeño del agente.

GEM define un contrato común para cada componente, evalúa cada versión de forma pareada (con y sin el componente) y convierte los resultados en propuestas de mejora respaldadas por evidencia. Ningún cambio se publica sin aprobación humana. Por eso el marco habla de **mejora supervisada** y no de optimización autónoma.

La investigación sigue el enfoque de Design Science Research. El marco se evaluará en tres dominios (desarrollo de software, diseño de hardware e investigación científica) con benchmarks públicos y con un estudio con practicantes. Los resultados esperados son el marco conceptual, un conjunto de herramientas de código abierto, un protocolo de evaluación reproducible y un conjunto de datos de componentes con su evidencia y decisiones.

**Palabras clave:** agentes de IA, harness engineering, agent skills, archivos de contexto, ingeniería de contexto, evaluación pareada, mejora supervisada, human-in-the-loop, Design Science Research.

## Planteamiento del problema

Los archivos de contexto y las skills que orientan a los agentes se generan, evalúan y mejoran con herramientas distintas que no comparten representación ni evidencia. Por eso una metodología asistida por agentes no tiene hoy un ciclo de vida verificable.

En 2026 se generalizó una forma de construir metodologías de trabajo con agentes. Un entorno de ejecución externo (harness) controla el modelo mediante piezas que configuran personas: instrucciones de proyecto (AGENTS.md, CLAUDE.md), skills, subagentes, hooks, servidores MCP y contenedores. De todas ellas, los archivos de contexto y las skills son las que el agente lee como instrucciones y sigue al trabajar. Son el verdadero "código" de la metodología, porque determinan qué hace el agente en cada dominio.

La literatura ofrece piezas aisladas para trabajar con estos archivos:

- **Generación:** sistemas que sintetizan skills a partir de trayectorias, documentos o fuentes científicas.
- **Evaluación:** benchmarks y herramientas que miden si una skill ayuda, casi siempre comparando ejecuciones con y sin ella.
- **Mejora o evolución:** bucles que reescriben skills o código de harness a partir de fallos, a menudo sin intervención humana.

Esta fragmentación por fase tiene tres consecuencias:

1. Los componentes se publican sin evidencia de que aporten valor. La evaluación es opcional y queda separada de la creación.
2. Los resultados de evaluación no alimentan de forma sistemática la siguiente versión. No hay trazabilidad entre el fallo observado, el cambio propuesto y su efecto medido.
3. La mejora oscila entre dos extremos: ajustes manuales ad hoc o búsqueda autónoma que optimiza una métrica sin control humano sobre qué cambia ni por qué.

**Problema de investigación:** no existe un marco metodológico con herramientas que unifique la generación, la evaluación y la mejora de los archivos de contexto y las skills de una metodología asistida por agentes, con evidencia trazable en cada paso y con la decisión de cambio en manos de una persona.

## Justificación

La evidencia de 2026 indica que un componente sin evaluar puede ser inútil o dañino, y que los agentes aún no producen buenos componentes por sí solos. Esto hace necesario un ciclo que integre la verificación y deje la decisión de cambio a una persona.

### Evidencia de que la evaluación no puede ser opcional

- **Archivos de contexto.** En varios agentes y modelos, los archivos AGENTS.md redujeron la tasa de éxito frente a no tener contexto y aumentaron el costo de inferencia más de un 20% ([Gloaguen et al., ICLR 2026](https://arxiv.org/abs/2602.11988)).
- **Skills de ingeniería de software.** 39 de 49 skills públicas no mejoraron la tasa de aprobación; la ganancia media fue de +1,2% ([Han et al., 2026](https://arxiv.org/abs/2603.15401)).
- **Skills autogeneradas.** Las skills curadas por humanos aportan +16,2 puntos porcentuales en promedio, mientras que las que genera el propio modelo dan −1,3 puntos ([SkillsBench](https://arxiv.org/abs/2602.12670)).
- **Uso realista.** Cuando el agente debe elegir entre 34.000 skills, la ganancia cae hasta acercarse a no usar skills ([Liu et al., 2026](https://arxiv.org/abs/2604.04323)).

### Relevancia práctica

El ecosistema crece más rápido que su control de calidad. Se crearon más de 84.000 skills en 136 días ([Han et al., 2026](https://arxiv.org/abs/2603.15401)), y el 26,1% de las skills comunitarias analizadas contiene vulnerabilidades ([Xu y Yan, 2026](https://arxiv.org/abs/2602.12430)). Los equipos que construyen metodologías para software, hardware o ciencia necesitan un proceso reproducible, no ensayo y error.

### Por qué solo archivos de contexto y skills

El marco se limita a los dos componentes que el agente consume directamente: texto que entra en su contexto, que sigue como instrucción y que orienta las acciones que ejecuta.

- **Influencia directa en el comportamiento.** Un archivo de contexto o una skill cambia cómo trabaja el agente en cada paso. Un hook, un servidor MCP o un entorno condicionan qué puede hacer el agente, pero no le dicen cómo trabajar.
- **Mayor margen de mejora.** Son texto que una persona o un agente puede reescribir, y su efecto se mide comparando ejecuciones con y sin ellos. La evidencia de 2026 sobre componentes que ayudan o perjudican se concentra en estos dos tipos.
- **Otra forma de verificación.** Hooks y entornos son código o configuración determinista, y se prueban con las técnicas habituales de ingeniería de software. Las descripciones MCP y las definiciones de subagentes también son texto, pero dependen de una implementación o de un contexto aparte; se dejan como trabajo futuro.

Los demás componentes se tratan como infraestructura fija del harness: se mantienen iguales entre condiciones experimentales y GEM no los genera, evalúa ni mejora.

### Por qué mejora supervisada y no optimización

Optimizar supone una función objetivo y una búsqueda autónoma que la maximiza, como hace [Meta-Harness](https://arxiv.org/abs/2603.28052) sobre el código del harness. Esa búsqueda puede sobreajustarse a los casos de evaluación, introducir regresiones fuera de ellos o cambiar el comportamiento del agente de formas que nadie revisó.

La mejora supervisada mantiene a los agentes como proponentes y a las personas como decisoras. Cada propuesta llega con su evidencia: el cambio exacto, el efecto medido, las regresiones y el costo. Esta posición es coherente con la evidencia de que los modelos aún no redactan bien el conocimiento procedimental que sí aprovechan.

## Estado del arte: fragmentación por fase

Cada línea de trabajo cubre una o dos fases y casi siempre un solo tipo de componente. Ninguna cierra el ciclo completo con una compuerta humana explícita.

| Fase | Qué existe | Trabajos representativos | Qué falta |
| --- | --- | --- | --- |
| Generación | Síntesis de skills desde trayectorias, documentos o fuentes de dominio | [SkillGen](https://www.microsoft.com/en-us/research/publication/skillgen-verified-inference-time-agent-skill-synthesis/), [MIND-Skill](https://arxiv.org/abs/2605.08670), [SkillFoundry](https://arxiv.org/abs/2604.03964), [SkillCenter](https://arxiv.org/abs/2607.07676) | Contrato explícito del componente y casos de evaluación creados junto con él |
| Evaluación | Benchmarks pareados, pruebas en CI, auditorías estáticas y de seguridad | [SkillsBench](https://arxiv.org/abs/2602.12670), [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401), [AEVAL](https://arxiv.org/abs/2607.16345), [ACES](https://arxiv.org/abs/2608.20614), [SkillTester](https://arxiv.org/abs/2603.28815), [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988) | Que la evidencia alimente la siguiente versión del componente |
| Mejora | Evolución de skills y búsqueda sobre el harness, en general autónoma | [EvoSkill](https://arxiv.org/abs/2603.02766), [CoEvoSkills](https://arxiv.org/abs/2604.01687), [Meta Context Engineering](https://arxiv.org/abs/2601.21557), [Meta-Harness](https://arxiv.org/abs/2603.28052) | Decisión humana con un paquete de evidencia; control de regresiones |
| Marcos integradores | Visiones, taxonomías y modelos de gobernanza | [Promptware Engineering](https://arxiv.org/abs/2503.02400), [SASE](https://arxiv.org/abs/2509.06216), [NLAH](https://arxiv.org/abs/2603.25723), [Xu y Yan](https://arxiv.org/abs/2602.12430), [Dynamic Agent Skills](https://www.alphaxiv.org/abs/2607.10113) | Herramientas que implementen el ciclo y validación empírica |

### Trabajos más cercanos y diferencia con GEM

- **SkillCenter** encadena adquisición, compuerta de calidad y generación, pero produce bibliotecas masivas de skills. No evalúa de forma pareada cada versión ni gestiona la mejora con decisión humana.
- **AEVAL y ACES** integran la evaluación de skills en CI. Detectan problemas, pero no generan ni proponen la corrección.
- **SkillGen** mide reparaciones y regresiones de una skill sintetizada. GEM adopta esa métrica y la extiende a todo el ciclo y a los archivos de contexto.
- **Meta-Harness y Meta Context Engineering** cierran el ciclo, pero de forma autónoma y orientada a maximizar una métrica. En GEM, esas técnicas pueden actuar como generadores de propuestas, nunca como decisores.
- **Promptware Engineering y SASE** aportan el marco de ingeniería de software. GEM los concreta para componentes de harness y los implementa en herramientas.
- **Los ciclos de vida de Xu y Yan y de Li** describen etapas y niveles de confianza para skills. GEM toma esas etapas como referencia y las operacionaliza.

## Pregunta de investigación e hipótesis

**Pregunta principal:** ¿En qué medida un marco que unifica la generación, la evaluación y la mejora supervisada de los archivos de contexto y las skills de una metodología asistida por agentes mejora su utilidad, su confiabilidad y su trazabilidad, frente a prácticas fragmentadas por fase?

**Subpreguntas:**

1. ¿Qué elementos comunes comparten los archivos de contexto y las skills, de modo que puedan describirse con un mismo contrato y evaluarse con un mismo protocolo?
2. ¿Generar un componente junto con su contrato y sus casos de evaluación produce componentes más útiles que generarlo de forma directa?
3. ¿Una mejora con compuerta humana alcanza ganancias comparables a una mejora autónoma, con menos regresiones?
4. ¿Cuánto esfuerzo humano exige la supervisión, y cómo influye el paquete de evidencia en ese esfuerzo y en la calidad de la decisión?

**Hipótesis:**

- **H1.** Los componentes producidos con el ciclo GEM obtienen un efecto pareado mayor (diferencia en tasa de éxito con y sin el componente) que los generados de forma directa por un agente sin ciclo de evaluación.
- **H2.** Después de k iteraciones, la mejora supervisada logra un efecto pareado no inferior al de la mejora autónoma, con una tasa de regresiones menor y con todos los cambios trazables a su evidencia.
- **H3.** El paquete de evidencia reduce el tiempo de revisión humana por propuesta sin reducir el acuerdo entre la decisión tomada y la de un panel de expertos.

Los márgenes de no inferioridad (H2) y las diferencias mínimas relevantes (H1, H3) se fijarán en un estudio piloto antes de la evaluación principal.

## Objetivos

**Objetivo general:** Desarrollar y validar un marco metodológico, sustentado en un conjunto de herramientas especializadas, que unifique la generación, la evaluación y la mejora supervisada de los archivos de contexto y las skills que orientan y estructuran las metodologías de trabajo asistido por agentes de IA.

**Objetivos específicos:**

1. Caracterizar los archivos de contexto y las skills de los harnesses actuales y sus modos de fallo, y definir un modelo unificado de componente con un contrato común a ambos.
2. Diseñar el ciclo GEM: sus procesos, artefactos, roles y compuertas de decisión humana, con trazabilidad entre la evidencia y cada cambio.
3. Implementar el conjunto de herramientas que soporta el ciclo: generador guiado por contrato, validador estático, banco de evaluación pareada, proponente de mejoras, compuerta de revisión y registro versionado.
4. Evaluar experimentalmente el marco en tres dominios (software, hardware e investigación científica) frente a líneas base de generación directa y de mejora autónoma.
5. Evaluar con practicantes el esfuerzo de supervisión, la calidad de las decisiones y la usabilidad del marco.

## Marco conceptual

GEM trata cada archivo de contexto y cada skill como un componente con contrato, versiones y evidencia, y define tres fases que operan sobre esa misma representación.

### Componente

Un componente es un artefacto versionado, legible por personas, que el harness carga en el contexto del agente para orientar o estructurar su trabajo. La investigación considera dos tipos:

| Tipo | Función en la metodología | Artefacto típico | Qué se verifica |
| --- | --- | --- | --- |
| Archivo de contexto | Orienta: reglas y convenciones del proyecto | AGENTS.md, CLAUDE.md | Efecto en la tasa de éxito y en el costo; requisitos innecesarios |
| Skill | Estructura: procedimiento de un tipo de tarea | SKILL.md con scripts y referencias | Activación correcta, fidelidad al procedimiento, utilidad pareada |

Subagentes, hooks, herramientas MCP y entornos de ejecución quedan fuera del marco y se tratan como infraestructura fija del harness (ver *Alcance, limitaciones y riesgos*).

### Contrato del componente

El contrato es el elemento que unifica las fases. Se escribe antes que el componente y lo acompaña en cada versión:

- **Propósito:** qué problema de la metodología resuelve.
- **Disparador:** cuándo debe actuar el componente.
- **Entradas, salidas y dependencias:** herramientas, archivos o servicios que necesita.
- **Criterios de aceptación:** qué debe cumplir el resultado para considerarse correcto.
- **Casos de evaluación:** tareas con verificador, divididas en un conjunto de desarrollo y uno reservado.
- **Límites:** presupuesto de contexto y, en las skills, herramientas y scripts que puede usar.

### Las tres fases

- **Generar:** producir un componente y sus casos de evaluación a partir del contrato. Puede hacerlo un agente, una persona o ambos.
- **Evaluar:** medir el componente de forma estática (formato, seguridad, presupuesto de contexto) y dinámica (ejecuciones pareadas con y sin el componente).
- **Mejorar:** convertir la evidencia de evaluación o de uso real en una propuesta de cambio, que una persona acepta, rechaza o devuelve.

### Mejora supervisada frente a optimización

En GEM, **mejorar** significa proponer un cambio acotado, justificado por evidencia y aprobado por una persona. **Optimizar** significa buscar de forma autónoma la configuración que maximiza una métrica. GEM admite técnicas de optimización solo como fuente de propuestas.

| Fase | Puede hacer el agente | Decide la persona |
| --- | --- | --- |
| Generar | Redactar el contrato, el componente y los casos de evaluación | Aprobar el contrato y los criterios de aceptación |
| Evaluar | Ejecutar las pruebas y preparar el informe de evidencia | Revisar las muestras de trayectorias y validar el evaluador |
| Mejorar | Analizar fallos y proponer cambios con su evidencia | Aceptar, rechazar o devolver cada cambio; publicar versiones |

## Metodología

La investigación sigue Design Science Research (Hevner et al., 2004; Peffers et al., 2007): se construye un artefacto, el marco GEM con sus herramientas, y se evalúa con experimentos controlados y con practicantes.

### Fases

1. **Caracterización (objetivo 1).** Mapeo sistemático de la literatura según las guías de Kitchenham. Análisis de componentes públicos (skills y archivos AGENTS.md y CLAUDE.md) para extraer los elementos comunes del contrato y una taxonomía de modos de fallo.
2. **Diseño (objetivo 2).** Definición del modelo de componente, del ciclo GEM y de sus compuertas. Revisión del diseño con 3 a 5 expertos antes de implementarlo.
3. **Implementación (objetivo 3).** Desarrollo incremental de las herramientas, compatibles con el estándar abierto Agent Skills y con harnesses basados en archivos.
4. **Evaluación experimental (objetivo 4).** Experimentos pareados en tres dominios, descritos abajo.
5. **Evaluación con practicantes (objetivo 5).** Estudio en el que desarrolladores e investigadores usan GEM para construir y mejorar componentes de su propio trabajo.
6. **Comunicación.** Publicación de resultados, herramientas y datos.

### Diseño experimental

**Dominios y tareas.**

- **Software:** para skills, tareas de [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401) y del subconjunto de software de [SkillsBench](https://arxiv.org/abs/2602.12670); para archivos de contexto, repositorios con AGENTS.md o CLAUDE.md del estudio de [Gloaguen et al.](https://arxiv.org/abs/2602.11988).
- **Hardware:** tareas de diseño y verificación en Verilog del benchmark CVDP, en [un harness agéntico abierto para Verilog](https://arxiv.org/abs/2603.19347).
- **Investigación científica:** tareas científicas de SkillsBench y tareas propias de análisis de datos con verificador.

**Condiciones** (cada tarea se ejecuta en todas):

| Código | Condición | Para qué sirve |
| --- | --- | --- |
| C0 | Sin componente | Línea base del agente |
| C1 | Componente generado directamente por un agente, sin ciclo | Línea base de generación (H1) |
| C2 | Componente curado de referencia, cuando exista | Referencia de calidad humana |
| C3 | Componente GEM tras generar y evaluar | H1 |
| C4 | Componente GEM tras k ciclos de mejora supervisada | H2 |
| C5 | Componente tras k ciclos de mejora autónoma, sin compuerta | H2 |

**Controles.** Al menos tres combinaciones de agente y modelo, una de ellas con un modelo de pesos abiertos. Ejecución en contenedores (Harbor) con un mínimo de cinco repeticiones por tarea y condición. El harness, sus herramientas y el entorno de ejecución se mantienen fijos entre condiciones; solo cambia el archivo de contexto o la skill evaluada. Los casos de evaluación usados para mejorar se separan de los casos reservados con que se informa el resultado.

**Métricas.**

| Métrica | Definición | Hipótesis |
| --- | --- | --- |
| Efecto pareado | Diferencia de tasa de éxito con y sin el componente | H1, H2 |
| Reparaciones y regresiones | Tareas que el componente arregla o rompe frente a C0 | H2 |
| Costo | Tokens, tiempo de ejecución y llamadas a herramientas | H1, H2 |
| Activación y fidelidad | Si el componente se activa cuando debe y si su procedimiento se sigue | H1 |
| Trazabilidad | Proporción de cambios vinculados a evidencia y a una decisión | H2 |
| Tiempo de revisión | Minutos por propuesta revisada | H3 |
| Calidad de la decisión | Acuerdo entre la decisión del revisor y la de un panel de expertos | H3 |
| Usabilidad | System Usability Scale (SUS) y entrevistas | Objetivo 5 |

**Análisis estadístico.** Prueba de McNemar para los resultados binarios pareados y Wilcoxon para costos y tiempos. Intervalos de confianza al 95% por bootstrap y corrección de Holm para comparaciones múltiples. Regresión logística de efectos mixtos con tarea y modelo como efectos aleatorios.

**Amenazas a la validez y mitigación.**

- *Sobreajuste a los casos de evaluación:* informe solo sobre los casos reservados.
- *No determinismo de los modelos:* repeticiones e intervalos de confianza.
- *Sesgo de los evaluadores LLM:* contraste con etiquetas humanas en una muestra.
- *Contaminación de benchmarks:* inclusión de tareas propias creadas después de la fecha de corte de los modelos.

## Arquitectura del marco y conjunto de herramientas

GEM conecta siete herramientas alrededor de un registro versionado, y solo la decisión humana mueve un componente al registro.

&#91;embedded content: ciclo GEM · 7 etapas y un bucle de mejora supervisada\]

Cada versión nueva, venga de la generación inicial o de una mejora, vuelve a pasar por la validación estática y la evaluación pareada antes de llegar a la decisión humana.

| Herramienta | Fase | Función | Quién decide |
| --- | --- | --- | --- |
| Diseñador de contratos | Generar | Guía la redacción del contrato a partir de la metodología y el dominio | Persona |
| Generador guiado por contrato | Generar | Produce el componente y sus casos de evaluación; admite generadores intercambiables | — |
| Validador estático | Evaluar | Revisa formato, esquema, presupuesto de contexto, requisitos innecesarios y seguridad de los scripts incluidos | Bloqueo automático si falla |
| Banco de evaluación pareada | Evaluar | Ejecuta las tareas con y sin el componente en contenedores; calcula efecto, reparaciones, regresiones y costo | — |
| Proponente de mejoras | Mejorar | Analiza trazas de evaluación y de uso, y redacta propuestas de cambio con su diff | — |
| Compuerta de revisión | Decidir | Presenta el paquete de evidencia y registra la decisión con su justificación | Persona |
| Registro versionado | Todas | Guarda contratos, versiones, evidencias y decisiones en un repositorio git | — |

## Alcance, limitaciones y riesgos

La investigación se limita a archivos de contexto y skills, en harnesses basados en archivos y con mejora por decisión humana; no entrena ni ajusta modelos.

**Incluye:**

- Archivos de contexto (AGENTS.md, CLAUDE.md y equivalentes) y skills.
- Harnesses compatibles con el estándar abierto Agent Skills y con archivos de contexto tipo AGENTS.md.
- Tres dominios: software, hardware e investigación científica.

**No incluye:**

- Subagentes, hooks, herramientas MCP y entornos de ejecución. Se mantienen fijos como infraestructura del harness y quedan como trabajo futuro.
- Ajuste fino o entrenamiento de modelos.
- Optimización autónoma sin supervisión como resultado final; solo se usa como línea base (C5) y como fuente de propuestas.
- Gobernanza de mercados públicos de skills o distribución entre organizaciones.

**Riesgos:**

| Riesgo | Mitigación |
| --- | --- |
| Costo de cómputo de las ejecuciones repetidas | Piloto para dimensionar; subconjuntos estratificados de tareas; modelos de pesos abiertos para parte de los experimentos |
| Cambios frecuentes en los formatos de las plataformas | Modelo de componente independiente de la plataforma, con adaptadores por harness |
| Pocos practicantes disponibles para el estudio | Convocatoria temprana en comunidades y grupos de investigación; diseño intrasujeto |
| Resultados no transferibles entre modelos | Al menos tres combinaciones de agente y modelo; informe por modelo |
| Benchmarks que cambian de versión | Versiones fijadas y publicadas junto con los resultados |

## Resultados esperados y contribuciones

La principal contribución es un ciclo de vida verificable para los componentes de metodologías asistidas por agentes, respaldado por herramientas y por evidencia empírica.

- **Contribución conceptual:** un modelo unificado de componente con contrato y el ciclo GEM, con compuertas humanas definidas por fase.
- **Contribución tecnológica:** un conjunto de herramientas de código abierto que implementa el ciclo e integra generación, validación estática, evaluación pareada, propuestas de mejora y registro versionado.
- **Contribución metodológica:** un protocolo reproducible de evaluación pareada común a archivos de contexto y skills.
- **Contribución empírica:** evidencia sobre H1 a H3 en tres dominios y un conjunto de datos público de componentes con sus versiones, evidencias y decisiones humanas.

**Productos de difusión previstos:** un artículo de mapeo sistemático; un artículo con el marco y la evaluación experimental en una conferencia de ingeniería de software (ICSE, FSE o ASE) o en una revista como ACM TOSEM; un artículo corto con el estudio de practicantes en un taller especializado, como AgentSkills (ACM CAIS).

## Cronograma

El plan dura 24 meses y deja la evaluación experimental para cuando las herramientas ya son estables, después de un piloto que fija los umbrales de las hipótesis.

&#91;embedded content: cronograma · 6 fases y 4 hitos en 24 meses\]

Las fases se solapan a propósito: la implementación empieza con el diseño aún abierto, y el estudio con practicantes usa la versión 1.0 de las herramientas mientras siguen los experimentos.

## Consideraciones éticas y de seguridad

Toda ejecución ocurre en contenedores aislados y ningún agente publica cambios sin aprobación humana registrada.

- **Componentes de terceros.** Antes de ejecutar una skill de terceros se aplica un escaneo de seguridad. Estudios recientes confirmaron 157 skills maliciosas entre 98.380 revisadas ([Liu et al., 2026](https://arxiv.org/abs/2602.06547)).
- **Aislamiento.** Contenedores sin credenciales reales, con red restringida y permisos mínimos declarados en el contrato.
- **Estudio con practicantes.** Consentimiento informado, datos anonimizados y aprobación del comité de ética de la institución.
- **Licencias.** Se respetan las licencias de los componentes y benchmarks reutilizados, y se publican solo artefactos con licencia compatible.
- **Rendición de cuentas.** El registro guarda quién aprobó cada cambio y con qué evidencia.
- **Costo y huella.** Se informa el consumo de cómputo de cada experimento.

## Referencias

La mayoría son preprints de 2026; antes de citarlos conviene verificar la versión y si ya fueron publicados con revisión por pares.

**Metodología**

- Hevner, A. R., March, S. T., Park, J. y Ram, S. (2004). Design science in information systems research. *MIS Quarterly*, 28(1), 75–105.
- Peffers, K., Tuunanen, T., Rothenberger, M. A. y Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems*, 24(3), 45–77.
- Kitchenham, B. y Charters, S. (2007). *Guidelines for performing systematic literature reviews in software engineering*. EBSE Technical Report.

**Harness y marcos de ingeniería**

- Chen, Z. et al. Promptware Engineering: Software Engineering for Prompt-Enabled Systems. *ACM TOSEM* (aceptado). [arXiv:2503.02400](https://arxiv.org/abs/2503.02400)
- Hassan, A. E. et al. (2025). Agentic Software Engineering: Foundational Pillars and a Research Roadmap. [arXiv:2509.06216](https://arxiv.org/abs/2509.06216)
- He, C. et al. (2026). Harness Engineering for Language Agents: The Harness Layer as Control, Agency, and Runtime. [Preprints 202603.1756](https://www.preprints.org/manuscript/202603.1756)
- Zhong, H. y Zhu, S. (2026). AI Harness Engineering: A Runtime Substrate for Foundation-Model Software Agents. [arXiv:2605.13357](https://arxiv.org/abs/2605.13357)
- Pan, L. et al. (2026). Natural-Language Agent Harnesses. [arXiv:2603.25723](https://arxiv.org/abs/2603.25723)
- Lee, Y. et al. (2026). Meta-Harness: End-to-End Optimization of Model Harnesses. [arXiv:2603.28052](https://arxiv.org/abs/2603.28052)

**Archivos de contexto y configuración**

- Gloaguen, T. et al. (2026). Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? ICLR 2026. [arXiv:2602.11988](https://arxiv.org/abs/2602.11988)
- Chatlatanagulchai, W. et al. (2025). Agent READMEs: An Empirical Study of Context Files for Agentic Coding. [arXiv:2511.12884](https://arxiv.org/abs/2511.12884)
- Configuring Agentic AI Coding Tools: An Exploratory Study (2026). [arXiv:2602.14690](https://arxiv.org/abs/2602.14690)

**Skills: revisiones y ciclo de vida**

- Xu, R. y Yan, Y. (2026). Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward. Workshop AgentSkills, ACM CAIS 2026. [arXiv:2602.12430](https://arxiv.org/abs/2602.12430)
- Li, Y. (2026). Dynamic Agent Skills: A Lifecycle Survey and Taxonomy of Evolving Skill Libraries. *TMLR*. [arXiv:2607.10113](https://www.alphaxiv.org/abs/2607.10113)
- SoK: Agentic Skills — Beyond Tool Use in LLM Agents (2026). [arXiv:2602.20867](https://arxiv.org/abs/2602.20867)

**Evaluación de skills**

- Li, X. et al. (2026). SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks. NeurIPS 2026. [arXiv:2602.12670](https://arxiv.org/abs/2602.12670)
- Han, T. et al. (2026). SWE-Skills-Bench: Do Agent Skills Actually Help in Real-World Software Engineering? [arXiv:2603.15401](https://arxiv.org/abs/2603.15401)
- Liu, Y. et al. (2026). How Well Do Agentic Skills Work in the Wild. [arXiv:2604.04323](https://arxiv.org/abs/2604.04323)
- Anand, T. S. et al. (2026). AEVAL: From Anecdotal to Deterministic Testing for Agentic Skill Workflows. [arXiv:2607.16345](https://arxiv.org/abs/2607.16345)
- Evaluating Skills, Not Just Agents: Agentic Continuous Evaluation of Skills (ACES) (2026). [arXiv:2608.20614](https://arxiv.org/abs/2608.20614)
- Wang, L. et al. (2026). SkillTester: Benchmarking Utility and Security of Agent Skills. [arXiv:2603.28815](https://arxiv.org/abs/2603.28815)

**Generación y evolución**

- Ma, Y. et al. (2026). SkillGen: Verified Inference-Time Agent Skill Synthesis. [Microsoft Research](https://www.microsoft.com/en-us/research/publication/skillgen-verified-inference-time-agent-skill-synthesis/)
- EvoSkill (2026). [arXiv:2603.02766](https://arxiv.org/abs/2603.02766)
- Zhang, H. et al. (2026). CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification. [arXiv:2604.01687](https://arxiv.org/abs/2604.01687)
- Li, Y. et al. (2026). MIND-Skill: Quality-Guaranteed Skill Generation via Multi-Agent Induction and Deduction. [arXiv:2605.08670](https://arxiv.org/abs/2605.08670)
- Ye, H. et al. (2026). Meta Context Engineering via Agentic Skill Evolution. ICML 2026, PMLR 306. [arXiv:2601.21557](https://arxiv.org/abs/2601.21557)
- Shen, S. et al. (2026). SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources. [arXiv:2604.03964](https://arxiv.org/abs/2604.03964)
- SkillCenter: A Large-Scale Source-Grounded Skill Library for Autonomous AI Agents (2026). [arXiv:2607.07676](https://arxiv.org/abs/2607.07676)

**Seguridad y dominios**

- Liu, Y. et al. (2026). Malicious Agent Skills in the Wild: A Large-Scale Security Empirical Study. [arXiv:2602.06547](https://arxiv.org/abs/2602.06547)
- Du, Z. y Pinckney, N. (2026). Trace2Skill: Verifier-Guided Skill Evolution for Long-Context EDA Agents. [arXiv:2605.21810](https://arxiv.org/abs/2605.21810)
- Agentic framework for Verilog generation on CVDP (2026). [arXiv:2603.19347](https://arxiv.org/abs/2603.19347)
- Kassis, T. et al. (2026). Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. [arXiv:2609.00065](https://arxiv.org/abs/2609.00065)
