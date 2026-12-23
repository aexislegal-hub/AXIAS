# NOM-035 – Ficha de la Guía V y reglas de calificación

Nov 27, 2026 · @Aexis

Qué datos generales se piden a cada persona, cómo se califica cada cuestionario y cómo se arma el resultado del centro. Los ítems, puntajes y cortes están en el [catálogo](https://claude.ai/artifact/3qhbH3FL3hXYhLgN1Guhmy).

## 1. Ficha de la Guía V

La Guía V no es obligatoria, pero las Guías II y III la usan para los datos generales y mandan llenarla después del cuestionario (II.2 a) 6) y III.2 a) 7)). El sistema la presenta al final, precargada; la persona solo confirma o corrige lo que le toca. Las opciones son las de la NOM, sin cambios.

| Campo | Opciones (Guía V) | Modalidad 1 (Axia RH) | Modalidad 2 (carga del cliente) |
| --- | --- | --- | --- |
| Número de cuestionario y fecha | — | Sistema | Sistema |
| Sexo | Masculino / Femenino | CURP | CURP o carga; si no, la persona |
| Edad en años | 15-19, 20-24 … 65-69, 70 o más | CURP, por rango | CURP; si no, la persona |
| Estado civil | Casado, Soltero, Unión libre, Divorciado, Viudo | La persona (expediente) | La persona |
| Nivel de estudios | Sin formación; Primaria, Secundaria, Preparatoria o Bachillerato, Técnico Superior, Licenciatura, Maestría, Doctorado, cada uno Terminada / Incompleta | La persona (expediente) | La persona |
| Ocupación, profesión o puesto | Texto | Organigrama | Carga; si no, la persona |
| Departamento, sección o área | Texto | Organigrama | Carga; si no, la persona |
| Tipo de puesto | Operativo, Profesional o técnico, Supervisor, Gerente | Organigrama (PUESTO\_TIPO\_NOM035) | La persona |
| Tipo de contratación | Por obra o proyecto, Por tiempo determinado (temporal), Tiempo indeterminado, Honorarios | Contrato (A indeterminado, B obra, C determinado; D temporada se registra como tiempo indeterminado) | Carga; si no, la persona |
| Tipo de personal | Sindicalizado, Confianza, Ninguno | Confianza, si así lo indica la clasificación del puesto; en los demás casos, la persona | La persona |
| Tipo de jornada | Fijo nocturno (entre las 20:00 y 6:00 hrs), Fijo mixto, Fijo diurno (entre las 6:00 y 20:00 hrs) | Catálogo de turnos | La persona |
| Realiza rotación de turnos | Sí / No | Precargado si el puesto tiene más de un turno; la persona confirma | La persona |
| Tiempo en el puesto actual | Menos de 6 meses, Entre 6 meses y 1 año, Entre 1 a 4, 5 a 9, 10 a 14, 15 a 19, 20 a 24 años, 25 años o más | Alta y modificaciones | Fecha de ingreso, si se cargó; la persona confirma |
| Tiempo de experiencia laboral | Los mismos rangos | La persona (expediente) | La persona |

- Lo que viene del sistema o de la carga aparece en solo lectura, con la opción «no es correcto», igual que en el formulario de actualización.
- «Tipo de personal» muestra siempre las tres opciones de la NOM, también si la Empresa no tiene sindicato (23/12/2026). La respuesta se usa solo en la evaluación y no pasa al expediente de la persona.
- «Honorarios» se conserva porque es opción de la NOM, pero quien presta servicios por honorarios no es persona trabajadora: si aparece en la plantilla, el sistema avisa a AEXIS antes de abrir los accesos.
- Los rangos de edad y de tiempo se calculan a la fecha de aplicación.

## 2. Calificación individual

**Guía I (regla GR.I).** No da puntaje: da un resultado de Sí o No.

1. Si las 6 preguntas de la sección I son «No», el cuestionario termina y la persona no requiere valoración clínica.
2. Si alguna es «Sí», contesta las secciones II, III y IV, y **requiere valoración clínica** si se cumple cualquiera de estas:
   - «Sí» en al menos una pregunta de la sección II (recuerdos persistentes);
   - «Sí» en tres o más preguntas de la sección III (esfuerzo por evitar);
   - «Sí» en dos o más preguntas de la sección IV (afectación).
3. Resultado positivo: dispara el aviso de canalización ya aprobado.

**Guías II y III.**

1. Cada respuesta vale de 0 a 4 según su ítem (columna «Puntaje» del catálogo; Tablas 2 y 5).
2. Las preguntas que se saltan por el filtro (atención a clientes; personal a cargo) valen 0.
3. Se suman por **dominio** (Cdom), por **categoría** (Ccat) y en total (**Cfinal**), según las agrupaciones del catálogo (Tablas 3 y 6).
4. Cada suma se clasifica con la pestaña «Cortes»: nulo o despreciable, bajo, medio, alto o muy alto. Cada nivel incluye su límite inferior.
5. La NOM no fija cortes por **dimensión**: la ficha individual muestra los puntos de cada dimensión para ubicar el problema, sin nivel de riesgo.

**Qué muestra la ficha individual** (solo para el responsable de la evaluación): resultado de la Guía I; Cfinal y su nivel; cada categoría y dominio con su puntaje y nivel; puntos por dimensión; respuestas; ficha de la Guía V.

## 3. Acciones por nivel y programa de intervención

Las Tablas 4 y 7 fijan qué se hace según el nivel. El sistema lo convierte en reglas del borrador del programa:

| Nivel | Lo que exige la NOM (Tablas 4 y 7) | Qué hace el sistema |
| --- | --- | --- |
| Nulo o despreciable | No requiere medidas adicionales | Nada |
| Bajo | Mayor difusión de la política y de los programas de prevención | Acción de difusión en el programa general |
| Medio | Revisar la política y los programas, y reforzar su aplicación y difusión, mediante un programa de intervención | Programa obligatorio |
| Alto | Análisis de cada categoría y dominio; programa que **puede** incluir una evaluación específica y **debe** incluir campaña de sensibilización y revisión de la política | Programa obligatorio con campaña; la evaluación específica se sugiere |
| Muy alto | Lo anterior, y el programa **debe** incluir evaluaciones específicas | Programa obligatorio; la evaluación específica es obligatoria |

**Cuándo se exige el programa (aprobado):** basta con que un cuestionario del centro tenga Cfinal medio o superior. Su alcance puede limitarse a las áreas o personas afectadas (8.4 a). Rige el nivel más alto encontrado.

**Aprobado el 27/11/2026:** si ningún Cfinal llega a medio, pero alguna categoría o dominio sí (de una persona o de un grupo), el sistema propone acciones para ese dominio. No lo exige como programa, pero lo deja registrado como recomendación. La razón: la NOM liga el programa al resultado de cada cuestionario, pero un dominio alto (por ejemplo, violencia) que no se atiende es difícil de justificar ante una inspección.

Evaluación específica: estudio a profundidad con cuestionarios, entrevistas o, en su caso, instrumentos clínicos (por ejemplo, desgaste o acoso psicológico). Su parte clínica requiere médico, psicólogo o psiquiatra; si el cliente no lo tiene, se canaliza.

## 4. Resultado del centro y cortes por grupo

**Dos indicadores (aprobados)**, para el total y para cada categoría y dominio:

1. **Distribución (principal):** cuántas personas y qué porcentaje hay en cada nivel. Ejemplo: 30 personas, 10 nulo, 12 bajo, 5 medio, 3 alto, 0 muy alto.
2. **Promedio (complementario):** promedio de los puntajes, calificado con los mismos cortes. Se muestra con un decimal.

- Con muestra, el resultado se presenta como representativo del centro; solo hay fichas individuales de quienes contestaron.
- Los dominios con preguntas condicionadas (carga de trabajo; relaciones en el trabajo) mezclan a quien atiende clientes o supervisa con quien no. El informe lo explica en el método.
- La Guía I no entra al reporte del centro: sus resultados son individuales y solo los ve el responsable de la evaluación.

**Cortes por grupo**: área, puesto, tipo de puesto, turno, tipo de jornada, antigüedad, sexo y rango de edad. Se mide igual que el centro, con estas protecciones:

- Un grupo con menos de {{NOM035\_GRUPO\_MIN}} respuestas no se muestra.
- Si solo un grupo queda oculto, su resultado se puede deducir restando los demás del total. En ese caso también se oculta el siguiente grupo más chico, o ambos se juntan en «Otros» si así suman el mínimo.
- No se cruzan dos cortes (por ejemplo, área y sexo) si el cruce deja grupos menores al mínimo.
- El responsable de la evaluación ve todos los grupos; jefaturas y dirección solo los que cumplen el mínimo.

Este resultado alimenta el informe (7.7 e), la versión para el personal (5.7 e y 7.8) y el borrador del programa.

## 5. Impacto en el sistema y pendientes

| Variable | Nivel | Tipo y validación | Qué activa |
| --- | --- | --- | --- |
| NOM035\_GUIA1\_RESULTADO (nueva) | Sistema, por persona | Requiere valoración / No requiere / No aplica | Aviso de canalización; registro 5.8 c) |
| NOM035\_CDOM, NOM035\_CCAT, NOM035\_CFINAL (nuevas) | Sistema, por persona | Entero y nivel | Ficha individual, resultado del centro, programa |
| NOM035\_NIVEL\_MAX\_CENTRO (nueva) | Sistema, por centro | Nivel más alto de Cfinal | Programa obligatorio, campaña y evaluación específica |
| NOM035\_DOMINIOS\_ALERTA (nueva) | Sistema, por centro | Dominios y categorías en medio o más | Acciones recomendadas en el borrador del programa |
| NOM035\_HONORARIOS\_ALERTA (nueva) | Sistema, por persona | Sí/No | Aviso a AEXIS antes de abrir los accesos |
| PUESTO\_TIPO\_NOM035, TRAB\_ESTADO\_CIVIL, TRAB\_ESCOLARIDAD, TRAB\_EXPERIENCIA\_LABORAL | Alta y organigrama (atendidos por Axia RH el 17/11/2026) | Opciones de la Guía V | Ficha de la Guía V |
| TRAB\_SEXO, TRAB\_EDAD, CLASIFICACION, JORNADA\_TIPO, TIPO\_RELACION, PUESTO, AREA, FECHA\_INICIO y PERSONA\_CENTRO\_HISTORIAL (Axia RH) | Existentes | — | Tipo de personal, tipo de jornada y rotación |

**Pendiente de tu decisión**

- [x] Resuelto 27/11/2026: sí se recomiendan acciones para un dominio en medio o superior aunque ningún Cfinal llegue a medio (apartado 3).
