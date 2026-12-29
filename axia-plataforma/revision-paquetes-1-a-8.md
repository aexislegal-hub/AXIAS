# Reporte de los paquetes 1 a 8 — respuestas de Axia Plataforma

Cerebro de Axia Plataforma · 29/12/2026. Responde al «Concentrado de reportes, paquetes 1 a 8» del programador (29/12/2026; PR #61 del software en borrador; nada en producción). Cotejado con `main` de AXIAS al 27/12/2026.

**Cómo se lee.**
- **Se confirma:** la lectura es correcta; no hay cambio.
- **Se corrige:** cambia lo programado. Manda sobre el texto anterior.
- **Falta:** la especificación sí lo define; se programa.
- **Espera a la línea:** falta un texto, una lista o una regla que decide la línea. Aplica lo de «Mientras tanto» y no lo inventes.

Lo que no aparece aquí y venía en «Qué se programó» se da por recibido, sin observaciones; AEXIS no ha revisado el software, solo el reporte.

---

## 1. Orden de trabajo

1. **Bloque A (sección 2): correcciones antes de publicar.** Pueden borrar datos, enseñar algo a quien no debe, pagar de menos o dejar sin prueba un acto.
2. **Bloque B (sección 3): conexiones entre paquetes** que quedaron en «sin dato» y ya se pueden cerrar.
3. **Bloque C (sección 4): lo que falta programar,** en el orden de la tabla.
4. **Respuestas a las lecturas** (sección 5), paquete por paquete.
5. **Preguntas F-1 a F-4, F-6 y F-7** de la corrida 7, sección 3: el concentrado no las contesta. Contéstalas en el siguiente reporte. En la F-7, di si la renumeración y las remisiones que ya programaste para la «Pieza común de políticas» bastan para guardar las plantillas por numeral con clave fija.

Al terminar, corre de nuevo los casos de acceso, firma, plazos y datos sensibles de lo que tocaste.

---

## 2. Bloque A: correcciones antes de publicar

| # | Punto del reporte | Respuesta |
|---|---|---|
| A1 | P7, F6 C8: las emisiones no exhibidas se borran en la tarea diaria | **Se corrige.** Nada se elimina automáticamente (bitácora y conservación, 5.3). Al cumplir su año, la emisión pasa a «Plazo cumplido» y entra a la bandeja mensual; se elimina solo si se aprueba, con acta ELI, y nunca con una retención vigente **o propuesta** (5.4). El caso 13 de F6 («Eliminada») se lee como «propuesta para eliminar». Quita el borrado de la tarea diaria y revisa que ninguna otra lo haga |
| A2 | P5, Investigación 5.1: «Dirección» se leyó como puesto de confianza sin jefe | **Se corrige.** Va al canal si la persona señalada tiene perfil de RH; es REP_NOMBRE o Administrador de la Empresa; está en COMPLIANCE_PA_DIRECCION; tiene fila activa en COMITE_INTEGRANTES; o es DENUNCIAS_ENLACE o su suplente. Tu criterio (puesto de confianza sin jefatura) se conserva como condición adicional, porque solo agrega protección. Con cualquiera de ellas basta |
| A3 | P2, votación del Comité por puestos y FD-3 con dos firmas; P5, no conflicto, votación y recusación sin pantalla | **Se corrige: es una sola pieza y condiciona la validez de la sanción.** Cada integrante asignado acepta la declaración de no conflicto antes de ver el expediente y registra su voto (EXP_COMITE_VOTOS; RIT 4.8; Comité, 2.3 y 2.4, textos en 11.2). Firman el FD-3 quienes votaron con la mayoría o, si se aplicó el voto más favorable, todos los que votaron. Mientras no esté, no se emiten FD-3 con clientes |
| A4 | P2, SALARIO_BASE_PRESTACIONES «no entra» al SDI | **No se confirma. Espera a Axia RH.** Es cierto que esa base se definió solo para aguinaldo, vacaciones y prima vacacional. Pero el SDI es «cuota diaria + parte proporcional de prestaciones» (módulo 4, 4.3), y los arts. 84 y 89 de la LFT incluyen las prestaciones que se entregan por el trabajo. Dejar fuera la despensa fija bajaría una indemnización. **Mientras tanto:** si el puesto tiene PRESTACIONES_FIJAS, el sistema no da por definitivo un cálculo que use el SDI y avisa: «Revisa el salario integrado: este puesto tiene prestaciones fijas». El contador puede usar cifra propia |
| A5 | P2, Pagos 4.4: el pago al alza con evidencia queda «Pagada» | **Se corrige.** Toda diferencia fuera de PAGO_TOLERANCIA, a la baja o al alza, queda «Observada» hasta que el contador la acepte (4.4 y 4.6) |
| A6 | P1, entrevista: «Por confirmar» por documento y sección | **Se corrige.** Es por dato (DATO_ORIGEN; entrevista inicial, 1 y 4), con «Confirmar» y «Corregir» en cada uno. Si se marca la sección completa, una persona confirma de golpe datos que no revisó y el sistema los imprime en contratos |
| A7 | P1, testigos: solo se excluye a quien se negó | **Se corrige.** Además de ser distintos entre sí y de la persona, aplica las exclusiones que ya dicen las especificaciones: la jefatura no puede ser testigo en COMP-PA, COMP-PF y COMP-PO-035 (reglas 4.8 bis) |
| A8 | P5, COMP-PR firmado con la contraseña del portal | **Se corrige.** La contraseña abre el portal, pero no es una firma: la firma de la Persona Trabajadora es con código de un solo uso o autógrafa (firma electrónica v1.5). **Mientras no haya correo ni SMS** (en pausa): firma autógrafa con carga del escaneo, en todo documento que pida firma. El «registro de lectura» sí puede quedarse con la sesión del portal |
| A9 | P5, V20 «oculta» nombres, puestos, áreas, lugares y fechas | **Se corrige.** V20 es una **alerta que marca el texto**; la persona lo confirma o lo corrige antes de firmar. No ocultes ni cambies texto. No se aplica a las columnas de responsable y fecha ni a las firmas |
| A10 | P5, TXT-IN-ARCHIVAR imprime «antes del» con el último día del plazo | **Se corrige.** Así la persona entiende que ese día ya no puede pedirlo. Axia Compliance ajustará el texto a «a más tardar el». **Mientras tanto,** imprime en la marca el día siguiente al último del plazo |
| A11 | P6, GPS: quien consulta elige su puesto de una lista | **Se corrige.** El sistema toma el PUESTO del alta del usuario y lo compara con COMPLIANCE_VH_GPS_CONSULTA. Quien consulta no puede declarar su propio permiso; solo captura vehículo, periodo y motivo |
| A12 | P6, puertas abiertas: una Dirección vacante no pasa al representante | **Se corrige.** Al causar baja la última persona de COMPLIANCE_PA_DIRECCION, hay alerta y vuelve al representante legal (COMP-PA, 13.3). Si no, la petición se queda sin quien la conteste |
| A13 | P6, mensaje a RH: se reconoce a la persona por su correo | **Se corrige.** Se reconoce por su alta (USUARIO_CURP contra TRAB_CURP; usuarios, 4 y 16). El correo del portal es personal y puede ser distinto del de su usuario de RH |
| A14 | P3, NOM-019 3.14.2: la convocatoria no se ve en el portal y se usa la fecha del registro | **Se corrige.** Esa fecha haría que la fila N037-16 dijera «Cumple» sin que nadie haya recibido la convocatoria. Publícala en el portal del personal a distancia. **Mientras tanto,** solo se admite «Correo», con su fecha y la evidencia del envío |
| A15 | P6, trabajo flexible 2.2: «área» como la jefatura y quienes dependen de ella | **Se corrige.** Es AREA del organigrama, como dice la especificación («personas activas del área»), con todos los turnos que cambian. Una consulta que deja fuera a parte del área no sirve como prueba |

---

## 3. Bloque B: conexiones que ya se pueden cerrar

Los paquetes 5, 6 y 7 ya existen; estos datos dejan de ser «sin dato». Corre los casos que cruzan los dos paquetes.

| De | A | Qué se conecta |
|---|---|---|
| Axia Compliance | Axia CYA | Catálogo POLCAP (filas, destinatarios, eventos, preguntas, guías y prioridades) y EXP-3 con COMPLIANCE_TA_REGISTRO (Capacitaciones que piden otras líneas, 1 a 3) |
| Axia CYA | Axia Compliance | CMP-CP-07, CMP-TF-08 y las demás filas con «Dato de Axia CYA»; habilitación del Comité, de las personas consejeras y del padrón por constancia |
| Axia REPSE | Axia CYA | Rubros 2 y 3 del expediente único con REPSE_PREPARACION. Solo al autodiagnóstico, nunca al exhibible |
| Axia RH, módulo 9 | Axia CYA | Consulta 16.8: si el centro ya está obligado al registro electrónico, desde cuándo y si ya opera un sistema |
| Axia RH | Axia REPSE | AVISO_CLIENTES_ARCHIVO, _VERSION y _FECHA. Las calcula la publicación del aviso de privacidad (paquete de contratación, cambio 38; kit 3.3); si están vacías, falta esa parte en Axia RH |
| Axia RH, módulo 9 | COMP-TF | Pregunta «¿Ya se consultó?» al importar un rol, con sus cuatro respuestas (COMP-TF, 2.2; módulo 9 desde la v1.8) |
| Conservación | Axia REPSE | Eventos de inicio de las filas C1 a C11: el motor los calcula (bitácora, 5.2) |
| COMP-AN (configuración) | Investigación, COMP-RA y TI | **COMPLIANCE_ORGANO_CONTACTO sí existe:** diccionario 13.6. Es un nombre y un correo, se captura al configurar COMP-AN, es obligatorio salvo único socio y nunca es la Dirección General. Recibe por enlace de un solo uso, sin usuario (usuarios, 7.4 y 11). Conéctalo con el aviso de posible delito, el ejemplar «-A» de COMP-RA y TI 10.2 |

---

## 4. Bloque C: lo que falta programar

En este orden. Todo está definido en la especificación de cada línea.

| # | Qué | Dónde |
|---|---|---|
| C1 | **Integrantes externos del Comité:** sí tienen usuario, con solo la función calculada; dejan de capturarse por RH | Comité, 10 |
| C2 | Aclaraciones del Comité al canal | Comité, 2.7 |
| C3 | **Jornada:** estado «Conforme» por registro, que nunca llega antes de su fecha límite, y aviso semanal del tope, sin bloqueo | Módulo 9, 4.1, 4.2 y 8.3 |
| C4 | **Vacaciones 1.5:** alerta «¿Alguna de estas prestaciones se paga de forma fija?» y alerta crítica si no queda un bloque de 6 días (Convenio 52 de la OIT, art. 2.4). Los 6 días van en la tabla de parámetros | Vacaciones, 8 y reglas del fraccionamiento |
| C5 | **Cifras legales que siguen en el código,** a tablas con vigencia: art. 110 LFT (un mes de salario y 30 % del excedente), reducción de un mes o 30 días, 40 % de teletrabajo (UMBRAL_TELETRABAJO_PORC), seis meses del art. 41 LFT y 6 días del Convenio 52. No cambian los valores | Prompt maestro, reglas |
| C6 | **Instalaciones de clientes:** medidas y reportes de la NOM-019 desde el portal; responsable precargado del centro de adscripción (CLIENTE_INSTALACION_CENTRO) en la NOM-017 | NOM-019, 3.18; NOM-017, 12.5 b |
| C7 | **Puertas abiertas:** candado de publicación (V4), revisión de jornada (V6), reasignación, recordatorios, exportaciones e informe | COMP-PA |
| C8 | **Viáticos:** V10 y V12 a V15, tarjetas, días en casa, habitación compartida, emergencias, recordatorios y exportación al contador. **El área contable sí existe:** es un perfil con el módulo «Viáticos», en Ver y Descargar (usuarios, 2.5). El responsable y quien autoriza son COMPLIANCE_VT_RESPONSABLE y COMPLIANCE_VT_AUTORIZA_PUESTO, distintos entre sí | COMP-VT |
| C9 | **Vehículos:** COMP-VR y COMP-VL con fotografías, accidentes y robo, vehículo propio y rentado, daño sin aviso y plazos de 5.7 | COMP-VH |
| C10 | **COMP-PO-035:** «Texto por actualizar», difusión con Axia NOMs y V12 en la pantalla de conductas de RH, que impide sancionar a quien no autorizó un examen o denunció | COMP-PO-035, 2.1, 2.4 y 5 |
| C11 | **NOM037-PT desde Axia Compliance** para el cliente sin Axia NOMs | Catálogo de políticas, 3.2 y 6.1; NOM-037, 3.5 bis |
| C12 | Trabajo flexible (informe semestral, recordatorios); vestimenta y fatiga (tareas de uniforme, informe semestral, resumen mensual, revisiones) | COMP-TF, COMP-VS, COMP-PF |
| C13 | **COMP-CN:** el supervisor de la NOM-017 ve si está firmada y registra medidas de su área; no ve el contrato. En una instalación de cliente (LUGAR_TIPO, que ya existe desde el 09/12/2026) **no se ofrece**: el resultado que tienes es el correcto, pero debe salir de ese dato | COMP-CN, 1 y 4 |
| C14 | **REPSE:** ZIP con un PDF por documento, además del índice (F6, 2.2; reglas 1.12); meses y tareas de F5 en el calendario común; personas trabajadoras como designadas para visitas, no solo usuarios (F6, 8) | F5, F6 |

---

## 5. Respuestas a las lecturas

### 5.1 Paquete 1

| Punto | Respuesta |
|---|---|
| Total de páginas dentro de la huella | **Cambia la regla:** el total de páginas **no** entra en la huella. Es un dato de la impresión, no del contenido, y no justifica contratar un servicio. La huella cubre la carátula y el texto; el escaneo firmado conserva su propia huella (reglas v1.18, 1.15) |
| Informe del autodiagnóstico con pdf-lib | **Se acepta.** Debe llevar el mismo texto, orden, colores del semáforo, tipo de letra y membrete; el acomodo puede variar (reglas v1.18, 1.1). Con esto **no se requiere Cloudflare Browser Rendering** |
| Constancia de negativa en PDF: la copia remite al expediente | **Se confirma** |
| El correo nuevo sale solo cuando RH confirma | **Se confirma.** Nunca hay envío automático a un externo (notificaciones 8.5). Se precisó el caso 3 de la corrida 7. El enlace anterior sí se anula de inmediato, y RH ve el pendiente |
| `[SI VARIABLE]` con una variable sola | **Se confirma** y queda como regla (reglas v1.18, 1.13): se cumple con «Sí»; no se cumple con «No» ni sin dato |
| Cierre fiscal en viernes | **Se confirma** (bitácora, 4.1; CFF, art. 12), con los inhábiles del SAT |
| Vigencia de la carátula | **Se confirma.** Excepción: en COMP-PO-035, NOM035-PO y NOM037-PT la vigencia es la fecha de firma |
| «Revisó» comparado por nombre | **Se confirma con un ajuste:** compara primero por persona o usuario; el nombre, solo si no hay esa liga. En NOM035-PO y NOM037-PT «Revisó» no se imprime nunca |
| Sorteo: redondeo hacia arriba | **Se confirma** y queda como regla: al entero siguiente, con un mínimo de uno (componentes v1.4, 8 ter) |
| Perfil por centros: «no descarga» | **Se confirma.** Ver en pantalla, solo lo de sus centros o lo que no tiene datos personales (usuarios, 2.5) |
| Pruebas con fechas fijas | **Se corrige:** usa un reloj de prueba fijo, no la fecha del día. Una falla conocida puede esconder otra |

### 5.2 Paquete 2, Axia RH

| Punto | Respuesta |
|---|---|
| D-02, votos nulos por comisión | **Se confirma** (kit de PTU, nota del 13/12/2026) |
| Personas electas | **Se confirma:** lo dice D-01, punto 1. Los empates, con MECANISMO_DESEMPATE |
| Comisión del cuadro de antigüedades sin usuario | **Se confirma:** los tres documentos son de firma autógrafa (regla 8) |
| Antigüedades 2.1: marca a toda persona con ese tipo de alta | **Se corrige:** marca solo a quien **continuó** después del término, la prueba o la capacitación. Quien sigue en su primer contrato no se marca |
| Regla 5, versión ajustada | **Se confirma** |
| EXP_AUDIENCIA_IMPEDIMENTO, opción larga y corta | **Se confirma** |
| FD-1 con medida sin fecha de fin | **Espera a Axia RH** (texto propuesto en el encargo). Mientras tanto, «Faltan datos» |
| Terminación 7.11 con REP_CARACTER = Titular | **Espera a Axia RH.** Mientras tanto, con titular imprime solo el nombre, sin la coma |
| Modificaciones 11.2, aumento de días en casa | **Espera a Axia RH.** Literal, un aumento sin causa imprimiría un aviso anticipado que no le corresponde. Mientras tanto, la oración del aviso se imprime solo con causa Operación o Falta de condiciones |
| Tope diario en un día sin jornada asignada | **Se confirma** que no bloquea. Agrega el aviso «Esta persona no tiene jornada asignada ese día: revisa que las horas no rebasen el máximo de ley» |
| Aviso de maternidad (art. 103 LSS) | **Espera a Axia RH**, con texto propuesto. Es un aviso interno, no un documento. No lo publiques con otro texto |
| Aviso de sustitución al sindicato | **Espera a Axia RH.** Hay instrucciones, no texto literal. Mientras tanto, no se genera; se avisa a RH que lo prepare con su asesoría |

### 5.3 Paquete 3, Axia NOMs

| Punto | Respuesta |
|---|---|
| Periodicidades de exámenes en «Sin dato» | **Se confirma** hasta que AEXIS apruebe la tabla. Los valores para el borrador están en la NOM-030, 6.1: 12 meses (NOM-009), 12 (NOM-011), 6 (audiometría de la guía, buena práctica) y 12 (NOM-036-1) |
| N035-14, advertencia mensual | **No es un aviso periódico ni tiene destinatario.** Es la advertencia en pantalla al elegir el mes de regularización; el texto está en 8.1, punto 4. «Cualquier mes» quiere decir que se muestra elijas el mes que elijas |
| N037-16 | **Se confirma** manual solo con sindicato y en la comisión mixta de capacitación (11.1). Sin sindicato se lee sola de la NOM-019 (ver A14) |
| NOM037-PM imprime la lista del modelo | **Se corrige:** con la tabla en borrador, las actividades son texto libre (6.4) |
| AG_EXPUESTOS | **Se confirma:** propone y el responsable confirma |
| «Determinado» sin puestos | **Se confirma.** «Sin puestos expuestos» es un valor de EXP_ESTADO |
| NOM-019 4.1 y 3.16.2; NOM-017 3.11 | **Se confirman** |
| REPSE_PROVEEDORES sin Axia REPSE | **Se confirma.** Debe ser la misma tabla: al contratar Axia REPSE no se vuelve a capturar |
| Etiquetas de 3.8 bis | **La lista literal ya está en la v1.5:** Pendiente · Realizada con exposición comprobada · Realizada sin exposición comprobada · No acudió · No autorizó |
| Anexo 2 de NOM037-PT empieza en minúscula | **Regla general nueva** (reglas v1.18, 1.13): si una condición quita el inicio de una celda, un renglón o una oración, la primera letra que queda se imprime en mayúscula |
| «Diagrama del política» | **Se corrige:** el título nunca se arma con una fórmula. Se imprime el que trae el modelo de cada documento; por ejemplo, «Anexo 1. Diagrama del cambio de modalidad» (reglas v1.18, 1.17) |
| Tablas de sugerencias sin migración | **Se confirma** |

### 5.4 Paquete 4, Axia CYA

Las cinco lecturas **se confirman**: apéndices solo en actas sin firmar o nuevas (casos 29 a 31); columna «en qué Base» literal; «regularizada» si algún puesto sigue con personas; REPSE_EMPRESA con registro vigente, por vencer o vencido con renovación en trámite; y lo ya aprobado no se regenera.

### 5.5 Paquete 5, canal, Comité e investigación

| Punto | Respuesta |
|---|---|
| Folio aleatorio | **Se confirma** |
| V5 y 5.5 | **Se corrige en parte.** V5 bloquea solo si el padrón no tiene mitades por origen (plantilla de 15 o más). El mínimo de 5.5 (tamaño + 4 por origen y al menos 2 de cada sexo) es una **alerta** con el texto de que es una recomendación; nunca bloquea |
| Texto de cierre de la ruta ordinaria | **Usa TXT-CIERRE-ACRED, -PARCIAL o -NOACRED** (11.2) según el resultado; la Unidad no escribe otro. Axia Compliance confirma |
| Pregunta de consentimiento para revelar la identidad | **Espera a Axia Compliance,** con texto propuesto. Mientras tanto no se ofrece: vacío cuenta como «No» y V23 protege la identidad |
| TXT-DELITO | **Espera la lista** de Axia Compliance. Mientras tanto se imprime sin la última oración («Estas instituciones pueden apoyarte…»). El derecho a denunciar sí se informa siempre |
| COMP-CD y COMP-PR «solo NOMs» | **Espera a Axia Compliance:** se piden los párrafos completos. Mientras tanto no se generan para clientes sin Axia Compliance |
| Formulario en dos pasos | **Se corrige:** una pregunta a la vez (3.1). No detiene la publicación |
| «No sé cuál» | **Se confirma:** grave provisional, sin imprimir un nivel |
| Persona externa o desconocida | **Se confirma** (2.8) |
| Sin elementos y falta grave en caso vinculado | **Se confirma, y es importante:** el expediente sigue siendo Interno. Saltarse al Comité revelaría que hubo una denuncia |
| Casillas ☒ y ☐ | **Se confirma** |
| Plan desde la activación; N035-08 como evidencia | **Se confirma** |

### 5.6 Paquete 6, políticas

| Punto | Respuesta |
|---|---|
| Catálogo 1.1 | **Se confirma.** Se corrigió el prompt maestro |
| EPO1: no bloquea, avisa al firmar | **Se confirma** |
| Firma autógrafa escaneada; «Revisada» y «Listo» los marca la Empresa | **Se confirma** |
| Reglas _CONDICION en código | **Se confirma,** si cada fila guarda la clave de su regla y una fila sin regla programada no se puede activar |
| AVISO_GPS_FECHA; reenvío del aviso (punto 32) | **Se confirman** |
| Respuestas de la consulta anual | **Se confirma.** Tampoco la bitácora puede unir persona y respuesta (COMP-TF, 5.4) |
| Leyenda única para la jefatura | **Se confirma.** Los avisos siguen la misma regla (2.6) |
| COMP-PO-035, V10 y «Tercero externo» | **Se aceptan:** V10 queda más estricta de lo escrito, en favor de la persona. Axia Compliance lo anota |
| COMP-CN 2.4, mismos trabajos | **Se confirma con un ajuste:** si razón social y centro coinciden y solo cambia el texto, pregunta «¿Son los mismos trabajos?» en lugar de pedir otra hoja |

### 5.7 Paquete 7, Axia REPSE

| Punto | Respuesta |
|---|---|
| F5 2.3, doce meses | **Se corrige:** son los doce meses **anteriores**, sin el mes del expediente, que al abrirse aún no tiene factura |
| F5 2, días evaluados | **Se corrige:** compara el mes completo con el historial de estados. Basta un día en alguno de los tres estados; no uses una muestra de días |
| F5 2.3, nivel fijo al abrir | **Se confirma,** si una causa nueva a mitad de mes (por ejemplo, una inspección) lo sube a Reforzado desde ese mes. Nunca baja en el mes en curso |
| F5 5.1, solicitudes en lote | **Se confirma,** con la confirmación del responsable |
| F5 6 y 7, rojo explicado | **Se confirma** para los cruces. El rojo de un mes cerrado con faltantes es permanente y no se quita con una explicación (R8) |
| F5 2.1, cobro; Base común 9; F6, indicadores 5 y 6 | **Se confirman** |
| F6 2.2, «último mes» | **Espera a Axia REPSE.** Se propone: el último mes cuyo CIERRE_MES ya pasó. Mientras tanto, el mes anterior al corte, con la leyenda «sin cierre» si falta algo |
| F6 5.3, retenciones | **Se confirma.** Son propuestas que confirma el Administrador o Consultoría |
| F2 8, contrato para el oficio | **Se corrige:** es el contrato de la asignación de la persona (ASIGNACION_CONTRATOS), no el más reciente del Cliente. Un Cliente puede tener varios |
| Constancias del IMSS y credenciales (P11) | **Se confirma** lo que dice el indicador 17: «Fuera de Axia REPSE · Axia RH» |
| Número de personas de la cédula del SUA | **Espera a Axia REPSE.** Se propone que el responsable capture el número al cargar el PDF. Mientras tanto, el cruce sale «Sin dato» |
| Preguntas del anexo 5 | **Las preguntas sí están en el repositorio:** Protocolo de la STPS, páginas 41 y 42 (`axia-repse/referencias/`). Falta decir con qué dato se contrasta cada una: **espera a Axia REPSE.** Mientras tanto, las cuatro programadas |
| Correo fijo con el texto en la página del enlace | **Se confirma:** el correo no lleva datos (notificaciones 8.5) |
| Firma en papel de EV-3 y convenios | **Se confirma** (firma electrónica en pausa) |

### 5.8 Paquete 8, autodiagnósticos

| Punto | Respuesta |
|---|---|
| Claves P-MAQ, P-SQ… | **Se corrige en el software.** Esas claves no existen en AXIAS: son del software. PERFIL_SST_CENTRO usa las del banco, P05 a P19 y P21 (autodiagnóstico NOMs, 7), porque es el mismo catálogo que CUESTIONARIO_APLICABILIDAD (NOM-030, 12.1). Migra por el **texto** de cada pregunta, no por su parecido; la que no coincida queda en «No sé», con tarea para la visita. Incluye respaldo y forma de revertir |
| Verificación humana | **Se acepta lo programado** (ficha firmada, 10 segundos, campo trampa y límite diario): cumple 6.3. No se requiere contratar un servicio para publicar. Si hay abuso, se revisa; un servicio externo obligaría a ajustar el aviso de privacidad |
| Resultado «Revisamos N normas…» | **Se confirma** (E-6) |
| F7: RP08 en No o No sé; A6; E2 primero; sin «Por qué importa» | **Se confirman** |
| Textos de pantalla | **Se aprueban** como textos de interfaz: «Continuar con las preguntas de prestadora», «Elija una respuesta para continuar.» y el mensaje de RP04 |
| RH y CYA usan los textos de NOMs, sin centro ni normas; nota de etapas | **Se confirman** (la nota la ordena la sección 5) |
| Vigencia del banco por versión | **Se confirma.** Cada respuesta guarda la versión con la que se contestó |
| UMA de la fecha del informe | **Se confirma.** El informe dice la fecha de la UMA |
| UMBRALES_NOM (40 %, 3 kg, 1.80 m) | Los valores son los de 2.1. Quedan en borrador hasta que AEXIS los apruebe |
| Informe sin multas; REPSE sin tabla de plazos | **Se confirman.** Se publica sin ese apartado; REPSE espera su tabla |
| Logotipo de 540 KB | Reduce la imagen antes de insertarla. No detiene la publicación |

---

## 6. Lo que depende de temas en pausa

El usuario los dejó en pausa el 21/12/2026. No se resuelven aquí y no detienen los bloques A a C.

| Tema | Qué se queda en prueba |
|---|---|
| Proveedores de correo y SMS | Altas, recuperación de contraseña, envíos al contador, avisos del canal, confirmaciones de REPSE, avisos al representante, código de un solo uso e informes de los autodiagnósticos. **Sin correo no se publican los autodiagnósticos** |
| Firma electrónica | Documentos con dos o más firmantes y firmas por enlace: papel y escaneo |
| Contrato de servicios de AEXIS | Operar el canal con clientes reales (remisión de los tres datos a la Unidad de Atención, PL-25 k) |
| Revisión final de las especificaciones | Las aprobaciones siguen siendo provisionales |

---

## 7. Para publicar

**No publiques, no unas ni apliques migraciones sin autorización expresa de AEXIS.** Orden recomendado:

1. PR #60 (salarios mínimos 2027) y su migración 0019: antes del 01/01/2027. Va solo.
2. Bloque A completo, con sus casos.
3. PR #58, #59 y #61, en ese orden, y migraciones 0020 a 0033 con respaldo probado: que la restauración se haya ensayado, no solo que exista el archivo.
4. Tablas globales, cada una con su fuente y una segunda persona. Prepara para AEXIS una lista por tabla: valor, fuente, artículo o numeral y vigencia.
5. Cada autodiagnóstico, por separado, cuando haya correo.
