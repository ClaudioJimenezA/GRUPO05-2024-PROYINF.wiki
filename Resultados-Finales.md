## Aspectos que lograron ser trabajado

* Una aplicación con una interfaz relativamente facil de navegar y sencilla
* Un sistema para resumir noticias y texto para la elaboración de boletines
* Un sistema de clasificacion e ingreso de fuentes de información
* Un aplicacion para la clasificación de PDFs para que sea mas fácil buscar y descargarlos.

Historia de usuario

Criterio de éxitos

### HistoriaS de usuario
* 1) Como miembro de la UPP, yo quiero filtrar las fuentes de información en base a uno de los ejes temáticos (cambio climático,alimentación sostenible y recursos hídricos) de VIGIFIA, para así consultar las fuentes mas relevantes para nuestros usuarios finales

* 3) Como profesional agrícola, quiero poder acceder a boletines y panoramas de la plataforma VIGIFIA, filtrados por la ubicación geográfica,eje temático,fecha,etc; para obtener información relevante a mi área de trabajo y tomar decisiones informadas.

### Criterios de éxito

* 1) Dado un miembro de la UPP, cuando ingrese una entrada de texto e indique ciertos filtros para una búsqueda en el sistema, entonces el sistema debe mostrar las fuentes y que cumple con esos criterios de búsqueda y la ubicación (paginas web o archivos) de estas si es que existen.
* 3) dado un profesional agrícola usuario de la página VIGIFIA, cuando este busque algún boletín y/o panorama según algún criterio como la ubicación geográfica,eje temático, fecha,etc,entonces deben aparecer en la pagina solo aquellos archivos que cumplen que los criterios de búsqueda del usuario
## Trazabilidad

* La aplicación plantillas, que se encarga de resumir el texto de noticias y para la elaboración de boletines se relaciona con la historia de usuario Nº2, relacionada con los bibliotecologos/as 
* La aplicacion gestor_pdfs, se encarga de clasificar los PDFs en etiquetas para que sea mas facil de buscar para los usuarios externos a FIA, por lo que se asocia la historia de usuario Nº3
* Por ultimo, la aplicación buscador_fuentes, que se encarga de almacenar fuentes y clasificarlas con etiquetas, permite identificar las fuentes mas relevantes segun los ejes tematicos de FIA que son la Alimentacion Sostenible, los Recursos Hidricos y el Cambio Climatico. Esta aplicación se asocia a la historia de usuario Nº1 sobre los miembros de la Unidad de Programas y Proyectos
### Objetivos proyecto

* generar una aplicación que sean capaz de indicar que fuentes son las de mayor interés,siguiendo patrones de mercado, antes de elaborar los boletines e informes.
* automatizar el proceso de generación de boletines y panoramas en base a plantillas generadas por el usuario.
* Integrar nuestra solución a la infraestructura del portal web de nuestro cliente por medio de un servidor, un balanceador de carga y una base de datos

### Criterios de éxito objetivos

*  Reducir los tiempos de generación de boletines y panoramas de FIA a un mes en vez de 3 meses.
* Entregar una plataforma o aplicación web estable que cumpla con los requerimientos de nuestro usuario.
* Que nuestra solución sea capaz de generar un informe o panorama en base al contenido de una fuente y que cumpla con un formato basado en plantillas según el tipo de documento que generemos.

