# Corte - Módulo NOM-030 (16/11/2026, actualización 25/12/2026)

**Actualización del 25/12/2026 (Cerebro):** Aviso de Axia Compliance del 23/12/2026. En la precarga de COMPLIANCE_PF_DIAGNOSTICO no cuentan los centros en «No aplica», y un valor corregido por Axia Compliance no se sobrescribe (sección 8, caso 49). Los encargos de la v1.3 a Axia Compliance y a Axia Plataforma quedaron atendidos. Sin variables nuevas ni contradicciones; la especificación sigue en v1.3. Lo demás, igual.

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

**Segunda actualización del 23/12/2026 (Cerebro):** Anexos de diagrama y documentos de referencia, aprobados por el usuario (23/12/2026). El programa NOM030-PR lleva referencias; el procedimiento NOM030-RI, diagrama y referencias, y su anexo de personas pasa a llamarse Anexo 1. NOM030-RI no estaba en la lista de partida del encargo: se agrega porque es un procedimiento con pasos y responsables. Fuentes: títulos y fechas de publicación cotejados en el DOF el 23/12/2026. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026). Sin variables nuevas ni contradicciones; la especificación solo lleva una nota. Lo demás, igual.

**Actualización del 23/12/2026 (Cerebro):** Especificación v1.3, **aprobada por el usuario el 23/12/2026 (aprobación final)**. Atiende el encargo de Axia Compliance del 22/12/2026 sobre prevención de la fatiga.
- **Decisiones nuevas:** (1) bloque «Tareas de riesgo y pausas» en el diagnóstico, por puesto y tarea (conducción, maquinaria, puesto crítico), con tiempo seguido máximo y duración de la pausa; se imprime como una fila DX y trae una acción sugerida que cita las políticas de fatiga y de vehículos cuando están vigentes. (2) No es obligación de la NOM-030: da base al art. 11 del RIT. Avisa y no bloquea. (3) Si el diagnóstico es más exigente que la política, rige el diagnóstico; las pausas que coinciden no se suman.
- **Decisiones que cambian el registro:** ninguna anterior. Los textos de los modelos no cambian.
- **Variables:** PAU_PUESTO, PAU_TAREA, PAU_TIEMPO_MAX, PAU_DURACION, PAU_ESTADO, PAU_FUENTE, NOM030_PAUSAS_PUESTO, NOM030_PAUSAS_DX y valor «Tareas de riesgo» de DX_ORIGEN.
- **Dependencias:** Axia Compliance (COMPLIANCE_PF_*, puestos que conducen; lee las pausas para COMPLIANCE_PF_DIAGNOSTICO) y Axia Plataforma (registro). No bloquean.
- **Pendientes y contradicciones:** ninguno nuevo. Lo demás, igual que en la actualización del 21/12/2026.

**Aprobación final (21/12/2026, Cerebro):** El usuario dio la **aprobación final** a la especificación v1.2, a los modelos y a las decisiones de este módulo. Las marcas «provisional» junto a una aprobación o decisión de este corte son históricas. No cambia ningún contenido.

Este corte sustituye al del 04/12/2026. Atiende los encargos pendientes de la NOM-030 (revisión de encargos al 18/12/2026, sección D) y emite la especificación v1.2, **aprobada por el usuario el 18/12/2026** (provisional). La v1.1 está en el repositorio; Cerebro la sustituye.

**Actualización del 21/12/2026 (Cerebro):** TRAMO030 lee PLANTILLA_CENTRO_ADSCRIPCION (diccionario v1.27, 6), que Axia Plataforma ajustó a la regla de esta línea (C38 resuelta); ya no se calcula en el módulo. TRAMO504 no cambia. La NOM-017 v1.3 confirmó ACC_EPP_REF, el aviso de acción concluida o vencida y NOM030_DX_DISPONIBLE. La especificación sigue en v1.2, con Nota de Cerebro. Lo demás, igual que en la actualización del 18/12/2026.

1. DOCUMENTO
Módulo NOM-030-STPS-2009 (servicios preventivos de seguridad y salud: responsable, diagnóstico, programa, seguimiento, respuesta inmediata, informe y comunicación), con los componentes transversales de la línea: matriz de obligaciones, motor de aplicabilidad y, desde la v1.2, la matriz de exámenes médicos por NOM.

Documentos del proyecto:
- «NOM-030 - Diagnóstico y diseño»;
- «NOM-030 - Modelos de designación del responsable» (D-1, D-2, D-3);
- «NOM-030 - Modelo de diagnóstico» (DX);
- «NOM-030 - Modelo de programa» (PR);
- «NOM-030 - Modelos de respuesta inmediata, informe y comunicación» (RI, IA, CO-2);
- **«NOM-030 - Especificación para programación» v1.2 (18/12/2026)**, con tabla de cambios respecto de la v1.1 (04/12/2026, aprobada y en el repositorio).

2. ESTADO
- Modelo aprobado por el usuario el 02/12/2026; aprobación final el 21/12/2026. Los textos de los modelos **no cambian** en la v1.2.
- Especificación v1.1 aprobada el 04/12/2026 y en el repositorio.
- **Especificación v1.2 aprobada por el usuario el 18/12/2026; aprobación final el 21/12/2026.** Registrada por Cerebro el 19/12/2026.

Encargos que atiende la v1.2:
- Mapa, apartado 6: NOM-017 (06/12/2026), NOM-037 (07/12/2026) e instalación de cliente REPSE (09/12/2026, N3.1).
- Axia Compliance: exámenes médicos por puesto (15/12/2026); precarga de COMPLIANCE_EM_PERIODICIDAD, INC-1 y CENTRO_MEDICINA_MODALIDAD (16/12/2026).
- Todas las NOM (05/12/2026): ruta y tipos de pendiente (se adopta la de la corrida 1). Las filas de MATRIZ_CAPACITACION_NOM (06/12/2026) ya estaban: CAP-030-01 en `interfaz-con-axia-cya.md`, 1.2; la v1.2 no agrega capacitaciones.

Fuentes cotejadas el 18/12/2026 (texto del Catálogo Mexicano de Normas, Secretaría de Economía), solo en lo de exámenes médicos:
- NOM-009-STPS-2011: 5.10, 14.1 («al menos cada año») y 14.3;
- NOM-011-STPS-2001: 5.7 y 8.6 (anual, 85 dB(A) o más); Guía de referencia I, no obligatoria (audiometría semestral);
- NOM-036-1-STPS-2018: 5.3, 9.2 a) y b) (seguimiento clínico anual) y 9.3.
Las anteriores siguen igual: NOM-030 (DOF 22/12/2009), RFSST (DOF 13/11/2014), LFT (última reforma DOF 14/05/2026), NOM-004-SSA3-2012 y disposiciones de bipedestación (DOF 03/12/2026).

3. DECISIONES NUEVAS (18/12/2026; aprobadas por el usuario con la v1.2, provisionales)

Instalación de cliente REPSE (aplica la decisión del usuario del 09/12/2026, N3.1):
- La NOM-030 no aplica en la instalación: sin tarjeta, responsable, DX, PR, RI, IA ni filas N030; el cuestionario de la instalación solo trae P21 y P06 a P15.
- TRAMO030 suma en el centro de adscripción (CT_DOMICILIO) al personal que presta servicios en instalaciones de clientes. Sustituye lo que decía «Diagnóstico y diseño», 4.2.
- BIPEDESTACION_CENTRO no suma a ese personal: el diagnóstico no tiene apartado para la instalación.

NOM-017 (encargo del 06/12/2026; C25):
- Valor nuevo de DX_ORIGEN: «Análisis de EPP». Al firmarse NOM017-AR, cada riesgo con AR_REQUIERE = Sí entra como fila DX y el DX pasa a «Por revisar». No se elimina mientras el análisis vigente tenga el riesgo.
- (propuesta) Prioridad sugerida Alta para los riesgos con uso transitorio (T); Media para los demás.
- Acción definitiva del uso T: la NOM-017 la crea en el borrador del siguiente programa, con ACC_ORIGEN = Diagnóstico y ACC_EPP_REF (nueva); el PR pasa a «Por actualizar»; no se elimina mientras siga el uso T; al concluir o vencer, aviso a la NOM-017. La NOM-030 no cambia el análisis.
- BIP_CALZADO se precarga de NOM017_CALZADO_PUESTO.
- N030-25: con la NOM-017 activa, NOM017-CT acusada y NOM017-SV del periodo dan «Cumple» por contrato, sin captura doble.
- Bloqueo del paso 3 de la NOM-017: NOM030_DX_DISPONIBLE (DX firmado o visita cerrada en el área). El paso 4 de esta ruta se completa solo con el DX firmado.

NOM-037 (encargo del 07/12/2026):
- Las filas de la NOM-037 se imprimen en los requisitos del DX como una sola fila «Teletrabajo», con el peor estado de las filas N037. Sin filas DX por persona ni por domicilio; la visita no recorre domicilios.
- Las acciones de exámenes del programa son por puesto y alcanzan a las personas en teletrabajo adscritas al centro (5.11). La NOM-037 no crea exámenes.

Axia Compliance (encargos del 15/12 y 16/12/2026):
- **MATRIZ_EXAMENES_NOM**, catálogo de plataforma con vigencia que administra AEXIS, con la forma de MATRIZ_CAPACITACION_NOM. Ninguna fila se carga sin cotejo. Carga inicial: EXN-009-01, EXN-011-01, EXN-011-02 (buena práctica) y EXN-036-01.
- En el DX, bloque «Exámenes que exige una NOM» (EXP_*), sin texto impreso propio: el responsable indica los puestos expuestos; precarga desde AG_EXPUESTOS o desde las actividades del puesto; se confirma en la visita; sin nombres ni datos de salud. Una fila «Por determinar» no impide firmar, pero genera pendiente.
- En el PR, una acción SAL por fila con puestos expuestos, con fuente «STPS, NOM y numeral».
- Se expone MATRIZ_EXAMENES_PUESTO (por centro y puesto, sin nombres) y NOM030_EM_PERIODICIDAD_PUESTO (por puesto): **la periodicidad más corta entre las filas de obligación**. Las de buena práctica se muestran como información y no entran a la precarga (**decisión del usuario del 18/12/2026**: «Solo obligaciones»).
- Recomendación para Compliance: advertir, sin bloquear, si el servicio médico captura una periodicidad más larga que la de la NOM.
- CENTRO_MEDICINA_MODALIDAD: se dan nombres a los campos que ya existían (CENTRO_MEDICINA_SUBTIPO, CENTRO_MEDICINA_PROVEEDOR, CENTRO_MEDICINA_MEDICO, CENTRO_MEDICINA_CONTRATO) y se define la equivalencia con COMPLIANCE_SERVICIO_MEDICO_TIPO (Personal propio / Proveedor privado / Institución pública) y la precarga de COMPLIANCE_SERVICIO_MEDICO_NOMBRE.
- **INC-1:** no es de Axia NOMs sino de Axia RH (mismo criterio de la decisión del usuario del 06/12/2026 para la DNC). Compliance lo lee de Axia RH; Axia NOMs no expone las personas de una investigación ni de un riesgo grave.

Ruta y pendientes (encargo del 05/12/2026): se adopta la ruta de nueve pasos y los pendientes de la corrida 1 (3.3 y 4.3), con dos pendientes nuevos (puestos para exámenes; aspectos del análisis de EPP). Nuevos cálculos NOM030_RUTA_PASO y NOM030_DX_DISPONIBLE.

Escenarios revisados (casos 27 a 40 de la especificación): centro que pasa a ≥100 por personal adscrito en instalaciones de clientes; persona que cambia de centro propio a instalación con el mismo CT_DOMICILIO; análisis de EPP con uso T y su acción concluida o vencida; visita cerrada sin DX firmado; contratista con CT y SV; teletrabajo; puesto con ruido y altura; agente «Por determinar»; persona en teletrabajo con manejo de cargas; proveedor médico privado; petición de personas de un INC-1.

Anteriores, ya en el registro (sección 3.3 y 3.3 bis), sin cambios: responsables con catálogo común; modalidad mixta con AEXIS; formato único de programa; visita de confirmación; P1 a P8; LFT 504 por empresa; medicina del trabajo; acuses de la comisión dentro de DX y PR; TRAMO030 y TRAMO504; C15 y C16; NOM030_PROG_FIN; plan anual y MATRIZ_MES_REGULARIZACION; ACC_ORIGEN; CSH_* derivadas; AEXIS sin voto en la comisión; visita ligada a recorrido (P12); sin AUTORIDAD_INSPECCION; firmas; NOM030_EJECUCION_EXTERNO; aviso de riesgo grave sin restricción de turno; trabajo de pie (v1.1: BIPEDESTACION_CENTRO, aspecto y acción, NOM030_BIPEDESTACION_DX_PR, NOM030_DESTINO_CANALIZACION, FECHA_VIGOR_BIPEDESTACION, C23); regla de PDF del registro sobre el texto de las instrucciones (decisión del usuario del 04/12/2026).

4. DECISIONES QUE CAMBIAN EL REGISTRO (v1.2 aprobada el 18/12/2026)
- Sección 3.3: agregar las decisiones de la sección 3 de este corte.
- Sección 4 (reglas): TRAMO030 con la excepción de instalación de cliente; NOM030_EM_PERIODICIDAD_PUESTO = periodicidad más corta de obligación, sin las buenas prácticas (decisión del usuario del 18/12/2026); ninguna fila de MATRIZ_EXAMENES_NOM sin cotejo.
- Sección 5: variables de la sección 5 de este corte.
- Sección 6 (fuentes): NOM-009, NOM-011 y NOM-036-1 cotejadas en sus numerales de exámenes (18/12/2026, Catálogo Mexicano de Normas).
- Mapa, apartado 6: cerrar los tres encargos de la NOM-030 (06/12, 07/12 y 09/12/2026). Mapa, apartado 4: NOM-017 ↔ NOM-030 con NOM030_DX_DISPONIBLE y ACC_EPP_REF; NOM-037 → NOM-030 con la fila única de requisitos; NOM-030 → Axia Compliance con la matriz de exámenes.
- `axia-compliance/encargos-para-axia-noms.md`: marcar atendidos el del 15/12/2026 (exámenes por puesto) y el del 16/12/2026 (precarga, CENTRO_MEDICINA_MODALIDAD), con la respuesta sobre INC-1.
- Repositorio: sustituir la especificación v1.1 por la v1.2. Los anexos de textos no cambian.

5. VARIABLES
Definición completa en la especificación, sección 13.

Nuevas del 18/12/2026:
- NOM030_RUTA_PASO · sistema (centro) · estado por paso · tablero, bandeja y bloqueos.
- NOM030_DX_DISPONIBLE · sistema (centro y área) · Sí/No · paso 3 de la NOM-017.
- ACC_EPP_REF · fila del programa · referencia opcional a la fila del NOM017-AR con uso T · bloqueo de borrado y avisos a la NOM-017.
- Valor nuevo de DX_ORIGEN: «Análisis de EPP».
- MATRIZ_EXAMENES_NOM (EXN_ID, EXN_NOM, EXN_NUMERAL, EXN_FILA_ID, EXN_POBLACION, EXN_DISPARADOR, EXN_EXAMEN, EXN_MOMENTO, EXN_PERIODICIDAD, EXN_TIPO, EXN_VERIFICACION, EXN_VIGENCIA_DESDE/HASTA) · catálogo de plataforma con vigencia · lo administra AEXIS.
- EXP_EXN, EXP_PUESTOS, EXP_ESTADO, EXP_FUENTE · evento del diagnóstico · bloque de exámenes, sin texto impreso.
- MATRIZ_EXAMENES_PUESTO · derivada (centro y puesto) · sin nombres · hacia Axia Compliance.
- NOM030_EM_PERIODICIDAD_PUESTO · derivada (puesto, empresa) · meses, «Sin periodicidad fijada por las NOMs» o vacío · precarga de COMPLIANCE_EM_PERIODICIDAD.
- CENTRO_MEDICINA_SUBTIPO, CENTRO_MEDICINA_PROVEEDOR, CENTRO_MEDICINA_MEDICO, CENTRO_MEDICINA_CONTRATO · configuración NOMs (centro) · nombres de campos que ya existían · equivalencia de PL-7.
- Tabla de plazos: PERIODICIDAD_NOM009_EXAMEN (12), PERIODICIDAD_NOM011_EXAMEN (12), PERIODICIDAD_NOM011_AUDIOMETRIA_GUIA (6, buena práctica), PERIODICIDAD_NOM036_1_EXAMEN (12) · meses calendario (C16).

Reutilizadas de Axia RH, sin pedir nada nuevo: CT_DOMICILIO, REPSE_LUGAR_TIPO, TELETRABAJO_ACTIVO, ACTIVIDADES_PRINCIPALES.

Cambian: TRAMO030 (excepción de instalación de cliente); BIP_CALZADO (precarga de NOM017_CALZADO_PUESTO).

Anteriores (02/12 y 04/12/2026): sin cambios, según la sección 13 de la especificación.

6. DEPENDENCIAS (encargos que se piden por conducto del Cerebro)
- **Axia Plataforma:** registrar las variables nuevas; catálogo MATRIZ_EXAMENES_NOM con su carga inicial y su administración por AEXIS; equivalencia de PL-7 con los nombres de 3.1; aviso a Compliance cuando cambie una precarga. Siguen los encargos anteriores (firmas, perfiles, calendario, membrete, plan anual, captura móvil sin conexión).
- **Axia Compliance:** leer MATRIZ_EXAMENES_PUESTO y NOM030_EM_PERIODICIDAD_PUESTO; leer INC-1 de Axia RH; (opcional) exponer el avance de sus exámenes periódicos por puesto, sin nombres; considerar la advertencia de periodicidad más larga.
- **Axia RH:** la parte de INC-1 del encargo de Compliance del 16/12/2026 (exponer el aviso a Axia Compliance). Cerebro la redirige.
- **NOM-017 (confirmado en su v1.3, 21/12/2026):** la acción en línea con ACC_EPP_REF en el borrador del programa, el aviso de acción concluida o vencida y la lectura de NOM030_DX_DISPONIBLE.
- **NOM-037:** sin encargos nuevos; la fila N037-13 remite a las acciones de exámenes de la NOM-030.
- **Conversaciones de NOM de los grupos B y C:** entregar sus filas de MATRIZ_EXAMENES_NOM cotejadas (NOM-010, NOM-012, NOM-013, NOM-014, NOM-015, NOM-024 y las demás).
- Siguen igual: ficha de trabajo de pie (lee NOM030_BIPEDESTACION_DX_PR y NOM030_DESTINO_CANALIZACION; coteja el Anexo Único); NOM-002 (plan de emergencias, directorio y acciones EM_*); Axia CYA (CAP-030-01); contrato AEXIS–cliente (6.5 de «Diagnóstico y diseño» y NOM030_EJECUCION_EXTERNO).

7. PENDIENTES
- Filas de exámenes de las NOMs de los grupos B y C, por cotejar con cada NOM.
- El cotejo del 18/12/2026 se hizo sobre los PDF del Catálogo Mexicano de Normas, con lectura asistida; conviene que AEXIS confirme la redacción literal de los numerales antes de la carga en producción.
- Siguen: Anexo Único de bipedestación (lo coteja la ficha); vigencia de los módulos informáticos de la STPS del 9.2 (ningún texto los cita); vigilancia de la NOM-002 y de las NOM del PNIC 2026 (entre ellas la NOM-011, que toca EXN-011-01 y 02).

8. CONTRADICCIONES
- **Resuelta en la v1.2:** «Diagnóstico y diseño», 4.2, contaba en la instalación de cliente al personal asignado a ella; la decisión del usuario del 09/12/2026 lo cuenta en el centro de adscripción. Rige la especificación v1.2.
- **Encargo mal dirigido (no es contradicción de diseño):** Axia Compliance pidió a Axia NOMs el aviso INC-1, que es de Axia RH. Se responde en la especificación, sección 8, y se pide a Cerebro redirigirlo.
- Siguen resueltas y en el registro: C5, C11, C14, C25 y la del diagnóstico emitido por la comisión. Sigue anotada la de las instrucciones del proyecto sobre el PDF (rige el registro).
- Verificado el 18/12/2026 contra el mapa (apartado 6), la revisión de la corrida 4 (sección 3), la especificación de la NOM-017 v1.1 con la nota de Cerebro del 09/12/2026, la de la NOM-037 v1.0, `interfaz-con-axia-cya.md` v1.4 y la especificación de Axia Compliance de exámenes médicos v1.0 (secciones 1.3, 2.2, 9.2 y 14). Sin otras contradicciones.
