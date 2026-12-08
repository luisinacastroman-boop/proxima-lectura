# Próxima lectura

Buscador de libros gratuito, sin servidor y sin inteligencia artificial. Consulta el catálogo público de Google Books (y, si Google agota su límite diario gratuito, Open Library) según género, idioma, extensión, año de edición, tema y autor, y muestra portada, sinopsis y el promedio de los lectores.

- **Mi lista:** guardá libros para leer y marcá los leídos. Los leídos se excluyen solos de las búsquedas. La lista queda en tu navegador (localStorage); usá "Exportar mi lista" para tener una copia e "Importar lista" para cargarla en otro dispositivo.
- **Algo parecido:** busca libros de la misma categoría del catálogo que otro libro.
- **Qué tan conocidos:** ordena por cantidad de votos en Google Books (conocidos) o prioriza libros bien puntuados con pocos votos (joyas).

## Límites

Es una página estática: no recomienda por gusto, solo filtra el catálogo. Los datos de Google Books pueden faltar o estar mal cargados, y el año y las páginas son los de la edición. Con Open Library hay menos libros en español y la sinopsis se carga al tocar el título. Cada búsqueda se envía a Google Books u Open Library desde el navegador de quien usa la página.

## Publicación

Es un único `index.html`. Se publica con GitHub Pages (Settings → Pages → Deploy from a branch → `main` / `/ (root)`).
