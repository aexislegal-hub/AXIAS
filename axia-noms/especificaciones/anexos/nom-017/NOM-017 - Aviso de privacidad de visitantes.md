# NOM-017 — Avisos de privacidad de visitantes (préstamo de equipo de protección personal) y del personal de contratistas

> **Cambio del 21/12/2026 con la especificación v1.4** (encargo de Axia Compliance). Se agrega el apartado 3 bis, aviso para el personal de contratistas. Los avisos de visitantes (apartados 2 y 3) no cambian. Sin variables nuevas. **Aprobado por el usuario el 21/12/2026 (aprobación final).**

> **Cambio del 21/12/2026, posterior a la aprobación final.** Solo cambia el aviso simplificado (apartado 2): agrega el domicilio de la Empresa, qué datos se tratan y cómo limitar su uso, que la Ley pide también en el aviso simplificado (art. 16, fr. II, en relación con el art. 15, fr. I, II y IV). El aviso integral (apartado 3) no cambia. Sin variables nuevas.

Conversación NOM-017 · 06/12/2026 · Estado: **aprobación final del usuario el 21/12/2026** (las marcas «provisional» junto a una aprobación o decisión son históricas). Antes: **aprobado por el usuario el 06/12/2026 (provisional)**, con la condición de basarse en los avisos que ya usa la familia; se ajustó al aviso de candidatos de Axia RH antes de registrarlo. Pedido por el usuario el 06/12/2026. Se usa solo si el centro activa el registro de visitantes (NOM017_VISITANTES_REGISTRO = Sí).

**Fuente.** Ley Federal de Protección de Datos Personales en Posesión de los Particulares, nueva ley DOF 20/03/2025, última reforma DOF 14/11/2025: art. 15 (contenido del aviso, fr. I a VI), art. 16 (aviso simplificado cuando los datos se obtienen por medios electrónicos) y art. 9 (supuestos sin consentimiento). **Consulté el texto vigente de la Cámara de Diputados, pero no lo cotejé literalmente.** Pendiente: cotejo literal con el PDF de la ley.

---

## 1. Reglas

1. **Base: los avisos que ya usa la familia.** Sigue la estructura, la redacción y las variables del «Aviso de privacidad integral para candidatos» y de su aviso simplificado (paquete de contratación de Axia RH, 3.10), con solo los cambios que pide un registro de visitantes:
   - mismos apartados;
   - «en lo sucesivo la Empresa» y «la Ley»;
   - mismo correo y domicilio para ejercer derechos;
   - plazo de conservación como variable;
   - mención de la Secretaría Anticorrupción y Buen Gobierno.
2. **Responsable.** La Empresa (PATRON_RAZON_SOCIAL), no AEXIS. La plataforma es proveedora que trata los datos por cuenta de la Empresa, sin nombre ni marca (C15), igual que las agencias del aviso de candidatos.
3. **Dos piezas, como en candidatos.**
   - **Aviso simplificado** en la pantalla del acceso, antes de capturar datos.
   - **Aviso integral** en AVISO_URL o impreso en la recepción.
4. **Registrarse es voluntario y el equipo no depende de ello.** La obligación del 5.5 a) es proporcionar el equipo al visitante, no registrarlo. Sin registro, el préstamo se anota sin datos personales («Visitante sin registro»).
5. **Datos mínimos y no sensibles; sin finalidad voluntaria.** A diferencia del aviso de candidatos, no hay bolsa de trabajo ni otra finalidad voluntaria. Por eso no lleva el apartado 5 de finalidad voluntaria ni casillas de consentimiento; el consentimiento es continuar con el registro después de ver el simplificado, y la plataforma guarda la versión mostrada con fecha y hora.
6. **Plazo de conservación** en la variable NOM017_VIS_PLAZO_CONSERVACION, que se imprime, igual que CAND_PLAZO_CONSERVACION. Sale de CONSERVACION_NOM017_VISITANTES (propuesta: 12 meses, alineada con el 9.5).

---

## 2. Aviso simplificado (pantalla del acceso)

{{PATRON_RAZON_SOCIAL}}, con domicilio en {{PATRON_DOMICILIO}}, tratará los datos que nos proporcione en este registro (su nombre, la empresa o institución que representa, los datos de su visita y del equipo que se le presta, y su firma) para prestarle el equipo de protección personal obligatorio en el área que visita, registrar su devolución y atender cualquier incidente durante su visita. No le pedimos datos sensibles. Registrarse es voluntario: si no desea hacerlo, le proporcionamos el equipo de todos modos. Para limitar el uso de sus datos, escriba a {{AVISO_CORREO_DATOS}}. Consulte el aviso de privacidad integral para visitantes en {{NOM017_AVISO_VIS_CONSULTA}} o solicítelo en ese mismo correo.

[Botón] Continuar con el registro · [Botón] Continuar sin registrarme

---

## 3. Aviso integral

#### Aviso de privacidad integral para visitantes

##### 1. Responsable del tratamiento
{{PATRON_RAZON_SOCIAL}}, en lo sucesivo la Empresa, con domicilio en {{PATRON_DOMICILIO}}, es responsable del tratamiento de los datos personales de las personas que visitan sus centros de trabajo y se registran para recibir en préstamo equipo de protección personal, conforme a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares, en lo sucesivo la Ley. Para cualquier asunto relacionado con sus datos personales puede escribir a {{AVISO_CORREO_DATOS}} o presentar un escrito en el domicilio señalado.

##### 2. Datos personales que se tratan
- a) Identificación: nombre y la empresa o institución que representa.
- b) Visita: centro de trabajo y área que visita, y fecha y hora de ingreso y de salida.
- c) Préstamo: equipo de protección personal que se le presta y su devolución, y su firma.

La Empresa no trata datos personales sensibles en este registro, ni toma fotografías ni copia de identificaciones.

##### 3. Cómo se obtienen los datos
Directamente de usted, en la pantalla de registro del acceso al centro de trabajo.

##### 4. Finalidades necesarias
- a) Prestarle el equipo de protección personal obligatorio en las áreas que visita y registrar su devolución.
- b) Acreditar ante la autoridad del trabajo que la Empresa dispone de equipo de protección personal para visitantes y lo proporciona.
- c) Atender cualquier incidente durante su visita y, en su caso, investigar un accidente.

La Empresa no trata sus datos para otras finalidades. Registrarse es voluntario: si no desea hacerlo, la Empresa le proporciona igualmente el equipo de protección personal que requiere el área que visita.

##### 5. Comunicación de datos a terceros
La Empresa comunicará sus datos sin requerir su consentimiento en los supuestos de excepción que prevé la Ley, como el requerimiento de una autoridad competente en una inspección o en la investigación de un accidente. Podrá apoyarse en proveedores de servicios tecnológicos que traten los datos por su cuenta, obligados a guardar confidencialidad y a usarlos solo para prestar el servicio contratado.

##### 6. Conservación
La Empresa conservará sus datos durante {{NOM017_VIS_PLAZO_CONSERVACION}} contados desde su visita, para acreditar el préstamo del equipo y atender cualquier incidente, y después los suprimirá.

##### 7. Derechos de acceso, rectificación, cancelación y oposición (ARCO)
Podrá ejercerlos mediante solicitud al correo o domicilio del apartado 1, con su nombre y medio para recibir la respuesta, copia de su identificación o del documento que acredite la representación, y la descripción de los datos y del derecho que ejerce. La Empresa responderá por el mismo medio dentro de los plazos de la Ley.

##### 8. Revocación, limitación y cambios
Podrá revocar su consentimiento o limitar el uso de sus datos por los mismos medios. Los cambios a este aviso se publicarán en {{NOM017_AVISO_VIS_CONSULTA}} y se mostrarán en la pantalla de registro antes de su siguiente visita; una finalidad nueva requerirá nuevamente su consentimiento. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

---

## 3 bis. Aviso para el personal de contratistas

Se entrega con la comunicación a contratistas (NOM017-CT, apartado 6) y está disponible en NOM017_AVISO_VIS_CONSULTA. Es una sola pieza, completa: los datos los entrega el patrón de cada persona, no una pantalla.

#### Aviso de privacidad para el personal de contratistas

##### 1. Responsable del tratamiento
{{PATRON_RAZON_SOCIAL}}, en lo sucesivo la Empresa, con domicilio en {{PATRON_DOMICILIO}}, es responsable del tratamiento de los datos personales de quienes trabajan en sus instalaciones como personal de un contratista, conforme a la Ley Federal de Protección de Datos Personales en Posesión de los Particulares, en lo sucesivo la Ley. Para cualquier asunto relacionado con sus datos personales puede escribir a {{AVISO_CORREO_DATOS}} o presentar un escrito en el domicilio señalado.

##### 2. Datos personales que se tratan
- a) Identificación: nombre y la empresa para la que trabaja.
- b) Capacitación: las constancias de capacitación en el uso del equipo de protección personal, con los datos que contienen, como la CURP y el puesto.
- c) Seguridad: el uso del equipo de protección personal durante los trabajos y, si se le impide el ingreso o se suspende su actividad, la fecha, la hora y la causa.

La Empresa no solicita datos personales sensibles para estos fines.

##### 3. Cómo se obtienen los datos
De su patrón, que entrega a la Empresa la lista de su personal y las constancias, y de la supervisión durante los trabajos.

##### 4. Finalidades necesarias
- a) Controlar el ingreso y la permanencia en el centro de trabajo.
- b) Contar con las constancias de capacitación en el uso del equipo y supervisar que se use durante los trabajos.
- c) Cuidar la seguridad en las instalaciones, atender cualquier incidente y, en su caso, investigar un accidente.
- d) Acreditar ante la autoridad del trabajo el cumplimiento de las obligaciones de la Empresa en materia de seguridad y salud en el trabajo.
[SI CT_TIPO = Servicios u obras especializadas]- e) Comprobar que su patrón cumple las obligaciones relacionadas con los servicios u obras especializados que presta a la Empresa.[FIN SI]

La Empresa no trata sus datos para otras finalidades.

##### 5. Comunicación de datos a terceros
La Empresa informará a su patrón de los incidentes y de las medidas sobre su ingreso o su actividad. También comunicará sus datos, sin requerir su consentimiento, en los supuestos de excepción que prevé la Ley, como el requerimiento de una autoridad competente en una inspección o en la investigación de un accidente. Podrá apoyarse en proveedores de servicios tecnológicos que traten los datos por su cuenta, obligados a guardar confidencialidad y a usarlos solo para prestar el servicio contratado.

##### 6. Conservación
La Empresa conservará sus datos mientras duren los trabajos y, después, solo durante el plazo que exijan las disposiciones aplicables. Al terminar ese plazo los suprimirá.

##### 7. Derechos de acceso, rectificación, cancelación y oposición (ARCO)
Podrá ejercerlos mediante solicitud al correo o domicilio del apartado 1, con su nombre y medio para recibir la respuesta, copia de su identificación o del documento que acredite la representación, y la descripción de los datos y del derecho que ejerce. La Empresa responderá por el mismo medio dentro de los plazos de la Ley.

##### 8. Limitación y cambios
Podrá limitar el uso de sus datos por los mismos medios. Los cambios a este aviso se publicarán en {{NOM017_AVISO_VIS_CONSULTA}} y se entregarán a su patrón con la siguiente comunicación. Si considera vulnerado su derecho a la protección de datos personales, puede acudir ante la Secretaría Anticorrupción y Buen Gobierno.

---

## 4. Notas de redacción

1. **Primera persona del plural en el simplificado** («nos proporcione», «le proporcionamos»), igual que el simplificado de candidatos. El integral va en tercera persona con «la Empresa».
2. **Dónde consultar el integral (NOM017_AVISO_VIS_CONSULTA):** AVISO_URL si la Empresa la tiene; si no, «la recepción del centro de trabajo», donde se tiene impreso.
3. **Correo.** Se reutiliza AVISO_CORREO_DATOS (configuración de la empresa en Axia RH), el mismo que usan los avisos del paquete de contratación. Así los derechos se atienden en un solo canal.
4. **Contenido del simplificado (21/12/2026).** Al obtenerse los datos por medios electrónicos, el simplificado lleva al menos lo de las fr. I a IV del art. 15 (identidad y domicilio del responsable, datos que se tratan, finalidades y medios para limitar su uso) y dice dónde consultar el integral (art. 16, fr. II). En esto se aparta del simplificado de candidatos de Axia RH, que no lleva el domicilio. **Obligatorio.**
5. **Personal de contratistas (corregido el 21/12/2026).** No es visitante (sección 1 de los modelos CT-SV-EXP) y no usa los avisos de los apartados 2 y 3: tiene el suyo, en el 3 bis. Antes, esta nota decía que ese tratamiento lo cubría el contrato de servicios. No basta: el contrato obliga al contratista, pero quien decide para qué usa los datos es la Empresa, y ella debe informarlo a cada persona (LFPDPPP, art. 14; art. 17 cuando los datos no se obtienen directamente de ella). **Obligatorio.**
6. **Por qué un texto aparte y no el de visitantes.** El de visitantes dice que registrarse es voluntario, que los datos los da la propia persona y que solo se presta equipo. Nada de eso es cierto para el personal de contratistas.
7. **Constancias.** La constancia de habilidades laborales (DC-3) trae la CURP y el puesto; por eso el 3 bis los menciona.
8. **Conservación en el 3 bis.** No imprime una cifra porque el plazo depende del tipo de contratista: CONSERVACION_NOM017 desde CT_FIN y, con servicios u obras especializadas, el del expediente del Proveedor en Axia REPSE.

---

## 5. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| NOM017_AVISO_VIS_VERSION, NOM017_AVISO_VIS_FECHA | Configuración NOMs (empresa) | Consecutivo y fecha; cada cambio de texto crea versión nueva | Aviso integral y simplificado de visitantes y, desde el 21/12/2026, aviso del personal de contratistas: los tres comparten versión |
| NOM017_AVISO_VIS_CONSULTA | Derivada | AVISO_URL o «la recepción del centro de trabajo» | Todos los avisos |
| NOM017_VISITANTE (campos nuevos) | Evento | AVISO_VERSION mostrada, fecha y hora; REGISTRADO Sí/No («Visitante sin registro» solo guarda área, equipo y fechas) | Prueba del consentimiento; préstamo sin datos |
| CONSERVACION_NOM017_VISITANTES | Tabla de plazos (plataforma, con vigencia) | Mes calendario; propuesta 12 | Supresión automática |
| NOM017_VIS_PLAZO_CONSERVACION | Derivada | Texto de CONSERVACION_NOM017_VISITANTES (p. ej., «doce meses») | Apartado 6 del integral |
| Reutilizadas | — | PATRON_RAZON_SOCIAL, PATRON_DOMICILIO, AVISO_CORREO_DATOS, AVISO_URL; CT_TIPO (3 bis) | — |

**Reglas:**
- NOM017_VISITANTES_REGISTRO = Sí exige un aviso con versión vigente y AVISO_CORREO_DATOS capturado.
- La pantalla muestra el simplificado antes de cualquier campo. «Continuar sin registrarme» lleva directo al préstamo sin datos.
- Supresión automática de los registros de visitantes al vencer CONSERVACION_NOM017_VISITANTES, con constancia en la bitácora.
- DOC_MEMBRETE = Empresa en el aviso integral impreso y en el del personal de contratistas.
- **Aviso del personal de contratistas (3 bis):** aplica con CENTRO_RECIBE_CONTRATISTAS = Sí, aunque el centro no registre visitantes. Se agrega solo a CT_DOC_NOMBRE en cada CT y se descarga en la pantalla donde el contratista sube su lista. Los documentos de una CT ya acusada no cambian; el aviso entra con la siguiente.
