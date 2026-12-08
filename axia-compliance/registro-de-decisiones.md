# AXIA COMPLIANCE — Registro de decisiones

Versión 1.0 · 08/12/2026 · Preparado por el Cerebro de Axia Plataforma para arrancar la línea (decisión del usuario del 08/12/2026). Desde que exista el Cerebro de Axia Compliance, solo él escribe en este archivo.

---

## 1. Catálogo de documentos

| Documento | Qué resuelve | Quién lo necesita | Estado |
|---|---|---|---|
| **Canal de denuncias** (procedimiento de recepción, acuse, investigación, medidas y cierre) | RIT, art. 74; protocolo; NOM-035, 8.1 b (mecanismo de quejas) | Axia RH (CANAL_DENUNCIAS), Axia NOMs (N035-14 y versión para el personal), Axia Plataforma (expedientes solo para AEXIS) | Por diseñar |
| **Protocolo para prevenir, atender y erradicar la discriminación, la violencia y el acoso u hostigamiento sexual** | LFT, art. 132, fr. XXXI; NOM-035, 8.2 g; NOM-037, 5.2 g | Axia RH (RIT, arts. 71 y 85), Axia NOMs | Por diseñar |
| **Política de prevención de riesgos psicosociales** | NOM-035, 5.1 (y difusión, 5.7) | Axia NOMs (N035-01 y N035-08; EXP-035), RIT, art. 72 | Por diseñar; existe una política del usuario con la contradicción C1 |
| **Documento del Comité de Integridad y Disciplina** | RIT, art. 79 (salió del RIT el 13/11/2026; sesión válida con dos integrantes) | Axia RH (COMITE_INTEGRANTES) | Por diseñar |
| **Código de ética** (con misión, visión y valores) | RIT, art. 73 | Axia CYA (DNC, banco de valores) | Por diseñar |
| **Política anticorrupción; regalos, atenciones y conflictos de interés** | RIT, art. 73 y conducta 41 | — | Por diseñar |
| **Política de uso de tecnologías de la información y protección de datos** | RIT, art. 51 y conductas 8, 9 y 38; NOM-037, 6.6 | Axia RH (carta responsiva, aviso de privacidad) | Por diseñar; urgente: sin ella, la revisión del correo institucional es impugnable |
| **Política de trabajo híbrido y jornada flexible** | RIT, art. 22 (DIAS_RESPUESTA_DIAS_EN_CASA, TELE_AVISO_DIAS) | Axia RH (contrato, módulo H) | Por diseñar; congruente con la de teletrabajo |
| **Política de teletrabajo** | NOM-037 (5.2, 5.6, 5.10, 5.13) | Axia NOMs | La redacta la conversación de la NOM-037 de Axia NOMs; esta línea la adopta y administra (decisión del usuario, NOMs D1, 07/12/2026) |
| **Políticas de exámenes médicos y de alcohol y drogas** | RIT, arts. 59 a 61; NOM-030, 5.4 | Axia NOMs (COMPLIANCE_POLITICA_ADICCIONES) | Por diseñar |
| **Política de registro de jornada** | Módulo 9 de Axia RH: la jornada cuenta desde la marca de entrada (RIT, art. 9) | Axia RH | Por diseñar |
| **Políticas organizacionales** (vestimenta, vehículos, prevención de la fatiga, ergonomía y pausas activas, viáticos y traslados) | RIT, arts. 11, 49, 50 y 73 | Axia RH | Por diseñar |
| **Registro de políticas vigentes y sus acuses** | RIT, art. 4 y transitorio quinto | Axia RH (alerta de DIAS_EMISION_POLITICAS; conducta 21) | Lo lleva Axia RH; esta línea entrega el catálogo |

---

## 2. Reglas heredadas que esta línea respeta

**De Axia RH (RIT y registro):**
- Las políticas desarrollan el RIT, no lo contradicen y obligan una vez comunicadas con acuse (art. 4). La conducta 21 solo procede con acuse.
- Transitorio quinto: las políticas del art. 4 se emiten y comunican dentro de DIAS_EMISION_POLITICAS (60 días naturales por omisión) desde la vigencia del RIT. Mientras tanto, solo se sanciona lo descrito en el Anexo C.
- Canal de denuncias del art. 74: cualquier persona, incluso anónima; confidencialidad; prohibición de represalias; acuse en DIAS_ACUSE_DENUNCIA días hábiles (5 por omisión). Variable CANAL_DENUNCIAS.
- Quejas de violencia y acoso: por el protocolo, no por la ruta disciplinaria ordinaria, salvo para imponer la medida (arts. 71 y 85).
- Comité de Integridad y Disciplina (art. 79): conoce de faltas graves y muy graves y de revisiones de faltas leves. Quien tenga relación con los hechos se excusa. Lo integra y regula un documento propio.
- Exámenes médicos y pruebas: RH solo recibe el dictamen de aptitud y el resultado confirmado. El expediente clínico lo conserva el servicio médico (arts. 59 a 61).
- La política de trabajo híbrido regula la solicitud, la autorización y el cambio de los días en casa (art. 22; contrato, módulo H).

**De Axia Plataforma:**
- **Denuncias directo a AEXIS** (usuarios y perfiles, decisión 37). Ni el Administrador de la Empresa ni RH ven los expedientes de denuncia. Si la persona denunciada o denunciante es de AEXIS, la atiende otra persona de AEXIS. Lo que AEXIS reporta a la Empresa lo define esta línea. El contrato de servicios de AEXIS debe regular el canal.
- Los reportes por QR de violencia laboral o de acontecimiento traumático severo van directo a su destino, sin pasar por la comisión (componentes de campo, 3.2).
- Los avisos nunca llevan el contenido de una denuncia ni de una investigación (notificaciones, 5.1).
- La bitácora nunca contiene el dato sensible, y el Administrador de la Empresa no ve los registros sobre expedientes de denuncia (bitácora y conservación, 2.4).
- Acuse de políticas:
  - **aviso con registro de lectura** (reglas generales, 4.8), que no es firma;
  - o firma, si la línea la exige (firma electrónica).
- Tablero: la gráfica «Cumplimiento por categoría» es un componente común con Axia NOMs (reglas generales, 4.3).
- Plan anual y tabla de conservación: la línea declara sus obligaciones regularizables y sus plazos (plan anual, 2.3; bitácora y conservación, 4.1).

**De Axia NOMs:**
- C4 resuelta (02/12/2026): la comisión de seguridad e higiene solo canaliza; investiga el Comité de Integridad y Disciplina.
- La política de teletrabajo la redacta la conversación de la NOM-037 y Axia Compliance la adopta como dueña (D1, 07/12/2026).
- La gráfica de cumplimiento de Axia NOMs copió la de Axia Compliance (05/12/2026).

**Del diccionario (v1.18):**
- EMPRESA_MISION, EMPRESA_VISION y EMPRESA_VALORES: una sola captura; la hace Axia Compliance si está contratada y, si no, Axia CYA.
- COMITE_INTEGRANTES lo alimenta el documento del Comité.

---

## 3. Decisiones de la línea

(Ninguna todavía. Las primeras están en el mapa, sección 4.)

---

## 4. Contradicciones conocidas

| # | Contradicción | Estado |
|---|---|---|
| C1 | La política de prevención de riesgos psicosociales del usuario atribuye la investigación de quejas a las «Comisiones Mixtas»; el RIT la asigna al Comité de Integridad y Disciplina | Resuelta en el diseño por Axia NOMs (C4, 02/12/2026: investiga el Comité). Falta ajustar el texto de la política cuando se trabaje aquí |
| C2 | Dos nombres para el mismo medio: CANAL_DENUNCIAS (RIT, art. 74) y COMPLIANCE_MEDIO_QUEJAS (nombre provisional de Axia NOMs para el mecanismo de la NOM-035, 8.1 b) | Por decidir (mapa, D1) |

---

## 5. Pendientes

- [ ] Decisiones de arranque del mapa, sección 4.
- [ ] Encargos recibidos del mapa, sección 5.
- [ ] Contrato de servicios de AEXIS con el cliente: regular el canal de denuncias operado por AEXIS (pendiente de Axia Plataforma, corte de usuarios, sección 4, punto 12, inciso h).
