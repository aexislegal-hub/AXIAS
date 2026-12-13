# Reporte de la corrida 5 — respuestas de Axia Plataforma

Cerebro de Axia Plataforma · 13/12/2026. Responde al reporte «Corrida 5 de Axia: reporte para AEXIS» (11/12/2026, PR #59 en borrador; nada en producción).

---

## 1. Lo que decide la plataforma

| Punto del reporte | Respuesta | Dónde quedó |
|---|---|---|
| Aviso al representante legal en el reemplazo del Administrador (se mandó a EMPRESA_EMAIL) | **Se corrige.** EMPRESA_EMAIL no existe en el diccionario. El aviso va al usuario del representante, si tiene; si no, a REP_CORREO (pedida a Axia RH). Mientras no exista, el formulario de reemplazo pide como obligatorio el correo del representante que consta en el escrito. Nunca va solo a un correo genérico ni al Administrador que se reemplaza | Usuarios v1.9, 8.7 |
| USUARIO_CENTROS en módulos de toda la empresa | **Se confirma** que no captura ahí, y se completa: tampoco autoriza ni descarga. Ve lo que no tiene datos de personas; donde hay datos de personas, solo los de sus centros o no ve la pantalla | Usuarios v1.9, perfil configurable |
| Caso 11 (foto de galería) | Se confirma: lo reemplaza la marca «Fotografía de archivo» | Componentes de campo v1.2, 2 |
| Días hábiles (primerDiaHabil solo descuenta los inhábiles de la autoridad) | **Se corrige:** siempre descuenta fines de semana y días de descanso obligatorio del calendario global; además, los de la autoridad (plazos ante la autoridad) o los de la Empresa (plazos internos) | Notificaciones v1.2, 7.2 |
| EXP-037 sin ZIP | Le aplica la regla común de expedientes (PDF único o ZIP con lo ya guardado). Va en la siguiente corrida | Reglas generales v1.5, 1.12 |
| N035-14 remite a Axia Compliance «que no existe como módulo» | Axia Compliance ya existe como línea en diseño. El canal de denuncias ya está especificado en la plataforma (usuarios v1.8, 7.2), y su procedimiento lo está cerrando Axia Compliance. Mientras no se programe, evidencia cargada a mano, como se hizo | — |

---

## 2. Lo que decide cada línea

| Línea | Puntos |
|---|---|
| Axia RH | FD-3, orden de las causas sin descuento («desechable» primero). A4.4: si el D-02 de la comisión de capacitación debe tener votación propia o puede tomar los votos de la elección de PTU (lo plantea Axia CYA) |
| Axia NOMs | NOM-037: catálogos provisionales; adopción que no aparece en el acta de la NOM-019; AV-2 con fecha futura (5.3 contra 6.7); filas N037-16, 19 y 20 capturadas a mano. NOM-035: texto del correo de NOM035_ENVIOS |
| Axia CYA | A4.4 (D-02, con Axia RH); A4.27 (motivo de «No aplica» en la bitácora); N4.3 (columnas del SIRCE: las plantillas anteriores conservan su mapa); N4.4 (lectura de «apóstrofos y guiones medios»); N4.6 (copia del PPC-3 con la fila 1 de Axia RH); DNC-1, sección III; A4.5 y 7.4 (bajar una B calculada que RH subió a A); 4 contra el caso 37 de planes (planes que se nombran entre sí); A4.22 (cláusulas modelo en el expediente) |

---

## 3. Lo que falta para publicar (operativo)

Los pasos 1 a 6 del reporte son operativos y no requieren decisión de diseño:
1. OK y aplicación de las migraciones.
2. Unir los PR #58 y #59.
3. Resend: llave, remitente y secreto del webhook.
4. Dominio neutro de envío y segundo respaldo.
5. Altas de los Administradores reales.
6. Aprobación en producción de las tablas del SIRCE, por dos personas de AEXIS.

Los pasos 3, 4 y 6 los hace AEXIS.
