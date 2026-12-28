# Postestructuralismo desde Cero

Curso abierto sobre el postestructuralismo: Saussure, Nietzsche, Marx y Freud como antecedentes; el estructuralismo y su crisis; Derrida y la deconstrucción; Barthes y Kristeva; Foucault; Lacan; Deleuze y Guattari; la posmodernidad y sus críticos; y la relación de estas ideas con la computación y los modelos de lenguaje.

## Publicación

Cada clase es un Markdown con encabezado de Jekyll. El tema es Just the Docs, el mismo de los demás cursos del blog. Las fórmulas se escriben entre `$$` y KaTeX las dibuja en el navegador. El flujo `.github/workflows/pages.yml` compila con Jekyll y publica en GitHub Pages en cada push a `main`.

Para activar la publicación la primera vez: `Settings → Pages → Build and deployment → Source: GitHub Actions`.

## Cómo ampliar el curso

- Cada módulo es una carpeta con un `index.md` y una clase por archivo, numeradas `01-`, `02-`, …
- Una clase nueva lleva `parent` con el título exacto del módulo y un `permalink` propio.
- Al agregar una clase, enlázala en el `index.md` del módulo y actualiza el estado en la portada.
- Las lecturas largas son de textos en dominio público, con traducción propia. De autores con derechos vigentes se citan solo frases breves, siempre con la referencia.
- No uses la barra vertical fuera de una tabla: kramdown la convierte en tabla.

## Desarrollo local

- `bundle install && bundle exec jekyll serve`
- Los experimentos de las clases usan solo Python estándar: `python3` basta para ejecutarlos.
