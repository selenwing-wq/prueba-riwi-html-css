# Valhalla — Landing Page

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
- Elementos semánticos: `header`, `nav`, `main`, `section`, `article`, `footer`.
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

Consultar `PROMPTS.md` para la declaración del uso puntual de IA. La implementación, adaptación, validación y defensa del código deben ser realizadas y comprendidas por el estudiante.

## Retos encontrados

Completar con los retos reales, cómo se diagnosticaron y cómo se resolvieron.