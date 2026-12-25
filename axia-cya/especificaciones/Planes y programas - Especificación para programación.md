# AXIA CYA — Planes y programas de capacitación, adiestramiento y productividad — Especificación para programación

> **Nota de Cerebro (25/12/2026), documentos de referencia (aprobados por el usuario el 25/12/2026).** El PPC-1 lleva el apéndice del modelo v3.4: §4.1 y caso 44.

> **Nota de Cerebro (23/12/2026), texto justificado** (decisión del usuario). El cuerpo de los documentos impresos va justificado: §0.5 y caso 33. El DC-2 conserva el formato oficial.

> **Nota de Cerebro (13/12/2026), corrida 5.** Rigen las respuestas §4 contra el caso 37 de `axia-cya/revision-corrida-5.md`.

> **Nota de Cerebro (09/12/2026), corrida 4.** Rigen las respuestas A4.8 (caso 37), A4.13 y N4.6 de `axia-cya/revision-corrida-4.md`, que prevalecen sobre esta especificación donde difieran.

Versión 1.4 · 25/12/2026 (agrega el apéndice del PPC-1) · Fuente: «Modelo - Planes y programas» v3.4 (v3.2 aprobada por el usuario el 06/12/2026; v3.3 con la decisión E10, aprobada por el usuario el 07/12/2026) y «Corte - Planes y programas» del 07/12/2026. Si este documento y el modelo difieren en el texto que se imprime, manda el modelo; si difieren en una regla del sistema, manda esta especificación y la diferencia se reporta al Cerebro.

> **Cambio de la v1.3 (07/12/2026, decisión E10 del usuario en el expediente único; corte del expediente, sección 4, punto 5):** la Empresa puede tener varios planes vigentes, por centro, área o tema, cada uno con su vigencia, etapas, vía del acuerdo, DC-2 y PPC-4 (§0.10, §1, §3, §4, §6, §7, §8.2, §9, §10, §12 y §14). Se incorporan al cuerpo las notas de Cerebro 9 y 11. Aprobada por el usuario el 07/12/2026.
>

> **Cambio de la v1.2 (06/12/2026, decisión 15 precisada por el usuario; registro, sección 7):** el plan existe aunque la Comisión no sesione o el sindicato no firme. Vencido PPC_PLAZO_CONSTANCIA_DIAS, RH aprueba por la Empresa con constancia de solicitud oportuna (§5.1, punto 5; §5.2; §5.4; casos 34 y 35). Se incorporan al cuerpo las notas de Cerebro 1 y 2 (PUESTO_DIRECCION_TECNICO y PERIODO_FIN). Sustituye el cambio de la v1.1. Aprobada por el usuario el 06/12/2026, con las reglas ⚑ nuevas (acuse o lectura para habilitar la constancia; punto «Revisión del plan aprobado con constancia» en la siguiente sesión ordinaria).

Marcas: ⚑ regla de sistema que esta especificación propone para completar el flujo y que no decidió el usuario; queda por confirmar en la revisión del programador o del Cerebro. «Ver §» remite a otra sección de este documento. «Modelo, I.n» remite al apartado del PPC-1 en el modelo.

> **Nota de Cerebro (06/12/2026).** El Cerebro de Axia CYA la aplicó al integrar el corte de planes y programas del 06/12/2026. Donde esta nota y el texto difieran, manda la nota.
> 1. **§2.1 y §8.3 (c) Tope de seis meses del art. 39-B.** El atributo ya existe en el diccionario único: PUESTO_DIRECCION_TECNICO (organigrama, Sí/No, lo captura consultoría). Axia RH ya lo usa para el tope de 180 días en el módulo 5. La validación (c) lo lee: con Sí, tope de seis meses; con No, el tope general de la tabla normativa. PPC3_PUESTO_TOPE_SEIS_MESES ya no hace falta y se elimina; tampoco hace falta encargo.
> 2. **§2.1 Fin del periodo de capacitación inicial.** Axia RH usa PERIODO_FIN (contrato y módulo 4) para el último día del periodo; este módulo lo lee con ese nombre. La duración la sigue confirmando Axia RH (encargo).
> 3. **§13, puntos 2 a 4.** Escritos en `axia-cya/encargos-para-axia-rh.md`, `encargos-para-axia-plataforma.md` y `encargos-para-axia-noms.md` (06/12/2026).
> 4. **§13, punto 5.** Aplicado en la especificación de la Comisión con Nota de Cerebro (punto 13).
> 5. **§13, punto 6.** Aplicado en la especificación de la DNC con Nota de Cerebro (punto 5).
> 6. **§5.1, punto 5, y §5.2 (Comisión que no sesiona, sindicato que no firma).** Sustituidos por el punto 8 de esta nota (decisión del usuario del 06/12/2026).
> 7. **Reglas ⚑.** Aprobadas por el usuario el 06/12/2026 como están.
> 8. **El plan existe aunque no haya sesión o firma** (decisión del usuario del 06/12/2026). El camino normal sigue siendo el F-1 (vía Comisión) o la firma del sindicato (vía Sindicato), con la alerta de §1.3 a RH, la coordinación y el equipo de acompañamiento al vencer PPC_COMISION_DIAS. Además:
>    - Nueva configuración propia PPC_PLAZO_CONSTANCIA_DIAS (entero, días hábiles; 20 por omisión; ≥ PPC_COMISION_DIAS + 1), contado desde PPC_COMISION_FECHA_ENTREGA (vía Comisión) o desde la fecha de envío al sindicato (vía Sindicato).
>    - Vencido ese plazo sin F-1 ligado o sin plan firmado por el sindicato, se habilita el botón «Aprobar por la Empresa con constancia». Firma REP_NOMBRE. El PPC-1 imprime la variante de I.1 y la constancia de solicitud oportuna que redacta la conversación «Planes y programas» (encargo 11 del mapa); PPC_VIA_ACUERDO conserva su valor y se registra PPC_ACUERDO = «Sin sesión» o «Sin firma».
>    - El plan pasa a Aprobado con todos los efectos de §5.5. Si después la Comisión sesiona o el sindicato firma, sus observaciones se atienden por PPC-4.
>    - Lo mismo aplica a un PPC-4 sustantivo.
>    - Caso de prueba nuevo: Comisión instalada, proyecto entregado, 20 días hábiles sin F-1 → se habilita la aprobación con constancia; firma solo la Empresa; la DNC recibe los vínculos; el expediente único muestra el plan como «Cuenta» con su constancia.
>
> *(06/12/2026, conversación «Planes y programas», v1.2.)* Las notas 1, 2, 6 y 8 ya están incorporadas al cuerpo de esta versión; el texto de la variante y de la constancia está en el modelo v3.2 (I.1, firmas y PPC-4).
>
> 9. **La línea sale completa** (decisión del usuario del 06/12/2026; registro, sección 4). Axia CYA no se lanza sin gestión de cursos. Se eliminan los sustitutos para operar sin ese módulo: en §2.2, la columna «Sin la fuente» de gestión de cursos no aplica (el catálogo de cursos y agentes y el cierre con lista de asistencia son obligatorios); en §10.4 se elimina la última oración («Mientras el módulo no exista…»); en §13, punto 7, se elimina «Mientras no exista, aplican los sustitutos de §2.2 y §10.4». Donde el texto dice «gestión de cursos (futuro)», léase «gestión de cursos».
> 10. **Comisión (corte de planes y programas, undécima versión).** El punto «Revisión del plan aprobado con constancia» y la liga de un F-1 de sesión sin quórum como PPC_F1_FOLIO se aplicaron en la especificación de la Comisión (Nota de Cerebro 14).
> 11. **Gestión de cursos** (06/12/2026, integración de su corte). §13, punto 7: gestión de cursos no lleva convenio para la capacitación fuera de la jornada ni validación contra la jornada de cada persona (decisión G5 del usuario); admite cursos «En línea asincrónica» con ventana. El texto de I.8 del PPC-1 y de la sección 5 del PPC-3 se queda como está (decisión del usuario del 06/12/2026; mapa, punto 20). Gestión de cursos crea el curso del catálogo al aprobarse el plan o un PPC-4 sustantivo, y el curso de capacitación inicial al aprobarse cada versión del PPC-3 (horas redondeadas al entero superior, decisión G8); devuelve al cierre la «R» del Anexo A y las personas capacitadas.
> 12. **Encargos atendidos y C4** (07/12/2026, Cerebro de Axia CYA).
>    - **§8.2, §8.5 y §9.3 PPC-3 y PPC-4 operativa sin firma de la Empresa** (decisión del usuario del 06/12/2026; contradicción C4 de Axia Plataforma). El programa del puesto (PPC-3), el PPC-4 operativo y el PPC-4 automático por capacitación inicial llevan la **aprobación interna** de la plataforma (reglas generales 4.13: botón «Aprobar», usuario, fecha, hora y huella de la versión; leyenda opcional «Aprobado en el sistema por…»), que puede dar cualquier usuario de RH con permiso de autorizar. Donde el texto dice «firma de un usuario de RH» o «Usuario de RH» como firmante, léase aprobación interna. La copia individual del PPC-3 conserva el acuse de la Persona Trabajadora; el PPC-1, el DC-2 y el PPC-4 sustantivo conservan sus firmas.
>    - **§2.1 y §8.3 (c) PUESTO_DIRECCION_TECNICO con cuatro valores** (decisión del usuario del 06/12/2026; diccionario v1.11): No · Dirección o administración · Técnico especializado · Profesional especializado. El tope de seis meses del art. 39-B aplica con **Dirección o administración** o **Profesional especializado**; con No o Técnico especializado, el tope general. Sustituye el «Sí/No» de la Nota de Cerebro 1.
>    - **§2.1 Nombres canónicos** (Axia RH, diccionario v1.11): CENTRO_FECHA_INICIO_OPERACIONES (CENTRO_INICIO_OPERACIONES queda como alias); domicilio del centro: CENTRO_DOMICILIO y CENTRO_ESTADO; PATRON_TELEFONO, PATRON_CORREO y PATRON_CURP para el DC-2; duración del periodo: PRUEBA_DIAS, CAPINICIAL_MESES y PERIODO_DURACION.
>    - **§10.2 F-5, apartado 3, con varios planes:** la Comisión (especificación v1.1) lee una fila por plan vigente con PLAN_FOLIO_N, PLAN_ALCANCE_N, INICIO_PLAN_N, FIN_PLAN_N, ETAPA_ACTUAL_N y TOTAL_ETAPAS_N (nombres aprobados por el usuario el 07/12/2026); este módulo los entrega con esos nombres.
>    - **§13, punto 9:** Comisión aplicado (v1.1); DNC (Nota de Cerebro 8, punto 4) y constancias (Nota de Cerebro 9) aplicados; el alta de las variables PPC_ALCANCE_* y PPC_I12_PAGINA se pidió a Axia Plataforma (mensaje adicional del 07/12/2026).
>    - **E10 (v3.3 y v1.3) y sus reglas ⚑ nuevas:** aprobados por el usuario el 07/12/2026 como están (mapa de Axia CYA, sección 4, punto 23); las marcas ⚑ de este documento quedan como reglas.

---

## 0. Reglas generales

1. **Alcance.** Este módulo arma, aprueba, modifica y da seguimiento al plan y programas (PPC-1 con sus anexos), genera el formato oficial DC-2, administra los programas de capacitación inicial por puesto (PPC-3 y su copia individual) y las modificaciones del plan (PPC-4). No imparte cursos, no registra asistencia ni evaluaciones, no emite DC-3 ni reporta al SIRCE: eso es de gestión de cursos y de constancias y SIRCE. Recibe las necesidades de la DNC y le devuelve su destino (§10.1).
2. **Disponibilidad comercial.** Solo existe para empresas que contratan Axia CYA.
3. **Datos compartidos.** Toda variable de empresa, organigrama o alta se lee con su nombre canónico del diccionario único (`base-comun/diccionario-variables.md`). Este módulo no la captura ni la edita. Los datos que faltan se piden por encargo (§13).
4. **Plantillas.** Variables `{{VARIABLE}}`; condiciones `[SI condición] … [FIN SI]`. Las marcas y todo párrafo marcado «Nota de uso» o «Nota de sistema» nunca se imprimen. Una condición falsa elimina su texto y el espacio que deja. Los apartados de la Parte I se numeran de forma consecutiva según los condicionales activos.
5. **Formato de salida.** Arial 12 en el cuerpo; títulos en negrita del mismo tamaño o uno mayor; papel carta. Cuerpo del texto justificado (párrafos, bases, numerales, incisos y listas); títulos y subtítulos conservan su alineación (decisión del usuario, 23/12/2026); también las tablas y los bloques de firma, por legibilidad (criterio del Cerebro). La Parte II y el Anexo A del PPC-1 en orientación horizontal; el resto vertical. PDF con la impresión del navegador, sin encabezado ni pie del navegador. Sin marca AEXIS ni AXIA. El DC-2 se llena sobre el formato oficial, sin rediseñarlo (§6).
6. **Firma.** Rige la especificación transversal de firma electrónica (Axia Plataforma). Todos los documentos admiten firma autógrafa sobre el PDF; la electrónica solo si la empresa la tiene configurada. Firmantes por documento en §5.4, §6, §8.5 y §9.3.
7. **Plazos.** Los días hábiles se calculan con el calendario global de días inhábiles (diccionario único, sección 5). Los plazos legales (primer plan, centro nuevo) se toman de la tabla normativa con vigencia; los internos, de la configuración.
8. **Bitácora.** Toda creación, edición, cambio de estado, vínculo de necesidad, justificación, entrega a la Comisión, notificación, generación de PDF, carga de documento firmado y aprobación queda en bitácora con usuario, fecha y hora.
9. **Folios.** Folio de documento de Axia Plataforma (DOC_FOLIO) con el tipo PPC y los subtipos PPC1, PPC3 y PPC4. El DC-2 no lleva folio propio: se liga al folio del PPC-1 ⚑. La copia individual del PPC-3 lleva el folio del PPC-3 y la persona ⚑.
10. **Varios planes por empresa (E10).** Cada plan tiene un alcance (PPC_ALCANCE: General · Centro · Área · Tema; modelo, sección 0). En esta especificación, «el plan» es cada PPC-1 con su alcance. Reglas comunes:
    - **Unidad de cobertura:** el par centro–área. Un par solo puede estar en un plan General, Centro o Área a la vez (entre los Aprobados y Vigentes, con vigencias que se traslapan) ⚑. Al guardar un plan que traslape, bloqueo con el folio del otro plan.
    - **Planes por tema:** pueden coexistir con cualquiera; no cuentan para la continuidad ni para el plazo del primer plan; sí cuentan para la cobertura de puestos (validación 12) y para el inciso d) del expediente único.
    - **Puestos del plan:** General, Centro y Área: los puestos con personas activas en sus pares centro–área; Tema: los puestos destinatarios de sus cursos en sus centros.
    - **Cobertura:** todo puesto con personas activas en un centro debe estar en el Anexo A, o en un PPC-4 aprobado, de al menos un plan vigente que comprenda el centro (validación 12 y alerta de §1.3).

---

## 1. Ciclo del plan

### 1.1 Estados del PPC-1

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Borrador | RH pulsa «Nuevo plan» | RH pulsa «Enviar a la Comisión», «Enviar al sindicato» o «Aprobar y notificar», según PPC_VIA_ACUERDO, con las validaciones bloqueantes cumplidas (§4.4) |
| En revisión | Se entrega el proyecto a la Comisión o al sindicato | Se liga el F-1 (vía Comisión) o se carga el plan firmado por el sindicato (vía Sindicato); o, vencido PPC_PLAZO_CONSTANCIA_DIAS, RH aprueba por la Empresa con constancia (§5.1, punto 5; §5.2) |
| Aprobado | Se carga o firma el PPC-1 con las firmas de §5.4 | Llega PPC_FECHA_INICIO (pasa a Vigente) |
| Vigente | PPC_FECHA_INICIO ≤ hoy ≤ PPC_FECHA_FIN | Pasa PPC_FECHA_FIN |
| Concluido | Pasa PPC_FECHA_FIN | — |

- Vía Empresa: de Borrador pasa directamente a Aprobado al firmarse; la notificación se envía en el mismo acto (§5.3).
- Puede haber varios PPC-1 Vigentes por empresa, con la regla de no traslape de §0.10. Puede existir un plan Aprobado que empiece cuando concluya el Vigente del mismo par centro–área.
- Un plan Aprobado o Vigente no se edita: todo cambio es un PPC-4 (§9). Un plan Concluido no admite PPC-4.
- Un plan en Borrador o En revisión puede editarse; si se edita En revisión, se reinicia la revisión ⚑ (el proyecto entregado y el aprobado deben ser el mismo).

### 1.2 Fechas

| Variable | Regla |
|---|---|
| PPC_FECHA_INICIO | La captura RH. Si existe plan anterior de los mismos pares centro–área, el sistema propone el día siguiente a su PPC_FECHA_FIN (validación 10) |
| PPC_FECHA_FIN | PPC_FECHA_INICIO + PPC_VIGENCIA_MESES − 1 día |
| PPC_ETAPA_INICIO_n, PPC_ETAPA_FIN_n | Por omisión, una etapa igual a la vigencia. RH puede dividirla; etapas contiguas, sin huecos ni traslapes |
| PPC_FECHA_APROBACION | Fecha de firma del PPC-1 (la última firma requerida) |
| PPC_FECHA_LIMITE_PRIMER | Por centro: CENTRO_INICIO_OPERACIONES + plazo de la tabla normativa (hoy 60 días hábiles; el art. 153-H LFT lo cuenta desde que inician las operaciones en el centro de trabajo). Se cumple con un plan General, Centro o Área aprobado que comprenda el centro. Alimenta FECHA_LIMITE_PLAN de la Comisión (la más próxima de los centros sin plan) |

Validaciones: PPC_FECHA_INICIO ≤ PPC_FECHA_FIN; PPC_FECHA_APROBACION ≤ PPC_FECHA_INICIO o, si el plan se aprueba con la vigencia ya iniciada, aviso no bloqueante ⚑.

### 1.3 Alertas

| Alerta | Disparo | Destinatarios | Se cierra con |
|---|---|---|---|
| Primer plan | Centro sin plan General, Centro o Área aprobado; muestra su PPC_FECHA_LIMITE_PRIMER si se conoce | Usuarios de RH | Plan aprobado que comprenda el centro |
| Plan fuera de plazo | Pasa PPC_FECHA_LIMITE_PRIMER del centro sin plan aprobado, o la empresa ya operaba sin plan al contratar; semanal | Usuarios de RH | Plan aprobado que comprenda el centro |
| Siguiente plan | Plan General, Centro o Área: PPC_FECHA_FIN − PPC_ALERTA_DIAS días naturales sin plan sucesor Aprobado para sus pares centro–área; semanal | Usuarios de RH | Plan sucesor Aprobado |
| Sin plan vigente | Un par centro–área con personas activas queda sin plan General, Centro o Área vigente; semanal | Usuarios de RH; coordinación de la Comisión ⚑ | Plan Aprobado que lo comprenda |
| Puesto sin curso en un programa vigente | Diario, y al darse de alta una persona o cambiar de puesto: puesto con personas activas en un centro que no está en el Anexo A ni en un PPC-4 aprobado de ningún plan vigente que comprenda el centro | Usuarios de RH | PPC-4 que agregue el puesto a un plan, o plan nuevo que lo comprenda |
| DNC del periodo | Al crear el borrador del siguiente plan sin DNC aprobada del periodo | Usuarios de RH | DNC aprobada o plan aprobado con la constancia de I.5 |
| Centro nuevo | Alta de un centro con CENTRO_INICIO_OPERACIONES; plazo de la tabla normativa | Usuarios de RH | PPC-4 aprobado que lo agregue a un plan General o Centro, o plan nuevo con alcance Centro |
| Necesidades sin destino | Necesidad A o B de la DNC base sin curso ni justificación al intentar enviar el plan | RH (en pantalla) | Vínculo o justificación |
| Revisión de la Comisión o del sindicato | PPC_CONSTANCIA_FECHA_ENTREGA + PPC_COMISION_DIAS días hábiles sin F-1 ligado o sin firma del sindicato; semanal | RH, coordinación (vía Comisión) y equipo de acompañamiento de Axia | F-1 ligado, firma del sindicato o aprobación con constancia |
| Constancia habilitada | PPC_CONSTANCIA_FECHA_VENCIMIENTO sin F-1 ni firma | RH y equipo de acompañamiento de Axia | F-1 ligado, firma del sindicato o aprobación con constancia |

---

## 2. Datos de entrada

### 2.1 Leídos de Axia RH (no se capturan aquí)

| Variable | Nivel | Uso |
|---|---|---|
| PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD | Empresa | Carátula; DC-2 |
| REP_NOMBRE, REP_CARACTER | Empresa | Firmas del PPC-1 y del DC-2 |
| SINDICATO, SINDICATO_NOMBRE | Empresa | PPC_VIA_ACUERDO |
| MOD_PRUEBA | Empresa | I.11; Anexo B; PPC-3 |
| PLANTILLA_NUM | Calculada | Recomendación de la Comisión |
| CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL, CENTRO_MUNICIPIO_ESTADO | Catálogo de centros | Carátula; DC-2; lugar de firma |
| CENTRO_INICIO_OPERACIONES | Catálogo de centros | Plazo del primer plan y del centro nuevo (**encargo**) |
| Domicilio del centro por campos; teléfono y correo de la empresa; CURP del titular si es persona física | Catálogo de centros y empresa | DC-2 (**encargo**) |
| PUESTO, AREA | Organigrama | Destinatarios; Anexo A; PPC-3 |
| PERFIL_CAPACITACION, PERFIL_FUNCIONES, PERFIL_CONEXAS, ACTIVIDADES_PRINCIPALES, PERFIL_VERSION | Organigrama | Fuentes de los temas del PPC-3 (§8.1) |
| PERFIL_INDICADORES | Organigrama | Propuesta de la acción de productividad, fila 2 |
| PUESTO_DIRECCION_TECNICO | Organigrama | Validación (c) del PPC-3: con Sí, tope de seis meses del art. 39-B; con No, el tope general (Nota de Cerebro 1) |
| TRAB_NOMBRE, FECHA_INICIO, PRUEBA_OPCION, TRAB_SEXO, CT_DOMICILIO, relación vigente | Alta | Personas consideradas; copia individual del PPC-3 |
| PERIODO_FIN | Alta (contrato y módulo 4) | Validación (d) del PPC-3 en la copia individual (Nota de Cerebro 2); la duración del periodo, por encargo |

### 2.2 Leídos de otras líneas y módulos

| Fuente | Dato | Uso | Sin la fuente |
|---|---|---|---|
| DNC (este proyecto) | Necesidades aprobadas: número, tipo, texto, orígenes, alcance, prioridad, personas, plazo sugerido, brechas; folio y fecha de la DNC-1; registros DNC-5 | Bandeja de necesidades (§4.2); I.5; II.B | I.5 con el párrafo «en elaboración»; sin bandeja |
| Comisión (este proyecto) | Estado; integrantes vigentes (coordinación y secretaría); F-1 ligado y su resultado; CMPCA_SESIONES_PERIODICIDAD; CMPCA_MOD_PRODUCTIVIDAD | PPC_VIA_ACUERDO; firmas; I.12 | Vía Sindicato o Empresa |
| Axia NOMs | Matriz de capacitación por puesto o centro, con periodicidad y, si la hay, norma o estándar de competencia | Cursos sugeridos «obligatorio por NOM» (§4.2); validación 11 | Captura de RH |
| Gestión de cursos | Catálogo de cursos y agentes (con registro STPS); cursos cerrados con lista de asistencia por puesto | Selección de cursos y agentes al armar el plan; «R» del Anexo A | No aplica: la línea sale completa (Nota de Cerebro 9) |
| Axia Plataforma | DOC_FOLIO; firma electrónica; notificaciones y registro de lectura; funciones y permisos | §0.9; §5.3; §11 | — |

### 2.3 Configuración propia de Axia CYA (por empresa)

| Variable | Tipo | Por omisión | Validación | Activa |
|---|---|---|---|---|
| PPC_VIGENCIA_MESES | Entero | 12 | 1 al tope de la tabla normativa (hoy 24) | PPC_FECHA_FIN |
| PPC_CRITERIOS_SELECCION | Lista ordenada | (2) prioridad A; (3) nuevo ingreso o cambio de puesto; (4) menor antigüedad en el puesto | Criterio 1 fijo y no editable; opciones adicionales: mayor antigüedad en el puesto; resultado más bajo en la evaluación del tema | I.6 |
| PPC_PREFERENCIA_INTERNOS | Sí/No | No | — | I.7 |
| PPC_AVISO_DIAS | Entero (días hábiles) | 5 | ≥ 1 | I.9; avisos de curso (gestión de cursos) |
| PPC_ALERTA_DIAS | Entero (días naturales) | 60 | ≥ 1 | Alerta del siguiente plan |
| PPC_DC2_VARIACION_PCT | Porcentaje | 20 | 1 a 100 | DC-2 actualizado |
| PPC3_MARGEN_EVALUACION_DIAS | Entero (días hábiles) | 5 | ≥ 0 | Validación (d) del PPC-3 |
| PPC_APOYO_ESTUDIOS, PPC_APOYO_ESTUDIOS_TERMINOS | Sí/No · texto | No | Texto obligatorio con Sí | I.13 |
| PPC_COMISION_DIAS | Entero (días hábiles) | 10 | ≥ 1 | Alerta de revisión de la Comisión o del sindicato |
| PPC_PLAZO_CONSTANCIA_DIAS | Entero (días hábiles) | 20 | ≥ PPC_COMISION_DIAS + 1 | Habilita «Aprobar por la Empresa con constancia» (§5.1, §5.2) |
| CMPCA_PLANTILLA_RECOMENDADA | Entero | 10 | ≥ 1 | Recomendación de integrar la Comisión (§5) |

Cambiar un parámetro no afecta los planes ya aprobados; aplica al siguiente plan o a la siguiente modificación.

---

## 3. Entidades

| Entidad | Campos principales | Relación |
|---|---|---|
| Plan (PPC-1) | Folio; estado; PPC_ALCANCE, PPC_ALCANCE_CENTROS, PPC_ALCANCE_AREAS, PPC_ALCANCE_TEMA; PPC_OTROS_PLANES y PPC_COBERTURA_COMPLETA (congelados al aprobar); PPC_I12_PAGINA; fechas de §1.2; PPC_VIA_ACUERDO; PPC_ACUERDO; F-1 ligado; firmantes; PPC_OBJETIVO_GENERAL; PPC_OBJ_* (5); PPC_CENTRO_PRINCIPAL; centros; DNC base (folio); plan anterior; PPC_PROD_ACUERDOS; versión de la configuración aplicada; PDF firmado | N vigentes por empresa, sin traslape de pares centro–área entre planes General, Centro y Área (§0.10) |
| Etapa | Plan; número; inicio; fin | N por plan |
| Curso del plan | Plan; clave; nombre; objetivo; contenido; puestos destinatarios; centros; personas (calculado); necesidades vinculadas; modalidad; horas; sesiones; etapa; fechas (exacta o mes); horario; jornada (PPC_CURSO_JORNADA); agente; tipo de agente; evaluación; criterio de aprobación; NOM (si aplica); norma o estándar de competencia o «No aplica»; presupuesto (interno); origen del curso (DNC · NOM · Capacitación inicial · Propuesta · RH); referencia al catálogo de gestión de cursos (si existe) | N por plan |
| Vínculo necesidad–curso | Necesidad de la DNC; curso; fecha; usuario | N:N; los cursos vinculados a una necesidad son de un solo plan ⚑ |
| Justificación de necesidad no programada | Necesidad; motivo (opciones de la especificación de la DNC, §7.4); texto; fecha; usuario | 1 por necesidad A o B sin curso |
| Acción de productividad | Plan; materia (Cambios · Medidas · Vigilancia · Objeciones); acción; responsable; fecha o periodicidad | Al menos 1 en Cambios o Medidas |
| Celda del calendario | Plan; curso; puesto; semana; estado (P · R) | Calculada (§7) |
| Programa de capacitación inicial (PPC-3) | Folio; puesto; versión; estado (Borrador · Vigente · Sustituido); objetivo; semanas; responsable; temas; evaluación intermedia y final; criterio; fecha de aprobación; aprobó | Uno Vigente por puesto |
| Tema del PPC-3 | Programa; número; tema; objetivo; horas; semanas; modalidad; imparte; fuente (tipo y elemento de origen; versión de la fuente) | N por programa |
| Copia individual del PPC-3 | Programa (versión); persona; fecha de alta; fecha de entrega; acuse (firmado · pendiente) | 1 por persona con PRUEBA_OPCION = Capacitación inicial |
| Modificación (PPC-4) | Folio; plan; número consecutivo; fecha; tipo (Sustantiva · Operativa); cambios (elemento, antes, después, motivo, origen); vía y resultado; F-1 ligado; firmas; genera DC-2 (Sí/No) | N por plan |
| Notificación del plan (vía Empresa) | Plan o PPC-4; persona; fecha de notificación; fecha de lectura | 1 por persona y documento |
| Autodiagnóstico | Plan; inciso (a a j); resultado; motivo; documento; fecha de cálculo | Calculado al consultar (§10.6) |

---

## 4. Armado del plan

### 4.1 Nuevo plan

Al pulsar «Nuevo plan», el sistema crea el borrador con:

1. **Alcance:** RH elige PPC_ALCANCE (General por omisión) y, según el tipo, los centros, las áreas o el tema. Con General, todos los centros activos. El sistema muestra los planes Aprobados y Vigentes de la empresa y bloquea el traslape (§0.10). Un centro o par centro–área que no quede en ningún plan General, Centro o Área sigue en la alerta «Sin plan vigente».
2. **Fechas:** §1.2.
3. **DNC base:** la última DNC aprobada. Si no hay, o la última es de un periodo anterior al del plan, aviso y alerta «DNC del periodo» (§1.3); el plan puede seguir (decisión del usuario, corte, decisión 9).
4. **Plan anterior:** los planes General, Centro o Área que comprendían los pares centro–área del alcance el día anterior a PPC_FECHA_INICIO (carátula); con alcance Tema, ninguno.
5. **Bandeja de necesidades** (§4.2), **cursos sugeridos** (§4.2), **objetivos sugeridos** (§4.3) y **acciones de productividad sugeridas** (§4.3).
6. **Programas de capacitación inicial vigentes** (Anexo B) de los puestos del plan, si MOD_PRUEBA = Sí y el alcance no es Tema.

**Apéndice «Documentos de referencia» (25/12/2026).** Se imprime al final del PPC-1, en página nueva y vertical, después del último anexo; renglones condicionales: `[SI PPC_DNC_FOLIO con dato]` y `[SI PPC_VIA_ACUERDO = Comisión]`. Entra en la huella del plan firmado. Un cambio solo en la lista no genera PPC-4 ni pide acuerdo o firma. El DC-2, el PPC-3 y el PPC-4 no lo llevan.

### 4.2 Bandeja de necesidades y cursos sugeridos

- **Bandeja:** lista las necesidades aprobadas de la DNC base y los registros DNC-5 posteriores cuyos puestos y centros caen en el alcance del plan y que no están programadas ni justificadas en otro plan Aprobado, Vigente o En revisión, con número, tipo, texto, alcance, prioridad, personas y plazo sugerido. Las necesidades Pendientes del plan anterior aparecen con la marca «Pendiente del plan anterior». Con alcance Tema, la bandeja muestra todas las del alcance y RH elige cuáles vincula; las que no vincule quedan para los otros planes.
- **Acciones sobre cada necesidad:** vincular a un curso existente del plan; crear un curso a partir de ella (precarga nombre, objetivo, puestos y origen); o justificar (motivo obligatorio para A y B). Las C pueden quedar sin curso ni justificación ⚑; quedan como Pendientes en la DNC.
- **Cursos sugeridos por NOM:** por cada capacitación de la matriz de Axia NOMs que aplica a un puesto o centro del plan y que no está ya en otro plan vigente para ese puesto y centro ⚑, el sistema propone un curso con origen «NOM», PPC_CURSO_NOM con la norma y PPC_CURSO_NORMA si la matriz trae estándar. Si la periodicidad de la matriz es menor que la vigencia, propone tantas fechas como repeticiones caben ⚑. RH no puede eliminar un curso sugerido por NOM sin justificación ⚑.
- **Cursos sugeridos por capacitación inicial:** no. Los PPC-3 se listan en el Anexo B; sus temas no se duplican como cursos del plan ⚑.
- **Personas del curso (PPC_CURSO_PERSONAS):** número de personas activas, a la fecha del cálculo, que ocupan los puestos destinatarios en los centros del curso. Si el curso atiende solo necesidades individuales, el número exacto de personas de esas necesidades ⚑. Se recalcula hasta la aprobación y se congela al aprobar.
- **Prioridad A en la etapa 1:** si una necesidad A se vincula a un curso de etapa posterior a la 1, el sistema pide registrar el plazo propio o una justificación (validación 2).

### 4.3 Propuestas del sistema

- **Objetivos (I.2):** el sistema cuenta los cursos por origen y propone el orden: NOM → «Prevenir riesgos de trabajo»; funciones, sistemas, requisitos y cambios → «Actualizar»; productividad → «Incrementar la productividad»; desarrollo → «Preparar para vacantes»; apoyo para estudios → «Mejorar el nivel educativo». A igual número, el orden de la lista del formato ⚑. RH confirma.
- **Acciones de productividad (I.12):** las de la nota de sistema del modelo. RH las edita. Con PPC_PROD_ACUERDOS = Sí, se agregan las filas de vigilancia y objeciones con responsable la Comisión (o RH sin Comisión).
- **Normas de competencia:** si la matriz de Axia NOMs o el mapa del puesto de la DNC trae un estándar asociado al tema del curso, el sistema precarga PPC_CURSO_NORMA.

### 4.4 Validaciones

Las doce del modelo (sección 0). Las bloqueantes (1 a 5, 8 y 9) impiden enviar o aprobar el plan; las demás muestran aviso y piden confirmar. Las validaciones 1, 3 y 10 dependen del alcance (modelo, sección 0). La validación 12 se calcula al aprobar, con este plan y los demás Aprobados o Vigentes a PPC_FECHA_INICIO, y fija PPC_COBERTURA_COMPLETA y PPC_OTROS_PLANES. Además:

- Traslape de pares centro–área con otro plan General, Centro o Área: bloqueante (§0.10) ⚑.

- PPC_CENTRO_PRINCIPAL obligatorio; por omisión, el centro con más personas activas ⚑.
- Todo curso con PPC_CURSO_TIPO_AGENTE = Externo registrado y agente del catálogo sin registro STPS capturado: aviso (validación 6).
- Curso con fecha fuera de su etapa: bloqueante ⚑.

---

## 5. Vía del acuerdo y aprobación

PPC_VIA_ACUERDO se calcula al enviar el plan y al iniciar un PPC-4 sustantivo: Comisión (estado Instalada o En renovación) · Sindicato (sin Comisión y SINDICATO = Sí) · Empresa (sin Comisión ni sindicato). Si PLANTILLA_NUM > CMPCA_PLANTILLA_RECOMENDADA y no hay Comisión, al pulsar «Nuevo plan» se muestra la recomendación del modelo, sin bloqueo.

### 5.1 Vía Comisión

1. RH pulsa «Enviar a la Comisión»: PPC_COMISION_FECHA_ENTREGA; estado En revisión; la coordinación y la secretaría reciben el proyecto en solo lectura; los demás integrantes vigentes también ⚑.
2. El sistema propone en la siguiente sesión ordinaria el punto «Aprobación del plan y programas {{PPC_PERIODO}}»; si no hay sesión dentro de PPC_COMISION_DIAS días hábiles, propone una extraordinaria ⚑ (mismo criterio que la DNC-4).
3. RH liga el F-1 y captura PPC_ACUERDO: **Sí** si el acta registra el acuerdo de aprobar el plan; **No** si el asunto quedó en el apartado V del F-1 (sin acuerdo). Con No, el sistema exige que el F-1 tenga POSICION_EMPRESA y POSICION_TRABAJADORES capturadas.
4. Cambios acordados en la sesión: RH los aplica al borrador antes de generar el PDF final; la bitácora los liga al F-1.
5. **Comisión que no sesiona o sin quórum** (decisión 15 precisada por el usuario, 06/12/2026). El camino normal es el F-1. Vencido PPC_COMISION_DIAS sin F-1, alerta de §1.3 a RH, a la coordinación y al equipo de acompañamiento de Axia. Vencido PPC_PLAZO_CONSTANCIA_DIAS desde PPC_CONSTANCIA_FECHA_ENTREGA sin F-1 ligado, o con un F-1 de sesión sin quórum, se habilita el botón «Aprobar por la Empresa con constancia»:
   - PPC_ACUERDO = Sin sesión; PPC_VIA_ACUERDO conserva el valor Comisión.
   - El sistema llena la constancia de solicitud oportuna: PPC_CONSTANCIA_DESTINATARIOS (coordinación y secretaría vigentes a la fecha de entrega), PPC_CONSTANCIA_FECHA_ENTREGA, PPC_CONSTANCIA_MEDIO («Sistema, con registro de lectura del {fecha}» si la notificación se leyó; si no, RH carga el acuse físico) y PPC_CONSTANCIA_FECHA_VENCIMIENTO. Si hay F-1 de sesión sin quórum, se liga como PPC_F1_FOLIO.
   - Sin registro de lectura ni acuse físico cargado, el botón no se habilita ⚑ (la constancia debe acreditar la entrega).
   - Firma REP_NOMBRE. El plan pasa a Aprobado con todos los efectos de §5.5.
   - Si después la Comisión sesiona sobre el plan, sus observaciones se atienden por PPC-4; el sistema propone el punto «Revisión del plan aprobado con constancia» en la siguiente sesión ordinaria ⚑.

### 5.2 Vía Sindicato

RH pulsa «Enviar al sindicato»: genera el PDF del proyecto; PPC_CONSTANCIA_FECHA_ENTREGA; estado En revisión. RH registra el acuse de entrega (medio y fecha). Camino normal: RH captura PPC_SINDICATO_FIRMANTE y PPC_SINDICATO_CARGO y carga el PPC-1 firmado por la Empresa y por el sindicato (PPC_ACUERDO = Sí). Vencido PPC_COMISION_DIAS sin firma, alerta a RH y al equipo de acompañamiento de Axia. Vencido PPC_PLAZO_CONSTANCIA_DIAS sin firma, se habilita «Aprobar por la Empresa con constancia»: PPC_ACUERDO = Sin firma; constancia con la representación del sindicato como destinataria y el acuse de entrega; firma REP_NOMBRE; efectos de §5.5. Las observaciones posteriores del sindicato se atienden por PPC-4.

### 5.3 Vía Empresa

RH pulsa «Aprobar y notificar»: la Empresa firma; el sistema notifica el PPC-1 a cada persona activa de los centros del plan en su usuario y por correo (TRAB_EMAIL), con registro de notificación y lectura; PPC_NOTIFICACION_FECHA = fecha del envío; PPC_NOTIFICADAS = número de notificaciones. La constancia de difusión se imprime con PPC_LEIDAS y PPC_CORTE_LECTURA a la fecha en que RH la genera; puede regenerarse ⚑. Las altas posteriores reciben el plan vigente al darse de alta ⚑.

### 5.4 Firmas del PPC-1

| Vía | Firmantes |
|---|---|
| Comisión, con acuerdo | REP_NOMBRE (Empresa); coordinación (INTEGRANTE_EMPRESA_CMPCA_1) y secretaría (INTEGRANTE_TRAB_CMPCA_1) vigentes a la fecha del F-1 |
| Comisión, sin acuerdo | REP_NOMBRE |
| Comisión, sin sesión (con constancia) | REP_NOMBRE |
| Sindicato, sin firma (con constancia) | REP_NOMBRE |
| Sindicato, con firma | REP_NOMBRE y PPC_SINDICATO_FIRMANTE |
| Empresa | REP_NOMBRE |

Si la empresa tiene varios representantes, RH elige uno. Si la coordinación o la secretaría cambian entre el F-1 y la firma, firman las vigentes a la fecha del F-1 ⚑ (son quienes participaron en el acuerdo).

### 5.5 Efectos de la aprobación

- Estado Aprobado (o Vigente si PPC_FECHA_INICIO ya pasó).
- Se congela el contenido del plan y PPC_CURSO_PERSONAS.
- Se genera el DC-2 (§6).
- La DNC recibe, por cada necesidad vinculada, DNC_NECESIDAD_ESTADO = Programada y DNC_PLAN_DESTINO = PPC_FOLIO + PPC_CURSO_CLAVE; por cada justificada, Justificada con su motivo (§10.1).
- DNC_FECHA_SIGUIENTE se recalcula con el PPC_FECHA_INICIO más próximo de los planes General, Centro o Área sucesores (especificación de la DNC, §1.2) ⚑.
- Las variables de la Comisión (PLAN_VIGENTE, VIGENCIA_PLAN, INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS) se actualizan (§10.2).
- Se guarda PPC_I12_PAGINA y el marcador «I.12 Productividad» del PDF generado; al cargar el PDF firmado, si su número de páginas difiere del generado, RH confirma la página ⚑.
- Gestión de cursos recibe los cursos del plan para programarlos y avisarlos (§10.4).

---

## 6. DC-2

- **Uno por plan:** cada PPC-1 tiene su DC-2 con los centros, las personas, las etapas y la vigencia de su alcance. Un centro puede figurar en el DC-2 de varios planes. PPC_CENTRO_PRINCIPAL se elige entre los centros del plan.
- **Disparador:** aprobación del PPC-1; y PPC-4 que cambie la vigencia, las etapas, los centros o el número de personas en más de PPC_DC2_VARIACION_PCT % respecto del último DC-2 (DC-2 actualizado, con la fecha del PPC-4).
- **Llenado:** campo por campo según el modelo, sección 2 (anverso y reverso). Fecha de publicación del formato en el DOF: 14/06/2013, de la tabla normativa. Si los centros adicionales no caben en un reverso, se imprimen los reversos necesarios.
- **Datos faltantes:** si falta un dato obligatorio del formato (domicilio por campos, teléfono), el sistema genera el DC-2 con el campo en blanco y aviso a RH ⚑ (no bloquea la aprobación del plan).
- **Firma:** REP_NOMBRE, autógrafa o electrónica. Se conserva ligado al PPC-1; no se presenta a la autoridad salvo requerimiento.

---

## 7. Calendario (Anexo A) y seguimiento

- **Construcción:** columnas por semana de la vigencia (semanas de lunes a domingo; la semana 1 es la que contiene PPC_FECHA_INICIO ⚑); una marca por curso en la semana de su fecha; si el curso tiene solo mes, la marca va en la primera semana del mes y la celda muestra «mes» ⚑. Filas: puestos del plan (§0.10), agrupados por área.
- **Estados de celda:** «P» al aprobarse; «R» cuando gestión de cursos cierra el curso con lista de asistencia en la que aparece al menos una persona del puesto ⚑. Un curso reprogramado por PPC-4 operativo mueve su «P».
- **Calendario de avance:** botón de RH; mismo formato con «P» y «R» a la fecha de corte (PPC_FECHA_CORTE_CALENDARIO). Lo usan las sesiones de la Comisión, el F-5 (apartado 3) y el expediente único.
- **Tablero de RH:** cursos programados, realizados y vencidos sin realizar por etapa; necesidades A y B pendientes (de la DNC); PPC-3 por vencer de revisión (fuente cambiada).

---

## 8. PPC-3 · Programa de capacitación inicial del puesto

### 8.1 Construcción

- Solo con MOD_PRUEBA = Sí. RH pulsa «Programa de capacitación inicial» en un puesto.
- **Temas propuestos**, del primer origen con datos: (1) PERFIL_CAPACITACION (si es lista, un tema por elemento; si es texto, se muestra como referencia y RH lo desglosa); (2) PERFIL_FUNCIONES y PERFIL_CONEXAS; (3) ACTIVIDADES_PRINCIPALES; (4) captura de RH o de la jefatura del puesto (PERSONA_JEFATURA puede capturar si RH se lo pide ⚑). Sin perfil ni lista, el programa se arma con captura libre; nunca se bloquea.
- **Temas obligatorios sugeridos** ⚑: los temas de la matriz de Axia NOMs para el puesto que deban darse al ingreso (si la matriz lo indica).
- Cada tema guarda su fuente y la versión de la fuente (PERFIL_VERSION).

### 8.2 Estados y versiones

| Estado | Entra cuando | Sale cuando |
|---|---|---|
| Borrador | RH crea el programa o una nueva versión | RH lo aprueba (firma de un usuario de RH ⚑) |
| Vigente | Aprobación | Se aprueba otra versión del mismo puesto |
| Sustituido | Se aprueba otra versión | — |

- Al aprobarse un PPC-3 (nuevo o versión), el sistema crea un PPC-4 con origen «Capacitación inicial» sobre cada plan General, Centro o Área vigente que comprenda el puesto, que se aprueba en automático por la Empresa y se informa: con Comisión, punto propuesto en la siguiente sesión ordinaria; sin Comisión, notificación como el plan (vía Empresa) o entrega al sindicato ⚑.
- Si cambia la versión de la fuente de un tema (perfil), aviso a RH «Revisar el programa de capacitación inicial del puesto»; no cambia el programa.

### 8.3 Validaciones

- (a) Al menos un tema con horas — bloqueante.
- (b) Criterio de aprobación — bloqueante.
- (c) PPC3_SEMANAS ≤ tope del art. 39-B de la tabla normativa — bloqueante. Con PUESTO_DIRECCION_TECNICO = Sí, tope de seis meses; con No, el tope general.
- (d) En el programa del puesto: PPC3_EVAL_FINAL_SEMANA ≤ PPC3_SEMANAS − semanas equivalentes a PPC3_MARGEN_EVALUACION_DIAS (aviso). En la copia individual: fecha de la evaluación final (FECHA_INICIO + semanas) ≤ PERIODO_FIN − PPC3_MARGEN_EVALUACION_DIAS días hábiles (aviso a RH).
- Semanas de los temas dentro de 1..PPC3_SEMANAS — bloqueante.

### 8.4 Copia individual y entrega

- **Disparador:** alta con PRUEBA_OPCION = Capacitación inicial (evento de Axia RH).
- **Contenido:** el PPC-3 Vigente del PUESTO a la fecha de alta, con la sección 6 (Recepción) llena con TRAB_NOMBRE y FECHA_INICIO.
- **Entrega y acuse:** los hace Axia RH en su flujo de firma del alta; PPC3_FECHA_RECEPCION regresa a este módulo.
- **Sin PPC-3 Vigente:** aviso no bloqueante en Axia RH (decisión del usuario; encargo) y alerta a RH de Axia CYA «Puesto sin programa de capacitación inicial con alta en capacitación inicial» ⚑.
- **Versión:** la copia conserva la versión entregada; un cambio posterior del PPC-3 no la modifica.

### 8.5 Firmas

Programa del puesto: usuario de RH que aprueba. Copia individual: la Persona Trabajadora (acuse), en el flujo de Axia RH.

---

## 9. PPC-4 · Modificación del plan

### 9.1 Disparadores

Manual (RH pulsa «Modificar plan») o automático: PPC-3 aprobado; alta de centro (RH elige el plan General o Centro al que se agrega, o crea un plan con alcance Centro); puesto sin curso en un programa vigente (borrador con el puesto agregado al plan que comprende su centro y área); necesidades nuevas de la DNC-5 que RH decide programar (desde la bandeja); acuerdo de productividad registrado (PPC_PROD_ACUERDOS pasa a Sí).

### 9.2 Clasificación

El sistema clasifica como **Sustantiva** si el cambio agrega o suprime cursos, cambia puestos destinatarios, vigencia, etapas, centros, áreas, alcance o acciones de productividad; si no, **Operativa** (fecha, horario, agente equivalente, grupos). RH no puede bajar una sustantiva a operativa ⚑. Un PPC-4 que quite un centro o un área solo se aprueba si el par queda comprendido en otro plan General, Centro o Área desde el día siguiente ⚑.

### 9.3 Flujo y firmas

| Tipo | Flujo | Firmas |
|---|---|---|
| Sustantiva | Misma vía que el plan (§5.1 a §5.3), con PPC4_F1_FOLIO o PPC4_NOTIFICACION_FECHA; con la misma salida de constancia (PPC4_ACUERDO = Sin sesión o Sin firma, PPC4_CONSTANCIA_FECHA_ENTREGA) | Las del PPC-1 según la vía y el resultado |
| Operativa | La aprueba RH; con Comisión, el sistema propone el punto «Modificaciones operativas al plan» en la siguiente sesión ordinaria | Usuario de RH |
| Origen Capacitación inicial | §8.2 | Usuario de RH |

### 9.4 Efectos

Actualiza el plan vigente (los cursos y el calendario reflejan la última modificación aprobada; el PPC-1 original no se reimprime). Genera DC-2 actualizado según §6. Actualiza vínculos con la DNC.

---

## 10. Interfaces

### 10.1 Con la DNC

Lee: necesidades aprobadas y DNC-5 (§4.2), folio y fecha de la DNC-1. Entrega: DNC_NECESIDAD_ESTADO (Programada · Justificada) y DNC_PLAN_DESTINO; la justificación con su motivo; el PPC_FECHA_INICIO más próximo de los planes sucesores para DNC_FECHA_SIGUIENTE (§5.5); los PPC-3 Vigentes por puesto para la DNC-1, apartado VII.D. Con la DNC anual (decisión del usuario), la DNC del periodo debe cerrarse antes de PPC_FECHA_INICIO del plan siguiente.

### 10.2 Con la Comisión

Lee: estado e integrantes; F-1 ligados. Entrega: el proyecto del plan y los PPC-4 en solo lectura; los puntos propuestos del orden del día («Aprobación del plan y programas», «Modificaciones operativas al plan», «Programas de capacitación inicial aprobados»); las variables calculadas:

| Variable de la Comisión | Valor |
|---|---|
| PLAN_VIGENTE | Sí si hay al menos un PPC-1 Vigente |
| VIGENCIA_PLAN | Por cada plan vigente: «{PPC_FOLIO} ({PPC_ALCANCE_TITULO o «General»}), del PPC_FECHA_INICIO al PPC_FECHA_FIN», separados por punto y coma |
| FECHA_LIMITE_PLAN | La PPC_FECHA_LIMITE_PRIMER más próxima de los centros sin plan General, Centro o Área |
| INICIO_PLAN, FIN_PLAN | Por plan vigente: PPC_FECHA_INICIO, PPC_FECHA_FIN |
| ETAPA_ACTUAL | Por plan vigente: número de la etapa que contiene la fecha del documento |
| TOTAL_ETAPAS | Por plan vigente: PPC_TOTAL_ETAPAS |

Con varios planes, el F-5, apartado 3, necesita una fila por plan vigente (punto para el Cerebro; §13, punto 9).

### 10.3 Con Axia RH

Lee las variables de §2.1. Entrega: el PPC-3 Vigente por puesto (folio, versión, PDF) para la copia individual; recibe PPC3_FECHA_RECEPCION.

### 10.4 Con gestión de cursos (futuro)

Entrega por curso aprobado: clave, plan, nombre, objetivo, contenido, puestos y centros, personas, modalidad, horas, sesiones, etapa, fechas, horario, jornada, agente y tipo, evaluación y criterio, NOM y norma. Gestión de cursos genera los avisos a las personas de los puestos destinatarios (PPC_AVISO_DIAS antes), aplica el procedimiento de selección (I.6) para formar grupos y devuelve el cierre con lista de asistencia (para la «R» del Anexo A) y el número de personas capacitadas. Cada curso lleva el PPC_FOLIO de su plan.

### 10.5 Con Axia NOMs

Lee la matriz (§4.2). No entrega datos.

### 10.6 Con el expediente único de inspección

Expone, por empresa, centro y fecha (especificación del expediente único, §2.2): los planes vigentes que comprenden un centro, con su alcance, fechas y estado; por plan, el PPC-1 firmado con sus anexos, la constancia de difusión o de solicitud oportuna, los PPC-4 aprobados, el DC-2 vigente, PPC_I12_PAGINA, PPC_PROD_ACUERDOS y PPC_AUTODIAGNOSTICO calculado al momento; el calendario de avance a una fecha; los cursos de cada plan con su fecha programada y su estado P/R por puesto; los PPC-3 vigentes por puesto y las copias individuales con acuse; y los puestos de cada plan, para el inciso 8 d). Para el inciso 8 b), la continuidad y el plazo del primer plan se miden solo con planes General, Centro o Área (§0.10).

---

## 11. Accesos, datos personales y archivo

### 11.1 Accesos

| Dato | RH | Jefatura | Personas trabajadoras | Integrantes de la Comisión |
|---|---|---|---|---|
| PPC-1 vigente, PPC-4 aprobados, calendario | Sí | Sí, solo lectura ⚑ | Sí, solo lectura, en su usuario ⚑ | Sí, solo lectura |
| Proyecto del plan en revisión | Sí | No | No | Sí (vía Comisión) |
| Presupuesto | Sí | No | No | No |
| PPC-3 del puesto | Sí | El de los puestos a su cargo ⚑ | No (recibe su copia individual) | Sí, solo lectura |
| Copia individual del PPC-3 con acuse | Sí | La de su equipo ⚑ | La suya | No |
| DC-2 | Sí | No | No | Sí, solo lectura ⚑ |

Motivo de que las personas trabajadoras vean el plan: no contiene nombres y, en una inspección, el inspector les pregunta qué cursos recibieron y de qué temas (referencia, sección 3).

### 11.2 Datos personales

El PPC-1, el DC-2, el calendario y el PPC-4 no llevan nombres de personas. La copia individual del PPC-3 lleva TRAB_NOMBRE y se trata conforme al aviso de privacidad para personas trabajadoras. El presupuesto es información interna.

### 11.3 Archivo

Se conservan, sin borrado automático, todos los planes, modificaciones, DC-2, PPC-3 (todas las versiones) y copias individuales, a disposición de la STPS (art. 153-F Bis LFT), conforme a la tabla transversal de conservación ⚑. Botón «Expediente del plan», por plan (además del expediente único): índice en PDF con el PPC-1, sus PPC-4, el DC-2 vigente, el calendario de avance, el F-1 ligado o la constancia de difusión, y el autodiagnóstico del rubro 8.

---

## 12. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Empresa contrata Axia CYA, opera desde hace años y no tiene plan | Alertas «Primer plan» y «Plan fuera de plazo» |
| 2 | Centro con CENTRO_INICIO_OPERACIONES hace 20 días hábiles, sin plan | Alerta «Primer plan» con fecha límite a 40 días hábiles |
| 3 | Nuevo plan con PPC_VIGENCIA_MESES = 12 e inicio 01/01 | Fin 31/12; una etapa del 01/01 al 31/12 |
| 4 | RH captura vigencia de 30 meses | Bloqueo (validación 5) |
| 5 | Puesto activo sin ningún curso | Bloqueo al enviar (validación 1) |
| 6 | Necesidad A en curso de la etapa 2 sin plazo propio ni justificación | Bloqueo (validación 2) |
| 7 | Necesidad B sin curso ni justificación | Bloqueo (validación 3) |
| 8 | Necesidad C sin curso | Permitido; queda Pendiente en la DNC |
| 9 | Curso sin criterio de aprobación | Bloqueo (validación 4) |
| 10 | Dos objetivos con el mismo orden | Bloqueo (validación 8) |
| 11 | I.12 sin acción en Cambios ni Medidas | Bloqueo (validación 9) |
| 12 | Plan sucesor que inicia 15 días después del fin del anterior | Aviso de hueco (validación 10); permite aprobar |
| 13 | Curso de la matriz de NOM con estándar y PPC_CURSO_NORMA = «No aplica» | Aviso (validación 11) |
| 14 | Ningún curso con norma | I.4 imprime el párrafo «La Empresa no identificó…» |
| 15 | Curso con agente «Proveedor de bienes o servicios» | I.7 imprime el párrafo de proveedores |
| 16 | Comisión instalada; F-1 con acuerdo | PPC_ACUERDO = Sí; firman Empresa, coordinación y secretaría; I.1 variante con acuerdo |
| 17 | Comisión instalada; F-1 con el asunto sin acuerdo | PPC_ACUERDO = No; firma solo la Empresa; I.1 variante sin acuerdo |
| 18 | Sin Comisión, con sindicato | Vía Sindicato; firma del sindicato obligatoria |
| 19 | Sin Comisión ni sindicato, 30 personas | Recomendación de integrar la Comisión; vía Empresa; notificación a cada persona; constancia de difusión |
| 20 | Sin Comisión ni sindicato, 8 personas | Sin recomendación; vía Empresa |
| 21 | Plan aprobado | DC-2 generado con fecha 14/06/2013 en el recuadro; necesidades vinculadas pasan a Programada en la DNC |
| 22 | Empresa con 5 centros | DC-2: anverso con el centro principal, reverso con 4 centros |
| 23 | PPC-4 que agrega un curso | Sustantiva; misma vía que el plan |
| 24 | PPC-4 que cambia solo la fecha de un curso | Operativa; aprueba RH; punto propuesto en la siguiente sesión |
| 25 | PPC-4 que agrega un centro y sube personas 25 % | DC-2 actualizado |
| 26 | Puesto sin perfil ni lista; RH crea PPC-3 | Captura libre de temas; se aprueba |
| 27 | PPC-3 de 14 semanas en puesto operativo | Bloqueo (validación c) |
| 28 | PPC-3 con evaluación final en la última semana | Aviso (validación d) |
| 29 | Se aprueba la versión 2 de un PPC-3 | La versión 1 pasa a Sustituido; PPC-4 automático con origen Capacitación inicial; las copias ya entregadas conservan la versión 1 |
| 30 | Alta con capacitación inicial en un puesto sin PPC-3 vigente | Aviso en Axia RH; alerta en Axia CYA |
| 31 | Gestión de cursos cierra un curso con asistentes de 2 de 3 puestos destinatarios | Anexo A: «R» en esos 2 puestos; «P» en el tercero |
| 32 | Autodiagnóstico con plan vigente completo, sin cursos de proveedores | Incisos a) a i) «Cuenta»; j) «No aplica» |
| 34 | Comisión instalada; proyecto entregado con lectura registrada; PPC_PLAZO_CONSTANCIA_DIAS vencido sin F-1 | Se habilita «Aprobar por la Empresa con constancia»; PPC_ACUERDO = Sin sesión; I.1 variante sin sesión; constancia de solicitud oportuna; firma solo la Empresa; la DNC recibe los vínculos; autodiagnóstico a) «Cuenta» |
| 35 | Vía Sindicato; plazo vencido sin plan firmado y sin acuse de entrega cargado | El botón de constancia no se habilita hasta cargar el acuse; con el acuse, PPC_ACUERDO = Sin firma y firma solo la Empresa |
| 36 | Empresa con plan General vigente; RH crea un plan con alcance Centro para un centro del General | Bloqueo por traslape con el folio del plan General |
| 37 | Plan General vigente y plan por Tema «seguridad y salud» vigente | Ambos se aprueban; el Tema no lleva Anexo B ni I.11; I.4 de cada uno remite al otro |
| 38 | Plan por Centro para el centro 1 y plan por Centro para el centro 2, con vigencias distintas | Dos DC-2; la Comisión recibe VIGENCIA_PLAN con ambos; DNC_FECHA_SIGUIENTE con el inicio más próximo de sus sucesores |
| 39 | Alta de una persona en un puesto nuevo que no está en ningún plan vigente | Alerta «Puesto sin curso en un programa vigente»; RH genera un PPC-4 desde la alerta |
| 40 | Plan por Área aprobado cuando otra área del mismo centro no tiene plan | Validación 12: aviso con la lista; PPC_COBERTURA_COMPLETA = No; I.4 sin la afirmación de cobertura conjunta |
| 41 | Centro nuevo con CENTRO_INICIO_OPERACIONES; RH crea un plan con alcance Centro dentro del plazo | Se cierran «Centro nuevo» y «Primer plan» del centro; el plazo se mide por centro |
| 42 | Se aprueba un PPC-3 de un puesto presente en dos planes por Centro | Un PPC-4 automático en cada plan |
| 43 | Plan por Tema que vence sin sucesor | Sin alerta «Siguiente plan» ni «Sin plan vigente» |
| 33 | Cualquier impreso del módulo | Sin nombres de personas (salvo la copia individual del PPC-3); sin marcas; Arial 12; cuerpo justificado, salvo el DC-2; sin AEXIS ni AXIA |
| 44 | PPC-1 vía Empresa, con DNC aprobada | Apéndice vertical en página nueva, con el renglón de la DNC y su folio, sin el de las Bases |

---

## 13. Pendientes que afectan la programación

1. **Comisión que no sesiona y sindicato que no firma:** resuelto por la decisión 15 precisada (aprobación con constancia, §5.1, punto 5, y §5.2). Al equipo de acompañamiento de Axia le llegan las alertas de revisión y de constancia habilitada (Axia Plataforma: destinatario interno).
2. **Encargos a Axia RH:** CENTRO_INICIO_OPERACIONES; domicilio del centro por campos; teléfono y correo de la empresa; CURP del titular si es persona física; duración del periodo de capacitación inicial (PERIODO_FIN y PUESTO_DIRECCION_TECNICO ya existen); lectura del PPC-3 vigente y generación de la copia individual con acuse; aviso no bloqueante del alta sin PPC-3.
3. **Encargos a Axia Plataforma:** prefijo PPC_ en el diccionario y equivalencias con las variables PLAN_ de la Comisión; tipos PPC1, PPC3 y PPC4 en DOC_FOLIO; notificación con registro de lectura del plan y de los PPC-4 (vía Empresa) y de los avisos de curso; función de solo lectura del plan para todas las personas trabajadoras; fecha del DC-2 en la tabla normativa; plazos del primer plan y del centro nuevo, y tope de vigencia, en la tabla normativa.
4. **Encargo a Axia NOMs:** en la matriz, periodicidad, si la capacitación se da al ingreso y, si existe, la norma o estándar de competencia.
5. **Comisión (especificación):** puntos del orden del día «Aprobación del plan y programas», «Modificaciones operativas al plan» y «Programas de capacitación inicial aprobados»; captura de PPC_ACUERDO desde el F-1; integración voluntaria recomendada con más de CMPCA_PLANTILLA_RECOMENDADA personas.
6. **DNC:** DNC_PERIODICIDAD_MESES = 12 por omisión (decisión del usuario: DNC anual).
7. **Gestión de cursos:** catálogo de cursos y agentes con registro STPS; avisos con registro de lectura; grupos según I.6; cierre con lista de asistencia; sin convenio para la capacitación fuera de la jornada ni validación contra la jornada (decisión G5; Nota de Cerebro 11); cada curso con el PPC_FOLIO de su plan.
8. **Reglas ⚑:** requieren confirmación del Cerebro o del programador. Ninguna cambia el texto que se imprime.
9. **Varios planes (E10), efectos en otros módulos** (no se modifican aquí):
   - **Comisión:** el F-5, apartado 3, con una fila por plan vigente (INICIO_PLAN, FIN_PLAN, ETAPA_ACTUAL, TOTAL_ETAPAS); el acta de instalación (SÉPTIMO) recibe VIGENCIA_PLAN como lista; el punto «Aprobación del plan y programas» lleva el folio y el alcance del plan.
   - **DNC:** DNC_FECHA_SIGUIENTE con el inicio más próximo de los planes General, Centro o Área sucesores; DNC_PLAN_DESTINO ya identifica el plan por su folio.
   - **Expediente único:** inciso 8 b) (continuidad y plazo del primer programa) medido solo con planes General, Centro o Área; los planes por tema cuentan para 8 a) y 8 d).
   - **Constancias y SIRCE:** periodos del SIRCE por plan (ya previsto en el corte del expediente, sección 4, punto 6).
   - **Axia Plataforma:** alta en el diccionario de PPC_ALCANCE, PPC_ALCANCE_CENTROS, PPC_ALCANCE_AREAS, PPC_ALCANCE_TEMA, PPC_ALCANCE_TITULO, PPC_OTROS_PLANES, PPC_COBERTURA_COMPLETA y PPC_I12_PAGINA.

---

## 14. Impacto en el sistema

Variables nuevas que define esta especificación (las del modelo están en su apartado «Impacto en el sistema» y no se repiten):

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| PPC_ALCANCE, PPC_ALCANCE_CENTROS, PPC_ALCANCE_AREAS, PPC_ALCANCE_TEMA, PPC_ALCANCE_TITULO, PPC_OTROS_PLANES, PPC_COBERTURA_COMPLETA, PPC_I12_PAGINA | Ver el «Impacto en el sistema» del modelo v3.3 | — | — | Varios planes por empresa (§0.10); remisión de productividad del expediente único |
| PPC_ESTADO | Calculada (plan) | Borrador · En revisión · Aprobado · Vigente · Concluido | §1.1 | Flujo; alertas; PLAN_VIGENTE |
| PPC_FECHA_LIMITE_PRIMER | Calculada por centro | Fecha | CENTRO_INICIO_OPERACIONES del centro + plazo de la tabla normativa | Alertas; FECHA_LIMITE_PLAN de la Comisión |
| PPC_COMISION_FECHA_ENTREGA | Evento (plan y PPC-4) | Fecha | Fecha de «Enviar a la Comisión»; equivale a PPC_CONSTANCIA_FECHA_ENTREGA (vía Comisión) | Alertas |
| PPC_COMISION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 10; ≥ 1 | Alerta de revisión de la Comisión o del sindicato |
| PPC_PLAZO_CONSTANCIA_DIAS, PPC_CONSTANCIA_FECHA_ENTREGA, PPC_CONSTANCIA_FECHA_VENCIMIENTO, PPC_CONSTANCIA_DESTINATARIOS, PPC_CONSTANCIA_MEDIO, PPC4_ACUERDO, PPC4_CONSTANCIA_FECHA_ENTREGA | Ver el «Impacto en el sistema» del modelo v3.2 | — | — | Aprobación con constancia |
| PPC_CURSO_ORIGEN | Evento (curso) | DNC · NOM · Capacitación inicial · Propuesta · RH | Obligatorio | Objetivos sugeridos; reglas de eliminación |
| PPC3_ESTADO | Calculada (PPC-3) | Borrador · Vigente · Sustituido | §8.2 | Copia individual; Anexo B |
| PPC_NOTIFICACION_ESTADO | Evento (por persona) | Notificada · Leída | — | PPC_NOTIFICADAS; PPC_LEIDAS |

**Eliminada en la v1.2:** PPC3_PUESTO_TOPE_SEIS_MESES (sustituida por PUESTO_DIRECCION_TECNICO, Nota de Cerebro 1).
