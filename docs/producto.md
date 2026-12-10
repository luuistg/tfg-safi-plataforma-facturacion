# SAFI: bloques del producto

SAFI es una plataforma SaaS para pymes y autónomos que gestiona clientes y facturas, cumple con Verifactu y archiva documentos con OCR. Este documento define los tres bloques del producto y qué debe incluir cada uno.

Prioridades:
- **MVP:** núcleo del TFG. Debe estar cerrado y demostrable.
- **v1:** versión comercial, después del TFG.
- **v2:** hoja de ruta, sin fecha comprometida.

---

## Bloque 1: OCR de facturas

Captura de facturas recibidas desde el móvil y extracción automática de sus datos.

### Captura
- PWA instalable en la pantalla de inicio. **MVP**
- Fotografiar o subir facturas en PDF o imagen. **MVP**
- Corrección de perspectiva y mejora de contraste antes del OCR. **v1**
- Subida por correo electrónico a una dirección propia de la empresa. **v2**

### Extracción con Donut
- Modelo Donut preentrenado, ajustado con fine-tuning sobre un conjunto de facturas. **MVP**
- Campos extraídos: proveedor, NIF, número de factura, fecha, base imponible, IVA, importe total. **MVP**
- Puntuación de confianza por campo. **MVP**
- Comparación con un pipeline OCR clásico, según los objetivos de la solicitud. **MVP** (para la memoria)
- Mejora continua con las correcciones del usuario. **v2**

### Revisión humana
- Pantalla de revisión con la imagen y los campos extraídos, para corregir antes de guardar. **MVP**
- Marca de documentos pendientes de revisión. **MVP**

### Archivo
- Asociación automática del documento a un proveedor o cliente. **MVP**
- Búsqueda y filtros por proveedor, fecha, importe e importe de IVA. **MVP**
- Exportación de la lista de documentos a CSV. **v2**
- Vista de documentos de cada cliente o proveedor dentro de su ficha. **v1**

### Criterios de aceptación del bloque
- Precisión medida campo por campo sobre un conjunto de prueba que no se usa para entrenar.
- Tiempo medio de procesamiento por factura registrado.
- Cada documento queda con estado: pendiente, revisado o rechazado.

---

## Bloque 2: Verifactu

Facturación conforme al Reglamento Verifactu: registro de facturación, huella encadenada, código QR y validación contra los esquemas oficiales.

### Registro de facturación
- Generación del registro de alta con huella encadenada entre registros consecutivos de la misma serie y NIF emisor. **MVP**
- Firma y QR según la especificación. **MVP**
- Validación del XML contra los esquemas XSD publicados por la AEAT. **MVP**
- Bloqueo de modificación de registros ya emitidos. **MVP**

### Operativa
- Alta inicial, subsanación y anulación. **MVP**
- Alta tras rechazo previo. **MVP**
- Cola de envío con reintentos automáticos. **v1**
- Estado de cada envío: pendiente, aceptado, rechazado o con incidencia. **MVP**
- Consulta de registros presentados, en remisión voluntaria. **v1**

### Integración con la AEAT
- Envío al entorno de pruebas de preproducción, solo si la AEAT y el tutor lo aprueban por escrito. **MVP (condicionado)**
- Uso de certificado electrónico cualificado de la empresa, gestionado de forma segura. **v1**
- Conexión a producción. **Fuera del alcance del TFG**

### Cumplimiento y documentación
- Registro de decisiones de cumplimiento en `docs/decisiones.md`. **MVP**
- Borrador de declaración responsable del sistema, como anexo de la memoria. **MVP**
- Declaración responsable formal como productor, necesaria si el producto se comercializa. **v1 (requisito legal previo a la venta)**

### Criterios de aceptación del bloque
- Todos los XML generados validan contra los XSD oficiales.
- La huella de cada registro coincide con el cálculo de referencia en pruebas.
- Los casos de subsanación, anulación y rechazo tienen pruebas automáticas.
- Ningún registro emitido puede modificarse sin generar un nuevo registro.

---

## Bloque 3: Aplicación SAFI

Todo lo que rodea a clientes y facturas y hace que el producto funcione como SaaS.

### Clientes
- Ficha con datos fiscales, con validación de NIF o CIF. **MVP**
- Contactos múltiples y etiquetas. **MVP**
- Vista 360 del cliente: facturas, cobros pendientes, documentos archivados y notas. **v1**
- Historial de actividad por cliente. **v2**
- Portal del cliente para consultar y descargar sus facturas. **v2**
- Exportar y suprimir los datos de un cliente, por derechos RGPD. **MVP**

### Facturas y cobros
- Series y numeración personalizables. **MVP**
- Borradores, plantillas de PDF e IVA. **MVP**
- Abonos y facturas rectificativas. **MVP**
- Estados: emitida, pagada, vencida. **MVP**
- Registro manual de pagos. **MVP**
- Presupuestos y proformas que se convierten en factura. **v2**
- Facturas recurrentes. **v2**
- Recordatorios automáticos de cobro. **v2**

### Panel e informes
- Panel con facturado, cobrado y pendiente. **MVP**
- Informes por cliente y por periodo. **v1**
- Exportación para el asesor. **v2**
- Conciliación bancaria. **v2**

### Plataforma y SaaS
- Multiempresa con aislamiento de datos y pruebas que lo demuestren. **MVP**
- Roles de administrador y empleado, con permisos. **MVP**
- Registro de auditoría de acciones sobre clientes, facturas y documentos. **MVP**
- Alta de nuevas empresas (onboarding). **v1**
- Planes con límites de uso y facturación de la suscripción. **v2**
- API pública con documentación y webhooks. **v2**
- Copias de seguridad, monitorización y registro de errores. **MVP**
- Autenticación con doble factor. **v2**
- Idioma español como base. **MVP**

### Legal y seguridad
- Política de privacidad, términos de uso y tratamiento de datos como encargado. **v1**
- Cifrado de datos sensibles y de certificados en reposo. **MVP**
- Revisión básica de seguridad antes de la entrega. **MVP**

### Criterios de aceptación del bloque
- Ningún usuario de una empresa puede ver datos de otra. Probado con pruebas automáticas.
- Cada acción sobre una factura queda registrada en la auditoría.
- Un cliente puede exportarse y suprimirse completo sin afectar a las facturas ya emitidas, que se conservan por obligación legal.

---

## Relación entre bloques

- El **OCR** alimenta el archivo de documentos y se vincula a clientes y proveedores del bloque de aplicación.
- **Verifactu** se aplica a cada factura emitida desde el bloque de aplicación.
- La **aplicación** es el contenedor: autenticación, clientes, facturas y panel.
