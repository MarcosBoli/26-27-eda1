# Diagrama de asignaturas

Grado en Ingeniería Informática · 2.º curso, 1.er semestre · Curso 2026-2027

```mermaid
flowchart LR
    C(["Curso 2026-2027"])

    C --> EST["Estadística"]
    EST --> E1["T1 - Estadística descriptiva"]
    EST --> E2["T2 - Probabilidad"]
    EST --> E3["T3 - Inferencia e intervalos de confianza"]
    EST --> E4["T4 - Contraste de hipótesis"]

    C --> MN["Matemática Numérica"]
    MN --> M1["T1 - Preliminares y análisis de error"]
    MN --> M2["T2 - Sistemas de ecuaciones lineales"]
    MN --> M3["T3 - Ecuaciones no lineales en una variable"]
    MN --> M4["T4 - Sistemas de ecuaciones no lineales"]
    MN --> M5["T5 - Interpolación"]
    MN --> M6["T6 - Aproximación"]
    MN --> M7["T7 - Diferenciación e integración numérica"]
    MN --> M8["T8 - Problemas de valor inicial (EDO)"]

    C --> RED["Redes"]
    RED --> R1["T1 - Redes de ordenadores y arquitectura de protocolos"]
    RED --> R2["T2 - Medios de transmisión"]
    RED --> R3["T3 - Comunicación de datos"]
    RED --> R4["T4 - Redes de área local"]
    RED --> R5["T5 - Interconexión de redes"]
    RED --> R6["T6 - Protocolos de transporte"]
    RED --> R7["T7 - Fundamentos de seguridad en redes"]
    RED --> RP["Prácticas"]

    C --> BD["Bases de Datos I"]
    BD --> B1["T1 - Introducción"]
    BD --> B2["T2 - Modelo relacional, ER y normalización"]
    BD --> B3["T3 - Álgebra relacional"]
    BD --> B4["T4 - SQL"]

    C --> EDA["EDA1"]
    EDA --> D1["T1 - Introducción y complejidad"]
    EDA --> D2["T2 - Listas, pilas y colas"]
    EDA --> D3["T3 - Árboles"]
    EDA --> D4["T4 - Grafos"]
    EDA --> D5["T5 - Ficheros"]
    EDA --> D6["T6 - Temas transversales"]
    EDA --> DR["Retos"]
```
# Diagrama del estudiante

Qué información tiene cada estudiante del grado.

```mermaid
flowchart LR
    ES(["Estudiante"])

    ES --> DP["Datos personales"]
    DP --> DP1["Nombre y apellidos"]
    DP --> DP2["DNI / NIE"]
    DP --> DP3["Fecha de nacimiento"]
    DP --> DP4["Dirección"]
    DP --> DP5["Teléfono y correo personal"]
    DP --> DP6["Foto"]

    ES --> DA["Datos académicos"]
    DA --> DA1["N.º de expediente"]
    DA --> DA2["Correo institucional"]
    DA --> DA3["Titulación / grado"]
    DA --> DA4["Plan de estudios"]
    DA --> DA5["Fecha de ingreso"]
    DA --> DA6["Vía de acceso y nota de acceso"]

    ES --> MA["Matrícula"]
    MA --> MA1["Curso académico (2026-2027)"]
    MA --> MA2["Curso (1.º, 2.º...)"]
    MA --> MA3["Semestre"]
    MA --> MA4["Grupo"]
    MA --> MA5["Asignaturas matriculadas"]
    MA --> MA6["Créditos matriculados"]
    MA --> MA7["N.º de convocatoria"]

    ES --> HO["Horario"]
    HO --> HO1["Día y hora de cada clase"]
    HO --> HO2["Aula"]
    HO --> HO3["Tipo: teoría / prácticas / laboratorio"]
    HO --> HO4["Profesor de cada asignatura"]
    HO --> HO5["Tutorías"]

    ES --> CA["Calificaciones"]
    CA --> CA1["Notas de evaluación continua"]
    CA --> CA2["Notas de parciales"]
    CA --> CA3["Nota de prácticas"]
    CA --> CA4["Nota final por asignatura"]
    CA --> CA5["Convocatoria ordinaria / extraordinaria"]

    ES --> EX["Expediente académico"]
    EX --> EX1["Asignaturas aprobadas"]
    EX --> EX2["Asignaturas suspensas / pendientes"]
    EX --> EX3["Créditos superados"]
    EX --> EX4["Nota media"]
    EX --> EX5["Matrículas de honor"]
    EX --> EX6["Convalidaciones y reconocimientos"]

    ES --> CAL["Calendario"]
    CAL --> CAL1["Fechas de exámenes"]
    CAL --> CAL2["Entregas de trabajos"]
    CAL --> CAL3["Periodos lectivos y festivos"]

    ES --> EC["Datos económicos"]
    EC --> EC1["Precio de la matrícula"]
    EC --> EC2["Pagos y recibos"]
    EC --> EC3["Becas y ayudas"]
    EC --> EC4["Descuentos"]

    ES --> OT["Otros"]
    OT --> OT1["Prácticas en empresa"]
    OT --> OT2["Movilidad (Erasmus)"]
    OT --> OT3["Trabajo de Fin de Grado"]
    OT --> OT4["Certificados emitidos"]
```