# Proyecto integrador · Gestor de solicitudes y tickets

[← Inicio](../README.md) · [Programa](Programa.md) · [Prácticas](Practicas.md)

**Entrega sugerida:** E28. **Demostración y repaso:** E29.  
El proyecto se realiza de manera incremental utilizando datos ficticios. La referencia didáctica del libro utiliza Python 3 local sin dependencias externas. Se puede elegir otra tecnología, siempre que el equipo pueda demostrar funcionamiento y justificar sus decisiones.

## Caso

Una organización ficticia necesita registrar solicitudes, asignarlas a responsables, actualizar su estado y consultar el seguimiento. Diseñar y construir una versión mínima del sistema y evolucionarla mediante dos sprints simulados.

### Alcance inicial

- Crear solicitudes con título, descripción y prioridad.
- Consultar y filtrar solicitudes por estado o prioridad.
- Asignar solicitudes a responsables ficticios y controlar cambios de estado.
- Registrar evidencia del ciclo de atención y aplicar validaciones.
- Incorporar controles acordes al alcance: permisos, manejo de errores, protección de datos y trazabilidad.

## Hitos

1. **Descubrimiento:** definir usuarios, alcance, requisitos funcionales/no funcionales, al menos seis historias con criterios de aceptación; registrar riesgos y relaciones de trazabilidad.
2. **Arquitectura y diseño:** representar módulos e interacciones; documentar al menos dos decisiones arquitectónicas con alternativas y consecuencias (ADR); utilizar diagramas UML de casos de uso, clases y secuencia acordes a la aplicación.
3. **Colaboración:** establecer ramas, commits claros, revisiones de cambios y un método de trabajo. Mantener evidencias de aportes individuales.
4. **Dos sprints simulados:** priorizar el backlog, plantear un objetivo por sprint, entregar incrementos, revisar resultados y aplicar una mejora surgida de la retrospectiva. La simulación debe declararse como tal; no inventar clientes, reuniones ni despliegues reales.
5. **Calidad y entrega:** diseñar al menos ocho casos positivos, negativos y de límite; automatizar al menos tres pruebas; generar un pipeline de integración continua; registrar errores encontrados y correcciones. No es necesario desplegar a servicios pagos ni ambientes reales.
6. **Evolución:** realizar una refactorización verificable mediante pruebas, describir observabilidad mínima y preparar instrucciones de ejecución, mantenimiento y solución de errores.

## Evidencias de entrega

- Repositorio o archivo ZIP del código sin secretos, con README que especifique requisitos e instrucciones reproducibles.
- Historias, criterios de aceptación y trazabilidad hacia casos de prueba.
- ADR, diagramas UML y modelo de arquitectura.
- Backlog inicial, tablero, objetivos e incrementos de los dos sprints, registro de riesgos y retrospectiva.
- Historial Git y evidencia de revisión.
- Casos de prueba, resultados automatizados, defectos y evidencia del pipeline.
- Capturas o demostración reproducible del sistema **realmente ejecutado**, usando información ficticia.
- Breve documentación de refactorización, seguridad aplicada, limitaciones y próximos pasos.
- Defensa del proyecto de 5–8 minutos, con demostración y explicación de decisiones.
- Descripción de contribuciones individuales.

## Rúbrica propuesta · 100 puntos

| Dimensión | Puntos | Evidencia que debe comprobarse |
| --- | ---: | --- |
| Requisitos y trazabilidad | 15 | Historias específicas, comprobables y vinculadas a pruebas |
| Arquitectura y UML | 20 | Diagramas consistentes con el código; ADR justificadas |
| Git y dos sprints | 15 | Backlog priorizado, tablero, revisiones, retrospectivas y colaboración |
| Diseño y código | 15 | Funcionalidades operativas, modularidad, validaciones y manejo de errores |
| Pruebas | 15 | Casos reproducibles, automatización, resultados y defectos documentados |
| CI/CD y seguridad | 10 | Pipeline ejecutable, controles y ausencia de secretos |
| Documentación y defensa | 10 | README reproducible, mejora verificable y explicación propia |
| **Total** | **100** | |

El tamaño del equipo y la forma de entrega se confirmarán en el aula. El objetivo es demostrar comprensión y aplicación, no multiplicar herramientas. El estudiante debe poder explicar y reproducir lo entregado.
