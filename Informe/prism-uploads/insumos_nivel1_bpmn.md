# Insumos para DFD Nivel 1 y BPMN — Biblioteca

> Documento de trabajo consolidado a partir del levantamiento inicial, las respuestas de seguimiento (WhatsApp) y las decisiones tomadas al construir el nivel 0.
> Modelado **AS-IS** (situación actual). Lo marcado como *TO-BE* son mejoras deseadas: no se dibujan en el diagrama actual, se reservan para la propuesta.

---

## 0. Alcance y convenciones

- **Sistema:** Sistema de Gestión de Biblioteca.
- **Procesos del nivel 1 (7):**
  1. Acreditación
  2. Catalogación (incluye libros digitales)
  3. Circulación
  4. Servicios comunitarios
  5. Inventario
  6. Descarte
  7. Colecciones móviles
- **Fuera de alcance:** ciencia abierta (repositorios, difusión de investigaciones).
- **Fuera del diagrama, solo para el informe:** Tesorería, Unidad de acreditación y licitación de compras (ver sección 7).
- **Notación usada aquí:**
  - ◇ = decisión (gateway en BPMN).
  - 🔁 = ciclo o repetición.
  - *(supuesto)* = algo que asumimos y no fue confirmado.
  - *(pendiente)* = algo que falta confirmar.

---

## 1. Entidades externas y flujos por proceso

Usa esta tabla para conectar cada flujo del nivel 0 con el proceso del nivel 1 que corresponde, de modo que quede **balanceado**.

| Entidad | Flujo | Dirección | Proceso |
|---|---|---|---|
| Usuario | Solicitud de préstamo (RUT/nombre + ítem; las logias requieren 3 RUT) | → sistema | Circulación |
| Usuario | Devolución de ítem | → sistema | Circulación |
| Usuario | RUT de ingreso a sala | → sistema | Circulación |
| Usuario | Consulta de catálogo | → sistema | Circulación |
| Usuario | Credencial institucional (libros digitales) | → sistema | Circulación |
| Usuario | Comprobante de pago de multa | → sistema | Circulación |
| Usuario | Comprobante de préstamo | sistema → | Circulación |
| Usuario | Confirmación de devolución | sistema → | Circulación |
| Usuario | Disponibilidad de catálogo | sistema → | Circulación |
| Usuario | Link de libro digital | sistema → | Circulación |
| Usuario | Boleta de multa | sistema → | Circulación |
| Comunidad externa / Invitado | Solicitud de ingreso como invitado | → sistema | Circulación |
| Comunidad externa / Invitado | Acceso a servicios en sala | sistema → | Circulación |
| Comunidad externa / Invitado | Propuesta de actividad | → sistema | Serv. comunitarios |
| Comunidad externa / Invitado | Inscripción a actividad | → sistema | Serv. comunitarios |
| Comunidad externa / Invitado | Respuesta a propuesta de actividad | sistema → | Serv. comunitarios |
| Comunidad externa / Invitado | Invitación a actividades | sistema → | Serv. comunitarios |
| Donante | Datos del libro donado + contacto | → sistema | Catalogación |
| Donante | Correo de agradecimiento | sistema → | Catalogación |
| Jefe de carrera / Experto disciplinar | Solicitud de reporte de acreditación | → sistema | Acreditación |
| Jefe de carrera / Experto disciplinar | Bibliografía del programa académico | → sistema | Acreditación |
| Jefe de carrera / Experto disciplinar | Reporte estadístico + Excel de bibliografía | sistema → | Acreditación |
| Jefe de carrera / Experto disciplinar | Solicitud de cotización (bibliografía de interés) | → sistema | Catalogación |
| Jefe de carrera / Experto disciplinar | Cotización | sistema → | Catalogación |
| Jefe de carrera / Experto disciplinar | Consulta de relevancia de donación | sistema → | Catalogación |
| Jefe de carrera / Experto disciplinar | Respuesta a consulta de relevancia | → sistema | Catalogación |
| Jefe de carrera / Experto disciplinar | Memo de honorarios (nombre y RUT) | → sistema | Circulación |
| Jefe de carrera / Experto disciplinar | Propuesta técnica de descarte + protocolo | sistema → | Descarte |
| Jefe de carrera / Experto disciplinar | Respuesta a propuesta de descarte | → sistema | Descarte |
| Departamento académico | Solicitud de colección móvil | → sistema | Col. móviles |
| Departamento académico | Formulario oficial de préstamo / rechazo | sistema → | Col. móviles |
| Departamento académico | Solicitud de renovación | sistema → | Col. móviles |
| Departamento académico | Documento de renovación de préstamo | → sistema | Col. móviles |
| Departamento académico | Solicitud de restitución | sistema → | Col. móviles |
| Departamento académico | Restitución de libro dañado | → sistema | Col. móviles |
| Proveedor | Solicitud de cotización | sistema → | Catalogación |
| Proveedor | Cotización | → sistema | Catalogación |
| Proveedor | Libros adquiridos / URL de acceso (físicos y digitales) | → sistema | Catalogación |
| Institución receptora | Libros descartados + listado | sistema → | Descarte |
| Institución receptora | Acuse de recibo (informal) | → sistema | Descarte |
| Autoridades universitarias | Mandato de actividades institucionales | → sistema | Serv. comunitarios |
| Contraloría | Solicitud de listado de inventario | → sistema | Inventario |
| Contraloría | Listado de inventario (incluye colecciones móviles) | sistema → | Inventario |
| DSI | Carga masiva de datos de usuarios (estudiantes, académicos, funcionarios) | → sistema | Circulación |

> **Ojo:** el flujo "Documento de renovación de préstamo" antes se llamaba "Renovación firmada". En los registros no aparece ninguna firma, por eso cambió el nombre.

---

## 2. Almacenes de datos

| ID | Almacén | Contenido | Quién escribe | Quién lee |
|---|---|---|---|---|
| A1 | **Horizont** | Ver detalle abajo | Catalogación, Circulación, Inventario, Descarte, Col. móviles (y la carga del DSI) | Todos los procesos |
| A2 | **Excel de registro de ingreso** | Carrera o transversal, n.º de registro, autor, título, edición, año, observaciones, origen (adquisición/donación). Registro informal, a mano | Catalogación | Catalogación (el n.º de registro se timbra en el libro) |
| A3 | **Drive de libros digitalizados** | Copias digitales de libros físicos, también tesis, mapas y fotos. No genera estadísticas de uso | Catalogación | Circulación (mediante link) |
| A4 | **Excel de inventario / libros perdidos** | Resultado de cada inventario y listado acumulado de perdidos | Inventario | Inventario (lo usa en los inventarios siguientes) |
| A5 | **Drive de actas de descarte** | Acta (Excel) con todos los libros dados de baja | Descarte | Uso interno |
| A6 | **Listado de colecciones móviles** | Libros prestados a departamentos, su ubicación y los formularios oficiales | Col. móviles | Inventario (para el listado que pide Contraloría) |

**Detalle de A1 — Horizont:**
- Catálogo MARC21, con clasificación Dewey y Cutter.
- Existencias e ítems de distintos tipos:
  - libros
  - logias
  - sillas (ingreso a sala)
  - notebooks y computadores
  - bicicletas
  - audífonos
  - mapas
  - materiales
- Usuarios y roles.
- Préstamos y transacciones.
- Multas y sanciones.
- Normativas de préstamo según tipo de usuario × tipo de ítem, con tiempos parametrizados.
- Sede del ítem.
- Estados del ítem:
  - estante / disponible
  - PT (procesos técnicos)
  - prestado
  - prestado departamento
  - inventario
  - en tránsito
  - extraviado
  - baja
- **No guarda la ubicación física del libro.**

**Información que no queda en ningún almacén** (sirve como hallazgo para el diagnóstico):
- Los reportes de acreditación no se guardan en ningún lugar oficial.
- La planificación de servicios comunitarios existe solo "en la cabeza" de la jefa de biblioteca.
- No hay registro de retroalimentación de las actividades.
- Las solicitudes y respuestas llegan por correo, sin formato estándar.

**Documentos normativos** (opcionalmente se pueden modelar como un almacén "Reglamentos" que solo se lee):
- Reglamento de préstamo, multas y sanciones (antiguo).
- Reglamento o protocolo de descarte.
- Reglamento de colecciones móviles.

---

## 3. Flujos internos entre procesos y almacenes

| Desde | Hacia | Flujo |
|---|---|---|
| Catalogación | A1 Horizont | Registro MARC, existencias, tipo de ítem, sede |
| Catalogación | A2 Excel registro | Datos de ingreso del libro |
| Catalogación | A3 Drive digitalizados | Archivo digitalizado |
| Catalogación | Circulación | Ítem procesado y disponible / link del libro digital |
| DSI (externo) | A1 Horizont | Datos de usuarios (pasa por Circulación como gestión de usuarios) |
| Circulación | A1 Horizont | Préstamos, devoluciones, ingresos a sala, multas, usuarios honorarios |
| A1 Horizont | Circulación | Disponibilidad, normativas, datos de usuario, estado de multas |
| A1 Horizont | Acreditación | Préstamos, títulos, usuarios y RUT por carrera (export Excel) |
| A1 Horizont | Descarte | Listado de libros con n.º de préstamos y fecha del último préstamo |
| Descarte | A1 Horizont | Estado "baja" y luego eliminación |
| Descarte | A5 Drive actas | Acta de descarte |
| Descarte | Col. móviles | Libros candidatos a colección móvil (la solicitud puede originarse en el descarte) |
| Col. móviles | A1 Horizont | Estado "prestado departamento" |
| Col. móviles | A6 Listado col. móviles | Libros prestados, ubicación, formularios |
| A6 Listado col. móviles | Inventario | Datos de colecciones móviles para el listado general |
| A1 Horizont | Inventario | Ítems en circulación según lugar, colección y tipo |
| Inventario | A1 Horizont | Estados inventario / en tránsito / extraviado; eliminación de perdidos |
| Inventario | A4 Excel inventario | Resultado del inventario y listado de perdidos |

> **Para revisar en el nivel 1:**
> - **Agujeros negros:** ningún proceso puede recibir entradas sin producir alguna salida (escribir en un almacén cuenta como salida).
> - **Milagros:** ningún proceso puede producir salidas sin entradas.
> - **Agujeros grises:** cada salida debe poder generarse con las entradas que tiene el proceso. Por ejemplo, Acreditación necesita leer A1 para generar el reporte.

---

## 4. Detalle por proceso

### 4.1 Acreditación

- **Objetivo:** entregar a las carreras los informes estadísticos de uso de la biblioteca que necesitan para su acreditación.
- **Disparador:** correo del jefe de carrera. Puede llegar en cualquier momento, aunque se podría prever qué carreras están en proceso de acreditación.
- **Frecuencia:** todos los años, con distintas carreras.
- **Actores internos:** personal de biblioteca que elabora el reporte *(pendiente: quién exactamente)*.
- **Entidad externa:** Jefe de carrera.
- **Pasos (AS-IS):**
  1. Recibir la solicitud por correo. No tiene un formulario consistente: puede ser informal, y lo más común es que llegue el requerimiento "en blanco". *Interpretación:* llega el cuadro o formato vacío, que la biblioteca devuelve lleno.
  2. Recibir del jefe de carrera la bibliografía del programa académico.
  3. Extraer un Excel desde Horizont. Antes era un Excel general gigante; con el sistema nuevo entrega solo los datos de libros solicitados por carrera.
  4. Filtrar manualmente:
     - cruzando con los RUT de estudiantes de la carrera (que están en Horizont gracias a la carga del DSI), **o**
     - separando por los títulos de la bibliografía.
     - Siempre con una ventana de 5 años.
  5. Elaborar el reporte (llenar el cuadro).
  6. Enviar al solicitante el cuadro lleno y el Excel con la información de la bibliografía.
- **Lo que más se pide:**
  - Uso de los libros declarados en los programas (de hoy a 5 años atrás).
  - Uso de la biblioteca por estudiantes de la carrera o en general (incluye el uso en sala).
  - Títulos disponibles en la biblioteca.
- **Reglas de negocio:** los recursos bibliográficos no deberían tener más de 5 años de antigüedad.
- **Problemas observados:**
  - El proceso es manual y "al ojo".
  - Es propenso a errores y a veces hay datos duplicados.
  - El reporte no se guarda en ningún lugar oficial.
  - Hoy está en el nivel **básico** de 3 niveles de automatización de reportes.
- **TO-BE (no dibujar):**
  - Generar el reporte "con un botón" (nivel avanzado).
  - Integración: avisos preventivos cuando un ítem está en un estado cuestionable.
- **Contexto:** existe una Unidad de acreditación, pero la biblioteca no interactúa con ella; lo hacen los jefes de carrera.

### 4.2 Catalogación

- **Objetivo:** registrar el ingreso de material (por donación o por compra), catalogarlo, procesarlo físicamente y entregarlo a circulación.
- **Actores internos:**
  - Bibliotecólogos o catalogadores.
  - Procesos Técnicos (PT).
  - Personal del mesón de atención (recibe las donaciones).
- **Entidades externas:** Donante, Jefe de carrera / Experto disciplinar, Proveedor.

#### a) Ingreso por donación
1. El libro llega por una de dos vías:
   - lo dejan en el mesón de atención, donde se le pide un correo al donante, o
   - lo dejan en "libros libres", y muchas veces no queda contacto.
2. Si hay contacto, se envía un correo de agradecimiento. El donante no recibe nada más y se desliga del proceso.
3. ◇ **¿El libro está en buen estado?**
   - **No** → queda en libros libres.
   - **Sí** → sigue al paso 4.
4. Se consulta la relevancia a un experto por correo (profesor, jefe de carrera, experto disciplinar).
5. ◇ **¿El experto lo considera relevante?**
   - **No, o no responde** → queda en libros libres. Si no hay respuesta, se asume que no es relevante.
   - **Sí** → ingresa al sistema registrado como **donación**.
- **Criterios:** el libro debe ser relevante para el alumnado y tener información actualizada.

#### b) Ingreso por compra
1. El jefe de carrera pide ayuda con la cotización e indica la bibliografía de interés.
2. La biblioteca solicita la cotización al proveedor y la recibe.
3. La biblioteca entrega la cotización al jefe de carrera.
4. La carrera tramita la licitación. *Esto queda fuera del sistema.*
5. El proveedor entrega los libros **directamente** a la biblioteca. Los libros digitales siguen el mismo circuito.
6. Todos los libros comprados se ingresan y se registran como **adquisición**.

#### c) Registro y procesamiento (material físico)
1. Se registra el libro en el Excel de ingreso (A2). Es un registro informal, a mano, que funciona como inventario.
2. Se cataloga bibliográficamente en Horizont (A1) con formato MARC21, clasificación Dewey y Cutter. **No tiene relación con el Excel.**
3. Al ingresar el ítem se selecciona su tipo, y según ese tipo se despliega el formulario correspondiente.
4. Se crean las existencias y se define el destino o sede (biblioteca central, instituto, etc.) según necesidad.
5. **Procesamiento técnico** (el ítem queda en estado PT):
   - plastificar
   - poner etiqueta con Dewey, Cutter, año y copias
   - poner código de barras de inventario
   - timbrar adentro con el n.º de registro del Excel
   - colocar la cinta metálica de seguridad
6. Se entrega a circulación y se coloca en la estantería según Dewey. A veces se coloca mal, y no todos los libros quedan en estantería.

#### d) Libros digitales
- **Digitalizados** (copia digital de un libro físico):
  - Se escanean con el robot Kabis 700.
  - Se priorizan la bibliografía básica y complementaria de carreras con alumnos con discapacidad, y luego la de todas las carreras.
  - Se guardan en el Drive (A3).
  - Se crea un registro MARC sin existencia.
  - Solo se pueden abrir con correo institucional.
- **Comprados** (en plataformas):
  - Se crea un registro MARC y se enlaza la URL.
  - Se asume que las licencias son perpetuas, por lo que no hay renovaciones.
- **Ambos tipos** pasan a circulación enlazando el link.
- También hay tesis, mapas y fotos digitales.

**Problemas observados:**
- Hay doble registro (Excel y Horizont) sin relación entre ambos.
- El Drive no genera estadísticas de uso.
- Los libros digitalizados se apoyan en un vacío legal de derechos de autor.
- Hay errores de ubicación en estantería.

**TO-BE (no dibujar):**
- Migrar los libros del Drive a una plataforma o espacio dedicado.
- Capacitar estudiantes para la digitalización.

### 4.3 Circulación

- **Objetivo:** gestionar préstamos y devoluciones de todo tipo de ítems, el ingreso a sala, el acceso a material digital y las multas.
- **Actores internos:** personal de mesón o circulación.
- **Entidades externas:** Usuario, Comunidad externa / Invitado, DSI, Jefe de carrera (memo de honorarios).

#### a) Gestión de usuarios
- El DSI hace una carga masiva desde el SDI a Horizont. Incluye estudiantes, académicos y funcionarios.
- Los **honorarios** quedan fuera de esa carga. Se ingresan a mano en Horizont con el memo que envía el jefe de carrera (nombre y RUT).
- Cada usuario se crea con un **rol**.
- Si la persona no está en Horizont, se usa el usuario genérico **"invitado"**, que solo tiene acceso a los servicios dentro de la biblioteca.

#### b) Préstamo
1. El usuario solicita un ítem y entrega su RUT o nombre.
2. ◇ **¿El usuario está en Horizont?**
   - **No** → se usa el usuario "invitado" (solo servicios en sala).
   - **Sí** → sigue al paso 3.
3. Se aplica la normativa según tipo de usuario × tipo de ítem, con su tiempo parametrizado.
4. Se registra el préstamo en Horizont.

**Caso de las logias:**
- Se catalogan como un tipo de documento.
- La logia es el "título" y cada uno de sus 6 puestos es una "copia".
- Se necesitan los RUT de 3 personas para pedirla.
- La llave tiene código de barras.

#### c) Devolución y multas
1. Se registra la devolución.
2. ◇ **¿Se devolvió dentro del plazo?**
   - **Sí** → termina el proceso.
   - **No** → se genera una **multa** (en dinero, sin límite de monto) y una **sanción** (no puede pedir nada durante un tiempo).
3. Desde Horizont se imprime una "boleta" de la multa.
4. El usuario paga en Tesorería. *Esto ocurre fuera del sistema.*
5. El usuario vuelve con el comprobante y se elimina la multa.

*(pendiente)* No está claro si al presentar el comprobante también se levanta la sanción o si esta corre por tiempo.

#### d) Ingreso a sala
- Se pide el RUT y se registra como préstamo y devolución inmediata de un "puesto de estudio" (silla).
- Ahora es **opcional**.
- Problema: con fila de gente se vuelve muy lento ("rut-presto-devuelvo" a cada rato).
- Este registro alimenta las estadísticas de uso en sala que pide Acreditación.

#### e) Consulta y material digital
- Consulta en línea de la disponibilidad del catálogo.
- Los libros digitales se entregan mediante un link; requieren correo institucional.
- Como los libros digitalizados están en el Drive, no hay estadísticas de su uso.

**Ítems que se prestan:**
- libros
- logias
- sillas
- notebooks y computadores
- bicicletas
- audífonos
- mapas
- materiales

**Problemas observados:**
- El reglamento de multas y sanciones es antiguo.
- El registro de ingreso a sala es lento.
- Los espacios (logias) se modelan como libros, como una solución improvisada.

### 4.4 Servicios comunitarios

- **Objetivo:** cumplir el rol social e institucional de la biblioteca: apoyar a los estudiantes y servir de enlace entre el conocimiento universitario y la comunidad.
- **Actores internos:**
  - Jefa de biblioteca (planificación).
  - Comité creativo.
  - Administración de la biblioteca.
  - Personal voluntario de la biblioteca.
- **Entidades externas:** Comunidad externa / Invitado, Autoridades universitarias.

#### a) Actividades propias de la biblioteca
1. La jefa de biblioteca planifica. Esta planificación no está documentada.
2. Se genera una propuesta de actividad.
3. El **Comité creativo** evalúa:
   - si la actividad se puede hacer
   - cuándo y cómo
   - si topa con otra actividad
   - su complejidad
4. ◇ **¿Tiene visto bueno?**
   - **No** → se puede reconsiderar 🔁 (vuelve al paso 3).
   - **Sí** → sigue al paso 5.
5. El propio personal organiza la actividad como voluntarios.
6. Se difunde y se ejecuta.
7. No hay informe, encuesta ni retroalimentación formal; solo comentarios de boca en boca.

#### b) Actividades propuestas por terceros (internos o entidades externas)
1. Envían un correo a administración. No hay formulario fijo.
2. ◇ **¿Se aprueba?**
3. Se responde por correo con un sí o un no.

*(pendiente)* No está claro si estas propuestas también pasan por el Comité creativo.

#### c) Mandatos institucionales
- Las autoridades mandatan la participación en ferias, universidad abierta y visitas institucionales.

**Comité creativo:**
- Tiene representantes de recurso físico, recurso tecnológico, bibliotecólogos, procesos técnicos, asistentes y otras áreas.
- Se forma cada semestre y va rotando.
- Sus integrantes los elige arbitrariamente la jefa de biblioteca.

**Ejemplos de actividades realizadas:**
- Actividades de invierno para niños.
- Talleres de escritura creativa abiertos a estudiantes.

**Problemas observados:**
- Se logran levantar pocas actividades.
- La planificación es informal.
- Las solicitudes no tienen formulario.
- No hay evaluación posterior de las actividades.

**TO-BE (no dibujar):** encuestas de satisfacción e informes de actividad.

**Fuera de alcance:** ciencia abierta y difusión de investigaciones.

### 4.5 Inventario

- **Objetivo:** verificar la existencia física de los recursos bibliográficos y depurar los perdidos.
- **Frecuencia:** periódica, idealmente anual. Dura aproximadamente 3 meses.
- **Actores internos:**
  - Bibliotecaria (supervisa entre cada paso; no hay autorizaciones formales).
  - Asistentes (orden de estanterías y lectura de códigos).
- **Entidad externa:** Contraloría (solicita el listado de inventario).

**Pasos:**
0. **Actividad continua previa:** ordenar físicamente las estanterías según la clasificación, de forma rigurosa. Se hace todos los días, en horarios definidos por las asistentes.
1. **Seleccionar el alcance** según lugar, colección y tipo de ítem. No siempre se inventaría todo de una vez; depende de lo disponible. Solo entran los ítems que están en circulación (en estante o disponibles).
2. Cambiar los ítems seleccionados de estado "estante" a estado "inventario".
3. Leer el código de barras libro por libro con el sensor. Cada ítem leído queda "en tránsito" y se genera la lista de lo que está en la colección.
4. Hacer una segunda revisión.
5. ◇ **¿El ítem fue encontrado?**
   - **Sí** → termina para ese ítem.
   - **No** → queda en estado "inventario" o "extraviado".
6. ◇ **¿Lleva más de 2 años sin aparecer?**
   - **No** → se mantiene en el listado de perdidos.
   - **Sí** → se da de baja y se elimina del software.
7. Se genera el listado de libros perdidos en Excel (A4), que se usa en los inventarios siguientes.
8. Se elabora el informe o balance final. **Es interno**: se confirmó en el seguimiento.

**Atención a Contraloría:**
- Contraloría solicita el listado del inventario general de la biblioteca, que incluye las colecciones móviles (A6).
- *(pendiente)* ¿Se le entrega el Excel del último inventario (A4) o un listado actual sacado de Horizont?

**Problemas observados:**
- Horizont no guarda la ubicación física del libro.
- Es un trabajo físico intensivo.
- La selección del alcance tiene que ser rigurosa.

### 4.6 Descarte

- **Objetivo:** sacar de la colección el material que ya no corresponde, con criterios reglamentados. Responde a un cambio de paradigma: gestionar eficientemente el recurso bibliográfico en vez de solo acumular libros. Como la biblioteca es pública, el proceso tuvo que oficializarse.
- **Frecuencia:** anual. La meta es descartar 1.000 copias al año.
- **Actores internos:**
  - Bibliotecólogas (propuesta técnica).
  - Procesos Técnicos y asistentes (preparación física).
- **Entidades externas:** Jefe de carrera / Experto disciplinar, Institución receptora.

**Pasos:**
1. La bibliotecóloga extrae de Horizont el Excel con todos los libros de la biblioteca.
2. Filtra y ordena manualmente por número de préstamos y fecha del último préstamo. La separación por temática y por carrera también es manual.
3. Elabora la **propuesta técnica**, que indica la cantidad de copias, la razón y el lugar de destino. Debe considerar al menos:
   - material obsoleto por calidad o pertinencia (no solicitado en 30 años)
   - material deteriorado
   - material que constituya riesgo biológico
   - casos de fuerza mayor
   - soportes ilegibles (CD, disquetes, casetes)
   - material de más de 5 años (puede considerarse)
4. Envía por correo al jefe de carrera, departamento o experto:
   - la propuesta técnica en Excel (título, autor, año, n.º de préstamos)
   - la resolución del procedimiento (protocolo)
   - Nota: ninguna autoridad pide la propuesta; es iniciativa de la biblioteca.
5. ◇ **¿El experto responde?**
   - **No** → se insiste 🔁 (vuelve al paso 4). La respuesta es obligatoria para poder descartar.
   - **Sí** → sigue al paso 6. El formato de respuesta no es estándar: algunos responden sí o no por libro, otros "sí a todo", otros con observaciones.
6. ◇ **¿El libro es transversal?** Si es así, se envía a varias carreras, y basta que **una** diga que lo necesita para que no se descarte.
7. *(alternativa)* Algunos libros pueden derivarse a colecciones móviles.
8. **Preparación física** de cada libro (quitar membrete, etc.) y cambio a estado "baja" en Horizont. Es la parte más tediosa.
9. Se gestiona un lugar de destino (colegio, cárcel, centro de reinserción social) y se entregan los libros. La institución receptora da un acuse de recibo informal.
10. Se elabora el **acta de descarte** (Excel con todos los libros dados de baja) y se guarda en el Drive interno (A5).
11. Se elimina el libro de Horizont.

**Notas:**
- El descarte no considera el material digital.
- La prioridad es mantener la bibliografía más pertinente, porque el espacio es limitado.

**Problemas observados:**
- El filtrado es manual.
- El proceso de selección es largo.
- Las respuestas de los expertos no tienen formato estándar y hay que insistir para obtenerlas.

### 4.7 Colecciones móviles

- **Objetivo:** prestar libros a departamentos académicos por períodos largos, con un reglamento propio.
- **Departamentos actuales:** Derecho, Auditoría, Técnico en Enfermería y Gaia Antártica.
- **Actores internos:** personal de biblioteca que gestiona el préstamo.
- **Entidad externa:** Departamento académico.

**Pasos:**
1. **Disparador** (uno de dos):
   - El director de departamento envía un correo, sin formato, **o**
   - la solicitud se origina desde el proceso de descarte.
2. ◇ **¿Se aprueba la solicitud?**
   - **No** → se envía el rechazo.
   - **Sí** → sigue al paso 3.
   - Regla: al menos una copia debe quedar en la biblioteca.
3. La biblioteca llena el **formulario oficial** del préstamo con la información.
4. En Horizont se cambia el estado a "prestado departamento", **antes** de entregar.
5. Se entregan los libros. El préstamo dura 1 año.
6. Durante el préstamo, los usuarios pueden solicitar esos libros en el departamento.
7. **Renovación anual** 🔁: la biblioteca insiste (por correo o yendo en persona) para que se renueve el documento.
8. ◇ **¿Hay daño?** El departamento debe restituir el libro. Esto nunca ha ocurrido.
   - Corrección: las notas originales decían "reponerlo monetariamente"; la respuesta de seguimiento indica restitución del libro.
9. Se guarda la lista de libros prestados y su ubicación (A6), porque se incluye en el listado de inventario que puede pedir Contraloría.

*(pendiente)* ¿Cómo termina o se devuelve una colección móvil?

**Problemas observados:**
- Las solicitudes llegan sin formato.
- La renovación depende de insistir.

---

## 5. Actores internos (carriles para el BPMN)

| Actor | Participa en |
|---|---|
| Jefa de biblioteca | Planificación de servicios comunitarios, elección del comité creativo |
| Bibliotecólogas | Catalogación, propuesta técnica de descarte, supervisión de inventario |
| Procesos Técnicos (PT) | Procesamiento físico (catalogación), preparación de libros descartados |
| Asistentes | Orden de estanterías, lectura de códigos en inventario, apoyo general |
| Personal de mesón / circulación | Préstamos, devoluciones, ingreso a sala, recepción de donaciones, boletas de multa |
| Comité creativo | Evaluación de actividades |
| Administración (biblioteca) | Respuesta a propuestas de actividades de terceros |

> En BPMN, las entidades externas van como **pools separados** (por ejemplo, Jefe de carrera, Departamento, Proveedor) y se conectan con flujos de mensaje. Los actores internos van como **carriles** dentro del pool "Biblioteca".
> La asignación exacta de algunas tareas a cada actor no está confirmada; por ejemplo, quién elabora los reportes de acreditación.

---

## 6. Pendientes y supuestos

| # | Tema | Estado / supuesto actual |
|---|---|---|
| 1 | ¿Quién elabora los reportes de acreditación? | Pendiente |
| 2 | Listado para Contraloría: ¿Excel del último inventario o listado actual de Horizont? | Pendiente |
| 3 | ¿Las propuestas de actividades de terceros pasan por el Comité creativo? | Pendiente (supuesto: las responde administración) |
| 4 | ¿El comprobante de pago levanta también la sanción? | Pendiente |
| 5 | ¿Cómo termina o se devuelve una colección móvil? | Pendiente |
| 6 | Licencias de libros digitales | Supuesto: perpetuas |
| 7 | Requerimiento "en blanco" en acreditación | Interpretación: llega el cuadro vacío para llenarlo |
| 8 | Restitución por daño en colecciones móviles | Definida, nunca ha ocurrido |

---

## 7. Contexto para el informe (fuera de los diagramas)

- **Tesorería:** recibe el pago de las multas. Interactúa solo con el usuario, que lleva la boleta impresa desde Horizont y vuelve con el comprobante.
- **Unidad de acreditación:** existe, pero se relaciona solo con los jefes de carrera.
- **Licitación de compras:** la tramita la carrera después de recibir la cotización.
- **SDI:** sistema desde el cual el DSI hace la carga masiva hacia Horizont.
- **Ciencia abierta:** se excluye del alcance del proyecto.
