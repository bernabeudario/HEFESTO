# Metodología HEFESTO: construcción de Modelos Dimensionales

Construir un Modelo Dimensional desde cero demanda mucho esfuerzo, porque suele abordarse como una secuencia de tareas técnicas que no siempre siguen una lógica coherente e integrada, con repeticiones y pérdida de tiempo.

HEFESTO tiene por objetivo facilitar ese trabajo: parte de las necesidades de información de los usuarios y las traduce, paso a paso, en un diseño que las satisface, de modo que cada decisión pueda explicarse y defenderse. Su nombre evoca a Hefesto, el dios griego de la construcción y el fuego, y su logotipo es el siguiente:

![Logotipo de HEFESTO](HEFESTO_logo.jpg)

La metodología se sustenta en una extensa investigación, en la comparación de los enfoques existentes y en la experiencia acumulada en el diseño e implementación de Modelos Dimensionales. Su versión inicial se publicó en 2007 y desde entonces se encuentra en continua evolución y se nutre de los feedbacks de quienes la han aplicado en diversos países y con diversos fines.

HEFESTO es compatible con cualquier ciclo de vida de desarrollo de software y favorece la entrega temprana de una primera implementación que cubra una parte de las necesidades, con el fin de demostrar el valor del Modelo Dimensional y motivar a los usuarios a adoptarlo. Además, es independiente de la tecnología y la arquitectura de datos utilizadas en su implementación.

El desarrollo se organiza en tres pasos: el análisis de los requerimientos de negocio, el análisis de las fuentes de datos y el diseño del modelo lógico dimensional. Cada uno se acompaña de un caso práctico, que ilustra los resultados esperados y los conceptos presentados.

Esta metodología se publica de forma abierta y gratuita, con el propósito de compartir el conocimiento: puede copiarse y distribuirse citando la autoría, sin fines comerciales y sin modificaciones, según la licencia Creative Commons BY-NC-ND 4.0 (ver Licencia).

La versión actualizada de esta metodología se mantiene únicamente en dos sitios:
- Medium: https://medium.com/@dariobernabeu/metodologia-hefesto-construccion-de-modelos-dimensionales-0b9c09223db3
- GitHub: https://github.com/bernabeudario/HEFESTO

![Logotipo de HEFESTO](HEFESTO_portada.jpg)

# Índice

- [Comparación con otras metodologías](#comparación-con-otras-metodologías)
- [Antes de empezar](#antes-de-empezar)
- [Empresa analizada](#empresa-analizada)
- [Pasos de la metodología HEFESTO](#pasos-de-la-metodología-hefesto)
- [Paso 1) Análisis de Requerimientos de Negocio](#paso-1-análisis-de-requerimientos-de-negocio)
  - [1.1) Formulación de Preguntas de Negocio](#11-formulación-de-preguntas-de-negocio)
  - [1.2) Identificación de Indicadores y Perspectivas](#12-identificación-de-indicadores-y-perspectivas)
  - [1.3) Elaboración del Modelo Conceptual Inicial](#13-elaboración-del-modelo-conceptual-inicial)
- [Paso 2) Análisis de las Fuentes de Datos](#paso-2-análisis-de-las-fuentes-de-datos)
  - [2.1) Mapeo Origen–Modelo](#21-mapeo-origenmodelo-source-to-model-mapping)
  - [2.2) Selección de Datos de las Perspectivas](#22-selección-de-datos-de-las-perspectivas)
  - [2.3) Ampliación del Modelo Conceptual](#23-ampliación-del-modelo-conceptual)
- [Paso 3) Diseño del Modelo Lógico Dimensional](#paso-3-diseño-del-modelo-lógico-dimensional)
  - [3.1) Selección del Tipo de Esquema](#31-selección-del-tipo-de-esquema)
  - [3.2) Diseño de las Tablas de Dimensiones](#32-diseño-de-las-tablas-de-dimensiones)
  - [3.3) Diseño de las Tablas de Hechos](#33-diseño-de-las-tablas-de-hechos)
  - [3.4) Ensamblaje del Modelo Lógico](#34-ensamblaje-del-modelo-lógico)
- [Siguientes pasos: implementación del modelo dimensional](#siguientes-pasos-implementación-del-modelo-dimensional)
- [Historial de cambios](#historial-de-cambios)
- [Licencia](#licencia)

# Comparación con otras metodologías

En el diseño de Data Warehouses y Modelos Dimensionales existen dos enfoques de referencia: el de Bill Inmon y el de Ralph Kimball. Inmon propone un enfoque descendente (_top-down_), basado en un repositorio corporativo normalizado del que se derivan los Data Marts. Kimball propone un enfoque ascendente (_bottom-up_), basado en Data Marts dimensionales que se integran mediante dimensiones conformadas (arquitectura de bus). HEFESTO no compite con ellos en el terreno de la arquitectura, sino que aporta lo que ambos dejan abierto: un camino ordenado, desde las necesidades del negocio hasta el modelo lógico dimensional.

## Puntos fuertes de HEFESTO

- **Frente a Inmon:** no exige modelar toda la organización antes de entregar valor. El alcance lo definen las Preguntas de Negocio, por lo que el primer modelo llega más rápido y con menor inversión inicial.
- **Frente a Kimball:** Kimball indica qué decisiones tomar, pero no cómo llegar a ellas. HEFESTO las guía paso a paso, parte de preguntas formuladas en lenguaje de negocio (sin exigir partir de un proceso ya identificado) y representa de forma visual el resultado del análisis mediante el Modelo Conceptual.
- **Frente a ambos:** el proceso es explícito, repetible y documentado en cada paso, por lo que resulta fácil de aplicar para quien se inicia y permite a un equipo trabajar con un criterio común. Además, la trazabilidad entre pregunta, indicador, perspectiva y fuente permite justificar cada decisión de diseño.
- **Vigencia:** las propuestas de Inmon y Kimball se formularon en la década de 1990 y sus obras de referencia datan de mediados de los 2000 (Inmon) y de 2013 (Kimball, *The Data Warehouse Toolkit*, tercera edición). HEFESTO, en cambio, se publica de forma abierta y se enriquece de forma continua con los aportes de la comunidad, por lo que incorpora con mayor facilidad las prácticas actuales.
- **Independencia de la arquitectura:** las propuestas de Inmon y Kimball fueron pensadas para arquitecturas Data Warehouse, en una época en la que otras arquitecturas de datos como el Data Lakehouse no existían. HEFESTO produce un Modelo Dimensional independiente de la implementación.

# Antes de empezar

La metodología debe centrarse en cada proceso de negocio por separado, es decir, aplicarse de forma independiente a cada uno de ellos. Si, por ejemplo, se analizan dos procesos de negocio, como *Ventas* y *Compras*, deberá aplicarse una vez por cada proceso, y se obtendrá un Modelo Dimensional para cada uno. Si luego se quieren analizar en conjunto, esos modelos pueden integrarse en un Esquema Constelación (ver 3.1).

Antes de aplicar la metodología conviene tener presentes los siguientes conceptos del modelado dimensional, que se usan a lo largo del documento:

- **Modelo Dimensional:** forma de estructurar los datos en Tablas de Dimensiones y de Hechos, o también en Tablas Planas, diseñadas para dar soporte al análisis de datos masivo y a la toma de decisiones. Es independiente de la tecnología que lo implemente (Data Warehouse, Data Lakehouse, etc.).
- **Tablas de Dimensiones:** contienen información cualitativa. Proveen el medio para analizar los datos dentro del contexto del negocio, ya que representan los aspectos de interés mediante los cuales se pueden filtrar los Hechos almacenados en las Tablas de Hechos.
- **Tablas de Hechos:** contienen los **Hechos**, es decir, aquellos datos cuantitativos que se utilizan para responder preguntas de negocio.
- **Tabla de Dimensión Tiempo:** tabla de Dimensión que categoriza el sello de tiempo (la fecha en que sucedieron los datos) en la granularidad deseada, por ejemplo indicando el mes, el trimestre y el semestre que le corresponden. En un Modelo Dimensional su creación es obligatoria (en una Tabla plana, la inclusión de sus campos).
- **Claves subrogadas** (*surrogate keys*): identificadores únicos y artificiales, sin significado de negocio, que se asignan a cada fila de una tabla de Dimensiones (con excepción de la Dimensión Tiempo, que conserva la fecha como clave) para representarla de forma unívoca. [Leer más sobre claves subrogadas](https://medium.com/@dariobernabeu/claves-subrogadas-101-guia-conceptual-bb9f96aebb9d).
- **Tablas Planas** (*flat tables*, *one big table*, *wide tables*): consolidan toda la información cualitativa y cuantitativa para responder preguntas de negocio específicas en una única tabla desnormalizada. Evitan realizar uniones (JOIN) en las consultas, a costa de una mayor redundancia de datos y de un mayor consumo de almacenamiento.

Para profundizar en estos conceptos se puede consultar el artículo:

* <https://medium.com/@dariobernabeu/modelo-dimensional-101-guia-conceptual-dcdf7302db13>

# Empresa analizada

Para los ejemplos se utiliza Chinook, una empresa ficticia que simula el funcionamiento de una tienda de venta minorista de música digital, puede consultarse en:
* <https://www.kaggle.com/code/alaasedeeq/chinook-sql/notebook>

Se harán las siguientes suposiciones:

- Su meta es maximizar los ingresos y ampliar su base de clientes, en especial en nuevos países. Para lograrlo, busca ampliar el catálogo incorporando nuevos artistas y géneros, y más álbumes de los artistas cuyas canciones más se venden.
- Sus principales procesos son la venta de canciones, la gestión del catálogo y la atención personalizada a los clientes.

# Pasos de la metodología HEFESTO
![Pasos de HEFESTO](HEFESTO_pasos.jpg)

# Paso 1) Análisis de Requerimientos de Negocio

En este paso se busca entender qué necesita saber la empresa para tomar mejores decisiones y alcanzar sus metas. Por eso se parte de las necesidades de información de los usuarios: ellos son el punto de partida de la metodología, ya que guían la construcción de un Modelo Dimensional que responda a lo que esperan de él.

Para lograrlo, el paso se desarrolla en tres etapas. Primero se formulan las Preguntas de Negocio a partir de lo que necesitan los usuarios (1.1). Luego se las analiza para identificar los Indicadores y las Perspectivas que se tendrán en cuenta en la construcción del Modelo Dimensional (1.2). Por último se elabora un Modelo Conceptual inicial que permite visualizar el resultado de este primer paso (1.3).

# 1.1) Formulación de Preguntas de Negocio

Esta etapa consiste en reunir las necesidades de información de los usuarios. Para ello pueden emplearse distintas técnicas, como entrevistas, cuestionarios, observación directa, etc.

A partir del estudio de estas necesidades de información se deben formular preguntas concretas sobre el negocio, que indiquen qué se quiere medir (más adelante, los **Indicadores**) y desde qué criterios se quiere analizar (más adelante, las **Perspectivas**). El tiempo (o período) es un criterio de análisis obligatorio: toda pregunta de negocio debe indicar el período al que se refiere, por ejemplo, un día, mes, trimestre o año.

Por ejemplo, la pregunta “¿Cuántas unidades se vendieron por cliente y mes?” indica:

- Qué se mide: las unidades vendidas.
- Desde qué criterios: cliente y mes.

Una vez formuladas todas las preguntas, se debe verificar que reflejen los objetivos estratégicos de la empresa. Si no los reflejan, conviene reformularlas a partir de los procesos principales de la empresa (por ejemplo, ventas o compras).

Es imprescindible que los datos necesarios para responder las preguntas estén disponibles en alguna Fuente de Datos, como una base de datos, un archivo, una API, etc., y que se tenga permiso para leerlos.

## Caso práctico

Supongamos que, en las primeras entrevistas, las necesidades de los usuarios abarcaban casi todas las actividades de Chinook. Se les pidió entonces que eligieran el proceso más importante de su actividad diaria que, además, estuviera respaldado por una Fuente de Datos. Eligieron el proceso *Venta*, que genera los ingresos de la empresa y está respaldado por una base de datos a la cual tienen permiso de lectura.

Luego se indagó qué necesitaban saber sobre ese proceso y respondieron que les interesa conocer:

- Unidades vendidas
- Monto total de ventas

Después se les consultó desde qué criterios querrían analizarlo y, para orientarlos, se les mostraron ejemplos de casos similares. Eligieron analizarlo según:

- cliente
- canción
- tiempo

Con esta información se formularon las siguientes Preguntas de Negocio:

- ¿Cuántas unidades de cada canción fueron vendidas a cada cliente en un período determinado?
- ¿Cuál fue el monto total de ventas de cada canción a cada cliente en un período determinado?

Como puede apreciarse, estas necesidades armonizan con los objetivos de Chinook: analizar el comportamiento de sus clientes y los ingresos que genera cada canción, para decidir qué incorporar a su catálogo.

# 1.2) Identificación de Indicadores y Perspectivas

Una vez establecidas las Preguntas de Negocio, la etapa siguiente es analizarlas para descubrir qué Indicadores se van a medir y desde qué Perspectivas se van a consultar.

Los **Indicadores** son valores numéricos que representan lo que se desea medir concretamente; por ejemplo: importes, cantidades, promedios, sumatorias o fórmulas.

Las **Perspectivas** son los criterios o puntos de vista desde los cuales se examinan los Indicadores para responder las preguntas planteadas; por ejemplo: clientes, proveedores, sucursales, países, productos o rubros. El Tiempo es una Perspectiva obligatoria, ya que toda pregunta de negocio se refiere a un período determinado.

Cada Modelo Conceptual representa un único proceso de negocio, cuyos Indicadores se analizan todos con las mismas Perspectivas. Por eso, al identificar Indicadores y Perspectivas se agrupan las Preguntas de Negocio:

- Si tienen las mismas Perspectivas y distintos Indicadores, se unifican en un solo modelo con todos esos Indicadores. Por ejemplo, “Unidades vendidas por Cliente, Canción y Tiempo” y “Monto total de ventas por Cliente, Canción y Tiempo” se unifican en “Unidades vendidas y Monto total de ventas por Cliente, Canción y Tiempo”.
- Si tienen Perspectivas distintas, dan lugar a modelos distintos y la metodología se aplica a cada uno por separado. Por ejemplo, “Unidades vendidas por Cliente, Canción y Tiempo” y “Unidades vendidas por Cliente, Empleado y Tiempo”.

Si luego esos modelos se integran en un Esquema Constelación (ver 3.1), compartirán como mínimo la Perspectiva Tiempo.

## Caso práctico

A continuación se analizan las Preguntas de Negocio de la etapa anterior para separar, en cada una, lo que se mide de los criterios con que se analiza.

```text
"Unidades vendidas de cada canción a cada cliente en un tiempo determinado"
 -----------------         -------        -------       ------
 \_______________/         \__________________________________/
     INDICADOR                         PERSPECTIVAS

"Monto total de ventas de cada canción a cada cliente en un tiempo determinado".
 ---------------------         -------        -------       ------
 \___________________/         \__________________________________/
       INDICADOR                           PERSPECTIVAS
```

Los **Indicadores** son:

- Unidades vendidas
- Monto total de ventas

Y las **Perspectivas** son:

- Clientes
- Canciones
- Tiempo

# 1.3) Elaboración del Modelo Conceptual Inicial

En esta etapa se construye un Modelo Conceptual inicial a partir de los Indicadores y las Perspectivas identificados en la etapa anterior.

Un Modelo Conceptual es una representación abstracta y simplificada de la información que se va a analizar: explica qué elementos la componen (las Perspectivas y los Indicadores) y cómo se relacionan entre sí, sin entrar en detalles técnicos.

Este modelo permite ver con claridad el alcance del proyecto, para luego trabajar sobre él. Además, al ser de alto nivel, puede presentarse a los usuarios y explicarse con facilidad.

Su representación gráfica es la siguiente:

```
┌──────────────┐                            ┌────────────┐
│ Perspectiva1 |───┐                    ┌──>| Indicador1 |
└──────────────┘   |                    |   └────────────┘
                   |                    |
┌──────────────┐   |   ┌────────────┐   |   ┌────────────┐
| Perspectiva2 |───┼───|   Proceso  |───┼──>| Indicador2 |
└──────────────┘   |   | de negocio |   |   └────────────┘
                   |   └────────────┘   |
┌──────────────┐   |                    |   ┌────────────┐
| PerspectivaN |───┘                    └──>| IndicadorN |
└──────────────┘                            └────────────┘
```

- A la **izquierda** se colocan las Perspectivas seleccionadas.
- En el **centro**, se coloca el Proceso de negocio que las une y se nombra según el proceso o área de estudio elegida.
- A la **derecha**, unidos al Proceso de negocio mediante flechas, se colocan los Indicadores.

## Caso práctico

Con la información relevada, el Modelo Conceptual queda de la siguiente manera:

```text
┌───────────┐ 
| Clientes  |───┐                     ┌─────────────┐
└───────────┘   |                 ┌──>|  Unidades   |
                |                 |   |  vendidas   |
┌───────────┐   |   ┌─────────┐   |   └─────────────┘
| Canciones |───┼───|  Venta  |───┤
└───────────┘   |   └─────────┘   |   ┌─────────────┐
                |                 |   | Monto total |
┌───────────┐   |                 └──>|  de ventas  |
|  Tiempo   |───┘                     └─────────────┘
└───────────┘
```

En el **centro** del modelo se presenta el Proceso de negocio elegido, que lleva el nombre: **Venta**. A su **izquierda** se ubican las Perspectivas (Clientes, Canciones y Tiempo) y, a su **derecha**, unidos al Proceso de negocio mediante flechas, los Indicadores requeridos por los usuarios: Unidades vendidas y Monto total de ventas.

# Paso 2) Análisis de las Fuentes de Datos

El objetivo de este paso es conocer de dónde se obtendrá cada dato del Modelo Conceptual y definir con qué datos contará cada Perspectiva. Para ello se analizan las Fuentes de Datos, que pueden ser bases de datos, archivos CSV, APIs, etc. Si algún dato necesario no está disponible, se vuelve al paso 1 para ajustar las Preguntas de Negocio.

Para lograrlo, el paso se desarrolla en tres etapas. Primero se establece el Mapeo entre el Modelo Conceptual y las Fuentes de Datos, indicando de dónde sale cada Perspectiva y cómo se calcula cada Indicador (2.1). Después se seleccionan los datos que tendrá cada Perspectiva, lo que determina la granularidad del Modelo Dimensional (2.2). Por último se amplía el Modelo Conceptual con toda esta información (2.3).

# 2.1) Mapeo Origen–Modelo (Source-to-Model Mapping)

En esta etapa se estudia la estructura de cada Fuente de Datos. Según el tipo de fuente, suele representarse de distinta manera: una base de datos, con un Diagrama de Entidad-Relación (tablas, campos y relaciones); un archivo CSV, con el listado de sus columnas y el tipo de dato de cada una; y una API, con sus endpoints y los campos que devuelve cada uno.

Luego se realiza el **Mapeo**, es decir, la correspondencia directa entre cada elemento del Modelo Conceptual y los datos de las Fuentes de Datos. Los Indicadores no siempre se registran de forma directa en el origen: la mayoría se calcula a partir de uno o más campos. Por ejemplo, el monto de una venta no suele guardarse como tal, sino que surge de combinar la cantidad vendida con su precio.

Se realizan las siguientes tareas:

1. Se indica de qué tabla o campo se obtiene cada Perspectiva.
2. Se indican los campos de origen que componen cada Indicador, su fórmula de cálculo, la función de agregación que se utiliza para resumirlos (por ejemplo, SUM, AVG o COUNT) y una aclaración, en lenguaje simple, de qué representa el Indicador y cómo se obtiene.
3. Se marcan con un mismo número los elementos de la Fuente de Datos y del Modelo Conceptual que se corresponden, para visualizar el Mapeo.

Si la Fuente de Datos no es una base de datos, el procedimiento es el mismo y solo cambia lo que se considera tabla y campo:

- **Archivo CSV**: el archivo equivale a una tabla y cada columna a un campo. Se documentan las columnas y su tipo de dato y, si hay varios archivos, cómo se relacionan entre sí (por ejemplo, por una columna en común).
- **API**: cada recurso o endpoint que devuelve datos equivale a una tabla y cada atributo de la respuesta (por ejemplo, de un JSON) a un campo. Se documentan los endpoints necesarios, sus parámetros y los campos que devuelven.

En todos los casos, hay que comprobar que se pueda acceder a los datos y que contengan todo lo necesario.

## Caso práctico

En la Fuente de Datos de Chinook, el proceso de venta está representado por el siguiente **Diagrama de Entidad-Relación**, que muestra la información mediante Entidades, Relaciones, Cardinalidades, Claves y Atributos:

![Chinook DB](HEFESTO_chinook_db.jpg)

A continuación se expone el **Mapeo** entre ambos modelos:

Los elementos que participan del Mapeo se marcan con un número entre corchetes. Primero, en el diagrama de entidad-relación (se muestran solo las tablas involucradas):

```
┌──────────────────┐    ┌──────────────────┐
│   Customer [1]   │    │    Track [2]     │
├──────────────────┤    ├──────────────────┤
│ * CustomerId     │    │ * TrackId        │
│ FirstName        │    │ Name             │
│ LastName         │    │ AlbumId          │
│ Company          │    │ MediaTypeId      │
│ Address          │    │ GenreId          │
│ City             │    │ Composer         │
│ State            │    │ Milliseconds     │
│ Country          │    │ Bytes            │
│ PostalCode       │    │ UnitPrice        │
│ Phone            │    └──────────────────┘
│ Fax              │
│ Email            │
│ SupportRepId     │
└──────────────────┘

┌─────────────────────┐    ┌─────────────────────┐
│       Invoice       │    │     InvoiceLine     │
├─────────────────────┤    ├─────────────────────┤
│ * InvoiceId         │    │ * InvoiceLineId     │
│ CustomerId          │    │ InvoiceId           │
│ InvoiceDate [3]     │    │ TrackId             │
│ BillingAddress      │    │ UnitPrice [5]       │
│ BillingCity         │    │ Quantity [4]        │
│ BillingState        │    └─────────────────────┘
│ BillingCountry      │
│ BillingPostalCode   │
│ Total               │
└─────────────────────┘
```

Y luego, con los mismos números, en el Modelo Conceptual:

```
┌───────────────┐
│  Clientes [1] │───┐
└───────────────┘   │                   ┌──────────────────────────────┐
                    │               ┌──>│    Unidades vendidas [4]     │
┌───────────────┐   │   ┌───────┐   │   └──────────────────────────────┘
│ Canciones [2] │───┼───│ Venta │───┤
└───────────────┘   │   └───────┘   │   ┌──────────────────────────────┐
                    │               └──>│ Monto total de ventas [4][5] │
┌───────────────┐   │                   └──────────────────────────────┘
│   Tiempo [3]  │───┘
└───────────────┘
```

El Mapeo resultante es el siguiente:

- La Perspectiva **Clientes** se relaciona con la tabla `Customer` \[1\].
- La Perspectiva **Canciones** se relaciona con la tabla `Track` \[2\].
- La Perspectiva **Tiempo** se relaciona con el campo `InvoiceDate` \[3\] de la tabla `Invoice`, ya que es la fecha en que se efectuó cada venta.
- El Indicador **Unidades vendidas** se relaciona con el campo `Quantity` \[4\] de la tabla `InvoiceLine`:
  - Fórmula de cálculo: `SUM( Quantity )`
  - Aclaración: representa la suma de las unidades vendidas de cada canción.
- El Indicador **Monto total de ventas** se relaciona con los campos `Quantity` \[4\] y `UnitPrice` \[5\] de la tabla `InvoiceLine`:
  - Fórmula de cálculo: `SUM( Quantity * UnitPrice )`
  - Aclaración: representa la suma del monto vendido de cada canción, que se obtiene multiplicando las unidades vendidas por su precio unitario.

# 2.2) Selección de Datos de las Perspectivas

Una vez establecido el Mapeo, se define con qué datos contará cada Perspectiva. Estos datos son los que permitirán analizar los Indicadores y, a la vez, determinan la **Granularidad** del Modelo Dimensional, es decir, el nivel de detalle con que se podrá analizar la información. Para ello se realizan las siguientes tareas:

1. **Se listan los datos** relacionados con cada Perspectiva, a partir de las tablas, archivos o recursos indicados en el Mapeo, y **se entiende qué significa cada uno**, consultando un diccionario de datos, conversando con quienes administran el sistema o explorando los propios datos. Entre ellos se identifica la **clave natural** de cada Perspectiva, es decir, el campo (o la combinación de campos) que identifica de forma única a cada registro y mediante el cual se obtienen sus datos; por ejemplo, el identificador del cliente o de la canción, y en el Tiempo, la fecha. Luego **se presentan a los usuarios**, para que decidan cuáles consideran relevantes para consultar los Indicadores y cuáles no; la clave natural se conserva siempre.
2. **Se seleccionan y se registran** los datos elegidos de cada Perspectiva, marcando cuál es su clave natural e indicando de qué tabla y campo proviene cada dato (en un archivo CSV, de qué archivo y columna; en una API, de qué recurso y atributo). Si el dato está en otra tabla relacionada, también se indica la unión que permite obtenerlo (por ejemplo, `Album.AlbumId = Track.AlbumId`).

Con respecto al Tiempo, a partir de la fecha seleccionada se obtienen los datos derivados de ella, como año, semestre, trimestre, mes, semana, día, etc.

Si ya existen tablas de Dimensiones, ya sea de otro modelo diseñado con esta metodología o de un Modelo Dimensional previo, para cada Perspectiva se verifica si hay una equivalente:

- Si tiene la misma clave natural y la misma granularidad, se reutiliza en lugar de crear otra. Si le faltan campos que el modelo actual necesita, se sugiere agregarlos a esa Dimensión.
- Si la granularidad es distinta (por ejemplo, Tiempo por día en un modelo y por mes en otro), no se comparte tal cual: se crea una Dimensión propia o se deriva de la más detallada.

Así, el Esquema Constelación resulta de reutilizar Dimensiones entre los modelos.

## Caso práctico

1. A partir del Mapeo realizado, se consulta la documentación disponible para entender mejor las tablas y los campos involucrados, y se ejecutan consultas sobre la base de datos para analizar los valores que toma cada campo. Con esa información se listan los datos relacionados con cada Perspectiva, entre los cuales se identifica su clave natural, y se presentan a los usuarios:

Con respecto a la **Perspectiva Clientes** (tabla `Customer`), los datos que se pueden utilizar son los siguientes:

- `CustomerId`: clave primaria de la tabla; identifica de forma única a cada cliente.
- `FirstName`: nombre del cliente.
- `LastName`: apellido del cliente.
- `Company`: empresa a la que pertenece el cliente, si corresponde.
- `Address`: dirección del cliente.
- `City`: ciudad del cliente.
- `State`: provincia o estado del cliente.
- `Country`: país del cliente.
- `PostalCode`: código postal del cliente.
- `Phone`: teléfono del cliente.
- `Fax`: fax del cliente.
- `Email`: correo electrónico del cliente.
- `SupportRepId`: clave foránea que indica el empleado de soporte asignado al cliente.

La **Perspectiva Canciones** (tabla `Track`), los datos que se pueden utilizar son los siguientes:

- `TrackId`: clave primaria de la tabla; identifica de forma única a cada canción.
- `Name`: nombre de la canción.
- `AlbumId`: clave foránea que indica el álbum al que pertenece la canción.
- `MediaTypeId`: clave foránea que indica el formato de archivo de la canción.
- `GenreId`: clave foránea que indica el género musical de la canción.
- `Composer`: compositor de la canción.
- `Milliseconds`: duración de la canción, en milisegundos.
- `Bytes`: tamaño del archivo de la canción, en bytes.
- `UnitPrice`: precio unitario de la canción.

También para la *Perspectiva Canciones* se pueden utilizar los datos de otras tablas obtenidos mediante uniones:

- Tabla `Album` (unión: `Track.AlbumId = Album.AlbumId`):
  - `AlbumId`: clave primaria de la tabla; identifica de forma única a cada álbum.
  - `Title`: título del álbum.
  - `ArtistId`: clave foránea que indica el artista del álbum.
- Tabla `Artist` (unión: `Album.ArtistId = Artist.ArtistId`):
  - `ArtistId`: clave primaria de la tabla; identifica de forma única a cada artista.
  - `Name`: nombre del artista o banda.
- Tabla `Genre` (unión: `Track.GenreId = Genre.GenreId`):
  - `GenreId`: clave primaria de la tabla; identifica de forma única a cada género.
  - `Name`: nombre del género musical.
- Tabla `MediaType` (unión: `Track.MediaTypeId = MediaType.MediaTypeId`):
  - `MediaTypeId`: clave primaria de la tabla; identifica de forma única a cada formato.
  - `Name`: nombre del formato de archivo.

Con respecto a la **Perspectiva Tiempo**, la base de datos registra la fecha de cada compra, en el campo `Invoice.InvoiceDate`. Los demás datos de tiempo (año, semestre, trimestre, mes, semana, día, etc.) se derivan de esa fecha.

2. Los usuarios indicaron cuáles de los datos listados para cada Perspectiva les interesan para analizar los Indicadores. Con esa selección se registró el resultado de cada Perspectiva, marcando su clave natural e indicando de qué tabla y campo proviene cada dato:

**Perspectiva Clientes**:

- `Customer.CustomerId`: clave natural; identifica de forma única al cliente y permite obtener sus datos.
- `Customer.FirstName`: nombre del cliente.
- `Customer.LastName`: apellido del cliente.

**Perspectiva Canciones**:

- `Track.TrackId`: clave natural; identifica de forma única a la canción y permite obtener sus datos.
- `Track.Name`: nombre de la canción.
- `Album.Title`: álbum al que pertenece la canción. Este campo se obtiene mediante la unión `Album.AlbumId = Track.AlbumId`.
- `Artist.Name`: nombre del artista o banda a quien pertenece la canción. Este campo se obtiene mediante la unión `Artist.Artist Id =  Album.ArtistId`.

**Perspectiva Tiempo** (campos derivados de `Invoice.InvoiceDate`):

- `full_date`: clave natural; fecha completa de la compra (día, mes y año), tomada del campo `InvoiceDate`.
- `year_number`: año de la fecha, como número. Por ejemplo: 2026.
- `semester_number`: número de semestre del año (1 o 2).
- `quarter_number`: número de trimestre del año (de 1 a 4).
- `bimester_number`: número de bimestre del año (de 1 a 6).
- `month_number`: número de mes del año (de 1 a 12).
- `month_name`: nombre del mes. Por ejemplo: enero.
- `week_of_month`: número de semana dentro del mes (de 1 a 5).
- `day_of_week_number`: número del día de la semana (de 1 a 7). Por ejemplo: lunes = 1.
- `day_of_week_name`: nombre del día de la semana. Por ejemplo: lunes.
- `season_name`: nombre de la estación del año. Por ejemplo: verano.

# 2.3) Ampliación del Modelo Conceptual

En esta etapa se amplía el Modelo Conceptual con los resultados de las etapas anteriores: debajo de cada Perspectiva se colocan los campos seleccionados y, debajo de cada Indicador, su fórmula de cálculo. Así, un único gráfico resume qué se va a analizar (los Indicadores), desde qué puntos de vista (las Perspectivas) y con qué datos. Las Perspectivas que reutilizan una Dimensión preexistente se indican como tales.

```
┌──────────────┐
│ Perspectiva1 │
│--------------│
│ ClaveNatural │───┐                                ┌────────────┐
│ Campo1       │   │                                │ Indicador1 │
│ CampoN       │   │                                │------------│
└──────────────┘   │                            ┌──>│ Fórmula    │
                   │                            │   └────────────┘
┌──────────────┐   │                            │
│ Perspectiva2 │   │                            │   ┌────────────┐
│--------------│   │   ┌────────────────────┐   │   │ Indicador2 │
│ ClaveNatural │───┼───│ Proceso de negocio │───┼──>│------------│
│ Campo1       │   │   └────────────────────┘   │   │ Fórmula    │
│ CampoN       │   │                            │   └────────────┘
└──────────────┘   │                            │
                   │                            │   ┌────────────┐
┌──────────────┐   │                            └──>│ IndicadorN │
│ PerspectivaN │   │                                │------------│
│--------------│   │                                │ Fórmula    │
│ ClaveNatural │───┘                                └────────────┘
│ Campo1       │
│ CampoN       │
└──────────────┘
```

## Caso práctico

El Modelo Conceptual ampliado de Chinook queda de la siguiente manera:

```
┌─────────────────────┐
│       Clientes      │
│---------------------│
│ Customer.CustomerId │───┐
│ Customer.FirstName  │   │
│ Customer.LastName   │   │
└─────────────────────┘   │
                          │
┌─────────────────────┐   │
│      Canciones      │   │
│---------------------│   │                   ┌──────────────────────────────┐
│ Track.TrackId       │───┤                   │      Unidades vendidas       │
│ Track.Name          │   │                   │------------------------------│
│ Album.Title         │   │               ┌──>│ SUM( InvoiceLine.Quantity )  │
│ Artist.Name         │   │   ┌───────┐   │   └──────────────────────────────┘
└─────────────────────┘   ├───│ Venta │───┤
                          │   └───────┘   │   ┌──────────────────────────────┐
┌─────────────────────┐   │               │   │    Monto total de ventas     │
│        Tiempo       │   │               │   │------------------------------│
│---------------------│   │               └──>│ SUM( InvoiceLine.Quantity *  │
│ full_date           │   │                   │      InvoiceLine.UnitPrice ) │
│ year_number         │   │                   └──────────────────────────────┘
│ semester_number     │   │
│ quarter_number      │   │
│ bimester_number     │───┘
│ month_number        │
│ month_name          │
│ week_of_month       │
│ day_of_week_number  │
│ day_of_week_name    │
│ season_name         │
└─────────────────────┘
```

# Paso 3) Diseño del Modelo Lógico Dimensional

En este paso se diseña el Modelo Lógico de la estructura del Modelo Dimensional, a partir del Modelo Conceptual ya creado. Un Modelo Lógico es la representación de una estructura de datos dimensional, formada por tablas de Hechos, tablas de Dimensiones y las relaciones entre ellas.

Para lograrlo, el paso se desarrolla en cuatro etapas. Primero se elige el tipo de esquema que se va a utilizar (3.1). Luego se diseñan las tablas de Dimensiones (3.2) y las tablas de Hechos (3.3). Por último se ensambla el Modelo Lógico, estableciendo las uniones entre ellas (3.4).

# 3.1) Selección del Tipo de Esquema

En esta etapa se elige el tipo de esquema que mejor se adapta a los requerimientos y necesidades de los usuarios. El Modelo Lógico seguirá este esquema, por lo que la decisión afecta considerablemente su elaboración. Los tipos más comunes son:

- **Esquema en Estrella**: una tabla de Hechos central conectada directamente a las tablas de Dimensiones. Es el más simple de implementar y de entender.
- **Esquema Copo de Nieve**: variante del esquema en Estrella en la que las Dimensiones se normalizan, es decir, se dividen en varias tablas relacionadas entre sí. Reduce la redundancia, pero vuelve más complejas las consultas.
- **Tabla plana** (*flat table*, *one big table* o *wide table*): una única tabla ancha que reúne en cada fila los datos de los Hechos y de todas las Perspectivas, sin relaciones entre tablas. Es la opción más simple, pero repite mucha información y es menos flexible.

El **Esquema Constelación** (varias tablas de Hechos que comparten algunas tablas de Dimensiones) no es una opción que se elige: cada modelo se diseña con alguno de los esquemas anteriores y, cuando reutiliza Dimensiones que ya existían (por ejemplo, Tiempo), el conjunto de modelos forma un Esquema Constelación.

Para profundizar en estos esquemas se puede consultar:

<https://medium.com/@dariobernabeu/modelo-dimensional-schemas-101-guia-conceptual-158813b4f7bd>

## Caso práctico

Para Chinook se elige el **Esquema en Estrella**: hay un único proceso, Venta, con una sola tabla de Hechos y tres Perspectivas (Clientes, Canciones y Tiempo). Este esquema es simple de implementar y de comprender, y alcanza para responder las Preguntas de Negocio planteadas.

# 3.2) Diseño de las Tablas de Dimensiones

En esta etapa se diseñan las tablas de Dimensiones que formarán parte del Modelo Dimensional. Si una Perspectiva ya tiene una tabla de Dimensión equivalente (ver 2.2), esa tabla se reutiliza: no se rediseña y solo se le agregan las columnas nuevas que haga falta. Si ya tiene clave subrogada, se conserva la existente en lugar de generar otra.

## Esquemas en Estrella y Copo de Nieve

**C**ada Perspectiva del Modelo Conceptual se convierte en una tabla de Dimensión. Para ello, para cada Perspectiva se sigue este proceso:

- Se elige un nombre que identifique la tabla de Dimensión.
- *Con excepción de la Dimensión Tiempo*, se agrega una clave subrogada (*surrogate key*) como clave primaria de la Dimensión. La clave natural definida en 2.2 se conserva como un dato más, para poder rastrear cada fila hasta su origen.
- Se renombran los datos de la Perspectiva con una nomenclatura uniforme, por ejemplo Snake Case (preferentemente), Camel Case, etc. Por ejemplo, con Snake Case, `FirstName` pasa a ser `first_name`.

Gráficamente:

```
┌───────────────┐      ┌─────────────────┐
│ Perspectiva_1 │----->│ dim_dimension_1 │
│---------------│      ├─────────────────┤
│ ClaveNatural  │      │ * clave_sk      │
│ Campo1        │      │ clave_natural   │
│ CampoN        │      │ campo_1         │
└───────────────┘      │ campo_N         │
                       └─────────────────┘

* clave primaria
```

## Esquema Copo de Nieve

Cuando una Perspectiva contiene Jerarquías, no se convierte en una única tabla de Dimensión, sino en una tabla por cada nivel de la Jerarquía. Una Jerarquía es un conjunto de campos ordenados de lo general a lo particular, en el que cada nivel agrupa a los del nivel siguiente; por ejemplo, Artista > Álbum > Canción. Esos campos mantienen una relación padre-hijo entre sí, como se muestra a continuación:

```
┌───────────────┐
│   Canciones   │
│---------------│
│ Track.TrackId │
│ Track.Name    │   Jerarquía:
│ Album.Title   │   Artist.Name > Album.Title > Track.Name
│ Artist.Name   │
└───────────────┘
```

Al separar cada nivel en su propia tabla de Dimensión se obtiene:

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│    dim_artists  │       │   dim_albums    │       │   dim_tracks    │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ * artist_sk     │1─────N│ * album_sk      │1─────N│ * track_sk      │
│ artist_id       │       │ album_id        │       │ track_id        │
│ artist_name     │       │ artist_sk       │       │ album_sk        │
└─────────────────┘       │ album_name      │       │ track_name      │
                          └─────────────────┘       └─────────────────┘
```

Para cada tabla de Dimensión resultante se sigue el proceso anterior, con un paso adicional para relacionarla con su tabla padre:

- Se elige un nombre para la tabla (en el ejemplo, `dim_artists`, `dim_albums` y `dim_tracks`).
- Se agrega una clave subrogada (*surrogate key*) como clave primaria.
- Se conserva la clave natural de cada nivel como un dato más (`artist_id`, `album_id` y `track_id`).
- Se renombran los datos de la Perspectiva con la misma nomenclatura uniforme (por ejemplo, `Artist.Name` pasa a ser `artist_name`).
- Paso adicional: se incluye en cada tabla hija la clave subrogada de su tabla padre (`artist_sk` en `dim_albums` y `album_sk` en `dim_tracks`), que es la que las relaciona.

## Tabla Plana

En la **Tabla plana** no hay tablas de Dimensiones separadas: sus campos forman parte de la única tabla.

## Caso práctico

A continuación se diseñan las tablas de Dimensiones de Chinook, una por cada Perspectiva.

**Perspectiva Clientes**:

- La nueva tabla de Dimensión se llamará `dim_customers`.
- Se le agrega la clave subrogada ` customer_sk  `que será la clave principal de la Dimensión.
- Se renombra el campo `CustomerId` como `customer_id`.
- Se renombra el campo `FirstName` como `first_name`.
- Se renombra el campo `LastName` como `last_name`.

```
┌─────────────────────┐      ┌───────────────┐
│       Clientes      │----->│ dim_customers │
│---------------------│      ├───────────────┤
│ Customer.CustomerId │      │ * customer_sk │
│ Customer.FirstName  │      │ customer_id   │
│ Customer.LastName   │      │ first_name    │
└─────────────────────┘      │ last_name     │
                             └───────────────┘

* clave primaria
```

**Perspectiva Canciones**:

- La nueva tabla de Dimensión se llamará `dim_tracks`.
- Se le agrega la clave subrogada `track_sk`  que será la clave principal de la Dimensión.
- Se renombra el campo `Track.TrackId` como `track_id`.
- Se renombra el campo `Track.Name` como `track_name`.
- Se renombra el campo `Album.Title` como `album_name`.
- Se renombra el campo `Artist.Name` como `artist_name`.

```
┌───────────────┐      ┌─────────────┐
│   Canciones   │----->│  dim_tracks │
│---------------│      ├─────────────┤
│ Track.TrackId │      │ * track_sk  │
│ Track.Name    │      │ track_id    │
│ Album.Title   │      │ track_name  │
│ Artist.Name   │      │ album_name  │
└───────────────┘      │ artist_name │
                       └─────────────┘

* clave primaria
```

**Perspectiva Tiempo**:

- La nueva tabla de Dimensión se llamará `dim_dates`.
- Se usa y mantiene con el mismo nombre el campo `full_date`, que es la clave primaria de la tabla.
- Se mantienen los nombres de los demás campos:
  - `year_number`
  - `semester_number`
  - `quarter_number`
  - `bimester_number`
  - `month_number`
  - `month_name`
  - `week_of_month`
  - `day_of_week_number`
  - `day_of_week_name`
  - `season_name`

```
┌────────────────────┐      ┌────────────────────┐
│       Tiempo       │----->│     dim_dates      │
│--------------------│      ├────────────────────┤
│ full_date          │      │ * full_date        │
│ year_number        │      │ year_number        │
│ semester_number    │      │ semester_number    │
│ quarter_number     │      │ quarter_number     │
│ bimester_number    │      │ bimester_number    │
│ month_number       │      │ month_number       │
│ month_name         │      │ month_name         │
│ week_of_month      │      │ week_of_month      │
│ day_of_week_number │      │ day_of_week_number │
│ day_of_week_name   │      │ day_of_week_name   │
│ season_name        │      │ season_name        │
└────────────────────┘      └────────────────────┘

* clave primaria
```

# 3.3) Diseño de las Tablas de Hechos

En esta etapa se definen las tablas de Hechos. El procedimiento depende del tipo de esquema elegido.

## Esquemas en Estrella y Copo de Nieve

Estos esquemas tienen una única tabla de Hechos, que se define de la siguiente manera:

- Se elige un nombre que represente la información que contiene, el área de investigación o el negocio enfocado.
- Se define la clave primaria combinando las claves primarias de cada tabla de Dimensión relacionada.
- Se convierte cada Indicador definido en el Modelo Conceptual en un Hecho de la tabla, es decir, en un campo numérico al que se le asigna un nombre.

```
┌────────────┐      ┌───────────────────┐
│ Indicador1 │---┬->│    fact_hechos    │
│------------│   │  ├───────────────────┤
│ Fórmula    │   │  │ * dimension_1_sk  │
└────────────┘   │  │ * dimension_2_sk  │
┌────────────┐   │  │ * dimension_N_sk  │
│ Indicador2 │   │  │ hecho_1           │
│------------│   │  │ hecho_2           │
│ Fórmula    │---┤  │ hecho_N           │
└────────────┘   │  └───────────────────┘
┌────────────┐   │
│ IndicadorN │   │
│------------│   │
│ Fórmula    │---┘
└────────────┘

* clave primaria
```

## Esquema Constelación

El Esquema Constelación no tiene un procedimiento propio: cada Modelo Conceptual (es decir, cada proceso de negocio) tiene su tabla de Hechos, que se define con los mismos pasos de arriba. Las Dimensiones compartidas, como Tiempo, se diseñan una sola vez en 3.2 y se reutilizan en todas las tablas de Hechos.

Por ejemplo, después del modelo de **Venta**, en Chinook se aplica la metodología a una nueva pregunta: las Unidades vendidas por Cliente, Empleado y Tiempo. Como sus Perspectivas son distintas, genera un modelo distinto. En 2.2 se verifica que Clientes y Tiempo ya existen (`dim_customers` y `dim_dates`), con la misma clave natural y granularidad, por lo que se reutilizan sin cambios. Solo se crea la Dimensión `dim_employees` y la tabla de Hechos `fact_daily_employee_sales`, que se une a `dim_customers`, `dim_employees` y `dim_dates`. Se obtienen así dos tablas de Hechos, `fact_daily_invoices` y `fact_daily_employee_sales`, que comparten `dim_customers` y `dim_dates`.

## Tabla plana

Si se eligió una tabla plana (*flat table*, *one big table* o *wide table*), no hay tablas de Dimensiones separadas. Se define una única tabla que contiene, en cada fila, los campos de todas las Perspectivas junto con los Hechos. Para ello:

- Se asigna un **nombre** a la tabla.
- Se incluyen los campos seleccionados de cada Perspectiva y se renombran con una nomenclatura uniforme, por ejemplo Snake Case (`FirstName` pasa a ser `first_name`).
- Se agregan los campos de **Hechos**, uno por cada Indicador.
- Se define su **clave primaria** con el campo, o la combinación de campos, que identifica de forma única a cada fila, que son las claves naturales que definen la granularidad. No se usan claves subrogadas, porque no hay Dimensiones que unir.

Su ventaja es la simplicidad, ya que se evitan las uniones. Su desventaja es que repite mucha información y es menos flexible.

Por ejemplo, para Chinook una tabla plana llamada `flat_daily_invoices` reuniría en una sola tabla los campos de las tres Perspectivas y los dos Hechos. Tendría un registro por cliente, día y canción:

```
┌──────────────────────┐
│ flat_daily_invoices  │
├──────────────────────┤
│ * customer_id        │
│ * full_date          │
│ * track_id           │
│ first_name           │
│ last_name            │
│ track_name           │
│ album_name           │
│ artist_name          │
│ year_number          │
│ semester_number      │
│ quarter_number       │
│ bimester_number      │
│ month_number         │
│ month_name           │
│ week_of_month        │
│ day_of_week_number   │
│ day_of_week_name     │
│ season_name          │
│ quantity             │
│ amount               │
└──────────────────────┘

* clave primaria
```

## Caso práctico

Para Chinook se elige el Esquema en Estrella:

- La tabla de Hechos se llama `fact_daily_invoices`.
- Su granularidad es un registro por cliente, día y canción, y de ahí sale su clave primaria: la combinación de las claves primarias de las tablas de Dimensiones definidas antes: `customer_sk`, `full_date` y `track_sk`.
- Se crean dos Hechos, que corresponden a los dos Indicadores:
  - *Unidades vendidas* se renombra como `quantity`.
  - *Monto total de ventas* se renombra como `amount`.

```
┌──────────────────────────────┐       ┌─────────────────────┐
│      Unidades vendidas       │---┬-->│ fact_daily_invoices │
│------------------------------│   │   ├─────────────────────┤
│ SUM( InvoiceLine.Quantity )  │   │   │ * customer_sk       │
└──────────────────────────────┘   │   │ * full_date         │
┌──────────────────────────────┐   │   │ * track_sk          │
│    Monto total de ventas     │   │   │ quantity            │
│------------------------------│   │   │ amount              │
│ SUM( InvoiceLine.Quantity *  │---┘   └─────────────────────┘
│      InvoiceLine.UnitPrice ) │
└──────────────────────────────┘

* clave primaria
```

# 3.4) Ensamblaje del Modelo Lógico

En esta etapa se presenta el Modelo Lógico completo: las tablas de Dimensiones y de Hechos ya diseñadas, junto con las uniones que las relacionan. Cada unión relaciona la clave primaria de una Dimensión con el campo equivalente de la clave de la tabla de Hechos, y es de uno a muchos: un registro de la Dimensión puede aparecer en muchos registros de Hechos. Según el esquema elegido:

- **Estrella**: cada Dimensión se une directamente a la tabla de Hechos.
- **Copo de Nieve**: además, las tablas de Dimensiones normalizadas se unen entre sí.
- **Constelación**: cada tabla de Hechos se une a sus Dimensiones, y algunas Dimensiones (como mínimo, Tiempo) se comparten entre varias tablas de Hechos.
- **Tabla plana**: no hay uniones, porque todos los datos están en una sola tabla.

## Caso práctico

Como Chinook usa un Esquema en Estrella, hay tres uniones, una por cada tabla de Dimensión:

```
┌───────────────┐       ┌─────────────────────┐
│ dim_customers │       │ fact_daily_invoices │       ┌────────────────────┐
├───────────────┤       ├─────────────────────┤       │      dim_dates     │
│ * customer_sk │1─────N│ * customer_sk       │       ├────────────────────┤
│ customer_id   │       │ * full_date         │N─────1│ * full_date        │
│ first_name    │   ┌──N│ * track_sk          │       │ year_number        │
│ last_name     │   │   │ quantity            │       │ semester_number    │
└───────────────┘   │   │ amount              │       │ quarter_number     │
                    │   └─────────────────────┘       │ bimester_number    │
                    │                                 │ month_number       │
┌───────────────┐   │                                 │ month_name         │
│  dim_tracks   │   │                                 │ week_of_month      │
├───────────────┤   │                                 │ day_of_week_number │
│ * track_sk    │1──┘                                 │ day_of_week_name   │
│ track_id      │                                     │ season_name        │
│ track_name    │                                     └────────────────────┘
│ album_name    │
│ artist_name   │
└───────────────┘

* clave primaria
```

- `dim_customers.customer_sk` = `fact_daily_invoices.customer_sk`
- `dim_tracks.track_sk` = `fact_daily_invoices.track_sk`
- `dim_dates.full_date` = `fact_daily_invoices.full_date`

# Siguientes pasos: implementación del Modelo Dimensional

Con el Modelo Lógico finaliza el diseño del Modelo Dimensional en HEFESTO. El paso siguiente es crear físicamente las tablas y cargarles los datos (procesos ETL/ELT, limpieza y calidad de datos). Como estas tareas dependen de la tecnología elegida, no se detalla dentro de la metodología; el mismo caso de Chinook se desarrolla en el siguiente artículo:

<https://medium.com/@dariobernabeu/modelo-dimensional-101-guia-conceptual-dcdf7302db13>

# Historial de cambios

| Fecha | Versión | Autores | Detalle del cambio |
| --- | --- | --- | --- |
| Miércoles 16 de Diciembre de 2026 | 4.0 | Ing. Bernabeu R. Dario | Reestructuración de secciones, comparación con otras metodologías, renombrado de los pasos, nuevo caso práctico y Esquema Constelación como integración de modelos, con reutilización de Dimensiones. |
| Jueves 28 de Septiembre de 2017 | 3.0 | Ing. Bernabeu R. Dario, Ing. García Mattío Mariano | Reestructuración y actualización. |
| Lunes 19 de Julio de 2010 | 2.0 | Ing. Bernabeu R. Dario | Actualización. |
| Martes 21 de Abril de 2009 | 1.1 | Ing. Bernabeu R. Dario | Actualización. |
| Sábado 17 de Enero de 2009 | 1.0 | Ing. Bernabeu R. Dario | Actualización. |
| Miércoles 07 de Noviembre de 2007 | 0.1 | Ing. Bernabeu R. Dario | Versión Inicial. |

# Licencia

Este documento está protegido con licencia Creative Commons BY-NC-ND 4.0 International:

![Licencia Creative Commons BY-NC-ND 4.0](HEFESTO_license_creative_commons.jpg)

En donde:

- **BY = Atribución.** En caso de utilizar el material se debe dar crédito a sus creadores e incluir un enlace de la licencia.
- **NC = No comercial.** **No** se puede utilizar el material con fines comerciales.
- **ND = Sin obra derivada.** **No** se puede modificar el material y redistribuirse.

Para ver más información sobre esta licencia:

- <https://creativecommons.org/licenses/by-nc-nd/4.0/>

Para ver el código legal de esta licencia:

- <https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode>

Con esta licencia se garantiza la libertad de uso individual del material y se obtiene protección frente a usos fraudulentos.
