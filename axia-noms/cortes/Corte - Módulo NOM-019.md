# Corte - Módulo NOM-019 (27/12/2026, actualización 17)

**Actualización 17 (27/12/2026, Cerebro):** Encargo de Axia Compliance del 27/12/2026, con aprobación final del usuario el 27/12/2026 (PR 221). El botón «Canalizar» pregunta antes de enviar «¿Los hechos te señalan a ti?». Con Sí, ofrece primero que la persona lo escriba en el canal o que lo reciba alguien más; si aun así lo registra el integrante señalado, se envía igual y ve solo el folio. La respuesta la ve solo la Unidad de Atención y no se guarda en CSH_CANALIZACION. Variables: ninguna propia; captura COMPLIANCE_QUEJA_REGISTRA_SENALADO, de Axia Compliance. CANAL_DENUNCIAS sustituye la mención provisional COMPLIANCE_MEDIO_QUEJAS. La especificación sigue en v1.2, con Nota de Cerebro (sección 12; casos 45 y 46). Sin pendientes ni contradicciones. Lo demás, igual.

**Nota (23/12/2026, Cerebro):** Decisión del usuario: el cuerpo de los documentos se imprime justificado; los títulos y subtítulos conservan su formato. Quedó en el apartado 0 de la especificación, sin versión nueva y sin cambiar ningún texto. Dependencia: Axia Plataforma, que lo aplica en el generador de documentos.

**Nota (23/12/2026, Cerebro):** El encargo de Axia Compliance sobre diagrama y documentos de referencia no cambia este módulo: sus documentos son actas, nombramientos, constancias, calendarios y avisos, que no los llevan (aprobado por el usuario (23/12/2026)).

**Actualización 16 (23/12/2026, Cerebro):** Nota en la especificación, que sigue en v1.2, por el encargo de Axia Compliance del 22/12/2026. Las propuestas de la comisión sobre pausas y rotación de tareas son una CSH_MEDIDA con respuesta CSH-9, sin otro registro. Tras un accidente, la comisión recibe la conclusión y las correcciones de la revisión de Recursos Humanos sobre fatiga, nunca los avisos de una persona. Sin variables nuevas. Lo demás, igual que en la actualización 15.

**Actualización 15 (21/12/2026, Cerebro):** El usuario dio la **aprobación final** a la especificación v1.2, a los modelos y a las decisiones de este módulo. Las marcas «provisional» junto a una aprobación o decisión de este corte son históricas. No cambia ningún contenido.

**Actualización 14 (21/12/2026, Cerebro):** CSH_PLANTILLA_CENTRO lee PLANTILLA_CENTRO_ADSCRIPCION (diccionario v1.27, 6), que Axia Plataforma ajustó a la regla de esta línea (C38 resuelta); ya no se calcula en el módulo. La NOM-017 v1.3 y la NOM-037 v1.2 ya usan CSH_MED_EPP, CSH_PUB_DISTANCIA_*, CSH-11 y CSH-12. La especificación sigue en v1.2, con Nota de Cerebro. Lo demás, igual que en la actualización 13.

1. DOCUMENTO: Diseño del módulo NOM-019-STPS-2011 (constitución, integración, organización y funcionamiento de la comisión de seguridad e higiene): diagnóstico por numeral, depuración, propuestas, ciclo de vida, documentos, filas de la matriz, escenarios e impacto en el sistema. Documentos de trabajo: «NOM-019 - Diagnóstico y diseño», «NOM-019 - Depuración de los documentos del usuario», «NOM-019 - Comisión en la plataforma», «NOM-019 - Modelos de integración de la comisión» (ajustado el 18/12/2026), «NOM-019 - Modelo de nombramiento y constancia de integrante», «NOM-019 - Modelos de operación de la comisión» (ajustado el 18/12/2026) y «NOM-019 - Especificación para programación» (**v1.2, 18/12/2026**), documentos del proyecto.

2. ESTADO: Modelo terminado y aprobado (02/12/2026). **Aprobación final del usuario al modelo y a la especificación v1.2 el 21/12/2026.** Especificación v1.0 definitiva (02/12/2026); v1.1, trabajo de pie, con visto bueno del usuario (05/12/2026). **Especificación v1.2 emitida el 18/12/2026** con los siete encargos del mapa del 06/12 al 13/12/2026 (revisión «encargos al 18/12/2026», sección D) y el de todas las NOM (ruta, pendientes y filas de capacitación); trae su tabla de cambios. El usuario aprobó el 18/12/2026 (provisional) CSH-12 (acta de hechos) y la regla de que el personal de instalaciones de clientes no sea candidato. También aprobó CSH-11 (acta de sesión) en la tarjeta de decisión. El usuario aprobó la v1.2 en conjunto el 18/12/2026. Fuentes: las de la actualización 12 (NOM-019 cotejada literalmente el 02/12/2026; RFSST; LFT, última reforma DOF 14/05/2026; disposiciones de bipedestación del DOF 03/12/2026). Para las interfaces nuevas se tomaron los numerales tal como los cotejaron las conversaciones de la NOM-017 (NOM-017-STPS-2024, 5.3 a) 4 y 4.5 de su diagnóstico) y de la NOM-037 (4.17, 4.27, 5.3 a 5.5, 5.12 y 5.14); esta conversación no los volvió a cotejar.

3. DECISIONES NUEVAS
Del 18/12/2026 (especificación v1.2; aplicación de encargos ya decididos por el usuario o por Cerebro, salvo lo marcado «propuesta»):
- Corrida 2, sección 5: la Empresa no justifica a sus representantes; se elimina CSH_EMP_FUNCIONES; CSH-3, acuerdo PRIMERO, con «Cargo en la comisión» y remisión a las funciones del acuerdo TERCERO (5.2).
- Corrida 4, 4.4: fotografía de la publicación opcional y recomendada (CSH_FOTO_PUBLICACION; frase condicionada en la constancia; la 5.1.5 exige solo la constancia firmada) y cinco validaciones de fechas de la convocatoria (5.1.7).
- C27 aplicada: validación 5.1.4 con PORC_TIEMPO_DOMICILIO = 100; facilidades del 5.14 como videollamada en sesiones y asamblea (CSH-3, acuerdo SÉPTIMO e; CSH-1 B; CSH-2 A) y tiempo dentro de la jornada.
- Corrida 5: CSH-1 B registra el envío al personal a distancia (CSH_PUB_DISTANCIA_MEDIO y CSH_PUB_DISTANCIA_FECHA); la fila N037-16 se lee de ahí (con sindicato sigue manual).
- NOM-037: en la bandeja de la comisión, «Revisa el lugar de teletrabajo» (sin fecha límite, un solo recordatorio; firma un integrante de cada representación; nunca la persona evaluada), acuse de NOM037-IR por cualquier integrante, AV-1 y AV-3 como notificación (el de hecho grave sin tipo ni descripción), acceso al 5.12 en pantalla con bitácora. Las pantallas siguen siendo las de la NOM-037. Investigación de accidentes en teletrabajo a distancia, con visita solo con autorización escrita; CSH-6 sin domicilio.
- **Aprobada por el usuario (18/12/2026, provisional; tarjeta de decisión):** acta de sesión CSH-11 para los acuerdos que mandan otras NOMs, con ordinal; primero, la adopción de la lista de la NOM-037. Sin calendario, recordatorio ni alerta (criterio del usuario: lo operativo no se programa). Los acuerdos de otras NOMs se aprueban o se posponen; no se editan en la sesión. Alternativa no recomendada: apartado en CSH-5, que haría esperar la adopción hasta el siguiente recorrido.
- NOM-017: pendiente «Da tu opinión sobre el equipo de protección elegido» con respuestas individuales (como decidió la NOM-017 v1.1); los integrantes consultan el análisis y la propuesta; PV-017-01 a 10 en CSH_PUNTOS_VERIFICACION (04 y 05 solo en áreas de uso obligatorio); marca CSH_MED_EPP para que la NOM-017 revalide su análisis.
- N3.1 aplicada: sin comisión, filas, tarjeta ni recorridos en instalaciones de clientes; CSH_PLANTILLA_CENTRO suma al personal adscrito que trabaja en instalaciones de clientes (TRAMO019 y mayoría); sus reportes se transmiten como medida «Gestionar con el cliente»; sus accidentes los investiga la comisión de adscripción; las medidas de la instalación no van al programa de la NOM-030 (no aplica ahí); el riesgo grave en la instalación avisa a RH sin el procedimiento RI.
- **Aprobada por el usuario (18/12/2026, provisional):** el personal de instalaciones de clientes vota o firma, pero no puede ser candidato (7.2; mismo criterio que C27).
- **Aprobada por el usuario (18/12/2026, provisional):** CSH-12, acta de hechos sobre la representación de las personas trabajadoras (convocatoria sin resultado; solo personal de confianza; nadie trabaja en el centro), que el diagnóstico ya preveía y la NOM-037 cita; estado «Sin representación posible»; no cumple N019-01 ni N019-06; aviso a RH cuando aparece una persona elegible.
- Ruta de siete pasos y tipos de pendiente con la forma de la corrida 1; filas CAP-019-01 y CAP-019-02 sin cambios.

Vigentes de cortes anteriores:
Decisiones del usuario (02/12/2026; definitivas desde la aprobación de la especificación v1.0, salvo la revisión final de la línea). Las marcas «provisional» que siguen son históricas:
- Modelo terminado; se prepara la especificación para programación v1.0.
- Encargo del mapa aplicado:
  - C18: se mantiene CSH_DIAS_AJUSTE_TRAMO;
  - plan anual de cumplimiento: entran las filas N019 no cumplidas y el ajuste de tramo; las periodicidades al día no entran; la referencia para advertir de cada pendiente está en la especificación, sección 7.2;
  - C16: periodicidades por mes calendario (vencen el último día del mes ancla + N, con aviso el día exacto). Aplica a recorridos ordinarios (sustituye la regla de «uno por trimestre calendario»), seguimiento de medidas, capacitación anual, periodo de nombramientos (CSH_PERIODO_FIN = fin de mes), conservación y dictamen;
  - tabla de plazos con columna «Unidad de cómputo».
- Plazos en días (decisión del usuario, 02/12/2026; el Cerebro la adoptó como regla de toda la línea, C23): los plazos que la NOM fija en días se cuentan en días naturales, por ser cortos y vitales para cumplir: constitución en 90 días (RFSST 47), programa en 30 días (9.3, a la constitución y anual) y recorrido extraordinario en 30 días (9.9).
- La Empresa solo convoca y da el lugar; las personas trabajadoras eligen la mesa de su asamblea. El modelo anterior, en que el representante legal la presidía, se abandona.
- Sin sindicato, la mayoría se acredita por dos vías: asamblea con quórum de más de la mitad de las personas trabajadoras **del centro**, o firmas de conformidad de más de la mitad (completa P4).
- Se elimina la constancia de recorridos; el índice lo genera EXP-019.
- (02/12/2026) Se elimina de los documentos y del diseño toda mención al uso del celular o dispositivo personal; CSH_DISPOSITIVO se sustituye por CSH_MODO_CAPTURA (Plataforma / Papel). Riesgo explicado una vez (LFT 132, fr. III: el patrón proporciona los útiles e instrumentos necesarios para el trabajo); no se vuelve a plantear.
- La constancia de publicación se integra a la convocatoria en un solo documento (CSH-1), con plazo interno de publicación CSH_DIAS_PUBLICACION_CONVOCATORIA.
- Cada integrante recibe un documento personal de su designación en la hoja membretada de la Empresa (BP; CSH-10). Diseño aprobado (02/12/2026):
  - dos variantes: «Nombramiento» para la representación de la Empresa y «Constancia de integración» para la de las personas trabajadoras, en la que la Empresa solo hace constar una designación ajena, para no contradecir la no intervención;
  - se emite al firmarse CSH-3 y lleva acuse;
  - no modifica condiciones de trabajo ni promete inamovilidad;
  - la garantía de no represalia va solo en la variante B;
  - sin fila propia en la matriz.
- Los recorridos, la investigación de accidentes y la capacitación de la comisión se operan en la plataforma de la familia Axia. Cada integrante es usuario y recibe sus tareas con guía paso a paso. Diseño **aprobado (02/12/2026, provisional)** en el documento «NOM-019 - Comisión en la plataforma»:
  - perfiles INTEGRANTE_CSH, con permisos por cargo, y ASESOR_CSH (sin firma ni voto);
  - bandeja de tareas;
  - recorrido guiado en celular, con modo sin conexión, lista de verificación desde el catálogo CSH_PUNTOS_VERIFICACION y acta automática con firma FES;
  - investigación guiada en siete pasos, con prueba del 5.9 y versión de difusión sin identificar a la persona;
  - inducción y curso anual en línea con Axia CYA; los temas 10.2 e) y f) los imparte AEXIS según las NOMs del centro;
  - reportes por QR;
  - asistente con IA opcional, limitado a un catálogo cerrado.

  Reglas de ese diseño (aprobadas): las notificaciones solo llegan dentro del turno (LFT 510); la guía nunca fija prioridades, consensos ni causas.
- El programa anual de recorridos se arma en una vista de calendario visual, tipo Google Calendar, y puede conectarse con los calendarios de los integrantes (solicitud del usuario). Diseño **aprobado (02/12/2026, provisional)** en el apartado 7 de «NOM-019 - Comisión en la plataforma»:
  - CSH-4 sigue siendo la evidencia y se genera del calendario;
  - vistas de año a semana, con colores por tipo de evento, arrastrar y soltar y sugerencia inicial de fechas que respetan la periodicidad;
  - reglas: no presentar con un intervalo entre recorridos mayor que la periodicidad por mes calendario (C16); turnos de los convocados a la vista (LFT 510); extraordinarios solo dentro de su plazo; bitácora de cambios; versión nueva de CSH-4 con acuse si un cambio rompe la periodicidad o se cancela un recorrido;
  - conexión por fases: invitación por correo y suscripción desde el lanzamiento, conexión de cuenta de Google o Microsoft 365 (solo para crear eventos y consultar disponibilidad) después;
  - la conexión es voluntaria, la plataforma manda, el evento externo lleva datos mínimos y el acceso se retira al dejar la comisión;
  - el calendario se propone como componente común de la familia.

Encargo del mapa del 03/12/2026, trabajo de pie (aplicado el 04/12/2026, especificación v1.1; **pendiente del visto bueno del usuario**):
- Reporte «Falla de asiento o de área de descanso» (QR o integrante), solo en centros con HAY_BIPEDESTACION = Sí. La comisión solo transmite (disposiciones, Sexta, c): un integrante lo confirma y se crea una CSH_MEDIDA con origen «Reporte», prioridad Alta por omisión y fundamento obligatorio (sin «No procedente»); la Empresa responde con CSH-9 (origen «Reporte»); la comisión verifica en el siguiente recorrido. Si la comisión lo descarta, motivo obligatorio. No abre extraordinario salvo que la comisión lo califique así (9.9 c). Aviso si no se transmite en CSH_ALERTA_DIAS.
- Puntos BIP-1 (asiento en el puesto), BIP-2 (estado de asientos y fallas atendidas), BIP-3 (área de descanso con asientos suficientes en el lugar acordado) y BIP-4 (señalización; solo desde el 03/03/2027, Quinta, fr. X). Fundamento con vigencia: LFT 132, fr. V, hasta el 02/03/2027; desde el 03/03/2027, además, las disposiciones.
- CSH-5 no cambia: las disposiciones nuevas no piden asentar el trabajo de pie en las actas de la comisión.
- La comisión no fija frecuencia ni duración de descansos, no recibe molestias de salud (la canalización médica es de la Empresa, Quinta, fr. XI) y no acuerda el lugar de descanso (Comisión Mixta del RIT).
- El módulo entrega a la ficha de trabajo de pie CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS para su punto 5.
- Fundamentos obligatorios para P6: se agregan la LFT y las disposiciones de bipedestación.

Propuestas P1 a P12, **aprobadas por el usuario (02/12/2026, provisionales)**:
- P1: TRAMO019 (<15 / ≥15) con el mismo conteo de la NOM-030 (CENTRO_PLANTILLA_NUM); al llegar a 15, reintegración en plazo interno CSH_DIAS_AJUSTE_TRAMO; al bajar, no cambia nada.
- P2: fin de periodo a los dos años con alerta y alternancia propuesta de coordinador y secretario (9.1); periodo de dos años también en centros de menos de 15 (BP).
- P3: CSH_REPRESENTANTES_POR_PARTE por centro; 1 con <15; mínimo recomendado 2 con ≥15 (por el 9.2); paridad obligatoria (LFT 509).
- P4 (resuelve C3): se reutiliza DESIGNACION_OBRERA; sin sindicato, el acta acredita el respaldo de más de la mitad de las personas trabajadoras del centro (firmas o participación); si no, marca «Sin mayoría acreditada» con alerta, sin bloquear; con sindicato, oficio sindical. Solo personas que laboran en el centro (7.2) y nunca de confianza (LFT 183). Sin suplentes (9.2).
- P5: solicitud del 5.3 con acuse obligatoria antes del acta; la designación patronal (5.2) va dentro del acta con las funciones que la motivan.
- P6: registro único de medidas: la Empresa responde Aceptada (entra al programa de la NOM-030 con origen «Comisión»), Alternativa equivalente o No procedente (motivadas); sin «No procedente» si la medida cita una obligación normativa; seguimiento trimestral e inciso k) del acta desde ese registro.
- P7: disparadores automáticos del recorrido extraordinario (9.9): defunción o incapacidad permanente, cambio de instalaciones o procesos, reporte calificado por la comisión.
- P8: INC-1 abre la investigación; entrega de la información del 5.9 con acuse; formato basado en la Guía I sin salario, NSS, domicilio, teléfono ni beneficiarios.
- P9: avisos de difusión generados por el sistema (integrantes con puesto, turno y área; resultados; medidas), sin identificar a la persona accidentada.
- P10 (resuelve 6.4 y 6.5 de la NOM-035 y C4): la comisión solo canaliza (al mecanismo de quejas o al responsable de la NOM-035) en CSH_HORAS_CANALIZACION; en su expediente solo queda folio y fecha; confidencialidad en el acta.
- P11: inducción inmediata como tarea del alta de integrante; programa anual de capacitación con temas del 10.2, impartido por Axia CYA; responsable del programa designado por la Empresa.
- P12 (estratégica): visita de confirmación de la NOM-030 coincidente con un recorrido ordinario, AEXIS como asesor sin voto.
- (02/12/2026, aprobada con los modelos CSH-1 a CSH-3) La Empresa no firma CSH-2. La marca «Sin mayoría acreditada» no se imprime: la variante de asamblea deja los números y la de firmas solo admite a quien supera la mitad. El personal de confianza vota o firma, pero no es candidato. Quien entra por sustitución concluye el periodo en curso. Las actas de actualización repiten la integración completa. El representante de la Empresa firma CSH-3 por la designación patronal y las garantías, aunque no integre la comisión. Fundamento impreso: solo LFT 509 y NOM-019.
- (02/12/2026, aprobada con los modelos CSH-4 a CSH-9) El acta de recorrido conserva la estructura del usuario y agrega lugar de cierre, firma de todos los participantes, consenso y entrega a la Empresa; el cuadro mensual de causas se sustituye por la referencia a las investigaciones. Prioridades Inmediata / Alta / Media / Baja. La investigación omite salario, NSS, CURP, domicilio, teléfono, beneficiarios, edad y sexo, y no acepta la culpa individual como única causa. La difusión de investigaciones no identifica a la persona y publica la fecha solo por mes. El programa de capacitación imprime siempre los ocho temas del 10.2 y lo aprueba la Empresa. La relación de recorridos se genera en EXP-019.
- Criterio (lectura propia, sin propuesta que aprobar): AEXIS no integra la comisión (LFT 11 y 7.2); asesora sin voto. Cierra el pendiente del 6.3 del documento de la NOM-030.

4. DECISIONES QUE CAMBIAN EL REGISTRO
- Mapa, apartado 6, NOM-019: los encargos del 06/12 (NOM-017; representación de la Empresa), 07/12 (NOM-037; corrida 4, 4.4), 08/12 (NOM-037 v1.0), 09/12 (N3.1) y 13/12/2026 (corrida 5) quedan **atendidos en la especificación v1.2** (18/12/2026), aprobada por el usuario el mismo día (provisional). También el de todas las NOM (ruta, pendientes y MATRIZ_CAPACITACION_NOM) para la NOM-019.
- Especificaciones, README: NOM-019 v1.2; la v1.1 queda en el historial. Anexos de la NOM-019: sustituir «Modelos de integración» y «Modelos de operación» por los del 18/12/2026. Las copias del repositorio de «Modelos de integración» (CSH-3, SÉPTIMO d) y de «Modelo de nombramiento y constancia» (CSH-10, punto 3) traen frases sobre el «dispositivo propio» que el usuario mandó quitar el 02/12/2026; rigen las del proyecto.
- Corrida 4, sección 6: la NOM-019 v1.2 ya existe; la adopción de la lista pasa a CSH-11 cuando el usuario la apruebe.
- NOM-037 (para su siguiente versión): donde cita «acta de sesión» y «acta de hechos de la NOM-019», leer CSH-11 y CSH-12; N037-16 se lee de CSH_PUB_DISTANCIA_*; N037-05 se cumple al firmarse CSH-11.
- NOM-017: la opinión de la comisión y los PV-017 están en la NOM-019 v1.2 (3.17); la NOM-017 recibe el evento de revalidación con CSH_MED_EPP.
- Contrato AEXIS–cliente: sale «acceso del personal REPSE a la instalación del cliente para los recorridos» (ya no hay recorridos ahí). El acceso para investigar accidentes y la información del 5.9 en poder del cliente son del contrato de la Empresa con su cliente (Axia REPSE).
- Mapa, apartado 4 (dependencias): CSH_PLANTILLA_CENTRO como conteo por centro de adscripción para la NOM-019; si Axia Plataforma crea uno común para la NOM-019, 030 y 035, lo sustituye.

5. VARIABLES (propuestas)
Nuevas en la v1.2:
- CSH_PLANTILLA_CENTRO · sistema (centro) · entero: CENTRO_PLANTILLA_NUM + personal adscrito (CT_DOMICILIO) en instalaciones de clientes · activa TRAMO019, CSH_PLANTILLA_FECHA y CSH_REC_PLANTILLA.
- CSH_FOTO_PUBLICACION · evento (CSH_SOLICITUD) · archivo opcional · activa la frase de la constancia.
- CSH_PUB_DISTANCIA_MEDIO (Portal / Correo / Portal y correo) y CSH_PUB_DISTANCIA_FECHA · evento · obligatorias con personal a distancia; fecha no posterior al cierre de candidaturas · activan N037-16.
- CSH_PERSONAL_TELETRABAJO, CSH_PERSONAL_INSTALACION, CSH_INT_TELETRABAJO · derivadas (centro / comisión) · Sí/No · condicionan CSH-1 B y CSH-3.
- CSH_ASAMBLEA_ENLACE (evento, opcional) y CSH_ASAMBLEA_REMOTOS (evento, entero) · CSH-1 B y CSH-2 A.
- CSH_SESION (evento), CSH_ACUERDOS_PENDIENTES (por comisión), CSH_SES_* y CSH_ACU_* · CSH-11.
- CSH_HECHOS (evento), CSH_HECHOS_MOTIVO, CSH_HECHOS_CAUSA, CSH_HECHOS_LUGAR, CSH_HECHOS_FECHA, CSH_HECHOS_TESTIGO1_NOMBRE, CSH_HECHOS_TESTIGO2_NOMBRE, CSH_HECHOS_TELETRABAJO_NUM, CSH_HECHOS_INSTALACION_NUM · CSH-12; estado «Sin representación posible».
- CSH_OPINION_EPP (evento creado por la NOM-017); CSH_MED_EPP (Sí/No) y CSH_MED_LUGAR (centro o instalación) en CSH_MEDIDA; filas PV-017-01 a 10 del catálogo.
- Eliminadas: CSH_EMP_FUNCIONES; TELETRABAJO como condición de 5.1.4 (sustituida por PORC_TIEMPO_DOMICILIO).
- Se leen sin crear: TELETRABAJO_ACTIVO, PORC_TIEMPO_DOMICILIO, CT_DOMICILIO, RT_LUGAR_TIPO (Axia RH); LUGAR_TIPO (Plataforma); NOM037_* y NOM017_* (otras NOMs). Ninguna variable nueva de empresa, organigrama o alta.
Anteriores:
- TRAMO019 · sistema (centro) · <15 / ≥15.
- CSH_REPRESENTANTES_POR_PARTE · configuración NOMs (centro) · entero, paridad.
- CSH_COMISIONES · configuración NOMs (centro) · tabla con ámbito y justificación (7.5).
- CSH_INTEGRANTES · configuración NOMs (centro, por comisión) · tabla: persona, representación, cargo, funciones, origen, periodo, inducción, estado.
- CSH_ASESOR_EXTERNO, CSH_CAP_RESPONSABLE · configuración NOMs (centro).
- CSH_ALERTA_DIAS, CSH_DIAS_AJUSTE_TRAMO, CSH_DIAS_SUSTITUCION, CSH_DIAS_RESPUESTA_MEDIDAS, CSH_HORAS_CANALIZACION · configuración NOMs (empresa) · enteros.
- Eventos (centro): CSH_SOLICITUD, CSH_DESIGNACION, CSH_ACTA, CSH_PROGRAMA, CSH_RECORRIDO, CSH_MEDIDA, CSH_INVESTIGACION, CSH_CAPACITACION, CSH_DIFUSION, CSH_REPORTE, CSH_CANALIZACION, CSH_SUSTITUCION.
- De Axia RH (existentes): PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_ACTIVIDAD, CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_ESTADO, CENTRO_REGISTRO_PATRONAL, CENTRO_PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, LUGARES_PUBLICACION, SINDICATO, SINDICATO_NOMBRE, SINDICATO_REPRESENTANTE, DESIGNACION_OBRERA, CLASIFICACION, PUESTO, AREA, JORNADA_ID, TRAB_NOMBRE; INC-1. Sin AUTORIDAD_INSPECCION.
- Trabajo de pie (v1.1): CSH_REP_TIPO, CSH_REP_FALLA, CSH_REP_DESCARTE_MOTIVO · evento (CSH_REPORTE); CSH_MED_ORIGEN (Recorrido / Investigación / Reporte) y CSH_RESP_ORIGEN con el valor «Reporte»; derivadas por centro CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION, CSH_BIP_HALLAZGOS; filas BIP-1 a BIP-4 del catálogo. Se leen de Axia RH (existentes desde el 03/12/2026): HAY_BIPEDESTACION, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, CENTRO_DESCANSO_BIPEDESTACION, CENTRO_DESCANSO_UBICACION.
- Documentos: CSH-1 (solicitud), CSH-2 (designación obrera), CSH-3 (acta de constitución y actualización), CSH-4 (programa de recorridos), CSH-5 (acta de recorrido), CSH-6 (investigación), CSH-7 (programa de capacitación), CSH-8 (difusión), CSH-9 (respuesta a medidas), CSH-10 (nombramiento y constancia de integrante; BP), EXP-019 (expediente de inspección).

6. DEPENDENCIAS
Nuevas en la v1.2:
- NOM-037: pantallas de 3.6 y 3.7; deposita la adopción en CSH_ACUERDOS_PENDIENTES; recibe NOM037_LV_ADOPCION; lee CSH_PUB_DISTANCIA_*; ajusta sus citas a CSH-11 y CSH-12.
- NOM-017: pantalla de opinión; lee CSH_INTEGRANTES y el estado de la comisión; recibe el evento de revalidación.
- Axia Plataforma: tipos de firma CSH-11 (varios firmantes, sin acuse) y CSH-12 (representante y dos testigos); conteo común por centro de adscripción (atendido).
- Axia REPSE (por conducto de Cerebro): acceso para investigar accidentes en instalaciones de clientes e información del 5.9 en poder del cliente, en el contrato de la Empresa con su cliente.
Anteriores:
- Axia RH (encargos propuestos): (1) CENTRO_FECHA_INICIO_OPERACIONES en el catálogo de centros (7.4 a) 6; RFSST 47); (2) derivada CENTRO_NUM_TURNOS (7.4 a) 8); (3) evento de cambio de CLASIFICACION; (4) evento del resultado del riesgo de trabajo ligado a INC-1 (9.9 a); (5) SINDICATO por centro si la titularidad varía; (6) RIT, art. 11 (el 54.2 ya lo resolvió el RIT v1.9); (7) nota al criterio común de comisiones (C3); (8) EMPRESA_MEMBRETE en la configuración de la empresa. Estado al 04/12/2026: todos pendientes; el usuario decidió (03/12/2026) que Axia RH los atienda después de la segunda corrida de los módulos 6 a 11. Mientras tanto rige la captura provisional de la especificación (sección 17).
- NOM-030: campo de origen «Comisión» en las filas ACC_* del programa; CSH_* derivadas; bloque de acuses ya resuelto (5.8).
- NOM-035: texto de D02; canalización del 6.5 a su responsable.
- Axia Compliance: recibir canalizaciones del 6.4 en COMPLIANCE_MEDIO_QUEJAS; C4.
- Axia CYA: curso de inducción (10.2 a) a d)) y curso anual (10.2 a) a h)) con constancias.
- Contrato AEXIS–cliente: AEXIS asesor sin voto; acceso del personal REPSE a la instalación del cliente para los recorridos.
- Autodiagnóstico NOMs: alinear sus preguntas de la NOM-019 con estos criterios.
- Ficha de trabajo de pie (conversación por abrir; vigor de las disposiciones 03/03/2027): su punto 5 lee CSH_BIP_FALLAS_ABIERTAS, CSH_BIP_ULTIMA_VERIFICACION y CSH_BIP_HALLAZGOS (especificación v1.1, 3.13.4), sin captura doble. Si esa conversación necesita otro dato o cambia los puntos BIP, lo pide por encargo. El RIT v1.9, art. 54.6, ya ordena reportar las fallas de los asientos a la comisión.

7. PENDIENTES
- Para Cerebro: sustituir en el repositorio la especificación (v1.2) y los anexos «Modelos de integración» y «Modelos de operación» del 18/12/2026; corregir las copias con «dispositivo propio»; marcar atendidos los encargos del mapa de la NOM-019.
- Revisar si el criterio «lo operativo no se programa» (registrado para la NOM-037, 07 y 08/12/2026) se extiende a toda la línea: si es así, los plazos internos de la NOM-019 (CSH_DIAS_RESPUESTA_MEDIDAS, CSH_DIAS_SUSTITUCION, CSH_DIAS_INVESTIGACION, CSH_HORAS_CANALIZACION y el aviso del reporte sin transmitir) tendrían que revisarse. No se cambiaron en la v1.2.
- Variables nuevas: CSH_DIAS_PUBLICACION_CONVOCATORIA y CSH_DIAS_INVESTIGACION (configuración NOMs, empresa; sin valor legal); CSH_CAP_DURACION (configuración NOMs, centro); CSH_INTEGRANTE_CONTACTO y CSH_MODO_CAPTURA (configuración NOMs, centro, por integrante; Plataforma / Papel); CSH_PUNTOS_VERIFICACION (plataforma); perfiles INTEGRANTE_CSH y ASESOR_CSH (base común).
- Encargos que agrega la plataforma: perfiles en base común; tipos de documento CSH-1 a CSH-9 con varios firmantes en firma electrónica; TRAB_EMAIL, TRAB_TELEFONO y JORNADA_ID de las personas integrantes (Axia RH); cursos y cápsulas de la comisión (Axia CYA); hojas de datos de seguridad para las investigaciones (NOM-018, futura).
- Variables nuevas de la especificación: claves de la tabla de plazos (PLAZO_CSH_CONSTITUCION, PLAZO_CSH_PROGRAMA_CONSTITUCION, PLAZO_CSH_PROGRAMA_ANUAL, PLAZO_CSH_EXTRAORDINARIO, PERIODICIDAD_CSH_RECORRIDO, PERIODICIDAD_CSH_SEGUIMIENTO, PERIODICIDAD_CSH_CAPACITACION, PERIODO_CSH_NOMBRAMIENTO, CONSERVACION_CSH, VIGENCIA_CSH_DICTAMEN_UV) y el catálogo CSH_CAUSAS_NO_ADMITIDAS.
- Variables de CSH-10: EMPRESA_MEMBRETE (encargo a Axia RH: hoja membretada de la empresa empleadora, con versión, para toda la familia; mientras tanto se carga en la configuración NOMs de la empresa), CSH_CONSTANCIA_FOLIO, CSH_CONSTANCIA_ACUSE_FECHA, CSH_CONSTANCIA_ESTADO, CSH_INT_* y CSH_INT_SUPLE_CARGO. Encargo a firma electrónica: tipo de documento CSH-10 con acuse.
- Variables de CSH-4 a CSH-9 y EXP-019 en el apartado «Impacto en el sistema» de su documento. Catálogo de plataforma nuevo: clasificación de agentes y condiciones basada en las categorías de la Guía de referencia I (CSH_INV_CLASIF_CATEGORIA). Encargo a firma electrónica: tipos CSH-4, CSH-5, CSH-6, CSH-7 y CSH-9 con varios firmantes y acuse.
- Variables del calendario: CSH_REC_HORA_PROG, CSH_REC_DURACION_EST, CSH_REC_CONVOCADOS, CSH_PROG_BITACORA, CSH_PROG_VERSION, CSH_CAL_MODO y CSH_CAL_RESPUESTA. Encargos: calendario como componente común (base común); mención en el aviso de privacidad de las personas trabajadoras si se activa la conexión de cuenta.
- Catálogo CSH_PUNTOS_VERIFICACION: se construye NOM por NOM en cada conversación; carga inicial con las NOMs del grupo A del mapa.
- Variables de CSH-1 a CSH-3 en el apartado «Impacto en el sistema» de su documento. Mientras Axia RH no atienda los encargos, CENTRO_FECHA_INICIO_OPERACIONES y CENTRO_NUM_TURNOS se capturan en la configuración NOMs del centro.
- No verificado: vigencia y dirección de las herramientas informáticas de la STPS del 9.7 y 9.8.

8. CONTRADICCIONES
- Nueva (18/12/2026): la NOM-037 cita un «acta de la sesión ordinaria o extraordinaria» y un «acta de hechos» de la NOM-019 que no existían. Se resuelven con CSH-11 y CSH-12 (aprobadas el 18/12/2026).
- Nueva (18/12/2026): copias del repositorio de los anexos de integración y de CSH-10 con frases sobre el «dispositivo propio», contra la decisión del 02/12/2026. Rigen las del proyecto.
- Nueva (18/12/2026): el criterio «lo operativo no se programa» figura en el registro solo para la NOM-037, pero la memoria del proyecto lo trae para toda la línea (ver pendientes).
- Documentos del usuario (02/12/2026): (a) citan la LFT 343-D (capítulo de minas; derecho a negarse a trabajar) en el programa de recorridos, el acta de recorrido, la constancia de recorridos y el programa de capacitación; se elimina; (b) el acta de integración somete a votación de las personas trabajadoras al representante patronal, contra 5.2 y 9.1; (c) la Empresa preside la asamblea obrera, contra 6.2 y 9.1 y el RIT, art. 41; (d) atribuyen a la comisión facultades de dictaminar y representar, contra la LFT 509 (propone y vigila); (e) quórum sobre la plantilla de la empresa y no del centro. Resueltos en los modelos nuevos.
- C3: resuelta por P4 (aprobada).
- C4: resuelta por P10 (aprobada).
- RIT, art. 11 atribuye un diagnóstico a la comisión («con base en el diagnóstico de la Comisión de Seguridad e Higiene»); sigue igual en el RIT v1.9. Encargo a Axia RH pendiente.
- RIT, art. 54.2 (la comisión «determine» la frecuencia de descansos): **resuelta** por el RIT v1.9 del 03/12/2026, que sustituye el art. 54 y quita esa facultad a la comisión.
- Nueva: REPRESENTANTES_SUPLENTES (Sí por omisión) no aplica a la CSH (9.2).
- Nueva: NUM_REPRESENTANTES_POR_PARTE es por empresa; la CSH necesita una por centro.
