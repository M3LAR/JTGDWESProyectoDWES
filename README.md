# JTGDWESProyectoDWES

Portal estático del módulo DWES (HTML/CSS/PDF) con el índice de prácticas.

## Ejecutar en local

Sirve la carpeta con cualquier servidor estático. El índice original es
`indexProyectoDWES.php`, pero es HTML puro; en el despliegue se genera un
`index.html` equivalente.

## Despliegue en homelab

- URL: `https://dwes.m3lar.com`
- Caddy sirve el sitio directamente desde `/srv/apps/dwes-proyectos/current`.
- No usa PHP, base de datos ni contenedor.
- El despliegue automático usa GitHub Actions + runner self-hosted + `deploy@dwes-proyectos.service`.

Workflows:

- `.github/workflows/ci.yml`: comprobación básica del sitio.
- `.github/workflows/deploy.yml`: empaqueta el sitio con `index.html` y despliega en
  `master` o manualmente.

Nota: algunos enlaces del índice apuntan a proyectos hermanos que no forman parte
de este repositorio.
