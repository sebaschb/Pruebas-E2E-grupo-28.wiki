# Pool de datos a-priori
En el contexto de las pruebas automatizadas, una estrategia comúnmente utilizada es el uso de un pool de datos a-priori. Esta estrategia implica almacenar los datos necesarios para las pruebas en un archivo o configuración específica, de manera que puedan ser accedidos y utilizados durante la ejecución de los tests.

En el caso de las herramientas de pruebas Cypress y Kraken, se aplicaron estrategias similares utilizando archivos de configuración específicos para almacenar los datos de prueba.

## Cypress
En Cypress, se utilizó el archivo cypress.config.json para organizar y almacenar los datos utilizados en los tests. Este archivo permite definir estructuras de datos que contienen información como usuarios, contraseñas, títulos, contenidos, etc., necesarios para las pruebas. Estos datos se agruparon en secciones para los diferentes elementos de interés, como post, page y tag.

Dentro de los steps de los tests, se configuró la importación de los datos almacenados en el archivo cypress.config.json al inicio de cada step correspondiente. De esta manera, los datos pueden ser fácilmente accedidos y utilizados durante la ejecución de las pruebas, lo que proporciona flexibilidad y reutilización de datos en diferentes escenarios de prueba.

## Kraken
En el caso de Kraken, se utilizó el archivo properties.json para configurar la conexión con el feature correspondiente. Este archivo contiene la información necesaria para la ejecución de las pruebas, incluyendo datos como nombres de usuario, contraseñas, títulos, contenidos, etc.

Desde cada feature en Kraken, se realizó la llamada a los datos necesarios mediante la configuración del archivo properties.json. Estos datos son luego utilizados en los steps de la prueba, permitiendo acceder y utilizar la información específica del feature en ejecución. Esto facilita la automatización de las pruebas al tener acceso a los datos necesarios de manera centralizada.

En resumen, tanto en Cypress como en Kraken se emplearon archivos de configuración específicos para almacenar y acceder a los datos de prueba. Esta estrategia de pool de datos a-priori ofrece beneficios como la reutilización de datos, mayor flexibilidad y centralización de la información, lo que contribuye a la eficiencia y mantenibilidad de las pruebas automatizadas.

# Escenario aleatorio
Esta estrategia consiste en generar datos aleatorios en tiempo real para las pruebas, los cuales se utilizan durante la ejecución de los tests. Estos datos se generan sin un criterio específico, lo que significa que en algunos casos los datos generados pueden ser inválidos y hacer que la prueba falle. En tales situaciones, se registra el error en el registro de incidencias.

En las herramientas de pruebas Cypress y Kraken, se utilizó la librería Faker para generar los datos. Para esta estrategia, se generó una cadena de texto aleatoria sin especificar ningún parámetro para su generación, asegurando que fuera completamente aleatoria.

En resumen, tanto para Cypress como para Kraken, la generación de datos aleatorios permite explorar diferentes combinaciones y escenarios que podrían no ser evidentes al utilizar datos estáticos o predefinidos. Esto ayuda a aumentar la cobertura de las pruebas y a descubrir posibles casos límite o situaciones inesperadas en el sistema bajo prueba.

# Pseudo Aleatorio
A medida que se ejecuta la prueba, se generan los datos de forma aleatoria, con base en plantillas con funciones predefinidas o haciendo uso de librerías locales o servicios de generación en línea. En este caso se uso Faker.js.

## Cypress
En cypres se utilizo la generación de datos de titulo, nombre, parafo, color, etc.. basandose en el respectivo tipo de cado que se solicitaba en la interfaz de ghost, siendo así un dato aleatorio pero controlado por tipos. Se manejaron los datos desde las clases de steps.

## Kraken
Para kraken se realizo de la misma manera que en cypress sin embargo se trabajo directamente desde los feature.