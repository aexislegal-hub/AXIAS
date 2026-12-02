# AXIA NOMs — MÓDULO NOM-035: FACTORES DE RIESGO PSICOSOCIAL

**Especificación para programación v1.1** · 02/12/2026 · Conversación NOM-035

**Estado.** Modelo aprobado por el usuario como definitivo (02/12/2026). Incluye los encargos del mapa de Axia NOMs del 02/12/2026 para la NOM-035:
- C15: hoja membretada solo en lo que AEXIS emite como trabajo propio;
- C16: periodicidades por mes calendario, con aviso el día exacto;
- plazo propio de ajuste por cambio de tramo (NOM035_DIAS_AJUSTE_TRAMO) y entrada al plan anual de cumplimiento;
- recepción de canalizaciones de la comisión de seguridad e higiene (P10);
- acción D02 limitada a condiciones del ambiente de trabajo;
- conteo por lugar de prestación (diccionario v1.3 y v1.4);
- C22: variables que la NOM-035 entrega al diagnóstico de la NOM-030, con los nombres que esa especificación ya usa (sección 10.1).

**Fuente normativa.**
- NOM-035-STPS-2018, edición impresa del DOF del 23/10/2018: num. 4.7, 5.1 a 5.8, 6.3, 6.5, 7.1 a 7.9, 8.1 a 8.5, Guías de referencia I a III y V (GR.I, II.1, II.2, III.1, III.2, Tablas 2 a 7, Ecuación 1).
- LFPDPPP (última reforma DOF 14-11-2025): arts. 2, 7, 8, 9 y 15; derecho de acceso; deber de seguridad.
- LFT: arts. 58, 330-E fr. VI y 519.
- NOM-019-STPS-2011: 4.13, 9.5 y 9.12 (solo para la acción D02).

**Documentos de diseño.** Sirven para entender el porqué; en el detalle, **manda esta especificación**.

| Documento | Enlace |
|---|---|
| Aviso de privacidad para la evaluación de factores de riesgo psicosocial (NOM-035) | https://claude.ai/artifact/Xmhmi2wAPudwpEe1XjHHnT |
| NOM-035 – Catálogo de ítems (Guías I, II y III), hoja «Ítems» y «Cortes» | https://claude.ai/artifact/3qhbH3FL3hXYhLgN1Guhmy |
| NOM-035 – Carga de plantilla, constancia y actualización de datos | https://claude.ai/artifact/NTmXjAqbbXBsFPV63Xjst8 |
| NOM-035 – Ficha de la Guía V y reglas de calificación | https://claude.ai/artifact/BBjXRhevPPejjQb8fkdEAV |
| NOM-035 – Flujo de la evaluación y textos del sistema | https://claude.ai/artifact/RXSy7FnXWdidEyY6vXcmFV |
| NOM-035 – Ficha individual, reporte del centro y versión para el personal | https://claude.ai/artifact/MtLqmFXPEdhNiEcXuNGfaW |
| NOM-035 – Informe de resultados y programa de intervención | https://claude.ai/artifact/2vfg6ikuU7paWjaB7XPNdS |
| NOM-035 – Catálogo de acciones por dominio (hoja, 43 acciones) | https://claude.ai/artifact/6edYLhhpeQPFEKeGJ45j6K |
| NOM-035 – Matriz de permisos por perfil | https://claude.ai/artifact/UissbtheGspcUowoxLCSZe |
| NOM-035 – Alerta de nueva evaluación (7.9) y registros (5.8) | https://claude.ai/artifact/4UqDK6amKLkJnTBuNX3pQE |
| Corte - Módulo NOM-035 (act. 16) | Documento del proyecto |

**Cambios respecto de la v1.0** (02/12/2026):

| Sección | Cambio |
|---|---|
| 7.1 | Valores por omisión aprobados: NOM035_DIAS_CANALIZACION 3, NOM035_DIAS_AJUSTE_TRAMO 30 y NOM035_ACCESO_DIAS 7, en días naturales |
| 7.3 | El plazo de cambio de tramo corre desde la fecha del cambio, se cumple con el cierre de la ventana y se cancela solo si el centro vuelve a su tramo anterior |
| 10 y 10.1 | Nuevas variables derivadas para la NOM-030 (C22): NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL y NOM035_PROPORCION |
| 15.3 | Grupo «Entregadas a la NOM-030» |
| 17 | Se quitan los valores por omisión de los pendientes |
| 18 | Casos 26 a 28 |

---

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único (v1.4). Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral se escribe en el código ni en los textos. Viven en la configuración NOMs o en tablas de plataforma con vigencia (sección 7). Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, sin encabezado ni pie del navegador, con vista previa y «Descargar todos».
- **Marca (C15).**
  - Llevan la hoja membretada de AEXIS (AEXIS_MEMBRETE), como imagen de fondo en cada página: ficha individual, reporte del centro e informe 7.7.
  - Van sin marca y a nombre de la Empresa: programa, versión para el personal, constancias, textos T1 a T12 y expediente de inspección.
  - La marca Axia no aparece nunca. Los correos salen de un dominio neutro.
- **Unidad de cumplimiento:** el centro de trabajo.
- **Universo de un centro:** las personas cuyo **lugar de prestación titular** a la fecha de corte es ese centro (PERSONA_CENTRO_HISTORIAL), con el mismo criterio que CENTRO_PLANTILLA_NUM: relación vigente, incluidas las suspendidas. CT_DOMICILIO (centro de adscripción) no define el universo.
- **Configuración propia de la línea:** «configuración NOMs», por empresa (base común, 17/11/2026).
- **Personas trabajadoras:** todos los textos dirigidos a ellas van de «usted».

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Evento de evaluación | Centro + fecha de corte | Tramo, guías, modalidad, ventana, origen de datos, constancia de plantilla, sorteo, estados, cierre |
| Participación | Persona en un evento | NOM035_ESTADO, acceso, aviso aceptado o negativa, selección en la muestra, respuestas, folio, asistida, justificación |
| Respuestas | Participación | Una por ítem del catálogo, con su puntaje; se bloquean al enviar |
| Resultados individuales | Participación | NOM035_GUIA1_RESULTADO, NOM035_CDOM, NOM035_CCAT, NOM035_CFINAL, puntos por dimensión |
| Resultados del centro | Evento | Distribución y promedio por nivel; niveles 0 a 9 del reporte (sección 5.6) |
| Aplicación individual de Guía I | Persona | Motivo, acceso, resultado; fuera de la ventana |
| Canalización | Persona con Guía I positiva | NOM035_CANALIZADO, recordatorios |
| Valoración | Persona | NOM035_VALORACION (dato sensible): origen, fecha, quién, exposición comprobada |
| Documentos | Evento o persona | Catálogo de la sección 13, con NOM035_DOC_VERSION y NOM035_MEMBRETE_VERSION |
| Programa | Evento | Alcance, acciones (tareas con estado), adopción, evaluación posterior |
| Periodicidad | Centro | Ancla, vencimiento, estado (sección 7.3) |
| Matriz | Centro | Filas N035-01 a N035-16 (sección 14), con estado y evidencia, como en la NOM-030 |

Cálculos de sistema por centro:
- **NOM035_TRAMO** = «≤15», «16-50» o «>50», con CENTRO_PLANTILLA_NUM a la fecha de corte del evento. Para avisos de cambio de tramo se recalcula con cada evento de alta, baja o cambio de centro (PERSONA_CENTRO_HISTORIAL).
- **NOM035_GUIAS** = «≤15»: Guía I; «16-50»: Guías I, II y V; «>50»: Guías I, III y V.

Clientes sin Axia RH (modalidad 2): personas y centros vienen de la carga de plantilla (sección 3.2), en las mismas tablas y con los mismos nombres de la capa de datos de Axia RH, sin habilitar funciones de Axia RH (C8).

---

## 2. Procesos

| Proceso | Lo abre | Disparador | Documentos y textos | Firma o acuse |
|---|---|---|---|---|
| Carga de plantilla (modalidad 2) | AEXIS | Alta del cliente o nuevo evento | Constancia de plantilla | Firma de quien confirma por la Empresa (PLANTILLA_CONFIRMA_*) |
| Actualización previa de datos | AEXIS (NOM035_ACTUALIZACION_ACTIVA = Sí) | Antes de la ventana | T12; aviso breve si aplica | Aceptación del aviso breve (ACTUALIZACION_AVISO_FECHA_HORA) |
| Evento de evaluación | Solo AEXIS | Periodicidad, centro nuevo, cambio de tramo o decisión de AEXIS | T1 a T8, constancia de cierre | — |
| Sorteo de la muestra | AEXIS | Evento con NOM035_MODALIDAD = Muestra | Constancia del sorteo | — |
| Guía I individual | AEXIS o RH | Escrito del 6.5, hecho en el centro o canalización recibida de la comisión | T11 | — |
| Canalización | Sistema | Guía I positiva (GR.I b) | T9, T10 | Registro del contacto de canalización |
| Recepción de canalización (6.5) | Sistema | CSH_CANALIZACION de la NOM-019 de tipo «acontecimiento traumático severo» | Tarea al responsable | — |
| Calificación y reporte | Sistema al cierre; emite AEXIS | Cierre del evento | Reporte del centro (dos versiones), fichas a demanda | — |
| Informe 7.7 | AEXIS | Reporte emitido (centros de 16 o más) | Informe | Firma del responsable de la evaluación |
| Programa 8.4 | AEXIS (borrador con IA) | Calificación final media o superior, o dominio en alerta | Programa o «Acciones recomendadas» | Validación (AEXIS o profesional de la salud); adopción y firma de la Dirección |
| Difusión | RH | Reporte validado y programa adoptado (o sin programa) | Versión para el personal | Registro de difusión con evidencia |
| Seguimiento del programa | Responsables de acción | Adopción | — | Evidencia por acción |
| Evaluación posterior (8.4 e) | AEXIS | NOM035_EVALUACION_POSTERIOR_FECHA | Nuevo evento | — |

---

## 3. Pantallas

### 3.1 Configuración NOMs de la NOM-035 (empresa)

NOM035_RESPONSABLE (referencia a RESPONSABLES_NOMS, con NOM035_RESPONSABLE_CEDULA opcional), NOM035_CANALIZACION_DESTINO, NOM035_CONTACTO_CANALIZACION, NOM035_DIAS_CANALIZACION, NOM035_GRUPO_MIN, NOM035_PERIODO_MESES, NOM035_ALERTA_MESES, NOM035_DIAS_AJUSTE_TRAMO, NOM035_CONTACTO_CONSULTA (Recursos Humanos), NOM035_FIRMANTE_PROGRAMA (persona de la Dirección), NOM035_PERFILES, NOM035_ACCESO_DIAS. Valores y validaciones en la sección 7.1.

### 3.2 Carga de plantilla y constancia (modalidad 2)

Reglas completas en «Carga de plantilla, constancia y actualización de datos»:
- **Fuentes:** nómina en Excel (mapeo de columnas guardado por cliente en CARGA_MAPEO_NOMINA), cédula de determinación del SUA en PDF o formato propio.
- **Cédula del SUA:**
  - se leen solo encabezado, NSS, nombre, RFC/CURP, clave de ubicación y movimientos;
  - se descartan SDI, días, incapacidades, ausentismos y cuotas;
  - el control se hace contra «Total de Cotizantes» (NOM035_CARGA_CONTROL);
  - se excluyen las bajas.
- **Asignación de centro:** por separado, o por clave de ubicación (CARGA_CLAVE_UBICACION). La clave no se guarda por persona. El centro asignado es el lugar de prestación.
- **Constancia de plantilla:** obligatoria antes de abrir accesos.

### 3.3 Alta del evento (solo AEXIS)

Campos, requisitos para abrir y advertencias: «Flujo de la evaluación», apartado 1, y sección 6.1 de esta especificación. AEXIS fija la ventana y el calendario de recordatorios. Al abrir se congelan tramo, fecha de corte, guías y modalidad.

### 3.4 Tablero de avance

- **AEXIS, en tiempo real desde su usuario:** conteo por estado, pendientes, canalizaciones vencidas, acciones vencidas y estado de periodicidad de cada centro de todos sus clientes (usuario maestro, encargo a Axia Plataforma).
- **RH:** estado de cada persona, marcado de justificadas, prórrogas solicitadas.
- **Dirección:** solo conteos.
- **Jefaturas:** sin acceso al avance.

### 3.5 Recorrido de la Persona Trabajadora

1. Identificación con segundo dato:
   - con enlace personal, código de un solo uso enviado al mismo correo o celular;
   - con hoja impresa, NOM035_CODIGO_ACCESO más la fecha de nacimiento, que se toma de TRAB_CURP y no se guarda aparte.
2. Aviso de privacidad con casilla. Si no lo acepta, se genera la constancia de negativa, sale la alerta y termina el recorrido. Puede volver y aceptar mientras la ventana esté abierta.
3. «Antes de comenzar».
4. Guía I (regla GR.I).
5. Guía II o III, con sus filtros, solo si la persona la tiene asignada.
6. Ficha de la Guía V, precargada.
7. Revisión. No se puede enviar con preguntas sin contestar.
8. Pantalla final y acuse con folio (T6), igual para todas las personas.

Comportamiento:
- Las respuestas se guardan al momento. La persona puede pausar mientras su acceso esté vigente.
- Al enviar, las respuestas se bloquean y la persona ya no las ve.
- Lo que no se envía no se califica.
- Modo de equipo compartido: la sesión se cierra al enviar o tras inactividad, y el equipo no guarda respuestas.
- Aplicación asistida (NOM035_ASISTIDA): solo la asiste el responsable de la evaluación, nunca un superior jerárquico.
- Compatible con lectores de pantalla.

### 3.6 Resultados (AEXIS)

- Ficha individual en pantalla: búsqueda por nombre, filtros por nivel, dominio y grupo, paso de una persona a la siguiente. Contenido en la sección 5.5.
- Reporte del centro interactivo: de cada barra se baja al nivel siguiente.
- Bitácora de envíos (NOM035_ENVIOS) con nombre y correo abiertos por destinatario, y envíos externos con evidencia opcional.

### 3.7 Programa y seguimiento

- Borrador de la IA con las validaciones de la sección 6.4. AEXIS lo edita y lo valida.
- La Empresa (RH y Dirección) puede proponer cambios antes de adoptar; cada cambio vuelve a validar el contenido mínimo.
- Adopción y firma de la Dirección (NOM035_FIRMANTE_PROGRAMA).
- Cada acción es una tarea con estado, responsable, fechas y evidencia.

### 3.8 Registros del 5.8 (por centro)

Vista con el historial de todos los eventos:
- a) informes;
- b) programas con su avance y evidencias;
- c) personas con exposición comprobada (NOM035_VALORACION). Solo lo ven AEXIS y el contacto de canalización.

### 3.9 Expediente de inspección (EXP-035)

PDF sin datos individuales. Lo generan AEXIS o RH. Contenido en la sección 13.2.

### 3.10 Usuario maestro de AEXIS (Axia Plataforma)

- Carga de AEXIS_MEMBRETE:
  - PDF de una página carta, que se convierte en imagen;
  - márgenes del área de texto;
  - vista previa en dos páginas;
  - fecha de vigencia y versión.
- Mantenimiento de NOM035_CATALOGO_ACCIONES, NOM035_NUMERALES_PERMITIDOS, NOM035_UMBRAL_COBERTURA y el catálogo de ítems y cortes, con versión y vigencia.
- Asignación de consultores y perfiles.

---

## 4. Estados

### 4.1 Persona en el evento (NOM035_ESTADO)

| Estado | Condición | Denominador |
|---|---|---|
| Invitada | Invitación enviada; no ha entrado | Sí |
| En proceso | Aceptó el aviso y no ha enviado | Sí |
| Concluida | Envió | Sí |
| Negativa | No aceptó el aviso | Sí |
| No contestó | Al cierre nunca entró | Sí |
| Incompleta | Al cierre entró y no envió | Sí |
| Justificada | Incapacidad, vacaciones o permiso durante toda la ventana; la marca RH con motivo | No |
| Baja | Dejó de trabajar antes de contestar | No |
| No seleccionada | Fuera de la muestra; contesta solo la Guía I | No, para la Guía III |

Al cierre: En proceso pasa a Incompleta; Invitada pasa a No contestó.

### 4.2 Evento

Borrador → Abierto → (Prórroga) → Cerrado → Calificado → Reporte emitido → Informe emitido → Programa adoptado o No requiere programa → Difundido. Además: Cancelado (con motivo; no cuenta para la periodicidad).

**Reapertura:** solo AEXIS, con motivo y solo si NOM035_ENVIOS está vacía.

### 4.3 Canalización

Aviso enviado → Canalizada (fecha, destino, evidencia opcional) → Valoración registrada (pendiente / con exposición comprobada / sin exposición comprobada / no acudió).

### 4.4 Programa y acciones

- **Programa:** Borrador IA → Validado → Adoptado → En curso → Concluido. Además: Emitido no adoptado (con recordatorios).
- **Acción:** Pendiente → En curso → Concluida (solo con evidencia). Además: Vencida.

### 4.5 Periodicidad (NOM035_ESTADO_PERIODICIDAD)

Al corriente · Por vencer · Vence este mes · Vence hoy · Vencida · Sin evaluación · Requiere evaluación por cambio de tramo · No aplica (≤15).

### 4.6 Documentos

Borrador → Emitido (versión) → Enviado (bitácora) · Corregido (nueva versión; la anterior se conserva).

### 4.7 Filas de la matriz

Estados comunes de la NOM-030: No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida. Una fila solo pasa a «Cumple» con evidencia vigente.

---

## 5. Reglas de cálculo

### 5.1 Guía I (GR.I)

- **Sección I:** si las 6 preguntas son «No», el cuestionario termina y el resultado es «No requiere».
- **Requiere valoración** si se cumple cualquiera de estas: al menos un «Sí» en la sección II, tres o más en la sección III, o dos o más en la sección IV.
- En otro caso, «No requiere».
- **El resultado positivo dispara T9 en el momento**, sin esperar el cierre.

### 5.2 Guías II y III

1. Cada respuesta vale de 0 a 4 según la columna «Puntaje» del catálogo (Tablas 2 y 5).
2. Las preguntas saltadas por filtro valen 0.
3. Sumas por dominio (Cdom), categoría (Ccat) y total (Cfinal), con las agrupaciones del catálogo (Tablas 3 y 6).
4. Niveles con la hoja «Cortes»: el límite inferior es inclusivo y el superior exclusivo; «muy alto» es mayor o igual a su límite.
5. Las dimensiones no tienen nivel: se muestran como puntos obtenidos frente a puntos posibles (4 por ítem).

### 5.3 Muestra (>50, NOM035_MODALIDAD = Muestra)

- n = ⌈0.9604·N / (0.0025·(N−1) + 0.9604)⌉, con N = universo a la fecha de corte. Con N = 100, n = 80.
- **Estratos:** uno por cada valor de TRAB_SEXO. La cuota de cada estrato es ⌈n × (personas del estrato ÷ N)⌉. La suma puede pasar de n.
- **Sorteo:** aleatorio simple dentro de cada estrato. Se guardan fecha y hora, semilla, universo y seleccionados (NOM035_SORTEO), de modo que se pueda reproducir.
- **Sustitución automática:** solo por baja o por justificada durante toda la ventana, con una persona del mismo estrato, registrada en NOM035_SUSTITUCIONES.

### 5.4 Resultado del centro

- **Distribución (indicador principal):** personas y porcentaje en cada nivel, para Cfinal, cada categoría y cada dominio.
- **Promedio (complementario):** promedio de los puntajes con un decimal, calificado con los mismos cortes.
- La Guía I no entra en el reporte del centro.

### 5.5 Ficha individual (contenido, en orden)

1. Encabezado «Confidencial»: Empresa, centro, guía, folio y fecha.
2. Datos de la Guía V.
3. Guía I, con canalización y valoración.
4. Cfinal en una barra con los cinco tramos.
5. Categorías.
6. Dominios, resaltados los de medio o más.
7. Dimensiones en puntos.
8. Acciones de la Tabla 4 o 7 que corresponden a su Cfinal.
9. Anexo de respuestas.
10. Método y responsable, con la leyenda «Este resultado identifica la exposición a factores de riesgo psicosocial; no es un diagnóstico médico ni psicológico».

La ficha no compara ni ordena personas.

### 5.6 Reporte del centro (niveles)

| Nivel | Contenido | Cálculo |
|---|---|---|
| 0 | Resumen ejecutivo | NOM035_HALLAZGOS: tres hallazgos y tres focos, con cifras del sistema |
| 1 | Resultado general | Distribución y promedio de Cfinal |
| 2 | Categorías | Distribución y promedio por categoría |
| 3 | Dominios | Ordenados de mayor a menor por porcentaje en alto o muy alto |
| 4 | Dimensiones | NOM035_DIMENSIONES_PCT = promedio de puntos ÷ puntos posibles; **solo con el total del centro** |
| 5 | Preguntas críticas | NOM035_PREGUNTAS_CRITICAS: en dominios en alerta, ítems ordenados por porcentaje de respuestas de 3 o 4 puntos (ya invertidas); **solo con el total del centro** |
| 6 | Segmentación | NOM035_MAPA_GRUPOS: por grupo y dominio, porcentaje en medio o más |
| 7 | Focos y prioridades | NOM035_FOCOS: gravedad (porcentaje en alto o muy alto) y alcance (personas del grupo). Cuadrantes cortados en la mediana de los focos del propio centro: atender ya, focalizar, prevenir en todo el grupo, vigilar |
| 8 | Comparativo | NOM035_COMPARATIVO: cambio por dominio frente a la evaluación anterior del centro; automático si existe |
| 9 | Del hallazgo a la acción | Cada foco con su acción del programa |
| Anexo | Método y participación | Participación, faltantes por motivo, glosario |

Reglas del reporte:
- **Vista de empresa (NOM035_VISTA_EMPRESA):** centros contra dominios. Solo aparece si AEXIS la activa.
- **Títulos de las gráficas:** los arma el sistema con sus propias cifras (por ejemplo, «el 32 % del personal está en nivel medio o superior»).
- **Colores:** escala de cinco tonos, del más claro al más intenso, siempre con el nombre del nivel escrito. Sin gráficas de pastel ni 3D. Las gráficas se imprimen igual que en pantalla.
- **Dos versiones:** la de AEXIS muestra todos los grupos; la de la Empresa, solo los que cumplen el mínimo (5.7).
- **Destinatarios:** el reporte completo lo reciben la Dirección y RH por la bitácora. Cada jefatura ve solo su área, y solo si cumple el mínimo.
- **El informe 7.7 anexa solo los niveles 1 a 3.**

### 5.7 Protecciones de grupo

- **Grupos:** área, puesto, tipo de puesto, turno, tipo de jornada, antigüedad, sexo y rango de edad.
- Un grupo con menos de NOM035_GRUPO_MIN respuestas no se muestra.
- **Regla contra la resta:** si queda oculto un solo grupo, se oculta también el siguiente más chico, o ambos se juntan en «Otros» si así suman el mínimo.
- No se cruzan dos cortes si el cruce deja grupos por debajo del mínimo.
- La versión para el personal no lleva cortes por grupo.

### 5.8 Cobertura

| Caso | Regla |
|---|---|
| Centro de 16 a 50 | Si las Concluidas quedan por debajo de NOM035_UMBRAL_COBERTURA, se avisa a AEXIS antes de calificar |
| Más de 50, todo el personal | Si las Concluidas son menos que el n de la Ecuación 1, se avisa a AEXIS y el informe lo declara |
| Más de 50, muestra | Si un estrato no llega a su cuota, no se puede cerrar como «muestra completa». AEXIS elige entre prórroga, sorteo complementario o «muestra incompleta» con motivo |

---

## 6. Validaciones

### 6.1 Requisitos para abrir el evento (bloquean)

1. NOM035_PLANTILLA_CONFIRMADA = Sí.
2. Aviso de la evaluación completo (PATRON_RAZON_SOCIAL, PATRON_DOMICILIO, AVISO_CORREO_DATOS) y NOM035_AVISO_VERSION vigente.
3. NOM035_RESPONSABLE y NOM035_CONTACTO_DUDAS designados.
4. NOM035_CANALIZACION_DESTINO y NOM035_CONTACTO_CANALIZACION configurados.
5. Cada persona del universo tiene TRAB_EMAIL, TRAB_TELEFONO u hoja impresa.
6. Con muestra: sorteo realizado.
7. NOM035_HONORARIOS_ALERTA revisada: si alguien aparece con tipo de contratación «Honorarios», AEXIS lo confirma o lo excluye.

**Advertencias, sin bloqueo:** falta la política de prevención (5.1); ya existe una evaluación dentro de NOM035_PERIODO_MESES (queda como evaluación anticipada).

### 6.2 Aplicación

- Sin aceptación del aviso no se habilita ningún cuestionario.
- No se envía con preguntas sin contestar.
- No se califica lo que no se envió.

### 6.3 Informe

No se emite sin NOM035_INFORME_ACTIVIDADES. Los centros de 15 o menos no generan informe ni programa.

### 6.4 Programa (antes de mostrar el borrador a AEXIS y antes de la adopción)

1. Está el contenido mínimo del nivel más alto (filas «Contenido mínimo» del catálogo):
   - medio: M01, M02 y M03;
   - alto: además M04, M05 y M06 como recomendada;
   - muy alto: M06 obligatoria.
2. Cada dominio en alerta tiene al menos una acción.
3. Todos los numerales citados están en NOM035_NUMERALES_PERMITIDOS.
4. No aparece ningún nombre de la plantilla ni ningún grupo por debajo del mínimo.
5. No hay acciones fuera del catálogo.
6. No se emite sin NOM035_FIRMANTE_PROGRAMA, y no se adopta sin la firma de la Dirección.

### 6.5 Difusión

Para marcar «difundido» se necesita al menos un medio con evidencia en NOM035_DIFUSION.

### 6.6 Acciones

Una acción solo llega a «Concluida» con evidencia adjunta.

---

## 7. Plazos, periodicidades y alertas

### 7.1 Parámetros

| Variable | Valor por omisión | Unidad | Naturaleza |
|---|---|---|---|
| NOM035_PERIODO_MESES | 24 (validación: ≤ 24) | Meses calendario (C16) | 7.9 |
| NOM035_ALERTA_MESES | 3 y 1 | Meses calendario | Interno |
| NOM035_GRUPO_MIN | 5 (validación: ≥ 5) | Respuestas | Interno |
| NOM035_UMBRAL_COBERTURA | 80 | Porcentaje | Criterio de AEXIS (plataforma, con vigencia) |
| NOM035_DIAS_CANALIZACION | 3 (aprobado 02/12/2026) | Días naturales | Interno; también rige el recordatorio de adopción del programa |
| NOM035_DIAS_AJUSTE_TRAMO | 30 (aprobado 02/12/2026) | Días naturales, desde la fecha del cambio de tramo hasta el cierre de la ventana de la evaluación | Interno, sin valor legal (C18) |
| NOM035_ACCESO_DIAS | 7 (aprobado 02/12/2026) | Días naturales | Vigencia del acceso de la Guía I individual |
| Ventana del evento | La fija AEXIS en cada evento | Fechas | Interno |
| NOM035_RECORDATORIOS | Mitad de la ventana, tres días antes y víspera; más envíos manuales | Días | Interno |
| Conservación | 5 años desde la conclusión de cada evaluación | Años | Criterio de AEXIS, no plazo legal |

Los plazos internos se cuentan en días naturales; las periodicidades, por mes calendario (7.2).

### 7.2 Regla de mes calendario (C16) para el 7.9

- **Ancla:** NOM035_ULTIMA_EVALUACION_FECHA = fecha de cierre de la ventana de la última evaluación completa del centro (NOM035_ULTIMA_EVALUACION_MES = su mes).
- **Vencimiento:** el último día del mes ancla + NOM035_PERIODO_MESES (NOM035_PROXIMA_EVALUACION_MES).
- **Día exacto:** la misma fecha del mes de vencimiento (o el último día del mes, si ese día no existe). Ese día se emite «vence hoy», con la advertencia de que, contado por días, el plazo se excede al día siguiente.
- Una evaluación anticipada mueve el ancla. Un evento cancelado no cuenta.
- Si el centro baja a 15 o menos, el plazo se detiene mientras siga en ese tramo.

### 7.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Por vencer | NOM035_ALERTA_MESES antes del mes de vencimiento | AEXIS, RH |
| Vence este mes | Primer día del mes de vencimiento | AEXIS, RH; también Dirección si no hay evento abierto |
| Vence hoy | Día exacto | AEXIS, RH, Dirección |
| Vencida | Al terminar el mes de vencimiento sin evaluación cerrada; luego cada mes | AEXIS, RH, Dirección |
| Sin evaluación | Centro nuevo de 16 o más, o centro que pasa de 15 a 16 o más: inmediato; después, al vencer NOM035_DIAS_AJUSTE_TRAMO | AEXIS, RH |
| Requiere evaluación por cambio de tramo | Centro que pasa de 50 a más de 50 (criterio de AEXIS, más estricto que la NOM): inmediato; después, mensual hasta cerrar una evaluación con la Guía III; advertencia al vencer NOM035_DIAS_AJUSTE_TRAMO | AEXIS, RH |
| Centro que baja a 15 o menos | Al confirmarse el tramo | AEXIS, RH |
| Recordatorios a personas | NOM035_RECORDATORIOS, en horario hábil del centro | Invitadas y En proceso |
| Aviso de valoración clínica | En el momento del resultado positivo | NOM035_CONTACTO_CANALIZACION, AEXIS_CORREO_ALERTAS |
| Canalización sin registrar | Cada NOM035_DIAS_CANALIZACION días | Contacto de canalización; AEXIS ve las vencidas |
| Programa no adoptado | Cada NOM035_DIAS_CANALIZACION días | Dirección, RH, AEXIS |
| Acción por vencer o vencida | Antes del término y al vencer | Responsable de la acción y responsable general |
| Evaluación posterior | En NOM035_EVALUACION_POSTERIOR_FECHA | AEXIS |
| Contacto de canalización que es jefe directo de una persona con Guía I positiva | Al generarse el aviso | AEXIS |
| Negativa al aviso | Al registrarse | AEXIS y RH (sin respuestas) |

**Cambio de tramo.** El estado aparece el día del cambio y NOM035_DIAS_AJUSTE_TRAMO corre desde esa fecha. Se cumple con el **cierre de la ventana** de la nueva evaluación, no con el informe. Si durante el plazo el centro vuelve a su tramo anterior, el requerimiento se cancela solo y queda registrado; así una alta o baja de un día no deja un pendiente.

---

## 8. Plan anual de cumplimiento

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-035.

### 8.1 Reglas

1. Entran las filas N035 del centro en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, más la evaluación por cambio de tramo.
2. **No entran:**
   - las canalizaciones y valoraciones (5.5 y 5.6): son inmediatas y tratan datos sensibles;
   - las acciones del programa que van en tiempo, porque tienen sus propias fechas.
3. El cliente elige libremente el mes de regularización.
4. Si el mes elegido rebasa un plazo de la tabla 8.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos.
6. El plan no se imprime en ningún documento ni en EXP-035.

### 8.2 Pendientes y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N035-02 / N035-03 | Centro de 16 o más sin evaluación | La NOM no fija plazo de inicio; la obligación es vigente. Cualquier mes genera la advertencia; NOM035_DIAS_AJUSTE_TRAMO se muestra como referencia interna |
| N035-13 | Evaluación vencida | Vencimiento por mes calendario (7.2) |
| Cambio de tramo a más de 50 | Evaluación con Guía III | Plazo interno NOM035_DIAS_AJUSTE_TRAMO (criterio de AEXIS; la NOM no lo exige) |
| N035-15 | Programa exigido y no adoptado | Vigente desde el informe: cualquier mes genera la advertencia |
| N035-07 | Difusión de resultados pendiente | La NOM no fija plazo; cualquier mes posterior al informe genera la advertencia |
| N035-11 / N035-12 | Informe no emitido o sin contacto de consulta | Vigente desde el cierre |
| N035-01, N035-08, N035-14 | Política, difusión de política y medidas, mecanismo de quejas | Vigentes; los resuelve Axia Compliance |
| N035-16 | DNC vencida | Lo resuelve Axia CYA |

---

## 9. IA (borradores)

Lineamientos completos en «Informe de resultados y programa de intervención», apartado 3.

**Qué redacta:**
- NOM035_CONCLUSIONES (inciso f del informe);
- NOM035_RECOMENDACIONES (inciso g);
- el alcance y la tabla de acciones del programa;
- NOM035_PROGRAMA_RESUMEN.

**Datos que recibe:** solo el reporte en su versión para la Empresa, NOM035_NIVEL_MAX_CENTRO, NOM035_DOMINIOS_ALERTA, los grupos que cumplen el mínimo, PATRON_ACTIVIDAD, NOM035_INFORME_ACTIVIDADES, el catálogo de acciones y el programa anterior con su avance.

**Datos que nunca recibe:** respuestas, fichas individuales, resultados de la Guía I, NOM035_VALORACION, nombres y grupos por debajo del mínimo.

**Selección de acciones del catálogo:**
- siempre, el contenido mínimo del nivel máximo;
- las acciones generales de cada dominio en medio o más;
- las marcadas «la dimensión destaca», solo si su dimensión supera el promedio de las dimensiones de su dominio;
- las «Solo III», nunca en centros de 16 a 50;
- el tercer nivel, como regla general y sin nombres.

**Reglas de salida:**
- no escribe cifras: las pone el sistema;
- fechas como plazos relativos y responsables como funciones;
- sin lenguaje clínico, sin marcas de proveedores ni costos;
- cada acción lleva su fundamento y su carácter (obligatoria o recomendada).

**Trazabilidad:** se guarda el borrador original (NOM035_IA_BORRADOR). AEXIS aprueba todo antes de emitir.

---

## 10. Integraciones

| Con | Qué |
|---|---|
| NOM-030 | El resultado se integra al diagnóstico (7.6) con las variables de la sección 10.1. NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA alimentan su programa. La acción D01 remite el dominio «Condiciones en el ambiente de trabajo» a su diagnóstico y programa |
| NOM-019 | La acción D02 pide a la comisión revisar en su recorrido las condiciones del ambiente de trabajo de las áreas señaladas (4.13, 9.5, 9.12); la comisión no evalúa factores psicosociales. **Recepción (P10):** una CSH_CANALIZACION de tipo «acontecimiento traumático severo» crea una tarea para NOM035_RESPONSABLE, que abre la Guía I individual si la persona está identificada. La comisión conserva solo folio y fecha |
| Axia Compliance | Política (5.1) para la matriz y EXP-035. COMPLIANCE_MEDIO_QUEJAS (8.1 b, 5.7 d). Protocolo de violencia laboral (8.2 g). Lineamiento contra la discriminación (8.2 a 2). Las quejas de violencia que originen exámenes del 5.6 se registran en NOM035_VALORACION con origen «violencia laboral» |
| Axia CYA | Acciones de capacitación y sensibilización del programa (M05, D06, D10, D16, D26, D27). DNC al menos cada dos años (8.2 i 3) |
| Axia RH | PERSONA_CENTRO_HISTORIAL y CENTRO_PLANTILLA_NUM; organigrama y turnos para la segmentación. Destino de acciones: perfiles de puesto, jornada, permisos, contratos. RIT: medidas por no participar, nunca por la negativa al aviso |
| Axia Plataforma | Usuario maestro, AEXIS_MEMBRETE, perfiles, DATOS_SENSIBLES_ACCESO y bitácora inalterable, notificaciones y tareas programadas, correo de dominio neutro, SMS o mensajería, códigos de un solo uso, motor de gráficas imprimibles, motor de IA, plan anual de cumplimiento |

### 10.1 Datos que la NOM-035 entrega a la NOM-030 (C22)

Variables derivadas por centro, con los nombres que ya usa la especificación de la NOM-030 (apartado de factores psicosociales de NOM030-DX). Solo son agregados del centro; la NOM-030 nunca recibe datos individuales ni resultados de la Guía I.

| Variable | Tipo | Regla |
|---|---|---|
| Evento fuente | — | El último evento del centro con Guía II o III en estado «Reporte emitido» o posterior. Antes de que AEXIS emita el reporte, nada pasa a la NOM-030 |
| NOM035_EVALUACION_VIGENTE | Sí / No | Sí si existe evento fuente, NOM035_ESTADO_PERIODICIDAD es Al corriente, Por vencer, Vence este mes o Vence hoy, y NOM035_CONCLUIDAS_NUM ≥ NOM035_GRUPO_MIN. En otro caso, No (incluidos los centros de 15 o menos, que no hacen esta evaluación) |
| NOM035_FECHA_EVALUACION | Fecha | Igual a NOM035_ULTIMA_EVALUACION_FECHA (cierre de la ventana del evento fuente) |
| NOM035_NIVEL | Lista de cinco filas | Nulo o despreciable, Bajo, Medio, Alto, Muy alto, en ese orden |
| NOM035_PROPORCION | Porcentaje por fila, sin decimales; el redondeo se ajusta por mayor residuo para que las cinco filas sumen 100 | Distribución de Cfinal del evento fuente (5.4): personas Concluidas en cada nivel ÷ NOM035_CONCLUIDAS_NUM. Es la misma distribución de NOM035_TABLA_GENERAL |

Si NOM035_EVALUACION_VIGENTE = No, el diagnóstico de la NOM-030 omite el apartado, como ya prevé su especificación.

---

## 11. Privacidad y accesos

Matriz completa: «Matriz de permisos por perfil». La configuración general de perfiles de la familia la define Axia Plataforma («Usuarios y perfiles»); esta matriz es el insumo de la NOM-035.

**Reglas fijas** (no ajustables por configuración):
- Respuestas, fichas individuales, el reporte con todos los grupos, la bitácora de envíos y el registro de accesos son solo de AEXIS. Salen a otra persona solo por la bitácora.
- La Empresa ve estados de las personas, nunca respuestas.
- Las jefaturas no ven quién falta por contestar. Ven el reporte solo de su área, y solo si cumple el mínimo.
- Resultado de la Guía I, canalización y NOM035_VALORACION: solo AEXIS y el contacto de canalización.
- **NOM035_BITACORA_ACCESOS:** quién abrió o descargó, con qué perfil, qué dato y cuándo. Cubre fichas, reporte completo, canalizaciones y valoraciones. Es inalterable.
- Datos sensibles a DATOS_SENSIBLES_ACCESO: respuestas, ficha individual, resultado de la Guía I y NOM035_VALORACION.

**Perfiles:**
- AEXIS: administración y responsable asignado;
- de la Empresa: Recursos Humanos, Dirección, Jefatura, Contacto de canalización, Responsable de acción, Validador de salud;
- Persona Trabajadora;
- una persona puede tener varios perfiles (NOM035_PERFILES).

---

## 12. Textos

Se programan **literalmente** desde los documentos aprobados, sin corregir la redacción:

| Textos | Fuente |
|---|---|
| Aviso de privacidad de la evaluación, casilla, «Antes de comenzar», constancias de aceptación y de negativa | «Aviso de privacidad para la evaluación…» |
| Constancia de plantilla, formulario de actualización y aviso breve | «Carga de plantilla, constancia y actualización de datos», apartados 4, 5 y 7 |
| Ítems, instrucciones de bloque, opciones y puntajes de las Guías I, II y III; cortes | Hoja «Catálogo de ítems», pestañas «Ítems» y «Cortes» |
| Ficha de la Guía V (campos y opciones) | «Ficha de la Guía V y reglas de calificación», apartado 1 |
| T1 a T12 | «Flujo de la evaluación y textos del sistema», apartado 8 |
| Versión para las personas trabajadoras | «Ficha individual, reporte del centro y versión para el personal», apartado 3 |
| Informe 7.7 | «Informe de resultados y programa de intervención», apartado 1 |
| Acciones del programa | Hoja «Catálogo de acciones por dominio» |

Para el repositorio: el Cerebro exporta esos documentos y hojas como anexos de textos de esta especificación.

---

## 13. Documentos

### 13.1 Catálogo

| Clave | Documento | Se genera | Membrete | A nombre de |
|---|---|---|---|---|
| NOM035-AV | Aviso de privacidad de la evaluación | Por versión (NOM035_AVISO_VERSION) | No | La Empresa (responsable); AEXIS como encargada, sin nombrarla |
| NOM035-CA / NOM035-CN | Constancia de aceptación / de negativa | Por persona | No | Sistema |
| NOM035-CP | Constancia de plantilla | Por centro y evento | No | La Empresa |
| NOM035-AB | Aviso breve de actualización | Modalidad 2 sin aviso propio | No | La Empresa |
| NOM035-ST | Constancia del sorteo | Muestra | No | Sistema |
| NOM035-CC | Constancia de cierre | Cierre | No | Sistema |
| NOM035-FI | Ficha individual | A demanda de AEXIS | **AEXIS_MEMBRETE** | AEXIS |
| NOM035-RC | Reporte del centro (versiones AEXIS y Empresa) | Tras la calificación | **AEXIS_MEMBRETE** | AEXIS |
| NOM035-IN | Informe 7.7 (anexo: niveles 1 a 3) | Tras el reporte; centros de 16 o más | **AEXIS_MEMBRETE** | AEXIS (firma el responsable) |
| NOM035-PR | Programa 8.4 o «Acciones recomendadas» | Tras el informe | No | La Empresa (firma la Dirección) |
| NOM035-VP | Versión para el personal | Tras el programa o sin programa | No | La Empresa |
| T1 a T12 | Mensajes | Según el flujo | No | NOM035_REMITENTE |
| EXP-035 | Expediente de inspección | A petición | No | Sistema |

- Cada documento guarda NOM035_DOC_VERSION y, si lleva membrete, NOM035_MEMBRETE_VERSION. Un membrete nuevo no cambia los documentos ya emitidos.
- **Conservación:** 5 años desde la conclusión de cada evaluación. El sistema no borra en automático: marca «Conservación cumplida».

### 13.2 Orden de EXP-035

1. Política de prevención (de Axia Compliance), si existe.
2. Constancia de plantilla.
3. Relación de invitaciones y recordatorios por persona (NOM035_INVITACION_FECHAS), sin respuestas.
4. Constancia de cierre.
5. Informe 7.7 con su anexo.
6. Programa adoptado, avance de cada acción y evidencias.
7. Registro de difusión (NOM035_DIFUSION) y versión para el personal.
8. Guía I: solo el número de canalizaciones registradas.

**Nunca se incluyen:** respuestas, fichas, el reporte completo ni el registro del 5.8 c). Ese registro se muestra en consulta al inspector.

---

## 14. Matriz de obligaciones (carga inicial)

| Fila | Numeral | Obligación | Aplica | Evidencia que da «Cumple» |
|---|---|---|---|---|
| N035-01 | 5.1 | Política de prevención | Todos | Política vigente en Axia Compliance |
| N035-02 | 5.2, 7.1 a, 7.2 | Identificación y análisis | 16-50 | Evaluación cerrada con Guía II dentro de la periodicidad |
| N035-03 | 5.3, 7.1 b, 7.2, 7.3 | Identificación, análisis y evaluación del entorno | >50 | Evaluación cerrada con Guía III dentro de la periodicidad |
| N035-04 | 5.4, 8.1, 8.2 | Medidas de prevención y control | Todos | Acciones del capítulo 8 registradas; con programa exigido, programa adoptado y al corriente |
| N035-05 | 5.5 | Identificación de acontecimientos traumáticos severos y canalización | Todos | Guía I aplicada en el último evento y canalizaciones registradas dentro de NOM035_DIAS_CANALIZACION |
| N035-06 | 5.6 | Exámenes y evaluaciones cuando proceda | Todos (cuando ocurra) | NOM035_VALORACION registrada |
| N035-07 | 5.7 e, f | Difusión de resultados y de posibles alteraciones a la salud | 16 o más | Versión para el personal con difusión y evidencia |
| N035-08 | 5.7 a a d | Difusión de política, medidas y mecanismos | Todos | Difusión registrada (Axia Compliance y programa) |
| N035-09 | 5.8 | Registros a), b) y c) | a y b: 16 o más; c: todos | Vista de registros del 5.8 completa |
| N035-10 | 7.6 | Integración al diagnóstico de la NOM-030 | 16 o más | Resultado vinculado al diagnóstico vigente |
| N035-11 | 7.7 | Informe | 16 o más | Informe emitido y firmado |
| N035-12 | 7.8 | Resultado disponible para consulta | 16 o más | Informe emitido y NOM035_CONTACTO_CONSULTA configurado |
| N035-13 | 7.9 | Periodicidad | 16 o más | NOM035_ESTADO_PERIODICIDAD al corriente, por vencer, vence este mes o vence hoy |
| N035-14 | 8.1 b | Mecanismo de quejas | Todos | COMPLIANCE_MEDIO_QUEJAS vigente |
| N035-15 | 8.3, 8.4 | Programa cuando el resultado lo exige | 16 o más, si procede | Programa adoptado por la Dirección y al corriente |
| N035-16 | 8.2 i 3 | Detección de necesidades de capacitación al menos cada dos años | Todos | DNC vigente en Axia CYA |

---

## 15. Diccionario de variables

### 15.1 Reutilizadas (Axia RH y base común)

PATRON_RAZON_SOCIAL, PATRON_NOMBRE_COMERCIAL, PATRON_DOMICILIO, PATRON_ACTIVIDAD, AVISO_CORREO_DATOS, AVISO_URL, CLIENTE_AVISO_PROPIO, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, CLASIFICACION, PUESTO_TIPO_NOM035, JORNADA_TIPO, TRAB_NOMBRE, TRAB_CURP, TRAB_NSS, TRAB_SEXO, TRAB_EDAD, TRAB_EMAIL, TRAB_TELEFONO, TRAB_DOMICILIO, TRAB_ESTADO_CIVIL, TRAB_ESCOLARIDAD, TRAB_EXPERIENCIA_LABORAL, FECHA_INICIO, TIPO_RELACION, CT_DOMICILIO (solo adscripción), SINDICALIZADO, RESPONSABLES_NOMS.

### 15.2 De otras líneas

COMPLIANCE_MEDIO_QUEJAS (provisional), política de prevención (Axia Compliance), CSH_CANALIZACION (NOM-019), programa y diagnóstico de la NOM-030, MATRIZ_OBLIGACIONES, DATOS_SENSIBLES_ACCESO, AEXIS_MEMBRETE (plataforma).

### 15.3 Del módulo

Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Configuración NOMs | NOM035_RESPONSABLE, NOM035_RESPONSABLE_CEDULA, NOM035_CANALIZACION_DESTINO, NOM035_CONTACTO_CANALIZACION, NOM035_DIAS_CANALIZACION, NOM035_GRUPO_MIN, NOM035_PERIODO_MESES, NOM035_ALERTA_MESES, NOM035_DIAS_AJUSTE_TRAMO, NOM035_CONTACTO_CONSULTA, NOM035_FIRMANTE_PROGRAMA, NOM035_PERFILES, NOM035_ACCESO_DIAS, CARGA_MAPEO_NOMINA, CARGA_CLAVE_UBICACION | Esta especificación, 7.1; Matriz de permisos; Carga |
| Carga y evento | NOM035_FECHA_CORTE, NOM035_VENTANA_INICIO, NOM035_VENTANA_FIN, NOM035_MODALIDAD, NOM035_ORIGEN_DATOS, NOM035_FUENTE_CARGA, NOM035_CARGA_CONTROL, NOM035_CEDULA_PERIODO, NOM035_PLANTILLA_CONFIRMADA, PLANTILLA_CONFIRMA_NOMBRE, PLANTILLA_CONFIRMA_CARGO, PLANTILLA_CONFIRMA_FECHA_HORA, NOM035_ACTUALIZACION_ACTIVA, ACTUALIZACION_AVISO_FECHA_HORA, NOM035_GUIAS, NOM035_CANALES, NOM035_INDICACIONES_APLICACION, NOM035_RECORDATORIOS, NOM035_FOLIO_EVENTO | Carga; Flujo |
| Acceso y aplicación | NOM035_CODIGO_ACCESO, NOM035_ENLACE, NOM035_ENLACE_ACTUALIZACION, NOM035_ACCESO_VENCE, NOM035_URL_ACCESO, NOM035_CONTACTO_DUDAS, NOM035_REMITENTE, NOM035_AVISO_VERSION, NOM035_AVISO_ACEPTADO, NOM035_AVISO_FECHA_HORA, NOM035_INVITACION_FECHAS, NOM035_ESTADO, NOM035_ENVIO_FECHA_HORA, NOM035_FOLIO, NOM035_SELECCIONADO, NOM035_JUSTIFICACION, NOM035_ASISTIDA, NOM035_APLICACION_TIPO, NOM035_GUIA1_MOTIVO | Aviso; Flujo |
| Muestra y cierre | NOM035_MUESTRA_N, NOM035_MUESTRA_CUOTAS, NOM035_SORTEO, NOM035_SUSTITUCIONES, NOM035_PRORROGAS, NOM035_RESUMEN_AVANCE, NOM035_RESUMEN_CIERRE, NOM035_CIERRE_FECHA_HORA, NOM035_UNIVERSO_NUM, NOM035_CONCLUIDAS_NUM | Flujo; Salidas |
| Calificación y Guía I | NOM035_TRAMO, NOM035_GUIA1_RESULTADO, NOM035_GUIA1_FECHA_AVISO, NOM035_CANALIZADO, NOM035_VALORACION, NOM035_CDOM, NOM035_CCAT, NOM035_CFINAL, NOM035_NIVEL_MAX_CENTRO, NOM035_DOMINIOS_ALERTA, NOM035_HONORARIOS_ALERTA | Calificación; Flujo; Alerta y registros |
| Reporte y salidas | NOM035_HALLAZGOS, NOM035_DIMENSIONES_PCT, NOM035_PREGUNTAS_CRITICAS, NOM035_MAPA_GRUPOS, NOM035_FOCOS, NOM035_COMPARATIVO, NOM035_VISTA_EMPRESA, NOM035_TABLA_GENERAL, NOM035_TABLA_CATEGORIAS, NOM035_DOC_VERSION, NOM035_MEMBRETE_VERSION, NOM035_ENVIOS, NOM035_ENVIO_DESTINATARIOS, NOM035_DIFUSION, NOM035_DIFUSION_FECHA | Salidas |
| Informe y programa | NOM035_INFORME_ACTIVIDADES, NOM035_INFORME_RESULTADOS, NOM035_INFORME_FECHA, NOM035_CONCLUSIONES, NOM035_RECOMENDACIONES, NOM035_PROGRAMA_TIPO, NOM035_PROGRAMA_ALCANCE, NOM035_PROGRAMA_ACCIONES, NOM035_PROGRAMA_ADOPCION, NOM035_PROGRAMA_VALIDADOR, NOM035_PROGRAMA_RESUMEN, NOM035_PROGRAMA_VIGENTE, NOM035_PROGRAMA_FECHA, NOM035_EVALUACION_POSTERIOR_FECHA, NOM035_IA_BORRADOR | Informe y programa |
| Entregadas a la NOM-030 (derivadas) | NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL, NOM035_PROPORCION | Esta especificación, 10.1 |
| Periodicidad, registros y accesos | NOM035_ULTIMA_EVALUACION_MES, NOM035_ULTIMA_EVALUACION_FECHA, NOM035_PROXIMA_EVALUACION_MES, NOM035_ESTADO_PERIODICIDAD, NOM035_REGISTROS_58, NOM035_BITACORA_ACCESOS, NOM035_EXPEDIENTE_INSPECCION | Alerta y registros; Matriz de permisos |
| Plataforma | AEXIS_MEMBRETE, AEXIS_CORREO_ALERTAS, NOM035_UMBRAL_COBERTURA, NOM035_CATALOGO_ACCIONES, NOM035_NUMERALES_PERMITIDOS, catálogo de ítems y cortes | Salidas; Informe y programa |

### 15.4 Eliminadas (no programar)

- NOM035_CONSERVACION_ANOS: conservación fija de 5 años.
- NOM035_PLANTILLA_TOTAL: sustituida por CENTRO_PLANTILLA_NUM.
- CENTRO_TRABAJO_NOMBRE y CENTRO_TRABAJO_DOMICILIO: sustituidas por CENTRO_NOMBRE y CENTRO_DOMICILIO.
- Uso de NOM030_DIAS_AJUSTE_TRAMO en la NOM-035: sustituido por NOM035_DIAS_AJUSTE_TRAMO (C18).

---

## 16. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia Plataforma | Usuario maestro; AEXIS_MEMBRETE; perfiles; DATOS_SENSIBLES_ACCESO y bitácora inalterable; tareas programadas diarias y mensuales; correo de dominio neutro, SMS o mensajería; códigos de un solo uso; motor de gráficas imprimibles; motor de IA con lista cerrada; plan anual de cumplimiento | Códigos, correo y perfiles: sí. Los demás no (sin membrete, las salidas de AEXIS van en hoja blanca con aviso; sin IA, AEXIS redacta a mano) |
| Axia Compliance | COMPLIANCE_MEDIO_QUEJAS; política de prevención (5.1) | No (sin ellos, el bloque de quejas de la versión para el personal no se imprime y N035-01 y N035-14 quedan «Por determinar») |
| NOM-019 | Envío de CSH_CANALIZACION de tipo «acontecimiento traumático severo» | No |
| NOM-030 | Recepción de las variables de 10.1 (C22), de NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA; acción D01 | No |
| Axia CYA | Recepción de acciones de capacitación; DNC | No |
| Axia RH | PERSONA_CENTRO_HISTORIAL con lugar de prestación; eventos de baja y cambio de centro | Sí para la modalidad 1 |
| Contrato AEXIS–cliente | Encargo de datos, respaldo, confidencialidad, devolución; membrete; uso de IA; evaluación exigida por cambio de tramo a más de 50; acceso a la información durante la conservación | No para programar |

---

## 17. Pendientes que no bloquean

1. **Actividad del centro.** Si un centro tiene una actividad distinta de la empresa, se valorará pedir CENTRO_ACTIVIDAD a Axia RH para el inciso a) del informe. Hoy se usa PATRON_ACTIVIDAD.
2. **Verificaciones de la LFPDPPP sin cita de artículo en los textos:**
   - excepciones para comunicar datos a la institución de canalización y a la autoridad;
   - alcance del art. 9 frente al 8;
   - artículos del derecho de acceso y del deber de seguridad.
   Ningún texto programado cita esos artículos.
3. **Nombre canónico del medio de quejas** (Axia Compliance).

---

## 18. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de 12 personas | NOM035_TRAMO = ≤15; el evento solo aplica la Guía I; no hay informe ni programa; N035-13 «No aplica» |
| 2 | Centro de 30 personas; una sin correo ni celular y sin hoja impresa marcada | No se puede abrir la ventana hasta asignarle hoja impresa |
| 3 | Centro de 100 personas (57 H y 43 M) con muestra | n = 80; cuotas 46 y 35 (suma 81); constancia del sorteo con semilla |
| 4 | Persona no seleccionada en la muestra | Contesta solo la Guía I |
| 5 | Intento de enviar con una pregunta sin contestar | Bloqueado |
| 6 | Guía I: un «Sí» en la sección I y un «Sí» en la sección II | Requiere valoración; T9 en el momento, sin respuestas; pantalla final igual que las demás |
| 7 | Guía I: un «Sí» en la sección I, dos en la III y uno en la IV | No requiere valoración |
| 8 | Negativa al aviso | Constancia y alerta; ninguna guía; puede aceptar después mientras la ventana siga abierta |
| 9 | Centro de 20 personas: 15 concluidas al cierre (75 %) | Aviso a AEXIS antes de calificar (umbral de 80) |
| 10 | Centro de más de 50 aplicado a todo el personal, con concluidas por debajo del n | Aviso a AEXIS; el informe lo declara |
| 11 | Muestra con un estrato que no llega a su cuota | No se cierra como «muestra completa»; se ofrecen prórroga, sorteo complementario o «muestra incompleta» con motivo |
| 12 | Grupo con 4 respuestas y NOM035_GRUPO_MIN = 5 | Oculto en la versión para la Empresa; se oculta también el siguiente más chico o se agrupan en «Otros» |
| 13 | Una persona con Cfinal medio | Programa obligatorio con M01, M02 y M03; alcance por área si el grupo cumple el mínimo |
| 14 | Ningún Cfinal medio y dominio «Violencia» en medio | Documento «Acciones recomendadas» con D27 a D29 marcadas como recomendadas |
| 15 | Nivel máximo «muy alto» sin M06 en el borrador | La validación lo regresa |
| 16 | Borrador de la IA con un nombre de la plantilla | La validación lo regresa |
| 17 | Evaluación cerrada el 05/01/2026 | Avisos en octubre y diciembre de 2027 y el 01/01/2028; «vence hoy» el 05/01/2028; vencida desde el 01/02/2028, con aviso mensual |
| 18 | Centro que pasa de 48 a 52 personas | Estado «Requiere evaluación por cambio de tramo»; aviso mensual; entra al plan anual con advertencia contra NOM035_DIAS_AJUSTE_TRAMO |
| 19 | Una jefatura busca la lista de pendientes; su área tiene 4 respuestas | No hay lista; no ve resultados de su área |
| 20 | Generar EXP-035 | Sin respuestas, fichas ni registro del 5.8 c); solo el número de canalizaciones |
| 21 | AEXIS sube un membrete nuevo | Los documentos ya emitidos conservan la versión anterior |
| 22 | Canalización de la comisión de tipo «acontecimiento traumático severo» | Tarea al responsable de la NOM-035; Guía I individual con T11 |
| 23 | Persona que contesta fuera de su horario | Se registra la fecha y hora; no se bloquea |
| 24 | Contacto de canalización que es jefe directo de una persona con Guía I positiva | Aviso a AEXIS para valorar otro contacto |
| 25 | Dirección pide la ficha de una persona | Solo AEXIS puede enviarla por la bitácora; queda en NOM035_BITACORA_ACCESOS |
| 26 | Evaluación de 40 personas cerrada y calificada, con el reporte aún sin emitir | NOM035_EVALUACION_VIGENTE = No; al emitir el reporte pasa a Sí y la NOM-030 recibe la fecha y la distribución de Cfinal en porcentajes |
| 27 | Centro de 16 personas con 4 Concluidas y NOM035_GRUPO_MIN = 5 | NOM035_EVALUACION_VIGENTE = No; el diagnóstico de la NOM-030 omite el apartado |
| 28 | Centro que regresa de 52 a 49 personas dentro de NOM035_DIAS_AJUSTE_TRAMO | El requerimiento por cambio de tramo se cancela solo y queda registrado |
