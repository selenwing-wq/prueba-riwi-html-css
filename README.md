# Proyecto Valhalla — Landing Page

REALIZADO POR: FELIPE JARAMILLO GONZALEZ
CLAN: CLAN TURING
COHORTE: 8

Landing page de una sola página para Valhalla, startup de Medellín enfocada en auditar la calidad y seguridad del software de pymes latinoamericanas.

## Objetivo

Construir una página accesible, semántica y responsive, utilizando HTML5 y CSS propio, y publicarla mediante GitHub Pages.

## Secciones

- Encabezado y navegación interna.
- Hero con el texto oficial y formulario de correo.
- Nosotros.
- Servicios.
- Preguntas frecuentes.
- Testimonios con indicadores de navegación sin JavaScript.
- Pie de página.
- Plus A: sección de precios con Tailwind CSS v3 (si se mantiene en la entrega).

> Nota: el DOCX entregado especifica el texto oficial del encabezado, Hero y footer, y los enlaces/IDs de testimonios. No incluye el contenido detallado de Nosotros, Servicios, FAQ ni las citas de testimonios. El contenido de esas secciones en esta práctica es provisional y debe sustituirse por el Anexo A o por los textos oficiales si se entregan por separado.

## Tecnologías

- HTML5 semántico.
- CSS3 vanilla para el core.
- Flexbox y CSS Grid.
- Media Queries con enfoque mobile-first.
- Google Fonts: Inter.
- Tailwind CSS v3 por CDN únicamente para el Plus A (si está permitido y se implementa).

## Estructura

```text
prueba-riwi-html-css/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── images/
│   └── icons/
├── README.md
└── PROMPTS.md
```

## Sistema de diseño

| Token | Valor |
|---|---|
| `--color-bg` | `#0D121C` |
| `--color-surface` | `#1C2333` |
| `--color-footer` | `#1E293B` |
| `--color-accent` | `#D6F98A` |
| `--color-text` | `#FFFFFF` |
| `--color-muted` | `#8A93A6` |
| `--color-on-accent` | `#0D121C` |
| `--color-error` | `#FF6B6B` |

Tipografía Inter, pesos 400, 500, 600 y 700. Radio píldora de 999px y radio de tarjeta de 24px.

## Responsive

El CSS es mobile-first:
- Base para pantallas desde 320px.
- `min-width: 640px`: ajustes de navegación, formulario y tarjetas.
- `min-width: 900px`: composición de escritorio y tres columnas.

Verificar también anchos de 320px, 375px, 768px, 1024px y 1440px.

## Accesibilidad

- `lang="es"`, charset UTF-8 y viewport.
- Un `h1` principal y jerarquía de encabezados.
- Elementos semánticos: `header`, `nav`, `main`, `section`, `article`, `2.footer`.
- Texto alternativo en imágenes informativas.
- Etiqueta `label` asociada al input del correo.
- Estados `:focus-visible` y controles nativos.
- Preguntas frecuentes con `details` y `summary`.
- Indicadores de testimonios como enlaces a IDs internos.
- No se utiliza JavaScript propio.

## Decisiones técnicas

1. Se utilizan etiquetas semánticas para que la estructura describa el propósito de cada bloque y mejore la navegación asistida.
2. Flexbox se usa para alinear navegación y contenido del footer; Grid se usa para componer hero, servicios y testimonios en columnas.
3. El menú permanece visible y se reorganiza con CSS; las preguntas frecuentes usan `details/summary` y los testimonios se navegan mediante enlaces ancla y `scroll-snap`, sin JavaScript.

## Git y GitHub

Estrategia sugerida:
- `main`: versión estable/publicable.
- `feature/...`: una rama por bloque funcional.
- Pull Request de cada rama hacia `main`.
- Commits con Conventional Commits.

## Publicación

1. Subir el proyecto a un repositorio público de GitHub.
2. Abrir Settings → Pages.
3. Seleccionar Deploy from a branch.
4. Elegir `main` y `/ (root)`.
5. Guardar y esperar la URL publicada.
6. Probar enlaces, imágenes y responsive en la URL pública.

## Formularios y limitaciones

El formulario de correo utiliza validación HTML nativa. El proyecto no tiene backend, por lo que no almacena ni procesa suscripciones.

## Uso de IA

Declaro que hice uso de la IA, para ver los casos de uso favor consultar 'PROMPTS.md'. La implementación, adaptación, validación y defensa del código sera realizadas y comprendidas por el estudiante.

## Retos encontrados

Complete todod los retos reales menos los opcionales de Tailwind y Bootstrap, en los archivos 'index.html' y 'styles.css' se diagnosticaron y se inclyo en el texto al inicio de casa sesion cómo se resolvieron.


## Secciones de la landing page

La página está construida en un solo archivo HTML y se divide en diferentes secciones para organizar la información y facilitar la comprension y navegación.

### 1. Encabezado — Header (`#home`)

Es la parte superior de la página.

Contiene:

- El logotipo de texto Valhalla.
- El menú de navegación.
- Los enlaces para ir a las diferentes secciones.

Los enlaces utilizan identificadores internos (`href="#id"`), permitiendo navegar sin crear otras páginas HTML.

### 2. Sección principal — Hero

Es la primera sección que encuentra el visitante y presenta la propuesta de valor de Valhalla.

Contiene:

- Un título principal (`h1`) con una parte destacada en color lima.
- Una descripción de los servicios de la empresa.
- Un formulario con campo de correo electrónico.
- Un botón llamado "Suscribirme".
- Un elemento gráfico decorativo relacionado con la revisión de software.

El campo de correo utiliza `type="email"` y `required` para aprovechar la validación nativa del navegador.

**Nota:** el formulario es demostrativo. No almacena ni envía información a un servidor porque el proyecto no tiene backend.

### 3. Sección Nosotros (`#about`)

Presenta información general sobre Valhalla y su propósito.

Contiene:

- Una imagen representativa del equipo.
- Un título sobre la importancia del software seguro.
- Una descripción de la empresa.
- Un enlace para conocer los servicios.

Esta sección utiliza una distribución visual que combina imagen y texto.

### 4. Sección Servicios (`#services`)

Presenta los principales servicios que ofrece Valhalla mediante tarjetas.

Se incluyen tres servicios:

- **Auditoría de código:** revisión de la calidad del código e identificación de oportunidades de mejora.
- **Evaluación de seguridad:** identificación de riesgos que pueden afectar la seguridad del producto.
- **Calidad de software:** recomendaciones para fortalecer la confiabilidad del software.

Cada servicio se presenta mediante una tarjeta independiente con un enlace hacia la sección de preguntas frecuentes.

### 5. Preguntas frecuentes — FAQ (`#faq`)

Esta sección responde algunas dudas que pueden tener los visitantes sobre los servicios de Valhalla.

Se implementa mediante las etiquetas HTML `<details>` y `<summary>`.

Estas etiquetas permiten mostrar y ocultar las respuestas utilizando las funcionalidades nativas del navegador, sin necesidad de JavaScript.

### 6. Sección Testimonios (`#testimonials`)

Presenta tres tarjetas con testimonios de ejemplo relacionados con la calidad, la seguridad y la confiabilidad del software.

Cada tarjeta utiliza un elemento `<article>` y tiene un identificador propio:

- `#testimonial-1`
- `#testimonial-2`
- `#testimonial-3`

La navegación entre testimonios se realiza mediante tres indicadores circulares que enlazan directamente con cada tarjeta.

El desplazamiento horizontal y el comportamiento visual se implementan con CSS, utilizando `scroll-snap`, sin JavaScript.

### 7. Sección Precios (`#pricing`) — Plus A

Es una sección adicional desarrollada con Tailwind CSS v3 mediante CDN.

Presenta tres planes de servicio:

| Plan | Precio mensual |
|---|---:|
| Básico | 40 USD |
| Pro | 70 USD |
| Empresa | 110 USD |

Cada plan incluye tres beneficios y un botón que dirige a la sección de preguntas frecuentes (`#faq`).

El plan Pro se diferencia visualmente mediante un borde destacado y la etiqueta "Más popular".

La distribución utiliza clases de Tailwind para organizar las tarjetas en una columna en dispositivos pequeños y en tres columnas en pantallas medianas o grandes.

### 8. Pie de página — Footer

Es la sección final de la página.

Contiene:

- El logotipo de Valhalla.
- El texto de derechos reservados: `© 2026 Valhalla. Todos los derechos reservados.`
- Enlaces a Nosotros, Servicios y Testimonios.
- Un enlace "Volver arriba ↑" que dirige al identificador `#home`.

### Navegación entre secciones

La navegación se realiza mediante enlaces internos de HTML.

Cada enlace utiliza el atributo `href` con el identificador de la sección correspondiente.

Esto permite mantener toda la información dentro de un único archivo `index.html`, cumpliendo la condición de una landing page de una sola página.

## Sistema de diseño y estilos responsive

El diseño visual de Valhalla utiliza una apariencia moderna y tecnológica, con fondos oscuros, elementos destacados en color lima y una tipografía clara.

Los estilos principales están definidos en 'css/styles.css', utilizando variables CSS para mantener la consistencia visual.

### 1. Organización con Flexbox

Flexbox se utiliza para organizar elementos en una dimensión, ya sea horizontal o vertical.

Se aplica principalmente en:

- Encabezado y navegación.
- Grupos de botones.
- Distribución de elementos dentro de tarjetas.
- Alineación de contenido.
- Elementos del pie de página.

Propiedades utilizadas:

- `display: flex`
- `justify-content`
- `align-items`
- `gap`
- `flex-direction`
- `flex-wrap`

### 2. Organización con CSS Grid

CSS Grid se utiliza para distribuir elementos en filas y columnas.

Se aplica principalmente en las secciones que necesitan organizar varias tarjetas o bloques de contenido.

Entre sus propiedades se encuentran:

- `display: grid`
- `grid-template-columns`
- `gap`
- `align-items`

Esto permite adaptar la distribución de los elementos según el espacio disponible.


### 3. Estados e interacciones visuales

Se utilizan pseudoclases y transiciones CSS para mejorar la experiencia de navegación.

Entre ellas:

- `:hover`: cambia la apariencia de los elementos cuando el usuario pasa el cursor.
- `:focus-visible`: permite identificar visualmente el elemento que recibe el foco mediante el teclado.
- `:invalid`: permite identificar valores que no cumplen la validación del formulario.
- `transition`: suaviza determinados cambios visuales.

También se utiliza `scroll-snap` en la sección de testimonios para facilitar el desplazamiento entre tarjetas.

## Decisiones técnicas y compatibilidad en movimiento reducido

El proyecto utiliza elementos semánticos de HTML5 y diferentes recursos de CSS para mejorar la navegación, la comprensión del contenido y la experiencia de los usuarios.



### 1. Decisiones técnicas

Durante el desarrollo se tomaron las siguientes decisiones:

**Decisión 1. Utilizar etiquetas semánticas en lugar de utilizar solamente div.**

Se eligieron etiquetas como `header`, `nav`, `main`, `section`, `article` y `footer` porque describen la función de cada parte de la página.

Esto permite organizar mejor el HTML y facilita su mantenimiento y comprensión.

**Decisión 2. Utilizar Flexbox y CSS Grid según el tipo de distribución.**

Se utiliza Flexbox cuando los elementos necesitan organizarse principalmente en una fila o columna, como ocurre en la navegación y en la alineación de componentes.

Se utiliza CSS Grid cuando es necesario distribuir varios elementos en filas y columnas, como ocurre en las tarjetas de contenido.

Esta combinación permite crear diseños ordenados y adaptables.

**Decisión 3. Resolver las interacciones sin JavaScript.**

La navegación se implementa mediante enlaces internos que apuntan a identificadores de las secciones.

Las preguntas frecuentes utilizan `details` y `summary`, mientras que los testimonios utilizan enlaces internos y desplazamiento con CSS.

De esta manera se cumplen los requisitos de interacción sin desarrollar JavaScript propio.

### 2. Compatibilidad y movimiento reducido

Se utilizan estilos responsive para adaptar la página a diferentes dispositivos.

También se contempla la preferencia del sistema operativo para reducir animaciones mediante `prefers-reduced-motion`, evitando movimientos innecesarios para los usuarios que tengan activada esta opción.

### 3. Validación del código

Se debe comprobar que el HTML tenga una estructura válida y que los enlaces internos funcionen correctamente.

Para esta revisión se puede utilizar el validador oficial del W3C:

https://validator.w3.org/

La validación permite identificar errores de estructura, etiquetas mal utilizadas y problemas que deben corregirse antes de publicar el proyecto.

## Correccion de errores y modificacion del carrusel

Se corrigieron algunos errores buscados minuciosamente y con ayuda de mis notas y plantillas

Se corrigio el carrusel con ayuda de la IA