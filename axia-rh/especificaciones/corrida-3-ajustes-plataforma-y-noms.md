# Corrida 3 de Axia RH — ajustes de Axia Plataforma y Axia NOMs: qué cargar

Preparado por Cerebro el 05/12/2026. Las segundas corridas de los módulos 1 a 5 y 6 a 11 ya están cargadas y verificadas. Este archivo reúne lo que cambió después:

- Encargos de Axia Plataforma: usuarios y perfiles, entrega de documentos en el portal y aviso de privacidad.
- Encargos de Axia NOMs: NOM-019.
- Dos decisiones del usuario del 05/12/2026: el sindicato por centro es solo de la NOM-019 y ningún documento con negativa a firmar se envía al correo.

**No cambia ningún cálculo.** Cambian textos impresos, una pregunta de captura, bloqueos de pantalla y cómo se entrega cada documento a la Persona Trabajadora.

**Requisito previo.** Esta corrida se apoya en dos funciones que especifica Axia Plataforma en `axia-plataforma/especificaciones/usuarios-y-perfiles.md`:

- **Portal de la Persona Trabajadora (sección 12):** visor sin descarga, puesta a disposición con `DOC_PUESTA_DISPOSICION` y botón «Tengo acceso a este documento en mi portal».
- **Reglas sobre lo propio (sección 6):** bloqueo por `USUARIO_CURP`.

Si todavía no están programadas, van primero o en la misma corrida. Si algo de esa especificación choca con este archivo, no se elige: se reporta a AEXIS.

## 1. Qué cargar por módulo

| Módulo | Archivo | Versión | Qué aplicar |
| --- | --- | --- | --- |
| Diccionario único | `base-comun/diccionario-variables.md` | 1.8 | Cambios de la v1.7 y de la v1.8 (al inicio del archivo). Sección 11 nueva: variables de la plataforma |
| 1. Paquete de contratación | `paquete-de-contratacion-version-final.txt` | Corte del 01/12/2026 con cambios posteriores | Tabla «Cambios posteriores (05/12/2026)», cambios 7 a 13 |
| 1. Paquete de contratación (variables) | `paquete-de-contratacion-variables.md` | Versión final | Nota de Cerebro del 05/12/2026: `PORTAL_DESCARGA` eliminada; bloqueo con `USUARIO_CURP` |
| 2. RIT | `rit.md` | 1.9 | Tabla «Cambios respecto de la versión 1.8», cambios 8 (art. 11) y 9 (negativa a firmar en FD-1, FD-3 y FR-1). Los cambios 1 a 7 ya venían en la segunda corrida |
| 5. Modificación de condiciones | `modulo-5-modificaciones.md` | 1.3 | Dos notas de Cerebro del 05/12/2026: nadie modifica sus propias condiciones; negativa a firmar |
| 9. Análisis de jornada | `modulo-9-jornada-prenomina.md` | 1.1 | Nota de Cerebro del 05/12/2026: el resumen del periodo y la respuesta a aclaraciones se ven en el portal; al correo solo va el aviso |
| 10. Permisos y licencias | `permisos-y-licencias.md` | 1.9 | Dos notas de Cerebro del 05/12/2026: `RT_RESULTADO` al cerrar C2; negativa a firmar (bloque común, LIC-2 y SUS-1) |
| 11. Vacaciones y aguinaldo | `vacaciones-y-aguinaldo.md` | 1.4 | Nota de Cerebro del 05/12/2026: negativa a firmar en VAC-2 |
| 3, 4, 6 y 8 | Sin cambios en esta corrida | — | Los documentos de la baja (módulo 4) conservan su forma de entrega |

## 2. Regla común: ningún documento al correo de la Persona Trabajadora

Aplica a todo documento de Axia RH, salvo los de la baja.

1. **Documento firmado o emitido.** Al quedar firmado o emitido, el sistema lo pone a disposición en el portal de la persona y registra `DOC_PUESTA_DISPOSICION`. El portal sigue las reglas de la sección 12 de «Usuarios y perfiles».
2. **Correo personal (`TRAB_EMAIL`).** Recibe solo avisos, sin el documento ni adjuntos. Por ejemplo: «Tiene un documento nuevo en su portal». El texto definitivo de los avisos lo fija Axia Plataforma. Los códigos de firma, los recordatorios y los avisos N-1 a N-6 de vacaciones no cambian.
3. **Negativa a firmar.** Los dos testigos firman como hasta ahora. El documento se pone a disposición en el portal y al correo va solo el aviso. El bloque impreso dice «…quedó a su disposición en su portal electrónico el {{FECHA}}». La negativa no impide los efectos donde la especificación ya lo decía (MOD-2, MOD-4, MOD-5 y suspensiones).
4. **Variables de fecha.** `FECHA_ENVIO`, `FD1_FECHA_ENVIO` y `FR1_FECHA_ENVIO` conservan su nombre y guardan la fecha y hora de la puesta a disposición. `PERSONA_CORREO` ya no se imprime en los bloques de negativa.
5. **Excepción: recibos de nómina y CFDI.** Se siguen enviando al correo personal, como dice la cláusula 8.3 del contrato (decisión del usuario del 05/12/2026). Los genera nómina, no la plataforma.
6. **Excepción: documentos de la baja.** Los documentos del módulo 4 (convenio, finiquito, comunicados, constancia de negativa y acta de devolución) no cambian, porque el portal se desactiva en la fecha de la baja.

| Documento | Antes | Ahora |
| --- | --- | --- |
| Contrato, anexos y kit (firma electrónica) | Copia al correo y en `PORTAL_DESCARGA` | Puesta a disposición en el portal; la persona confirma «Tengo acceso» |
| FD-1, FD-3 y FR-1 con negativa | Envío a `PERSONA_CORREO` | Portal y aviso al correo |
| SP-1, SUS-1, SUS-2 y SUS-3 con negativa; SUS-1 con persona no disponible | Copia al correo | Portal y aviso al correo |
| LIC-2 | Plataforma y correo | Portal y aviso al correo |
| MOD-2, MOD-4 y MOD-5 con negativa | Envío al correo | Portal y aviso al correo; no impide el efecto |
| VAC-2 con negativa | Envío al correo | Portal y aviso al correo |
| Resumen del periodo y respuesta a aclaraciones del módulo 9 | Al correo | En «Mis registros» del portal y aviso al correo |

## 3. Nadie tramita lo suyo

El sistema compara `USUARIO_CURP` del usuario con `TRAB_CURP` de la persona, aunque el alta aún no exista.

- Si coinciden, bloquea la generación, la validación y la firma por la Empresa de los documentos de contratación y de MOD-1 a MOD-5 y ACT-1 sobre sí mismo.
- El trámite lo hace otro usuario con permiso o Consultoría.
- El mensaje de pantalla lo define Axia Plataforma (sección 6 de «Usuarios y perfiles»).

## 4. Datos que cambian

| Dato | Dónde se captura | Qué cambia |
| --- | --- | --- |
| `PORTAL_DESCARGA` | Configuración de la empresa | **Se elimina** de la pantalla y de la cláusula 22.4 |
| `RT_RESULTADO` y `RT_RESULTADO_FECHA` | Cierre de C2 por accidente o enfermedad de trabajo (permisos) | Sustituyen a la sola pregunta de incapacidad parcial. Opciones: Sin incapacidad permanente · Incapacidad permanente parcial · Incapacidad permanente total · Defunción. `INCAPACIDAD_PARCIAL` = Sí se deriva de «Incapacidad permanente parcial». No se imprime |
| `CENTRO_FECHA_INICIO_OPERACIONES` | Catálogo de centros | Nueva, opcional para Axia RH (la usa Axia NOMs) |
| `CENTRO_NUM_TURNOS` | Calculada | Nueva: turnos del catálogo de jornadas asignados al centro |
| `PERSONA_CLASIFICACION_HISTORIAL` | Calculada | Nueva: cada cambio de base a confianza o al revés, con fecha |
| `EMPRESA_MEMBRETE` | Configuración de la empresa | Nueva, opcional; en Axia RH solo con el nivel de servicio que incluye el logo del cliente |
| `TRAB_TELEFONO` | Alta | Obligatorio también para quien integre una comisión |
| `DOC_MEMBRETE` | Tipo de documento | En Axia RH nunca AEXIS; Empresa solo con el nivel de servicio que incluye el logo del cliente; en otro caso, Ninguno |
| Sindicato por centro | No se captura en Axia RH | Lo captura Axia NOMs solo para la NOM-019; el RIT, la CMR y la PTU siguen usando el sindicato de la empresa |

## 5. Qué no entra en esta corrida

- **Contador como contacto externo sin usuario** (aprueba por botones en el correo). Falta armonizar el módulo 4, el kit de PTU, vacaciones y aguinaldo y los módulos 6 y 8. Mientras tanto, las validaciones del contador siguen como están programadas.
- **Entrevista inicial del cliente.** Está pendiente en Cerebro.

## 6. Casos de prueba

| Caso | Datos | Resultado esperado |
| --- | --- | --- |
| 1. Contrato electrónico | Alta con `FIRMA_MODALIDAD` = Electrónica; firman las dos partes | El contrato y los anexos aparecen en el portal con «Confirma que tienes acceso a este documento». Al correo llega solo el aviso, sin PDF. La cláusula 22.4 imprime la puesta a disposición y no aparece ningún portal de descarga |
| 2. Contrato autógrafo | `FIRMA_MODALIDAD` = Autógrafa | La cláusula Vigésima Tercera imprime los dos ejemplares, uno para cada parte. No se imprime la cláusula Vigésima Segunda |
| 3. Kit | Carta responsiva firmada electrónicamente | El párrafo de cierre dice que la Empresa pone a disposición de la persona su ejemplar en su portal electrónico |
| 4. Aviso de privacidad | Cualquier alta | Apartado 4: incluye la publicación de fotografías de eventos y actividades en la comunicación interna. Apartado 8: acceso por el portal durante la relación y, después, por el medio que la Empresa determine |
| 5. Lo propio en el alta | Un usuario de RH captura un alta con su propia CURP | Bloqueo; otro usuario o Consultoría hace el trámite |
| 6. Lo propio en el módulo 5 | Un usuario de RH abre MOD-2 sobre sí mismo | Bloqueo de generación, validación y firma por la Empresa |
| 7. FD-1 con negativa | `FD1_NEGATIVA` = Sí; dos testigos | El bloque imprime «…quedó a su disposición en su portal electrónico el [fecha]», sin correo. `FD1_FECHA_ENVIO` = fecha de `DOC_PUESTA_DISPOSICION`; al correo solo el aviso |
| 8. FR-1 con negativa | `FR1_NEGATIVA` = Sí | Igual que el caso 7, con «el Reglamento quedó a su disposición…» |
| 9. SUS-1 con negativa | `NEGATIVA_FIRMA` = Sí | Bloque común: «El documento quedó a su disposición en su portal electrónico el [fecha]» |
| 10. MOD-2 con negativa | Comunicado de aumento; la persona se niega | El aumento surte efectos en la fecha de efectos; documento en el portal; aviso al correo |
| 11. Módulo 9 | Periodo pasa a «Exportado» | El resumen queda en «Mis registros»; al correo llega el aviso con la leyenda de aclaraciones y sin el resumen |
| 12. Riesgo de trabajo | Cierre de C2 con `RT_RESULTADO` = Incapacidad permanente parcial | `INCAPACIDAD_PARCIAL` = Sí con la fecha de `RT_RESULTADO_FECHA`; en el módulo 5 aparece la casilla de readaptación. Con «Sin incapacidad permanente», no aparece |
| 13. RIT, art. 11 | Generar un RIT | El último párrafo dice «con base en el diagnóstico de seguridad y salud en el trabajo y, en su caso, en las propuestas de la Comisión de Seguridad e Higiene» |
| 14. Baja | Acta de devolución con negativa | Sin cambio respecto de la segunda corrida |
| 15. Medios institucionales | Alta con `INTRANET` = Sí | La cláusula 18.3, inciso f), dice que la suspensión de la cuenta no afecta el acceso a los documentos laborales (portal durante la relación; copia a solicitud al terminar). Ya no dice que se envían recibos al correo personal. La cláusula 8.3 sigue diciendo que el CFDI y el recibo se entregan por correo |
