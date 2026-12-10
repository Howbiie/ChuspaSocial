# Checklist ejecutable de Marketplace y moderación

## 1. Objetivo y alcance

### Objetivo

Verificar el funcionamiento del Marketplace de libros de ChuspaSocial y el flujo de reporte y moderación de contenido mediante una suite consolidada de pruebas manuales, reproducibles y verificables.

La planificación corresponde al issue #1368 y se fundamenta en la revisión de la rama dev, commit base ab2b5eb.

### Alcance

| Archivo fuente | Ruta en Moodle | Funcionalidad |
| --- | --- | --- |
| src/marketplace.php | /local/chuspasocial/marketplace.php | Consulta, búsqueda y filtrado de anuncios |
| src/listing.php | /local/chuspasocial/listing.php?id=ID | Detalle, contacto, edición y cambio de disponibilidad |
| src/listing_edit.php | /local/chuspasocial/listing_edit.php | Creación de anuncios |
| src/listing_edit.php | /local/chuspasocial/listing_edit.php?id=ID | Edición de anuncios existentes |
| src/moderation.php | /local/chuspasocial/moderation.php | Consulta y resolución de reportes |
| src/classes/external/report_item.php | /lib/ajax/service.php | Registro de reportes mediante AJAX |
| src/classes/external/get_listings.php | /lib/ajax/service.php | Consulta de anuncios mediante AJAX |
| Moodle core | /message/index.php?id=ID | Acceso a la mensajería del vendedor |

También se revisaron los siguientes componentes:

- src/classes/form/listing_form.php
- src/classes/local/listing_service.php
- src/classes/local/report_service.php
- src/classes/local/persistent/listing.php
- src/classes/local/persistent/report.php
- src/db/access.php
- src/db/services.php
- src/db/install.xml
- src/settings.php
- src/templates/listing.mustache
- src/amd/src/report.js (referencia al servicio AJAX)

### Fuera del alcance

- Procesamiento de pagos y transacciones monetarias reales.
- Entrega física de libros.
- Servicios externos de contacto.
- Pruebas de carga y rendimiento.
- Auditoría integral de seguridad.
- Funcionalidades sociales no relacionadas con Marketplace o moderación.
- Corrección de defectos encontrados.
- Ejecución de pruebas automatizadas PHPUnit o Behat.

Esta suite constituye una planificación. No contiene resultados de ejecución ni evidencia experimental.

## 2. Entorno y precondiciones

### Entorno requerido

- Moodle 4.5 LTS instalado localmente.
- PHP 8.1, 8.2 o 8.3.
- MariaDB o PostgreSQL compatible con Moodle 4.5.
- Servidor web Apache o Nginx.
- Navegador actualizado con JavaScript habilitado.
- Plugin ChuspaSocial enlazado desde src/ o instalado en moodle/local/chuspasocial.
- Código del plugin correspondiente al commit de dev seleccionado para la ejecución.
- Modo desarrollador habilitado o módulos JavaScript AMD compilados y actualizados.
- Marketplace habilitado.
- Moneda configurada como BOB.
- Mensajería interna de Moodle habilitada.
- Idioma español instalado y seleccionado para las cuentas de prueba.
- Base de datos local de pruebas, sin información personal real.

Desde el directorio de Moodle ejecutar:

```bash
php -v
php admin/cli/upgrade.php --non-interactive
php admin/cli/purge_caches.php
```

Desde el repositorio del proyecto ejecutar:

```bash
git rev-parse HEAD
git status --short
```

Registrar en el informe el sistema operativo, versión de Moodle, PHP, motor de base de datos, navegador y SHA completo del commit probado.

Si se utiliza el modo desarrollador, comprobar igualmente que los módulos AMD necesarios se carguen sin errores. Desactivar la caché no sustituye la compilación de módulos cuando esta sea necesaria.

### URL base

Se utilizará como referencia:

`http://localhost/moodle`

En adelante, BASE representa esta URL. Adaptarla únicamente si la instalación local utiliza otra dirección.

### Cursos de prueba

Crear los siguientes cursos visibles, con matriculación manual y sin acceso de invitados.

| Nombre completo | Nombre corto |
| --- | --- |
| SOC1368 Algebra Lineal | SOC1368-ALG |
| SOC1368 Fisica General | SOC1368-FIS |

### Cuentas de prueba

| Usuario | Nombre visible | Rol y matriculación |
| --- | --- | --- |
| admin | Administrador | Administrador del sitio |
| soc1368_docente | Docente Prueba | Docente editor en ambos cursos |
| soc1368_est_a | Estudiante Algebra | Estudiante únicamente en SOC1368-ALG |
| soc1368_est_b | Estudiante Fisica | Estudiante únicamente en SOC1368-FIS |
| guest | Invitado | Sin matriculación |

Asignar contraseñas locales que cumplan la política de Moodle. No registrar contraseñas ni claves de sesión en las evidencias.

Verificar que las cuentas autenticadas tengan los permisos normales de usuario para consultar, publicar y reportar anuncios.

El docente no debe tener asignado adicionalmente el rol de gestor ni el permiso local/chuspasocial:moderate.

El administrador será responsable de las acciones de moderación.

### Datos de prueba

Crear los anuncios A y B mediante los casos 02 y 03. No crearlos anticipadamente.

| Dato | Anuncio A | Anuncio B |
| --- | --- | --- |
| Vendedor | soc1368_est_a | soc1368_est_b |
| Título | SOC1368 Algebra Aplicada | SOC1368 Fisica Experimental |
| Autor | Ana Prueba | Bruno Prueba |
| Descripción | Libro de prueba de algebra | Libro de prueba de fisica |
| Precio | 50.50 | 75.00 |
| Materia | SOC1368-ALG | SOC1368-FIS |
| Contacto externo | `vendedor-a@example.invalid` | Vacío |
| Fotografías | Ninguna | Ninguna |

Preparar adicionalmente tres imágenes PNG válidas de 100 x 100 píxeles, denominadas foto1.png, foto2.png y foto3.png, y una cuarta imagen foto4.png de las mismas características.

Las imágenes deben ser archivos de prueba sin información personal.

Registrar los identificadores reales obtenidos durante la ejecución:

| Variable | Significado |
| --- | --- |
| ID_A | Identificador del anuncio A |
| ID_B | Identificador del anuncio B |
| ID_VENDEDOR_A | Identificador Moodle de soc1368_est_a |
| ID_R1 | Identificador del reporte destinado a resolución |
| ID_R2 | Identificador del reporte destinado a descarte |

Los identificadores dependen de la instalación y no deben suponerse iguales a valores fijos.

### Ejecución y evidencia

- Ejecutar los casos en el orden indicado.
- Utilizar sesiones independientes o cerrar sesión al cambiar de usuario.
- Registrar el resultado real de cada caso.
- Utilizar Pasa cuando se cumpla el resultado esperado.
- Utilizar Falla cuando exista una diferencia verificable respecto al resultado esperado.
- Utilizar Bloqueado cuando una precondición o dependencia impida completar el caso.
- No considerar un caso bloqueado como aprobado.
- No modificar el código del plugin para conseguir que una prueba pase.
- No utilizar registros de producción.
- Guardar capturas, respuestas HTTP o salidas de consola identificadas con el ID del caso.
- Eliminar de las evidencias contraseñas, cookies, tokens y claves de sesión.
- Abrir un issue de tipo bug por cada defecto distinto confirmado y referenciarlo en el informe.
- Si varios casos corresponden al mismo defecto, reutilizar la referencia del bug.
- No utilizar palabras clave de cierre para enlazar los bugs desde el informe.

### Hallazgos de revisión estática

Los siguientes hallazgos deben comprobarse durante la ejecución. No constituyen resultados confirmados:

1. El formulario rechaza el precio cero, aunque el servicio admite precios no negativos.
2. La plantilla listing.mustache no contiene un enlace explícito al detalle del anuncio.
3. report_item.php llama a create_report con un objeto, mientras que report_service.php declara tres parámetros.
4. report_service crea reportes con STATUS_PENDING = 0, pero moderation.php consulta status = open.
5. Existe STATUS_DISMISSED = 2, pero no se identificó una acción de descarte en moderation.php.
6. listing.php no comprueba explícitamente el campo hidden al recuperar el anuncio.
7. get_filtered_records de get_listings.php no incluye explícitamente la condición hidden = 0.

Los casos afectados distinguen el comportamiento funcional esperado de las limitaciones observadas en el código.

## 3. Casos de prueba

### SOC-CHK-MKT-01 - Acceso al Marketplace

**Tipo:** Válido.

**Escenario:** Un estudiante autenticado consulta el Marketplace.

**Datos de entrada:** Usuario soc1368_est_a; ruta BASE/local/chuspasocial/marketplace.php.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir la ruta indicada.
3. Revisar el encabezado y las opciones disponibles.

**Resultado esperado:** Se muestra el Marketplace con las pestañas Mis cursos y Buscar. Mis cursos es la pestaña predeterminada y se encuentra disponible la opción Publicar libro.

### SOC-CHK-MKT-02 - Crear anuncio vinculado al curso A

**Tipo:** Válido.

**Escenario:** Un estudiante publica un libro asociado a su materia.

**Datos de entrada:** Todos los campos del anuncio A definidos en las precondiciones.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir BASE/local/chuspasocial/listing_edit.php.
3. Introducir los datos exactos del anuncio A.
4. Seleccionar SOC1368 Algebra Lineal.
5. Guardar los cambios.
6. Registrar el identificador ID_A obtenido de la URL.

**Resultado esperado:** Se crea un anuncio con los datos indicados y se redirige a listing.php?id=ID_A. El detalle muestra el título, autor, precio, vendedor y materia asociados.

### SOC-CHK-MKT-03 - Crear anuncio vinculado al curso B

**Tipo:** Válido.

**Escenario:** Un segundo estudiante publica un libro en otra materia.

**Datos de entrada:** Todos los campos del anuncio B definidos en las precondiciones.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir BASE/local/chuspasocial/listing_edit.php.
3. Introducir los datos exactos del anuncio B.
4. Seleccionar SOC1368 Fisica General.
5. Guardar los cambios.
6. Registrar el identificador ID_B.

**Resultado esperado:** Se crea un anuncio diferente del anuncio A, asociado al estudiante B y a SOC1368-FIS. Se muestra su página de detalle.

### SOC-CHK-MKT-04 - Publicar sin título

**Tipo:** Inválido.

**Escenario:** El usuario omite un campo obligatorio.

**Datos de entrada:** Título vacío; autor Ana Prueba; precio 25.00; descripción Prueba sin titulo; materia SOC1368-ALG; contacto y fotografías vacíos.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php sin identificador.
3. Completar los datos dejando vacío el título.
4. Pulsar Guardar cambios.

**Resultado esperado:** El formulario indica que el título es obligatorio y no crea un anuncio nuevo.

### SOC-CHK-MKT-05 - Publicar sin autor

**Tipo:** Inválido.

**Escenario:** El usuario omite el autor del libro.

**Datos de entrada:** Título SOC1368 Sin Autor; autor vacío; precio 25.00; descripción Prueba de autor obligatorio; materia SOC1368-ALG; contacto y fotografías vacíos.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Introducir los datos indicados.
4. Pulsar Guardar cambios.

**Resultado esperado:** El formulario indica que el autor es obligatorio y no crea el anuncio.

### SOC-CHK-MKT-06 - Precio negativo

**Tipo:** Inválido.

**Escenario:** El usuario introduce un precio inferior a cero.

**Datos de entrada:** Título SOC1368 Precio Negativo; autor Ana Prueba; precio -10; descripción Prueba de precio; materia SOC1368-ALG; contacto y fotografías vacíos.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Introducir los datos indicados.
4. Guardar los cambios.

**Resultado esperado:** Se muestra un error de validación del precio. No se crea el anuncio.

### SOC-CHK-MKT-07 - Precio igual a cero

**Tipo:** Borde.

**Escenario:** Se introduce el límite inferior del precio.

**Datos de entrada:** Título SOC1368 Precio Cero; autor Ana Prueba; precio 0; descripción Prueba de limite; materia SOC1368-ALG; contacto y fotografías vacíos.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Introducir los datos indicados.
4. Guardar los cambios.

**Resultado esperado:** El formulario rechaza el precio cero y no crea el anuncio.

**Nota:** Este resultado corresponde a la validación vigente de listing_form.php, aunque listing_service.php admite el valor cero.

### SOC-CHK-MKT-08 - Precio positivo mínimo con dos decimales

**Tipo:** Borde.

**Escenario:** Se introduce el menor precio positivo representable con dos decimales.

**Datos de entrada:** Título SOC1368 Precio Minimo; autor Ana Prueba; precio 0.01; descripción Prueba de centavos; materia SOC1368-ALG; contacto y fotografías vacíos.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Introducir los datos indicados.
4. Guardar los cambios.
5. Consultar el detalle creado.

**Resultado esperado:** El anuncio se guarda correctamente con precio equivalente a 0.01 BOB, respetando el formato decimal del idioma.

### SOC-CHK-MKT-09 - Precio con formato inválido

**Tipo:** Inválido.

**Escenario:** Se introducen valores que no cumplen el formato decimal.

**Datos de entrada:** Título SOC1368 Formato Precio; autor Ana Prueba; descripción Prueba de formato; materia SOC1368-ALG; contacto y fotografías vacíos. Probar los precios 10.999, 10,50, abc y vacío por separado.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Completar el formulario utilizando el primer precio.
4. Intentar guardar.
5. Repetir con cada uno de los valores restantes.

**Resultado esperado:** Cada valor es rechazado por la validación correspondiente. Ningún intento crea un anuncio. Registrar el resultado de cada variante.

### SOC-CHK-MKT-10 - Publicar con tres fotografías

**Tipo:** Borde.

**Escenario:** Se utiliza el máximo de fotografías permitido.

**Datos de entrada:** Título SOC1368 Tres Fotos; autor Ana Prueba; precio 30.00; descripción Prueba de fotografias; materia SOC1368-ALG; contacto vacío; archivos foto1.png, foto2.png y foto3.png.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Completar los datos.
4. Adjuntar las tres imágenes.
5. Guardar los cambios.
6. Abrir el detalle del anuncio.

**Resultado esperado:** El anuncio se crea y el detalle muestra las tres fotografías válidas.

### SOC-CHK-MKT-11 - Superar el límite de fotografías

**Tipo:** Inválido.

**Escenario:** Se intenta adjuntar una cuarta fotografía.

**Datos de entrada:** Título SOC1368 Cuatro Fotos; autor Ana Prueba; precio 30.00; descripción Prueba de limite de archivos; materia SOC1368-ALG; contacto vacío; archivos foto1.png, foto2.png, foto3.png y foto4.png.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing_edit.php.
3. Completar los datos.
4. Adjuntar las primeras tres fotografías.
5. Intentar adjuntar foto4.png.
6. Revisar el gestor de archivos y cancelar el formulario.

**Resultado esperado:** El gestor impide superar las tres fotografías o rechaza la cuarta. No se crea un anuncio al cancelar.

### SOC-CHK-MKT-12 - Buscar por título

**Tipo:** Válido.

**Escenario:** El usuario encuentra un anuncio mediante parte de su título.

**Datos de entrada:** search=SOC1368 Algebra Aplicada; tab=search.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir BASE/local/chuspasocial/marketplace.php?tab=search.
3. Introducir SOC1368 Algebra Aplicada.
4. Pulsar Buscar.
5. Revisar las tarjetas obtenidas.

**Resultado esperado:** Aparece el anuncio A con autor Ana Prueba y precio equivalente a BOB 50.50. El anuncio B no aparece entre las coincidencias.

### SOC-CHK-MKT-13 - Buscar por autor

**Tipo:** Válido.

**Escenario:** El usuario encuentra un anuncio por el nombre del autor.

**Datos de entrada:** search=Bruno Prueba; tab=search.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir la pestaña Buscar.
3. Introducir Bruno Prueba.
4. Ejecutar la búsqueda.

**Resultado esperado:** Aparece el anuncio B, aunque el estudiante A no esté matriculado en SOC1368-FIS. La búsqueda general no está limitada a los cursos propios. La tarjeta no muestra como materia propia un curso en el que el usuario no está matriculado.

### SOC-CHK-MKT-14 - Búsqueda sin distinguir mayúsculas

**Tipo:** Borde.

**Escenario:** Se busca un título utilizando una combinación diferente de mayúsculas y minúsculas.

**Datos de entrada:** search=soc1368 aLgEbRa aPlIcAdA.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir la pestaña Buscar.
3. Introducir el texto indicado.
4. Pulsar Buscar.

**Resultado esperado:** Se encuentra el anuncio A independientemente de las mayúsculas y minúsculas utilizadas.

### SOC-CHK-MKT-15 - Búsqueda vacía

**Tipo:** Borde.

**Escenario:** Se consulta la pestaña Buscar sin proporcionar texto.

**Datos de entrada:** search vacío y, en una segunda variante, tres espacios.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir la pestaña Buscar.
3. Ejecutar la búsqueda con el campo vacío.
4. Repetir introduciendo tres espacios.

**Resultado esperado:** Se muestra el mensaje informativo de búsqueda de libros y no se presentan tarjetas de anuncios para ninguna de las variantes.

### SOC-CHK-MKT-16 - Búsqueda sin coincidencias

**Tipo:** Borde.

**Escenario:** Se busca un libro inexistente.

**Datos de entrada:** search=SOC1368_NO_EXISTE_987654.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir la pestaña Buscar.
3. Introducir el texto indicado.
4. Ejecutar la búsqueda.

**Resultado esperado:** Se muestra el mensaje de ausencia de libros disponibles y no se presentan tarjetas de resultados.

### SOC-CHK-MKT-17 - Filtrar por cursos del estudiante A

**Tipo:** Válido.

**Escenario:** Un estudiante consulta anuncios asociados a sus cursos.

**Datos de entrada:** Usuario soc1368_est_a; tab=courses; anuncios A y B disponibles.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir BASE/local/chuspasocial/marketplace.php?tab=courses.
3. Revisar las tarjetas y sus materias.

**Resultado esperado:** Aparece el anuncio A y los demás anuncios disponibles asociados a SOC1368-ALG. No aparece el anuncio B.

### SOC-CHK-MKT-18 - Filtrar por cursos del estudiante B

**Tipo:** Válido.

**Escenario:** Un estudiante de otra materia obtiene resultados diferentes.

**Datos de entrada:** Usuario soc1368_est_b; tab=courses; anuncios A y B disponibles.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir BASE/local/chuspasocial/marketplace.php?tab=courses.
3. Revisar las tarjetas y sus materias.

**Resultado esperado:** Aparece el anuncio B. No aparece el anuncio A ni los anuncios asociados exclusivamente a SOC1368-ALG.

### SOC-CHK-MKT-19 - Acceso al detalle desde el Marketplace

**Tipo:** Válido.

**Escenario:** Un comprador intenta abrir el detalle de un libro desde su tarjeta.

**Datos de entrada:** Usuario soc1368_est_b; búsqueda SOC1368 Algebra Aplicada; ID_A.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Buscar SOC1368 Algebra Aplicada.
3. Intentar abrir el detalle mediante la tarjeta o sus controles visibles.
4. Si no existe un control de navegación, registrar la evidencia.
5. Abrir directamente BASE/local/chuspasocial/listing.php?id=ID_A para verificar el detalle por separado.

**Resultado esperado:** El comprador puede navegar desde el Marketplace hasta el detalle y consultar los datos del anuncio.

**Nota:** La plantilla revisada no incluye un enlace explícito. Si la navegación no está disponible, registrar Falla aunque el acceso directo funcione.

### SOC-CHK-MKT-20 - Contactar al vendedor

**Tipo:** Válido.

**Escenario:** Un comprador utiliza la mensajería interna para consultar un libro.

**Datos de entrada:** Comprador soc1368_est_b; anuncio ID_A; vendedor soc1368_est_a; mensaje SOC1368 Consulta: sigue disponible el libro?

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir BASE/local/chuspasocial/listing.php?id=ID_A.
3. Pulsar Contactar al vendedor.
4. Verificar el destinatario de la conversación.
5. Enviar el mensaje de prueba.
6. Iniciar sesión como soc1368_est_a y comprobar la recepción.

**Resultado esperado:** El botón conduce a /message/index.php?id=ID_VENDEDOR_A. Con la mensajería habilitada y los permisos correspondientes, el vendedor recibe el mensaje.

### SOC-CHK-MKT-21 - Advertencia de contacto externo

**Tipo:** Válido.

**Escenario:** Se consulta un anuncio con información de contacto externo.

**Datos de entrada:** ID_A; contacto `vendedor-a@example.invalid`; usuario soc1368_est_b.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir listing.php?id=ID_A.
3. Localizar el contacto externo y la advertencia asociada.

**Resultado esperado:** Se muestra `vendedor-a@example.invalid` y el texto Este contacto es externo a la institución.

No se debe enviar ningún mensaje al contacto externo ficticio.

### SOC-CHK-MKT-22 - Editar anuncio propio

**Tipo:** Válido.

**Escenario:** El vendedor modifica su anuncio.

**Datos de entrada:** Usuario soc1368_est_a; ID_A; nuevo precio 55.75; nueva descripción Libro de prueba actualizado.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a.
2. Abrir listing.php?id=ID_A.
3. Pulsar Editar.
4. Cambiar únicamente el precio y la descripción.
5. Guardar los cambios.
6. Revisar el detalle.

**Resultado esperado:** Se mantienen el identificador, propietario, título, autor y materia originales. El precio y la descripción se actualizan a los valores indicados.

### SOC-CHK-MKT-23 - Intentar editar un anuncio ajeno

**Tipo:** Inválido.

**Escenario:** Un estudiante sin permisos intenta modificar un anuncio de otro usuario.

**Datos de entrada:** Usuario soc1368_est_b; ruta BASE/local/chuspasocial/listing_edit.php?id=ID_A.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir listing.php?id=ID_A.
3. Comprobar que no se muestra el botón Editar.
4. Abrir directamente listing_edit.php?id=ID_A.
5. Volver al detalle del anuncio.

**Resultado esperado:** Se deniega el acceso a la edición. El anuncio A conserva el precio 55.75 y la descripción registrada en el caso anterior.

### SOC-CHK-MKT-24 - Marcar un anuncio como vendido

**Tipo:** Válido.

**Escenario:** El vendedor cambia la disponibilidad de su libro.

**Datos de entrada:** Usuario soc1368_est_b; anuncio ID_B; estado final sold.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_b.
2. Abrir listing.php?id=ID_B.
3. Pulsar Marcar como vendido.
4. Abrir la pestaña Mis cursos.
5. Buscar SOC1368 Fisica Experimental en la pestaña Buscar.

**Resultado esperado:** El anuncio cambia a vendido. Desaparece de Mis cursos, pero continúa apareciendo en la búsqueda general con la etiqueta de vendido. El botón para marcarlo como vendido deja de mostrarse.

### SOC-CHK-MKT-25 - Reportar contenido inapropiado

**Tipo:** Válido.

**Escenario:** Un usuario reporta un anuncio de una materia a la que tiene acceso.

**Datos de entrada:**

- Usuario: soc1368_docente.
- itemtype: listing.
- itemid: ID_A.
- reason: SOC1368 R1 contenido inapropiado simulado.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_docente.
2. Abrir BASE/local/chuspasocial/listing.php?id=ID_A.
3. Si existe una opción de reporte, utilizarla con el motivo indicado.
4. Si no existe dicha opción, utilizar el servicio AJAX registrado mediante la consola del navegador en la instalación local.
5. Sustituir ID_A por el identificador real del anuncio y ejecutar:

```javascript
require(['core/ajax'], function(ajax) {
    ajax.call([{
        methodname: 'local_chuspasocial_report_item',
        args: {
            itemtype: 'listing',
            itemid: ID_A,
            reason: 'SOC1368 R1 contenido inapropiado simulado'
        }
    }])[0].then(function(result) {
        console.log(result);
    }).catch(function(error) {
        console.error(error);
    });
});
```

1. Registrar la respuesta real.
2. Consultar, mediante el administrador de base de datos local, la tabla de reportes para verificar la existencia del registro.

**Resultado esperado:** El servicio devuelve status=true y se crea exactamente un reporte correspondiente al anuncio, usuario y motivo indicados.

**Nota:** La revisión estática identificó una incompatibilidad entre la llamada a create_report y su firma. Si se produce un error, registrar Falla y conservar la evidencia.

### SOC-CHK-MKT-26 - Resolver y descartar reportes desde moderación

**Tipo:** Válido.

**Escenario:** El administrador resuelve un reporte ocultando contenido y descarta otro sin ocultarlo.

**Datos de entrada:**

- Reporte R1: anuncio ID_A; motivo SOC1368 R1 contenido inapropiado simulado.
- Reporte R2: anuncio ID_B; motivo SOC1368 R2 reporte de descarte.
- Usuario moderador: admin.

**Pasos de ejecución:**

1. Obtener R1 mediante el caso 25.
2. Crear R2 como soc1368_docente utilizando el mismo procedimiento AJAX del caso 25, sustituyendo itemid por ID_B y reason por SOC1368 R2 reporte de descarte.
3. Iniciar sesión como admin.
4. Abrir BASE/local/chuspasocial/moderation.php.
5. Comprobar que los reportes pendientes aparecen con su contenido, motivo, usuario y fecha.
6. Localizar R1 y utilizar la acción Ocultar contenido.
7. Comprobar que R1 deja de aparecer entre los reportes abiertos.
8. Buscar SOC1368 Algebra Aplicada desde una cuenta de estudiante.
9. Volver al panel como admin.
10. Localizar R2 e intentar utilizar una acción de descarte que no oculte el anuncio.
11. Buscar SOC1368 Fisica Experimental desde una cuenta de estudiante.
12. Registrar por separado el resultado de resolución y el de descarte.

**Resultado esperado:**

- R1: el reporte queda resuelto, registra el moderador y la fecha de resolución, y el anuncio A queda oculto.
- R2: el reporte queda descartado, deja de estar pendiente y el anuncio B permanece visible en la búsqueda general.
- Ninguna de las acciones debe eliminar físicamente los anuncios.

**Tratamiento de dependencias:**

Si la creación de reportes falla, registrar la prueba integral como Bloqueado. Se permite continuar con datos auxiliares controlados en una base de datos local, siguiendo el procedimiento indicado a continuación.

Si un reporte existente no aparece en el panel debido a la diferencia entre status=0 y status=open, registrar la discrepancia como Falla.

Si no existe una acción de descarte en el panel, registrar Falla para esa operación. No sustituir el descarte por la acción de ocultar contenido.

#### Preparación auxiliar para aislar el panel de moderación

Este procedimiento es opcional y se utiliza exclusivamente cuando el flujo de creación de reportes impide probar el panel de forma independiente.

En el administrador de base de datos local, identificar el prefijo real de las tablas de Moodle y los identificadores del docente y de los anuncios.

Utilizar las siguientes sentencias como referencia, reemplazando los identificadores simbólicos por valores reales y mdl_ por el prefijo configurado.

```sql
INSERT INTO mdl_local_chuspasocial_report
(itemtype, itemid, reporterid, reason, status, timecreated)
VALUES
('listing', ID_A, ID_DOCENTE, 'SOC1368 AUX R1', 'open', EPOCH_ACTUAL),
('listing', ID_B, ID_DOCENTE, 'SOC1368 AUX R2', 'open', EPOCH_ACTUAL);
```

EPOCH_ACTUAL representa el timestamp Unix actual. En PowerShell puede obtenerse mediante:

```powershell
[DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
```

Registrar los identificadores de los reportes auxiliares y repetir los pasos 3 a 12.

El uso de datos auxiliares no convierte en aprobado el flujo integral de reporte. Registrar sus resultados como comprobaciones independientes dentro del caso.

### SOC-CHK-MKT-27 - Acceso sin autorización

**Tipo:** Inválido.

**Escenario:** Un estudiante, un docente sin permiso de moderación y un invitado intentan acceder a funciones restringidas.

**Datos de entrada:**

- soc1368_est_a: BASE/local/chuspasocial/moderation.php.
- soc1368_docente: BASE/local/chuspasocial/moderation.php.
- guest: BASE/local/chuspasocial/marketplace.php.
- guest: BASE/local/chuspasocial/listing_edit.php.
- guest: BASE/local/chuspasocial/moderation.php.

**Pasos de ejecución:**

1. Iniciar sesión como soc1368_est_a y abrir moderation.php.
2. Registrar la respuesta.
3. Cerrar sesión e iniciar como soc1368_docente.
4. Abrir moderation.php y registrar la respuesta.
5. Cerrar sesión y acceder como invitado.
6. Intentar abrir cada una de las tres rutas indicadas.
7. Registrar el resultado de cada intento.

**Resultado esperado:** Los estudiantes y docentes sin permiso de moderación no pueden consultar ni gestionar reportes. El invitado no puede acceder a las funciones del Marketplace ni al panel de moderación. Se presenta una denegación de permisos o una solicitud de autenticación, según corresponda.

### SOC-CHK-MKT-28 - Visibilidad de anuncios ocultados

**Tipo:** Inválido.

**Escenario:** Un usuario intenta consultar un anuncio ocultado por moderación.

**Datos de entrada:** Usuario soc1368_est_a; ID_A ocultado mediante el caso 26; búsqueda SOC1368 Algebra Aplicada.

**Pasos de ejecución:**

1. Confirmar que el anuncio A tiene hidden=1 como resultado de la moderación.
2. Iniciar sesión como soc1368_est_a.
3. Buscar SOC1368 Algebra Aplicada en el Marketplace.
4. Consultar la pestaña Mis cursos.
5. Abrir directamente BASE/local/chuspasocial/listing.php?id=ID_A.
6. Desde una página autenticada de Moodle, ejecutar en la consola:

```javascript
require(['core/ajax'], function(ajax) {
    ajax.call([{
        methodname: 'local_chuspasocial_get_listings',
        args: {
            search: 'SOC1368 Algebra Aplicada',
            page: 0,
            perpage: 20,
            categoryid: 0,
            limit: 10,
            offset: 0
        }
    }])[0].then(function(result) {
        console.log(result);
    }).catch(function(error) {
        console.error(error);
    });
});
```

1. Comprobar si la respuesta contiene el anuncio ocultado.

**Resultado esperado:** El anuncio ocultado no aparece en las búsquedas, en Mis cursos ni en las consultas AJAX. El acceso directo no debe permitir consultar el contenido ocultado como un estudiante normal.

**Nota:** La revisión estática identificó posibles omisiones de la comprobación de hidden en el detalle y en la consulta AJAX con filtros adicionales. Registrar por separado cada discrepancia confirmada.

Si no se consiguió ocultar el anuncio en el caso 26, registrar Bloqueado.

## 4. Plantilla de registro de resultados

### Información de ejecución

- Ejecutor:
- Fecha:
- Sistema operativo:
- Versión de Moodle:
- Versión de PHP:
- Motor y versión de base de datos:
- Servidor web:
- Navegador y versión:
- Versión del plugin:
- Rama:
- Commit SHA completo:
- URL del entorno:
- Issue de ejecución:

### Registro de casos

| ID | Resultado real | Estado (Pasa/Falla/Bloqueado) | Evidencia | Bug (#) |
| --- | --- | --- | --- | --- |
| SOC-CHK-MKT-01 | | | | |
| SOC-CHK-MKT-02 | | | | |
| SOC-CHK-MKT-03 | | | | |
| SOC-CHK-MKT-04 | | | | |
| SOC-CHK-MKT-05 | | | | |
| SOC-CHK-MKT-06 | | | | |
| SOC-CHK-MKT-07 | | | | |
| SOC-CHK-MKT-08 | | | | |
| SOC-CHK-MKT-09 | | | | |
| SOC-CHK-MKT-10 | | | | |
| SOC-CHK-MKT-11 | | | | |
| SOC-CHK-MKT-12 | | | | |
| SOC-CHK-MKT-13 | | | | |
| SOC-CHK-MKT-14 | | | | |
| SOC-CHK-MKT-15 | | | | |
| SOC-CHK-MKT-16 | | | | |
| SOC-CHK-MKT-17 | | | | |
| SOC-CHK-MKT-18 | | | | |
| SOC-CHK-MKT-19 | | | | |
| SOC-CHK-MKT-20 | | | | |
| SOC-CHK-MKT-21 | | | | |
| SOC-CHK-MKT-22 | | | | |
| SOC-CHK-MKT-23 | | | | |
| SOC-CHK-MKT-24 | | | | |
| SOC-CHK-MKT-25 | | | | |
| SOC-CHK-MKT-26 | | | | |
| SOC-CHK-MKT-27 | | | | |
| SOC-CHK-MKT-28 | | | | |

### Resumen de ejecución

| Indicador | Cantidad |
| --- | --- |
| Casos planificados | 28 |
| Casos aprobados | |
| Casos fallidos | |
| Casos bloqueados | |
| Bugs distintos confirmados | |

### Ubicación de entregables de ejecución

- Informe: tests/reportes/ejecucion-checklist-marketplace-y-moderacion.md
- Evidencias: tests/manuales/evidencias/checklist-marketplace-y-moderacion/

Nombrar las evidencias utilizando el ID del caso, por ejemplo:

- SOC-CHK-MKT-02-01.png
- SOC-CHK-MKT-25-respuesta-http.txt
- SOC-CHK-MKT-26-resolucion.png
- SOC-CHK-MKT-26-descarte.png

La ejecución deberá ser realizada por una persona distinta al autor de esta planificación, únicamente después de que el checklist se encuentre fusionado en dev.
