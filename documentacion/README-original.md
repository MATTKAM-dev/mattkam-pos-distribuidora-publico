> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM POS Distribuidora

Sistema comercial en desarrollo para una distribuidora de bebidas. Proyecto independiente de MATTKAM APS (Atención Primaria en Salud).

## Estado del proyecto

Este repositorio reúne el contexto del nuevo producto y el código del POS de eventos 2.0.1 como base de referencia. **No constituye todavía una versión terminada del sistema para la distribuidora ni una certificación de aptitud para producción.**

- `base-pos-2.0.1/`: aplicación de referencia en JavaScript, HTML y CSS, con Electron y SQLite local; cuentas, catálogo, consumos, pagos, inventario, recibos, reportes y mecanismos de respaldo.
- `contexto/CONTEXTO-MATTKAM-POS-DISTRIBUIDORA.md`: alcance propuesto, módulos, requisitos de integridad y plan de transferencia.
- `contexto/`: instrucciones e informe histórico de la base. Sus conclusiones pertenecen a esa etapa y no sustituyen una nueva auditoría.

## Objetivo de la distribuidora

Integrar ventas de mostrador y pedidos mayoristas, clientes y cartera, inventario por presentaciones, compras y proveedores, caja, envases retornables, despachos, reportes y permisos. La facturación electrónica es un módulo pendiente de definición e implementación: los recibos de la base no son facturas electrónicas DIAN.

El detalle de estos módulos es una hoja de ruta, no una lista de capacidades ya implementadas.

## Ejecutar la base de referencia

Con Node.js y npm instalados, desde una copia de desarrollo:

[El bloque técnico se conserva únicamente en el repositorio privado.]

Para generar los paquetes de Windows:

[El bloque técnico se conserva únicamente en el repositorio privado.]

No apuntar las pruebas a datos operativos. Esta copia usa una carpeta separada: `%APPDATA%/MATTKAM-POS-Referencia`, con copias en `backups`. El empaquetado sigue siendo histórico: no distribuir instaladores sin revisar su identidad y probarlos.

## Validación y seguridad

Se incluyen scripts de pruebas en `base-pos-2.0.1/desktop/`, pero su presencia no implica que todos los flujos hayan sido verificados. Antes de un despliegue comercial deben comprobarse cancelaciones y confirmaciones, consistencia de guardado, recuperación ante fallos, restauración de copias, inventario y numeración. Las pruebas gráficas completas y la resistencia ante interrupciones requieren validación en el entorno objetivo.

No se incluyen bases de datos operativas, respaldos de clientes, credenciales, dependencias instaladas ni ejecutables. Las fotografías se sustituyen por un gráfico genérico; consultar avisos de terceros (referencia del proyecto original) y riesgos conocidos (referencia del proyecto original).

## Desarrollo asistido por IA y auditoría humana

Proyecto dirigido y auditado por su responsable, desarrollado con apoyo de inteligencia artificial. La IA apoya el análisis, las propuestas técnicas, el código, la documentación y la preparación de pruebas. La persona responsable define requisitos y prioridades, toma decisiones y revisa y audita los resultados antes de aceptarlos. Este proceso no equivale a una auditoría externa ni a una garantía de ausencia de errores.

## Siguiente etapa

Auditar la base, acordar el MVP y definir el modelo de datos y las transacciones antes de ampliar la implementación. Consultar el documento de contexto para el plan detallado.

## Licencia

No se concede una licencia de distribución o reutilización mediante esta publicación. El paquete de referencia declara `UNLICENSED`.

## Capturas de interfaz

Vistas de referencia del estado de revisión; no implican que la app esté desplegada en producción.

[Captura omitida en esta copia documental.]

[Captura omitida en esta copia documental.]

