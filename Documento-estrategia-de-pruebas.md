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
| 011 |Datos del usuario|E01-Pseudo  Modificar locación del perfil|Pseudo |
| 012 |Datos del usuario|E02-Pseudo  Modificar  website del perfil|Pseudo |
| 013 |Datos del usuario|E03-Pseudo  Modificar  user-facebook  del perfil|Pseudo |
| 014 |Datos del usuario|E04-Pseudo  Modificar user-twitter  del perfil|Pseudo |
| 015 |Datos del usuario|E05-Pseudo  Invitar a un usuario|Pseudo |
| 016 |Datos General settings|E06-Pseudo  Modificar datos generales metadatos|Pseudo |
| 017 |Datos General settings|E07-Pseudo  Modificar datos generales Titulo facebook|Pseudo |
| 018 |Datos General settings|E08-Pseudo  Modificar datos generales Descripción facebook|Pseudo |
| 019 |Datos General settings|E09-Pseudo  Modificar datos generales Titulo twitter|Pseudo |
| 020 |Datos General settings|E010-Pseudo  Modificar datos generales Descripción twitter|Pseudo |
| 021 |Datos del usuario|E01-Faker Modificar locación del perfil|Faker |
| 022 |Datos del usuario|E02-Faker Modificar  website del perfil|Faker |
| 023 |Datos del usuario|E03-Faker Modificar  user-facebook  del perfil|Faker |
| 024 |Datos del usuario|E04-Faker Modificar user-twitter  del perfil|Faker |
| 025 |Datos del usuario|E05-Faker Invitar a un usuario|Faker |
| 026 |Datos General settings|E06-Faker Modificar datos generales metadatos|Faker |
| 027 |Datos General settings|E07-Faker Modificar datos generales Titulo facebook|Faker |
| 028 |Datos General settings|E08-Faker Modificar datos generales Descripción facebook|Faker |
| 029 |Datos General settings|E09-Faker Modificar datos generales Titulo twitter|Faker |
| 030 |Datos General settings|E010-Faker Modificar datos generales Descripción twitter|Faker |
| 031 |Editar Tag|E01-Editar tag con descripcion con mas caracteres 501|Faker |
| 032 |Editar Tag|E02-Editar tag con descripcion con igual caracteres 501|Faker |
| 033 |Editar Tag|E03-Editar tag con descripcion con menos caracteres 501|Faker |
| 034 |Editar Tag|E04-Editar tag con nombre con mas caracteres 192|Faker |
| 035 |Editar Tag|E05-Editar tag con nombre con igual caracteres 191|Faker |
| 036 |Editar Tag|E06-Editar tag con nombre con menos caracteres 190|Faker |
| 037 |Editar Tag|E07-Editar tag con nombre sin caracteres 0|Faker |
| 038 |Editar Tag|E08-Editar tag con slug con mas caracteres 192|Faker |
| 039 |Editar Tag|E09-Editar tag con slug con igual caracteres 191|Faker |
| 040 |Editar Tag|E10-Editar tag con slug con menos caracteres 190|Faker |
| 041 |Editar Tag|E11-Editar tag con color con menos caracteres 6|Pseudo|
| 042 |Editar Tag|E12-Editar tag con color con 0 caracteres|Pseudo|
| 043 |Editar Tag|E13-Editar tag con color con caracteres invalidos|Pseudo|
| 044 |Editar Tag|E14-Editar tag con color con caracteres correctos|Pseudo|
| 045 |Editar Tag|E15-Editar tag con color con color no existente|Pseudo|
| 046 |Editar Tag Interno|E16-Editar tag interno con color con menos caracteres 6|Pseudo|
| 047 |Editar Tag Interno|E17-Editar tag interno con color con 0 caracteres|Pseudo|
| 048 |Editar Tag Interno|E18-Editar tag interno con color con caracteres invalidos|Pseudo|
| 049 |Editar Tag Interno|E19-Editar tag interno con color con caracteres correctos|Pseudo|
| 050 |Editar Tag Interno|E20-Editar tag interno con color con color no existente|Pseudo|
| 051 |Editar Tag Interno|E21-Editar tag interno con descripcion con mas caracteres 501|A-Priori|
| 052 |Editar Tag Interno|E22-Editar tag interno con descripcion con igual caracteres 501|A-Priori|
| 053 |Editar Tag Interno|E23-Editar tag interno con descripcion con menos caracteres 501|A-Priori|
| 054 |Editar Tag Interno|E24-Editar tag interno con nombre con mas caracteres 192|A-Priori|
| 055 |Editar Tag Interno|E25-Editar tag interno con nombre con igual caracteres 191|A-Priori|
| 056 |Editar Tag Interno|E26-Editar tag interno con nombre con menos caracteres 190|A-Priori|
| 057 |Editar Tag Interno|E27-Editar tag interno con nombre sin caracteres 0|A-Priori|
| 058 |Editar Tag Interno|E28-Editar tag interno con slug con mas caracteres 192|A-Priori|
| 059 |Editar Tag Interno|E29-Editar tag interno con slug con igual caracteres 191|A-Priori|
| 060 |Editar Tag Interno|E30-Editar tag interno con slug con menos caracteres 190|A-Priori|
| 061 | Gestion de Posts | E01-Crear nuevo post y agregar titulo valido | A-Priori |
| 062 | Gestion de Posts | E05-Crear nuevo post y agregar titulo que ya existe | A-Priori |
| 063 | Gestion de Posts | E06-Crear nuevo post y agregar titulo < 255 caracteres | A-Priori |
| 064 | Gestion de Posts |  E07-Crear nuevo post y agregar titulo = 255 caracteres | A-Priori |
| 065 | Gestion de Posts | E08-Crear nuevo post y agregar titulo > 255 caracteres | A-Priori |
| 066 | Gestion de Posts |  E09-Editar titulo > 255 caracteres y publicar | A-Priori |
| 067 | Gestion de Posts |  E13-Agregar tag nueva > 191 caracteres | A-Priori |
| 068 | Gestion de Posts | E15-Agregar tag nueva = 191 caracteres | A-Priori |
| 069 | Gestion de Posts | E18-Agregar tag de prueba | A-Priori |
| 070 | Gestion de Posts |  E19-Agregar tag que ya existe | A-Priori |
| 071 | Gestion de Posts |  E20-Agregar excerpt > 300 caracteres | A-Priori |
| 072 | Gestion de Posts |  E21-Agregar excerpt = 300 caracteres | A-Priori |
| 073 | Gestion de Posts |  E25-Agregar metatitle > 70 caracteres | A-Priori |
| 074 | Gestion de Posts |  E26-Agregar metatitle = 70 caracteres | A-Priori |
| 075 | Gestion de Posts |  E14-Agregar tag nueva < 191 caracteres | Pseudo    |
| 076 | Gestion de Posts | E22-Agregar excerpt < 300 caracteres |     Pseudo   |
| 077 | Gestion de Posts | E03-Crear nuevo post y agregar titulo con caracteres especiales|  Faker         |
| 078 | Gestion de Posts | E04-Crear nuevo post y agregar titulo solo con numeros |       Faker  |
| 079 | Gestion de Posts | E10-Editar titulo < 255 caracteres y publicar |       Faker  |
| 080 | Gestion de Posts | E11-Editar titulo y validar slug de Post |       Faker  |
| 081 | Gestion de Posts | E12-Validar slug de Post |       Faker  |
| 082 | Gestion de Posts | E16-Agregar tag solo numeros |       Faker  |
| 083 | Gestion de Posts | E17-Agregar tag con caracteres especiales |       Faker  |
| 084 | Gestion de Posts | E23-Agregar excerpt solo numeros |       Faker  |
| 085 | Gestion de Posts | E24-Agregar excerpt con caracteres especiales |       Faker  |
| 086 | Gestion de Posts | E27-Agregar metatitle < 70 caracteres|       Faker  |
| 087 | Gestion de Posts | E28-Agregar metatitle solo numeros |       Faker  |
| 088 | Gestion de Posts | E29-Agregar metatitle con caracteres especiales |       Faker  |
| 089 | Gestion de Posts | E02-Crear nuevo post y agregar titulo vacio |       |
| 090 | Login | E01-Ingresar credenciales incorrectas |       Faker  |
|077|Pages|E01 - Crear nuevo page con titulo valido| a-priori |
|078|Pages|E02 - Crear nuevo page con unicamente espacios| a-priori |
|079|Pages|E03 - Crear nuevo page con numeros en el titulo| a-priori |
|080|Pages|E04 - Crear nuevo page con símbolos| a-priori |
|081|Pages|E05 - Eliminar page valido existente| a-priori |
|082|Pages|E06 - Publicar page valido existente| a-priori |
|083|Pages|E07 - Crear nuevo page sin titulo| a-priori |
|084|Pages|E08 - Insertar tags con texto| pseudo-aleatorias |
|085|Pages|E09 - Insertar tags con y sin texto| pseudo-aleatorias |
|086|Pages|E10 - Insertar tags con alfanuméricos| pseudo-aleatorias |
|087|Pages|E11 - Insertar tags con numeros positivos| pseudo-aleatorias |
|088|Pages|E12 - Crear Page con titulo aleatorio| aleatorias (faker) |
|089|Pages|E13 - Crear Page con una sola letra aleatoria| aleatorias (faker) |
|090|Pages|E14 - Crear Page con un solo numero aleatorio| aleatorias (faker) |
|091|Pages|E15 - Crear Page con dos numeros aleatorios| aleatorias (faker) |
|092|Pages|E16 - Crear Page con una serie aleatoria de numeros| aleatorias (faker) |
|093|Pages|E17 - Crear Page con direcciones aleatorias| aleatorias (faker) |
|094|Pages|E18 - Crear Page con titulo largo aleatorio| aleatorias (faker) |
|095|Pages|E19 - Crear tag con palabra aleatoria| aleatorias (faker) |
|096|Pages|E20 - Crear tag con letra aleatoria| aleatorias (faker) |
|097|Pages|E21 - Crear tag con numero aleatorio| aleatorias (faker) |
|098|Pages|E22 - Crear tag con numeros aleatorios| aleatorias (faker) |
|099|Pages|E23 - Crear tag con una serie aleatoria de numeros| aleatorias (faker) |
|100|Pages|E24 - Editar URL con una palabra aleatoria| aleatorias (faker) |
|101|Pages|E25 - Editar URL con letra aleatoria| aleatorias (faker) |
|102|Pages|E26 - Editar URL con numero aleatorio| aleatorias (faker) |
|103|Pages|E27 - Editar URL con numeros aleatorios| aleatorias (faker) |
|104|Pages|E28 - Editar URL con una serie aleatoria de numeros| aleatorias (faker) |
|105|Pages|E29 - Editar Excerpt con una palabra aleatoria| aleatorias (faker) |
|106|Pages|E30 - Editar Excerpt con letra aleatoria| aleatorias (faker) |
|107|Pages|E31 - Editar Excerpt con numero aleatorio| aleatorias (faker) |
|108|Pages|E32 - Editar Excerpt con numeros aleatorios| aleatorias (faker) |
|109|Pages|E33 - Editar Excerpt con una serie aleatoria de numeros| aleatorias (faker) |
