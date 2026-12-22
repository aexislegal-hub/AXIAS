# AXIA RH — Aviso de privacidad para reportes por código QR

Versión 1.1 · 21/12/2026 · Cerebro de Axia RH. La 1.0 la aprobó el usuario el 07/12/2026 (provisional hasta su revisión final).

**Cambio de la versión 1.1** (21/12/2026, encargo de Axia NOMs del mismo día; aplicado sin consulta por instrucción del usuario, aprobación provisional)**:** el aviso simplificado agrega el domicilio de la Empresa, los datos que se tratan y el medio para limitar su uso o divulgación (LFPDPPP, arts. 15, frs. I a IV, y 16, fr. II). El aviso integral no cambia.

**Por qué existe.** El formulario del QR del área (Axia Plataforma, componentes de campo v1.0, 3.2) lo puede usar cualquier persona que esté en el centro: personas trabajadoras, contratistas, proveedores o visitantes. El aviso de privacidad de personas trabajadoras (paquete, cambio 19) solo cubre a las primeras. Este aviso cubre a todos.

**Dónde se muestra.**
- El **aviso simplificado** se muestra en el formulario, antes del botón «Enviar». Siempre está visible y no requiere casilla, porque no hay consentimiento que recabar: el tratamiento es necesario para cumplir obligaciones de seguridad y salud en el trabajo.
- El **aviso integral** se abre desde el enlace del simplificado, en una página de la plataforma sin cuenta. La plataforma genera el enlace por empresa; no hay variable nueva.
- Los dos usan los datos de la empresa: `PATRON_RAZON_SOCIAL`, `PATRON_DOMICILIO` y `AVISO_CORREO_DATOS`.
- Los tipos de reporte y su destino los fija cada línea (NOM-019, 3.11 y 3.13.1; NOM-017, 6.4). El aviso no los enumera, para no cambiarlo cada vez que una línea agregue uno.

---

## 1. Aviso simplificado (en el formulario)

**Aviso de privacidad.** {{PATRON_RAZON_SOCIAL}}, con domicilio en {{PATRON_DOMICILIO}}, es responsable de los datos de este reporte. Trata lo que usted describa, las fotografías que envíe y, si decide darlos, su nombre, su medio de contacto y su relación con la Empresa. Los usa para atender la condición o el hecho que usted reporta, darle seguimiento y prevenir riesgos de trabajo, en cumplimiento de la normativa de seguridad y salud en el trabajo. Puede reportar sin identificarse; si da su nombre o un medio de contacto, solo se usarán para darle seguimiento. No fotografíe rostros ni incluya datos de otras personas que no sean necesarios para entender el reporte. Para limitar el uso o la divulgación de sus datos, escriba a {{AVISO_CORREO_DATOS}}. Consulte el aviso de privacidad integral aquí [enlace].

---

## 2. Aviso integral (página del enlace)

### Aviso de privacidad integral para reportes de seguridad y salud en el trabajo

**1. Responsable.** {{PATRON_RAZON_SOCIAL}}, en lo sucesivo la Empresa, con domicilio en {{PATRON_DOMICILIO}}, es responsable del tratamiento de los datos personales que se recaben mediante los formularios de reporte de sus centros de trabajo, conforme a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares. Para cualquier asunto relacionado con sus datos puede escribir a {{AVISO_CORREO_DATOS}} o presentar un escrito en el domicilio señalado.

**2. Datos que se tratan.**
- a) El contenido del reporte: tipo, descripción, área, fecha y hora, y las fotografías que lo acompañen.
- b) Si usted decide identificarse: su nombre, su medio de contacto y su relación con la Empresa (persona trabajadora, contratista, proveedor o visitante).
- c) Los datos de otras personas que se mencionen en el reporte, en la medida en que sean necesarios para atenderlo.
- d) Datos técnicos del envío: fecha y hora, y un identificador técnico del dispositivo, que se usa únicamente para evitar envíos abusivos y no para identificar a quien reporta sin identificarse.

Las fotografías se toman sin enfocar a personas. Si una persona resulta identificable, su imagen se difumina en los documentos y pantallas, y la fotografía original se conserva con acceso restringido.

**3. Finalidades.** Los datos se tratan para las finalidades siguientes, necesarias para cumplir las obligaciones de seguridad y salud en el trabajo de la Empresa:
- a) Recibir, atender y dar seguimiento al reporte, y canalizarlo a la persona, área o comisión que deba atenderlo.
- b) Prevenir riesgos de trabajo y corregir las condiciones reportadas.
- c) Documentar la atención como evidencia ante la autoridad del trabajo.
- d) Si usted se identificó, informarle del seguimiento de su reporte.

**4. Reportes sin identificarse.** Puede reportar sin dar su nombre. Al enviar, recibe un folio con el que puede consultar el seguimiento sin identificarse. La Empresa no intentará identificar a quien reporta sin identificarse, y nadie sufrirá represalias por un reporte de buena fe.

**5. Comunicación de datos.** La Empresa comunicará los datos sin requerir su consentimiento en los supuestos de excepción que prevé la Ley, entre ellos para cumplir obligaciones legales o atender requerimientos de autoridad. Se apoya en proveedores, como el de la plataforma de reportes, que tratan los datos por su cuenta, obligados a guardar confidencialidad y a usarlos solo para prestar el servicio.

**6. Conservación.** Los reportes y sus fotografías se conservan como evidencia de seguridad y salud en el trabajo por el plazo que corresponda conforme a la normativa aplicable y, después, se suprimen.

**7. Derechos.** Puede ejercer sus derechos de acceso, rectificación, cancelación y oposición, o revocar el uso de sus datos de contacto, por los medios del apartado 1. Si reportó sin identificarse, indique el folio de su reporte. La cancelación de datos que deban conservarse como evidencia se sujeta al apartado 6. Si es persona trabajadora de la Empresa, rige además su aviso de privacidad para personas trabajadoras. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

**8. Cambios.** Los cambios a este aviso se publican en esta misma página.

---

## 3. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| Ninguna nueva | — | — | — | Usa `PATRON_RAZON_SOCIAL`, `PATRON_DOMICILIO` y `AVISO_CORREO_DATOS` (empresa). El enlace al aviso integral lo genera la plataforma por empresa |

## 4. Pendientes de validación

1. Que la plataforma use el identificador del dispositivo solo para el límite de envíos (encargo del 07/12/2026).
2. El plazo de conservación de los reportes lo fija Axia NOMs en sus filas de `TABLA_CONSERVACION`.
