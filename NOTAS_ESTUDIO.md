# Notas de estudio - Astro (Componentes + Layouts)

## 1) Que hiciste bien en este ejercicio

- Mantener el ejercicio de Componentes (lista de posts con `Post.astro`).
- Envolver la pagina principal con `DefaultLayout`.
- Crear una pagina nueva `about.astro` dentro de `src/pages`.
- Agregar enlace a `/about` en la navegacion del layout.

## 2) Idea clave: Componente vs Layout

- Componente: pieza reutilizable pequena (ejemplo: tarjeta de post).
- Layout: estructura base de pagina (html, head, nav, main, footer).
- Regla practica: el layout define el marco y el contenido entra por `<slot />`.

## 3) Frontmatter en Astro

El bloque entre `---` y `---`:

- Corre en servidor.
- Permite imports.
- Permite `await` para fetch de datos.
- Permite validaciones antes de renderizar.

Ejemplo mental del flujo:

1. Importas estilos/componentes/layout.
2. Traes datos con `fetch`.
3. Validas respuesta (`response.ok`).
4. Renderizas en el template con `{posts.map(...)}`.

## 4) Plantilla de Layout (patron)

`DefaultLayout.astro` normalmente tiene:

- `<!doctype html>`
- `<html lang="...">`
- `<head>` con meta viewport, charset, title, favicon.
- `<body>` con nav comun.
- `<main><slot /></main>` para contenido de cada pagina.

## 5) Ruteo por archivos (file based routing)

En Astro, el nombre del archivo en `src/pages` define la ruta:

- `src/pages/index.astro` -> `/`
- `src/pages/about.astro` -> `/about`

## 6) Checklist rapido para examenes/practicas

- [ ] La pagina usa el layout correcto.
- [ ] El layout tiene `<slot />`.
- [ ] La ruta nueva existe en `src/pages`.
- [ ] El menu del layout apunta a la nueva ruta.
- [ ] Los imports de componentes/layout son relativos correctos.
- [ ] Si hay fetch, se valida `response.ok`.

## 7) Errores comunes y como evitarlos

- No aparece contenido: falta `<slot />` en el layout.
- Error de import: ruta relativa mal escrita (`../layouts/...`).
- Ruta 404: archivo no existe o nombre incorrecto.
- Datos no cargan: endpoint caido o `response.ok` falso.

## 8) Mini resumen para memorizar

- Componentes = piezas.
- Layout = estructura comun.
- Pages = rutas.
- Slot = donde se inserta cada pagina.

## 9) Aviso de TypeScript con CSS (normal en este nivel)

Si ves este warning en Astro:

- "No se pueden encontrar declaraciones de modulo o tipo para '../styles/global.css'"

No significa que tu pagina este mal hecha. Es un tema de tipado del editor.

Solucion minima para limpiar el warning:

1. Crear un archivo `src/global.d.ts`.
2. Poner dentro: `declare module "*.css";`

Con eso TypeScript entiende imports CSS de efectos secundarios y desaparece el aviso.

## 10) Datos segun el entorno

- `import.meta.env.DEV` indica que Astro esta en desarrollo.
- En desarrollo, `fetch` obtiene los posts desde `json-server`.
- En produccion, importar `db.json` evita que el build dependa de `http://localhost:3000`.
