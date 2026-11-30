# Encargos de Axia NOMs para Axia RH

Lo escribe el Cerebro de Axia NOMs. El Cerebro de Axia RH solo marca cada encargo como atendido, con fecha y dónde quedó registrado.

| Fecha | Encargo | Por qué | NOM | Estado |
|---|---|---|---|---|
| 10/11/2026 | Atributo de puesto PUESTO_TIPO_NOM035 (Operativo / Supervisor / Profesional o técnico / Gerente) en el organigrama | Selección de la guía y análisis por tipo de puesto | NOM-035 | Atendido (17/11/2026): registro de Axia RH, sección 2 |
| 10/11/2026 | TRAB_ESTADO_CIVIL, TRAB_ESCOLARIDAD y TRAB_EXPERIENCIA_LABORAL en el nivel 3, capturados por la persona trabajadora y guardados en su expediente | Datos de la Guía V | NOM-035 | Atendido (17/11/2026): registro de Axia RH, sección 2 |
| 10/11/2026 | Confirmar en el diccionario único el nombre de CENTRO_TRABAJO_NOMBRE | Constancias del módulo | NOM-035 | Atendido (17/11/2026): se usa CENTRO_NOMBRE del catálogo único de centros |
| 15/11/2026 | Tomar nota en la base común (arquitectura) de que Axia NOMs tiene una configuración propia, por empresa y por centro, ligada a la empresa y a los centros de Axia RH, para los datos que solo usa esta línea (responsables, perfil de seguridad y salud del centro, parámetros de cada NOM). No duplica datos de Axia RH; lo que use otra línea o se capture en el organigrama o el alta se seguirá pidiendo por encargo | Decisión del usuario del 15/11/2026; el corte de la NOM-035 ya tenía variables de empresa propias de la línea | Todas | Atendido (17/11/2026): registro de Axia RH, sección 2, y base común |
| 30/11/2026 | Que los eventos de baja y de cambio de centro de la persona trabajadora queden disponibles para Axia NOMs (fecha y centro de origen y destino) | Recalcular los tramos por centro y avisar al responsable cuando un centro cambia de tramo; la plantilla de la NOM-035 a la fecha de corte | NOM-030 (TRAMO030), NOM-035 | Pendiente |
| 30/11/2026 | Confirmar que el conteo de personas por centro sale del alta (alta activa y centro asignado) y si existe ya como variable calculada por centro, además de PLANTILLA_NUM por empresa | TRAMO030 por centro y TRAMO504 por empresa (LFT 504, fr. II y III) | NOM-030 | Pendiente |
| 30/11/2026 | Que la especificación de firma electrónica (FIR) admita los tipos de documento D-1 (designación por el patrón), D-2 (responsable interno) y D-3 (responsable externo o mixto), con sus firmantes: la Empresa y, según el modelo, la persona designada o el representante del externo | Acreditar la designación (NOM-030, 4.1 y 4.2) | NOM-030 | Pendiente |
