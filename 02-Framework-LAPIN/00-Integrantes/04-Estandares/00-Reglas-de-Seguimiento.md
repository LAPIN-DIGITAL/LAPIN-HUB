> **Tipo:** Estándar institucional  
> **Versión:** 2.0  
> **Fecha:** 30/11/2026  
> **Autor:** Jessica + LAPIN-DP

---

# Reglas de seguimiento de proyectos

## 1. Propósito

Establecer un mecanismo de seguimiento común para los proyectos de LAPIN DIGITAL que permita identificar qué falta para alcanzar sus objetivos.

El seguimiento no constituye un inventario de lo existente, sino un registro centralizado de las necesidades pendientes.

Debe facilitar la continuidad del trabajo, la toma de decisiones y la coordinación entre integrantes, sin depender de la memoria humana ni del contexto de una conversación particular.

## 2. Aplicación institucional

Las presentes reglas constituyen un estándar transversal de LAPIN DIGITAL.

Su fuente de referencia se mantiene en el Framework LAPIN.

Cada proyecto deberá adoptar las reglas institucionales vigentes desde su incorporación, referenciando este documento sin generar copias independientes.

Las adaptaciones que resulten necesarias por las características particulares de un proyecto deberán justificarse y contar con la autorización de Dirección.

## 3. Estructura documental

Cada proyecto deberá disponer de un espacio de seguimiento dentro de su repositorio:

```text
00-Seguimiento-del-Proyecto/
└── 01-Listado-de-Pendientes.md
```

El listado deberá incluir una referencia al estándar institucional vigente.

Cuando sea necesario, podrán incorporarse documentos complementarios, checklists específicos, planes de investigación u otros instrumentos de seguimiento.

Estos documentos no deberán generar registros duplicados ni fuentes de información contradictorias.

La implementación técnica podrá evolucionar conforme se validen mecanismos alternativos de seguimiento.

## 4. Criterios de seguimiento

El listado se construye a partir de la diferencia entre la situación actual del proyecto y el resultado que se desea alcanzar.

Se deberán registrar las necesidades identificadas independientemente de:

- Su prioridad.
- Su complejidad.
- Su fecha estimada de ejecución.
- La existencia de una tarea asociada.
- La disponibilidad de recursos.
- El conocimiento de su posible solución.

Los documentos conceptuales mantienen sus propias definiciones y versionado, sin necesidad de duplicar información de seguimiento.

La ausencia de pendientes registrados no implica que un documento o funcionalidad haya sido validado.

### 4.1 Registro inmediato de nuevas necesidades

Cuando durante el trabajo surja una idea, necesidad, investigación, actividad o mejora relacionada con los objetivos del proyecto, deberá registrarse en el listado de pendientes o en el checklist correspondiente.

No es necesario resolver previamente su viabilidad, pertinencia, esfuerzo o dependencias.

Su registro no implica iniciar su ejecución.

Los nuevos pendientes no deberán ampliar automáticamente el alcance de la tarea en curso ni interrumpir innecesariamente el trabajo que se está realizando.

Dirección determinará cuándo abordarlos.

**Registrar primero. Priorizar después. Ejecutar cuando corresponda.**

## 5. Organización temática

Cada proyecto organizará sus pendientes mediante temas y subtemas que permitan comprender y localizar las necesidades registradas.

La clasificación deberá responder a las características del proyecto y utilizar denominaciones reconocibles para sus integrantes.

Se distinguen tres conceptos:

- **Agrupación temática:** permite organizar y recuperar las necesidades.
- **Referencia documental:** permite localizar los documentos o recursos relacionados.
- **Prioridad:** permite evaluar la importancia de resolver una necesidad.

La estructura temática no tiene que reproducir necesariamente la estructura de carpetas del repositorio.

Una necesidad que afecte diferentes áreas deberá registrarse una sola vez, incorporando las referencias adicionales que correspondan.

**La agrupación temática organiza el conocimiento y facilita la toma de decisiones, pero no determina el orden de ejecución del trabajo.**

## 6. Identificación de pendientes

Cada pendiente deberá poder reconocerse mediante su descripción, ubicación temática y referencias relacionadas.

No se exigirá la creación ni el mantenimiento manual de identificadores individuales adicionales.

Cuando una herramienta proporcione identificadores propios, podrán utilizarse para facilitar la vinculación y trazabilidad.

Si la automatización requiere identificadores técnicos adicionales, su generación y mantenimiento deberán resolverse mediante mecanismos validados técnicamente, evitando trasladar esa responsabilidad a los integrantes.

La numeración documental podrá utilizarse como referencia de ubicación, pero no constituye necesariamente un identificador único de una necesidad.

## 7. Tipos de pendientes

| Tipo | Descripción |
|---|---|
| DEFINICION | Conceptos, criterios o modelos pendientes de definir. |
| INVESTIGACION | Necesidades de investigación, experimentación o comparación. |
| IMPLEMENTACION | Definiciones pendientes de llevar a la práctica. |
| REVISION | Elementos existentes que requieren revisión, actualización o corrección. |
| VALIDACION | Elementos que requieren comprobar su funcionamiento, adecuación o cumplimiento. |

Los tipos permiten identificar la naturaleza del trabajo necesario, independientemente de su prioridad o estado.

## 8. Estados

| Estado | Descripción |
|---|---|
| PENDIENTE | Necesidad cuya resolución todavía no se ha iniciado. |
| EN_CURSO | Necesidad sobre la cual se está trabajando. |
| BLOQUEADO | Necesidad cuya resolución no puede continuar debido a un impedimento o dependencia. |

Los bloqueos deberán contar con información suficiente para comprender qué impide continuar.

Cuando una necesidad haya sido efectivamente resuelta, deberá retirarse del listado activo.

Si la resolución es parcial, deberá actualizarse la descripción para representar aquello que todavía permanece pendiente.

No se mantendrán registros de elementos completados dentro del listado activo ni se generará un listado histórico paralelo.

Las necesidades duplicadas deberán consolidarse.

Las necesidades descartadas o que hayan dejado de resultar aplicables deberán retirarse, conservando sus motivos mediante los mecanismos de trazabilidad existentes.

La trazabilidad se conservará mediante el historial del repositorio, las tareas relacionadas y la documentación de resultados y decisiones, según corresponda.

## 9. Prioridades

| Prioridad | Descripción |
|---|---|
| ALTA | Necesidad cuya resolución tiene especial importancia para el proyecto. |
| MEDIA | Necesidad relevante que puede abordarse posteriormente. |
| BAJA | Necesidad cuya resolución puede postergarse sin afectar significativamente los objetivos actuales. |
| SIN_DEFINIR | Necesidad cuya prioridad todavía no ha sido establecida. |

Toda nueva necesidad podrá registrarse inicialmente con prioridad SIN_DEFINIR, salvo que Dirección haya establecido otra prioridad.

La asignación y modificación de prioridades corresponde a Dirección.

La prioridad no determina automáticamente el orden de ejecución.

La selección del próximo trabajo podrá considerar:

- Prioridades.
- Dependencias.
- Disponibilidad de recursos.
- Necesidades actuales.
- Oportunidades de trabajo.
- Decisiones de Dirección.

Una necesidad de prioridad alta puede permanecer pendiente hasta que existan las condiciones necesarias para abordarla.

## 10. Estructura del listado de pendientes

Cada proyecto mantendrá un único listado centralizado de pendientes, organizado por temas y subtemas.

Mientras se utilice Markdown como mecanismo de seguimiento, cada agrupación utilizará la siguiente estructura:

| Pendiente | Tipo | Estado | Prioridad | Referencias | Tareas vinculadas |
|---|---|---|---|---|---|

### Descripción de los campos

| Campo | Descripción |
|---|---|
| Pendiente | Descripción concreta y contextualizada de la necesidad. |
| Tipo | Naturaleza del trabajo necesario. |
| Estado | Situación actual del pendiente. |
| Prioridad | Importancia asignada por Dirección. |
| Referencias | Documentos, carpetas, recursos o checklists relacionados. |
| Tareas vinculadas | Referencias a las tareas relacionadas, cuando existan. |

Cada fila deberá representar una necesidad concreta.

La descripción deberá permitir comprender qué falta resolver sin recuperar la conversación en la que se identificó.

Las dependencias, restricciones y motivos de bloqueo deberán incorporarse cuando resulten relevantes, mediante la descripción o las referencias correspondientes.

El nivel de detalle deberá ser proporcional a la complejidad, criticidad e impacto de la necesidad.

La existencia de una tarea vinculada no será obligatoria.

Cuando se utilicen tablas Markdown, deberán mantenerse encabezados, columnas y valores consistentes.

La estructura técnica definitiva deberá validarse antes de implementar mecanismos automatizados.

## 11. Relación entre pendientes, tareas y checklists

### 11.1 Pendientes

Representan necesidades identificadas para alcanzar los objetivos del proyecto.

Pueden existir sin una planificación inmediata, fecha de ejecución o integrante asignado.

### 11.2 Tareas

Representan unidades de trabajo cuya ejecución se ha decidido gestionar.

Una tarea puede resolver uno o varios pendientes.

Un pendiente puede requerir múltiples tareas para su resolución.

No será necesario crear una tarea por cada necesidad registrada.

Los estados y prioridades de las tareas representan su gestión operativa y no sustituyen los estados y prioridades de las necesidades pendientes.

El cierre de una tarea no implica automáticamente que los pendientes relacionados hayan sido resueltos.

### 11.3 Checklists

Permiten descomponer, organizar y verificar actividades relacionadas con una tarea, investigación o necesidad específica.

Deberán contener el contexto necesario para comprender:

- Por qué se realiza el trabajo.
- Qué resultado se espera obtener.
- Qué actividades deben realizarse.
- Qué decisiones deben tomarse.
- Qué condiciones permiten considerar finalizado el trabajo.

Cuando un checklist complemente un pendiente, deberá mantenerse la referencia correspondiente en el listado centralizado.

No será necesario duplicar cada actividad interna del checklist en el listado general.

### 11.4 Control del alcance

Cuando durante una tarea se identifiquen nuevas necesidades, estas deberán registrarse.

Si no forman parte del objetivo actual, podrán abordarse posteriormente.

Una tarea podrá cerrarse cuando haya cumplido su objetivo, aunque existan otros pendientes relacionados con el proyecto.

No deberá cerrarse como cumplida una tarea cuyo objetivo permanezca incumplido.

Dirección podrá modificar formalmente su alcance o cancelar su ejecución, dejando constancia de la decisión.

## 12. Flujo operativo

El seguimiento deberá permitir trabajar mediante el siguiente circuito:

1. Consultar las necesidades pendientes por tema.
2. Seleccionar el próximo trabajo considerando prioridades, dependencias y disponibilidad.
3. Definir y registrar la tarea correspondiente.
4. Ejecutar el trabajo.
5. Verificar los resultados obtenidos.
6. Cerrar la tarea conforme a su objetivo.
7. Retirar los pendientes resueltos o actualizar aquellos cuya resolución sea parcial.

No será necesario planificar anticipadamente la totalidad de los pendientes del proyecto.

## 13. Investigaciones y experimentaciones

Toda investigación deberá partir de una necesidad concreta.

### 13.1 Contexto inicial

Antes de comenzar, deberá registrarse:

- Problema o necesidad que origina la investigación.
- Tesis o hipótesis inicial, cuando corresponda.
- Objetivo.
- Preguntas que se busca responder.
- Alternativas que deberán evaluarse.
- Decisiones que se espera tomar.
- Criterios de finalización.

El contexto deberá permitir que otro integrante pueda continuar la investigación sin depender de la conversación que le dio origen.

### 13.2 Ejecución

Durante la investigación se deberán registrar, según corresponda:

- Alternativas evaluadas.
- Pruebas realizadas.
- Resultados obtenidos.
- Capacidades comprobadas.
- Limitaciones y bloqueos encontrados.
- Costos y dependencias identificados.
- Diferencias entre resultados esperados y obtenidos.

Se deberá diferenciar entre información teórica, hipótesis, resultados comprobados y aspectos pendientes de verificar.

### 13.3 Resultados y decisiones

La investigación deberá generar información suficiente para responder las preguntas que la originaron y fundamentar las decisiones correspondientes.

Cuando los resultados no permitan alcanzar una conclusión definitiva, deberán documentarse las limitaciones y necesidades de investigación adicionales.

### 13.4 Documentación de la experiencia

Una vez finalizada la investigación, deberá documentarse la experiencia en el espacio correspondiente del proyecto.

El documento deberá conservar:

- Contexto y origen.
- Tesis o hipótesis inicial.
- Experimentación realizada.
- Resultados obtenidos.
- Conclusiones.
- Decisiones adoptadas y su justificación.
- Alternativas descartadas y sus motivos.
- Impacto sobre el modelo de trabajo o proyecto.

Cuando una experiencia genere conocimiento institucional reutilizable, deberá incorporarse al espacio de Historia y Evolución de LAPIN HUB, mediante documentación o referencia, evitando duplicaciones innecesarias.

La documentación de la experiencia forma parte del criterio de cierre de la investigación.

**Necesidad → investigación → experimentación → resultados → decisión → conocimiento documentado.**

## 14. Responsabilidades de los integrantes

Todos los integrantes deberán contribuir al mantenimiento del seguimiento del proyecto correspondiente.

Durante sus actividades deberán:

- Consultar los pendientes relacionados con su trabajo.
- Identificar y comunicar nuevas necesidades.
- Proporcionar las actualizaciones derivadas de sus actividades.
- Evitar registros duplicados.
- Informar bloqueos y dependencias.
- Conservar el contexto necesario para garantizar la continuidad.
- Comunicar las necesidades cuya resolución haya sido comprobada.
- Respetar las reglas y prioridades vigentes.

Los integrantes podrán recomendar prioridades, investigaciones, actividades y mejoras, pero no deberán modificar unilateralmente las decisiones de Dirección.

Las modificaciones del listado deberán realizarse mediante el responsable autorizado del repositorio.

La falta de acceso o permisos no deberá provocar la pérdida del conocimiento generado.

## 15. Integración y automatización

El seguimiento deberá permitir que la información pueda ser consultada y utilizada por herramientas de gestión, sistemas de visualización, automatizaciones y agentes.

El listado de pendientes y el sistema de gestión de tareas constituyen fuentes complementarias de información.

Las integraciones deberán preservar una fuente de referencia para cada dato, evitando generar registros paralelos que requieran mantenimiento manual.

Deberán facilitar, según corresponda:

- Consulta de necesidades pendientes.
- Identificación de prioridades.
- Visualización del trabajo en curso.
- Identificación de bloqueos y dependencias.
- Consulta de tareas vinculadas.
- Selección del próximo trabajo.
- Consulta de información de múltiples proyectos autorizados.

Los mecanismos técnicos de integración, identificación, acceso, permisos y actualización deberán evaluarse y validarse antes de su implementación.

La automatización deberá reducir el esfuerzo operativo, no trasladar nuevas responsabilidades administrativas a los integrantes.

## 16. Validación del estándar

Las presentes reglas incorporan los criterios obtenidos durante la revisión funcional y técnica del modelo de seguimiento.

La implementación deberá validarse mediante experiencias reales, considerando:

- Claridad y suficiencia de la información.
- Aplicabilidad a distintos tipos de proyectos.
- Consistencia de los datos.
- Identificación individual de pendientes.
- Facilidad de lectura y actualización automatizada.
- Integridad y trazabilidad.
- Compatibilidad con herramientas de gestión.
- Integración con sistemas de visualización.
- Seguridad y permisos.
- Control de versiones y modificaciones.
- Simplicidad operativa.
- Esfuerzo humano y costos de mantenimiento.

La revisión conceptual no constituye una validación de los mecanismos técnicos.

Los resultados de las pruebas deberán incorporarse al estándar cuando corresponda.

## 17. Evolución del sistema de seguimiento

El sistema de seguimiento deberá evolucionar junto con las necesidades de LAPIN DIGITAL.

Las necesidades podrán aparecer durante la investigación, definición, implementación, validación o utilización de los resultados.

El listado deberá mantenerse actualizado a medida que el proyecto evolucione.

Las herramientas podrán cambiar sin que ello implique modificar necesariamente el modelo de seguimiento.

Se priorizarán mecanismos simples, sostenibles, reutilizables y susceptibles de automatización.

**El seguimiento debe estar diseñado para las personas y ser procesable por las IA, no al revés.**

**Los procesos permanecen; las herramientas evolucionan.**

**La gestión debe facilitar el trabajo, no convertirse en trabajo adicional.**