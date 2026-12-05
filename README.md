# AXIAS

Documentos de diseño y decisiones de la familia de software Axia (AEXIS Compliance Legal). Contiene modelos maestros genéricos y decisiones. **Nunca datos de clientes.**

**Programación:** empezar por `PROGRAMACION.md`.

## Estructura

| Carpeta | Contenido | Quién escribe |
|---|---|---|
| `base-comun/` | Contexto del sistema, arquitectura (niveles de captura y atributos de puesto) y convenciones de redacción compartidas por todos los productos Axia | Solo Cerebro (Axia RH). `arquitectura-y-convenciones.md` se genera del registro de Axia RH; no se edita a mano |
| `axia-rh/` | Registro de decisiones y mapa del PMV de Axia RH | Solo Cerebro (Axia RH) |
| `axia-noms/` | Registro, mapa y cortes de Axia NOMs | Solo el Cerebro de Axia NOMs |
| `axia-cya/` | Capacitación y adiestramiento (DNC, planes y programas, cursos, DC-3) | Solo el Cerebro de Axia CYA |
| `axia-compliance/` | Cumplimiento avanzado: anticorrupción, ética, Comité de Integridad y Disciplina, políticas legales y organizacionales | Solo el Cerebro de Axia Compliance |
| `axia-plataforma/` | Funciones comunes de la página: usuarios y perfiles, acceso por producto, datos sensibles, firma electrónica, reglas generales de pantallas y documentos, notificaciones y bitácora (02/12/2026) | Solo el Cerebro de Axia Plataforma |

## Reglas

0. **Un Cerebro por línea.** Cada producto Axia tiene su propio proyecto en claude.ai y su propio Cerebro, que es el único que escribe en su carpeta. El Cerebro de Axia RH es además dueño de `base-comun/`, salvo el diccionario único (`base-comun/diccionario-variables.md`), que desde el 05/12/2026 mantiene solo el Cerebro de Axia Plataforma.

1. **Una sola fuente.** Cada decisión vive en un solo archivo. La base común se deriva del registro de Axia RH; nadie la copia ni la reescribe en otro proyecto.
2. **Variables compartidas (05/12/2026).** Toda variable de los niveles empresa, organigrama o alta, o que lean varias líneas, se registra en el diccionario único, que mantiene el Cerebro de Axia Plataforma. Cada línea le pide variables nuevas o cambios en `[su carpeta]/encargos-para-axia-plataforma.md`. Antes de cambiar una variable que usa un documento de Axia RH, Axia Plataforma lo avisa en `axia-plataforma/encargos-para-axia-rh.md`; las validaciones que aplican una regla legal de un documento de Axia RH no cambian sin su visto bueno. Lo que otra línea pida a los documentos de Axia RH se sigue escribiendo en `[su carpeta]/encargos-para-axia-rh.md`.
3. **Funciones comunes.** Lo que una línea necesita de la plataforma lo escribe en `[su carpeta]/encargos-para-axia-plataforma.md`; el Cerebro de Axia Plataforma solo marca ahí los atendidos. Estas dos son las únicas excepciones a que cada Cerebro escribe solo en su carpeta.
4. **Sincronización.** Antes de cada cambio, traer la última versión del repositorio; cada commit lleva fecha y motivo.
5. **Cortes.** Las conversaciones de cada proyecto siguen guardando su «Corte - [documento]» en el conocimiento del proyecto de claude.ai. El Cerebro de cada producto los integra y actualiza aquí su registro y su mapa.
6. **Lectura.** Cada proyecto de claude.ai conecta este repositorio y selecciona sus carpetas: Axia RH, `base-comun/` y `axia-rh/`; Axia NOMs, `base-comun/` y `axia-noms/`; Axia CYA, `base-comun/` y `axia-cya/`; Axia Compliance, `base-comun/` y `axia-compliance/`; Axia Plataforma, `base-comun/`, `axia-plataforma/` y los `encargos-para-axia-plataforma.md` de cada línea. Después de cada cambio hay que sincronizar el proyecto.
7. **Historial.** Cada cambio es un commit con la fecha y el motivo; las versiones anteriores se consultan en el historial de GitHub.
