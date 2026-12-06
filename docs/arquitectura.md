# Arquitectura general

[Volver al portfolio](../README.md)

ClarionGastos es una aplicación de escritorio con persistencia local. Este documento describe su diseño a alto nivel, sin revelar el esquema interno ni el código fuente.

```mermaid
flowchart TD
  U[Interfaz de escritorio: PySide6 y Qt] --> N[Reglas de negocio]
  N --> D[(SQLite local)]
  N --> A[Gestión de documentos adjuntos]
  N --> R[Informes económicos y PDF]
  D --> B[Copias, verificación y recuperación]
  A --> B
  D --> M[Migración controlada de datos]
```

El diagrama es conceptual, no una representación de dependencias de módulos.

| Área | Responsabilidad |
|---|---|
| Interfaz | Navegación, formularios, tablas, consultas y visualización de documentos |
| Reglas de negocio | Movimientos, saldos, devoluciones vinculadas, justificaciones y anulaciones |
| Persistencia | Datos estructurados, relaciones y registros de auditoría |
| Documentos | Asociación de fotografías y justificantes a los registros correspondientes |
| Informes | Consultas por persona y periodo, resumen e historial, exportación paginada |
| Protección | Copias completas, rotación, verificación, recuperación y actualización de estructura |

## Decisiones de diseño

- Python y PySide6 permiten una interfaz de escritorio con componentes Qt.
- SQLite permite almacenar datos estructurados localmente sin un servidor de base de datos dedicado.
- Las operaciones económicas y las justificaciones tienen efectos distintos sobre el saldo; la trazabilidad evita contabilizar dos veces un gasto justificado.
- Las actualizaciones de estructura incorporan una copia previa y controles de conservación de información.
- Git y GitHub Actions permiten conservar referencias de desarrollo y automatizar la construcción y parte de la validación.

## Alcance actual

El candidato de instalación documentado corresponde a macOS ARM64. Las capturas públicas proceden de una ejecución desde fuentes en Windows. No se afirma disponibilidad de un instalador Windows equivalente, sincronización entre dispositivos, cifrado integral ni certificación de seguridad. Las capacidades de copia y recuperación no sustituyen las políticas de seguridad y custodia de cada organización.
