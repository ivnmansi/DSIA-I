# Levantamiento de procesos — Biblioteca (versión complementada)

> **Fuentes:**
> - Notas del levantamiento inicial (plantilla de preguntas de servicios).
> - Respuestas de seguimiento por WhatsApp (16-10-2026).
> - Aclaraciones y decisiones del equipo durante la construcción del DFD nivel 0.
>
> **Convención usada en este documento:**
> - El texto normal es la transcripción de las notas originales, con ortografía corregida y redacción ordenada, sin cambiar el contenido.
> - **[Complemento]** = información que se agregó a partir de las respuestas de seguimiento o de las aclaraciones del equipo.
> - **[Corrección]** = información que reemplaza lo que decían las notas originales.
> - **[Fuera de alcance]** = contenido que se conserva como registro, pero que no se modelará.

---

## 1. Acreditación

Se necesitan informes estadísticos que se puedan generar en cualquier momento en que se requieran. Este servicio no existe. El sistema nuevo que se está implementando entrega los datos de libros solicitados por carrera, pero no automatiza la reportabilidad. La idea, en el caso de acreditación, es reducir el tiempo de elaboración de estos reportes.

Esto se hace todos los años, con diferentes carreras.

**Cómo funciona actualmente:**
- La solicitud del reporte puede llegar en cualquier momento. Sin embargo, se podría saber qué carreras van a estar en proceso de acreditación y que, por lo tanto, van a pedir el reporte en algún momento.
- La solicitud la hace el jefe de carrera por correo. No hay un formulario consistente: se puede enviar de manera informal, o se puede enviar el requerimiento en blanco, que es lo más común.
- Lo que más se pide, por carrera, es:
  - el uso de los libros declarados en sus programas académicos, de hoy a 5 años atrás, ya que los recursos bibliográficos no deberían tener más de 5 años de antigüedad;
  - el uso de la biblioteca por los estudiantes de la carrera o en general;
  - los títulos disponibles en la biblioteca.
- La información se saca de la plataforma Horizont, que entrega un Excel gigante y general con la totalidad de los registros y los préstamos.
- La información de ese Excel se separa manualmente. Por ejemplo, si se necesita algo de una carrera, se cruza con los RUT de esa carrera o se separa a mano por los libros de la bibliografía.
- Se elabora el reporte.
- A quien hizo la solicitud se le envía el cuadro lleno y, además, un Excel con la información de la bibliografía. Este Excel se hace a mano, "al ojo", por lo que tiende a tener errores y a veces trae información duplicada. Contiene datos de los últimos 5 años y no queda guardado en ningún lugar oficial.

> **[Complemento]** Los RUT por carrera están en la base de datos de Horizont. Esa base se actualiza mediante la carga masiva que hace la Dirección de Servicios Informáticos (DSI). Ver la sección 3.

> **[Complemento]** La bibliografía de los programas académicos la entrega el jefe de carrera.

**Sistema nuevo:**
- Ahora el Excel entrega solo lo que se pide.

**Necesidad:**
- Automatizar el sistema de reportes.

Acreditación distingue 3 niveles de generación de reportes, según qué tan manual es el proceso. Actualmente la biblioteca está en el nivel básico. El nivel avanzado sería que, con un solo botón, se genere todo lo que se requiere.

Otro proceso asociado a acreditación es la integración: si se detecta que un ítem está en un estado cuestionable, se emite un aviso preventivo para mejorarlo. Hoy esto no se hace, pero sería lo ideal.

El uso en sala también forma parte de lo que se reporta.

> **[Complemento]** Existe una Unidad de acreditación en la universidad, pero la biblioteca no interactúa directamente con ella; los que se relacionan con esa unidad son los jefes de carrera. Por eso no se incluye en los diagramas y solo se menciona en el informe.

---

## 2. Catalogación

En este proceso se registra el ingreso de libros.

### Ingreso por donación

**Criterios para aceptar un libro donado:**
- El libro tiene que ser relevante para el alumnado y tener información actualizada.
- Se seleccionan solo los que realmente sirven a la comunidad académica; no todos se ingresan al sistema.
- Los que se ingresan quedan registrados como **donación**.
- Los que no pasan el filtro quedan en "libros libres".

**Consulta de relevancia:**
- Se consulta a un experto si el libro es relevante. Puede ser por correo a un profesor, al jefe de carrera, a un experto disciplinario, etc.
- Si el experto no contesta, se asume que el libro no es relevante.
- La consulta se hace únicamente si el libro está en buen estado.

**Relación con el donante:**
- Al dejar los libros, el donante solo recibe un correo de agradecimiento y luego se desliga del proceso.
- No siempre se tiene el contacto de quien dona.
- A veces dejan los libros en "libros libres" y otras veces en el mesón de atención, donde se le pide el correo.

### Ingreso por compra

Todos los libros comprados se ingresan. Los profesores jefe hacen la lista de títulos que se requieren, y los libros se registran como **adquisición**.

> **[Complemento]** El circuito de compra funciona así:
> 1. Las carreras piden ayuda a la biblioteca con la cotización e indican la bibliografía de interés.
> 2. La biblioteca hace la cotización con los proveedores.
> 3. La carrera tramita la licitación.
> 4. Los libros comprados llegan directamente del proveedor a la biblioteca.
>
> Las compras de libros digitales siguen este mismo circuito.

### Pasos del registro

1. Llega un libro nuevo (por ejemplo, donado).
2. Se registra en un Excel, de manera informal y a mano, que funciona como una especie de inventario. Se anota:
   - de qué carrera es, o si es transversal
   - número de registro
   - autor
   - título
   - edición
   - año
   - observaciones
   - si es suscripción o donación
3. Se cataloga bibliográficamente según formato en el sistema Horizont, que no está relacionado con el Excel anterior. Esto sirve para entregar información a los usuarios y sigue formatos internacionales (sistema de metadatos MARC21). En Horizont queda registrada la catalogación Dewey y Cutter.
4. Se coloca el libro en la estantería según la clasificación internacional Dewey.
   - No todos los libros quedan en estantería.
   - Se crean las existencias del libro y los libros se distribuyen.
   - Si el libro está en PT (procesos técnicos), significa que lo están procesando.
   - A veces se coloca mal en la estantería.
5. **Procesamiento técnico:**
   - plastificar
   - poner la etiqueta con Dewey, Cutter, año y copias
   - poner el código de barras de inventario
   - timbrar adentro el número que tiene el libro en el Excel de registro
   - colocar la tira de metal (etiqueta de seguridad para la alarma, sensores electromagnéticos)
   
   Al terminar el procesamiento técnico, el libro se entrega a circulación.
6. Otra tarea de procesos técnicos es definir hacia dónde va el libro (biblioteca central, instituto, etc.). Horizont también tiene un campo de sede. Esto se hace según necesidad.

> **[Complemento]** Cuando se ingresa un ítem a Horizont, se selecciona su tipo, y según ese tipo se despliega el formulario de información correspondiente. Esto se menciona en la sección de Circulación, pero corresponde a Catalogación.

### Libros digitales

Hay dos tipos de libros digitales: los que se compran y los que se digitalizan (libros físicos a los que se les hace una copia digital).

**Libros digitalizados:**
- Se guardan en un Drive de la biblioteca y se crea un registro MARC en Horizont.
- Se catalogan igual que un libro físico, pero sin existencia.
- Solo se pueden abrir con correos institucionales.
- Esto choca con temas de derechos de autor, pero se basa en un vacío legal.
- Se digitaliza la bibliografía básica y complementaria de las carreras con alumnos con discapacidad, y también la bibliografía básica y complementaria de todas las carreras.
- La digitalización la hace un robot que escanea los libros automáticamente (Kabis 700). Se quiere que de esto se encarguen estudiantes capacitados.

**Libros comprados:**
- Se compran en plataformas de libros digitales.
- Se crea el registro MARC y se enlaza la URL del libro en la página.

> **[Complemento]** Para efectos del modelado, se asume que las licencias de los libros digitales comprados son perpetuas, por lo que no hay procesos de renovación.

La idea sería pasar los libros del Drive a otra plataforma, por ejemplo a un espacio dedicado. Los libros que están en el Drive no tienen estadísticas.

También hay tesis, mapas y fotos digitales.

Los libros digitales pasan a circulación enlazando el link.

---

## 3. Circulación

### Libros digitales

Como están en el Drive, no tienen estadísticas de uso, y además hay vacíos legales de derechos de autor. Se ponen a disposición a través de un link.

### Préstamos de áreas, libros, bicicletas y computadores

- **Transacciones:** en línea se puede consultar qué libros están disponibles; se pueden prestar, etc. El ítem queda disponible para su uso.
- **Ítems que no son libros (logias):**
  - Las logias de estudio se catalogan en Horizont como si fueran un libro, y sus préstamos se manejan de la misma forma.
  - Las llaves de las logias tienen código de barras, igual que los libros.
  - Se necesitan los RUT de las 3 personas que piden la logia; cada logia tiene 6 puestos.
  - La logia de estudio es un tipo de documento (como mapa, juego, etc.). Dentro de ese tipo se crea la logia (como el título de un mapa), y cada puesto es una copia.
  - En este mismo registro se puede definir un tiempo parametrizado en Horizont.
- Cuando se pide un libro, el usuario entrega su RUT o su nombre.
- **Multas y sanciones:**
  - Si no se cumple el plazo, el sistema genera una multa, que no tiene límite.
  - Hay multa y sanción: la multa es en dinero, y la sanción impide pedir cualquier cosa durante un tiempo.
  - El reglamento de multas y sanciones es antiguo.

> **[Complemento]** Pago de multas:
> 1. Desde Horizont se imprime una especie de "boleta".
> 2. Con ese papel, el estudiante va a pagar a Tesorería.
> 3. El estudiante vuelve a la biblioteca con el comprobante, y ahí se elimina la multa.
>
> Tesorería no le avisa a la biblioteca. Por eso Tesorería no se incluye en los diagramas.

### Ingreso a la biblioteca

- Al entrar al espacio de la biblioteca se pide el RUT, y la entrada se registra en Horizont como un préstamo de un puesto de estudio (ítem).
- Se presta y se devuelve inmediatamente, solo para registrar la entrada.
- Esto genera problemas de tiempo: si hay una fila de gente, el registro es demoroso, porque es "RUT, presto, devuelvo" a cada rato.
- Ahora registrar la entrada es opcional.

### Otros

- Los notebooks también son ítems de Horizont.
- Las normativas de préstamo dependen del tipo de usuario y del tipo de ítem.
- Cuando se crea un usuario en Horizont, se le asigna un rol.
- **Ítems que existen:**
  - logias
  - sillas (ingreso de gente)
  - libros
  - materiales
  - computadores
  - bicicletas
  - audífonos
  - mapas
- Cuando se ingresa un ítem, se selecciona su tipo, y según ese tipo se despliega el formulario de información (esto es parte de Catalogación).

> **[Complemento]** Origen de los usuarios en Horizont:
> - La Dirección de Servicios Informáticos (DSI) hace una carga masiva desde el SDI a Horizont. Esta carga incluye estudiantes, académicos y funcionarios.
> - Solo quedan fuera los funcionarios a honorarios. Estos se ingresan de forma manual a Horizont, a partir de un memo que envían los jefes de carrera con el nombre y el RUT de cada persona.

---

## 4. Servicios comunitarios

El proceso lo inicia la planificación, que existe más que nada en la cabeza de la jefa de biblioteca. Son las actividades necesarias para cumplir con el rol social e institucional de la biblioteca: apoyar a los estudiantes y servir de enlace entre el conocimiento universitario y la comunidad.

La biblioteca logra levantar pocas actividades. Algunos ejemplos de lo que se ha hecho:
- Actividades de invierno para niños, organizadas por el propio personal de la biblioteca como voluntarios.
- Talleres de escritura creativa abiertos a estudiantes.

Al final, cualquier persona puede acceder a la biblioteca.

> **[Fuera de alcance]** La biblioteca también es una unidad de apoyo para difundir las investigaciones de los investigadores de la universidad.

Si la persona no está en la base de datos de Horizont, se usa un usuario llamado "invitado" y se hace el mismo registro de "prestar silla". Los invitados solo tienen acceso a los servicios dentro de la biblioteca.

> **[Fuera de alcance]** Otro servicio comunitario es la ciencia abierta, cuyo objetivo es entregar conocimiento de forma accesible y abierta. A partir de esto se crean repositorios. Abarca puntos como:
> - acceso abierto a la información
> - lugares abiertos
> - datos abiertos
> - laboratorios abiertos
> - innovación abierta
> - código abierto
> - equipos abiertos
> - ciencia ciudadana (involucrar a la comunidad en las investigaciones)
>
> El equipo decidió excluir ciencia abierta del alcance del proyecto.

Las autoridades mandatan, por ejemplo, la participación en ferias, en universidad abierta y en visitas institucionales.

Más que nada, es la biblioteca la que invita a hacer actividades.

**Actividades propuestas por otros:**
- Si alguien quiere hacer una actividad en la biblioteca, manda un correo a administración, y se le responde con otro correo diciendo sí o no.
- También se permiten entidades externas.
- No hay un formulario fijo.

**Actividades que salen de la biblioteca:**
- Hay un comité creativo de la biblioteca que toma las decisiones.
- El comité evalúa si la idea se puede hacer, cuándo y cómo, y si topa con otra actividad. Algo importante a considerar es la complejidad de la actividad.
- Luego da el visto bueno o el visto malo. Si da visto malo, la idea igual se puede reconsiderar.

**Comité creativo:**
- Tiene representantes de las distintas áreas: recurso físico, recurso tecnológico, bibliotecólogos, procesos técnicos, asistentes, etc.
- Se forma cada semestre y va rotando.
- Sus integrantes los elige arbitrariamente la jefa de biblioteca.

**Después de la actividad:**
- No hay informe, ni retroalimentación sobre lo que se hizo, ni encuesta de satisfacción.
- La única retroalimentación que se recibe es informal, de boca en boca.

---

## 5. Inventario

**Primer paso: seleccionar dónde hacer el inventario.**
- No siempre se hace todo de una vez.
- Según el lugar, también hay colecciones específicas, y depende de lo que esté disponible.
- La selección se hace según **lugar, colección y tipo de ítem**.
- Solo se inventaría lo que está en circulación (en estante o disponible).

**Segundo paso: cambiar el estado de los ítems de "estante" a "inventario".**

**Lectura y revisión:**
- Con el software, se pasa el sensor por el código de barras y el ítem queda "en tránsito". Esto se hace libro por libro.
- Se genera la lista de lo que está en la colección.
- Se hace una segunda revisión para confirmar que los ítems realmente están.
- Si algo no está, queda como "inventario" o "extraviado". Si pasan 2 años y no se vuelve a encontrar, se da de baja.

**Otros datos del proceso:**
- Se inventarían todos los recursos bibliográficos físicos.
- Es importante ser riguroso con la selección de lo que se inventaría.
- Es, más que nada, trabajo físico: buscar los libros y leer los códigos de barra.

**Antes del inventario:** el primer paso es ordenar físicamente las estanterías de forma rigurosa, según la clasificación. Es un trabajo físico que se mantiene durante todo el año: una tarea continua que se hace todos los días, en horarios establecidos por las asistentes.

Los libros en la base de datos no guardan su ubicación física.

**Frecuencia:** el inventario se hace periódicamente, idealmente una vez al año, y demora aproximadamente 3 meses.

**Cierre del inventario:**
- Al terminar, se hace un listado de libros perdidos, que se conserva para los siguientes inventarios. Queda un Excel del inventario.
- Para los libros que no aparecen, se revisa hace cuánto tiempo faltan y se borran: se eliminan del software los libros perdidos.
- Se hace un informe o balance final.

**Supervisión:** la bibliotecaria supervisa entre cada paso. No hay autorizaciones formales.

> **[Corrección]** Las notas originales decían que el listado de libros perdidos se entregaba "a las autoridades". En el seguimiento se aclaró que, al terminar el inventario, el reporte se registra **solo de manera interna**.

> **[Complemento]** Contraloría puede solicitar el listado del inventario general de la biblioteca, que incluye las colecciones móviles. Esta información estaba registrada originalmente en la sección de Colecciones móviles, pero corresponde a Inventario.

---

## 6. Descarte

El descarte consiste en seleccionar un libro y, según algún criterio, sacarlo de la colección. Los criterios están definidos en un reglamento específico.

**Origen del proceso:** la idea del descarte nace de un cambio de paradigma en las bibliotecas: ya no se trata solo de acumular libros, sino de gestionar eficientemente el recurso bibliográfico, y para eso se necesita un procedimiento de descarte. Como la biblioteca es pública, hubo que oficializar el proceso.

### Propuesta técnica

El descarte parte con una propuesta técnica, que elabora un profesional encargado (las bibliotecólogas). Se hace un informe que propone qué se debe descartar.

La propuesta debe considerar al menos:
- material obsoleto por calidad o pertinencia, es decir, que no haya sido solicitado en 30 años;
- material deteriorado;
- material que constituya riesgo biológico;
- casos de fuerza mayor;
- material en soportes que ya no se pueden leer (CD, disquetes, casetes);
- material de más de 5 años, que también puede considerarse.

En el informe se propone la cantidad de copias a descartar, la razón y el lugar de destino.

### Validación con expertos

- El informe se envía a un experto: jefe de carrera, departamento del área disciplinar, etc.
- El experto da el visto bueno e indica cuáles libros sí y cuáles no.
- Se envían por correo:
  - la propuesta técnica en un Excel, con título, autor, año y número de préstamos (el Excel se saca de Horizont);
  - la resolución del procedimiento (protocolo).
- La propuesta técnica no la pide ninguna autoridad.

### Preparación del Excel

- La bibliotecaria saca de Horizont el Excel de todos los libros de la biblioteca.
- Hace un filtrado y un ordenamiento manual según el número de préstamos y la fecha del último préstamo.
- La separación por temática y por carrera también es manual.

### Respuestas de los expertos

- Si un libro es transversal, se envía a varias carreras, y basta con que una de ellas diga que sí lo necesita para que no se descarte.
- Si no responden el correo, se insiste. La respuesta es obligatoria para poder descartar.
- El formato de respuesta no es estándar: algunos responden sí o no por cada libro, otros "sí a todo", otros con observaciones, etc.

### Después de la validación

1. Se trabaja cada libro: se le quita el membrete, etc. En Horizont queda en estado "baja".
2. Se gestiona un lugar de envío (colegio, cárcel, centro de reinserción social, etc.) que reciba los libros descartados.
3. Se elabora un acta de descarte, con un Excel de todos los libros que se dan de baja. El acta queda guardada internamente en un Drive de la biblioteca.
4. Una vez hecha el acta, se elimina el libro del software Horizont.

> **[Complemento]** La institución receptora generalmente entrega un acuse de recibo informal, no estandarizado.

### Otros datos del proceso

- El proceso de descarte es anual.
- El proceso de selección dura bastante. La meta anual es descartar 1.000 copias.
- El descarte no considera el material digital.
- La idea es dar prioridad a la bibliografía más pertinente, considerando que el espacio es limitado.
- La parte más tediosa es la preparación de los libros, que es trabajo físico.

---

## 7. Colecciones móviles

Este proceso ocurre cuando los departamentos se quedan con libros en préstamo. En Horizont, esos libros quedan en estado "prestado departamento". El proceso tiene un reglamento propio.

**Datos generales:**
- Hay colecciones móviles en Derecho, Auditoría, Técnico en Enfermería y Gaia Antártica.
- El préstamo se hace por 1 año, y luego se renueva el documento.
- La idea es que quede al menos una copia en la biblioteca.
- Los libros se pueden solicitar en el lugar donde se hizo el préstamo.

**Renovación:** cuando hay que renovar, la biblioteca tiene que insistir para que se renueve el documento (por correo, yendo en persona, etc.).

**Daño:**
- Notas originales: si hay daño, el departamento debe reponerlo monetariamente.

> **[Corrección]** En el seguimiento se indicó que, en caso de daño, el departamento debería **restituir el libro**, no pagar. Esto todavía no ha ocurrido.

**Registro:**
- La biblioteca guarda la lista de libros prestados y su ubicación, por si fiscaliza Contraloría.

> **[Corrección]** Contraloría no pide específicamente las colecciones móviles: solicita el listado del inventario general de la biblioteca, y dentro de ese listado están las colecciones móviles. Ver la sección 5.

**Solicitud:**
- Si el director de un departamento quiere una colección móvil, manda un correo a la biblioteca, sin formato.
- La biblioteca llena el formulario oficial del préstamo con esa información.
- La biblioteca puede rechazar la solicitud.
- La solicitud también puede originarse desde el proceso de descarte.
- En Horizont, el estado "prestado departamento" se asigna antes de entregar los libros.

> **[Complemento]** En las notas no se menciona ninguna firma en la renovación. En el DFD, el flujo se nombra "Documento de renovación de préstamo".

---

## Anexo A — Respuestas de seguimiento (WhatsApp, 16-10-2026)

| # | Pregunta | Respuesta |
|---|---|---|
| 1 | Cuando se compran libros, ¿la biblioteca hace una cotización y la entrega a alguna unidad, o compra directamente a los proveedores? | Las carreras generalmente piden ayuda con la cotización, y luego ellas tramitan la licitación. |
| 2 | Confirmación: ¿la carrera pide ayuda indicando la bibliografía de interés y la biblioteca ayuda con la cotización? | Sí. |
| 3 | En la actualización anual de la base de estudiantes, ¿les entregan un Excel o se actualiza alguna base de Horizont? | La Dirección de Servicios Informáticos hace una carga masiva desde el SDI a Horizont. |
| 4 | ¿La carga masiva incluye también a académicos y funcionarios? | Sí. Solo quedan fuera los honorarios, que se ingresan de forma manual a Horizont. Los jefes de carrera envían un memo con el nombre y el RUT de los honorarios. |
| 5 | Las multas, ¿se pagan en la biblioteca o en Tesorería? | En Tesorería. |
| 6 | ¿En qué momento se le informa a Tesorería de la multa? | Se imprime una especie de "boleta" desde Horizont, y con ese papel los estudiantes van a pagar a Tesorería. |
| 7 | ¿Tesorería avisa que la multa está pagada, o el estudiante vuelve con el comprobante? | El estudiante vuelve con el comprobante y se elimina la multa. |
| 8 | Al terminar el inventario, ¿se entrega un reporte a alguna unidad o se registra solo internamente? | Solo de manera interna. |
| 9 | Si hay daño en una colección móvil, ¿el departamento paga en Tesorería o repone el libro? | No ha pasado, pero debería restituir el libro. |

## Anexo B — Aclaraciones y decisiones del equipo

| Tema | Aclaración / decisión |
|---|---|
| RUT por carrera | Salen de la base de datos de Horizont, que se actualiza con la carga del DSI. |
| Bibliografía de programas | La entrega el jefe de carrera. |
| Ciencia abierta | Se excluye del alcance. |
| Licencias digitales | Se asumen perpetuas. |
| Institución receptora (descarte) | Entrega un acuse de recibo informal, no estandarizado. |
| Compras | Los libros comprados llegan directo del proveedor. Los digitales siguen el mismo circuito de cotización y licitación. |
| Unidad de acreditación | Existe, pero la biblioteca no interactúa con ella. Solo se menciona en el informe. |
| Inventario | No entrega reportes externos, salvo el listado que solicita Contraloría. |
| Contraloría | Solicita el listado del inventario general, que incluye las colecciones móviles. |
