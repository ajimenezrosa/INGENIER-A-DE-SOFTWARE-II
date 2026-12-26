# Prácticas formativas · Ingeniería de Software II

[← Inicio](../README.md) · [Programa](Programa.md) · [Proyecto integrador](Proyecto-integrador.md)

Las prácticas complementan las lecturas, proporcionan retroalimentación y preparan los parciales. Se entregan evidencias propias, no respuestas copiadas. Su modalidad y fechas definitivas se indican en el aula.

| Práctica | Encuentro sugerido | Tema |
| --- | --- | --- |
| P01 | E04 | Fundamentos, requisitos y trazabilidad |
| P02 | E08 | Git, arquitectura y ADR |
| P03 | E14 | UML, patrones y SOLID |
| P04 | E18 | Agilidad y gestión de riesgos |
| P05 | E24 | Diseño de pruebas y automatización |
| P06 | E27 | CI/CD, seguridad y refactorización |

## P01 · Fundamentos, requisitos y trazabilidad

**Objetivo:** transformar una necesidad del gestor de tickets en especificaciones verificables.

1. Describe el problema, dos perfiles ficticios y el límite del producto.
2. Formula cuatro historias de usuario; agrega criterios de aceptación, al menos uno negativo por historia.
3. Define dos requisitos no funcionales medibles y registra el modo de validarlos.
4. Crea una tabla de trazabilidad con identificador de requisito, historia, criterio y prueba prevista.

**Evidencia:** documento y tabla coherentes; cada requisito puede comprobarse.

## P02 · Git, arquitectura y ADR

**Objetivo:** documentar una decisión arquitectónica y demostrar trabajo colaborativo.

1. Inicializa o clona el repositorio del proyecto, crea una rama de trabajo y prepara un cambio sencillo con commits descriptivos.
2. Dibuja los módulos y sus conexiones.
3. Compara dos alternativas de arquitectura respecto a necesidades reales del caso.
4. Redacta un ADR con contexto, opciones, decisión, consecuencias y condiciones de revisión.
5. Revisa y registra el resultado de un pull request o una revisión local equivalente.

**Evidencia:** diagrama, ADR e historial/revisión reproducibles.

## P03 · UML, patrones y SOLID

**Objetivo:** diseñar componentes para cambios futuros sin complicar innecesariamente la solución.

1. Identifica dos responsabilidades del gestor y sus relaciones; representa un diagrama de clases.
2. Dibuja la secuencia de creación o asignación de un ticket.
3. Selecciona un problema de diseño concreto y propone un patrón GoF adecuado, si aporta valor.
4. Aplica un principio SOLID o mejora de Clean Code y registra antes/después.
5. Explica al menos una alternativa descartada.

**Evidencia:** modelos alineados con el código o pseudocódigo, decisión justificada y mejora comprobable.

## P04 · Agilidad y gestión de riesgos

**Objetivo:** convertir requisitos en incrementos y adaptar el plan a nueva información.

1. Prioriza el backlog, con criterios explícitos y estimaciones orientativas.
2. Define objetivos e incrementos de dos sprints simulados.
3. Registra un riesgo, su impacto, mitigación y responsable.
4. Simula una revisión de resultado y una retrospectiva por iteración.
5. Ajusta la segunda iteración según una mejora surgida de la primera.

**Evidencia:** backlog, dos planificaciones, incrementos y registro de adaptación.

## P05 · Diseño de pruebas y automatización

**Objetivo:** detectar defectos mediante evidencias repetibles.

1. Escoge tres comportamientos críticos y diseña casos positivos, negativos y de límite.
2. Automatiza pruebas unitarias o de integración acordes al proyecto.
3. Ejecuta la suite y guarda un resumen de resultados.
4. Registra un defecto reproducible de laboratorio, corrígelo y añade una prueba de regresión.
5. Interpreta la cobertura sin equipararla a ausencia de fallos.

**Evidencia:** pruebas, resultados, defecto y corrección trazables.

## P06 · CI/CD, seguridad y refactorización

**Objetivo:** mantener una entrega verificable y mejorar el diseño sin alterar el comportamiento.

1. Configura un pipeline CI con construcción o verificación y ejecución de pruebas.
2. Verifica el comportamiento del pipeline ante un fallo intencional de laboratorio y su recuperación.
3. Identifica riesgos de dependencias, credenciales y permisos; documenta controles. No publiques secretos.
4. Refactoriza un fragmento de código sin variar sus resultados esperados; ejecuta las pruebas antes y después.
5. Registra cómo reproducir el proceso y las limitaciones.

**Evidencia:** configuración, resultados, controles y comparación de la refactorización.

---

### Lista de autoevaluación

- [ ] Entiendo el problema que resuelve cada práctica.
- [ ] Puedo explicar mis decisiones y las alternativas descartadas.
- [ ] Mis evidencias permiten reproducir el resultado.
- [ ] Mis diagramas, pruebas y código son consistentes.
- [ ] Los datos son ficticios y no hay secretos en la entrega.
