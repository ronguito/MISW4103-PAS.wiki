# Descripción de las estrategias usadas y su integración en los escenarios de pruebas
En las pruebas diseñadas, se implementan tres estrategias clave para generar y validar datos: datos a-priori, pool de datos (pseudo) aleatorio y escenario aleatorio. Estas estrategias se integran mediante un enfoque estructurado, representado en configuraciones JSON para garantizar la organización, la flexibilidad y la trazabilidad de las pruebas.

**1. Datos a-priori**
Esta estrategia utiliza un dato predefinido para representar casos comunes y esperados. Los datos son conocidos y estáticos, facilitando la validación de resultados esperados y la repetibilidad de las pruebas.

Ejemplo en el JSON de configuración:
```
{
    "description": "Configurar un título válido",
    "strategy": "priori",
    "data": "Introducción al SEO"
}
```

**2. Pool de datos (pseudo) aleatorio dinámico**
En esta estrategia, se carga un pool de datos predefinidos de los cuales de seleciona uno al azar, lo que permite introducir diversidad y variabilidad en las pruebas. Los datos simulan entradas reales que cumplen con las reglas del sistema, evaluando su robustez frente a entradas inesperadas pero válidas.

Ejemplo en el JSON de configuración:
```
{
    "description": "Configurar un título válido",
    "strategy": "pool",
    "data": ["tienda virtual","mi blog personal","cafe bohemia"]
}
```

**3. Escenario aleatorio**
Esta estrategia genera datos completamente aleatorios basandose en la libreria faker para generar los datos, estos escenarios evalúan la capacidad del sistema para manejar entradas no previstas y garantizar su seguridad.

Ejemplo en el JSON de configuración:
```
{
    "description": "Configurar un título inválido",
    "strategy": "random",
    "data": "string.alphanumeric"
}
```