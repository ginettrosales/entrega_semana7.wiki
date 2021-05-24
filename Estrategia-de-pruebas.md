# Pruebas E2E con generación de datos
Para la generación de pruebas se usaron las siguientes estrategias:

Pool de datos a-priori<br>
Pool de datos (pseudo) aleatorio dinámico.<br>
escenario aleatorio (faker).<br>

Escenario aleatorio.
Para esto se tuvieron en cuenta parte de los escenarios construidos con kraken y cypress.

**Pool de datos a-priori**
Para esta estrategia se utilizaron los escenarios de pruebas de extremo-a-extremo de cypress. Los datos se generaron previamente definiendo un esquema en [Mockaroo](https://mockaroo.com/)  y posteriormente previsualizando los datos en formato JSON para los registros.

El contenido de la previsualización en formato JSON es la data que se suministra durante la ejecución de la prueba. Para leer estos datos desde los escenarios de cypress.