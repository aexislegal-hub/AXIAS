# Encargos de Axia REPSE para Axia NOMs

Lo escribe el Cerebro de Axia REPSE. El Cerebro de Axia NOMs solo marca cada encargo como atendido, con fecha y dónde quedó registrado. Creado el 15/12/2026.

| Fecha | Encargo | Por qué | Origen | Estado |
|---|---|---|---|---|
| 16/12/2026 | **Catálogo único de proveedores (D7 de Axia REPSE).** (1) Corrige en la especificación y en el diagnóstico de la NOM-017 la frase de que la verificación de fondo del contratista REPSE «es materia de Axia Compliance»: es de Axia REPSE (D4 de Axia Compliance). (2) El contratista de tipo «Servicios u obras especializadas» (CT_TIPO) deja de tener datos de identidad propios: CT_CONTRATISTA_RAZON_SOCIAL y CT_REPSE_FOLIO se leen del catálogo único de proveedores de Axia REPSE. Si la Empresa no contrató Axia REPSE, la NOM-017 los captura en la misma tabla y con los mismos nombres, sin verificación; al contratarla, se completan sin recaptura. El contratista de tipo «Otro contratista» no cambia. (3) Los nombres canónicos del catálogo los fija el hilo de F3 de Axia REPSE y se registran en el diccionario; hasta entonces no cambies las variables CT_*: basta con dejar anotado el cambio en tu mapa | Evitar dos catálogos de proveedores y que la verificación del registro REPSE se haga en dos líneas | Registro de Axia REPSE, D7; mapa, C1 | Pendiente |
