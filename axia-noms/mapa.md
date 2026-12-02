# Mapa — Axia NOMs

Lo escribe solo el Cerebro de Axia NOMs. Creado el 15/11/2026; actualizado el 30/11/2026 (cortes de la NOM-030, la NOM-035 y el autodiagnóstico; base común del 17 al 22/11) el 01/12/2026 (corte de la NOM-035, act. 13; base común y diccionario v1.4) y el 02/12/2026 (C15 y C16 aprobadas; Axia Plataforma). Las decisiones viven en `registro-de-decisiones.md`; aquí solo alcance, avance, dependencias, contradicciones, encargos y orden de trabajo.

---

## 1. Alcance de la línea (aprobado el 15/11/2026)

**Entra:** las NOMs de seguridad y salud en el trabajo de la STPS que obligan al centro de trabajo, traducidas a la matriz de obligaciones y, donde la NOM exige documentos, a modelos maestros; el RFSST y la LFT en lo que esas NOMs desarrollan; el autodiagnóstico como puerta de entrada comercial y primera captura del perfil del centro.

**No entra por ahora:** NOMs de producto; NOMs por sector (agrícola NOM-003-STPS-2023, forestal, ferrocarril, minas, construcción, minas de carbón); la elaboración de estudios técnicos de terceros (solo se registran y se alertan); la capacitación (Axia CYA: esta línea dice qué exige cada NOM); las políticas (Axia Compliance: esta línea entrega el contenido mínimo que exige cada NOM).

---

## 2. Catálogo y prioridad (aprobado el 15/11/2026)

Criterio: peso en la inspección (criterio profesional; no hay estadística oficial), alcance, dependencia de Axia RH y estabilidad normativa.

### A. Aplican a todo centro de trabajo

| Prioridad | NOM | Tema | Situación normativa |
|---|---|---|---|
| A1 | NOM-035-STPS-2018 | Factores de riesgo psicosocial | Vigente |
| A2 | NOM-030-STPS-2009 | Servicios preventivos: responsable, diagnóstico, programa | Vigente; cotejada |
| A3 | NOM-019-STPS-2011 | Comisión de seguridad e higiene | Vigente; cotejada (autodiagnóstico) |
| A4 | NOM-002-STPS-2010 | Incendios | Vigente; en modificación (Suplemento PNIC 2026). Se diseña ya |
| A5 | NOM-001-STPS-2008 | Edificios, locales e instalaciones | Vigente; cotejada |
| A6 | NOM-026-STPS-2008 | Colores y señales de seguridad | Vigente; cotejada (autodiagnóstico) |
| A7 | NOM-025-STPS-2008 | Iluminación | Vigente; cotejada (autodiagnóstico) |

### B. Dependen de una condición frecuente

| Prioridad | NOM | Se activa cuando |
|---|---|---|
| B1 | NOM-017-STPS-2024 | Se requiere EPP |
| B2 | NOM-037-STPS-2023 | Hay teletrabajo (umbral en UMBRALES_NOM; medición por confirmar en la LFT 330-A) |
| B3 | NOM-036-1-STPS-2018 | Manejo manual de cargas |
| B4 | NOM-034-STPS-2016 | Laboran personas con discapacidad (campo por cotejar) |
| B5 | NOM-006-STPS-2023 | Manejo y almacenamiento de materiales con maquinaria |
| B6 | NOM-029-STPS-2011, NOM-004-STPS-1999 | Mantenimiento eléctrico; maquinaria y equipo |
| B7 | NOM-018-STPS-2015, NOM-005-STPS-1998 | Sustancias químicas peligrosas |

### C. Agentes o actividades de riesgo (estudio de tercero + registro y alerta)

NOM-009 y NOM-020 (cotejadas); NOM-010, NOM-011, NOM-012, NOM-013, NOM-014, NOM-015, NOM-022, NOM-024, NOM-027, NOM-028 y NOM-033 (campo de aplicación por cotejar antes de escribir sus filas o preguntas).

### D. Fuera de alcance por ahora

NOMs de producto y NOMs por sector.

---

## 3. Avance

| Módulo | Estado | Último corte | Siguiente paso |
|---|---|---|---|
| NOM-035 | **Modelo completo en borrador**, sin preguntas abiertas | 30/11/2026, act. 13 | Revisión final del modelo; después, especificación funcional |
| NOM-030 | Todos los modelos en borrador (D-1, D-2, D-3, DX, PR, RI, IA, CO-2); matriz y motor propuestos | 27/11/2026 | **Revisión del usuario** de los modelos; después, especificación para programación |
| Autodiagnóstico NOMs | Diseño aprobado; banco v1 armado | 27/11/2026, act. 1 | Aprobar reglas; pantallas, informe y aviso del prospecto |
| NOM-019 | Sin iniciar | — | **Siguiente conversación** |
| NOM-002 | Sin iniciar | — | Después de la NOM-019 |
| Contrato AEXIS–cliente | Sin iniciar | — | Abrir cuando cierre la NOM-030 (apartado 6) |
| Resto | Sin iniciar | — | Apartado 7 |

---

## 4. Dependencias

**Con Axia RH**
- Catálogo único de centros (CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_REGISTRO_PATRONAL), catálogo de clientes REPSE, turnos, sindicato y plantilla (PLANTILLA_NUM por empresa, CENTRO_PLANTILLA_NUM por centro, ambas con relación vigente e incluidas las suspendidas).
- Eventos de baja y de cambio de centro (NOM-030 y NOM-035).
- Atributos de puesto: PUESTO_CRITICO_SEGURIDAD, PUESTO_RIESGO_EMBARAZO_LACTANCIA, PUESTO_VEDADO_MENORES, PUESTO_TIPO_NOM035, clasificación base o confianza.
- Teletrabajo: TELETRABAJO, TELE_DIAS, TELETRABAJO_ACTIVO y PORC_TIEMPO_DOMICILIO (el atributo de puesto «teletrabajo permitido» se eliminó el 13/11/2026), módulo T y carta responsiva para la NOM-037.
- RIT: arts. 11, 54, 55, 58 a 62, 65, 67 y 72.
- Variables comunes de comisiones (DESIGNACION_OBRERA, NUM_REPRESENTANTES_POR_PARTE, REPRESENTANTES_SUPLENTES) para la NOM-019.
- COMPETENCIA para el ámbito federal o local. AUTORIDAD_INSPECCION se eliminó el 01/12/2026: los documentos dirigidos a la autoridad usan texto fijo («la Inspección del Trabajo competente»).
- CENTRO_PLANTILLA_NUM y PERSONA_CENTRO_HISTORIAL (30/11/2026) para los tramos por centro; CT_DOMICILIO es el centro de adscripción y el conteo va por lugar de prestación titular (instalación del cliente REPSE, si aplica).
- INC-1 (aviso de accidente de trabajo): alimenta la investigación de accidentes de la comisión (NOM-019). Usarlo en el diagnóstico de la NOM-030 es buena práctica, no obligación (el 6.1 no exige estadísticas).
- Firma electrónica: la designación de la NOM-030 entra con los códigos NOM030-D1, NOM030-D2 y NOM030-D3 (sección 11 de la especificación); el representante del externo firma con e.firma o de forma autógrafa.
- Tabla de cifras con vigencia (UMA y multas de la LFT) para el autodiagnóstico.

**Con Axia Plataforma (a cargo de Giorgio, desde el 02/12/2026)**
- Usuarios, perfiles y permisos (incluidos el usuario maestro de AEXIS y los perfiles de cada NOM); acceso por producto contratado.
- Firma electrónica (designaciones NOM030-D1 a D3 y las que pidan la NOM-019 y demás módulos).
- Reglas de pantallas y documentos (PDF, hoja membretada de AEXIS, formato de moneda, solo se pregunta lo que el sistema no sabe), notificaciones y tareas programadas, bitácora, lista de datos sensibles y mecanismo de conservación.
- Encargos en `encargos-para-axia-plataforma.md` (seis del 02/12/2026).

**Con Axia Compliance**
- Política de prevención de riesgos psicosociales (NOM-035, 5.1) para el expediente de inspección; mecanismo de quejas (8.1 b; nombre canónico pedido, provisional COMPLIANCE_MEDIO_QUEJAS); protocolo de violencia laboral (8.2 g) y lineamiento contra la discriminación (8.2 a 2); señal S-5 del autodiagnóstico.
- Política de trabajo híbrido y teletrabajo (contenido que exige la NOM-037).
- Políticas de exámenes médicos y de alcohol y drogas (NOM-030, 5.4): debe exponer COMPLIANCE_POLITICA_ADICCIONES.

**Con Axia CYA**
- Capacitación que exige cada NOM (NOM-030, 4.7; brigadas; EPP; comisión) y DC-3 y DC-4 (autodiagnóstico I-T-2).
- DNC al menos cada dos años (NOM-035, 8.2 i) 3).

**Internas**
- NOM-035 → NOM-030: agregados por centro al diagnóstico; programa de intervención referenciado.
- NOM-019 → NOM-030: integrantes de la comisión (CSH_*), recorridos e investigaciones; recepción del diagnóstico y el programa.
- NOM-002 → NOM-030: plan de atención a emergencias y directorio que cita RI; acciones de emergencia del programa.
- NOM-017 → NOM-030: EPP desde las acciones del programa.
- Autodiagnóstico → motor de aplicabilidad y matriz (PERFIL_SST_CENTRO); enlace con el autodiagnóstico REPSE (contratistas).
- Carga de plantilla (NOM-035) → todas las NOMs en modalidad 2.
- Contrato AEXIS–cliente → NOM-030, NOM-035 y carga de plantilla.

---

## 5. Contradicciones

| # | Contradicción | Estado y solución |
|---|---|---|
| C1 | Variables de empresa propias de la línea | **Resuelta** (15/11/2026): configuración propia de Axia NOMs, anotada en la base común el 17/11/2026 |
| C2 | La comisión de seguridad e higiene salió de Axia RH, pero el RIT remite a ella (arts. 11, 54, 55, 62) | El módulo NOM-019 es dueño de la comisión. Axia RH conserva la remisión del RIT; si el módulo exige otro texto, se pedirá por encargo |
| C3 | Criterio común de comisiones de Axia RH (DESIGNACION_OBRERA: designación o elección; sin votación con sindicato) frente a lo que exija la NOM-019 para designar a la representación de los trabajadores | Verificar en la conversación de la NOM-019. Si la NOM exige otra cosa, rige para esta comisión y se informa a Axia RH |
| C4 | La política de prevención del usuario atribuye la investigación de quejas a las «Comisiones Mixtas»; el RIT la asigna al Comité de Integridad y Disciplina | Abierta. Propuesta: la política se ajusta al RIT (investiga el Comité de Integridad, de Axia Compliance); la comisión de seguridad e higiene no investiga quejas de violencia |
| C5 | RIT, art. 61: expediente clínico durante la relación y 2 años después (decisión del usuario del 12/11/2026) frente a la NOM-004-SSA3-2012, 5.4: mínimo 5 años desde el último acto médico, a cargo del prestador que genera el expediente | **Resuelta** (30/11/2026, decisión del usuario): art. 61 sin cifra, con remisión a la norma sanitaria; RH solo recibe el resultado de aptitud; fila en la tabla de conservación; ajuste del aviso de privacidad de personas trabajadoras. Encargo enviado a Axia RH el 30/11/2026 |
| C6 | «Axia Capacitación» frente a «Axia CYA» | **Resuelta:** se usa Axia CYA |
| C7 | Comisión mixta de capacitación, SIRCE y DC-1 entre Axia RH y Axia CYA | **Resuelta** por Axia RH el 15/11/2026: pasan a Axia CYA |
| C8 | **Clientes sin Axia RH (modalidad 2).** El corte de la NOM-035 propone una «configuración mínima de empresa en Axia NOMs con el mismo modelo de datos de Axia RH», y la regla de carga ya aplica a todas las NOMs. Choca con la regla de que las variables de empresa, organigrama y alta pertenecen a Axia RH | **Resuelta** (30/11/2026, aprobada por el usuario): se comparte solo la **capa de datos** (mismas tablas y nombres del diccionario único), no las funciones de Axia RH. El cliente sin Axia RH no ve pantallas, módulos ni documentos de Axia RH; solo la carga de plantilla y, dentro de Axia NOMs, la consulta de su plantilla y centros. Se llenan solo los campos que trae la carga o que exigen las NOMs contratadas. Acceso por producto contratado. Si después contrata Axia RH, los datos se completan sin recaptura. Encargo enviado a Axia RH el 30/11/2026. CARGA_MAPEO_NOMINA y CARGA_CLAVE_UBICACION quedan en la configuración NOMs (empresa) |
| C9 | El corte de la NOM-035 listaba seis variables de la línea como encargos a Axia RH | **Resuelta** (act. 13, 30/11/2026): están en la configuración NOMs (empresa) |
| C10 | El corte de la NOM-035 usaba CENTRO_TRABAJO_NOMBRE y CENTRO_TRABAJO_DOMICILIO | **Resuelta** (act. 13): alineado con el diccionario único v1.2 |
| C11 | RFSST 48, fr. II («Programa» sin umbral) frente a NOM-030, 4.4.1 («relación» en centros con menos de 100) | **Resuelta** por el formato único de programa (16/11/2026) |
| C12 | Documentos anteriores del usuario: la comisión emitía el diagnóstico y designaba al responsable | **Resuelta** en D-1 a D-3 y DX: designa el patrón, elabora el responsable, la comisión recibe |
| C13 | Las instrucciones del proyecto Axia NOMs dicen «PDF generado en el servidor»; la base común cambió el 22/11/2026 a la impresión del navegador, sin encabezado ni pie | **Resuelta** (30/11/2026): rige la base común; el usuario actualiza el renglón de las instrucciones del proyecto |
| C14 | El mapa atribuía a la NOM-030 «estadísticas del diagnóstico» que el 6.1 no exige | **Resuelta:** pasa a buena práctica (apartado 4) |
| C15 | Hoja membretada de AEXIS frente a la convención de la familia | **Resuelta** (02/12/2026, aprobada por el usuario): membrete solo en lo que AEXIS emite como trabajo propio; sin marca lo que la Empresa emite, adopta, firma o exhibe como suyo; Axia nunca. Registro, sección 2. Implementación: encargo a Axia Plataforma |
| C16 | Reglas comunes candidatas de la NOM-035 | **Resueltas** (02/12/2026, aprobadas por el usuario): periodicidades por mes calendario con aviso el día exacto; NOMS_DIAS_AJUSTE_TRAMO única; reportes de lo general a lo particular. Registro, sección 2 |
| C17 | `axia-compliance/README.md` aún dice «expediente clínico durante la relación y 2 años después (RIT, arts. 59 y 61)», ya superado por C5 | Avisar al Cerebro de Axia RH (redactó ese README) para corregirlo |

---

## 6. Encargos vigentes por conversación

| Conversación | Encargo |
|---|---|
| NOM-035 | Revisión final del modelo completo. Aplicar C15 y C16 (aprobadas el 02/12/2026): NOMS_DIAS_AJUSTE_TRAMO en lugar de NOM030_DIAS_AJUSTE_TRAMO; la matriz de permisos y los perfiles generales los define Axia Plataforma. Revisar contra el diccionario v1.4 (CT_DOMICILIO es el centro de adscripción; el conteo va por lugar de prestación). C4 al revisar la política. Después, especificación funcional |
| NOM-030 | Esperar la revisión del usuario. Antes de la especificación: TRAMO030 desde CENTRO_PLANTILLA_NUM y TRAMO504 desde PLANTILLA_NUM (ambas incluyen a las suspendidas; confirmar que ese criterio sirve para la NOM-030 o pedir otro); códigos de firma NOM030-D1, NOM030-D2 y NOM030-D3; aplicar C15 (informe anual con membrete solo si el responsable es AEXIS; los demás modelos sin marca) y C16 (periodicidades por mes calendario; NOMS_DIAS_AJUSTE_TRAMO); ningún modelo usa AUTORIDAD_INSPECCION |
| Autodiagnóstico NOMs | Aprobación de R03, R04, R05, R09, R10, R11 y R15; cotejos de su sección 7; pantallas, informe y aviso de privacidad del prospecto |
| NOM-019 | Sin AUTORIDAD_INSPECCION (texto fijo y COMPETENCIA). Confirmar los recorridos de verificación que cita la acción D02 de la NOM-035. Diagnóstico por numeral: tramos de plantilla, integración, designación (C3, con las variables comunes de comisiones), recorridos, actas, investigación de accidentes (INC-1). Ser la fuente de CSH_* y de la recepción del diagnóstico y el programa de la NOM-030 (bloque de acuses, sin acta aparte). Resolver 6.4 y 6.5 de la NOM-035. Confirmar en fuente oficial si su revisión sistemática de 2026 la confirmó |
| NOM-002 (por abrir) | Numerales vigentes en la matriz; señalar lo que podría tocar la modificación (Apéndice A y mecanismo que cita RI, 5.3 de la NOM-030); aportar el plan de atención a emergencias y el directorio que cita RI |
| Contrato AEXIS–cliente (por abrir) | Contenido acumulado: encargo de datos, respaldo, confidencialidad y devolución (NOM-035); entrega de plantilla y descarte de columnas (modalidad 2); designación de AEXIS como responsable externo con el 6.5 de «NOM-030 - Diagnóstico y diseño» (4.1 y 4.2, titular y suplente, límites, visita de confirmación por diagnóstico, obligación de la Empresa de dar acceso); revisar si AEXIS requiere registro REPSE según cómo preste el servicio |
| Encargos para Axia RH | Los cinco del 30/11/2026, atendidos el mismo día. El del 01/12/2026 (usuario maestro de AEXIS) se redirigió a Axia Plataforma el 02/12/2026 |
| Encargos para Axia Plataforma (Giorgio) | Seis del 02/12/2026 en `encargos-para-axia-plataforma.md`: hoja membretada, usuario maestro, perfiles, datos sensibles, notificaciones y tareas programadas, funciones de plataforma de la NOM-035 |
| Encargos para Axia Compliance (por conducto del usuario; la línea aún no tiene registro ni archivo de encargos) | (1) Nombre canónico del medio de quejas y denuncias (NOM-035, 8.1 b), provisional COMPLIANCE_MEDIO_QUEJAS. (2) Exponer COMPLIANCE_POLITICA_ADICCIONES (Sí/No, política vigente) para el programa de la NOM-030. (3) La política de prevención de riesgos psicosociales (5.1) para el expediente de inspección de la NOM-035, resolviendo C4 |

---

## 7. Orden de trabajo (aprobado el 15/11/2026; avance al 30/11/2026)

1. ~~NOM-030 con la matriz y el motor~~ — modelos en borrador; falta la revisión del usuario.
2. **NOM-019** — siguiente.
3. NOM-035, especificación funcional (en paralelo).
4. NOM-002.
5. NOM-017 y NOM-037.
6. NOM-001, NOM-026 y NOM-025.
7. Grupo B restante y grupo C como filas de la matriz.

El autodiagnóstico (no previsto en el orden original) avanza en paralelo; depende del motor y de la matriz de la NOM-030.

---

## 8. Vigilancia normativa (al 30/11/2026)

| Tema | Situación | Efecto |
|---|---|---|
| NOM-002-STPS-2010 | Modificación inscrita en el Suplemento del PNIC 2026 (DOF 26/08/2026), ago-dic 2026; toca el mecanismo que cita el 5.3 de la NOM-030 | Numerales en la matriz |
| PNIC 2026 (STPS) | Modificación de las NOM-005-STPS-1998, NOM-011-STPS-2001, NOM-014-STPS-2000 y NOM-032-STPS-2008; tema «Factores de riesgo ergonómico - Identificación, prevención y seguimiento»; PROY-NOM-004-STPS-2020 (avance 80%). La NOM-030 no está inscrita | Filas del motor de aplicabilidad |
| PROY-NOM-005-STPS-2025 | Publicado el 29/09/2026; sustituirá a la NOM-005-STPS-1998 | Grupo B7 |
| PROY-NOM-032-STPS-2026 | En proyecto | Fuera de alcance |
| NOM de riesgos por cambio climático | Acordada por el comité (26/05/2026); propuesta para el PNIC 2027 | Vigilar |
| NOM-017-STPS-2008 | Sustituida por la 2024, pero NOM-006-STPS-2023 y NOM-029-STPS-2011 aún la citan | Los módulos citan la 2024 |
| Reforma de igualdad sustantiva (DOF 15/01/2026) | Capacitación en prevención de la discriminación y la violencia contra las mujeres | Axia CYA y Axia Compliance; la NOM-035 remite |
| LFT | Última reforma DOF 14/05/2026 (incluye la de jornada, DOF 01/05/2026) | Cotejada por la NOM-030 |
| NOM-019-STPS-2011 | Una fuente no oficial afirma que su revisión sistemática del 13/05/2026 la confirmó sin cambios | Confirmar en su conversación |
