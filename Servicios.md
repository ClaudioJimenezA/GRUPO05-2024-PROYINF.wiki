## Django Forms API

### Uso

* En el formulario HTML de la vista entrada_texto, se utilizó un formulario simple que envía datos al backend mediante un método POST. Aunque no se usaron formularios generados con django.forms, se aplicaron las validaciones de Django en el servidor para procesar los datos enviados por los usuarios.

### Propósito
* Validar entradas del usuario.
* Procesar datos enviados desde el front.

## 2. Django Views API

### Uso

* Se implementaron vistas de tipo función para gestionar las interacciones entre el usuario y el backend. Estas vistas incluyeron la lógica para:
* Renderizar las plantillas (entrada_texto.html, resultados.html).
*  Manejar el procesamiento del texto enviado desde el formulario.
* Generar y retornar los archivos LaTeX y PDF.

### Vistas utilizadas

*  entrada_texto: Punto de partida de la aplicación, mostrando el formulario.
*  procesar_texto: Maneja los datos enviados por el formulario y genera los archivos LaTeX y PDF.
*  resultados: Muestra el contenido procesado y los enlaces de descarga.

## 3. Django Templating Engine API

### Uso
* Se utilizó para generar las páginas HTML dinámicamente desde el backend.
* Variables pasadas desde las vistas (titulo, fecha, contenido, etc.) fueron renderizadas en las plantillas mediante sintaxis de Django
* Archivos estáticos (CSS, Bootstrap) fueron cargados con {% load static %} y rutas definidas en settings.py.
## 4. Django Static Files API

### Uso
* Para servir archivos estáticos como hojas de estilo (CSS) y scripts (JavaScript) en las vistas HTML.
## 5. Django Media Files API

### Uso
* Manejo de archivos multimedia generados dinámicamente (como LaTeX y PDF).
## 6. Django URL Dispatcher API

### Uso

* Para definir y enrutar las URLs de la aplicación:
* entrada_texto/: Página de ingreso de texto.
*  procesar_texto/: Procesa los datos enviados.
*  resultados/: Muestra el resultado del procesamiento.
## 7. Django CSRF API

### Uso
* Implementada mediante el middleware predeterminado de Django para proteger los formularios en el frontend. Esto evita ataques de falsificación de solicitudes en el procesamiento de formularios.