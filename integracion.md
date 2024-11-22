# Descripción de las estrategias usadas y su integración en los escenarios de pruebas
En las pruebas diseñadas, se implementan tres estrategias clave para generar y validar datos: datos a-priori, pool de datos (pseudo) aleatorio y escenario aleatorio. Estas estrategias se integran mediante un enfoque estructurado, representado en configuraciones JSON para garantizar la organización, la flexibilidad y la trazabilidad de las pruebas.

1. Datos a-priori
Esta estrategia utiliza un dato predefinido para representar casos comunes y esperados. Los datos son conocidos y estáticos, facilitando la validación de resultados esperados y la repetibilidad de las pruebas.

**Ejemplo en el JSON de configuración:**
<br>
`{<br>
    "description": "Configurar un título válido",<br>
    "strategy": "priori",<br>
    "data": "Introducción al SEO"<br>
}
`
Este JSON describe un escenario en el que el sistema valida un título usando un único dato predefinido.