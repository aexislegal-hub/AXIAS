# Corrida 5 — funciones de Axia Plataforma: qué cargar

Preparado por el Cerebro de Axia Plataforma el 09/12/2026. Reúne:
- las respuestas a «Corrida 4: puntos por revisar» (09/12/2026; `axia-plataforma/revision-corrida-4.md`);
- lo que la corrida 4 dejó sin programar;
- los encargos atendidos después: variables de la corrida 5 de Axia RH y NOM-037 v1.0 de Axia NOMs.

El repositorio se leyó en b0ac14d para la corrida 4; todo lo que cambió después y toca a la plataforma está aquí.

**Orden de la familia:**
1. esta corrida;
2. la corrida 5 de Axia RH;
3. Axia NOMs;
4. Axia CYA (prompt en `prompt-corridas-5.md`).

**Si algo ya está programado,** se verifica contra la especificación. **Si dos especificaciones chocan,** no se elige: se reporta a AEXIS.

---

## 0. Condiciones para publicar (van primero)

1. **Configuración compartida de la NOM-030** (PR #58): se integra y se prueba con dos empresas de prueba atendidas por el mismo proceso. El software aún no opera con clientes, así que no hay datos reales afectados.
2. **Enlace de activación:** nunca se muestra en pantalla, ni a la cuenta maestra (usuarios v1.7, 8.1). Sin correo configurado no se dan altas. Orden de tu sección 5: primero los pasos 4 y 5 (Resend, webhook de rebotes, dominio neutro) y después el 3.
3. **USUARIO_CENTROS:** se filtra en todas las consultas de todas las líneas, con las instalaciones de clientes REPSE entre los centros que se pueden elegir. Si no alcanza, se oculta el campo de centros (usuarios v1.7, perfil configurable).
4. **Editor de tablas globales** (reglas generales v1.5, 4.17), antes del 01/01/2027, para cotejar los salarios mínimos 2027 con el DOF.

---

## 1. Respuestas a tus claves

Están en `axia-plataforma/revision-corrida-4.md`, sección 2. Lo que dice «se confirma» no requiere cambio. Las respuestas de cada línea están en `axia-rh/especificaciones/corrida-5-modulos-axia-rh.md`, `axia-noms/revision-corrida-4.md` y `axia-cya/revision-corrida-4.md`.

---

## 2. Qué cargar

| # | Archivo | Versión | Qué aplicar |
|---|---|---|---|
| 1 | `base-comun/diccionario-variables.md` | 1.21 | Cambios de la v1.19 a la v1.21: CONS_ESTADO con «Anonimizado» y CONS_ANONIMIZAR; LUGAR_TIPO; variables de la corrida 5 de Axia RH; NOM037_CANALIZACION_BASE y LFT_LACTANCIA |
| 2 | `axia-plataforma/especificaciones/usuarios-y-perfiles.md` | 1.7 | Activación sin enlace en pantalla (8.1); reemplazo del Administrador solo por Administración AEXIS con escrito adjunto (8.7); restricción por centros (perfil configurable); «Apoyo confidencial» y formularios de la NOM-037 (12); pendiente sin fecha límite (17) |
| 3 | `axia-plataforma/especificaciones/reglas-de-pantallas-y-documentos.md` | 1.5 | Sin nombres de producto (1.9 bis); folio al generarse (1.11); ZIP con lo ya guardado (1.12); editor de tablas globales (4.17) |
| 4 | `axia-plataforma/especificaciones/notificaciones.md` | 1.1 | Ejemplos de mes calendario (7.2). Todo envío pasa por el motor: solo son inmediatos los códigos pedidos y el riesgo grave (3) |
| 5 | `axia-plataforma/especificaciones/plan-anual-de-cumplimiento.md` | 1.3 | Responsables por función y usuario (5); corte «Hoy» o «Cierre de mes» (4.5); mes de regularización y fecha de la evidencia (4.2); corte sin porcentaje para líneas sin gráfica (10) |
| 6 | `axia-plataforma/especificaciones/bitacora-y-conservacion.md` | 1.2 | Estado «Anonimizado» y CONS_ANONIMIZAR al módulo dueño (5.1 y 5.5); registro retroactivo de lo generado antes de la corrida 4 (3) |
| 7 | `axia-plataforma/especificaciones/componentes-de-campo.md` | 1.2 | Foto en la versión web con la marca «Fotografía de archivo» (2); bitácora de cada consulta de las fotografías del lugar de teletrabajo (2.1) |
| 8 | `axia-plataforma/especificaciones/firma-electronica.md` | 1.5 con notas | Nota de Cerebro del 09/12/2026: tipos de documento de la NOM-037 |
| 9 | `axia-plataforma/revision-corrida-4.md` | — | Sección 3: instalaciones de clientes REPSE (LUGAR_TIPO). Qué aplica en cada NOM lo dice `axia-noms/revision-corrida-4.md`, sección 3 |

### 2.1 Lo que la corrida 4 dejó sin programar y entra ahora

| Pendiente | Clave |
|---|---|
| Migración de los documentos generados antes de la corrida 4 al registro y a la conservación | N1.1 |
| Firma electrónica y NOM-035 por el motor de notificaciones y la cola del turno | N1.2, P4 |
| Filtro por centros | N1.3, P3 |
| Control de la foto en la versión web | N1.8, P2 |
| QR por área (hoy hay uno por centro) | N1.8 |
| Comprobación a distancia (evento del calendario y registro sin grabación) | N1.8 |
| Captura sin conexión | N1.8, P2 |
| Carga asistida de fichas | N1.8 |
| Volver a correr los casos 1, 2, 10, 11, 13, 14, 15, 30 y 31 de la corrida 4 con su texto | P5 |

Si no alcanza todo, este es el orden: las condiciones de la sección 0, después migración, motor de notificaciones, filtro por centros, control de la foto, QR por área, comprobación a distancia, captura sin conexión y carga asistida.

---

## 3. Lo que no entra

| Pendiente | Mientras tanto |
|---|---|
| Firma con varios firmantes, bloque de acuses y trazo en tableta | Papel y acuse físico; en el kiosco, código de un solo uso o papel |
| Validación automática de la e.firma de un escrito cargado | Quien ejecuta confirma «Verifiqué la firma del escrito» |
| Sello de tiempo de un tercero | Huella diaria guardada aparte, hasta contratar proveedor |
| Fase 3 del calendario, mensajería y videollamada propia | Fases 1 y 2; plataforma, correo y SMS; videollamada con la herramienta de la Empresa |

---

## 4. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Dos empresas de prueba atendidas por el mismo proceso; se guarda la configuración de la NOM-030 en una | La otra no cambia |
| 2 | Alta de un Administrador de la Empresa desde la cuenta maestra | El enlace no aparece en pantalla; llega solo por correo; sin correo configurado, el alta no se permite |
| 3 | Perfil configurable limitado a un centro y a una instalación de cliente | Solo ve personas, documentos, tableros, bandeja, plan anual y calendario de esos lugares |
| 4 | Corregir una cifra de salario mínimo profesional en el editor de tablas globales | Versión nueva con fuente y motivo; no entra en vigor sin la aprobación de una segunda persona de AEXIS; los cálculos anteriores no cambian |
| 5 | Periodicidad de 1 mes anclada el 31/01/2026, y otra de 12 meses anclada el 15/03/2026 | La primera vence el 28/02/2026 y su aviso de día exacto es ese día. La segunda vence el 31/03/2027 y su aviso de día exacto es el 15/03/2027 |
| 6 | Documento por firmar enviado a las 23:00 a una persona del turno matutino | Sale al inicio de su turno. El código que pide al firmar sale de inmediato |
| 7 | Aprobar la anonimización de respuestas de una DNC | La plataforma avisa a Axia CYA, que quita los datos de persona y confirma; el estado pasa a «Anonimizado» y el acta registra ambas confirmaciones |
| 8 | Documento generado por Axia RH antes de la corrida 4 | Aparece en el registro con su huella, su fila de conservación y el evento «Registro retroactivo»; el PDF no cambia |
| 9 | Subir desde el navegador una foto tomada hace dos días | Se acepta con la marca «Fotografía de archivo» y pide explicación |
| 10 | Resumen para juntas con «Cierre de noviembre» | Las páginas 1 y 2 salen del corte; las 3 y 4 dicen «Al [fecha de hoy]» |
| 11 | Persona en teletrabajo entra a «Apoyo confidencial» | Solo el contacto y su suplente lo ven; la notificación no lleva su nombre; no queda nada en su historial del portal |
| 12 | Reemplazo del Administrador de la Empresa que ya no está | Solo lo ejecuta Administración AEXIS, con el escrito cargado y la confirmación de que se verificó la firma |
| 13 | Expediente con un documento sin PDF guardado, en ZIP | Pide imprimirlo y guardarlo antes de armar el ZIP |
