# 3tero

Proyectos de impresión 3D de la familia: modelos y laminados, fotos, filamentos, coste, cola de impresión e importación desde MakerWorld. La imagen se publica desde su propio repositorio al etiquetar cada versión.

Usa el [PostgreSQL compartido](postgres.md). El stack se da de alta en él solo: genera la contraseña de la aplicación en `/docker/3tero/claves` y crea su usuario y su base, `trestero`.

## Primer despliegue

1. Desplegar antes el [PostgreSQL compartido](postgres.md). Sin él, el despliegue de 3tero falla avisando.
2. Desplegar el stack. No necesita `.env`. La primera vez da de alta la base en el compartido y crea la carpeta de ficheros en `/docker/3tero/data`. La aplicación crea sus tablas sola.
3. Abrir 3tero por su nombre y comprobar que carga.

## Traducción al español

Al importar un modelo, 3tero puede traducir el título, la descripción y las etiquetas al español con el [traductor compartido](translator.md), que se despliega antes que 3tero. Si no responde, el botón de traducir da un aviso y el resto de la aplicación funciona igual.

## Copias

Hay que copiar dos cosas a la vez: su base en el PostgreSQL compartido y la carpeta `/docker/3tero/data`, con las imágenes y los modelos. La aplicación ya no hace copias propias.

## Paso a la 2.0

La 2.0 borra datos al arrancar: prioridad, notas, diseñador y licencia de los proyectos, los materiales que no son filamentos, el stock, y las impresiones y entradas de la cola que no tengan un 3MF. Antes de actualizar, hay que hacer una copia de la base y de la carpeta de ficheros.

[← Volver al índice](../README.md)
