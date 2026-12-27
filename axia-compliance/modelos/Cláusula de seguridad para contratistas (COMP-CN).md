# Cláusula de seguridad para contratistas (COMP-CN)

Cerebro de Axia Compliance · 21/12/2026 · Versión 1.0 · Estado: **aprobada por el usuario en revisión final el 21/12/2026**, lo que confirmó el 27/12/2026. No tiene revisión pendiente.

**Nota de Cerebro (27/12/2026), con la especificación para programación.** El texto que se imprime no cambia. En la firma de la hoja, el nombre sale de COMPLIANCE_CN_FIRMANTE_NOMBRE, que propone CT_REPRESENTANTE_NOMBRE: quien recibe la comunicación de riesgos no siempre puede celebrar contratos por el contratista. Cómo se firma, qué trabajos cubre y cómo se registran las medidas: `especificaciones/Cláusula de seguridad para contratistas - Especificación para programación.md`.

**Origen:** decisión del usuario del 21/12/2026: una cláusula breve, de una página. Sustituye al anexo largo que dejó fuera el 17/12/2026 (PR 30, sin fusionar). Atiende los encargos de Axia NOMs (07/12/2026) y Axia REPSE (20/12/2026).

**Para qué sirve:** la Empresa ya debe informar los riesgos a sus contratistas y supervisar que su personal use el equipo (NOM-017-STPS-2024, 5.8 y 5.10 b; RFSST, art. 7, fr. XX). Sin un pacto, impedirles la entrada o detenerles el trabajo puede reclamarse como incumplimiento de la Empresa. Esta cláusula le da ese derecho.

**Cómo se usa:** dentro del contrato, con el número que le toque, o como hoja que se agrega cuando el contrato es del contratista o no hay contrato escrito. Con Axia REPSE, el texto de los puntos 1 a 5 entra en su A12 o en 11.1.10. **Capacitación:** ninguna. **Acuse:** la firma del contrato o de la hoja.

---

**SEGURIDAD EN LAS INSTALACIONES DE LA EMPRESA**

[SI COMPLIANCE_CN_FORMA = Hoja]
{{PATRON_RAZON_SOCIAL}} («la Empresa») y [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI] («el Contratista») acuerdan lo siguiente para estos trabajos: {{CT_TRABAJOS}}, en el centro de trabajo {{CENTRO_NOMBRE}}. Este acuerdo forma parte de su contrato y, en estas materias, prevalece sobre él.
[FIN SI]

**1. Información de seguridad.** Antes de iniciar los trabajos, el Contratista recibe de la Empresa la comunicación escrita con los riesgos de las áreas, las medidas de seguridad y el equipo de protección personal obligatorio. La da a conocer a todo su personal y se asegura de que la cumpla.

**2. Equipo de protección personal.** El Contratista, como patrón de su personal, le proporciona sin costo el equipo que requieren sus trabajos y el obligatorio en cada área, lo capacita en su uso y se asegura de que lo porte durante toda su permanencia en ellas.

**3. Lista del personal.** Antes de que su personal ingrese, el Contratista entrega a la Empresa la lista con el nombre de cada persona y sus constancias de capacitación en el uso del equipo, y la actualiza antes de que ingrese alguien nuevo. Informa a su personal que entrega esos datos a la Empresa para controlar el acceso y cuidar su seguridad.

**4. Acceso y suspensión.** La Empresa supervisa que se cumplan estas reglas y puede impedir el ingreso o suspender la actividad de quien:
a) no porte el equipo obligatorio o lo porte en condiciones que no protejan;
b) no esté en la lista;
c) presente signos evidentes de estar bajo los efectos del alcohol o de alguna droga; o
d) realice actos de violencia o ponga en riesgo a otras personas.
La medida dura hasta que se corrija la causa. La Empresa la avisa de inmediato al Contratista, registra la fecha, la hora y la causa, y no practica pruebas de alcohol o drogas al personal del Contratista.

**5. Efectos.** Impedir el ingreso o suspender la actividad es una medida de seguridad, no una sanción laboral: la dirección y la disciplina de su personal corresponden solo al Contratista. El tiempo que dure la medida por una causa del Contratista no genera pago, no es incumplimiento de la Empresa y no amplía los plazos de los trabajos. El Contratista responde de que también cumplan estas reglas los subcontratistas que ingresen con autorización de la Empresa.

[SI COMPLIANCE_CN_FORMA = Hoja]
{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

| Por la Empresa | Por el Contratista |
|---|---|
| {{REP_NOMBRE}} | {{COMPLIANCE_CN_FIRMANTE_NOMBRE}} |
| {{REP_CARACTER}} | [SI CT_TIPO = Servicios u obras especializadas]{{REPSE_PROVEEDOR_RAZON_SOCIAL}}[FIN SI][SI CT_TIPO = Otro contratista]{{CT_CONTRATISTA_RAZON_SOCIAL}}[FIN SI] |
[FIN SI]

---

## Notas (no se imprimen)

- **Nombres de las partes.** En un contrato de Axia REPSE, «el Contratista» y «la Empresa» se sustituyen por los nombres definidos en ese contrato («el Proveedor»; «PRESTADOR» y «CLIENTE»). Es una sustitución fija de la plantilla, no un dato que se capture.
- **Obligatorio y pactado.** 1 y la supervisión de 4 desarrollan la NOM-017 (5.8 y 5.10 b) y el RFSST (art. 7, fr. XX), con el cotejo de Axia NOMs del 04/12/2026. 3, el derecho de 4 y 5 son pacto entre las partes: solo valen si el contratista firma.
- **Por qué 4 d) y 5 no hablan de sancionar.** Si la Empresa ordena o disciplina al personal ajeno, da argumentos para que se la señale como patrón. El personal del contratista tampoco está sujeto al RIT.
- **4 c)** cierra la remisión de COMP-EM sobre personal de contratistas (corte del hilo 4, E13). Dos personas observan los signos, igual que en COMP-EM 7.2, y se registra la conducta observada, sin diagnóstico.
- **COMP-PR 7.9** (persona externa señalada en una denuncia): no se agregó una causa propia. La Empresa puede restringir el acceso a sus instalaciones e informar al contratista solo la medida, como ya dice 7.9.
- **Lo que no incluye,** para que siga siendo breve: penas convencionales, causas de rescisión, REPSE, confidencialidad y accidentes (la comunicación NOM017-CT ya pide avisarlos).
- **Datos personales.** 3 hace que el contratista avise a su gente, pero no sustituye el aviso de privacidad de la Empresa. El aviso de visitantes de la NOM-017 excluye hoy al personal de contratistas; se pide a Axia NOMs que lo cubra.

## Escenarios

| Escenario | Qué pasa |
|---|---|
| El contratista no acepta firmar | La comunicación de riesgos se entrega de todos modos (5.8). La Empresa conserva el control de su acceso, pero el tiempo detenido queda en discusión. Aviso a quien contrata; sin bloqueo |
| Llega una persona sin equipo o fuera de la lista | No entra; se avisa y se registra; entra cuando se corrige |
| Llega con aliento alcohólico y no puede caminar bien | No entra; dos personas lo observan; sin prueba; el contratista decide qué hace con su trabajador |
| La Empresa detiene los trabajos por una causa suya | 5 no aplica: solo cubre causas del contratista |
| La Empresa trabaja en la instalación de un cliente | No se usa: esa cláusula la impone el cliente |

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_CN_VERSION | Configuración propia (empresa) | Texto | La asigna el sistema | Ninguno impreso |
| COMPLIANCE_CN_FORMA | Evento, por contratista y centro (el de NOM017-CT) | Contrato · Hoja · Sin firmar | Sin firmar por omisión; con Sin firmar, aviso a quien contrata, sin bloqueo | Encabezado y firmas |
| COMPLIANCE_CN_FECHA | Evento, por contratista y centro | Fecha | Obligatoria con Contrato u Hoja; documento firmado cargado | Ninguno impreso |

**Reutiliza:** PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, CENTRO_NOMBRE, LUGAR_FIRMA, FECHA_FIRMA; de la NOM-017, CT_TIPO, CT_CONTRATISTA_RAZON_SOCIAL, CT_TRABAJOS y CT_REPRESENTANTE_NOMBRE (propone COMPLIANCE_CN_FIRMANTE_NOMBRE); de Axia REPSE, REPSE_PROVEEDOR_RAZON_SOCIAL. Aplica solo con CENTRO_RECIBE_CONTRATISTAS = Sí. Sin marca AEXIS ni AXIA.
