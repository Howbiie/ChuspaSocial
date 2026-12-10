# Checklist ejecutable de muro social, comentarios, reacciones y perfiles

## 1. Objetivo y alcance

Verificar manualmente el funcionamiento de las funcionalidades sociales de ChuspaSocial en Moodle 4.5 LTS, considerando escenarios válidos, inválidos y de borde.

### Pantallas incluidas

| Pantalla | Ruta |
| --- | --- |
| Muro general | `/local/chuspasocial/index.php` |
| Muro de curso | `/local/chuspasocial/course.php?id=<ID_CURSO>` |
| Perfil social | `/local/chuspasocial/profile.php?id=<ID_USUARIO>` |
| Seguidores | `/local/chuspasocial/profile.php?id=<ID_USUARIO>&list=followers` |
| Seguidos | `/local/chuspasocial/profile.php?id=<ID_USUARIO>&list=following` |
| Filtrado por etiqueta | `/local/chuspasocial/tag.php?tag=<ETIQUETA>` |
| Notificaciones | `/message/output/popup/notifications.php` |

Se incluyen publicaciones de texto e imágenes, hashtags, etiquetas, comentarios, reacciones, seguimiento de usuarios, notificaciones sociales y renderizado con el tema Boost.

Se excluyen Marketplace, moderación, reportes de contenido, anuncios oficiales, notificaciones de calificaciones, entrega de correo electrónico, pruebas de carga y auditorías de seguridad.

### Referencias técnicas revisadas

- `src/index.php`
- `src/course.php`
- `src/profile.php`
- `src/tag.php`
- `src/templates/wall.mustache`
- `src/templates/post.mustache`
- `src/templates/comments.mustache`
- `src/templates/listing.mustache`
- `src/classes/form/post_form.php`
- `src/classes/external/post_exporter.php`
- `src/classes/local/post_service.php`
- `src/classes/local/tag_service.php`
- `src/classes/local/comment_service.php`
- `src/classes/local/reaction_service.php`
- `src/classes/local/follow_service.php`
- `src/amd/src/`
- `src/db/access.php`
- `src/db/services.php`
- `src/db/messages.php`
- `src/tests/behat/`
- `tests/casos/funcionales/`

La plantilla `listing.mustache` fue revisada, pero sus funcionalidades corresponden al Marketplace y quedan fuera de este checklist.

Commit base revisado: `ab2b5ebcaa185556125773628ed5110fe9963bd5`.

## 2. Entorno y precondiciones

### Entorno requerido

- Moodle 4.5 LTS instalado localmente.
- PHP 8.1, 8.2 o 8.3.
- MariaDB o PostgreSQL compatible con Moodle 4.5.
- Servidor web Apache o equivalente.
- Repositorio actualizado desde la rama `dev`.
- Plugin enlazado desde `src/` hacia `moodle/local/chuspasocial`.
- Plugin instalado y sin actualizaciones pendientes.
- Tema Boost activo.
- Modo desarrollador habilitado o módulos AMD compilados y disponibles.
- Cachés de Moodle purgadas después de actualizar el plugin.
- Navegador Chrome, Firefox o Edge actualizado.
- Herramientas de desarrollo del navegador disponibles.
- Notificaciones web habilitadas para nuevos seguidores y comentarios.
- Longitud máxima de publicación configurada en 2000 caracteres.
- Máximo de imágenes por publicación configurado en 4.
- Instancia local destinada exclusivamente a pruebas.

URL base de referencia: `http://localhost/moodle`.

Adaptar la URL base a la instalación del ejecutor sin modificar las rutas del plugin.

### Usuarios y cursos

| Usuario | Nombre | Rol | Matrícula |
| --- | --- | --- | --- |
| Administrador existente | Administrador | Administrador | No requerida |
| soc1367_docente | Docente Social | Profesor editor | SOC1367-A y SOC1367-B |
| soc1367_a | Estudiante Alfa | Estudiante | SOC1367-A |
| soc1367_b | Estudiante Beta | Estudiante | SOC1367-B |
| guest | Invitado | Invitado | Ninguna |

Crear los siguientes cursos mediante la administración de Moodle:

| Nombre completo | Nombre corto |
| --- | --- |
| Curso Social A | SOC1367-A |
| Curso Social B | SOC1367-B |

Mantener matrículas activas y los permisos predeterminados del plugin. No matricular a Alfa en el curso B ni a Beta en el curso A.

Registrar los identificadores reales de los usuarios y cursos obtenidos mediante las pantallas de Moodle.

Utilizar sesiones independientes del navegador para evitar mezclar las cuentas.

### Datos de prueba

Preparar cinco imágenes PNG válidas de 320 x 240 píxeles, inferiores a 100 KB cada una:

- `soc1367-01.png`
- `soc1367-02.png`
- `soc1367-03.png`
- `soc1367-04.png`
- `soc1367-05.png`

Las imágenes deben contener colores o números diferentes para facilitar su identificación.

Preparar también `soc1367-invalido.txt` con el contenido `Archivo de prueba no admitido`.

Para generar textos de longitud exacta en PowerShell:

    Set-Clipboard -Value ('A' * 2000)

    Set-Clipboard -Value ('B' * 2001)

Pegar el texto generado directamente en el editor de publicación.

Utilizar los siguientes identificadores de contenido:

- Publicación general: `SOC1367 General Alfa`.
- Publicación del curso A: `SOC1367 Curso A`.
- Publicación del curso B: `SOC1367 Curso B`.
- Publicación para comentarios: `SOC1367 Comentarios Beta`.
- Publicación para reacciones: `SOC1367 Reacciones Beta`.
- Etiqueta principal: `soc1367literatura`.
- Etiqueta secundaria: `soc1367ciencia`.
- Etiqueta compartida entre cursos: `soc1367cursos`.
- Etiqueta inexistente: `soc1367inexistente`.

Crear los datos mediante la interfaz del plugin cuando sean requeridos por los casos. No insertar registros directamente en la base de datos para sustituir operaciones que fallen.

Antes de iniciar, comprobar que no existen publicaciones, comentarios, etiquetas o relaciones de seguimiento de una ejecución anterior con estos identificadores.

### Reglas de ejecución

- Ejecutar los casos en orden ascendente.
- Registrar el sistema operativo, versiones de Moodle, PHP, base de datos, navegador y plugin, fecha y SHA completo del commit probado.
- Utilizar las etiquetas visibles equivalentes al idioma configurado en Moodle.
- Conservar las publicaciones necesarias para los casos posteriores.
- Capturar evidencias reales de cada resultado mediante imágenes, consola o respuestas HTTP.
- No incluir contraseñas, cookies, tokens de sesión ni información personal en las evidencias.
- Marcar Pasa cuando se cumplan todos los resultados esperados.
- Marcar Falla cuando una funcionalidad disponible no cumpla el resultado esperado.
- Marcar Bloqueado cuando una precondición o dependencia impida ejecutar el caso.
- Si falta un control requerido por el caso, documentar su ausencia como fallo de la funcionalidad correspondiente. Marcar como bloqueados los casos dependientes que no puedan ejecutarse.
- No modificar el código para conseguir que una prueba pase.
- Crear un issue de bug por cada fallo confirmado y registrar su número sin utilizar palabras de cierre automático.
- La ejecución corresponde a una persona distinta del autor de este checklist y debe realizarse después de su merge en `dev`.

## 3. Casos de prueba

### SOC-CHK-SOC-01 - Acceso al muro general

**Tipo:** Válido.

**Escenario:** Acceso al muro mediante una cuenta autenticada.

**Entrada:** Usuario `soc1367_a`; ruta `index.php`.

**Pasos:**

1. Iniciar sesión como Estudiante Alfa.
2. Localizar ChuspaSocial en la navegación de Moodle.
3. Abrir el enlace.
4. Comprobar la URL y el contenido de la pantalla.

**Resultado esperado:** Se abre el muro general de ChuspaSocial y se muestran las publicaciones disponibles o el mensaje de muro vacío. No se presentan excepciones PHP ni errores que impidan utilizar la pantalla.

### SOC-CHK-SOC-02 - Acceso como invitado

**Tipo:** Inválido.

**Escenario:** Intento de acceso al muro sin una cuenta autenticada con permisos.

**Entrada:** Usuario invitado; ruta `index.php`.

**Pasos:**

1. Cerrar la sesión anterior.
2. Ingresar como invitado.
3. Comprobar si existe el enlace ChuspaSocial.
4. Introducir directamente la URL del muro general.

**Resultado esperado:** El enlace social no aparece en la navegación del invitado. El acceso directo es rechazado o redirigido al inicio de sesión, sin mostrar publicaciones ni formularios sociales.

### SOC-CHK-SOC-03 - Publicación de texto

**Tipo:** Válido.

**Escenario:** Creación de una publicación general de texto.

**Entrada:** `SOC1367 General Alfa`.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir el muro general.
3. Escribir el texto indicado en el editor.
4. Pulsar Publicar.
5. Recargar la página.

**Resultado esperado:** La publicación aparece una sola vez, con el texto indicado, el nombre de Alfa y su fecha de publicación. Permanece visible después de recargar.

### SOC-CHK-SOC-04 - Publicación vacía

**Tipo:** Inválido.

**Escenario:** Envío del formulario sin contenido.

**Entrada:** Cadena vacía, sin imágenes ni etiquetas.

**Pasos:**

1. Abrir el muro general como Alfa.
2. Dejar vacío el editor.
3. Intentar publicar.
4. Recargar el muro y comprobar las publicaciones.

**Resultado esperado:** El formulario rechaza el envío e indica que el contenido es obligatorio. No se crea una publicación vacía.

### SOC-CHK-SOC-05 - Publicación de espacios

**Tipo:** Inválido.

**Escenario:** Envío de contenido compuesto únicamente por espacios.

**Entrada:** Cinco espacios ASCII.

**Pasos:**

1. Abrir el formulario de publicación como Alfa.
2. Introducir exactamente cinco espacios.
3. Pulsar Publicar.
4. Comprobar el resultado.

**Resultado esperado:** El contenido se considera vacío y no se crea una publicación.

### SOC-CHK-SOC-06 - Longitud mínima de publicación

**Tipo:** Borde.

**Escenario:** Publicación con un único carácter visible.

**Entrada:** `A`.

**Pasos:**

1. Abrir el muro general como Alfa.
2. Introducir el carácter indicado.
3. Pulsar Publicar.
4. Recargar la página.

**Resultado esperado:** La publicación se acepta y muestra exactamente el carácter A como contenido.

### SOC-CHK-SOC-07 - Longitud máxima permitida

**Tipo:** Borde.

**Escenario:** Publicación con exactamente 2000 caracteres.

**Entrada:** Carácter A repetido 2000 veces.

**Pasos:**

1. Generar el texto mediante el comando indicado en las precondiciones.
2. Pegar el contenido en el editor como Alfa.
3. Pulsar Publicar.
4. Localizar la publicación.
5. Recargar y comprobar la longitud del contenido visible.

**Resultado esperado:** Se acepta la publicación y se conservan los 2000 caracteres sin truncamiento.

### SOC-CHK-SOC-08 - Superar la longitud máxima

**Tipo:** Inválido.

**Escenario:** Publicación que excede el límite de contenido.

**Entrada:** Carácter B repetido 2001 veces.

**Pasos:**

1. Generar el texto de 2001 caracteres.
2. Pegar el contenido en el editor como Alfa.
3. Intentar publicar.
4. Comprobar el mensaje de validación y el muro.

**Resultado esperado:** El formulario rechaza el contenido superior a 2000 caracteres. No se crea una publicación con el texto inválido.

### SOC-CHK-SOC-09 - Publicación con una imagen

**Tipo:** Válido.

**Escenario:** Publicación de texto acompañada de una imagen PNG.

**Entrada:** Texto `SOC1367 Imagen individual`; archivo `soc1367-01.png`.

**Pasos:**

1. Abrir el muro general como Alfa.
2. Introducir el texto.
3. Adjuntar la imagen mediante el selector de archivos.
4. Pulsar Publicar.
5. Recargar la página.
6. Comprobar la imagen y su solicitud en la pestaña Red del navegador.

**Resultado esperado:** Se muestra el texto y una imagen correspondiente al archivo seleccionado. La imagen permanece disponible después de recargar y su solicitud HTTP finaliza correctamente.

### SOC-CHK-SOC-10 - Máximo de imágenes permitido

**Tipo:** Borde.

**Escenario:** Publicación con cuatro imágenes válidas.

**Entrada:** Texto `SOC1367 Cuatro imagenes`; archivos `soc1367-01.png` a `soc1367-04.png`.

**Pasos:**

1. Abrir el formulario como Alfa.
2. Introducir el texto.
3. Adjuntar las cuatro imágenes.
4. Pulsar Publicar.
5. Recargar y contar las imágenes de la publicación.

**Resultado esperado:** Se acepta la publicación y aparecen las cuatro imágenes seleccionadas, sin duplicados ni archivos faltantes.

### SOC-CHK-SOC-11 - Exceso de imágenes

**Tipo:** Inválido.

**Escenario:** Intento de adjuntar más imágenes de las permitidas.

**Entrada:** Texto `SOC1367 Cinco imagenes`; archivos `soc1367-01.png` a `soc1367-05.png`.

**Pasos:**

1. Abrir el formulario como Alfa.
2. Introducir el texto.
3. Adjuntar cuatro imágenes.
4. Intentar adjuntar la quinta.
5. Comprobar el comportamiento del selector.
6. Cancelar el formulario después de verificar la restricción.

**Resultado esperado:** El selector o la validación impide superar cuatro imágenes. No se permite crear una publicación con cinco imágenes.

### SOC-CHK-SOC-12 - Formato de archivo no admitido

**Tipo:** Inválido.

**Escenario:** Intento de adjuntar un archivo de texto como imagen.

**Entrada:** Texto `SOC1367 Archivo invalido`; archivo `soc1367-invalido.txt`.

**Pasos:**

1. Abrir el formulario como Alfa.
2. Introducir el texto.
3. Intentar adjuntar el archivo TXT.
4. Comprobar la respuesta del selector.
5. Cancelar el formulario.

**Resultado esperado:** El archivo TXT es rechazado por no corresponder a los formatos de imagen admitidos. No queda disponible como imagen de la publicación.

### SOC-CHK-SOC-13 - Publicación en curso propio

**Tipo:** Válido.

**Escenario:** Publicación en el muro de un curso con matrícula activa.

**Entrada:** Alfa; curso SOC1367-A; texto `SOC1367 Curso A`.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir el curso SOC1367-A.
3. Acceder a su muro social mediante el enlace disponible o la ruta `course.php?id=<ID_CURSO_A>`.
4. Introducir el texto.
5. Pulsar Publicar.
6. Recargar el muro del curso.

**Resultado esperado:** La publicación aparece en el muro del curso A, asociada al autor correcto y permanece disponible después de recargar.

### SOC-CHK-SOC-14 - Acceso a curso ajeno

**Tipo:** Inválido.

**Escenario:** Acceso directo al muro de un curso sin matrícula.

**Entrada:** Alfa; ruta `course.php?id=<ID_CURSO_B>`.

**Pasos:**

1. Mantener la sesión de Alfa.
2. Introducir directamente la URL del muro del curso B.
3. Comprobar la respuesta de Moodle.

**Resultado esperado:** El acceso es rechazado por falta de matrícula activa. No se muestran publicaciones ni formularios del curso B.

### SOC-CHK-SOC-15 - Visibilidad entre cursos

**Tipo:** Válido.

**Escenario:** Aislamiento de publicaciones pertenecientes a cursos diferentes.

**Entrada:** Alfa en curso A; Beta en curso B; Docente Social en ambos cursos.

**Pasos:**

1. Conservar la publicación del curso A creada en el caso 13.
2. Iniciar sesión como Beta.
3. Crear `SOC1367 Curso B` en el muro del curso B.
4. Comprobar que Beta puede visualizar su publicación.
5. Abrir el muro general y el perfil social de Alfa como Beta.
6. Comprobar que la publicación privada del curso A no aparece.
7. Repetir la comprobación con Alfa respecto a la publicación del curso B.
8. Iniciar sesión como Docente Social y abrir ambos muros de curso.

**Resultado esperado:** Cada estudiante visualiza las publicaciones de su curso, pero no las del curso ajeno. El docente matriculado en ambos cursos puede visualizar las publicaciones de ambos muros.

### SOC-CHK-SOC-16 - Publicación con hashtag y etiqueta

**Tipo:** Válido.

**Escenario:** Registro de una etiqueta mediante el formulario de publicación.

**Entrada:** Texto `SOC1367 Literatura #soc1367literatura`; etiqueta `soc1367literatura`.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir el muro general.
3. Introducir el texto indicado.
4. Registrar la etiqueta `soc1367literatura` en el campo de etiquetas.
5. Confirmar la selección de la etiqueta.
6. Pulsar Publicar.
7. Recargar la página.

**Resultado esperado:** La publicación conserva el texto con hashtag y muestra una etiqueta seleccionable que enlaza con el filtrado correspondiente.

La prueba utiliza explícitamente el campo de etiquetas y no presupone extracción automática de hashtags desde el contenido.

### SOC-CHK-SOC-17 - Filtrado por etiqueta existente

**Tipo:** Válido.

**Escenario:** Filtrado de publicaciones mediante una etiqueta registrada.

**Entrada:** `soc1367literatura` y `soc1367ciencia`.

**Pasos:**

1. Conservar la publicación creada en el caso 16.
2. Crear una segunda publicación con texto `SOC1367 Ciencia` y etiqueta `soc1367ciencia`.
3. Comprobar que ambas publicaciones aparecen en el muro.
4. Pulsar el enlace de la etiqueta `soc1367literatura`.
5. Comprobar la URL y las publicaciones mostradas.

**Resultado esperado:** Se abre `tag.php` con la etiqueta seleccionada. Aparece la publicación de literatura y no aparece la publicación identificada únicamente con la etiqueta de ciencia.

### SOC-CHK-SOC-18 - Etiqueta inexistente

**Tipo:** Borde.

**Escenario:** Consulta de una etiqueta sin publicaciones asociadas.

**Entrada:** `tag.php?tag=soc1367inexistente`.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir directamente la ruta indicada.
3. Comprobar el contenido de la pantalla.

**Resultado esperado:** Se muestra un resultado vacío o el mensaje equivalente de ausencia de publicaciones. No se muestran publicaciones de otras etiquetas ni excepciones inesperadas.

### SOC-CHK-SOC-19 - Aislamiento de etiquetas entre cursos

**Tipo:** Válido.

**Escenario:** Filtrado de una etiqueta compartida por publicaciones de cursos diferentes.

**Entrada:** Etiqueta `soc1367cursos`.

**Pasos:**

1. Como Alfa, publicar `SOC1367 Etiqueta Curso A` en el curso A con la etiqueta indicada.
2. Como Beta, publicar `SOC1367 Etiqueta Curso B` en el curso B con la misma etiqueta.
3. Como Alfa, abrir `tag.php?tag=soc1367cursos`.
4. Comprobar las publicaciones mostradas.
5. Repetir la consulta como Beta.
6. Repetir la consulta como Docente Social.

**Resultado esperado:** Alfa visualiza la publicación del curso A y no la del B. Beta visualiza la publicación del curso B y no la del A. El docente matriculado en ambos cursos visualiza las dos publicaciones.

### SOC-CHK-SOC-20 - Creación de comentario

**Tipo:** Válido.

**Escenario:** Comentario sobre una publicación general de otro usuario.

**Entrada:** Publicación `SOC1367 Comentarios Beta`; comentario `SOC1367 Buen aporte`.

**Pasos:**

1. Como Beta, crear la publicación general indicada.
2. Iniciar sesión como Alfa.
3. Localizar la publicación.
4. Escribir el comentario en el campo correspondiente.
5. Presionar Enter.
6. Comprobar el resultado sin recargar.
7. Recargar la página.

**Resultado esperado:** El comentario aparece una sola vez, con el autor Alfa y su fecha. El campo queda vacío y el comentario permanece después de recargar.

### SOC-CHK-SOC-21 - Comentario vacío

**Tipo:** Inválido.

**Escenario:** Intento de enviar un comentario sin contenido.

**Entrada:** Cadena vacía.

**Pasos:**

1. Abrir la publicación del caso 20 como Alfa.
2. Registrar la cantidad actual de comentarios visibles.
3. Dejar vacío el campo de comentario.
4. Presionar Enter.
5. Recargar la página.

**Resultado esperado:** No se agrega ningún comentario y la cantidad de comentarios permanece sin cambios.

### SOC-CHK-SOC-22 - Comentario compuesto por espacios

**Tipo:** Inválido.

**Escenario:** Intento de enviar un comentario sin caracteres visibles.

**Entrada:** Cinco espacios ASCII.

**Pasos:**

1. Abrir la publicación del caso 20 como Alfa.
2. Registrar la cantidad actual de comentarios.
3. Introducir cinco espacios.
4. Presionar Enter.
5. Recargar la página.

**Resultado esperado:** El contenido se rechaza o se descarta por estar vacío después de eliminar espacios. No se crea un comentario adicional.

### SOC-CHK-SOC-23 - Orden cronológico de comentarios

**Tipo:** Válido.

**Escenario:** Visualización ordenada de varios comentarios.

**Entrada:** `SOC1367 Comentario primero` y `SOC1367 Comentario segundo`.

**Pasos:**

1. Abrir la publicación del caso 20 como Alfa.
2. Enviar el primer comentario.
3. Esperar al menos dos segundos.
4. Enviar el segundo comentario.
5. Recargar la página.
6. Comprobar el orden de los dos comentarios.

**Resultado esperado:** Ambos comentarios aparecen una sola vez. El primero se muestra antes del segundo, siguiendo el orden cronológico ascendente.

### SOC-CHK-SOC-24 - Agregar reacción

**Tipo:** Válido.

**Escenario:** Activación de una reacción sobre una publicación.

**Entrada:** Publicación `SOC1367 Reacciones Beta`; reacción `like`.

**Pasos:**

1. Como Beta, crear una publicación general con el texto indicado.
2. Iniciar sesión como Alfa.
3. Localizar la publicación y verificar que no tiene reacciones.
4. Pulsar una vez el botón de reacción con icono de estrella.
5. Esperar la respuesta.
6. Recargar la página.

**Resultado esperado:** El contador cambia de 0 a 1 y el botón indica reacción activa mediante `aria-pressed="true"`. El estado y el contador se conservan después de recargar.

### SOC-CHK-SOC-25 - Retirar reacción

**Tipo:** Válido.

**Escenario:** Desactivación de una reacción existente.

**Entrada:** Reacción de Alfa creada en el caso 24.

**Pasos:**

1. Abrir la publicación del caso 24 como Alfa.
2. Verificar que la reacción está activa.
3. Pulsar nuevamente el botón de reacción.
4. Esperar la respuesta.
5. Recargar la página.

**Resultado esperado:** El contador cambia de 1 a 0 y el atributo `aria-pressed` cambia a `false`. La reacción permanece desactivada después de recargar y el contador no es negativo.

### SOC-CHK-SOC-26 - Reacciones de dos usuarios

**Tipo:** Válido.

**Escenario:** Contabilización independiente de reacciones.

**Entrada:** Alfa y Docente Social; publicación del caso 24.

**Pasos:**

1. Como Alfa, activar la reacción.
2. Como Docente Social, abrir la misma publicación.
3. Activar una reacción desde la cuenta del docente.
4. Recargar y comprobar el contador.
5. Como Alfa, retirar su reacción.
6. Recargar desde ambas cuentas.

**Resultado esperado:** El contador alcanza 2 cuando ambos usuarios reaccionan. Después de retirar la reacción de Alfa, el contador muestra 1. El docente conserva su reacción activa y Alfa queda sin reacción.

### SOC-CHK-SOC-27 - Seguir usuario y consultar perfiles

**Tipo:** Válido.

**Escenario:** Seguimiento de otro usuario y actualización de listas sociales.

**Entrada:** Alfa sigue a Beta.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir `profile.php?id=<ID_BETA>`.
3. Comprobar el nombre, fotografía y publicaciones visibles de Beta.
4. Registrar el contador inicial de seguidores.
5. Localizar el control de seguimiento disponible en la interfaz social.
6. Activar el seguimiento de Beta.
7. Recargar el perfil de Beta.
8. Abrir su lista de seguidores mediante `list=followers`.
9. Abrir el perfil de Alfa y su lista de seguidos mediante `list=following`.

**Resultado esperado:** Se registra el seguimiento, aumenta en uno el contador de seguidores de Beta y Alfa aparece en su lista de seguidores. Beta aparece en la lista de seguidos de Alfa.

Si no existe un control de seguimiento accesible, registrar su ausencia como fallo y no crear la relación directamente en la base de datos.

### SOC-CHK-SOC-28 - Dejar de seguir usuario

**Tipo:** Válido.

**Escenario:** Eliminación de una relación de seguimiento existente.

**Entrada:** Relación Alfa-Beta creada en el caso 27.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir el perfil de Beta.
3. Activar el control para dejar de seguir.
4. Recargar el perfil.
5. Consultar la lista de seguidores de Beta.
6. Consultar la lista de seguidos de Alfa.

**Resultado esperado:** El contador de seguidores disminuye en uno respecto al estado anterior. Alfa deja de aparecer en los seguidores de Beta y Beta desaparece de los seguidos de Alfa.

Si el caso 27 no permitió crear la relación, registrar este caso como Bloqueado.

### SOC-CHK-SOC-29 - Notificación de nuevo seguidor

**Tipo:** Válido.

**Escenario:** Recepción de una notificación social por seguimiento.

**Entrada:** Alfa sigue nuevamente a Beta; proveedor `newfollower`.

**Pasos:**

1. Como Beta, comprobar que las notificaciones web de nuevos seguidores están habilitadas.
2. Registrar las notificaciones existentes.
3. Como Alfa, seguir nuevamente a Beta.
4. Regresar a la sesión de Beta.
5. Abrir la campana de notificaciones de Moodle.
6. Recargar si es necesario y comprobar durante un máximo de 60 segundos.

**Resultado esperado:** Beta recibe una nueva notificación que identifica a Alfa como seguidor. La notificación corresponde a la acción realizada durante este caso.

Si no es posible realizar el seguimiento por un fallo anterior, registrar el caso como Bloqueado.

### SOC-CHK-SOC-30 - Notificación de nuevo comentario

**Tipo:** Válido.

**Escenario:** Recepción de una notificación por comentario en una publicación propia.

**Entrada:** Publicación `SOC1367 Comentarios Beta`; comentario `SOC1367 Notificacion comentario`; proveedor `newcomment`.

**Pasos:**

1. Como Beta, comprobar que las notificaciones web de comentarios están habilitadas.
2. Registrar las notificaciones existentes.
3. Como Alfa, abrir la publicación del caso 20.
4. Enviar el comentario indicado presionando Enter.
5. Regresar a la sesión de Beta.
6. Abrir la campana de notificaciones.
7. Recargar si es necesario y comprobar durante un máximo de 60 segundos.

**Resultado esperado:** Beta recibe una nueva notificación relacionada con el comentario de Alfa en su publicación. La notificación corresponde a la acción realizada durante este caso.

Si el comentario no pudo crearse, registrar el caso como Bloqueado e indicar el fallo relacionado.

### SOC-CHK-SOC-31 - Renderizado Boost en escritorio

**Tipo:** Válido.

**Escenario:** Visualización de las pantallas sociales en escritorio.

**Entrada:** Tema Boost; ventana de 1366 x 768 píxeles; zoom 100 %.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Configurar el tamaño de visualización indicado.
3. Abrir el muro general.
4. Localizar publicaciones de texto, imágenes, etiquetas y comentarios creadas previamente.
5. Abrir el muro del curso A.
6. Abrir el perfil de Beta.
7. Abrir el filtrado por `soc1367literatura`.
8. Revisar la consola del navegador y capturar las pantallas.

**Resultado esperado:** Las pantallas presentan contenido legible, tarjetas alineadas, imágenes ajustadas a su contenedor y controles utilizables. No existe desplazamiento horizontal general causado por el plugin ni errores JavaScript que impidan su funcionamiento.

Registrar como bloqueadas las comprobaciones parciales que dependan de datos que no pudieron crearse.

### SOC-CHK-SOC-32 - Renderizado Boost en móvil

**Tipo:** Borde.

**Escenario:** Adaptación de las pantallas sociales a una pantalla móvil estrecha.

**Entrada:** Tema Boost; emulación móvil de 360 x 800 píxeles; zoom 100 %.

**Pasos:**

1. Iniciar sesión como Alfa.
2. Abrir las herramientas de desarrollo del navegador.
3. Activar la emulación móvil con las dimensiones indicadas.
4. Abrir el muro general.
5. Comprobar publicaciones con texto, imágenes, etiquetas y comentarios.
6. Abrir el muro del curso A, el perfil de Beta y la pantalla de etiquetas.
7. Comprobar que los controles disponibles pueden utilizarse mediante la emulación táctil.
8. Revisar la consola y capturar las pantallas.

**Resultado esperado:** El contenido se adapta al ancho disponible, las imágenes no desbordan las tarjetas, los textos son legibles y los controles permanecen accesibles. No existe desplazamiento horizontal general causado por el plugin ni superposición que impida interactuar.

Registrar como bloqueadas las comprobaciones parciales que dependan de datos que no pudieron crearse.

## 4. Tabla de resultados

Completar esta tabla durante la ejecución independiente del checklist. No registrar resultados anticipados.

| ID | Resultado real | Estado (Pasa/Falla/Bloqueado) | Evidencia | Bug (#) |
| --- | --- | --- | --- | --- |
| SOC-CHK-SOC-01 | | | | |
| SOC-CHK-SOC-02 | | | | |
| SOC-CHK-SOC-03 | | | | |
| SOC-CHK-SOC-04 | | | | |
| SOC-CHK-SOC-05 | | | | |
| SOC-CHK-SOC-06 | | | | |
| SOC-CHK-SOC-07 | | | | |
| SOC-CHK-SOC-08 | | | | |
| SOC-CHK-SOC-09 | | | | |
| SOC-CHK-SOC-10 | | | | |
| SOC-CHK-SOC-11 | | | | |
| SOC-CHK-SOC-12 | | | | |
| SOC-CHK-SOC-13 | | | | |
| SOC-CHK-SOC-14 | | | | |
| SOC-CHK-SOC-15 | | | | |
| SOC-CHK-SOC-16 | | | | |
| SOC-CHK-SOC-17 | | | | |
| SOC-CHK-SOC-18 | | | | |
| SOC-CHK-SOC-19 | | | | |
| SOC-CHK-SOC-20 | | | | |
| SOC-CHK-SOC-21 | | | | |
| SOC-CHK-SOC-22 | | | | |
| SOC-CHK-SOC-23 | | | | |
| SOC-CHK-SOC-24 | | | | |
| SOC-CHK-SOC-25 | | | | |
| SOC-CHK-SOC-26 | | | | |
| SOC-CHK-SOC-27 | | | | |
| SOC-CHK-SOC-28 | | | | |
| SOC-CHK-SOC-29 | | | | |
| SOC-CHK-SOC-30 | | | | |
| SOC-CHK-SOC-31 | | | | |
| SOC-CHK-SOC-32 | | | | |

El informe de ejecución deberá registrarse en:

`tests/reportes/ejecucion-checklist-muro-y-social.md`

Las evidencias deberán almacenarse en:

`tests/manuales/evidencias/checklist-muro-y-social/`

Nombrar las evidencias utilizando el identificador del caso, por ejemplo `SOC-CHK-SOC-01-01.png`.

Estos archivos corresponden al issue de ejecución independiente y no forman parte del presente cambio de planificación.
