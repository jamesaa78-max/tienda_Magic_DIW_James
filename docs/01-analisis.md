# 01 · Análisis y documentación inicial (RA1)

> **Plantilla.** Se entrega como **H1 el 26-nov-2026**. Cada apartado indica el criterio de evaluación (CE) que evidencia y qué se espera. Borra las notas en cursiva al rellenar.

## 1. Sector y empresas (CE 1a, 1b)

| Empresa | Características organizativas | Productos y servicios |
|---|---|---|
| **Asmodee** | Multinacional editorial y distribuidora, con diferentes estudios de desarrollo. | Juegos como *Dobble*, *Exploding Kittens* y *Star Wars: Unlimited*. |
| **Hasbro** | Gran empresa multinacional con diferentes divisiones de negocio. | Juegos de cartas como *Magic: The Gathering*. |
| **The Pokémon Company** | Empresa internacional que gestiona una franquicia mediante licencias y colaboraciones. | Juego de cartas coleccionables Pokémon, productos y eventos competitivos. |
| **Mattel** | Multinacional dedicada al diseño, fabricación y comercialización de juguetes y juegos. | Juegos de cartas como *UNO* y sus distintas versiones. |
| **Bandai Namco** | Grupo internacional con divisiones especializadas en entretenimiento y juegos de cartas. | *One Piece Card Game*, *Digimon Card Game* y *Dragon Ball Super Card Game*. |
| **Naipes Heraclio Fournier** | Empresa especializada en fabricación de naipes y productos tradicionales. | Barajas españolas, póker y cartas personalizadas. |

Asmodee es una empresa internacional dedicada a publicar y distribuir juegos de mesa y de cartas. Trabaja con estudios propios y colaboradores externos, comercializando sus productos en numerosos países.

Organigrama

```mermaid
flowchart TD
    CEO[Dirección General / CEO] --> CCO[Chief Commercial Officer]
    CEO --> Fin[Administración y Finanzas]
    CEO --> Prod[Departamento Editorial / Producción]
    
    CCO --> Ventas[Ventas Nacionales]
    CCO --> Export[Exportación / Licencias]
    CCO --> Mkt[Marketing y Comunicación]
    
    Prod --> Diseno[Diseño y Desarrollo de Juego]
    Prod --> Logistica[Logística y Distribución]
    
    Mkt --> Com[Gestión de Comunidad y Eventos]
```

## 2. Necesidades y oportunidades (CE 1c, 1d)

### Lista priorizada de necesidades demandadas

**Criterio de priorización:** Frecuencia de demanda en el canal especializado (tiendas y comunidades de juego) y su impacto directo en la decisión de compra y fidelización, según estudios sectoriales y análisis de tendencias.

| Prioridad | Necesidad | Justificación / Fuente |
| :--- | :--- | :--- |
| **1** | **Juego organizado y eventos competitivos** (torneos, ligas) | Es el motor de rotación de los TCG. Los espacios especializados lo identifican como servicio esencial para atraer y retener jugadores. |
| **2** | **Disponibilidad y acceso a stock** (producto sellado y cartas individuales) | La alta demanda provoca desabastecimiento en picos de lanzamiento, lo que genera frustración y pérdida de ventas. |
| **3** | **Comunidad y espacio físico para jugar** | El juego presencial es un factor clave de crecimiento; los jugadores buscan lugares donde socializar y desconectar de pantallas. |
| **4** | **Asesoramiento e iniciación** | La variedad de TCG y juegos de mesa requiere orientación para nuevos jugadores; las tiendas ofrecen soporte de iniciación como valor añadido. |
| **5** | **Contenido y herramientas digitales** (gestión de ligas, stock online) | La integración de tecnología en la experiencia del jugador (inscripciones, seguimiento de resultados) mejora la fidelización y la operativa del negocio. |

### Valoración de oportunidades de negocio (con datos cuantitativos)

1. **Crecimiento acelerado del mercado de TCG en España**
   - **Dato**: El mercado español de *Trading Card Games* (TCG) se valoró en **92,02 millones de USD en 2025** y se proyecta que alcance los **185,5 millones de USD en 2034**, con una **tasa de crecimiento anual compuesta (CAGR) del 8,1%** (2026-2034).
   - **Fuente**: Deep Market Insights (2026). *Spain Trading Card Game Market Size & Outlook*.

2. **Los juegos de cartas son la categoría de más rápido crecimiento en el sector juguetero español**
   - **Dato**: En 2025, la industria juguetera en España creció un 4%, pero la categoría de **juegos de cartas creció un 33%** respecto al año anterior, impulsada por el coleccionismo y el público *kidult*.
   - **Fuente**: Fournier, citando datos de Circana (2026). *2025, un año récord para los juegos de cartas*.

3. **El mercado global de TCG y el impulso del coleccionismo**
   - **Dato**: El mercado mundial de juegos de cartas coleccionables se estima en **9.200 millones de USD para 2026**, con previsión de alcanzar los **16.900 millones en 2035**. A nivel nacional, el mercado de juegos de mesa impulsado por los TCG ya supera los **140 millones de euros**, con un crecimiento anual cercano al **7%**.
   - **Fuente**: Deep Market Insights / Estimaciones del sector recogidas en *Jugamos Todos* (2026).

4. **Alta rotación y facturación local concentrada en torneos**
   - **Dato**: En zonas como Cartagena, los juegos de cartas (Magic, Pokémon, Dragon Ball) mueven una facturación estimada de **más de 1 millón de euros anuales** y congregan a unas **1.500 personas al mes** gracias a sus torneos.
   - **Fuente**: *La Verdad* (2026). *La moda de juegos de cartas... factura más de un millón de euros en Cartagena*.

## 3. Tipo de proyecto elegido (CE 1e)

*Qué proyecto das como respuesta y por qué, frente a otras alternativas.*

## 4. Requisitos y restricciones (CE 1f)

*Características que debe cumplir el proyecto, redactadas de forma **verificable** (no «debe ser rápido», sino «responde en menos de 2 s»). Parte de lo que has encontrado en [`01b-sota.md`](01b-sota.md).*

> **Guía.** Numera los requisitos **funcionales** como **RF-01, RF-02…** (qué hace el sistema) y los **no funcionales** como **RNF-01…** (cómo lo hace: rendimiento, seguridad, usabilidad, disponibilidad, accesibilidad). Las **restricciones** (plazo, presupuesto, tecnología obligatoria, normativa) como **REST-01…**. Cada requisito debe tener **una medida o una prueba**. Si aún no sabes cómo lo probarás, escribe «pendiente» y complétalo antes de H3.

| ID | Objetivo | Cómo se mide |
|---|---|---|
| OBJ-01 | Permitir a los usuarios crear y gestionar mazos de Magic: The Gathering seleccionando las cartas que poseen y las que necesitan comprar. | El usuario puede crear un mazo, añadir y eliminar cartas y diferenciar entre cartas disponibles y pendientes de compra. |
| OBJ-02 | Recomendar cartas adecuadas para completar los espacios vacíos de un mazo según las cartas seleccionadas y el arquetipo elegido. | Al dejar espacios vacíos, el sistema muestra recomendaciones relacionadas con el contenido del mazo y permite seleccionar cartas para completarlo. |
| OBJ-03 | Facilitar la compra de cartas mostrando los sobres en los que aparecen y sus precios. | El usuario puede consultar los sobres disponibles para conseguir una carta y visualizar sus precios. |
| OBJ-04 | Proporcionar una calculadora que estime la media de sobres necesarios para conseguir una carta según su rareza y el tipo de sobre. | La calculadora muestra una estimación numérica de sobres necesarios para cada rareza y tipo de sobre seleccionado. |


### Matriz de trazabilidad

*Une cada objetivo con sus requisitos, y estos con lo que los implementa y los comprueba. Se rellena por completo al final del proyecto; en H1 basta con **objetivo y requisito**.*

> **Guía.** Ejemplo ficticio: *OBJ-01 Gestionar citas → RF-02 Crear una cita → CU-03 → `POST /citas` → prueba P-07.* Cada RF y cada RNF de la tabla anterior debe aparecer aquí.

| Objetivo | Requisito |
|---|---|
| OBJ-01 Crear y gestionar mazos seleccionando cartas propias y cartas por comprar. | RF-01 Crear y gestionar mazos. RF-02 Seleccionar cartas propias y pendientes de compra. |
| OBJ-02 Recomendar cartas según el contenido del mazo, los espacios vacíos y el arquetipo. | RF-03 Recomendar cartas para completar mazos. RF-04 Seleccionar el arquetipo del mazo. |
| OBJ-03 Mostrar los sobres que contienen las cartas y sus precios. | RF-05 Consultar sobres disponibles y precios de las cartas. |
| OBJ-04 Calcular la media de sobres necesarios para conseguir una carta según su rareza. | RF-06 Calcular la probabilidad y la media estimada de sobres necesarios. |

## 5. Obligaciones fiscales, laborales y de prevención (CE 1g)

| Obligación | Por qué le toca al proyecto | Norma oficial | Estado |
|---|---|---|---|
| IVA | La tienda venderá cartas, sobres y productos físicos a cambio de dinero, por lo que deberá aplicar y declarar el IVA correspondiente a sus operaciones. | [Ley 37/1992, de 28 de diciembre, del Impuesto sobre el Valor Añadido, art. 4](https://www.boe.es/eli/es/l/1992/12/28/37/con). Consultado el 03-12-2026. | leído |
| IRPF | Al tratarse de un negocio gestionado por un autónomo, los beneficios obtenidos por la actividad económica deberán declararse en el IRPF. | [Ley 35/2006, de 28 de noviembre, del IRPF, art. 27](https://www.boe.es/eli/es/l/2006/11/28/35/con). Consultado el 03-12-2026. | leído |
| Facturación | La tienda deberá emitir y conservar las facturas o justificantes correspondientes a sus ventas y conservar las facturas de sus proveedores. | [Real Decreto 1619/2012, de 30 de noviembre, arts. 1 y 2](https://www.boe.es/eli/es/rd/2012/11/30/1619/con). Consultado el 03-12-2026. | leído |
| Alta del trabajador en la Seguridad Social | Al contratar a una persona para gestionar pedidos y atender a los clientes, el titular deberá solicitar su afiliación y alta en la Seguridad Social antes de que comience a trabajar. | [Real Decreto Legislativo 8/2015, de 30 de octubre, Ley General de la Seguridad Social, art. 139](https://www.boe.es/eli/es/rdlg/2015/10/30/8/con). Consultado el 03-12-2026. | leído |
| Contrato y registro de jornada | La persona contratada deberá disponer de un contrato laboral y la empresa deberá registrar diariamente su jornada de trabajo. | [Real Decreto Legislativo 2/2015, de 23 de octubre, Estatuto de los Trabajadores, arts. 8 y 34.9](https://www.boe.es/eli/es/rdlg/2015/10/23/2/con). Consultado el 03-12-2026. | sin leer: pendiente de comprobar los artículos |
| Prevención de riesgos laborales | El trabajador realizará tareas administrativas y de gestión utilizando ordenadores y pantallas. La empresa deberá evaluar los riesgos y garantizar unas condiciones de trabajo seguras. | [Ley 31/1995, de 8 de noviembre, de Prevención de Riesgos Laborales, arts. 14 y 16](https://www.boe.es/eli/es/l/1995/11/08/31/con) y [Real Decreto 488/1997, de 14 de abril, sobre pantallas de visualización](https://www.boe.es/eli/es/rd/1997/04/14/488). Consultados el 03-12-2026. | leído |
| Protección de datos (obligación adicional) | La web almacenará datos de clientes, como nombres, direcciones de envío, correos electrónicos y datos relacionados con sus cuentas y pedidos. | [Reglamento (UE) 2016/679 (RGPD)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) y [Ley Orgánica 3/2018, de Protección de Datos Personales y garantía de los derechos digitales](https://www.boe.es/eli/es/lo/2018/12/05/3/con). Consultados el 03-12-2026. | sin leer: pendiente de revisar |

## 6. Ayudas y subvenciones (CE 1h)

| Campo | Contenido |
|---|---|
| Convocatoria y código BDNS | Resolución de 1 de julio de 2026, de la Consejería de Ciencia, Industria y Empleo. Código BDNS: 916969. |
| Fuente y fecha de acceso | [Base de Datos Nacional de Subvenciones (BDNS)](https://www.infosubvenciones.es/bdnstrans/GE/es/convocatoria/916969) y [BOPA, 13 de julio de 2026](https://miprincipado.asturias.es/ast/bopa/disposiciones?_pa_sede_bopa_web_portlet_SedeBopaDispositionWeb_mvcRenderCommandName=%2Fdisposition%2Fdetail&p_p_id=pa_sede_bopa_web_portlet_SedeBopaDispositionWeb&p_p_lifecycle=0&p_r_p_dispositionDate=13%2F07%2F2026&p_r_p_dispositionReference=2026-05798&p_r_p_dispositionText=2026-05798). Consultados el 03-12-2026. |
| Quién puede pedirla | Personas físicas o jurídicas, agrupaciones, comunidades de bienes y otras entidades que tengan la consideración de PYME comercial y desarrollen su actividad en establecimientos comerciales situados en Asturias, con domicilio social y fiscal en el Principado. |
| Qué cubre | Entre otras actuaciones, la implantación del comercio electrónico, los sistemas integrados de gestión de la empresa y la mejora de la imagen digital. |
| Qué excluye | No se consideran subvencionables automáticamente todos los gastos tecnológicos. Deben ajustarse a las actuaciones y condiciones establecidas en las bases reguladoras y en la convocatoria. |
| Cuánto | Hasta el 50 % de la inversión subvencionable. El importe concreto depende de los gastos admitidos y de las condiciones de la convocatoria. |
| Plazo | Del 14 de julio de 2026 al 14 de agosto de 2026. |
| Cómo se pide | Mediante tramitación electrónica en la sede del Principado de Asturias, buscando el procedimiento AYUD0351T01. |
| Bases reguladoras | [Resolución de 26 de mayo de 2025, publicada en el BOPA de 10 de junio de 2025](https://sede.asturias.es/bopa/2025/06/10/2025-04492.pdf). |
| Estado | Cerrada. El plazo de solicitud terminó el 14 de agosto de 2026. |

## 7. Guion de trabajo (CE 1i)

*Fases, hitos y responsables del proyecto. Puede enlazar al tablero de GitHub Projects.*

| Fase | Fechas | Tareas principales | Responsable | Hito |
|---|---|---|---|---|
| 1. Análisis | 6-nov a 26-nov | Estudio de tiendas de Magic: The Gathering; identificación de requisitos y funcionalidades. | Yo; el tutor revisa | H1 - 26-nov |
| 2. Diseño | 26-nov a 10-dic | Diseño de interfaces; diseño de la base de datos y estructura de la aplicación. | Yo | — |
| 3. Planificación | 10-dic a 21-ene | Planificación del desarrollo; organización de tareas y análisis de riesgos. | Yo | H2 - 21-ene |
| 4. Implementación | 21-ene a 31-mar | Desarrollo del constructor de mazos; sistema de recomendaciones y catálogo de cartas. | Yo | — |
| 5. Pruebas | 1-abr a 23-abr | Pruebas de funcionalidades; detección y corrección de errores. | Yo | — |
| 6. Despliegue | 26-abr a 7-may | Publicación de la aplicación; configuración del entorno y documentación de uso. | Yo | H3 - 7-may |
| 7. Seguimiento y cierre | 11-feb a 18-jun | Seguimiento del proyecto; elaboración de la memoria y preparación de la defensa. | Yo; el tutor evalúa | — |

## 8. Glosario

*Una cosa, un nombre: define los términos del dominio y de tu proyecto, y anota los sinónimos que **no** vas a usar en ningún documento. Con **5 términos** basta; crece con el proyecto.*

| Término | Definición | Sinónimos que NO uso |
|---|---|---|
| [RELLENAR] | | |

---

## Criterios de evaluación de este documento (RA1, texto literal)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1b)** Se han caracterizado las empresas tipo indicando la estructura organizativa y las funciones de cada departamento.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **1g)** Se han determinado las obligaciones fiscales, laborales y de prevención de riesgos y sus condiciones de aplicación.
- **1h)** Se han identificado posibles ayudas o subvenciones para la incorporación de nuevas tecnologías de producción o de servicio que se proponen.
- **1i)** Se ha elaborado el guión de trabajo que se va a seguir para la elaboración del proyecto.
