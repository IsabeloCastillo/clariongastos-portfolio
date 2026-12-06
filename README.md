# ClarionGastos

**Control económico, gestión documental y trazabilidad**

Software de escritorio desarrollado por **ClarionSoft · Isabelo Castillo Sánchez**.

[English version](README.en.md) · [ClarionSoft](https://clarionsoft.es) · [Informe PDF de ejemplo](docs/informe_corporativo.pdf)

`Python 3.13` · `PySide6 / Qt 6` · `SQLite` · `PyInstaller` · `GitHub Actions`

![Panel principal de ClarionGastos con cinco perfiles ficticios, saldo global y entregas pendientes](assets/screenshots/inicio.png)

> Demostración con datos íntegramente ficticios y elementos de identidad adaptados para la presentación pública. Versión 1.1.0, canal de desarrollo. Las imágenes proceden de la aplicación ejecutada desde sus fuentes en Windows.

## El problema que resuelve

La gestión individualizada de fondos exige conocer cuánto dinero se ha recibido, entregado, gastado, devuelto o justificado, y conservar la documentación asociada. ClarionGastos centraliza estas tareas en una aplicación local, sin necesidad de un servidor externo para su funcionamiento actual.

El proyecto se originó en una necesidad profesional real de gestión económica. Su diseño combina una interfaz de escritorio, reglas de negocio, persistencia local y procedimientos de protección y recuperación de datos.

## Funcionalidades

- Gestión individualizada de fichas, archivo y recuperación de personas.
- Registro de ingresos, entregas, compras directas, devoluciones y reembolsos a familiares.
- Consulta de saldos, historial y anulación controlada con motivo.
- Justificación de entregas y seguimiento de importes pendientes.
- Asociación y visualización de justificantes PDF, JPEG y PNG.
- Informes económicos por persona y periodo, con exportación PDF paginada.
- Copias de seguridad manuales y automáticas, verificación, recuperación y migración controlada de datos.

## Demostración del producto

| Indicador | Datos de ejemplo |
|---|---:|
| Personas ficticias | 5 |
| Movimientos económicos | 25 |
| Justificaciones | 5 |
| Ingresos | 1.550,00 € |
| Saldo global | 1.025,00 € |
| Importe pendiente de justificar o devolver | 50,00 € |

### Movimientos e historial

![Historial económico individual con saldo de 225 euros](assets/screenshots/movimientos_historial.png)

### Informes económicos

![Consulta anual con resumen económico y operaciones](assets/screenshots/informes_historial.png)

[Ver informe de demostración en PDF (2 páginas)](docs/informe_corporativo.pdf).

### Gestión de personas y documentación

| Fichas individuales | Justificación de entregas |
|---|---|
| [![Personas ficticias](assets/screenshots/pacientes.png)](assets/screenshots/pacientes.png) | [![Justificaciones](assets/screenshots/justificaciones.png)](assets/screenshots/justificaciones.png) |

| Visor de documentos | Copias y protección de datos |
|---|---|
| [![Justificante ficticio](assets/screenshots/adjunto.png)](assets/screenshots/adjunto.png) | [![Ajustes y copias](assets/screenshots/ajustes_copias.png)](assets/screenshots/ajustes_copias.png) |

## Ingeniería y arquitectura

| Área | Tecnología o enfoque |
|---|---|
| Lenguaje | Python 3.13 |
| Interfaz | PySide6 / Qt 6 |
| Persistencia | SQLite |
| Informes y visor | Qt / QPainter / QtPdf |
| Empaquetado | PyInstaller y PKG macOS |
| Desarrollo y calidad | Git, pruebas automatizadas, GitHub Actions |

La aplicación separa la interfaz, las reglas de negocio, la persistencia y los servicios de protección de datos. El almacenamiento es local; no se presenta como una solución de sincronización, cifrado integral o certificación de cumplimiento normativo.

## Calidad y estado

La versión 1.0.0 fue entregada para uso profesional. La actualización 1.1.0 dispone de un candidato macOS Apple Silicon ARM64 construido y validado con limitaciones documentadas. La actualización en el equipo real del cliente sigue pendiente de confirmación. El PKG no dispone de firma Developer ID ni notarización de Apple.

La demostración pública no es una distribución del instalador. Los resultados ilustran el funcionamiento con datos ficticios; no sustituyen una validación de producción.

Más información: [Arquitectura](docs/arquitectura.md) · [Funcionalidades](docs/funcionalidades.md) · [Calidad y limitaciones](docs/calidad.md) · [Caso práctico](docs/caso-de-uso.md).

## Sobre ClarionSoft

Desarrollo de software a medida, aplicaciones de escritorio, automatización de procesos y herramientas de gestión. ClarionGastos muestra el trabajo de análisis de necesidades, implementación, pruebas, empaquetado y documentación realizado en un proyecto de aplicación real.

**Desarrollador:** Isabelo Castillo Sánchez  
**Web y contacto:** [clarionsoft.es](https://clarionsoft.es)

Para consultas profesionales o adaptaciones, contactar a través de la web. Las condiciones de licencia, distribución y soporte del producto se definirán según el proyecto.

## Propiedad intelectual

Este repositorio es un portfolio informativo. No contiene código fuente del producto, bases de datos, instaladores ni documentación interna. El software se mantiene privado. Véase [COPYRIGHT.md](COPYRIGHT.md).
