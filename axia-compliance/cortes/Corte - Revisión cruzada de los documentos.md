# Corte: revisión cruzada de los documentos de la línea

Hilo «Detectar contradicciones entre documentos de compliance» · 23/12/2026 · Versión final · **Aceptada por el usuario** el 23/12/2026 (tarjeta, «Aplicar las 25»), con la opción recomendada en cada hallazgo.

**Encargo del usuario (23/12/2026, «Excelente idea»):** comparar entre sí todas las políticas, el canal, el protocolo, el Comité, la investigación y sus formatos, como base de su revisión final.

**Base:** todos los modelos de `modelos/`, RIT v2.5 (`axia-rh/especificaciones/rit.md`), NOM037-PT, especificaciones y registro v1.42 (main, 88920d3). Informe completo con las redacciones y las alternativas: https://claude.ai/artifact/S9V4RJQkBpNqvkHRyFk5Yf.

## I. Hallazgos y cambio aplicado

| # | Contradicción | Cambio | Dónde |
|---|---|---|---|
| 1 | COMP-CD 3 sustituía otro reporte solo en los casos del protocolo; el RIT v2.5 (81.1) y COMP-IN 5.3 agregan dos casos | Mismos tres casos que el RIT, con RIT_MODELO_VERSION ≥ 2.5; si no, la frase anterior | COMP-CD v1.3 |
| 2 | COMP-IN 5.1 y 5.3 repiten el RIT v2.5, pero se publicaba con versiones anteriores | COMP-IN se publica solo con el RIT v2.5 o posterior | COMP-IN v1.2 |
| 3 | COMP-CD 4 negaba todo acceso de la Empresa, y el aviso, 5, omitía el acta de audiencia; COMP-PR 6 ter.4 los da al subcomité | Se reconoce el acceso limitado | COMP-CD v1.3; aviso del canal v1.3; variante v1.2.1 |
| 4 | COMP-TI 7 prohibía usar el portal o la aplicación de registro desde un dispositivo personal, o pedía COMP-TD, contra J3 | Numeral 7.6: portal, canal y registro de jornada, voluntario y sin COMP-TD | COMP-TI v1.1 |
| 5 | COMP-TI 9.2 negaba seguir la ubicación; COMP-RJ 8 la trataba en cada registro, sin condición y sin excluir los días en casa (RIT, 22.2) | Ubicación puntual del registro, solo con REGISTRO_GEOLOC = Sí | COMP-TI v1.1; COMP-RJ v1.2 |
| 6 | COMP-AN 4.4 y 5.6: algo a cambio de una decisión era falta de probidad y también regalo indebido | 5.6 aclara que rige 4.4 | COMP-AN v1.2 |
| 7 | COMP-DI, pregunta 6, abierta; COMP-AN 6.1 limita lo que se declara | Pregunta limitada a clientes, proveedores y competidores | COMP-DI v1.1 |
| 8 | COMP-PO-035 6.2 prometía subcomité con menos de 15 personas; 6.1 omitía a las jefaturas | Condición por PLANTILLA_NUM; se agregan las jefaturas | COMP-PO-035 v1.4 |
| 9 | COMP-PR 7.3 permitía a la Empresa designar a quien investiga a alguien de Recursos Humanos | Se excluye, como en el RIT (81.1) y COMP-IN 5.3 | COMP-PR v1.4; V15 del canal |
| 10 | COMP-TI 10.9 y la regla de COMP-TR ocultaban a quien autoriza la persona revisada | Se agrega la persona | COMP-TI v1.1; COMP-TR v1.0.1 |
| 11 | Violencia familiar: plazos y contacto distintos en COMP-HJ, COMP-TF y NOM037-PT | Día siguiente y ante Recursos Humanos | COMP-TF v1.1; COMP-HJ v1.2 |
| 12 | COMP-ES completo como reporte al Comité, contra el RIT (81.1) y COMP-IN 5.1 | El Comité recibe tres datos; el registro, con el expediente | COMP-ES v1.0.1 |
| 13 | COMP-PA 5.3 avisaba siempre a Recursos Humanos ante un peligro | A la Dirección, si los hechos señalan a esa área | COMP-PA v1.2 |
| 14 | COMP-CC: «quien el protocolo autorice» y falta del RIT para todas las funciones | Cada función remite a su documento; consecuencia para profesionales externos | COMP-CC v1.7 |
| 15 | COMP-AC, 4: sin posible rescisión con «Acreditado en parte» | Se imprime también ahí | COMP-AC v1.3 |
| 16 | EP1 en la especificación, pero no en COMP-HJ ni en COMP-HS | Regla en 3.1 y casilla en el formato | COMP-HJ v1.2; COMP-HS v1.2 |
| 17 | COMP-PR 9 remitía a dos numerales de COMP-CD | Solo al 10 | COMP-PR v1.4 |
| 18 | COMP-CE 3.4, «nada», contra el agua o café de COMP-AN 5.2 a) | «Regalos, pagos ni beneficios» | COMP-CE v1.1 |
| 19 | COMP-CE 3.2 remitía a la política psicosocial; nota 3 esperaba C5 | Remisión correcta y nota al día | COMP-CE v1.1 |
| 20 | COMP-PR 6 ter.2, «admisión» sin definir | Desde que se clasifica el caso | COMP-PR v1.4 |
| 21 | COMP-PR 6 bis.1 (y 6 ter.1, detectado al aplicarlo) ataba las designaciones al acuerdo original | «Por acuerdo con las personas trabajadoras» | COMP-PR v1.4 |
| 22 | COMP-PR 6 ter.1 a 6 ter.4 se imprimían con menos de 15 personas | Condición por PLANTILLA_NUM y aclaración en 6 ter.5 | COMP-PR v1.4 |
| 23 | COMP-IN 3 negaba que la Unidad de Atención resuelva; en el protocolo sí emite el acta en dos supuestos | «En los casos de este procedimiento» | COMP-IN v1.2 |
| 24 | Instrucciones del proyecto, 5: «Investiga el Comité», superado por D3 | Texto corregido en `instrucciones-del-proyecto.md`; el usuario lo pega en el proyecto | Instrucciones; registro, 2 |
| 25 | Estados «provisional» de textos ya aprobados | Estados al día | COMP-CD, COMP-PR, COMP-CC, COMP-AC, COMP-PO-035, variante y COMP-VT |

**Precisión al aplicar el 3:** en empresas con menos de 15 personas trabajadoras no hay subcomité, así que COMP-CD 4 y el aviso, 5, no lo mencionan (misma regla que 8 y 22).

## II. Revisado y coherente

Plazos y ruta disciplinaria, incompatibilidades del Comité y del subcomité, diferencia entre el informe de COMP-IN (sin medida) y el acta del protocolo (con medida), plazos de registro, medidas provisionales y de protección, alcohol, fatiga y vehículos, viáticos, tolerancia y banda horaria, informes anuales del Comité y conservación.

## III. Impacto en el sistema

Sin variables nuevas. Lee RIT_MODELO_VERSION (sistema, Axia RH), PLANTILLA_NUM y REGISTRO_GEOLOC (empresa, Axia RH). Cambian V15 del canal y V2 de COMP-IN. Detalle en PL-36.

**Efecto en lo ya publicado:** COMP-PR v1.4 pide un acuerdo nuevo con las personas trabajadoras. COMP-TI, COMP-AN y COMP-CE piden firma nueva. En los demás documentos, el acuse sigue la regla de cada uno.
