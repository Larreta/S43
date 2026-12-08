# MateLab ESPOL · GP43 · versión revisada

16 ejercicios, 24 apartados y 83 pasos. Código HTML, CSS y JavaScript. Se incluyen PDF completo (45 páginas), 16 PDF individuales, fórmulas LaTeX y laboratorios interactivos.

## Publicar o actualizar en GitHub Pages

1. Descomprime este ZIP.
2. Sube TODO el contenido al repositorio: los archivos de la raíz y las carpetas pdf y fuentes. El ZIP no sustituye esos archivos.
3. El archivo index.html debe quedar en la raíz de la carpeta publicada. Si sustituyes una versión anterior, reemplaza todos sus archivos por los de este paquete.
4. Confirma la carga con Commit changes en la rama que vayas a publicar.
5. En Settings > Pages selecciona Deploy from a branch, esa misma rama y /(root), si publicas en la raíz.
6. Al actualizar una web ya publicada, recarga con Ctrl+F5 para utilizar la versión nueva.

Para conservar las cuatro guías, usa repositorios o subcarpetas separados. Puedes abrir index.html directamente antes de publicarlo; no requiere servidor ni servicios externos.

## Corrección del visor y las descargas

recursos.js integra las páginas originales, el PDF original y todos los PDF de soluciones. Los botones de descarga crean el archivo directamente desde esos datos. El visor de páginas tampoco depende de enlaces a carpetas de imágenes.

Las copias de la carpeta pdf están incluidas para consulta directa, pero los botones de la web no necesitan buscar esos archivos en una ruta del sitio. No omitas recursos.js al subir o actualizar la página. No se requiere una carpeta assets.

En la ventana de la página original puedes ver la imagen y descargar el PDF original completo. En el menú y en la cabecera puedes descargar las soluciones completas; cada ejercicio tiene su botón individual.

## Laboratorio en una sola vista

Pulsa **Laboratorio completo** o el botón **Laboratorio**. La vista ampliada reúne el gráfico, el avance de pasos, la reproducción, la animación de trazado y los controles. En pantalla ancha los controles se colocan al lado del gráfico. En móvil se colocan debajo, dentro del mismo espacio de trabajo.

Las pestañas **Controles** y **Explicación y leyenda** permiten cambiar el contenido secundario sin mover el gráfico ni los botones de animación. La explicación larga se desplaza en su propio panel. **Volver** o Escape cierran la vista ampliada sin perder el paso; **Leer este paso** lleva a su desarrollo escrito.

Avanzar añade un paso y conserva los anteriores. Retroceder cambia la selección y el gráfico manteniendo lo leído. Reiniciar vuelve al comienzo del apartado. Las vistas 3D se giran arrastrando; SVG exporta la vista actual.

## Archivos

- index.html: estructura y menú.
- estilos.css: temas, diseño adaptable y laboratorio ampliado.
- app.js: navegación, pasos, controles, visor y descarga de PDF integrada.
- laboratorio.js: construcciones interactivas.
- datos.js: teoría y soluciones.
- formulas.js: fórmulas SVG vectoriales compiladas con LaTeX.
- recursos.js: páginas originales y PDF integrados. Debe permanecer junto a index.html.
- pdf/: copias del PDF completo y de cada ejercicio.
- fuentes/contenido.json: contenido editable con las expresiones LaTeX.
- fuentes/soluciones.tex y fuentes/diagramas.pdf: fuente LaTeX e ilustraciones del documento. Compila desde fuentes con pdfLaTeX dos veces. Requiere amsmath, amssymb, graphicx, xcolor, geometry, fancyhdr e hyperref.

Las preferencias y el progreso se guardan localmente en el navegador. Los archivos no hacen solicitudes a servicios externos.

## Precisiones del enunciado

- Ejercicio 3: El enunciado usa “proyección igual a 3” sin precisar si es dirigida. Se resuelve la convención escalar con signo y se indica también la alternativa de longitud no dirigida.
- Ejercicio 5: Se considera A>0, como corresponde a un paralelogramo no degenerado. No hay razón para descartar la solución obtusa.
