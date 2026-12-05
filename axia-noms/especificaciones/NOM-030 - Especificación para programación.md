# AXIA NOMs — MÓDULO NOM-030: SERVICIOS PREVENTIVOS DE SEGURIDAD Y SALUD EN EL TRABAJO

**Especificación para programación v1.1** · 04/12/2026 · Conversación NOM-030 · Aprobada por el usuario el 04/12/2026 (provisional hasta la revisión final de la línea), con los ajustes del cotejo de las disposiciones de bipedestación

Estado: modelo aprobado por el usuario el 02/12/2026, provisional hasta la revisión final de la línea. Incluye el encargo del mapa de Axia NOMs del 02/12/2026 para la NOM-030:
- TRAMO030 y TRAMO504 con el conteo de Axia RH;
- códigos de firma NOM030-D1 a D3;
- C15 (membrete) y C16 (mes calendario);
- plazo propio de ajuste de tramo;
- plan anual de cumplimiento;
- sin AUTORIDAD_INSPECCION;
- origen «Comisión» en las acciones y CSH_* desde CSH_INTEGRANTES.

Este módulo contiene además los componentes **transversales** de la línea: la matriz de obligaciones y el motor de aplicabilidad (registro, sección 2). Las demás NOMs los usan.

Fuente normativa (cotejada literalmente):
- NOM-030-STPS-2009 (DOF 22/12/2009);
- RFSST (DOF 13/11/2014, sin reformas), arts. 3, fr. XXIX y XXX; 7, fr. I, II, III, V, XIII, XV y XX; 8, fr. III; 9; 45, fr. IV; 48; 49 y 50;
- LFT (última reforma DOF 14/05/2026), arts. 14, 475 Bis, 504, 505 y 506;
- NOM-004-SSA3-2012, 5.4.

Documentos de diseño (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-030 - Diagnóstico y diseño» (diagnóstico por numeral, matriz, motor, AEXIS como responsable, C5);
- «NOM-030 - Modelos de designación del responsable» (D-1, D-2, D-3);
- «NOM-030 - Modelo de diagnóstico» (DX);
- «NOM-030 - Modelo de programa» (PR);
- «NOM-030 - Modelos de respuesta inmediata, informe y comunicación» (RI, IA, CO-2);
- «Corte - Módulo NOM-030».

Versión anterior: v1.0 (02/12/2026), aprobada y registrada en el repositorio.

**Cambios de la v1.1 (04/12/2026, encargo del mapa del 03/12/2026: disposiciones de bipedestación, DOF 03/12/2026, vigor 03/03/2027):**

| Sección | Cambio |
|---|---|
| 1 | Nuevo cálculo BIPEDESTACION_CENTRO |
| 3.1 y 5.2 | Con BIPEDESTACION_CENTRO = Sí, NOM030_DIAG_COMPLETO queda fijo en Sí: así el aspecto de trabajo de pie se imprime en el apartado 3 del DX, sin cambiar el texto del modelo |
| 3.5 y 3.7 | Precarga del aspecto de trabajo de pie en el DX y de su acción en el PR |
| 5.3 | La acción de trabajo de pie no se elimina mientras exista el aspecto |
| 8 | Integración con la ficha de trabajo de pie: punto 1 (aspecto y acción en DX y PR firmados) y punto 4 (destino de la canalización médica según la modalidad de medicina del trabajo) |
| 12.3 | Revalidación por cambio de BIPEDESTACION_CENTRO |
| 13 y 14 | Variables nuevas: BIPEDESTACION_CENTRO, NOM030_BIPEDESTACION_DX_PR y NOM030_DESTINO_CANALIZACION. Dependencia de la ficha de trabajo de pie. La NOM-035 ya expone los agregados con los nombres de la NOM-030 (C22, resuelta) |
| 6.1 | Se anota C23: todo plazo en días se cuenta en días naturales |
| 17 | Casos 23 a 26 |

Los textos de los modelos no cambian.

**Cotejo de las disposiciones de bipedestación (04/12/2026, DOF del 03/12/2026, PDF entregado por el usuario).**
- **Quinta, fr. IV.** Las medidas deben asentarse en el reglamento interior de trabajo y considerarse «en el diagnóstico, el programa y las medidas de seguridad e higiene» de la NOM-030. Es el fundamento del aspecto y de la acción.
- **Quinta, fr. VI.** Ordena considerar las características de los puestos: espacios, tipo de piso, tiempo de pie y tipo de calzado. Pasan a ser campos del aspecto del DX (3.5).
- **Cuarta, fr. IV.** Define los factores de riesgo (tiempo, postura, movilidad, descansos, superficie y puesto).
- **Lo que la NOM-030 solo cita:** la Quinta, fr. IX a XI (informar, señalizar, canalizar) y la Sexta, inciso c) (reporte de fallas de asientos por la comisión). Los diseña la ficha.
- **Vigor:** a los 90 días de la publicación (03/03/2027); abroga las disposiciones del 17/07/2025.
- **No cotejado aquí:** el Anexo Único (en el PDF es una imagen sin texto). Lo resuelve la conversación de la ficha, porque define si el centro es sujeto obligado (Quinta, fr. I).

---

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral va en el código ni en los textos.
  - Viven en la tabla de plazos con vigencia (6.1) y en UMBRALES_NOM (umbrales de 100 y 300).
  - Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, con vista previa y «Descargar todos».
- **Marca (C15):**
  - Solo IA lleva membrete de AEXIS (AEXIS_MEMBRETE), y solo cuando el responsable del centro es AEXIS.
  - Ningún otro documento del módulo lleva marca AEXIS ni Axia.
  - En las designaciones, AEXIS aparece solo con los datos que exige la NOM.
- **Unidad de cumplimiento:** el centro de trabajo, incluidas las instalaciones del catálogo de clientes REPSE donde la Empresa presta servicios.
- **Configuración propia de la línea:** «configuración NOMs», por empresa y por centro.
- **Clientes sin Axia RH (modalidad 2):** las personas y los centros vienen de la carga de plantilla, con los mismos nombres de variable.

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Catálogo de responsables | Empresa | RESPONSABLES_NOMS (común a todas las NOMs) |
| Configuración NOM-030 | Centro | Modalidad, responsables, alcance del diagnóstico, medicina del trabajo, puestos de RI, PASST/SAST, contratistas |
| Perfil del centro | Centro | PERFIL_SST_CENTRO: respuestas del motor de aplicabilidad (sección 12) |
| Matriz | Plataforma y centro | MATRIZ_OBLIGACIONES (catálogo con vigencia) e instancia por centro con estado y evidencia (sección 11) |
| Designación | Centro | NOM030_DESIGNACION: documento D-1, D-2 o D-3 |
| Diagnóstico | Centro | NOM030_DIAGNOSTICO, versionado, con filas DX_*, AG_* y PC_* y la visita (NOM030_VISITA) |
| Programa | Centro | NOM030_PROGRAMA, versionado, con filas ACC_*, SAL_*, EM_* y PROC_* |
| Seguimiento | Acción | NOM030_SEGUIMIENTO: avance y evidencia por acción |
| Respuesta inmediata | Centro | NOM030_RI (documento) y NOM030_RIESGO_GRAVE (eventos) |
| Informe | Centro | NOM030_INFORME |
| Comunicación | Documento y persona | Acuses de la comisión (dentro de DX y PR) y acuses CO-2 |

**Cálculos de sistema:**
- **TRAMO030**, por centro: «<100» o «≥100».
  - Sale de CENTRO_PLANTILLA_NUM: relaciones vigentes a la fecha de corte, con las suspendidas incluidas, por lugar de prestación titular (PERSONA_CENTRO_HISTORIAL). El umbral se lee de UMBRALES_NOM.
  - Se recalcula con cada evento de alta, baja o cambio de centro.
  - Criterio confirmado para la NOM-030 (02/12/2026): contar a las suspendidas es la lectura conservadora, porque mantienen la relación de trabajo con el centro.
- **TRAMO504**, por empresa: «≤100», «101-300» o «>300».
  - Sale de PLANTILLA_NUM, con el mismo criterio y los umbrales de UMBRALES_NOM (LFT 504, «a su servicio»; decisión del 17/11/2026).
- **BIPEDESTACION_CENTRO**, por centro (v1.1): «Sí», «No» o «Por determinar».
  - «Sí» si alguna persona con relación vigente y lugar de prestación titular en el centro ocupa un puesto con PUESTO_BIPEDESTACION distinto de «No» (organigrama de Axia RH).
  - «Por determinar» si algún puesto del centro no tiene ese dato (modalidad 2 o puesto sin capturar); la visita de confirmación lo resuelve.
  - Se recalcula con cada evento de alta, baja o cambio de centro y con cada cambio del organigrama.
  - Es un cálculo con datos de Axia RH, no una variable de captura.

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| NOM030_DESIGNACION | RH o AEXIS | Alta del centro; baja o cambio de centro del titular, suplente o enlace; fin del contrato del externo; cambio de modalidad; paso a ≥100 con modalidad Patrón | D-1, D-2 o D-3 | Sección 9.3 |
| NOM030_CUESTIONARIO | RH, AEXIS o el sistema (autodiagnóstico) | Alta del centro; revisión anual; evento del motor (12.3) | Sin documento; forma PERFIL_SST_CENTRO | — |
| NOM030_DIAGNOSTICO | Responsable | Primera vez; revisión anual; «Por revisar» por evento | DX | Responsable y representante; acuses de la comisión |
| NOM030_VISITA | Responsable (AEXIS) | Antes de firmar cada diagnóstico; puede coincidir con un recorrido ordinario de la comisión (NOM-019, P12) | Sin documento propio; sus datos se imprimen en DX | — |
| NOM030_PROGRAMA | Responsable | Diagnóstico confirmado y firmado; vencimiento anual; «Por actualizar» | PR | Responsable y representante; acuses de la comisión |
| NOM030_SEGUIMIENTO | Responsable de ejecución o responsable | Avance de una acción | Sin documento; alimenta IA | — |
| NOM030_RI | Responsable | Alta del centro; cambio de puestos; revisión anual (BP) | RI | Responsable y representante |
| NOM030_RIESGO_GRAVE | Cualquier usuario del centro; reporte por QR de la NOM-019 | Detección de un riesgo grave e inminente | Sin documento; alimenta DX, PR e IA | — |
| NOM030_INFORME | Sistema | Vencimiento de la periodicidad del informe | IA | Responsable y representante |
| NOM030_COMUNICACION | Sistema | Firma de DX o PR; alta de persona en el centro; nueva versión de RI o PR | Acuses de la comisión (bloque en DX y PR); CO-2 | Acuse |

---

## 3. Pantallas

### 3.1 Configuración NOM-030 (centro)

- TRAMO030 y TRAMO504 calculados, sin edición.
- **NOM030_MODALIDAD:**
  - Patrón (solo con TRAMO030 = <100) / Interno / Externo / Mixto.
  - Si se elige un responsable de tipo AEXIS, el sistema propone Mixto.
- **NOM030_RESPONSABLE:**
  - selección de RESPONSABLES_NOMS: titular y suplente;
  - en Mixto, además el enlace interno (persona del alta).
- NOM030_CONTRATO_FECHA (Externo o Mixto) y NOM030_APOYO_EXTERNO (Patrón).
- NOM030_DIAGNOSTICO_ALCANCE (Integral / Por área, con tabla de áreas) y NOM030_DIAG_COMPLETO (solo con <100; Sí por omisión; fijo en Sí y sin edición cuando BIPEDESTACION_CENTRO = Sí).
- **CENTRO_MEDICINA_MODALIDAD:**
  - Interna (personal propio / proveedor privado contratado) o Externa (institución pública de seguridad social).
  - Con proveedor privado: razón social, médico responsable y contrato.
- NOM030_RI_PUESTOS_AUTORIZADOS y NOM030_RI_PUESTOS_AVISO (puestos del organigrama).
- CENTRO_PASST_SAST, CENTRO_RECIBE_CONTRATISTAS y CO2_CONSULTA.

### 3.2 Configuración NOM-030 (empresa)

- RESPONSABLES_NOMS (alta de responsables con evidencias de capacitación).
- Plazos internos, sin valor legal, editables por AEXIS o RH: NOM030_ALERTA_DIAS (30 por omisión), NOM030_DIAS_AJUSTE_TRAMO y NOM030_DIAS_COMUNICACION.

### 3.3 Cuestionario de aplicabilidad (centro)

- Bloques de CUESTIONARIO_APLICABILIDAD (sección 12), con respuestas Sí / No / No sé y evidencia opcional por respuesta.
- **Precarga:** lo que el sistema ya sabe (conteo, turnos, atributos de puesto, teletrabajo, REPSE) se muestra precargado y no se pregunta.
- Si el centro viene del autodiagnóstico, sus respuestas se precargan marcadas «Del autodiagnóstico, por confirmar en la visita» (R13).

### 3.4 Matriz del centro

Tabla de las filas activas, con:
- NOM, numeral, tipo, estado, evidencia, vencimiento y responsable;
- mes de regularización del plan anual (sección 7), si la fila no cumple.

Además:
- Las filas inactivas se ven con su motivo («No aplica: …»).
- Filtros por NOM, estado y tipo.

### 3.5 Diagnóstico

1. **Captura de la Empresa:** condiciones (DX), agentes (AG) y peligros circundantes (PC), con fotografías.
   - Precarga de los hallazgos de las actas de recorrido de la comisión (origen «Recorrido de la comisión»).
   - Precarga de los estudios de terceros (grupo C).
   - Los peligros circundantes se eligen de CATALOGO_PELIGROS_EXTERNOS.
   - **Trabajo de pie (v1.1).** Con BIPEDESTACION_CENTRO = Sí, el sistema crea una fila DX con origen «Puestos de pie (Axia RH)»:
     - área: las áreas de esos puestos;
     - elemento: Proceso;
     - condición: «Puestos que se desempeñan de pie:», seguida de la lista de puestos con su tipo (estática o dinámica) y si tienen asiento en el puesto (PUESTO_ASIENTO_EN_PUESTO);
     - por puesto, los factores de la Quinta, fr. VI (campos BIP_* del evento del diagnóstico): BIP_TIEMPO_PIE (tiempo que permanecen de pie en la jornada), BIP_PISO (tipo de piso o superficie), BIP_ESPACIO (espacio del puesto) y BIP_CALZADO (tipo de calzado). Los captura la Empresa y se confirman en la visita. Cuando el módulo NOM-017 exista y el puesto tenga calzado asignado como EPP, BIP_CALZADO se precarga con ese dato (editable), sin captura doble;
     - las características físicas de cada persona (también de la fr. VI) **no** se registran en el DX: son datos personales y se atienden con los exámenes médicos (LFT 423, fr. VIII; Sexta, inciso d) y la canalización (Quinta, fr. XI), sin datos de salud en este módulo;
     - riesgo sugerido: «Fatiga y molestias musculoesqueléticas y circulatorias por trabajo de pie prolongado»;
     - prioridad: Media.
     El responsable puede editar la redacción, la prioridad y la evidencia, pero no eliminar la fila mientras BIPEDESTACION_CENTRO = Sí. La lista de puestos se actualiza sola en cada versión.
2. **Requisitos:** se generan de la instancia de la matriz (REQ_* y NA_*). No se capturan.
3. **NOM-035:** se agregan sus resultados agregados si hay evaluación vigente y el grupo alcanza NOM035_GRUPO_MIN.
4. **Estado Preliminar:** se puede imprimir con la leyenda, pero no se firma.
5. **Visita de confirmación (3.6):** el responsable confirma o ajusta cada fila. Cada diferencia con lo declarado crea una fila con origen «Visita de confirmación».
6. **Prioridad** por fila (Alta / Media / Baja) y numeración DX-n.
7. **Firma**, envío a la comisión para acuse y tarea de programa.

### 3.6 Visita de confirmación (móvil, con modo sin conexión)

- Se programa en el calendario común. Si coincide con un recorrido ordinario de la comisión (P12), se liga a él (NOM030_VISITA_RECORRIDO) y AEXIS asiste como asesor, sin voto.
- **Lista por área:**
  - filas declaradas por la Empresa;
  - respuestas «No sé» del cuestionario;
  - requisitos «Por determinar»;
  - aspectos del diagnóstico anterior.
- **Por punto:** Confirmado / Diferente (con descripción y fotografía) / No se pudo verificar.
- Las fotografías se toman en la aplicación y no se guardan en la galería. Aviso de no fotografiar rostros.
- **Cierre:** fecha, áreas recorridas, personas de AEXIS y del centro que participaron.

### 3.7 Programa

**Editor con tres pestañas:**
- Acciones preventivas y correctivas (ACC_*);
- Salud y adicciones (SAL_*);
- Emergencias (EM_*).

**Precargas:**
- una acción sugerida por cada fila DX, cada requisito distinto de «Cumple» y cada «Por determinar»;
- medidas aceptadas de la comisión, con origen «Comisión»;
- acciones vigentes de ACCIONES_AUTORIDAD_SALUD;
- acciones de emergencia del módulo NOM-002 y de los PC_*;
- ajustes aceptados del último informe, con origen «Informe anual»;
- **trabajo de pie (v1.1):** una acción ligada a la fila DX de trabajo de pie, con origen Diagnóstico, que el responsable puede editar:
  - texto sugerido: «Aplicar y verificar las medidas para el trabajo de pie previstas en las disposiciones de bipedestación (Quinta) y en el reglamento interior de trabajo: asientos o sillas con respaldo en el puesto o en un área de descanso señalizada; descansos periódicos; atención a las características de los puestos (espacio, piso, tiempo de pie y calzado); información al personal sobre los riesgos y las medidas; canalización médica de quien presente molestias, y atención de las fallas de los asientos reportadas por la comisión de seguridad e higiene»;
  - responsable de ejecución sugerido: RH;
  - término sugerido: el que sea anterior entre el fin de vigencia del programa y FECHA_VIGOR_BIPEDESTACION (tabla de plazos), si esta fecha todavía no ha llegado.

**Indicador de cobertura:** muestra los aspectos sin acción. Mientras falte alguno, «Emitir» está desactivado.

**Responsables de ejecución:** persona del alta, puesto del organigrama o proveedor (texto, más la persona de la Empresa que lo supervisa).

### 3.8 Seguimiento

- **Bandeja del responsable de ejecución:** solo sus acciones, con fecha de término, evidencia esperada y botón «Registrar avance» (porcentaje, comentario, evidencia).
- **Tablero del responsable de seguridad y salud:** todas las acciones con su estado; validar evidencia; marcar «Concluida».
- Una acción solo llega a «Concluida» con evidencia validada por el responsable. Sin evidencia queda «Declarada sin evidencia».

### 3.9 Riesgo grave e inminente

- **Registro rápido** desde la plataforma o desde el QR de la NOM-019: área, descripción, fotografía, medidas tomadas y si se suspendió la actividad.
- **Aviso inmediato** a NOM030_RI_PUESTOS_AVISO y al responsable, sin esperar a la comisión. Si la persona del puesto tiene turno, el aviso se envía de todos modos: es una emergencia.
- **Reanudación:** solo la autoriza un puesto de NOM030_RI_PUESTOS_AUTORIZADOS, con registro de quién la autorizó y cuándo.
- **Cierre:** el responsable analiza el evento. El sistema crea una fila DX con origen «Riesgo grave» y una acción ACC con el mismo origen.

### 3.10 Informe anual

- Contadores y tablas generados del seguimiento (INF_*, RG_*).
- Campo obligatorio NOM030_INF_VALORACION.
- Ajustes propuestos (AJ_*) que la Empresa acepta o rechaza; los aceptados se vuelven tareas del siguiente diagnóstico o programa.

### 3.11 Comunicación

**Comisión:**
- Envío del DX y del PR firmados a cada integrante vigente de CSH_INTEGRANTES.
- Estado de acuses por integrante.
- Recordatorio a quien no acuse en NOM030_DIAS_COMUNICACION.

**Personas trabajadoras:**
- Envío de CO-2, con la redacción editable de CO2_RIESGOS y CO2_ACCIONES antes de enviar.
- Porcentaje de acuses del centro como indicador de preparación para la entrevista.
- Carga del acuse impreso digitalizado para quien no tenga acceso.

### 3.12 Tablero NOM-030 (RH, Dirección, AEXIS)

Por centro:
- tramo, modalidad y responsable;
- estado del diagnóstico (Preliminar / Confirmado / Por revisar) y del programa (Vigente / Por actualizar / Vencido);
- acciones vencidas, comunicación pendiente y próximos vencimientos;
- filas de la matriz que no cumplen, con su mes del plan anual;
- botón «Expediente de inspección» (EXP-030).

### 3.13 Expediente de inspección (EXP-030)

PDF con el índice y los documentos en el orden de la sección 9.2. Lo pueden generar RH, Dirección y AEXIS.

---

## 4. Estados

### 4.1 Designación
Sin responsable → Vigente → No vigente (baja, cambio, fin del contrato, revocación o renuncia).

Con «Sin responsable», el sistema no permite firmar DX, PR, RI ni IA.

### 4.2 Diagnóstico
Borrador → Preliminar (captura completa, sin visita) → Confirmado (con NOM030_VISITA) → Firmado → Por revisar (evento del motor, riesgo grave, cambio de tramo, ajuste aceptado del informe o vencimiento de la revisión anual) → Superado (nueva versión firmada).

### 4.3 Programa
Borrador → Firmado (vigente) → Por actualizar (cambió el diagnóstico o el catálogo de autoridades) → Vencido (pasó la periodicidad sin nueva versión) → Superado.

### 4.4 Acciones
Programada → En curso → Concluida (con evidencia validada) / Declarada sin evidencia / Vencida. Las «Multianuales» pasan a la versión siguiente con su estado.

Con origen «Comisión», el estado se comparte con CSH_MEDIDA.

### 4.5 Filas de la matriz
No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida.

Estos estados son comunes a toda la línea. Una fila solo pasa a «Cumple» con evidencia vigente.

### 4.6 Documentos
Borrador → Pendiente de firma → Firmado → Entregado (acuses) → No vigente.

---

## 5. Validaciones

### 5.1 Designación
1. La modalidad Patrón solo se permite con TRAMO030 = <100. Si el centro pasa a ≥100, D-1 pasa a «No vigente» al firmarse la nueva designación y se abre la alerta de ajuste.
2. D-2 exige un titular con alta activa en el centro.
3. D-3 exige titular y suplente del externo. En Mixto, exige además un enlace con alta activa en el centro.
4. RESPONSABLES_NOMS de tipo Persona trabajadora debe referir a una persona del alta. Con D-2, el sistema pide la constancia de capacitación (N030-16) y avisa si falta, sin bloquear la firma.

### 5.2 Diagnóstico
1. No se firma sin NOM030_VISITA.
2. Cada fila DX lleva prioridad y origen.
3. Si hay agentes sin estudio, AG_ESTADO = «Por determinar». El texto «no aplica» no existe en este apartado.
4. Con TRAMO030 = ≥100, o con NOM030_DIAG_COMPLETO = Sí, se exigen los apartados 3 a 5, aunque sea con la frase de «no se identificaron».
5. (v1.1) Con BIPEDESTACION_CENTRO = Sí, NOM030_DIAG_COMPLETO no puede ser «No» y la fila DX de trabajo de pie es obligatoria.

### 5.3 Programa
1. Cobertura completa: cada aspecto DX, cada requisito no cumplido y cada «Por determinar» tiene al menos una acción.
2. ACC_DX_REF es obligatorio con ACC_ORIGEN = Diagnóstico.
3. Con TRAMO030 = ≥100, todas las acciones llevan responsable de ejecución (ACC, SAL, EM).
4. El responsable de ejecución no puede ser el responsable externo, salvo que NOM030_EJECUCION_EXTERNO = Sí (marca del contrato; No por omisión).
5. La fecha de término debe ser igual o posterior a la de inicio. Si pasa NOM030_PROG_FIN, la acción se marca «Multianual».
6. SAL_FUENTE y EM_FUENTE son obligatorias.
7. NOM030_OPINION_MEDICA_FECHA es obligatoria con CENTRO_MEDICINA_MODALIDAD = Interna.
8. (v1.1) Mientras exista la fila DX de trabajo de pie, su acción no se puede eliminar; solo se edita. La cobertura (regla 1) ya la exige.

### 5.4 Respuesta inmediata
- Al menos un puesto en NOM030_RI_PUESTOS_AUTORIZADOS y otro en NOM030_RI_PUESTOS_AVISO, con persona activa en el centro.
- En modalidad Externa o Mixta, ninguno puede ser solo del externo.

### 5.5 Informe
No se firma sin NOM030_INF_VALORACION.

### 5.6 Comunicación
N030-12 pasa a «Cumple» cuando:
- todos los integrantes vigentes de la comisión acusaron recibo del DX y del PR firmados;
- CO-2 se envió a todas las personas del centro.

El porcentaje de acuses de CO-2 es un indicador, no una condición.

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor vigente | Unidad de cómputo | Fuente | Tipo |
|---|---|---|---|---|
| PERIODICIDAD_NOM030_PROGRAMA | 12 | Meses calendario (C16) | 4.4 y 4.4.1 | Obligación |
| PERIODICIDAD_NOM030_INFORME | 12 | Meses calendario (C16) | 5.7 | Obligación |
| PERIODICIDAD_NOM030_REVISION_DIAG | 12 | Meses calendario (C16) | 5.9 (revisión anual) | Buena práctica |
| PERIODICIDAD_NOM030_REVISION_RI | 12 | Meses calendario (C16) | 5.3 | Buena práctica |
| CONSERVACION_NOM030 | 24 | Meses calendario (C16) | 4.8 y 9.3 | Obligación (mínimo) |
| VIGENCIA_NOM030_DICTAMEN_UV | 24 | Meses calendario (C16) | Capítulo 8 | Estratégica (opcional) |

**Plazos internos** (configuración NOMs, empresa), en días naturales y sin valor legal: NOM030_ALERTA_DIAS, NOM030_DIAS_AJUSTE_TRAMO y NOM030_DIAS_COMUNICACION. Todo plazo en días, de la norma, de la ley o interno, se cuenta en días naturales (C23).

**Fecha con vigencia (v1.1):** FECHA_VIGOR_BIPEDESTACION, plataforma, 03/03/2027 (disposiciones de bipedestación, DOF 03/12/2026, Transitorio Primero; cotejado). Solo se usa para sugerir el término de la acción de trabajo de pie; no se imprime en los textos.

La NOM-030 no fija plazos en días.

### 6.2 Regla de mes calendario (C16)

Es la misma regla de la NOM-019 (especificación NOM-019, 6.2). Para una periodicidad de N meses con ancla en una fecha del mes M:
- **Vencimiento:** el último día del mes M + N.
- **Día exacto:** la misma fecha del mes M + N, o el último día del mes si ese día no existe. Ese día sale el aviso «vence hoy contado por días».

| Periodicidad | Ancla |
|---|---|
| Programa | Fecha de firma del programa vigente |
| Informe | Fecha de firma del último informe. El primero se ancla en la firma del primer programa |
| Revisión del diagnóstico | Fecha de firma del diagnóstico vigente |
| Revisión de RI | Fecha de firma de la RI vigente |
| Conservación | Fecha de cada documento |
| Dictamen de unidad de verificación | Fecha del dictamen |

**Fecha que se imprime en el programa (aprobada por el usuario el 02/12/2026, provisional).** NOM030_PROG_FIN = día anterior a la fecha aniversario de NOM030_PROG_INICIO.
- La vigencia impresa nunca rebasa el año contado por días, que es lo que revisará un inspector.
- El estado «Vencido» y los avisos siguen la regla de mes calendario: el aviso del día exacto cae el día siguiente a la fecha impresa.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Centro sin responsable | Inmediato; cada semana hasta designar | RH, Dirección, AEXIS |
| Cambio de TRAMO030 a ≥100 o de TRAMO504 de rango | Inmediato; a la mitad de NOM030_DIAS_AJUSTE_TRAMO; al vencer | RH, Dirección, AEXIS, responsable |
| Diagnóstico Preliminar sin visita | Al completar la captura; cada semana | AEXIS, RH |
| Diagnóstico «Por revisar» | Inmediato | Responsable, AEXIS |
| Revisión anual del diagnóstico (BP) | NOM030_ALERTA_DIAS antes; al iniciar el mes de vencimiento; día exacto | Responsable, AEXIS |
| Programa | NOM030_ALERTA_DIAS antes; al iniciar el mes de vencimiento; día exacto; cada mes si se vence | Responsable, RH, Dirección, AEXIS |
| Acción por vencer o vencida | Siete días antes del término (configurable en la plataforma); al vencer; cada semana mientras siga vencida | Responsable de ejecución; responsable de seguridad y salud |
| Informe anual | Igual que el programa | Responsable, AEXIS |
| Comunicación pendiente | Al vencer NOM030_DIAS_COMUNICACION sin todos los acuses de la comisión | Responsable, RH |
| Riesgo grave e inminente | Inmediato, sin restricción de turno | NOM030_RI_PUESTOS_AVISO, responsable, AEXIS |
| Riesgo grave sin reanudación autorizada ni cierre | Cada día | Responsable, RH |
| Medicina del trabajo sin modalidad | Inmediato | RH, AEXIS |
| Contratista sin evidencia (N030-25) | Antes del inicio de los trabajos | RH |

Los avisos a personas trabajadoras se envían dentro de su turno (regla de la plataforma), salvo el de riesgo grave.

---

## 7. Plan anual de cumplimiento (encargo del 02/12/2026)

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-030, que además es la dueña de la matriz.

### 7.1 Reglas

1. Entran al plan las filas de la instancia de la matriz del centro (de **cualquier** NOM) en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, y los ajustes por cambio de TRAMO030 y TRAMO504.
2. **No entran:**
   - las acciones del programa: tienen sus propias fechas en el programa y se reprograman ahí o en el informe anual (nueva fecha propuesta);
   - las periodicidades que se cumplen a tiempo.
3. El cliente elige libremente el mes de regularización de cada pendiente (MATRIZ_MES_REGULARIZACION, por fila de la instancia).
4. Si el mes elegido rebasa la referencia de la tabla 7.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos. La fila solo pasa a «Cumple» con evidencia vigente.
6. El plan es interno: no se imprime en ningún documento de la NOM-030 ni en EXP-030.
7. Para las filas de otras NOMs, la referencia de la advertencia la define cada módulo (NOM-019, sección 7.2). Si un módulo no existe todavía, la referencia es «vigente: cualquier mes genera la advertencia».

### 7.2 Pendientes de la NOM-030 y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N030-01 | Centro sin responsable | Vigente desde el evento: cualquier mes genera la advertencia |
| N030-04 / N030-05 | Centro sin diagnóstico | Vigente: cualquier mes genera la advertencia. La revisión anual (BP) no genera advertencia |
| N030-06 | Programa inexistente o vencido | Vencimiento por mes calendario (6.2). Sin programa: vigente |
| N030-07 | Acciones sin responsable al pasar a ≥100 | La NOM no fija plazo; se advierte contra el interno NOM030_DIAS_AJUSTE_TRAMO desde el cambio de tramo |
| Ajuste de TRAMO030 | Designar a otro responsable si era el patrón; diagnóstico completo; responsables por acción | Igual que N030-07 |
| N030-10 | Sin procedimiento de respuesta inmediata | Vigente |
| N030-12 | Comunicación pendiente | La NOM no fija plazo; se advierte contra el interno NOM030_DIAS_COMUNICACION |
| N030-14 | Informe vencido | Vencimiento por mes calendario |
| N030-16 | Responsable interno sin capacitación | Vigente |
| N030-21 | Sin modalidad de medicina del trabajo | Vigente |
| N030-22 | Botiquín o personal adiestrado | Vigente |
| N030-23 / ajuste de TRAMO504 | Enfermería, hospital o convenio (LFT 504, fr. II a IV) | La LFT no fija plazo; se advierte contra NOM030_DIAS_AJUSTE_TRAMO desde el cambio |
| N030-25 | Contratista sin evidencia | Fecha de inicio de los trabajos del contratista |
| N030-19, N030-20, N030-26 | Opcionales o estratégicas | No entran al plan |

---

## 8. Integraciones

| Con | Qué recibe la NOM-030 | Qué entrega |
|---|---|---|
| Axia RH | CENTRO_PLANTILLA_NUM, PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL (bajas y cambios de centro), organigrama (puestos y áreas), alta (persona, turno, contacto), INC-1 | Nada que capturar en Axia RH |
| NOM-019 | CSH_INTEGRANTES (derivan CSH_INTEGRANTE_NOMBRE, CSH_INTEGRANTE_REPRESENTACION y CSH_CONSTITUIDA); hallazgos de las actas de recorrido (insumo del inciso a); medidas «Aceptada» o «Alternativa» (CSH_MEDIDA), que crean ACC con origen «Comisión» y comparten estado; reportes QR de riesgo grave | NOM030_DIAG_FECHA; aspectos del diagnóstico por área para la lista del recorrido; NOM030_RI_PUESTOS_AVISO; acuses de la comisión dentro de DX y PR; ligas visita–recorrido (P12) |
| NOM-035 | NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, distribución por nivel del centro (NOM035_NIVEL, NOM035_PROPORCION) con NOM035_GRUPO_MIN; NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA | Nada. El responsable de la NOM-030 nunca ve datos individuales |
| NOM-002 (por diseñar) | Plan de atención a emergencias y directorio del centro (los cita RI); acciones de emergencia para EM_* | Peligros circundantes (PC_*) |
| NOM-017 y grupo C | Filas de la matriz y estudios de terceros; (v1.1) calzado asignado como EPP a cada puesto, para precargar BIP_CALZADO | Acciones del programa que determinan EPP o estudios; (v1.1) puestos de pie con sus campos BIP_*, para que la selección del calzado de seguridad considere el trabajo de pie |
| Autodiagnóstico | AUTODIAG_RESPUESTAS → PERFIL_SST_CENTRO e instancia de la matriz (nada entra como «Cumple», R13) | — |
| Ficha de trabajo de pie (v1.1; por diseñar en su conversación) | De Axia RH, por la ficha: PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, HAY_BIPEDESTACION | **Punto 1:** NOM030_BIPEDESTACION_DX_PR = Sí cuando el DX y el PR vigentes están firmados y contienen la fila de trabajo de pie y su acción; con eso la ficha da el punto por cumplido, sin captura doble. **Punto 4:** NOM030_DESTINO_CANALIZACION, el destino de la canalización médica según CENTRO_MEDICINA_MODALIDAD (servicio médico del centro, propio o del proveedor contratado, o la institución pública de seguridad social); sin datos de salud |
| Axia Compliance | COMPLIANCE_POLITICA_ADICCIONES (encargo) | Remisión en el apartado 3 de PR |
| Axia CYA | Constancias de capacitación del responsable interno, suplente y enlace (4.7) | Asignación del curso al designar (encargo) |
| Axia Plataforma | Firma electrónica, perfiles, notificaciones, calendario común, membrete, plan anual, bitácora | Tipos de documento y firmantes (9.3) |

---

## 9. Documentos

### 9.1 Catálogo

| Clave | Documento | Variantes | Se genera | Membrete | Conservación |
|---|---|---|---|---|---|
| NOM030-D1 | Constancia de asunción por la Empresa | Con o sin apoyo externo | NOM030_DESIGNACION | No | Mientras esté vigente y CONSERVACION_NOM030 después |
| NOM030-D2 | Nombramiento de responsable interno | Con o sin suplente | NOM030_DESIGNACION | No | Igual |
| NOM030-D3 | Designación de responsable externo | Externo / Mixto | NOM030_DESIGNACION | No | Igual |
| NOM030-DX | Diagnóstico | Por tramo y NOM030_DIAG_COMPLETO; integral / por área | NOM030_DIAGNOSTICO | No | Igual |
| NOM030-PR | Programa | Con o sin remisión a la NOM-035 | NOM030_PROGRAMA | No | Igual |
| NOM030-RI | Respuesta inmediata | — | NOM030_RI | No | Igual |
| NOM030-IA | Informe anual | Con o sin riesgos graves | NOM030_INFORME | **AEXIS_MEMBRETE** solo si el titular del responsable es de tipo AEXIS (C15); versión guardada en NOM030_IA_MEMBRETE_VERSION | CONSERVACION_NOM030 |
| NOM030-CO2 | Comunicado a las personas trabajadoras | Mixto / otra modalidad | NOM030_COMUNICACION | No | CONSERVACION_NOM030, con sus acuses |
| EXP-030 | Índice del expediente | — | A petición | No | No se conserva; se genera cada vez |

La conservación es mínima. El sistema no borra automáticamente: marca «Conservación cumplida» y deja la depuración a decisión de la Empresa. Todas las versiones de DX y PR se conservan mientras exista el centro (recomendación del diseño).

### 9.2 Orden de EXP-030 (orden de revisión del 9.2 de la NOM)

1. Designación vigente (D-1, D-2 o D-3).
2. Diagnóstico vigente con su bloque de acuses.
3. Programa vigente con su bloque de acuses.
4. Constancia de envío de CO-2 y relación de acuses.
5. Registro de seguimiento por acción (reporte de avance).
6. Informe anual vigente.
7. Constancias de capacitación del personal de los servicios preventivos.
8. Procedimiento RI.
9. Versiones anteriores dentro de CONSERVACION_NOM030.
10. Si los hay: reconocimiento PASST o acreditación SAST; dictamen de unidad de verificación.

Ningún documento del expediente cita a la autoridad por variable. Si hace falta, se usa el texto fijo «la Inspección del Trabajo competente» (registro, sección 2).

### 9.3 Firmas (encargo a Axia Plataforma, firma electrónica)

| Clave | Firmantes | Nota |
|---|---|---|
| NOM030-D1 | Representante | Ya en la sección 11 de la especificación de firma |
| NOM030-D2 | Representante; titular; **suplente, si lo hay** | Agregar el suplente (encargo) |
| NOM030-D3 | Representante; titular del externo; **enlace interno en modalidad Mixta** | Agregar el enlace (encargo). Si el externo es AEXIS, su titular es usuario verificado de la plataforma y firma con FES; otro externo firma con e.firma o de forma autógrafa |
| NOM030-DX, NOM030-PR, NOM030-RI, NOM030-IA | Responsable (titular, o suplente en su ausencia) y representante | Nuevos (encargo). Con modalidad Patrón, el representante firma una sola vez en ambas calidades |
| Bloque de acuses de DX y PR | Integrantes vigentes de la comisión (acuse, no firma) | Se imprime como hoja final sin alterar el contenido sellado |
| NOM030-CO2 | Acuse de cada persona; impreso digitalizado como respaldo | — |

Si un firmante firma de forma autógrafa, el documento completo se firma así: un documento no mezcla firma electrónica y autógrafa (regla propuesta en la plataforma).

---

## 10. Privacidad y accesos

| Perfil | Ve | Hace |
|---|---|---|
| Administración AEXIS / Consultoría AEXIS | Todo el módulo de sus clientes | Configura, captura, visita, elabora, firma como responsable cuando lo es |
| RH (Empresa) | Todo el módulo del centro | Configura, captura, envía comunicaciones, genera EXP-030 |
| Dirección (Empresa) | Tablero, documentos, matriz, plan anual | Firma como representante; aprueba el programa; elige meses del plan |
| Responsable de la NOM-030 (titular o suplente; interno o de un externo distinto de AEXIS) | Configuración NOM-030, cuestionario, matriz, diagnóstico, programa, seguimiento, riesgos graves, informe y agregados de la NOM-035 del centro | Elabora y firma DX, PR, RI e IA; valida evidencia |
| Enlace interno (Mixto) | Igual que el responsable, sin firmar DX, PR ni IA | Coordina la ejecución, registra riesgos graves, acompaña la visita |
| Responsable de ejecución | Solo sus acciones | Registra avance y evidencia |
| INTEGRANTE_CSH | DX y PR vigentes del centro | Acusa recibo y deja observaciones |
| Puestos de RI | Eventos de riesgo grave del centro | Suspende y autoriza la reanudación |
| Persona trabajadora | CO-2 y RI | Acusa recibo; reporta riesgos (QR de la NOM-019) |

**Ningún perfil de este módulo ve:** expediente clínico, resultados individuales de exámenes ni de la NOM-035, salarios ni expediente laboral.
- La opinión médica del RFSST 49, fr. II es sobre programas, no sobre personas, así que no es dato sensible.
- Los eventos de riesgo grave no registran datos de salud de personas lesionadas: remiten a INC-1.
- Los accesos al módulo quedan en la bitácora de la plataforma.

---

## 11. Matriz de obligaciones (carga inicial de la NOM-030)

Estructura de MATRIZ_OBLIGACIONES: registro, sección 2, y «NOM-030 - Diagnóstico y diseño», 4.1. Campos: FILA_ID, NOM_CLAVE, NUMERAL, FUENTE, CORRELATIVOS, TIPO, TEXTO_CORTO, CONDICION, RESPONSABLE_ROL, PERIODICIDAD, PLAZO (clave de la tabla 6.1), DISPARADOR, EVIDENCIA, ELABORA_VALIDA, VERIFICACION, CONSERVACION, ALERTA, OBLIGATORIA_P6 (marca para las respuestas a medidas de la NOM-019) y VIGENCIA_DESDE/HASTA.

La instancia por centro agrega: ESTADO, EVIDENCIAS, FECHAS, RESPONSABLE_ASIGNADO, BITACORA y MATRIZ_MES_REGULARIZACION.

Las filas N030-01 a N030-26 son las de «NOM-030 - Diagnóstico y diseño», 4.3, con estos cambios:

| Fila | Cambio |
|---|---|
| N030-04 | Revisión: PERIODICIDAD_NOM030_REVISION_DIAG por mes calendario (BP); el estado obligatorio depende de que exista un diagnóstico firmado |
| N030-06 | PERIODICIDAD_NOM030_PROGRAMA por mes calendario; alerta con NOM030_ALERTA_DIAS y el día exacto |
| N030-10 | Revisión: PERIODICIDAD_NOM030_REVISION_RI (BP) |
| N030-12 | Evidencia: bloque de acuses de la comisión en DX y PR, y acuses CO-2 (ya no hay acta) |
| N030-14 | PERIODICIDAD_NOM030_INFORME por mes calendario |
| N030-17 | CONSERVACION_NOM030 por mes calendario |
| N030-20 | VIGENCIA_NOM030_DICTAMEN_UV por mes calendario |
| N030-21 | Modalidades: Interna (personal propio o proveedor privado) / Externa (institución pública de seguridad social); con Interna se activan las fr. II, III y VI del RFSST 49 |
| N030-23 | Condición: TRAMO504 (por empresa) |
| N030-01, N030-07, N030-10, N030-25 | OBLIGATORIA_P6 = Sí |

---

## 12. Motor de aplicabilidad

### 12.1 Catálogo
- CUESTIONARIO_APLICABILIDAD = bloque 1 de BANCO_AUTODIAGNOSTICO (registro, sección 2). Cada pregunta indica las NOMs y filas que activa y su regla.
- Los umbrales salen de UMBRALES_NOM.
- Lo que sabe Axia RH no se pregunta.
- Bloques: procesos y maquinaria; sustancias; agentes físicos; EPP (derivado de las acciones); personas; organización; entorno («NOM-030 - Diagnóstico y diseño», 4.2).

### 12.2 Reglas
- Las NOMs del grupo A se activan siempre; las de los grupos B y C, por respuesta.
- «No sé» deja la NOM o la fila en «Por determinar», con alerta al responsable; nunca equivale a «No aplica».
- Cada «No» guarda quién respondió y cuándo.
- Desde el autodiagnóstico, nada entra como «Cumple»: queda «Declarada sin evidencia» o «Por determinar» hasta la visita (R13).

### 12.3 Revalidación
- Con cada revisión anual del diagnóstico.
- **Por evento:** cambio de domicilio del centro; alta de un proceso, maquinaria o sustancia; riesgo grave; INC-1; cambio de TRAMO030; nueva versión de una fila del catálogo; (v1.1) cambio de BIPEDESTACION_CENTRO o de la lista de puestos de pie del centro.

Cualquier cambio de respuesta pone el diagnóstico en «Por revisar».

### 12.4 Salida
- Filas activas e inactivas de la instancia.
- Tramos de cada NOM.
- REQ_* y NA_* del diagnóstico.
- Lista de NOMs activas para CSH_PUNTOS_VERIFICACION (NOM-019).

---

## 13. Diccionario de variables

### 13.1 Reutilizadas (Axia RH, base común y plataforma)
PATRON_RAZON_SOCIAL, PATRON_TIPO_PERSONA, REP_NOMBRE, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO (v1.1), CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_PLANTILLA_NUM, PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, JORNADA_ID, TRAB_NOMBRE, TRAB_EMAIL, TRAB_TELEFONO, TELETRABAJO, INC-1, LUGAR_FIRMA, FECHA_FIRMA, AEXIS_MEMBRETE, UMBRALES_NOM.

No se usa AUTORIDAD_INSPECCION.

### 13.2 De otras líneas y módulos
- RESPONSABLES_NOMS y MATRIZ_OBLIGACIONES (comunes).
- CSH_INTEGRANTES, CSH_MEDIDA y CSH_RECORRIDO (NOM-019).
- NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL, NOM035_PROPORCION, NOM035_GRUPO_MIN, NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA (NOM-035).
- BANCO_AUTODIAGNOSTICO y AUTODIAG_RESPUESTAS (autodiagnóstico).
- COMPLIANCE_POLITICA_ADICCIONES (Axia Compliance, provisional).

### 13.3 Del módulo
Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Sistema | TRAMO030, TRAMO504, BIPEDESTACION_CENTRO (v1.1) | Esta especificación, 1 |
| Diagnóstico, trabajo de pie (v1.1) | BIP_TIEMPO_PIE, BIP_PISO, BIP_ESPACIO, BIP_CALZADO (evento del diagnóstico, por puesto de pie; texto o catálogo editable; los captura la Empresa y se confirman en la visita) | Esta especificación, 3.5 |
| Hacia la ficha de trabajo de pie (v1.1) | NOM030_BIPEDESTACION_DX_PR (sistema, centro: Sí/No), NOM030_DESTINO_CANALIZACION (derivada, centro: texto) | Esta especificación, 8 |
| Configuración (empresa) | NOM030_ALERTA_DIAS, NOM030_DIAS_AJUSTE_TRAMO, NOM030_DIAS_COMUNICACION | Diagnóstico y diseño, 10 |
| Configuración (centro) | NOM030_MODALIDAD, NOM030_RESPONSABLE, NOM030_CONTRATO_FECHA, NOM030_APOYO_EXTERNO, NOM030_EJECUCION_EXTERNO (nueva, Sí/No, No por omisión; aprobada el 02/12/2026), NOM030_DIAGNOSTICO_ALCANCE, NOM030_DIAG_COMPLETO, PERFIL_SST_CENTRO, CENTRO_PASST_SAST, CENTRO_RECIBE_CONTRATISTAS, CENTRO_MEDICINA_MODALIDAD, NOM030_RI_PUESTOS_AUTORIZADOS, NOM030_RI_PUESTOS_AVISO, CO2_CONSULTA | Diagnóstico y diseño, 10; modelos |
| Designación | NOM030_DESIGNACION, NOM030_FECHA_INICIO; derivadas NOM030_TITULAR_*, NOM030_SUPLENTE_*, NOM030_ENLACE_*, NOM030_EXTERNO_* | Modelos de designación |
| Diagnóstico | NOM030_DIAGNOSTICO, NOM030_DIAG_VERSION, NOM030_DIAG_FECHA, NOM030_DIAG_CORTE_INFO, DX_*, AG_*, PC_*, REQ_*, NA_*, NOM030_DIAG_AREAS, NOM030_FUENTE_RECORRIDOS, NOM030_FUENTE_ESTUDIOS, NOM030_RESPONSABLE_NOMBRE | Modelo de diagnóstico |
| Visita | NOM030_VISITA, NOM030_VISITA_FECHA, NOM030_VISITA_AREAS, NOM030_VISITA_RECORRIDO (nueva: referencia opcional a CSH_RECORRIDO) | Diagnóstico y diseño; esta especificación, 3.6 |
| Programa | NOM030_PROGRAMA, NOM030_PROG_VERSION, NOM030_PROG_INICIO, NOM030_PROG_FIN, ACC_* (con ACC_ORIGEN), SAL_*, EM_*, PROC_*, NOM030_OPINION_MEDICA_FECHA | Modelo de programa |
| Seguimiento e informe | NOM030_SEGUIMIENTO, NOM030_INFORME, NOM030_INF_INICIO, NOM030_INF_FIN, NOM030_INF_VALORACION, INF_*, RG_*, AJ_*, NOM030_IA_MEMBRETE_VERSION (nueva) | Modelos RI, IA y CO-2 |
| Respuesta inmediata | NOM030_RI, NOM030_RI_VERSION, NOM030_RI_FECHA, NOM030_RIESGO_GRAVE | Modelos RI, IA y CO-2 |
| Comunicación | CSH_ACUSE_FECHA, CSH_ACUSE_OBSERVA, CO2_RIESGOS, CO2_ACCIONES, CO2_FECHA_ACUSE | Modelos de diagnóstico, programa y CO-2 |
| Plan anual | MATRIZ_MES_REGULARIZACION (nueva, por fila de la instancia) | Esta especificación, 7 |
| Catálogos de plataforma | MATRIZ_OBLIGACIONES, CUESTIONARIO_APLICABILIDAD, ACCIONES_AUTORIDAD_SALUD, CATALOGO_PELIGROS_EXTERNOS | Diagnóstico y diseño; modelos |
| Tabla de plazos | Claves de la sección 6.1 | Esta especificación |

### 13.4 Eliminadas (no programar)
- CO_FECHA, CO_MEDIO, CO_INCLUYE_DIAGNOSTICO, CO_INCLUYE_PROGRAMA y CO_OBSERVACIONES: se eliminó el acta CO-1 (27/11/2026).
- Captura provisional de los integrantes de la comisión en la configuración NOMs: sustituida por CSH_INTEGRANTES.
- NOMS_DIAS_AJUSTE_TRAMO: descartada (C18).

---

## 14. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia Plataforma | Firmas de la sección 9.3 (nuevos NOM030-DX, -PR, -RI, -IA; suplente en D2; enlace en D3; AEXIS con FES); hoja final de acuses sin alterar el sello; perfiles de la sección 10 (responsable, suplente, enlace, responsable de ejecución, puestos de RI); aviso de riesgo grave sin restricción de turno; calendario común con la visita de confirmación; AEXIS_MEMBRETE en IA; plan anual con las reglas de la sección 7 y MATRIZ_MES_REGULARIZACION; captura móvil sin conexión para la visita | Firmas y perfiles: sí. Lo demás, no |
| NOM-035 | Atendido (C22, especificación de la NOM-035 v1.1, 10.1): expone NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL y NOM035_PROPORCION con NOM035_GRUPO_MIN | — |
| Ficha de trabajo de pie (v1.1) | Leer NOM030_BIPEDESTACION_DX_PR (punto 1) y NOM030_DESTINO_CANALIZACION (punto 4); no repetir el aspecto ni la acción | No |
| NOM-002 | Plan de atención a emergencias, directorio del centro y acciones de emergencia | No (mientras tanto, EM_* se captura a mano y RI remite al plan que tenga la Empresa) |
| Axia Compliance | COMPLIANCE_POLITICA_ADICCIONES | No (sin ella no se imprime la remisión) |
| Axia CYA | Curso de funciones de la NOM-030 para responsable interno, suplente y enlace; constancias | No (se cargan constancias externas) |
| Contrato AEXIS–cliente | Contenido del 6.5 de «Diagnóstico y diseño»; marca NOM030_EJECUCION_EXTERNO si el contrato incluye la ejecución | No |

---

## 15. Pendientes que no bloquean

1. **No verificado:** vigencia de los módulos informáticos de la STPS que cita el 9.2. Ningún texto los cita.

---

## 16. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| NOM030-D1, D2, D3 | «NOM-030 - Modelos de designación del responsable» |
| NOM030-DX | «NOM-030 - Modelo de diagnóstico», apartado 3 |
| NOM030-PR | «NOM-030 - Modelo de programa», apartado 3 |
| NOM030-RI, NOM030-IA, NOM030-CO2 | «NOM-030 - Modelos de respuesta inmediata, informe y comunicación» |

Las tablas de depuración y las notas de redacción de esos documentos no se programan.

Para el repositorio: el Cerebro copia esos documentos junto con esta especificación, como anexos de textos.

---

## 17. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de 12 personas, modalidad Patrón | TRAMO030 = <100; D-1 disponible; DX con apartados 3 a 5 (NOM030_DIAG_COMPLETO = Sí); PR con responsables opcionales |
| 2 | Centro de 96 que pasa a 104 con modalidad Patrón | Alerta inmediata; D-1 sigue vigente hasta la nueva designación; N030-07 exige responsables; plazo NOM030_DIAS_AJUSTE_TRAMO; entra al plan anual |
| 3 | Persona suspendida en un centro de 100 | Cuenta en CENTRO_PLANTILLA_NUM: TRAMO030 = ≥100 |
| 4 | Empresa con 3 centros de 40 personas | TRAMO030 = <100 en cada centro; TRAMO504 = 101-300; N030-23 activa en todos |
| 5 | Intento de firmar DX sin visita | Bloqueado; estado Preliminar |
| 6 | Visita que encuentra una condición no declarada | Nueva fila DX con origen «Visita de confirmación»; PR sugiere una acción |
| 7 | Intento de emitir PR con un aspecto sin acción | «Emitir» desactivado; el indicador de cobertura muestra el aspecto |
| 8 | Centro de 120 con una acción sin responsable | Bloqueado |
| 9 | Acción asignada a AEXIS como responsable externo | Bloqueado, salvo NOM030_EJECUCION_EXTERNO = Sí |
| 10 | Programa firmado el 15/03/2026 | NOM030_PROG_FIN impreso = 14/03/2027; aviso del día exacto el 15/03/2027; «Vencido» desde el 01/04/2027 |
| 11 | Medida aceptada en un acta de recorrido | Acción ACC con origen «Comisión», sin DX_REF; estado compartido con CSH_MEDIDA |
| 12 | Reporte QR de riesgo grave a las 3:00, fuera de turno | Aviso inmediato a los puestos de RI; fila DX y acción con origen «Riesgo grave» al cierre |
| 13 | DX firmado; dos de cuatro integrantes acusan | N030-12 «Pendiente»; aviso al vencer NOM030_DIAS_COMUNICACION; bloque con dos acuses |
| 14 | Responsable AEXIS: generar IA | PDF con AEXIS_MEMBRETE y su versión guardada; DX, PR y RI sin membrete |
| 15 | Responsable interno: generar IA | Sin membrete |
| 16 | IA sin valoración | No se firma |
| 17 | D-3 con externo distinto de AEXIS que firma de forma autógrafa | Todo el documento se firma de forma autógrafa |
| 18 | Cliente pone la designación de un centro sin responsable en un mes posterior | Advertencia sin bloqueo; la fila sigue «Pendiente» y los avisos continúan |
| 19 | Respuesta «No sé» en sustancias químicas | NOM-005 y relacionadas en «Por determinar»; aparecen en REQ_* y exigen una acción en el programa |
| 20 | Medicina del trabajo con proveedor privado | Modalidad Interna; NOM030_OPINION_MEDICA_FECHA obligatoria en el programa |
| 21 | Generar EXP-030 | PDF en el orden de 9.2; sin datos individuales de salud ni de la NOM-035 |
| 22 | Alta de una persona en el centro | Envío de CO-2 y RI con acuse dentro de su turno |
| 23 | Centro de 30 personas con un puesto de cajero de pie (estática, sin asiento) y NOM030_DIAG_COMPLETO = No | El sistema cambia NOM030_DIAG_COMPLETO a Sí y lo bloquea; DX con fila de trabajo de pie (origen «Puestos de pie (Axia RH)») y campos BIP_* del puesto por capturar; PR con la acción sugerida |
| 24 | DX y PR firmados con la fila y la acción de trabajo de pie | NOM030_BIPEDESTACION_DX_PR = Sí; la ficha marca el punto 1 |
| 25 | Se elimina el último puesto de pie del centro | BIPEDESTACION_CENTRO = No; DX «Por revisar»; NOM030_DIAG_COMPLETO vuelve a ser editable; la fila y su acción se pueden cerrar en la siguiente versión |
| 26 | Centro con medicina del trabajo externa | NOM030_DESTINO_CANALIZACION = institución pública de seguridad social; sin datos de salud en la ficha |
