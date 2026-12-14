# Diagramas del kit de herramientas de GEM · v0

Un diagrama de flujo por herramienta, con sus entradas, su propósito, sus salidas y los puntos de decisión. Acompaña a `kit_herramientas_v0.md`, que tiene la evidencia de cada decisión. Los diagramas usan Mermaid: GitHub y la mayoría de los visores de Markdown los dibujan directamente.

## Leyenda

```mermaid
flowchart LR
    E["Entrada"]:::entrada
    T["Herramienta"]:::herramienta
    S["Salida"]:::salida
    D{"Decisión automática"}:::auto
    H{{"Decisión humana"}}:::humano
    B["Bloqueo"]:::bloqueo
    N["Otra herramienta del kit"]:::siguiente

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef bloqueo fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## Vista general

Cómo se conectan las nueve herramientas y dónde decide la persona (H1 a H6).

```mermaid
flowchart TD
    N0["Necesidad de la metodología"]:::entrada --> T1["T1 · Diseñador de contratos"]:::herramienta
    T1 --> H1{{"H1 · Aprobar contrato,<br/>casos y verificadores"}}:::humano
    H1 -->|"devuelto"| T1
    H1 -->|"aprobado"| T2["T2 · Generador guiado por contrato"]:::herramienta
    EXT["Componente escrito a mano<br/>o de terceros"]:::entrada --> T3
    EXT --> T5
    T2 --> T3["T3 · Validador estático"]:::herramienta
    T2 --> T5["T5 · Auditor de seguridad"]:::herramienta
    COL["Colección completa"]:::entrada --> T4["T4 · Auditor de colección"]:::herramienta
    T3 -->|"no se puede cargar"| B1["Bloqueo"]:::bloqueo
    T5 -->|"hallazgo crítico"| B2["Bloqueo"]:::bloqueo
    T5 -->|"hallazgos no críticos"| H2{{"H2 · Aceptar riesgo"}}:::humano
    H2 -->|"rechazado"| B2
    T3 -->|"pasa"| T6["T6 · Banco de evaluación pareada<br/>casos de desarrollo"]:::herramienta
    H2 -->|"aceptado"| T6
    T5 -->|"sin hallazgos"| T6
    T4 -->|"distractores"| T6
    T6 --> H3{{"H3 · Validar verificadores<br/>y muestra de trazas"}}:::humano
    H3 --> T7["T7 · Analizador de trazas<br/>y priorizador"]:::herramienta
    T3 -.->|"hallazgos"| T7
    T4 -.->|"conflictos"| T7
    T5 -.->|"hallazgos"| T7
    T7 -->|"hay P1 o P2"| T8["T8 · Proponente de mejoras"]:::herramienta
    T8 -->|"nueva versión"| T3
    T8 --> H4{{"H4 · Aceptar, rechazar<br/>o devolver"}}:::humano
    T7 -->|"no quedan P1 ni P2"| R["T6 · Evaluación final<br/>casos reservados"]:::herramienta
    R --> H5{{"H5 · Publicar, retirar<br/>o seguir"}}:::humano
    H4 --> T9["T9 · Compuerta y registro"]:::herramienta
    H5 --> T9
    T9 --> H6{{"H6 · Parar o<br/>siguiente iteración"}}:::humano
    H6 -->|"siguiente iteración"| T6
    T9 -.->|"cambio de contenido,<br/>modelo o harness"| T3

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef bloqueo fill:#2d3748,stroke:#1a202c,color:#ffffff
```

---

## T1 · Diseñador de contratos

**Propósito:** definir qué debe hacer el componente antes de escribirlo, con requisitos mínimos y con sus propias pruebas.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Necesidad de la metodología"]:::entrada
        e2["Dominio"]:::entrada
        e3["AGENTS.md y skills existentes"]:::entrada
    end

    T1["T1 · Diseñador de contratos<br/>LLM con plantilla determinista"]:::herramienta

    subgraph OUT["Salidas"]
        direction TB
        s1["Contrato<br/>propósito · disparador<br/>entradas y salidas · criterios<br/>límites · presupuesto de tokens"]:::salida
        s2["Casos de evaluación con verificador<br/>desarrollo y reservados<br/>incluye casos negativos"]:::salida
    end

    H1{{"H1 · La persona aprueba<br/>contrato, casos y verificadores"}}:::humano
    NX["T2 · Generador"]:::siguiente

    e1 --> T1
    e2 --> T1
    e3 --> T1
    T1 --> s1
    T1 --> s2
    s1 --> H1
    s2 --> H1
    H1 -->|"aprobado"| NX
    H1 -->|"devuelto"| T1

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T2 · Generador guiado por contrato

**Propósito:** escribir el componente a partir del contrato aprobado, dentro de su presupuesto. No escribe sus propias pruebas, y lo que produce nunca se da por bueno sin medirlo.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Contrato aprobado"]:::entrada
        e2["Trayectorias de éxito y de fallo<br/>opcional"]:::entrada
    end

    T2["T2 · Generador guiado por contrato<br/>LLM · generadores intercambiables"]:::herramienta

    subgraph OUT["Salidas"]
        direction TB
        s1["Componente<br/>SKILL.md con recursos<br/>o AGENTS.md"]:::salida
        s0["No produce casos de evaluación"]:::nota
    end

    N3["T3 · Validador estático"]:::siguiente
    N5["T5 · Auditor de seguridad"]:::siguiente

    e1 --> T2
    e2 -.-> T2
    T2 --> s1
    T2 -.- s0
    s1 --> N3
    s1 --> N5

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef nota fill:#ffffff,stroke:#a0aec0,color:#718096,stroke-dasharray:2 2
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T3 · Validador estático

**Propósito:** revisar el componente sin ejecutarlo. Solo bloquea si no se puede cargar; los demás hallazgos son candidatos que se priorizan después de ejecutar.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Componente"]:::entrada
        e2["Contrato"]:::entrada
        e3["Repositorio<br/>para rutas y comandos del AGENTS.md"]:::entrada
    end

    subgraph T3["T3 · Validador estático"]
        direction TB
        d1["Determinista<br/>formato y esquema · tokens frente al presupuesto<br/>rutas, comandos y referencias"]:::herramienta
        d2["LLM<br/>descripción ausente o corta · contenido no accionable<br/>coherencia entre documentación, scripts y configuración"]:::herramienta
    end

    C{"¿Se puede cargar?"}:::auto
    B["Bloqueo automático"]:::bloqueo
    s1["Hallazgos con ubicación,<br/>tipo y severidad estática"]:::salida
    N6["T6 · Banco de evaluación"]:::siguiente
    N7["T7 · Priorizador"]:::siguiente

    e1 --> T3
    e2 --> T3
    e3 --> T3
    T3 --> C
    C -->|"no"| B
    C -->|"sí"| N6
    T3 --> s1
    s1 --> N7

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef bloqueo fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T4 · Auditor de colección

**Propósito:** encontrar problemas que solo existen entre componentes. Lo que encuentra se comprueba después en ejecución, con casos distractores.

```mermaid
flowchart LR
    subgraph IN["Entrada"]
        direction TB
        e1["Colección completa<br/>AGENTS.md · CLAUDE.md · todas las skills"]:::entrada
    end

    T4["T4 · Auditor de colección<br/>LLM con similitud semántica"]:::herramienta

    subgraph OUT["Salidas"]
        direction TB
        s1["Pares en conflicto<br/>disparadores solapados · duplicados<br/>contradicciones con AGENTS.md u otra skill"]:::salida
        s2["Casos distractores<br/>para la prueba de activación"]:::salida
    end

    N6["T6 · Banco de evaluación<br/>qué skill elige el agente"]:::siguiente
    N7["T7 · Priorizador"]:::siguiente

    e1 --> T4
    T4 --> s1
    T4 --> s2
    s1 --> N7
    s2 --> N6

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T5 · Auditor de seguridad

**Propósito:** impedir que se ejecute un componente peligroso. Analiza juntos el código y las instrucciones y, si hace falta, lo ejecuta en un sandbox.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Componente de terceros<br/>o versión con scripts nuevos o cambiados"]:::entrada
        e2["Contrato<br/>capacidades y límites declarados"]:::entrada
    end

    subgraph T5["T5 · Auditor de seguridad"]
        direction TB
        a1["Análisis de scripts<br/>patrones peligrosos"]:::herramienta
        a2["Análisis de instrucciones<br/>inyección, exfiltración, escalada"]:::herramienta
        a3["Capacidades declaradas<br/>frente a usadas"]:::herramienta
        a4["Ejecución en sandbox<br/>si hace falta"]:::herramienta
    end

    s1["Hallazgos de seguridad<br/>con ubicación y severidad"]:::salida
    C{"¿Severidad?"}:::auto
    B["Bloqueo automático"]:::bloqueo
    H2{{"H2 · La persona acepta<br/>o rechaza el riesgo"}}:::humano
    N6["T6 · Banco de evaluación"]:::siguiente

    e1 --> T5
    e2 --> T5
    T5 --> s1
    s1 --> C
    C -->|"crítica"| B
    C -->|"no crítica"| H2
    C -->|"sin hallazgos"| N6
    H2 -->|"acepta"| N6
    H2 -->|"rechaza"| B

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef bloqueo fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T6 · Banco de evaluación pareada

**Propósito:** medir si el componente realmente ayuda, ejecutando las mismas tareas con y sin él en cada configuración de agente y modelo.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Componente validado<br/>pasó T3 y T5"]:::entrada
        e2["Casos del contrato<br/>desarrollo en cada iteración<br/>reservados solo en H5"]:::entrada
        e3["Configuraciones<br/>agente y modelo"]:::entrada
        e4["Distractores de T4"]:::entrada
    end

    subgraph T6["T6 · Banco de evaluación pareada · en contenedores"]
        direction TB
        r0["Ejecución SIN el componente"]:::herramienta
        r1["Ejecución CON el componente"]:::herramienta
        v["Verificadores deterministas<br/>juez LLM solo si no hay verificador"]:::herramienta
        r0 --> v
        r1 --> v
    end

    subgraph OUT["Salidas por configuración"]
        direction TB
        s1["Activación<br/>solo skills"]:::salida
        s2["Efecto pareado<br/>con intervalo"]:::salida
        s3["Reparaciones y regresiones<br/>caso por caso"]:::salida
        s4["Costo<br/>tokens · tiempo · llamadas"]:::salida
        s5["Trazas guardadas"]:::salida
    end

    H3{{"H3 · La persona valida verificadores<br/>y revisa una muestra de trazas"}}:::humano
    N7["T7 · Priorizador"]:::siguiente

    e1 --> T6
    e2 --> T6
    e3 --> T6
    e4 --> T6
    T6 --> s1
    T6 --> s2
    T6 --> s3
    T6 --> s4
    T6 --> s5
    s5 --> H3
    H3 --> N7

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T7 · Analizador de trazas y priorizador

**Propósito:** decidir qué arreglar primero según el riesgo real. Lo que cuenta es si el problema aparece en la ejecución y qué efecto tiene, no cuántos hallazgos hay.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Hallazgos de T3, T4 y T5"]:::entrada
        e2["Trazas y resultados de T6"]:::entrada
    end

    T7["T7 · Analizador de trazas<br/>LLM lee trazas · reglas deterministas priorizan"]:::herramienta

    Q1{"¿Seguridad crítica<br/>o no carga?"}:::auto
    Q2{"¿Se alcanza<br/>en las trazas?"}:::auto
    Q3{"¿Causa fallos<br/>o regresiones?"}:::auto

    P0["P0 · Bloqueo"]:::bloqueo
    P1["P1 · Atacar primero"]:::salida
    P2["P2 · Atacar si la metodología<br/>usa los modelos afectados"]:::salida
    P3["P3 · Registrar<br/>corregir solo si ahorra tokens"]:::salida

    N8["T8 · Proponente de mejoras"]:::siguiente
    N9["T9 · Registro"]:::siguiente
    NR["Si no quedan P1 ni P2:<br/>evaluación final en reservados"]:::siguiente

    e1 --> T7
    e2 --> T7
    T7 --> Q1
    Q1 -->|"sí"| P0
    Q1 -->|"no"| Q2
    Q2 -->|"no"| P3
    Q2 -->|"sí"| Q3
    Q3 -->|"sí"| P1
    Q3 -->|"no o solo en algunos modelos"| P2
    P1 --> N8
    P2 --> N8
    P3 --> N9
    T7 -.-> NR

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef bloqueo fill:#2d3748,stroke:#1a202c,color:#ffffff
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T8 · Proponente de mejoras

**Propósito:** convertir los hallazgos prioritarios en propuestas de cambio concretas y medidas. Nunca aplica cambios, y puede proponer quitar contenido además de añadirlo.

```mermaid
flowchart LR
    subgraph IN["Entradas"]
        direction TB
        e1["Hallazgos P1 y P2"]:::entrada
        e2["Contrato"]:::entrada
        e3["Componente actual"]:::entrada
    end

    T8["T8 · Proponente de mejoras<br/>LLM · técnicas autónomas solo como fuente"]:::herramienta

    s1["Propuesta<br/>diff acotado · hallazgo que ataca<br/>efecto esperado · cambio en tokens"]:::salida

    RE["Re-evaluación<br/>T3 → T5 → T6<br/>casos de desarrollo"]:::siguiente

    F{"Filtro de aceptación<br/>1 · el efecto no baja<br/>2 · sin regresiones nuevas<br/>3 · más tokens solo con mejora ≥ δ<br/>4 · la activación no empeora"}:::auto

    H4["H4 · Revisión humana"]:::siguiente
    X["Descartada<br/>queda registrada en T9"]:::salida

    e1 --> T8
    e2 --> T8
    e3 --> T8
    T8 --> s1
    s1 --> RE
    RE --> F
    F -->|"cumple"| H4
    F -->|"no cumple"| X
    X -.->|"otra propuesta"| T8

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```

---

## T9 · Compuerta de revisión y registro

**Propósito:** que la persona decida con toda la evidencia delante y que cada decisión quede trazada en git junto con lo que la justifica.

```mermaid
flowchart LR
    subgraph IN["Entrada · paquete de evidencia"]
        direction TB
        e1["Diff y hallazgo atacado"]:::entrada
        e2["Efecto pareado por configuración<br/>con intervalo"]:::entrada
        e3["Reparaciones y regresiones<br/>caso por caso"]:::entrada
        e4["Cambio en tokens y costo"]:::entrada
        e5["Hallazgos nuevos de T3 y T5"]:::entrada
        e6["Trazas representativas"]:::entrada
        e7["Resultado en reservados<br/>solo para H5"]:::entrada
    end

    H4{{"H4 · Propuesta<br/>aceptar · rechazar · devolver"}}:::humano
    H5{{"H5 · Versión<br/>publicar · retirar · seguir"}}:::humano
    H6{{"H6 · Ciclo<br/>parar · siguiente iteración"}}:::humano

    T9["T9 · Registro en git<br/>determinista"]:::herramienta

    s1["Commit con decisión, justificación,<br/>autor, fecha, contrato, versión,<br/>configuración y resultados"]:::salida

    TR{"¿Cambió el contenido,<br/>el modelo o el harness?"}:::auto
    N3["Reentrada<br/>T3 / T5 → T6"]:::siguiente

    e1 --> H4
    e2 --> H4
    e3 --> H4
    e4 --> H4
    e5 --> H4
    e6 --> H4
    e7 --> H5
    H4 --> T9
    H5 --> T9
    H6 --> T9
    T9 --> s1
    s1 --> TR
    TR -->|"sí"| N3

    classDef entrada fill:#e8f1fb,stroke:#3b73b9,color:#0b2545
    classDef herramienta fill:#fff4d6,stroke:#b7791f,color:#3d2c00
    classDef salida fill:#e9f7ef,stroke:#2f855a,color:#123d27
    classDef auto fill:#f3e8ff,stroke:#6b46c1,color:#2d1760
    classDef humano fill:#fde8e8,stroke:#c53030,color:#4a0d0d
    classDef siguiente fill:#f7fafc,stroke:#a0aec0,color:#2d3748,stroke-dasharray:4 3
```
