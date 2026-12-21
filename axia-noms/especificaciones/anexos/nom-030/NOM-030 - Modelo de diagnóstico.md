# NOM-030 — Modelo de diagnóstico de seguridad y salud en el trabajo

Conversación NOM-030 · 27/11/2026 · Estado: aprobado por el usuario el 02/12/2026; **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas).

---

## 1. Depuración de los documentos anteriores del usuario

Revisé los cuatro documentos que ya tenías. Esto es lo que cambia; no cambia nada que no aparezca aquí.

### 1.1 Diagnóstico

| # | Qué tiene el documento | Problema | Cambio |
|---|---|---|---|
| 1 | Lo emite la comisión de seguridad e higiene como acta («se constata que se llevó a cabo la elaboración»). | El diagnóstico lo elabora el responsable (NOM-030, 5.1) y es obligación del patrón (4.3; RFSST 7, fr. I y 48, fr. I). A la comisión se le **entrega** (RFSST 45, fr. IV) y se le **comunica** (4.5). El acta que tienes es en realidad una constancia de comunicación metida dentro del diagnóstico. | Se separan en dos documentos: el diagnóstico (lo firma el responsable y lo recibe la Empresa) y el acta de recepción por la comisión, que es la evidencia de 4.5 (decisión P5; modelo aparte). |
| 2 | Fundamento: LFT 512-D; RFSST 7, fr. VII, XV y XIX; 17, fr. I y 18, fr. VI y XIV. | Ninguno de esos artículos regula el diagnóstico: el 512-D trata las modificaciones que ordena la autoridad, y el 17 y el 18 son de edificios y locales. | NOM-030, 4.3 y capítulo 6; RFSST 7, fr. I y 48, fr. I y último párrafo. Se conserva LFT 132, fr. XVII. |
| 3 | Inciso b): se usan sustancias químicas, pero «no dañan» y el apartado «no aplica». | Es una conclusión sin estudio. Además contradice al inciso d), que lista la NOM-005 como aplicable. Un inspector lo detecta de inmediato. | Si se usa una sustancia, se registra con su fuente y su hoja de datos de seguridad; sin estudio, queda «Por determinar». La frase permitida es «no se identificaron», nunca «no aplica». |
| 4 | Inciso c): pone «incendios» dentro de «fenómenos naturales», y el programa dice «empresa dedicada a la fabricación y venta de muebles de madera». | La clasificación es errónea y el texto quedó amarrado a un giro concreto (las convenciones exigen modelos genéricos). | Catálogo de peligros externos por tipo (naturales, colindancias, entorno), con selección por centro. |
| 5 | Inciso d): tabla de NOMs con obligaciones del patrón y de los trabajadores, tomada del Asistente de la STPS. | Lista obligaciones, pero no dice si se cumplen, que es lo que alimenta el programa. Tiene además errores de llenado: en la fila de la NOM-017 aparecen obligaciones de la NOM-026, la NOM-036 está dos veces y las funciones del responsable de la NOM-030 están en la columna «Trabajadores». | Lo sustituye la salida del motor y de la matriz (decisión P1): requisito, por qué aplica, estado y evidencia. Las NOMs que no aplican se listan con su motivo. |
| 6 | Bloque de definiciones copiado de la NOM. | No aporta nada al diagnóstico y lo alarga. | Se elimina. |
| 7 | «La comisión y el responsable tienen la responsabilidad de elaboración, difusión, implementación, seguimiento…». | Reparte mal las obligaciones: la responsabilidad es de la Empresa (LFT 475 Bis), el diagnóstico lo elabora el responsable y la comisión lo recibe y lo verifica en sus recorridos. | Cada parte con su función. |
| 8 | Firmas «Nombre manuscrito / firma». | — | Firma electrónica por el módulo FIR. |

Lo que **se conserva**: la estructura por los cuatro incisos del 6.1, la tabla por área de trabajo y el uso de los recorridos de la comisión como fuente.

### 1.2 Acta de designación del responsable

La designación la hace la comisión, citando la Constitución, LFT 132 y 343-D y la NOM-019. Esto se corrige así:
- La NOM-030 (4.1) obliga al **patrón** a designar al responsable. La comisión no designa; se le informa.
- El art. 343-D es del trabajo en minas.

Lo sustituyen los modelos D-1, D-2 y D-3 que ya están en el proyecto.

### 1.3 Programa y relación de acciones

Los reviso al redactar el modelo de programa, que es el siguiente. Por la decisión P3 se fusionan en uno solo. Desde ahora anoto tres puntos:
1. El texto está amarrado a un giro.
2. El 911 está escrito dentro del texto.
3. Las acciones de contingencia sanitaria corresponden a una emergencia pasada. Deben salir del catálogo de acciones de autoridades (P4), con su vigencia.

---

## 2. Reglas del modelo

- Un diagnóstico por centro, versionado. Cada versión conserva las anteriores (conservación mínima de dos años, 4.8 y 9.3).
- Alcance: integral o por área (NOM030_DIAGNOSTICO_ALCANCE; 4.3).
- Estados del documento:
  - **Preliminar** mientras no hay visita de confirmación. Se puede imprimir con la leyenda «Preliminar — pendiente de visita de confirmación», pero no se firma.
  - **Confirmado** cuando existe NOM030_VISITA. Solo entonces se firma y la fila N030-04 o N030-05 puede pasar a «Cumple».
- Centros con menos de 100 (TRAMO030 = <100): basta el inciso d) (6.2). Se propone una variable que decida si el diagnóstico incluye también a) a c) (ver 5).
- Cada aspecto identificado en a), b), c) o d) recibe un número (DX-n) que el programa usa para crear su acción (7.1 a). Ningún aspecto se queda sin acción.
- Los resultados de la NOM-035 entran solo agregados por centro, con el grupo mínimo de NOM035_GRUPO_MIN.

---

## 3. Modelo DX — Diagnóstico de seguridad y salud en el trabajo

**DIAGNÓSTICO DE SEGURIDAD Y SALUD EN EL TRABAJO**

Empresa: {{PATRON_RAZON_SOCIAL}}
Centro de trabajo: {{CENTRO_NOMBRE}}
Domicilio: {{CENTRO_DOMICILIO}}
Alcance: [SI NOM030_DIAGNOSTICO_ALCANCE = Integral]integral, comprende todas las áreas, secciones y procesos del centro[FIN SI][SI NOM030_DIAGNOSTICO_ALCANCE = Por área]por área de trabajo: {{NOM030_DIAG_AREAS}}[FIN SI]
Versión: {{NOM030_DIAG_VERSION}} · Fecha: {{NOM030_DIAG_FECHA}}

**1. Fundamento.** Este diagnóstico se elabora conforme a la Norma Oficial Mexicana NOM-030-STPS-2009 y al Reglamento Federal de Seguridad y Salud en el Trabajo. Identifica las condiciones físicas peligrosas o inseguras, los agentes del medio ambiente de trabajo, los peligros circundantes y los requisitos normativos de seguridad y salud en el trabajo aplicables al centro. Los estudios y análisis de riesgos que exigen las normas forman parte de él.

**2. Método.** El diagnóstico lo elaboró {{NOM030_RESPONSABLE_NOMBRE}}, responsable de seguridad y salud en el trabajo del centro, con:
a) La información, fotografías, documentos y estudios proporcionados por la Empresa hasta el {{NOM030_DIAG_CORTE_INFO}}.
b) La visita de confirmación al centro del {{NOM030_VISITA_FECHA}}, en la que se recorrieron {{NOM030_VISITA_AREAS}}.
[SI NOM030_FUENTE_RECORRIDOS]c) Las actas de los recorridos de verificación de la comisión de seguridad e higiene de {{NOM030_FUENTE_RECORRIDOS}}.[FIN SI]
[SI NOM030_FUENTE_ESTUDIOS]d) Los estudios y evaluaciones de terceros que se listan en el apartado 4.[FIN SI]
[SI NOM035_EVALUACION_VIGENTE]e) Los resultados agregados de la identificación y análisis de los factores de riesgo psicosocial.[FIN SI]

Las conclusiones dependen de la veracidad y suficiencia de la información recibida y de lo observado en la visita.

[SI TRAMO030 = ≥100 O NOM030_DIAG_COMPLETO = Sí]
**3. Condiciones físicas peligrosas o inseguras.** Se identificaron las siguientes condiciones que pueden representar un riesgo en las instalaciones, procesos, maquinaria, equipo, herramientas, medios de transporte, materiales y energía:

| N.º | Área | Elemento | Condición identificada | Riesgo | Prioridad | Origen | Evidencia |
|---|---|---|---|---|---|---|---|
| {{DX_ID}} | {{DX_AREA}} | {{DX_ELEMENTO}} | {{DX_CONDICION}} | {{DX_RIESGO}} | {{DX_PRIORIDAD}} | {{DX_ORIGEN}} | {{DX_EVIDENCIA}} |

[SI sin filas]En la información recibida y en la visita de confirmación no se identificaron condiciones físicas peligrosas o inseguras.[FIN SI]

**4. Agentes físicos, químicos y biológicos.** Se identificaron los siguientes agentes que, por sus propiedades, concentración, nivel y tiempo de exposición o acción, pueden alterar la salud de las personas trabajadoras, con sus fuentes:

| N.º | Agente | Tipo | Fuente que lo genera | Área y puestos expuestos | Estudio o evaluación | Estado |
|---|---|---|---|---|---|---|
| {{DX_ID}} | {{AG_AGENTE}} | {{AG_TIPO}} | {{AG_FUENTE}} | {{AG_EXPUESTOS}} | {{AG_ESTUDIO}} | {{AG_ESTADO}} |

[SI hay agentes con AG_ESTADO = Por determinar]Los agentes marcados «Por determinar» requieren el reconocimiento o la evaluación que señala la norma aplicable; mientras no se realice, no se tienen por descartados.[FIN SI]
[SI sin filas]En la información recibida y en la visita de confirmación no se identificaron agentes físicos, químicos o biológicos capaces de modificar las condiciones del medio ambiente del centro.[FIN SI]

**5. Peligros circundantes.** Se identificaron los siguientes peligros externos que pueden afectar al centro:

| N.º | Peligro | Tipo | Posible afectación | Fuente de la información |
|---|---|---|---|---|
| {{DX_ID}} | {{PC_PELIGRO}} | {{PC_TIPO}} | {{PC_AFECTACION}} | {{PC_FUENTE}} |

[SI sin filas]No fue posible identificar peligros circundantes con la información disponible.[FIN SI]
[FIN SI]

**[SI TRAMO030 = ≥100 O NOM030_DIAG_COMPLETO = Sí]6[FIN SI][SI TRAMO030 = <100 Y NOM030_DIAG_COMPLETO = No]3[FIN SI]. Requisitos normativos aplicables.** A partir de las actividades, procesos, equipos, sustancias y agentes del centro, le resultan aplicables los requisitos siguientes, con su estado a la fecha de este diagnóstico:

| N.º | Norma | Requisito | Por qué aplica | Estado | Evidencia |
|---|---|---|---|---|---|
| {{DX_ID}} | {{REQ_NOM}} | {{REQ_TEXTO}} | {{REQ_CONDICION}} | {{REQ_ESTADO}} | {{REQ_EVIDENCIA}} |

Normas que no aplican al centro y motivo:

| Norma | Motivo |
|---|---|
| {{NA_NOM}} | {{NA_MOTIVO}} |

[SI hay requisitos con REQ_ESTADO = Por determinar]Los requisitos «Por determinar» dependen de información pendiente; se tienen como aplicables hasta que se aclare.[FIN SI]

[SI NOM035_EVALUACION_VIGENTE]
**[SI TRAMO030 = ≥100 O NOM030_DIAG_COMPLETO = Sí]7[FIN SI][SI TRAMO030 = <100 Y NOM030_DIAG_COMPLETO = No]4[FIN SI]. Factores de riesgo psicosocial.** La identificación y análisis de los factores de riesgo psicosocial del {{NOM035_FECHA_EVALUACION}} arrojó para el centro, en conjunto, los resultados siguientes:

| Nivel de riesgo | Proporción del personal evaluado |
|---|---|
| {{NOM035_NIVEL}} | {{NOM035_PROPORCION}} |

Las acciones correspondientes están en el programa de intervención de la Empresa, al que remite el programa de seguridad y salud en el trabajo.
[FIN SI]

**Aspectos que pasan al programa.** Cada aspecto numerado en este diagnóstico tiene asignada una acción preventiva o correctiva en el programa de seguridad y salud en el trabajo, priorizada según el riesgo.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________          ______________________________
{{NOM030_RESPONSABLE_NOMBRE}}               {{REP_NOMBRE}}
Responsable de seguridad                         Recibe por {{PATRON_RAZON_SOCIAL}}
y salud en el trabajo

[SI CSH_ACUSES]
**Recepción por la comisión de seguridad e higiene.** Este documento se entregó a los integrantes de la comisión de seguridad e higiene del centro por la plataforma. Cada integrante acusó recibo como sigue:

| Nombre | Representación | Acuse de recibo | Observaciones |
|---|---|---|---|
| {{CSH_INTEGRANTE_NOMBRE}} | {{CSH_INTEGRANTE_REPRESENTACION}} | {{CSH_ACUSE_FECHA}} | {{CSH_ACUSE_OBSERVA}} |
[FIN SI]

---

## 4. Notas de redacción

1. **Firmas.** El diagnóstico lo firma quien lo elaboró. La Empresa firma de recibido porque la obligación de «contar con» el diagnóstico es suya (4.3).
   - Con modalidad Patrón (D-1), firma solo el representante, en ambas calidades.
   - Con responsable externo, firma la persona titular del externo; en los documentos no aparece la razón social salvo en la designación.
2. **Origen de cada fila** (DX_ORIGEN): Declarado por la Empresa · Visita de confirmación · Recorrido de la comisión · Estudio de tercero. Así queda trazado qué se confirmó en sitio.
3. **Prioridad** (DX_PRIORIDAD): Alta · Media · Baja, según el riesgo (5.2). El programa ordena las acciones con este dato.
4. **La numeración de los apartados** cambia según el tramo. En la versión para programación, el motor de plantillas numera solo.
5. **Sin cifras ni giros.** El texto no menciona el umbral de 100, el número de personas trabajadoras ni teléfonos de emergencia.

---

## 5. Propuesta P8 (aprobada por el usuario el 27/11/2026, provisional)

**P8. Diagnóstico completo en centros con menos de 100.** La NOM permite que basten los requisitos normativos (6.2), pero como ya decidiste que AEXIS confirma con una visita, las condiciones físicas, los agentes y los peligros externos se ven de todos modos.

- Propuesta: la variable NOM030_DIAG_COMPLETO, Sí por omisión, con la que el diagnóstico de esos centros incluye también a) a c).
- Beneficio: lo que se observa en la visita queda documentado y pasa al programa. Si no se documenta, un hallazgo del inspector no tendría acción asignada.
- Tipo: estratégica. Con No, se cumple la NOM igual.

---

## 6. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM030_DIAG_COMPLETO | Configuración NOMs (centro) | Sí/No; solo con TRAMO030 = <100; Sí por omisión (P8, aprobada) | Apartados 3 a 5 |
| NOM030_DIAG_VERSION, NOM030_DIAG_FECHA | Evento (NOM030_DIAGNOSTICO) | Consecutivo / fecha | Encabezado; vencimiento de la revisión |
| NOM030_DIAG_CORTE_INFO | Evento | Fecha de la última información de la Empresa considerada | Método |
| NOM030_DIAG_AREAS | Derivada | De la tabla de áreas de NOM030_DIAGNOSTICO_ALCANCE | Alcance por área |
| NOM030_VISITA_FECHA, NOM030_VISITA_AREAS | Derivadas de NOM030_VISITA | Fecha / lista | Método; sin visita el estado es Preliminar |
| NOM030_FUENTE_RECORRIDOS | Derivada | Fechas de las actas de recorrido de la NOM-019 (cuando exista el módulo) | Método |
| NOM030_FUENTE_ESTUDIOS | Derivada | Estudios de terceros vigentes (grupo C) | Método y apartado 4 |
| NOM030_RESPONSABLE_NOMBRE | Derivada | Titular de NOM030_RESPONSABLE; externo: persona titular | Método y firma |
| DX_* (ID, ÁREA, ELEMENTO, CONDICIÓN, RIESGO, PRIORIDAD, ORIGEN, EVIDENCIA) | Evento (filas del diagnóstico) | Tabla; ELEMENTO de catálogo (instalación, proceso, maquinaria, equipo, herramienta, medio de transporte, material, energía); PRIORIDAD Alta/Media/Baja; ORIGEN de catálogo; EVIDENCIA archivo | Apartado 3; una acción por fila en el programa |
| AG_* (AGENTE, TIPO, FUENTE, EXPUESTOS, ESTUDIO, ESTADO) | Evento | Tabla; TIPO Físico/Químico/Biológico; EXPUESTOS de áreas y puestos del organigrama; ESTADO Evaluado/Por determinar/Estudio vencido | Apartado 4; activa filas del grupo C |
| PC_* (PELIGRO, TIPO, AFECTACIÓN, FUENTE) | Evento | Tabla; PELIGRO y TIPO del catálogo CATALOGO_PELIGROS_EXTERNOS | Apartado 5; acciones de emergencia (NOM-002) |
| REQ_*, NA_* | Derivadas | Salida del motor y de la matriz (instancia por centro) | Apartado de requisitos |
| NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL, NOM035_PROPORCION | Derivadas del módulo NOM-035 | Solo agregados por centro y si el grupo evaluado alcanza NOM035_GRUPO_MIN | Apartado de factores psicosociales |
| CSH_ACUSE_FECHA, CSH_ACUSE_OBSERVA | Evento (acuse por integrante de la comisión) | Fecha y hora del acuse electrónico / texto opcional; las observaciones entran como propuesta de ajuste (5.9) | Bloque de recepción; N030-12 (comisión) |
| CATALOGO_PELIGROS_EXTERNOS | Plataforma | Peligro, tipo (natural / colindancia / entorno), vigencia; administrado por AEXIS | Selección por centro |

Reglas:
- El diagnóstico Confirmado y firmado pone N030-04 (o N030-05) en «Cumple» y dispara la emisión o actualización del programa.
- Fecha de revisión anual (buena práctica, N030-04): alerta con NOM030_ALERTA_DIAS antes del aniversario de NOM030_DIAG_FECHA.
- Revisión por evento: el motor marca el diagnóstico «Por revisar» cuando cambia una respuesta del cuestionario, cuando hay un accidente (INC-1) o cuando cambia el tramo.
- Al firmarse, se genera la tarea de comunicación (N030-12): envío del documento a los integrantes de la comisión para su acuse dentro del propio documento, y comunicado CO-2 a las personas trabajadoras (P5).
- El bloque «Recepción por la comisión» se agrega al PDF a medida que llegan los acuses, sin modificar el contenido firmado: la parte firmada conserva su sello del módulo FIR y los acuses se imprimen como hoja final con fecha y hora de cada uno.
