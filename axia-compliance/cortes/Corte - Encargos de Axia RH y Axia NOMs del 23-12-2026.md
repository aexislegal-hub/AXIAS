# Corte — Encargos de Axia RH y Axia NOMs del 23/12/2026

Cerebro de Axia Compliance, desde el hilo «Revisar encargos de plataforma pendientes» · Corte 1 · 23/12/2026 · Estado: aplicado. Los encargos de otras líneas llegan aprobados y ninguno contradice una decisión de esta línea. **Solo un texto impreso cambia: el Anexo 1 de COMP-PO-035 (EC7), aprobado por el usuario el 23/12/2026 («Si, me agrada»; PR 175).**

**Encargos que se atienden:**
- `axia-rh/encargos-para-axia-compliance.md`: «Respuesta a RH-33 a RH-36» y «Respuesta a RH-38 a RH-40».
- `axia-noms/encargos-para-axia-compliance.md`: «Evidencia de trabajo flexible, fatiga y puertas abiertas, y pausas del diagnóstico» y «Anexos de NOM035-PO y NOM037-PT».
- Dos detalles de las respuestas de Axia Plataforma del 23/12/2026: la conservación de las peticiones que no se incorporan (PL-22) y los folios de cinco dígitos.

**Fuentes leídas (main, 23/12/2026, commit 45d6472):** módulo 9 v1.8, módulo 5 v1.8, RIT v2.8 y paquete de contratación (cambio 46) de Axia RH; NOM-035 v1.4 (14), NOM-030 v1.3 (1, 3.5 y 8), NOM035-PO y NOM037-PT de Axia NOMs; LFPDPPP, art. 31 (Cámara de Diputados; última reforma, DOF 14/11/2025). **Nomenclatura:** EC1 a EC9.

---

## I. Decisiones aplicadas

| # | Tema | Qué se hizo | Dónde |
|---|---|---|---|
| EC1 | **Aviso de privacidad publicado** | Se lee de AVISO_PRIVACIDAD_PUBLICACION. Puertas abiertas no abre su registro sin él. COMP-VT y COMP-VS se publican en el mismo acto que el aviso ajustado, si el vigente aún no trae su texto | Especificaciones de puertas abiertas v1.0.3 (V3), viáticos v1.2 (2.1 y 10) y vestimenta v1.2 (1.3 y 2.1) |
| EC2 | **«¿Ya se consultó?»** | Cada respuesta tiene un efecto: «Sí» liga la consulta; «Es urgente» abre una urgente, con 3 días hábiles para escuchar; «Es por una reforma» abre una para informar; «Sigue las mismas reglas» deja constancia | Trabajo flexible v1.3, 2.2, 9.1 y 12.2 |
| EC3 | **Horario autorizado** | Ver II | Trabajo flexible v1.3, 2.6, 3.3, 7 y 11.2 |
| EC4 | **REGISTRO_GEOLOC** | Cada cambio genera los borradores de COMP-RJ y COMP-TI. COMP-TI pide firma nueva, porque cambia su apartado 9; COMP-RJ no (ER1) | Registro de jornada v1.6 y tecnologías de la información v1.5, 2.1 |
| EC5 | **Solicitudes de personas externas** | La Unidad de Atención las pasa a RH con la fecha límite: 20 días hábiles desde que llegaron al canal (LFPDPPP, art. 31). El plazo no vuelve a empezar cuando RH las recibe | Investigación v1.4.1, 10 |
| EC6 | **Evidencia para las normas** | A la NOM-035, estado y fecha de nueve controles, sin nombres. A la NOM-030, los puestos con tareas de riesgo, los que conducen y los valores de COMP-PF. COMPLIANCE_PF_DIAGNOSTICO se calcula con todos los centros y se puede corregir con motivo | Fatiga v1.2, 9.3; vehículos v1.3, 9.4; trabajo flexible v1.3, 9.3; puertas abiertas v1.0.3, 9.3 |
| EC7 | **Anexos de las políticas de las normas** | COMP-PO-035 agrega el Anexo 1, documentos de referencia, con la lista de NOM035-PO. NOM037-PT se publica con su diagrama y sus referencias. NOM035-PO y NOM037-PT entran a la lista de la carátula | COMP-PO-035 v1.5; carátula v1.3; `Corte - Diagrama y documentos de referencia.md`, III |
| EC8 | **Conservación y folios** | Ver III | Regla común v1.0.1, 8.4; investigación v1.4.1, 11.1 |
| EC9 | **Rescisión e inasistencia a la audiencia** | Nombres definitivos de Axia RH. Si la salud impide toda defensa, no hay FD-2 ni FD-3. En las actas de cierre anteriores a COMP-AC v1.4 que aún no tienen FD-3, la Unidad de Atención completa el dato de la audiencia; el acta firmada no se modifica | Investigación v1.4.1, 2.8 bis, V26 y V28; canal v1.10.1, V21 |

## II. Hallazgo: el aviso delataba el horario temporal (EC3)

**Problema.** La jefatura ve la misma leyenda para todo horario que no decidió, pero los avisos no eran iguales. Solo el horario de la vía directa le enviaba TXT-TF-JEFATURA. Además, el temporal avisaba 2 días antes de terminar, con las palabras «horario temporal», y el flexible, 15 días antes.

**Riesgo.** Con esos avisos, la jefatura podía deducir que la persona usó la vía directa con RH, que existe sobre todo para casos de violencia familiar.

**Cambio.** Por todo horario que no decidió, la jefatura recibe los mismos dos avisos: al autorizarse y 2 días naturales antes del fin. Texto nuevo del sistema, TXT-TF-JEFATURA-FIN: «El horario autorizado de {{TRAB_NOMBRE}} termina el {{fecha}}.» No es texto de una política.

**Costo.** En un horario flexible que decidió otra persona, la jefatura se entera del fin con 2 días y no con 15. Es aceptable: la fecha final ya viene en el primer aviso y en el calendario.

## III. Conservación de las peticiones que no se incorporan (EC8)

Axia Plataforma propuso conservarlas lo mismo que la versión de la política (PL-22). **Se confirma,** y se precisa cuál: la que estaba vigente cuando se resolvió la petición. Sirve para acreditar que AEXIS la revisó y por qué no procedió, si después se discute el texto que quedó. Un plazo menor dejaría a la Empresa sin esa prueba mientras el texto aún puede discutirse.

## IV. Lo que no cambia

- **Ningún otro texto impreso.** COMP-CE y COMP-AN, en revisión final en otro hilo, no se tocan.
- **COMP-PO-035 no se emite de nuevo por el anexo:** entra con su siguiente versión, sin acuse nuevo.
- **N035-04 y N035-14 no cambian de estado** con lo que expone esta línea: son apoyo. El mecanismo de quejas de la NOM-035 sigue siendo el canal.

## V. Encargos que salen

- **Axia Plataforma:** PL-43.
- **Axia NOMs:** aviso de respuesta.
- **Axia RH:** ninguno; sus puntos quedan marcados como atendidos en su archivo.

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| COMPLIANCE_TF_CONSULTA (se amplía) | Evento | Origen (Trabajo flexible · Rol · Cambio de jornada) y respuesta (Sí · Es urgente · Sigue las mismas reglas · Es por una reforma) | Una respuesta por área y cambio | Ninguno impreso; CMP-TF-04 y 06 |
| COMPLIANCE_PF_DIAGNOSTICO (cambia su origen) | Configuración propia | Sí · No · En proceso | Precarga de NOM030_PAUSAS_DX; motivo al corregir | Ninguno impreso; CMP-PF-05 |
| TXT-TF-JEFATURA-FIN (texto nuevo) | Texto del sistema | — | Solo si la jefatura no decidió el horario | Aviso a la jefatura |

Se leen de Axia RH: AVISO_PRIVACIDAD_PUBLICACION, REGISTRO_GEOLOC (evento), FD3_MEDIDA_ALTERNA, FD3_MEDIDA_ALTERNA_INICIO, FD3_RESCISION_LIMITE, EXP_RESCISION_DECISION, EXP_RESCISION_DECISION_FECHA, EXP_AUDIENCIA_IMPEDIMENTO, EXP_DEFENSA_OFERTA_FECHA y EXP_DEFENSA_LIMITE. De Axia NOMs: NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX. **No se crea ninguna variable.**
