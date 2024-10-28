## Consideraciones

* la entrega consta de la carpeta entrega N°3 y del archivo .txt llamado categorias-de-fuentes.txt
* Al abrir la carpeta en la terminal ahi se encuentra el proyecto y en lo que trabajamos fue en la aplicación busqueda_fuentes.
* puede que antes de ejecutar la aplicación sea necesario migrar el modelo de la base de datos y tener la base de datos postgreSQL o SQLite instaladas, esta ultima creo que viene por defecto si tienes instalado Python. Para migrar en modelo, en el caso de que este en Linux, se puede ejecutar un archivo "manage.bash". Para ello ejecute "bash manage.bash" en la terminal, si no funciona pruebe con los siguientes comandos: "python3 manage.py makemigrations" seguido de  "python3 manage.py migrate" o "python manage.py makemigrations" seguido de "python manage.py migrate". 
* para correr la aplicación debe ejecutar la instruccion "python manage.py runserver" o "python3 manage.py. runserver", si todo sale bien, deberia salir un link por la terminal con direccion a la pagina (localhost:8000).

