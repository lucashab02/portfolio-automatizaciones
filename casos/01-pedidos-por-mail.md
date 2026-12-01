# Caso 1 — Procesamiento automático de pedidos por mail

## El problema

La empresa recibe por mail pedidos que le envían distintos proveedores. Cada proveedor usa su
propio formato: PDF, planilla Excel, texto en el cuerpo del mail o HTML. Además,
cada uno nombra a los productos y a los clientes a su manera, distinta de la que usa el ERP.

Cargar esos pedidos era trabajo manual: leer el mail, identificar cliente y productos, buscar cada
uno en el catálogo y tipearlo en el ERP.

## Mi rol

Desarrollé el sistema: la ingesta del correo, los extractores por proveedor, la extracción de
respaldo con IA, el agente que propone equivalencias, el motor de equivalencias, la interfaz de
revisión, las APIs y los tests. La integración con el ERP la hicimos en conjunto con otro integrante
del equipo: él definió los requerimientos y armó la interfaz dentro del ERP, y yo desarrollé las APIs que usa el ERP
para consultar, confirmar y rechazar pedidos.

## La solución

```mermaid
flowchart TD
    A[Casilla de correo] -->|cada 2 min| B[Lector del correo]
    B --> C{¿Qué proveedor<br/>lo envía?}
    C --> D[Extractor específico<br/>del proveedor]
    D -->|sin productos| E[Extracción con IA<br/>de respaldo]
    D --> F[Equivalencias<br/>productos y clientes]
    E --> F
    F --> G{¿Todo resuelto<br/>con certeza?}
    G -->|sí| H[Cola lista para el ERP]
    G -->|no| I[Agente IA propone<br/>equivalencias]
    I --> J[Operador revisa<br/>en la interfaz web]
    J -->|confirma| H
    J -->|aprende| F
    H --> K[ERP]
```

1. **Ingesta**: un proceso lee la casilla, identifica al proveedor por el remitente y registra cada
   mail procesado para no duplicarlo.
2. **Extracción**: un extractor por proveedor convierte su formato en un pedido estándar (cliente,
   productos, cantidades). Si no logra leerlo, un modelo de lenguaje extrae los datos y el pedido
   queda marcado como extraído por IA.
3. **Equivalencias**: un diccionario traduce los nombres del proveedor a productos y clientes
   internos. Una equivalencia solo se usa automáticamente cuando fue confirmada.
4. **Revisión**: lo que no tiene equivalencia pasa por un agente IA que propone candidatos,
   filtrando el catálogo por proveedor y los clientes por localidad. Un operador confirma o corrige
   desde una interfaz web, y lo confirmado se usa en los pedidos siguientes.
5. **Envío**: los pedidos completos se exponen al ERP por una API, que además le permite confirmar o
   rechazar cada uno.

## Decisiones destacadas

**Un extractor por proveedor, con la IA como respaldo.** Un parser específico es predecible, barato
y fácil de testear; la IA cubre los cambios de formato inesperados sin que el pedido se pierda.

**Probar con el mail tal como llega, no con una copia exportada.** Un mail exportado desde un
cliente de correo ya trae el texto procesado. El que llega por el servidor puede no tener texto
plano, o traer HTML sin saltos de línea. Los tests arman mensajes con la misma estructura que
recibe el servidor y verifican que el camino de solo HTML dé el mismo resultado.

**Un solo motor de equivalencias.** Productos, clientes y otros datos del pedido empezaron como
implementaciones separadas. Los unifiqué en un motor configurado por tipo: agregar uno nuevo es
declarar su tabla y su vista, sin escribir rutas ni SQL nuevos.

**Sugerencias del ERP, nunca confirmaciones.** Cuando el ERP propone una equivalencia, queda como
sugerencia hasta que un operador la aprueba. Así un error externo no se propaga a los pedidos.

## Resultado

| Indicador | Antes | Después |
|---|---|---|
| Tiempo promedio por pedido | 3 minutos | 30 segundos |
| Pedido grande (más de 40 líneas) | más de 15 minutos | 2 minutos |
| Pedidos enviados a corrección | — | 82 % menos |

**Cómo se midió.** El tiempo se midió antes de implementar el sistema y después, desde que el
operador abre el pedido hasta que lo imprime. Los errores, comparando la proporción de pedidos
enviados a corrección sobre el total de pedidos enviados, antes y después.

**Se eliminó un control manual.** Antes, cada pedido impreso viajaba junto con el pedido original
para que el personal de depósito comparara los dos al armarlo. Ese chequeo generaba mucha demora y
dejó de ser necesario.

**Donde más se notó: los pedidos grandes.** Los pedidos de grandes cadenas tienen más de 40 líneas
de producto y miles de unidades. Antes llevaban más de 10 minutos de carga y otros 5 de chequeo en
depósito. Ahora alcanza con 2 minutos para verificar que todo se haya extraído bien.

- Los pedidos de los proveedores integrados se procesan sin carga manual.
- El operador solo interviene cuando aparece un producto o cliente que el sistema no conoce, y cada
  confirmación evita esa misma revisión en los pedidos siguientes.
- Sumar un proveedor nuevo es escribir su extractor y registrarlo, sin tocar el resto del flujo.

## Qué aprendí

- **Probar con lo que llega de verdad.** Un mail exportado desde el cliente de correo no es igual al
  que entrega el servidor: este puede venir sin texto plano o con el HTML en una sola línea. Un test
  con la copia exportada puede pasar y el sistema fallar igual, así que testeo con la misma forma de
  mensaje que recibe el sistema.
- **Lo que no está documentado se rompe en silencio.** Un requisito que nadie escribió es fácil de
  olvidar al sumar un proveedor, y no siempre da un error visible. Aprendí a eliminar esos requisitos
  ocultos en el código y a documentar cada paso para agregar un proveedor.
- **Unificar cuando el patrón está probado.** Los distintos tipos de equivalencia tenían cada uno su
  propia implementación casi igual, y las diferencias entre ellas generaban errores. Esperé a que
  todos estuvieran en uso para ver qué compartían. Después las unifiqué
  en un motor configurado por tipo, y sumar un tipo nuevo ya no requiere escribir rutas ni SQL.
