# Caso práctico: control individualizado de fondos

[Volver al portfolio](../README.md)

## Necesidad original

ClarionGastos surgió de una necesidad profesional real: organizar los fondos de distintas personas, registrar entregas y gastos, conservar justificantes y consultar saldos. Se desarrolló una aplicación a medida con almacenamiento local. La identidad del cliente no se divulga.

## Demostración con datos simulados

El siguiente caso no reproduce datos del cliente ni cuantifica un ahorro real de tiempo o dinero. Ilustra el funcionamiento de la aplicación.

| Persona ficticia | Saldo final | Pendiente de justificar o devolver |
|---|---:|---:|
| Demo 01 | 225,00 € | 30,00 € |
| Demo 02 | 200,00 € | 0,00 € |
| Demo 03 | 315,00 € | 0,00 € |
| Demo 04 | 135,00 € | 0,00 € |
| Demo 05 | 150,00 € | 20,00 € |
| **Total** | **1.025,00 €** | **50,00 €** |

### Ejemplo individual: Persona Demo 01

Recibe 350 €, dispone de una entrega de 80 €, una compra directa de 60 €, una devolución de 20 € y un reembolso familiar de 5 €. Su saldo final es 225 €.

De los 80 € entregados, 30 € se justifican mediante un documento ficticio y 20 € se devuelven. Quedan 30 € pendientes. La justificación no reduce otra vez el saldo.

![Registro de justificaciones](../assets/screenshots/justificaciones.png)

### Resultado global del escenario

Ingresos de 1.550 €, entregas de 320 €, compras directas de 260 €, devoluciones de 80 € y reembolsos de 25 €: saldo final de 1.025 €. De las entregas, 190 € están justificados y 50 € siguen pendientes tras las devoluciones.

[Consultar el informe de ejemplo completo](informe_corporativo.pdf).

## Valor funcional

El escenario ilustra la centralización de información, la distinción entre saldo y pendiente de justificar, la vinculación documental y la posibilidad de consultar y exportar el historial. No se dispone de métricas verificadas de impacto comercial, satisfacción o ahorro operativo. El proyecto demuestra capacidades de desarrollo a medida, no un resultado cuantificado del cliente.
