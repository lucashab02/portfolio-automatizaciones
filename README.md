# Automatización de procesos operativos

Casos de estudio de dos sistemas que desarrollé para una **distribuidora mayorista**: procesan
documentos que llegan de proveedores (pedidos, facturas y remitos) y los dejan listos para el ERP de
la empresa, sin carga manual.

> Los nombres de empresas, proveedores, clientes y productos, los volúmenes y el código original
> son confidenciales y no aparecen acá. Los ejemplos son inventados y los diagramas muestran la
> arquitectura, no la implementación.

## Casos

| # | Caso | Problema que resuelve | Tecnologías |
|---|---|---|---|
| 1 | [Pedidos por mail](casos/01-pedidos-por-mail.md) | Cada proveedor manda sus pedidos en un formato distinto y se cargaban a mano | Python, Flask, PostgreSQL, Docker, API de Claude |
| 2 | [Facturas y remitos de compra](casos/02-facturas-y-remitos.md) | Las facturas y remitos (PDF, escaneo o foto) se transcribían a mano al ERP | Python, Claude Vision, lectura de QR, PostgreSQL, React |

**Resultado del caso 1:** el tiempo promedio por pedido bajó de 3 minutos a 30 segundos; en los
pedidos grandes, de más de 15 minutos a 2. Los pedidos enviados a corrección bajaron un 82 %.

## Lo que tienen en común

- **Ingesta automática**: un proceso que lee una casilla de correo y no procesa dos veces el mismo mail.
- **Equivalencias**: traducen el nombre que usa cada proveedor al producto o cliente interno, y
  aprenden de lo que confirma un operador.
- **Humano en el circuito**: lo que el sistema no puede resolver con certeza va a una cola de
  revisión en vez de enviarse con errores.
- **IA donde hace falta**: lo determinístico se resuelve con código; el modelo se usa solo para lo
  que no tiene otra solución.

## Mi rol

Desarrollé los dos sistemas: la ingesta de mails, los extractores, la extracción con IA, el motor de
equivalencias, las interfaces de revisión para operadores, la base de datos, las APIs y los tests.

La integración con el ERP la hicimos en conjunto con otro integrante del equipo: él definió los
requerimientos y armó la interfaz dentro del ERP, y yo desarrollé todas las APIs que la conectan.

Trabajé con un asistente de código con IA (Claude Code) para implementar y revisar, y tomé las
decisiones de diseño que se describen en cada caso.

## Stack

Python 3.11 · Flask · Gunicorn · PostgreSQL + Alembic · Docker / Docker Compose · CI/CD con
pipelines · API de Anthropic (Claude, Claude Vision) · React + TypeScript + Tailwind · pytest