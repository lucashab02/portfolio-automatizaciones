# Caso 2 — Lectura automática de facturas y remitos de compra

## El problema

Las facturas y remitos de compra llegan como PDF, escaneos o fotos de celular, cada proveedor con
su diseño. Había que transcribir a mano cada línea (producto, cantidad, precio) al ERP.

## Mi rol

Desarrollé el sistema: la ingesta por mail y por carga manual, el chequeo de calidad de imagen, la
extracción híbrida con QR y visión, el control de totales, las equivalencias, la interfaz web, las
APIs y los tests. La integración con el ERP la hicimos en conjunto con otro integrante del equipo: él
definió los requerimientos y armó la interfaz dentro del ERP, y yo desarrollé las APIs que usa el ERP para
consultar los documentos, marcarlos como cargados o rechazados y devolver equivalencias.

## La solución

```mermaid
flowchart TD
    A[Mail del proveedor] --> C
    B[Carga manual<br/>de un operador] --> C
    C[Chequeo de calidad<br/>de imagen] --> D{¿Tiene QR<br/>legible?}
    D -->|sí| E[Cabecera desde el QR]
    D -->|sí| F[Visión: solo las líneas]
    D -->|no| G[Visión: cabecera y líneas]
    E --> H{¿Total del QR =<br/>suma de líneas?}
    F --> H
    G --> I[Control de confianza]
    H -->|sí| J[Equivalencias]
    H -->|no| K[Cola de revisión]
    I --> J
    I -->|dudoso| K
    J --> L[ERP consulta y confirma]
```

1. **Ingesta**: por mail, desde una casilla propia y una lista de remitentes permitidos, o por carga
   manual desde una interfaz web. Los duplicados se detectan por hash del archivo.
2. **Calidad**: antes de llamar al modelo se mide resolución y nitidez, sin IA, para pedir una mejor
   captura cuando hace falta.
3. **Extracción híbrida**: si el documento tiene el QR del comprobante, la cabecera (emisor, fecha, número,
   total) sale de ahí y el modelo de visión lee solo las líneas de producto. Sin QR, el modelo lee
   todo.
4. **Control**: el total del QR se compara con la suma de las líneas leídas por el modelo. Si no
   coincide, el documento va a revisión en lugar de enviarse.
5. **Equivalencias e integración**: los productos se traducen al catálogo interno y el ERP consulta
   los documentos listos, los marca como cargados o rechazados y puede devolver equivalencias.

## Decisiones destacadas

**Modelo de visión en lugar de OCR clásico.** El OCR tradicional pierde la alineación de las
columnas de una tabla, justo lo que importa en una factura. Los servicios de Document AI evaluados
no reconocían el QR de los comprobantes locales y sumaban otro proveedor. El modelo de visión generaliza bien entre
formatos sin un parser por proveedor.

**No pedirle a la IA lo que se puede leer de forma exacta.** El QR no se le muestra al modelo. Así
el total del QR funciona como validación independiente y no como un número que el modelo copia.

**El riesgo de un error silencioso.** Un dígito mal leído no se detecta si nadie revisa. Por eso el
envío automático tiene una excepción explícita: cualquier diferencia de totales o baja confianza
manda el documento a revisión.

**Clasificar sin pedírselo al usuario.** En los mails no hay un operador que diga si es factura o
remito: si hay QR es factura; si no, se usa la clasificación del modelo, y ante la duda se elige la
opción más conservadora.

**Reprocesar sin cambiar la identidad.** Si la extracción falló por un problema externo, el
documento se vuelve a procesar sobre el mismo registro, porque su identificador ya puede estar en el
ERP. Si el reproceso falla, no pisa datos que estaban bien.

## Resultado

- Probado con facturas y remitos reales de distintos proveedores, en PDF y en fotos.
- Una factura con QR legible se carga sin transcribir nada; las que no cierran por totales van a
  revisión en lugar de entrar con errores.
- Los proveedores nuevos no necesitan un parser propio: el mismo flujo lee formatos distintos.

## Qué aprendí

- **Usar la IA solo donde no hay otra opción.** Si un dato se puede leer de forma exacta, como el QR,
  no se lo pido al modelo. Eso reduce errores y costo, y deja un dato independiente para controlar
  lo que el modelo lee.
- **Diseñar para el error que nadie ve.** Un número mal leído no genera una excepción: entra como
  dato válido. Por eso el sistema compara totales y manda a revisión lo que no cierra, en vez de
  confiar en que el modelo acierte.
- **Validar antes de construir.** Antes de definir la arquitectura probé el modelo con documentos
  reales de distinta calidad. Esa prueba mostró qué partes eran confiables y dónde hacía falta un
  control.
