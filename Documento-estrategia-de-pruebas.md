# Pruebas E2E con Cypress

En esta actividad se crearon los datos de la siguiente manera:

- Para el pool de datos a-priori se creo un archivo _JSON_ manuelamente dentro de la carpeta `fixture/a-priori`
- Para el pool de datos pseudo aleatorio se creo un arhivo con la herramienta [Makaroo](https://www.mockaroo.com/) el archivo _JSON_ se encuentra dentro de `fixture/pseudo`
- Para los datos aleatorio se utilizó la libreria [Faker.js](https://github.com/marak/Faker.js/) 
 
Los escenarios seleccionados para las pruebas con Cypress pertenecen a las funcionalidades de Ghost descritas a continuación:

| Nº  | Funcionalidad |Escenario | Tipo de Escenario | 
| --- |  --- |  --- |  --- |
| 001 |Datos del usuario|E01-A-Priori Modificar locación del perfil|A-Priori|
| 002 |Datos del usuario|E02-A-Priori Modificar  website del perfil|A-Priori|
| 003 |Datos del usuario|E03-A-Priori Modificar  user-facebook  del perfil|A-Priori|
| 004 |Datos del usuario|E04-A-Priori Modificar user-twitter  del perfil|A-Priori|
| 005 |Datos del usuario|E05-A-Priori Invitar a un usuario|A-Priori|
| 006 |Datos General settings|E06-A-Priori Modificar datos generales metadatos|A-Priori|
| 007 |Datos General settings|E07-A-Priori Modificar datos generales Titulo facebook|A-Priori|
| 008 |Datos General settings|E08-A-Priori Modificar datos generales Descripción facebook|A-Priori|
| 009 |Datos General settings|E09-A-Priori Modificar datos generales Titulo twitter|A-Priori|
| 010 |Datos General settings|E010-A-Priori Modificar datos generales Descripción twitter|A-Priori|