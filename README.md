#Valhalla  — Landing Page

> Landing page responsive para Valhalla , desarrollada como parte de la Prueba Técnica Frontend · Coder Junior.

## Información del proyecto

- **Nombre del proyecto:** valhalla-landing-victoria-acosta
- **Desarrollador/a:** Victoria Acosta
- **Clan:** Nakamoto
- **Cohorte:** 8
- **Repositorio:** https://github.com/vickycucu/valhalla-landing-victoria-acostaa
- **Sitio publicado:** https://vickycucu.github.io/valhalla-landing-victoria-acostaa/

## Descripción

Landing page de una sola página para Vortiq Systems, empresa enfocada en auditar la calidad y la seguridad del software de pequeñas y medianas empresas. La página presenta la propuesta de valor, información de la empresa, servicios, preguntas frecuentes, formulario de boletín y testimonios.

El proyecto está organizado en HTML semántico y CSS, con enfoque mobile-first y navegación mediante anclas dentro de `index.html`.

## Tecnologías

- HTML5 semántico.
- CSS3.
- Foundation 6.8.1 desde CDN para la estructura de rejilla solicitada en la excepción técnica.
- Google Fonts — Inter.
- Git y GitHub.
- GitHub Pages para publicación.

> **Nota de implementación:** el documento de la prueba contiene instrucciones que se contradicen respecto al uso de JavaScript y frameworks. Antes de entregar, documenta aquí la decisión realmente aplicada en el proyecto y verifica que coincida con lo acordado con el equipo evaluador. No declares funcionalidades que no estén implementadas.

## Estructura del repositorio

```text
valhalla-landing-victoria-acosta/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
```

Ajusta este árbol para que represente exactamente los archivos que existen en tu repositorio.

## Visualización

### Vista móvil — 375 px

![Captura de la landing en móvil (375 px)](assets/img/screenshot-mobile.png)

### Vista escritorio — 1440 px

![Captura de la landing en escritorio (1440 px)](assets/img/screenshot-desktop.png)

### Validación W3C

![Captura del resultado del validador W3C](assets/img/w3c-validation.png)

> Guarda las capturas en `assets/img/` con los nombres indicados o actualiza las rutas de las imágenes para que coincidan con tus archivos reales.

## Decisiones técnicas

1. **HTML semántico:** se utilizan elementos como `header`, `nav`, `main`, `section`, `article` y `footer` para describir la función de cada parte de la página. Esto facilita la comprensión de la estructura por navegadores, tecnologías de asistencia y otros desarrolladores.
2. **Foundation Grid:** se utiliza la rejilla `grid-x`, `cell` y `medium-6` para organizar el layout de acuerdo con la excepción técnica incluida en la prueba. Para los componentes y estilos propios se mantiene CSS específico del proyecto.
3. **Diseño responsive:** los estilos parten de pantallas pequeñas y se amplían mediante media queries. Se contempla el breakpoint corporativo de `913px`; los formularios, navegación, tarjetas y secciones deben revisarse en tamaños móviles y de escritorio.

## Accesibilidad y calidad

- Estructura de encabezados jerárquica.
- Textos alternativos descriptivos para imágenes informativas.
- Etiquetas asociadas a los campos de formulario.
- Enlaces con nombres comprensibles y destinos internos válidos.
- Estados de foco visibles para navegación con teclado.
- Contraste y legibilidad revisados.
- Validación HTML con el validador W3C: [añadir enlace o resultado real].

## Publicación en GitHub Pages

1. Sube el proyecto al repositorio público.
2. En GitHub, abre **Settings → Pages**.
3. Selecciona la rama de publicación y la carpeta raíz (`/root`), según la configuración del repositorio.
4. Guarda los cambios y espera a que GitHub Pages publique el sitio.
5. Comprueba que el enlace público cargue correctamente y reemplaza el marcador de enlace de la sección **Información del proyecto**.

## Flujo de trabajo Git

Se recomienda trabajar con ramas para separar cada funcionalidad y usar mensajes de commit descriptivos bajo una convención reconocible, por ejemplo:

- `feat: create semantic page structure`
- `feat: add responsive landing sections`
- `style: apply brand design tokens`
- `fix: improve mobile navigation layout`
- `docs: add project documentation`

Integra los cambios a la rama principal mediante Pull Requests y verifica el resultado antes de publicar.

## Plus realizados

- **Plus A — Framework CSS:** Bootstrap 5.3.3

## Retos encontrados y soluciones

- **Reto:** [Describe un problema real encontrado durante el desarrollo.]
  **Solución:** [Explica qué cambiaste y cómo comprobaste que funcionara.]
- **Reto:** [Describe otro problema real, si aplica.]
  **Solución:** [Explica la solución aplicada.]
## Retos encontrados y soluciones

- **Reto:** Durante la validación del código HTML en W3C se encontraron advertencias relacionadas con el uso de barras diagonales (`/`) al final de etiquetas vacías como `meta`, `link`, `input` e `img`.

  **Solución:** Se eliminaron las barras diagonales innecesarias de las etiquetas HTML, conservando su estructura y atributos. Posteriormente, se realizaron nuevamente las validaciones en W3C.

- **Reto:** Se presentó una dificultad con el nombre de la hoja de estilos CSS, ya que inicialmente estaba guardada como `styless.css`, mientras que el proyecto utilizaba la referencia `styles.css`.

  **Solución:** Se corrigió el nombre del archivo a `styles.css` y se verificó que la referencia en el HTML coincidiera con su ubicación dentro de la carpeta `css`.

- **Reto:** Fue necesario integrar los cambios realizados en la rama `Documentos` con la rama principal `main`.

  **Solución:** Se actualizaron los cambios de `main` mediante `git pull`, posteriormente se utilizó `git merge Documentos` para integrar ambas ramas y finalmente se preparó la publicación de los cambios en GitHub.
