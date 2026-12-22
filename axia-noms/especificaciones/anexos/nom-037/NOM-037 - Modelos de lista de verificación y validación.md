# NOM-037 — Modelos de lista de verificación y validación

Conversación NOM-037 · 07/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobados por el usuario (07/12/2026, provisionales)**, con las reglas del apartado 8 y los ajustes de sencillez del 08/12/2026.

Contiene:
- **NOM037-LV**, Lista de verificación de las condiciones de seguridad y salud del lugar de teletrabajo (secciones I y II);
- el **acuerdo de adopción** de la lista por la comisión, para el acta de sesión de la NOM-019;
- **NOM037-VL**, Validación de la lista por la comisión de seguridad e higiene;
- **NOM037-VL-C**, Constancia de cumplimiento de medidas;
- **NOM037-NR**, Comunicación del resultado a la Persona Trabajadora.

Base: decisiones del 07/12/2026 en «NOM-037 - Diagnóstico y diseño» (P3, P4, P5, P6, P11, P12, P14 y D2, D4, D5). Fuente: NOM-037-STPS-2023 (DOF 08/06/2023), cotejada literalmente; LFT 330-A a 330-K.

Convenciones: variables {{…}}; condiciones [SI …] … [FIN SI]; las marcas y las columnas señaladas «no se imprime» no aparecen en el documento. Arial. Sin marca AEXIS ni Axia (C15).

---

## 0. Criterios del diseño

1. **Un reactivo por elemento que verifica la autoridad.** La tabla del 10.3 revisa que la lista «precise» cada inciso de 7.1, 7.2 y 7.3. Cada reactivo trae, en una columna que no se imprime, el elemento que acredita. Así se comprueba que la lista está completa antes de adoptarla.
2. **Solo condiciones del lugar y mecanismos que da la Empresa.** Nada de edad, familiares a cargo, salud, ánimo o disposición personal (depuración del Apéndice 3).
3. **Lenguaje de pantalla.** Preguntas cortas, con respuesta **Sí / No** (08/12/2026: se quitó «No aplica»). Las preguntas se formulan para que «Sí» sea la respuesta favorable, para que la persona y la comisión lean el resultado sin interpretar.
4. **Cada «No» lleva nota.** La persona elige una opción rápida del reactivo o escribe «Otro»; la comisión decide la medida.
5. **Reactivos esenciales.** Si un reactivo esencial queda en «No», la comisión no puede marcar «Apto»: solo «Apto con medidas» (con una medida que lo corrija) o «No apto». Los demás «No» generan observaciones.
6. **Fotografías obligatorias (D2).** La lista no se envía sin las fotografías F-1 a F-3. Si la persona se niega, no procede la autorización.
7. **La lista no traslada la responsabilidad.** El texto lo dice expresamente (5.5): las adecuaciones son a cargo de la Empresa.
8. **Una sola lista en dos secciones** (5.5.1): la I para autorizar un lugar; la II para la comprobación periódica, que repite los reactivos comunes y agrega los de continuidad.

---

## 1. NOM037-LV — Lista de verificación de las condiciones de seguridad y salud del lugar de teletrabajo

### 1.1 Encabezado (precargado; la persona solo confirma)

**LISTA DE VERIFICACIÓN DE LAS CONDICIONES DE SEGURIDAD Y SALUD DEL LUGAR DE TELETRABAJO**

[SI NOM037_LV_SECCION = I]Sección I. Evaluación del lugar propuesto[FIN SI][SI NOM037_LV_SECCION = II]Sección II. Comprobación periódica del lugar[FIN SI]

| | |
|---|---|
| Empresa | {{PATRON_RAZON_SOCIAL}} |
| Centro de trabajo de adscripción | {{CENTRO_NOMBRE}}, {{CENTRO_DOMICILIO}} |
| Persona Trabajadora | {{TRAB_NOMBRE}} |
| Puesto | {{PUESTO}} |
| Lugar de teletrabajo | {{NOM037_LUGAR_DOMICILIO}} ([SI NOM037_LUGAR_TIPO = Domicilio particular]domicilio particular[FIN SI][SI NOM037_LUGAR_TIPO = Otro lugar fijo]otro lugar fijo[FIN SI]) |
| Motivo | {{NOM037_LV_MOTIVO}} |
| Versión de la lista | {{NOM037_LV_VERSION}}, adoptada por la comisión de seguridad e higiene el {{NOM037_LV_ADOPCION_FECHA}} |
| Fecha de llenado | {{NOM037_LV_FECHA}} |

NOM037_LV_MOTIVO: Autorización inicial / Nuevo ingreso (aspirante) / Cambio de domicilio del lugar / Lugar adicional / Comprobación periódica / Alteración de condiciones avisada.

### 1.2 Instrucciones (texto fijo)

Esta lista sirve para comprobar que el lugar donde realizará o realiza teletrabajo tiene condiciones de seguridad y salud. La elaboró la comisión de seguridad e higiene de su centro de trabajo, y la comisión revisará sus respuestas y sus fotografías para validarla.

1. Conteste cada pregunta con «Sí» o «No», según lo que observe en el lugar.
2. Si contesta «No», elija qué sucede o escríbalo en una línea. No necesita resolverlo antes de enviar la lista.
3. Adjunte las fotografías que se piden al final. Son requisito para autorizar el teletrabajo en este lugar: sin ellas, no procede la autorización. Tómelas sin personas y sin documentos ni pantallas con información; el sistema elimina la ubicación que guarda el teléfono en cada fotografía.
4. Llenar esta lista no le hace responsable de las condiciones del lugar ni le obliga a pagar las adecuaciones que la comisión determine: esas adecuaciones corren a cargo de la Empresa.
5. Sus respuestas y fotografías se usan solo para validar el lugar y las conocen la comisión de seguridad e higiene y Recursos Humanos, conforme al aviso de privacidad.

### 1.3 Reactivos comunes (secciones I y II)

Columnas que **no se imprimen**: «Esencial» y «Elemento que acredita».

**A. Lugar y conexión**

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| A1 | ¿Trabajará (trabaja) siempre en este mismo lugar? | Sí | 4.18; 5.1.2 (lugar fijo) |
| A2 | ¿El lugar tiene servicio de internet suficiente para las herramientas de su trabajo? | Sí | 5.1.1 a) |
| A3 | ¿Puede trabajar sin que su espacio sea zona de paso de otras personas? | No | 7.3 a) |

En A2, el sistema ofrece, sin exigirlo, adjuntar un recibo o contrato del servicio de internet (lo acepta la autoridad como evidencia del 5.1.1 a).

**B. Instalación eléctrica**

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| B1 | ¿Hay un contacto eléctrico cerca para conectar su equipo sin extensiones atravesadas en el piso? | Sí | 5.1.1 b) |
| B2 | ¿Los contactos que usa están completos, firmes y sin señales de quemadura? | Sí | 5.1.1 b) |
| B3 | ¿Los cables de su equipo y del lugar están sin partes peladas o expuestas? | Sí | 5.1.1 b) |
| B4 | ¿Conecta su equipo sin unir varios multicontactos entre sí ni sobrecargarlos? | No | 5.1.1 b) |

**C. Orden, iluminación, temperatura y ruido**

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| C1 | ¿El área de trabajo está limpia y ordenada, con lo que más usa al alcance y sin objetos que no necesita? | No | 7.1 a) |
| C2 | ¿El piso y el paso hacia su lugar están libres de objetos o cables con los que pueda tropezar? | No | 7.1 a) |
| C3 | ¿Tiene luz natural o artificial suficiente para leer y trabajar sin forzar la vista? | Sí | 7.1 b) |
| C4 | ¿Su pantalla está libre de reflejos o deslumbramientos de ventanas o lámparas? | No | 7.1 b) |
| C5 | ¿La temperatura y la ventilación le resultan agradables para trabajar? | No | 7.1 c) |
| C6 | ¿El ruido del lugar le permite concentrarse? (No cuente el ruido de la calle o de vecinos que usted no puede controlar.) | No | 7.1 d) |
| C7 | ¿El área está libre de humo y de olores de solventes, pinturas u otras sustancias? | No | 4.4 (agentes químicos); BP |

**D. Mobiliario y postura**

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| D1 | ¿Tiene escritorio o mesa donde apoyar cómodamente los brazos? | Sí | 7.2 a) |
| D2 | ¿Hay espacio libre bajo la mesa para sus piernas, sin cajas u objetos? | No | 7.2 a) |
| D3 | ¿La mesa está libre de bordes filosos o salientes con los que pueda lastimarse? | No | 7.2 a) |
| D4 | ¿Tiene una silla ergonómica o adecuada para su trabajo? | Sí | 7.2 b); 5.7 a) |
| D5 | ¿Al sentarse, sus pies quedan apoyados en el piso o en un reposapiés? | No | 7.2 c) |
| D6 | ¿La parte de arriba de la pantalla queda más o menos a la altura de sus ojos, sin tener que agachar el cuello? | No | 7.2 c) |
| D7 | ¿Alcanza el teclado y el ratón sin estirar los brazos? | No | 7.2 c) |

**E. Organización del tiempo y apoyo de la Empresa** (confirmaciones, no preguntas; 08/12/2026)

Se presentan como tarjetas breves que la persona confirma con «Entendido». Cada una enlaza al apartado de la política.

| ID | Texto de la tarjeta | Esencial | Elemento que acredita |
|---|---|---|---|
| E1 | Su horario y sus pausas son los de su contrato. Si necesita un horario distinto para atender responsabilidades familiares, puede pedirlo desde su portal. | No | 7.3 b) y d) |
| E2 | Al terminar su jornada y en descansos, vacaciones, permisos y licencias, no está obligada a atender comunicaciones de trabajo. | No | 7.3 e) |
| E3 | [SI NOM037_LUGAR_TIPO = Domicilio particular]Si vive una situación de violencia familiar, puede comunicarlo de forma confidencial a {{NOM037_CONTACTO_VF}} y pedir regresar al centro de trabajo o cambiar de lugar.[FIN SI] | No | 7.3 c) (solo en domicilio propio) |

La lista no se envía sin las tres confirmaciones. El documento impreso registra «Entendido» y la fecha.

**F. Emergencias**

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| F1 | ¿Tiene a la mano los números de emergencia de su localidad? | No | BP |
| F2 | ¿Tiene un botiquín de primeros auxilios en el lugar? | No | BP |
| F3 | ¿Puede salir del lugar rápidamente en una emergencia, sin obstáculos? | No | BP |

### 1.4 Reactivos adicionales de la sección II (comprobación periódica)

| ID | Pregunta | Esencial | Elemento que acredita |
|---|---|---|---|
| G1 | ¿Sigue trabajando en el mismo lugar que se validó? | Sí | 6.7; 5.5.1 |
| G2 | ¿El equipo y el mobiliario que le entregó la Empresa funcionan y están en buen estado? | No | 6.4; 5.8 |
| G3 | ¿Las condiciones del lugar siguen igual que en la última revisión? | No | 6.3; 5.5.1 |
| G4 | ¿Avisó todos los incidentes o accidentes que tuvo en el lugar desde la última revisión? | No | 6.9; 4.15 |

Forma de la sección II (08/12/2026):
- La persona ve, por bloque, sus respuestas de la última validación y elige **«Sigue igual»** o **«Cambió algo»**. Solo con «Cambió algo» se editan las respuestas de ese bloque.
- Las tres fotografías se piden de nuevo (D2).
- Las confirmaciones E1 a E3 se vuelven a mostrar con «Entendido».
- El documento impreso de la sección II muestra la respuesta vigente de cada reactivo y marca los que cambiaron.

Reglas de la sección II:
- G1 en «No»: la lista se detiene y el sistema abre el aviso de cambio de domicilio (6.7) y una sección I para el lugar nuevo.
- G2 en «No»: abre una solicitud de mantenimiento en NOM037-PM.
- G3 en «No»: la nota es obligatoria y la comisión la trata como el aviso del 6.3.
- G4 en «No»: el sistema abre el aviso del 6.9 para que lo registre ahora.

### 1.5 Fotografías (obligatorias)

| Clave | Qué fotografiar | Reactivos que respalda |
|---|---|---|
| F-1 | Vista general del área de trabajo, de modo que se vea el espacio alrededor de la mesa | A3, C1, C2, C3, F3 |
| F-2 | La mesa y la silla, con el equipo colocado como trabaja | D1 a D7, C4 |
| F-3 | El contacto o los contactos donde conecta el equipo y sus cables | B1 a B4 |

Reglas: sin personas; sin documentos ni pantallas con información visible; el sistema elimina los metadatos (ubicación, dispositivo) al cargar. La comisión puede pedir una fotografía adicional de un reactivo en «No» o dudoso.

**Negativa:** si la persona no adjunta las fotografías, el envío queda bloqueado y la pantalla le explica que, sin ellas, no procede la autorización. Si decide no enviarlas, lo indica con el botón «No enviaré fotografías» y firma esa manifestación; el sistema marca el lugar «No procede por negativa de fotografías» (D2) y notifica a Recursos Humanos y a la comisión.

### 1.6 Firma de la persona

Manifiesto que las respuestas y las fotografías corresponden al lugar donde [SI NOM037_LV_SECCION = I]realizaré[FIN SI][SI NOM037_LV_SECCION = II]realizo[FIN SI] teletrabajo, y que avisaré por escrito cualquier cambio en sus condiciones o en su domicilio.

{{TRAB_NOMBRE}} · {{FIRMA_SELLO_TRAB}} · {{NOM037_LV_FECHA}}

---

## 2. Acuerdo de adopción de la lista (para el acta de sesión de la NOM-019)

Se inserta como acuerdo en el acta de la sesión ordinaria o extraordinaria de la comisión (modelos de operación de la NOM-019). No es un documento aparte.

**ACUERDO [ORDINAL].** La comisión de seguridad e higiene del centro de trabajo {{CENTRO_NOMBRE}} aprueba la Lista de verificación de las condiciones de seguridad y salud del lugar de teletrabajo, versión {{NOM037_LV_VERSION}}, en sus secciones I y II, que se agrega a esta acta, conforme a los numerales 4.17, 5.4 y 5.5.1 de la Norma Oficial Mexicana NOM-037-STPS-2023. La comisión la aplicará para validar los lugares de teletrabajo de las personas trabajadoras adscritas a este centro, al autorizarse cada lugar y en cada comprobación periódica, y la revisará cuando cambie su contenido o cuando la comisión lo estime necesario.

Reglas:
- Sin acuerdo de adopción vigente en el centro, no se envía ninguna lista a las personas de ese centro y la fila N037-05 queda «Pendiente».
- La versión inicial es la de este modelo. Si la comisión agrega o modifica reactivos, se crea una versión nueva; el sistema impide eliminar un reactivo cuyo «Elemento que acredita» sea un inciso de 5.1.1, 7.1, 7.2 o 7.3, para que la lista siga completa.
- En un centro cuya plantilla esté integrada solo por personas en teletrabajo total (diagnóstico, apartado 6), adopta la lista el representante de la Empresa mediante constancia firmada, con la remisión al acta de hechos de la NOM-019.

---

## 3. NOM037-VL — Validación de la lista por la comisión de seguridad e higiene

**VALIDACIÓN DE LAS CONDICIONES DE SEGURIDAD Y SALUD DEL LUGAR DE TELETRABAJO**

| | |
|---|---|
| Centro de trabajo | {{CENTRO_NOMBRE}}, {{CENTRO_DOMICILIO}} |
| Persona Trabajadora | {{TRAB_NOMBRE}}, {{PUESTO}} |
| Lugar de teletrabajo | {{NOM037_LUGAR_DOMICILIO}} |
| Lista revisada | Sección {{NOM037_LV_SECCION}}, versión {{NOM037_LV_VERSION}}, llenada el {{NOM037_LV_FECHA}} |
| Método | {{NOM037_VL_METODO}} |
| Fecha de la validación | {{NOM037_VL_FECHA}} |

NOM037_VL_METODO: Lista autoaplicada con fotografías / Lista autoaplicada con fotografías y comprobación a distancia por videollamada / Visita al lugar con autorización escrita de la Persona Trabajadora del {{NOM037_VL_AUTORIZACION_FECHA}}.

**1. Revisión.** La comisión de seguridad e higiene revisó las respuestas de la lista y las fotografías F-1 a F-3[SI NOM037_VL_METODO incluye videollamada], así como lo observado en la comprobación a distancia[FIN SI][SI NOM037_VL_METODO = Visita], así como lo observado en la visita al lugar[FIN SI], conforme a los numerales 4.27 y 5.5 de la Norma Oficial Mexicana NOM-037-STPS-2023.

**2. Observaciones.**
[SI NOM037_VL_SIN_OBSERVACIONES = Sí]No se encontraron condiciones que requieran medidas.[FIN SI]
[SI NOM037_VL_SIN_OBSERVACIONES = No]

| Reactivo | Lo que se observó | Medida | Responsable | Fecha límite |
|---|---|---|---|---|
| {{VL_OBS_REACTIVO}} | {{VL_OBS_DESCRIPCION}} | {{VL_OBS_MEDIDA}} | {{VL_OBS_RESPONSABLE}} | {{VL_OBS_FECHA_LIMITE}} |

[FIN SI]

**3. Resultado.**
[SI NOM037_VL_RESULTADO = Apto]El lugar cuenta con las condiciones de seguridad y salud para realizar teletrabajo.[FIN SI]
[SI NOM037_VL_RESULTADO = Apto con medidas]El lugar cuenta con las condiciones de seguridad y salud para realizar teletrabajo, siempre que se cumplan las medidas del apartado 2 en las fechas indicadas. Las medidas corren a cargo de la Empresa. Si una medida no se cumple en su fecha, el teletrabajo en este lugar se suspende hasta que se cumpla.[FIN SI]
[SI NOM037_VL_RESULTADO = No apto]El lugar no cuenta con las condiciones de seguridad y salud para realizar teletrabajo, por lo señalado en el apartado 2. Conforme al numeral 5.5 de la norma, no se podrá realizar teletrabajo en este lugar.[FIN SI]

**4. Vigencia.** Esta validación es vigente mientras no cambien el lugar ni sus condiciones, y hasta la siguiente comprobación periódica, que corresponde a {{NOM037_PROXIMA_COMPROBACION}}.

**Integrantes de la comisión que validan**

| Nombre | Representación | Firma |
|---|---|---|
| {{VL_INTEGRANTE_NOMBRE}} | {{VL_INTEGRANTE_REPRESENTACION}} | {{VL_INTEGRANTE_FIRMA}} |

### 3.1 Reglas de la validación

1. **Quién valida:** al menos un integrante de cada representación de la comisión del centro de adscripción (CSH_INTEGRANTES). Es criterio de diseño (BP): la NOM atribuye la validación a la comisión y no fija quórum; una sola representación no debe validar sola.
2. **Sin plazo; solo un recordatorio** (decisión del usuario, 08/12/2026). Cuando la lista llega, los integrantes de la comisión del centro reciben el pendiente «Revisa el lugar de teletrabajo de [persona]» y un aviso para recordarlo. No hay fecha límite ni escalamiento; mientras no se valide, la persona no inicia el teletrabajo en ese lugar (P5).
3. **Esenciales:** con un reactivo esencial en «No», el resultado «Apto» no está disponible. «Apto con medidas» exige una medida para cada esencial en «No».
4. **Medidas:** responsable de la Empresa y fecha límite obligatorios. La fecha la elige la comisión en un calendario, sin valor por omisión (08/12/2026); en esa fecha, el responsable recibe un aviso. El sistema sugiere, sin imponer, la medida del catálogo NOM037_MEDIDAS_SUGERIDAS (por ejemplo, D4 en «No» → entrega de silla en T1; C3 → lámpara de escritorio; B3 → sustitución del cable del equipo). Si la medida es un bien, se registra en T1 de Axia RH; si es mantenimiento, en NOM037-PM. Una adecuación de la instalación del inmueble que la Empresa no pueda hacer (por ejemplo, el cableado de un domicilio rentado) no se registra como medida: corresponde «No apto».
5. **Comprobación a distancia:** por videollamada sin grabar; la comisión deja una nota de lo observado.
6. **Visita:** solo con la autorización escrita de la persona (5.5 a; 6.1), que el sistema genera como formulario en el portal antes de agendarla.
7. **Fotografía adicional:** la comisión puede pedirla de un reactivo; la validación queda en espera hasta recibirla.
8. **Conflicto de interés:** la persona evaluada no puede validar su propio lugar aunque integre la comisión.
9. **Copia a la persona:** la validación firmada se pone a disposición de la Persona Trabajadora en su portal, con la comunicación NOM037-NR.
10. **5.12:** la lista, las fotografías, la validación y el T1 quedan disponibles para consulta de los integrantes de la comisión del centro; nadie más fuera de Recursos Humanos y el responsable de la NOM-037 ve las fotografías.

---

## 4. NOM037-VL-C — Constancia de cumplimiento de medidas

**CONSTANCIA DE CUMPLIMIENTO DE MEDIDAS DEL LUGAR DE TELETRABAJO**

En relación con la validación del lugar de teletrabajo de {{TRAB_NOMBRE}}, ubicado en {{NOM037_LUGAR_DOMICILIO}}, de fecha {{NOM037_VL_FECHA}}, se hace constar el cumplimiento de las medidas siguientes:

| Medida | Fecha de cumplimiento | Evidencia |
|---|---|---|
| {{VL_OBS_MEDIDA}} | {{VL_MEDIDA_FECHA_CUMPLIMIENTO}} | {{VL_MEDIDA_EVIDENCIA}} |

Con ello, el lugar queda validado sin medidas pendientes.

Firma: un integrante de la comisión. {{VL_INTEGRANTE_FIRMA}}

Reglas: la evidencia es el registro en T1 firmado por la persona, el registro de NOM037-PM o una fotografía nueva sin metadatos. Con todas las medidas cumplidas, NOM037_ESTADO_LUGAR pasa de «Apto con medidas» a «Apto». Una medida vencida sin constancia lo pasa a «Medidas vencidas» y suspende el teletrabajo en ese lugar.

---

## 5. NOM037-NR — Comunicación del resultado a la Persona Trabajadora

Se pone a disposición en el portal, con aviso al correo (sin el documento), y la persona confirma su recepción.

[SI NOM037_VL_RESULTADO = Apto]
{{TRAB_NOMBRE}}: la comisión de seguridad e higiene validó el lugar de teletrabajo ubicado en {{NOM037_LUGAR_DOMICILIO}}. [SI NOM037_LV_SECCION = I]Puede realizar teletrabajo en ese lugar a partir del {{TELE_FECHA_INICIO}}.[FIN SI] Avise por escrito cualquier cambio en sus condiciones o en su domicilio, desde su portal.
[FIN SI]

[SI NOM037_VL_RESULTADO = Apto con medidas]
{{TRAB_NOMBRE}}: la comisión de seguridad e higiene validó el lugar de teletrabajo ubicado en {{NOM037_LUGAR_DOMICILIO}}, con las medidas siguientes, que corren a cargo de la Empresa: {{VL_MEDIDAS_LISTA}}. Recursos Humanos le indicará cuándo y cómo se realizarán. [SI NOM037_LV_SECCION = I]Puede realizar teletrabajo en ese lugar a partir del {{TELE_FECHA_INICIO}}.[FIN SI]
[FIN SI]

[SI NOM037_VL_RESULTADO = No apto]
{{TRAB_NOMBRE}}: la comisión de seguridad e higiene determinó que el lugar ubicado en {{NOM037_LUGAR_DOMICILIO}} no cuenta con las condiciones de seguridad y salud para realizar teletrabajo, por lo siguiente: {{VL_OBSERVACIONES_LISTA}}. Por ello, no es posible realizar teletrabajo en ese lugar. Recursos Humanos se comunicará con usted para revisar las opciones: proponer otro lugar o [SI NOM037_LV_SECCION = I]continuar en la modalidad presencial[FIN SI][SI NOM037_LV_SECCION = II]regresar a la modalidad presencial conforme a lo pactado en su contrato, sin disminución de su salario ni de sus demás condiciones de trabajo[FIN SI].
[FIN SI]

[SI NOM037_ESTADO_LUGAR = No procede por negativa de fotografías]
{{TRAB_NOMBRE}}: manifestó que no enviará las fotografías del lugar de teletrabajo, que son requisito para [SI NOM037_LV_SECCION = I]autorizar[FIN SI][SI NOM037_LV_SECCION = II]mantener[FIN SI] esta modalidad conforme a su contrato y a la política de teletrabajo. Por ello, no procede [SI NOM037_LV_SECCION = I]la autorización del teletrabajo en ese lugar[FIN SI][SI NOM037_LV_SECCION = II]continuar en teletrabajo; regresará a la modalidad presencial en {{CENTRO_NOMBRE}} a partir del {{TELE_FECHA_REGRESO}}, sin disminución de su salario ni de sus demás condiciones de trabajo[FIN SI]. Si cambia de opinión, puede enviar las fotografías desde su portal y la comisión revisará de nuevo el lugar.
[FIN SI]

---

## 6. Flujo en el sistema

| Evento | Qué se envía | Qué sigue |
|---|---|---|
| Alta con módulo T (aspirante) o MOD-1 a teletrabajo | Sección I, motivo «Nuevo ingreso» o «Autorización inicial» | Validación. El contrato o MOD-1 se firma sin esperar; TELE_FECHA_INICIO no puede ser anterior a la validación Apto o Apto con medidas (P5) |
| Aviso de cambio de domicilio (6.7) o lugar adicional (P6) | Sección I del lugar nuevo | Hasta validarlo, la persona trabaja en el lugar anterior o en el centro |
| Comprobación periódica (12 meses, mes calendario, desde la última validación) | Sección II | Si vence sin validación: «Comprobación vencida» y pendiente para RH y comisión |
| Aviso de alteración (6.3) | Sección II con motivo «Alteración de condiciones avisada» | Si la alteración impide trabajar, aplica el regreso urgente (P11) sin esperar la lista |
| Lugar «No apto» o «No procede» | NOM037-NR | Pendiente para RH: otro lugar, presencial o, en sección II, regreso conforme a M-T.9 |

---

## 7. Impacto en el sistema

### 7.1 Variables nuevas o detalladas en este documento

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM037_LV_CATALOGO | Plataforma, con versión | Reactivos: ID, texto para sección I, texto para sección II, sección (común / solo II), esencial (Sí/No), elemento que acredita (no se imprime), condición (E3 solo en domicilio particular), medida sugerida | Lista; control de completitud de 2 |
| NOM037_LV_VERSION | Evento (centro) | Versión adoptada por la comisión; no se puede eliminar un reactivo que acredite un inciso de 5.1.1, 7.1, 7.2 o 7.3 | NOM037_LV_ADOPCION; N037-05 |
| NOM037_LV_ADOPCION / NOM037_LV_ADOPCION_FECHA | Evento (centro) | Acuerdo en el acta de la comisión o constancia del representante (centro sin comisión) | Envío de listas del centro |
| NOM037_LV_SECCION | Evento | I / II | Textos y reactivos |
| NOM037_LV_MOTIVO | Evento | Seis valores de 1.1 | Encabezado y flujo |
| NOM037_LV_FECHA | Evento | Fecha de envío | Recordatorio a la comisión (sin plazo) |
| NOM037_LV_RESPUESTA | Evento (por reactivo) | Sí / No; con «No», nota obligatoria: opción de NOM037_LV_OPCIONES_RAPIDAS o texto «Otro» hasta 200 caracteres. En la sección II, además, «Sigue igual» / «Cambió algo» por bloque | Validación; esenciales |
| NOM037_LV_CONFIRMACION | Evento (E1 a E3) | «Entendido» con fecha y hora; obligatoria para enviar | Elementos 7.3 b) a e) |
| NOM037_LV_OPCIONES_RAPIDAS | Plataforma | Catálogo de notas por reactivo (por ejemplo, B2: «Contacto flojo», «Contacto quemado», «Sin tapa») | Notas de «No» |
| NOM037_LV_FOTOS | Evento | F-1, F-2 y F-3 obligatorias; imagen; metadatos eliminados al cargar; acceso restringido | Envío; 5.12 |
| NOM037_LV_NEGATIVA_FOTOS | Evento | Manifestación firmada | NOM037_ESTADO_LUGAR = No procede por negativa de fotografías |
| NOM037_LV_CONECTIVIDAD_DOC | Evento | Archivo opcional (recibo o contrato de internet) | Evidencia de 5.1.1 a) |
| NOM037_LUGAR_DOMICILIO / NOM037_LUGAR_TIPO | Evento (persona) | Del lugar validado (NOM037_LUGAR; precarga de TELE_DOMICILIO) | Encabezados |
| NOM037_VL_METODO | Evento | Tres valores de 3; con Visita, exige NOM037_VL_AUTORIZACION_FECHA | Texto de 3 |
| NOM037_VL_AUTORIZACION_FECHA | Evento | Fecha de la autorización escrita de la persona | Visita |
| NOM037_VL_SIN_OBSERVACIONES | Derivada | Sí si no hay filas de observación | Texto de 3 |
| VL_OBS_* (REACTIVO, DESCRIPCION, MEDIDA, RESPONSABLE, FECHA_LIMITE) | Evento (filas) | Responsable de RESPONSABLES_NOMS o persona de la Empresa; fecha límite obligatoria con medida, elegida por la comisión, sin valor por omisión | Medidas; aviso en la fecha; VL-C |
| NOM037_VL_RESULTADO | Evento | Apto / Apto con medidas / No apto; «Apto» bloqueado con un esencial en «No» | NOM037_ESTADO_LUGAR; NR |
| NOM037_VL_FECHA | Evento | Fecha de la firma | Vigencia; próxima comprobación |
| VL_INTEGRANTE_* | Evento | De CSH_INTEGRANTES vigentes del centro de adscripción; al menos uno por representación; nunca la persona evaluada | Firma |
| VL_MEDIDA_FECHA_CUMPLIMIENTO / VL_MEDIDA_EVIDENCIA | Evento | Fecha; evidencia (T1, PM o fotografía) | VL-C; estado |
| NOM037_PROXIMA_COMPROBACION | Derivada | Mes calendario de NOM037_VL_FECHA + PERIODICIDAD_NOM037_COMPROBACION (C16) | Alerta; N037-07 |
| NOM037_MEDIDAS_SUGERIDAS | Plataforma | Catálogo por reactivo | Sugerencia en VL |
| VL_INTEGRANTE_FIRMA | Derivada | Sello de firma electrónica del integrante (mismo mecanismo de firma que los documentos de la comisión en la NOM-019) | Firma de VL y VL-C |
| TELE_FECHA_INICIO / TELE_FECHA_REGRESO | **Encargo a Axia RH** (no existen): fecha de inicio de la modalidad, precargada de FECHA_INICIO en el alta o de MOD_FECHA_EFECTOS en MOD-1, que no puede ser anterior a la validación; y fecha de regreso a presencial | Alta, MOD-1, M-T.9 | P5; NR |

### 7.2 Reutilizadas

PATRON_RAZON_SOCIAL, CENTRO_NOMBRE, CENTRO_DOMICILIO, CT_DOMICILIO, TRAB_NOMBRE, PUESTO, TELE_DOMICILIO, FIRMA_SELLO_TRAB, CSH_INTEGRANTES, RESPONSABLES_NOMS, FECHA_INICIO, MOD_FECHA_EFECTOS y las del diagnóstico (NOM037_LUGAR, NOM037_ESTADO_LUGAR, tabla de plazos).

---

## 8. Decisiones del usuario (07/12/2026, provisionales)

1. Reactivos esenciales aprobados: A1, A2, B1, B2, B3, C3, D1, D4 y, en la sección II, G1.
2. Aprobado: la validación la firma al menos un integrante de cada representación (3.1, regla 1).
3. Aprobado: una adecuación del inmueble que la Empresa no pueda hacer lleva a «No apto» (3.1, regla 4).
4. Los textos de los reactivos quedan como están mientras no haya observaciones.
5. (08/12/2026) Respuestas solo Sí / No; E1 a E3 como confirmaciones «Entendido»; sección II con «Sigue igual» o «Cambió algo» por bloque y fotografías nuevas; opciones rápidas en las notas.
6. (08/12/2026) Sin plazo de validación: solo un recordatorio a la comisión al recibir la lista. Fecha de cada medida fijada por la comisión, sin valor por omisión.
