Infografía Interactiva: Trucha Arcoíris (Oncorhynchus mykiss)
Proyecto de visualización de datos académicos sobre la optimización del crecimiento y nutrición de la trucha arcoíris en acuicultura. Las cifras y gráficos permanecen ocultos hasta que el usuario interactúa con cada tarjeta (hover o clic), siguiendo el modelo RISEN de infografías interactivas.

Autora
Andrea Micaela De los Rios Quintana

Fuente bibliográfica
Gomez Mulluni, Y. D. (2017). Crecimiento de trucha arcoíris (Oncorhynchus mykiss) en jaulas flotantes en la etapa de engorde. Repositorio UNA-PUNO.

http://repositorio.unap.edu.pe/handle/UNAP/6438

Estructura del proyecto
proyecto-trucha/
├── index.html ← Archivo principal (contiene CSS + JS embebidos)
└── README.md ← Este archivo

text

|:-----:|-------|--------------------|-----------------|
| **e** | Trucha Arcoíris | Pez con bandas arcoíris (rojo, naranja, verde, azul) | *Oncorhynchus mykiss* |
| **a** | Impacto en el Crecimiento | Gráfico ascendente con flecha y silueta de pez | 250–350 g en ciclo de engorde |
| **b** | Proteínas y Grasas | Doble hélice proteica con gotas de lípidos | 40–50% proteína cruda en dieta |
| **d** | Vitaminas / Minerales | Rayo con centellas (símbolo de energía) | 12+ micronutrientes esenciales |
| **f** | Alimentación Clave | Langostino con antenas y patas | Especie carnívora, langostino como fuente proteica |
| **c** | Alternativas Sostenibles | Escudo con hoja interior (protección y sostenibilidad) | 30% reducción de harina de pescado |
| **j** | Ración de Alimentos | Cuenco con gránulos y marcas de medición | 3–5% del peso corporal diario |
| **g** | Frecuencia Diaria | Reloj con manecillas y marcas cardinales | 2–6 veces al día según fase |
| **h** | Temperatura Óptima | Termómetro con bulbo, mercurio y escala | 9–14 °C rango ideal |
| **i** | Impacto Económico | Moneda con `$` y brote de hoja (economía sostenible) | 70% gasto de producción |

---

## Interacciones

| Dispositivo | Acción | Resultado |
|-------------|--------|-----------|
| Escritorio | Hover sobre tarjeta | Revela el dato (sombra interior + cifra + barra) |
| Escritorio | Clic sobre tarjeta | Fija/destiqueta la tarjeta abierta |
| Móvil | Tocar tarjeta | Abre la tarjeta (cierra las demás, acordeón) |
| Cualquiera | Tecla `Enter` o `Espacio` | Equivalente al clic (accesibilidad por teclado) |

La barra de progreso inferior registra cuántos de los 10 datos han sido revelados. Al completar los 10, cambia a verde con el mensaje "Todos los datos revelados".

---

## Efectos CSS implementados

- **Efecto #15 — Tarjetas de la misma altura y crecimiento**: Todas las tarjetas comparten `min-height: 210px` y crecen con `transform: scale(1.05)` al interactuar.
- **Efecto #39 — Sombra interior para revelado**: El contenido oculto usa `box-shadow: inset` azulado (verde en la tarjeta económica) que crea la sensación de profundidad al revelarse, combinado con transición de `max-height`.

---

## Paleta de colores

Se usa estrictamente una paleta de 3 colores + blanco:

| Variable | Color | Uso |
|----------|-------|-----|
| `--rosita-bajo` | `#FCE4EC` | Fondo principal del cuerpo y hover de tarjetas |
| `--azul-claro` | `#3498DB` | Bordes, iconos, barras de progreso, textos principales |
| `--azul-profundo` | `#1A5276` | Títulos, cifras estadísticas, footer |
| `--verde-dinero` | `#2ECC71` | Tarjeta de impacto económico (variante visual) |
| `--blanco` | `#FFFFFF` | Fondo de tarjetas y footer |

---

## Responsive (Mobile First)

| Breakpoint | Columnas | Comportamiento |
|------------|----------|----------------|
| Base (< 540px) | 1 | Stack vertical completo |
| ≥ 540px | 2 | Grid de 2 columnas |
| ≥ 1100px | 5 | Grid de 5 columnas (2 filas de 5) |

---

## Accesibilidad

- Todas las tarjetas tienen `tabindex="0"` y `aria-label` descriptivo.
- `:focus-visible` muestra un outline azul de 3px para navegación por teclado.
- La barra de progreso usa `aria-live="polite"` para anunciar cambios a lectores de pantalla.
- `prefers-reduced-motion: reduce` desactiva todas las animaciones y transiciones.

---

## Tecnologías

- **HTML5** semántico (`<header>`, `<main>`, `<article>`, `<footer>`)
- **CSS puro** (Vanilla CSS, sin frameworks como Bootstrap o Tailwind)
- **JavaScript** vanilla (sin dependencias, cargado con `defer`)
- **Google Fonts**: Montserrat (pesos 400, 700, 900)
- **SVG inline**: Los 10 iconos están embebidos directamente en el HTML

---

## Datos externos (preparado para futuro uso)

El archivo contiene una función `cargarDatosExternos()` comentada en el bloque `<script>`, lista para conectarse a un archivo JSON externo cuando se disponga de uno. El formato esperado es:

```json
[
    { "id": "e", "valor": "1",          "contexto": "Oncorhynchus mykiss" },
    { "id": "a", "valor": "250-350g",   "contexto": "Peso alcanzable en ciclo de engorde" },
    { "id": "b", "valor": "40-50%",     "contexto": "Proteína cruda en dieta de engorde" },
    { "id": "d", "valor": "12+",        "contexto": "Micronutrientes esenciales en la dieta" },
    { "id": "f", "valor": "Carnívora",  "contexto": "Langostino como fuente proteica principal" },
    { "id": "c", "valor": "30%",        "contexto": "Reducción de harina de pescado en dieta" },
    { "id": "j", "valor": "3-5%",       "contexto": "Del peso corporal diario" },
    { "id": "g", "valor": "2-6",        "contexto": "Veces al día según fase" },
    { "id": "h", "valor": "9-14°C",     "contexto": "Rango ideal para crecimiento" },
    { "id": "i", "valor": "70%",        "contexto": "Gasto de Producción" }
]
Para activarlo, descomentar la llamada a cargarDatosExternos() al final del script y colocar el archivo JSON en la ruta indicada (por defecto datos/trucha-datos.json).

Licencia
Proyecto académico con fines educativos.
```