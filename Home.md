# Pruebas Automáticas E2E para el Aplicativo Ghost

Este proyecto implementa pruebas de extremo a extremo (E2E) para el aplicativo Ghost, utilizando Cypress y Kraken-node. Estas herramientas permiten asegurar la calidad y estabilidad de la aplicación mediante la automatización de escenarios de prueba que simulan interacciones de usuarios reales

## Listado de funcionalidades a probar

| Código | Título | Descripción
|--|--|--
| [F01](F01) | Configurar opciones generales del sitio  | Permite personalizar los aspectos generales del sitio, como el título, la descripción, la zona horaria y el idioma, asegurando que se adapte a los requisitos específicos de cada región y usuario.
| [F02](F02) | Crear y gestionar Suscriptores | Facilita la adición y edición de suscriptores, permitiendo su registro y administración para acceder a contenido exclusivo y gestionar la base de datos de miembros. 
| [F03](F03) | Crear y gestionar Publicaciones (posts)  | Permite crear, editar, publicar y organizar publicaciones; incluye opciones avanzadas para gestionar su estado, visibilidad y formato en el sitio.  
| [F04](F04) | Crear y gestionar Páginas   | Facilita la creación, modificación, publicación y eliminación de páginas estáticas, con opciones de configuración de URL y visibilidad específicas.  
| [F05](F05) | Gestionar Etiquetas (tags) de contenido  | Permite organizar y agrupar el contenido mediante etiquetas (tags), mejorando la navegación y el descubrimiento de publicaciones relevantes en el sitio. 


# Resumen de Pros y Contras de Herramientas de pruebas automatizadas: Cypress vs Kraken

## Introducción
En este análisis se comparan dos herramientas de pruebas automatizadas: **Cypress** y **Kraken**, utilizadas en el proyecto actual.
Las dos herramientas ofrecen funcionalidades robustas para la automatización de pruebas end-to-end (E2E), pero presentan diferencias significativas
en cuanto a facilidad de uso, estabilidad y configuración.

## Cypress

### Pros
- **Sintaxis Clara**: Utiliza JavaScript, lo que facilita su adopción para desarrolladores familiarizados con este lenguaje.
- **Interfaz Interactiva**: Permite ver en tiempo real lo que se hace en el explorador, lo que mejora la experiencia de desarrollo.
- **Soporte para Video y Capturas**: Genera videos de las pruebas ejecutadas, lo que ayuda a diagnosticar fallos.

### Contras
- **Errores de Carga de Elementos**: Frecuentemente presenta errores debido a que los elementos de la página no se cargan a tiempo.
- **Configuración de Tiempos de Espera**: Requiere ajustes manuales de los tiempos de espera (`timeouts`), lo que puede generar inestabilidad en las pruebas.
- **Sesiones Inestables**: Problemas al manejar sesiones, especialmente en aplicaciones donde el estado de sesión es crítico.
- **Requiere Configuración Adicional**: La configuración inicial puede ser compleja, especialmente en entornos donde se requiere persistencia de sesión o configuración avanzada.
- **Revisión de errores**: La revisión de errores es compleja y no da mayor información sobre cómo encontrar o manejar los errores.

## Kraken

### Pros
- **Lenguaje natural**: La escritura de pruebas es muy cercana a un lenguaje natural, facilitando su comprensión y desarrollo.
- **Enfoque Multi-plataforma**: Permite realizar pruebas en aplicaciones web y móviles sin cambiar el código base.
- **Facilidad de Uso**: Requiere menos configuración inicial y es más sencillo definir pruebas complejas sin depender de múltiples parámetros.
- **Menor Cantidad de Errores de Carga**: Presenta menos problemas relacionados con la carga de elementos en comparación con Cypress.
- **Revisión de errores**: La revisión de errores es mucho más clarar mostrándo exactamente en donde se produce el error y ofreciendo información sobre cómo solucionarlo.

### Contras
- **Menor Flexibilidad en Opciones Avanzadas**: Ofrece menos configuraciones avanzadas comparado con Cypress.
- **Tiempo de Ejecución**: Puede ser más lento en pruebas extensas debido a la espera implícita para los elementos.

## Conclusión
Las dos herramientas tienen ventajas y desventajas dependiendo del contexto del proyecto. Cypress es una excelente opción para proyectos donde
la comunidad, la depuración en tiempo real y la integración continua son factores importantes. Sin embargo, puede tiende a producir fallos por 
tiempos de espera y manejo de sesiones.

Por otro lado, Kraken es una opción amigable y menos propensa a errores por tiempos de carga, con una sintaxis cercana a lenguaje hablado, lo que
lo hace una alternativa sólida para pruebas menos complejas o en equipos con menor experiencia técnica.

# Análisis de Herramientas de Pruebas de Regresión Visual: BackstopJS vs ResembleJS

## BackstopJS

**Pros:**
- **Fácil configuración:** Permite configuraciones rápidas con un archivo JSON o JS.
- **Integración completa:** Compatible con diversos navegadores a través de Puppeteer o Playwright.
- **Informes visuales detallados:** Genera reportes HTML con capturas de pantalla que muestran claramente las diferencias.
- **Automatización eficiente:** Funciona bien para pruebas integradas en pipelines CI/CD.
- **Comparación visual robusta:** Detecta cambios precisos, incluso en píxeles individuales.

**Contras:**
- **Pesado para cambios menores:** Al ser muy preciso, puede generar falsos positivos ante cambios menores (como ajustes de tipografía).
- **Requiere ajustes en entornos dinámicos:** Problemas al trabajar con aplicaciones que tienen contenido dinámico o animaciones frecuentes cómo ghost.
- **Dependencias:** Puede tener problemas con instalaciones en sistemas con configuraciones complejas o restricciones (e.g., WSL).

## ResembleJS

**Pros:**
- **Ligero y flexible:** Fácil de integrar en cualquier flujo de pruebas JavaScript, no depende de un entorno específico.
- **Configuración simplificada:** Menos sobrecarga de configuración en comparación con herramientas más complejas como BackstopJS.
- **Personalización del umbral de comparación:** Permite ajustar la sensibilidad para ignorar cambios menores o esperados.
- **Sin dependencias externas pesadas:** No requiere Puppeteer o Playwright, lo que lo hace más liviano.

**Contras:**
- **Informes básicos:** No genera reportes tan detallados ni visualmente atractivos como BackstopJS.
- **Menos automatización:** Carece de automatizaciones integradas para pruebas de regresión a gran escala.
- **Menor integración con CI/CD:** Requiere trabajo adicional para integrarse completamente en pipelines automatizados.
- **Análisis visual limitado:** Puede ser menos preciso en comparación visual en escenarios complejos o cambios de diseño significativos.

## Análisis de Uso en Ghost (Versiones 4.5 vs 5.96)

En nuestra experiencia con Ghost:
- **BackstopJS** permitió identificar diferencias más precisas entre versiones, pero requirió varios ajustes debido a los cambios dinámicos de la UI.
- **ResembleJS** fue más sencillo de configurar, pero se quedó corto en la detección de algunos cambios complejos que BackstopJS sí logró capturar.

En general, la elección depende del entorno y la complejidad de los cambios observados en las pruebas de regresión visual.

**Diferencias visuales:**
Se reportan 5 incidencias o issues visuales.
1. [Incidencia visual menú usuario](https://github.com/ronguito/MISW4103-PAS/issues/17)
2. [Incidencia visual Menú Izquierdo](https://github.com/ronguito/MISW4103-PAS/issues/16) 
3. [Incidencia visual Crear Post](https://github.com/ronguito/MISW4103-PAS/issues/15)
4. [Incidencia visual dashboard](https://github.com/ronguito/MISW4103-PAS/issues/14)
5. [Incidencia visual Login](https://github.com/ronguito/MISW4103-PAS/issues/13)
 




