# Calidad, validación y estado del producto

[Volver al portfolio](../README.md)

## Evidencias de desarrollo

La documentación interna registra 287 pruebas históricas superadas en Windows y 83 de 83 pruebas dirigidas en macOS, acumuladas en distintas ejecuciones. No son resultados de una única batería ni una certificación integral del instalador.

Se documentaron construcción ARM64, verificación estructural y SHA-256 del instalador, instalación de versiones 1.0.0 y 1.1.0 en runners macOS, conservación de datos ficticios, migración mediante las fuentes del candidato y arranque sobre datos migrados. También se realizaron comprobaciones de persistencia, reembolsos, copias, recuperación e informes PDF.

Las validaciones combinaron pruebas de fuentes y pruebas del binario instalado. Dos fases de integración quedaron incompletas: una por limitaciones de accesibilidad y otra por una comparación de texto de PDF. El diagnóstico aislado posterior identificó una ligadura tipográfica Unicode; se corrigió la prueba, no el exportador. No se repitió íntegramente la fase corregida y el PDF exacto de la ejecución fallida no se conservó.

## Demostración pública

La sesión de demostración ejecutada desde las fuentes en Windows utilizó una ubicación de datos separada. Se observó la migración a SQLite v5, el reinicio y la persistencia de la actualización. La automatización local posterior comunicó cinco personas ficticias, 25 movimientos, cinco justificaciones, saldo global de 1.025 €, `integrity_check: ok` y ausencia de incidencias en `foreign_key_check`. Los resultados de la base proceden del informe de ejecución; el PDF y las capturas se revisaron de forma independiente para el portfolio.

El [PDF de ejemplo](informe_corporativo.pdf) contiene 30 operaciones, distribuidas en dos páginas, y refleja el mismo saldo y pendiente de justificar que las capturas.

## Estado y limitaciones conocidas

- La versión 1.0.0 se entregó para uso profesional. El candidato 1.1.0 es apto con limitaciones para actualización controlada; la instalación real del cliente no está confirmada.
- La interacción gráfica completa y el cierre normal del binario instalado no quedaron integralmente verificados en runners macOS.
- No se ha comprobado directamente el nuevo instalador en la versión exacta de macOS del cliente.
- El PKG del candidato no está firmado con Developer ID ni notarizado por Apple. El canal del candidato es desarrollo.
- En Windows se observó un falso positivo en la detección de procesos al arrancar desde un entorno virtual con la ruta del script. Se comprobó una alternativa de arranque para la demostración, sin modificar las fuentes originales. La corrección definitiva está pendiente.
- Algunas tablas requieren desplazamiento. La base ficticia interna conserva adjuntos de ensayos anteriores; no se distribuye con este portfolio.

## Límites de la presentación pública

Este repositorio no proporciona un instalador, un servicio de producción, una certificación de seguridad ni una garantía de cumplimiento regulatorio. El material es demostrativo y no contiene bases de datos, registros internos de auditoría ni evidencias privadas de QA.
