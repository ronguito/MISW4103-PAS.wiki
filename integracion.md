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

### Integración de las estrategias en los escenarios de pruebas
El uso de configuraciones en formato JSON permite integrar estas estrategias de manera estructurada, asegurando que cada escenario de prueba esté claramente definido y documentado. A continuación, se detalla cómo se distribuyen las estrategias en los diferentes escenarios:

**Pruebas con datos válidos:**

Se utilizan datos del pool de datos a-priori para verificar funcionalidad básica.
Se introducen datos del pool pseudo aleatorio dinámico para simular entradas válidas pero variables.

**Pruebas con datos inválidos:**

Los datos generados en escenarios aleatorios evalúan la resistencia del sistema frente a entradas peligrosas.
Los datos predefinidos del pool de datos a-priori aseguran que se validen casos conocidos de entradas inválidas.

### Ventajas del enfoque basado en JSON
El uso de configuraciones JSON permite:

**Claridad y estructura:** Cada escenario está definido con una descripción, estrategia y datos asociados.<br>
**Escalabilidad:** Es fácil añadir nuevos casos de prueba sin afectar la organización existente.<br>
**Automatización:** Herramientas como Faker pueden integrarse para generar datos dinámicos directamente desde los JSON.

Ejemplo de un conjunto de configuraciones JSON
```
[
    {
        "description": "Configurar un título válido",
        "strategy": "priori",
        "data": "Introducción al SEO"
    },
    {
        "description": "Configurar un título válido",
        "strategy": "pool",
        "data": ["Mi tiene nueva","Mi primera tienda","La tienda del futuro"]
    },
    {
        "description": "Configurar un título inválido",
        "strategy": "random",
        "data": "company.buzzNoun"
    }
]
```
Estas configuraciones especifican cómo se implementan y ejecutan los escenarios de prueba, vinculando de manera clara cada estrategia con los datos necesarios para la validación del sistema. Además, se integran dentro de un marco de pruebas previamente definido, el cual se encarga de cargar los escenarios y ejecutarlos automáticamente, respetando las particularidades y requisitos establecidos en cada caso.