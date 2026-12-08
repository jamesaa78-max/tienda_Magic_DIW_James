# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

### Tema 1. Consulta de cartas, productos y precios

| Qué he averiguado | Fuente | Fecha de acceso | Estado |
|---|---|---|---|
| Scryfall ofrece una API para consultar cartas de Magic. Su documentación también recomienda respetar los límites de peticiones y utilizar los datos masivos cuando se necesiten muchas consultas. Puede servir para buscar cartas, mostrar sus características e imágenes. | [Documentación de la API de Scryfall](https://scryfall.com/docs/api) y [FAQ sobre límites de acceso](https://scryfall.com/docs/faqs/i-m-having-trouble-accessing-the-scryfall-api-or-i-m-blocked-17) | 08-12-2026 | `leido` |
| MTGJSON recopila datos de cartas, ediciones y productos en formatos como JSON y CSV. Su modelo de carta incluye nombre, rareza, colores, coste de maná, edición, enlaces de compra y, cuando existe, relación con productos sellados. | [Documentación de MTGJSON: introducción](https://mtgjson.com/getting-started/) y [modelo de carta por edición](https://mtgjson.com/data-models/card/card-set/) | 08-12-2026 | `leido` |
| MTGJSON dispone de un modelo de edición que contempla configuraciones de sobres y productos sellados. Esto puede ayudar a relacionar cartas con tipos de producto, aunque habrá que comprobar la cobertura de cada edición. | [Modelo de edición de MTGJSON](https://mtgjson.com/data-models/set/) | 08-12-2026 | `leido` |

**Conclusión del tema:** se propone utilizar una fuente especializada para buscar cartas y otra estructura de datos que permita consultar ediciones, productos y relaciones con sobres. Los precios se mostrarán como referencias de la fuente disponible, indicando su fecha de actualización cuando sea posible. No se dará por hecho que todos los productos o precios están disponibles para todas las cartas.

### Tema 2. Composición y probabilidades de los sobres

| Qué he averiguado | Fuente | Fecha de acceso | Estado |
|---|---|---|---|
| Los sobres de Magic no tienen una composición idéntica en todas las ediciones. Wizards of the Coast explica la estructura de los Play Boosters y publica probabilidades para determinados espacios, que pueden variar entre colecciones. | [Wizards of the Coast: What Are Play Boosters?](https://magic.wizards.com/en/news/making-magic/what-are-play-boosters) | 08-12-2026 | `leido` |
| La guía oficial de productos distingue los tipos de sobres y resume sus características. Por ejemplo, los Play Boosters incluyen al menos una carta rara o de mayor rareza, mientras que los Collector Boosters tienen una composición distinta. | [Wizards of the Coast: Product Guide](https://magic.wizards.com/en/product-guide) | 08-12-2026 | `leido` |
| MTGJSON documenta configuraciones de sobres mediante hojas de cartas y pesos. Estos pesos permiten representar que unas cartas o grupos de cartas tienen más posibilidades de aparecer que otros. | [MTGJSON: modelo de hojas de sobres](https://mtgjson.com/data-models/booster/booster-sheet/) y [modelo de edición](https://mtgjson.com/data-models/set/) | 08-12-2026 | `leido` |

**Conclusión del tema:** la calculadora debe utilizar la composición y las probabilidades de la edición y del tipo de sobre seleccionados. No es correcto aplicar una probabilidad universal a todas las colecciones. Cuando no haya datos suficientes para una edición, se indicará que no se puede calcular una estimación fiable.


## 2. Viabilidad técnica (CE 2b)

### Decisión principal: tipo de aplicación

Se valoran tres alternativas para desarrollar la tienda y el constructor de mazos:

| Criterio | A. Aplicación web adaptable | B. Aplicación móvil nativa | C. Aplicación de escritorio |
|---|---|---|---|
| ¿La puedo desarrollar con los conocimientos del ciclo? | Es la alternativa más relacionada con el desarrollo web y permite aplicar HTML, CSS, JavaScript y tecnologías web. | Requiere aprender y mantener tecnologías específicas para móvil. | Requiere tecnologías de escritorio y una distribución distinta de la web. |
| Coste | Alojamiento web y, si se necesita, dominio. | Desarrollo, publicación y mantenimiento para las plataformas móviles. | Distribución, instalación y mantenimiento de la aplicación. |
| ¿Cubre los requisitos? | Sí. Permite crear mazos, consultar cartas, recomendar cartas y calcular probabilidades desde navegador. | Sí, mediante una aplicación instalada. | Sí, mediante una aplicación instalada. |
| Acceso desde distintos dispositivos | Desde ordenador, móvil o tableta con navegador. | Depende de las plataformas para las que se publique. | Principalmente desde los equipos compatibles en los que se instale. |
| Riesgo principal | Dependencia del navegador, del alojamiento y de los servicios externos de datos. | Mayor esfuerzo de desarrollo y publicación; riesgo de no completar todas las funciones. | Menor accesibilidad inmediata y esfuerzo adicional de distribución. |

### Decisión y motivo

**Se elige la alternativa A: aplicación web adaptable a móviles y ordenadores.**

La idea del proyecto es una tienda web que permita consultar cartas y productos de Magic y construir mazos. Una aplicación web permite acceder desde un navegador sin instalar un programa, se adapta a distintos tamaños de pantalla y encaja con los conocimientos de desarrollo web del ciclo. También permite desarrollar las funcionalidades por partes y probarlas durante el proyecto.

**Qué se pierde al elegirla:** no se dispone de una aplicación nativa instalada ni de algunas funciones propias del móvil, como las notificaciones del sistema en segundo plano. Además, algunas funciones dependerán de la disponibilidad y de los límites de los servicios externos de datos.

### Viabilidad de las funcionalidades

| Funcionalidad | Viabilidad | Condición o riesgo |
|---|---|---|
| Crear y editar mazos | Alta | Hay que definir el formato de mazo y las reglas de validación que se aplicarán. |
| Marcar cartas como disponibles o pendientes de compra | Alta | Se necesita guardar la selección del usuario y diferenciar ambos estados. |
| Recomendar cartas para espacios vacíos | Media-alta | Se puede empezar con reglas basadas en colores, coste de maná, tipos y sinergias sencillas. La calidad dependerá de los datos y de las reglas implementadas. |
| Elegir un arquetipo | Alta | La selección será opcional y se utilizará como criterio adicional de recomendación. |
| Consultar sobres y precios | Media | La relación entre una carta y un producto debe estar disponible en los datos. Los precios pueden estar incompletos, desactualizados o variar según el vendedor. |
| Calcular sobres necesarios | Media | Se necesitan probabilidades de aparición por edición y tipo de sobre. El resultado será una esperanza matemática, no una garantía de conseguir la carta. |


## 3. Partes del proyecto (CE 2c)

El proyecto se divide en cinco partes para organizar el desarrollo. Cada requisito funcional del análisis queda asociado, al menos, a una de ellas.

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| 1. Catálogo y consulta de cartas | Búsqueda de cartas, visualización de nombre, imagen, edición, rareza, colores, coste de maná y otros datos necesarios para construir el mazo. | RF-01, RF-02, RF-05, RF-06 |
| 2. Constructor y gestión de mazos | Creación y edición del mazo, selección de cartas, cantidades y diferenciación entre cartas que el usuario tiene y cartas que necesita comprar. También calcula los espacios que faltan para completar el tamaño de mazo elegido. | RF-01, RF-02 |
| 3. Recomendador y arquetipos | Selección opcional del arquetipo y propuesta de cartas para cubrir espacios vacíos. Las recomendaciones tendrán en cuenta las cartas seleccionadas, los colores, la curva de maná, los tipos y el número de huecos disponibles. | RF-03, RF-04 |
| 4. Productos, sobres y precios | Consulta de los productos sellados relacionados con una carta, cuando exista esa información, y visualización del precio de referencia y de la fuente. | RF-05 |
| 5. Calculadora de sobres | Selección de edición y tipo de sobre, consulta de la probabilidad de aparición de una rareza o carta y cálculo de la media estimada de sobres necesarios. | RF-06 |

### Criterio inicial para las recomendaciones

En la primera versión, las recomendaciones se realizarán mediante reglas y filtros, no mediante inteligencia artificial generativa. Se tendrán en cuenta:

- Los colores e identidad de color del mazo.
- El coste de maná y la curva de maná.
- Los tipos de carta y la función que pueden cumplir.
- Las cartas que ya están seleccionadas, para evitar recomendar duplicados innecesarios.
- El arquetipo elegido, si el usuario ha seleccionado uno.
- El número de espacios vacíos.

El sistema mostrará propuestas que el usuario podrá aceptar o descartar. La recomendación será orientativa: el usuario tendrá siempre la decisión final sobre las cartas que añade.

### Criterio inicial para la calculadora

Si la probabilidad de obtener una carta concreta en un sobre es `p`, y se supone que cada sobre es una apertura independiente con la misma probabilidad, la media teórica de sobres hasta conseguirla por primera vez es:

\[
E(N)=\frac{1}{p}
\]

Por ejemplo, si la probabilidad estimada de obtener una carta concreta fuese del 2 % por sobre, la media sería de 50 sobres. Esto **no significa** que al abrir 50 sobres se consiga necesariamente esa carta.

Para una rareza con varias cartas posibles, la calculadora tendrá que utilizar la probabilidad de la rareza y, si se quiere estimar una carta concreta, también la proporción que representa esa carta dentro del conjunto posible. Los espacios especiales, comodines, cartas foil y variantes pueden modificar el cálculo. Por ello, se utilizarán los datos específicos de cada edición cuando estén disponibles y se explicarán las limitaciones del resultado.

## 4. Objetivos y alcance (CE 2d)

### 4.1. Objetivos del proyecto y cómo se medirán

Se mantienen los cuatro objetivos definidos en el documento `01-analisis.md`.

| Objetivo | Cómo se mide |
|---|---|
| **OBJ-01.** Permitir a los usuarios crear y gestionar mazos de Magic: The Gathering seleccionando las cartas que poseen y las que necesitan comprar. | Prueba: crear un mazo, añadir y eliminar cartas, modificar cantidades y comprobar que las cartas propias y las pendientes de compra aparecen diferenciadas. |
| **OBJ-02.** Recomendar cartas adecuadas para completar los espacios vacíos de un mazo según las cartas seleccionadas y el arquetipo elegido. | Prueba: dejar espacios vacíos y comprobar que aparecen recomendaciones compatibles con los criterios del mazo. Cambiar el arquetipo debe modificar las recomendaciones cuando existan reglas aplicables. |
| **OBJ-03.** Facilitar la compra de cartas mostrando los sobres en los que aparecen y sus precios. | Prueba: consultar una carta con datos de producto disponibles y comprobar que se muestran los sobres relacionados y su precio de referencia. Si no hay datos, la aplicación debe indicarlo. |
| **OBJ-04.** Proporcionar una calculadora que estime la media de sobres necesarios para conseguir una carta según su rareza y el tipo de sobre. | Prueba: seleccionar una edición, un tipo de sobre y una rareza o carta; comprobar que se muestra una estimación numérica basada en la probabilidad disponible y que se informa de que no es una garantía. |

### 4.2. Qué entra en el proyecto

| Elemento incluido | Descripción |
|---|---|
| Aplicación web adaptable | Interfaz utilizable desde ordenador, tableta y móvil mediante navegador. |
| Catálogo de cartas | Búsqueda y consulta de información de cartas procedente de fuentes de datos externas. |
| Constructor de mazos | Crear y editar un mazo, añadir o quitar cartas y gestionar sus cantidades. |
| Control de colección | Marcar qué cartas tiene el usuario y cuáles necesita conseguir. |
| Recomendaciones | Mostrar propuestas para los espacios vacíos mediante criterios y reglas definidos en el proyecto. |
| Arquetipos | Permitir elegir un arquetipo de forma opcional y utilizarlo como criterio del recomendador. |
| Consulta de productos | Mostrar sobres relacionados con una carta cuando la fuente de datos permita establecer esa relación. |
| Precios de referencia | Mostrar el precio disponible, su moneda, fuente y fecha de actualización cuando esos datos estén disponibles. |
| Calculadora probabilística | Estimar la media de sobres necesarios a partir de las probabilidades conocidas para la edición y el tipo de sobre. |
| Avisos de limitaciones | Informar cuando falten datos, no exista una relación con productos o la estimación no pueda calcularse con fiabilidad. |

### 4.3. Qué no entra en el proyecto

| Elemento excluido | Motivo |
|---|---|
| Venta directa y cobro dentro de la web | Integrar una pasarela de pago, gestionar cobros y resolver los aspectos legales y de seguridad aumentaría demasiado el alcance. La primera versión podrá mostrar enlaces o referencias a vendedores externos si los datos los proporcionan. |
| Gestión real de almacén, stock y envíos | El objetivo principal es ayudar a construir mazos y localizar productos, no gestionar una tienda física ni su logística. |
| Garantizar que una carta aparezca en un número concreto de sobres | La apertura depende del azar. La calculadora ofrece una media matemática y no una promesa de obtención. |
| Recomendaciones mediante inteligencia artificial generativa | Se prioriza un recomendador basado en reglas, más sencillo de implementar, probar y justificar dentro del tiempo disponible. |
| Aplicaciones nativas para Android o iOS | Se desarrollará una única aplicación web adaptable para reducir el trabajo de implementación y mantenimiento. |
| Mercado entre usuarios, intercambios y compraventa de segunda mano | Requeriría perfiles, mensajería, pagos, moderación y mecanismos adicionales de confianza. |
| Garantizar precios o disponibilidad en tiempo real de todos los vendedores | Las fuentes externas pueden actualizarse con retraso o no cubrir todos los productos. Se mostrarán datos de referencia y su procedencia. |
| Compatibilidad automática con todos los formatos y reglas de torneo | Se priorizará el constructor y las funciones descritas. La validación completa de legalidad, listas de prohibidas y reglas de cada formato queda fuera de la primera versión, salvo que se incorpore expresamente más adelante. |

### 4.4. Límites y supuestos

- El proyecto se centra exclusivamente en *Magic: The Gathering*.
- La información de cartas, ediciones, sobres y precios dependerá de las fuentes externas disponibles y de sus condiciones de uso.
- Una carta puede tener varias ediciones, acabados o versiones. Cuando sea posible, se distinguirá la impresión concreta para evitar mezclar precios o productos.
- La relación entre una carta y un sobre no implica que la carta esté garantizada en ese sobre.
- La calculadora utilizará probabilidades específicas de edición y producto cuando existan. Si no existen, no inventará porcentajes.
- Las recomendaciones son sugerencias y no garantizan que un mazo sea competitivo.
- Los objetivos y requisitos de `01-analisis.md` se mantienen. Si durante el desarrollo se modifica alguno, también se actualizará el documento de análisis.

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["Usuario / jugador"]
    A["Tienda web y constructor de mazos de Magic"]
    S["Scryfall API"]
    M["MTGJSON"]
    V["Vendedores externos"]

    U -->|"Busca cartas, crea mazos, indica su colección y consulta recomendaciones"| A
    A -->|"Muestra cartas, mazos, productos, precios y estimaciones"| U

    A -->|"Solicita datos de cartas e información de consulta"| S
    S -->|"Devuelve datos e imágenes de cartas"| A

    A -->|"Consulta ediciones, productos, datos de sobres y probabilidades disponibles"| M
    M -->|"Devuelve datos estructurados y precios disponibles"| A

    U -->|"Accede a enlaces de compra"| V
    V -->|"Muestra la ficha del producto y sus condiciones de compra"| U
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
