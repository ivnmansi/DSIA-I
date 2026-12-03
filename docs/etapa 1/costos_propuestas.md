# Estimación de costos de las propuestas

Investigación de costos para las dos propuestas del capítulo 6 del informe:

1. **Propuesta 1:** repositorio digital (NAS + BookOrbit).
2. **Propuesta 2:** tótem de autoatención para el registro de ingreso.

Todos los montos están en **pesos chilenos (CLP), con IVA incluido** cuando corresponde. La consulta de precios se hizo el **3 de diciembre de 2026**. Son precios de lista en tiendas o portales chilenos, no cotizaciones formales: antes de comprar hay que pedir cotizaciones a proveedores (por ejemplo, vía Mercado Público / convenio marco).

## 1. Supuestos generales

| Supuesto | Valor | Fuente / justificación |
| :--- | :--- | :--- |
| Tipo de cambio | 1 USD = $1.000 CLP | Dólar observado del Banco Central: $1.001,17 el 17-11-2026 [S1, S2] |
| IVA | 19 % | Se suma a los precios publicados sin IVA |
| Horas laborales al mes | 180 h | Jornada de 42 h semanales (Ley 21.561, vigente desde abril de 2026) × 4,33 semanas |
| Costo empleador sobre el sueldo bruto | +7 % | Seguro de cesantía 2,4 %, SIS ~1,6–1,9 %, mutual 0,93 %, Ley SANNA 0,03 %, cotización de la reforma de pensiones ~1 % [S3, S4, S5] |
| Tarifa eléctrica (Punta Arenas, Edelmag) | $140,41 / kWh | Cargo de energía en la resolución de la CNE publicada en el Diario Oficial (marzo de 2026) [S6]. Es el valor aproximado: la tabla no indica a qué tarifa corresponde exactamente |
| Contingencia | 10 % sobre la inversión inicial | Práctica habitual en presupuestos de proyectos TI, para cubrir variaciones de precio y horas |

## 2. Mano de obra

El valor de la hora se calcula como `sueldo bruto mensual × 1,07 / 180 h`.

### 2.1 Cómo se calculó

El costo de mano de obra de cada tarea se obtiene en cuatro pasos:

1. **Sueldo bruto de referencia por rol.** Se revisaron varias fuentes de sueldos en Chile (tabla de abajo). Como no coinciden entre sí, se eligió un valor intermedio, redondeado, para un perfil semi senior.
2. **Costo empresa mensual.** Al sueldo bruto se le suman las cotizaciones de cargo del empleador, que en total son cerca de un 7 %:

   | Cotización del empleador | Tasa |
   | :--- | ---: |
   | Seguro de cesantía (contrato indefinido) | 2,4 % |
   | Seguro de Invalidez y Sobrevivencia (SIS) | ~1,6–1,9 % |
   | Mutual de seguridad (Ley 16.744, tasa base) | 0,93 % |
   | Ley SANNA | 0,03 % |
   | Cotización del empleador de la reforma de pensiones (Ley 21.735) | ~1 % |
   | **Total aproximado** | **~7 %** |

   `costo empresa mensual = sueldo bruto × 1,07`
3. **Valor de la hora.** El costo empresa mensual se divide por las horas que se trabajan en un mes: 42 horas semanales × 4,33 semanas ≈ 180 horas.

   `valor hora = costo empresa mensual / 180`

   El resultado se redondea a la centena.
4. **Costo de cada tarea.** Se estiman las horas que requiere cada tarea (secciones 3.3 y 4.3) y se multiplican por el valor de la hora del rol que la realiza.

   `costo de la tarea = horas estimadas × valor hora del rol`

**Desarrollo del cálculo por rol:**

| Rol | Sueldo bruto | × 1,07 = costo empresa | / 180 h | Valor hora (redondeado) |
| :--- | ---: | ---: | ---: | ---: |
| Desarrollador full stack | $1.500.000 | $1.605.000 | $8.917 | **$8.900** |
| Administrador de sistemas / DBA | $2.000.000 | $2.140.000 | $11.889 | **$11.900** |
| Técnico de biblioteca | $900.000 | $963.000 | $5.350 | **$5.400** |

**Ejemplo:** el desarrollo de la exportación de estadísticas (propuesta 1) se estimó en 60 horas de desarrollador: 60 h × $8.900 = $534.000.

**Cómo se estimaron las horas.** Las horas de cada tarea son una estimación del equipo, basada en el alcance descrito en el capítulo 6. Las tareas de migración se calculan por unidad: se supuso un tiempo por título (5 minutos para revisar metadatos y 2 minutos para actualizar el enlace en Horizon) y se multiplicó por una cantidad supuesta de 1.000 títulos. Para recalcular con el volumen real basta cambiar esa cantidad.

### 2.2 Valores de referencia

| Rol | Sueldo bruto de referencia | Valor hora | Fuentes |
| :--- | ---: | ---: | :--- |
| Desarrollador full stack (semi senior) | $1.500.000 | **$8.900** | Chiletrabajos: promedio de programador fullstack $987.539 y de programador senior $1.412.623 (2026) [S7, S8]. IT Hunters (Guía Salarial TI 2026): full stack entre $2,2 y $4,5 millones [S9]. Se usa un valor intermedio. |
| Administrador de sistemas / DBA (DSI) | $2.000.000 | **$11.900** | Estudio de mercado TI 2024-2025: mediana líquida $2.100.000 [S10]. Paylab: 80 % gana entre $1,25 y $3,12 millones brutos [S11]. SalaryExpert: ~$2,55 millones brutos [S12]. |
| Técnico de biblioteca | $900.000 | **$5.400** | Aviso de técnico/a en biblioteca: $800.000 – $1.000.000 [S13]. WageIndicator: empleados de bibliotecas, $676.049 – $1.023.393 netos al inicio [S14]. |

**Si el desarrollo se externaliza** (honorarios), la hora cuesta bastante más: Freelancermap informa un promedio de 22 USD/h para desarrollo de software en Chile (rango 12–54 USD) [S15] y en 2x3.cl se publican servicios a $64.000 la hora [S16]. En la sección 5 se muestra el efecto de usar $22.000/h.

Las horas de la DSI y del personal de la Biblioteca son de funcionarios que ya están contratados. No son un gasto adicional en caja, pero sí un costo de oportunidad: es tiempo que dejan de dedicar a otras tareas. Por eso se valorizan.

## 3. Propuesta 1: Repositorio digital (NAS + BookOrbit)

### 3.1 Hardware

| Ítem | Cant. | Precio unitario | Total | Fuente |
| :--- | ---: | ---: | ---: | :--- |
| NAS Synology DS923+ (4 bahías, AMD Ryzen R1600, compatible con Docker) | 1 | $713.000 | $713.000 | **Estimado**: precio sugerido de 599 USD sin discos [S17] × $1.000 + IVA. No se encontró precio de este modelo en tiendas chilenas. Como referencia local, el DS423 (4 bahías, gama menor) se vende a $539.000 en n1g.cl [S18] y a $668.831 en naStor [S19]. |
| Disco Seagate IronWolf Pro 8 TB (NAS) | 4 | $369.990 | $1.479.960 | Paris.cl [S20]. Alternativa: WD Red Plus 8 TB a $575.256 en Paris.cl [S21]. |
| Disco externo 8 TB (copia de respaldo fuera del NAS) | 1 | $629.990 | $629.990 | WD D10 8 TB en Lider.cl ($629.990 – $650.990) [S22] |
| UPS 1500 VA | 1 | $136.990 | $136.990 | Ablerex 1500 VA / 900 W en Paris.cl [S23] |
| **Subtotal hardware** | | | **$2.959.940** | |

Con 4 discos de 8 TB en RAID 5 quedan unos 24 TB útiles. El tamaño real depende del volumen que hoy hay en el Drive, que aún no se ha medido. Si es bajo (menos de 4 TB), se pueden usar discos de 4 TB y el costo de los discos baja aproximadamente a la mitad.

### 3.2 Software

| Ítem | Costo | Nota |
| :--- | ---: | :--- |
| BookOrbit | $0 | Código abierto, licencia AGPL v3.0, sin versiones de pago |
| PostgreSQL, Docker / Container Manager, DSM | $0 | Libres o incluidos con el NAS |
| Certificado HTTPS | $0 | Certificado institucional existente o Let's Encrypt |
| Repositorio público del fork (GitHub) | $0 | Los repositorios públicos son gratuitos |

### 3.3 Mano de obra de implementación

| Tarea | Rol | Horas | Costo |
| :--- | :--- | ---: | ---: |
| Levantamiento y diseño (volumen, red, autenticación, respaldos) | Adm. sistemas | 8 | $95.200 |
| Instalación del NAS, RAID y respaldos | Adm. sistemas | 16 | $190.400 |
| Instalación de BookOrbit, PostgreSQL, proxy inverso y HTTPS | Adm. sistemas | 16 | $190.400 |
| Integración OIDC con la cuenta institucional | Adm. sistemas | 12 | $142.800 |
| Levantamiento y diseño | Desarrollador | 8 | $71.200 |
| Fork: traducción, imagen institucional, desactivar funciones no pertinentes | Desarrollador | 40 | $356.000 |
| Fork: exportación de estadísticas agregadas por título y período | Desarrollador | 60 | $534.000 |
| Apoyo a la integración OIDC | Desarrollador | 4 | $35.600 |
| Pruebas y piloto | Desarrollador | 16 | $142.400 |
| Capacitación al personal | Desarrollador | 8 | $71.200 |
| Migración desde el Drive y revisión de metadatos (supuesto: 1.000 títulos × 5 min) | Técnico biblioteca | 83 | $448.200 |
| Actualización de enlaces en Horizon (1.000 títulos × 2 min) | Técnico biblioteca | 33 | $178.200 |
| **Subtotal mano de obra** | | **304** | **$2.455.600** |

La migración cuesta unos **$630 por título** (7 minutos de técnico). Cuando se conozca la cantidad real de títulos en el Drive, basta multiplicar.

### 3.4 Resumen de inversión inicial

| Concepto | Monto |
| :--- | ---: |
| Hardware | $2.959.940 |
| Software | $0 |
| Mano de obra | $2.455.600 |
| Subtotal | $5.415.540 |
| Contingencia (10 %) | $541.554 |
| **Total inversión inicial** | **$5.957.094** |

### 3.5 Costo anual de operación

| Concepto | Cálculo | Monto anual |
| :--- | :--- | ---: |
| Energía del NAS | 35 W en uso [S24] × 8.760 h = 307 kWh × $140,41 | $43.050 |
| Administración (actualizaciones, respaldos, usuarios) | 4 h/mes × 12 × $11.900 | $571.200 |
| Mantención del fork (incorporar versiones nuevas de BookOrbit) | 24 h × $8.900 | $213.600 |
| Reserva para reponer discos (vida útil de 5 años) | $1.479.960 / 5 | $295.992 |
| **Total anual** | | **$1.123.842** |

## 4. Propuesta 2: Tótem de autoatención

### 4.1 Hardware

| Ítem | Cant. | Precio unitario | Total | Fuente |
| :--- | ---: | ---: | ---: | :--- |
| Tótem de autoatención con pantalla táctil y PC integrado (Intel Core i3, 4 GB RAM) | 1 | $1.308.988 | $1.308.988 | ECGROUP, modelo ECG-H31: $1.099.990 + IVA [S25]. Otros proveedores chilenos: Costatech, $1.490.000 [S26]; Visualcore, desde $1.380.651 [S27]; LEDFactory, $2.011.100 [S28]. |
| Lector de código de barras 1D USB (credencial) | 1 | $11.990 | $11.990 | Falabella.cl [S29]. Un lector de marca (Honeywell, Zebra) para uso intensivo puede costar varias veces más. |
| **Subtotal hardware** | | | **$1.320.978** | |

Se supone que ya hay un punto de red en la entrada de la Biblioteca. Si no lo hay, hay que sumar el cableado.

### 4.2 Software

| Ítem | Costo | Nota |
| :--- | ---: | :--- |
| Aplicación de quiosco | $0 en licencias | Se desarrolla con herramientas libres; el costo está en las horas (4.3) |
| Tabla de ingresos en el servidor de Horizon | $0 | Usa el motor de base de datos existente |
| Módulos SIP2 / Web Services de Horizon | No se adquieren | El diseño los evita a propósito |

### 4.3 Mano de obra de implementación

| Tarea | Rol | Horas | Costo |
| :--- | :--- | ---: | ---: |
| Levantamiento del esquema de Horizon (tablas de usuarios, RUT, carrera) | Adm. sistemas / DBA | 8 | $95.200 |
| Tabla de ingresos, usuario con permisos mínimos y vista, en pruebas y producción | Adm. sistemas / DBA | 8 | $95.200 |
| Respaldo previo y configuración de respaldos de la tabla | Adm. sistemas / DBA | 2 | $23.800 |
| Instalación física, red y modo quiosco | Adm. sistemas / DBA | 6 | $71.400 |
| Diseño (interfaz, estructura de datos, consultas) | Desarrollador | 12 | $106.800 |
| Aplicación de quiosco (RUT con validación, consulta, registro, almacenamiento local y sincronización) | Desarrollador | 60 | $534.000 |
| Consultas de estadísticas para acreditación | Desarrollador | 16 | $142.400 |
| Pruebas y piloto en paralelo con el mesón | Desarrollador | 24 | $213.600 |
| Capacitación | Desarrollador | 4 | $35.600 |
| Acompañamiento a usuarios en las primeras semanas | Técnico biblioteca | 20 | $108.000 |
| **Subtotal mano de obra** | | **160** | **$1.426.000** |

### 4.4 Resumen de inversión inicial

| Concepto | Monto |
| :--- | ---: |
| Hardware | $1.320.978 |
| Software | $0 |
| Mano de obra | $1.426.000 |
| Subtotal | $2.746.978 |
| Contingencia (10 %) | $274.698 |
| **Total inversión inicial** | **$3.021.676** |

### 4.5 Costo anual de operación

| Concepto | Cálculo | Monto anual |
| :--- | :--- | ---: |
| Energía del tótem | Supuesto: 60 W × 12 h × 300 días = 216 kWh × $140,41 | $30.329 |
| Administración (equipo, red, respaldos) | 2 h/mes × 12 × $11.900 | $285.600 |
| Mantención de la aplicación (cambios en Horizon, ajustes) | 16 h × $8.900 | $142.400 |
| Reserva para reponer el equipo (vida útil de 5 años) | $1.320.978 / 5 | $264.196 |
| **Total anual** | | **$722.525** |

### 4.6 Ahorro de tiempo en el mesón

El tótem libera el tiempo que hoy dedica el personal del mesón a registrar ingresos:

```
ahorro anual = visitas por día × segundos por registro / 3.600 × días hábiles × $5.400
```

Ejemplo **solo ilustrativo**, con valores supuestos: 300 visitas diarias, 20 segundos por registro y 220 días hábiles dan 367 horas al año, unos **$1.980.000 anuales**. Con esos supuestos el ahorro supera el costo de operación. Los valores reales se obtienen al medir el tiempo y el número de visitas, como indica el primer paso del plan de implementación.

## 5. Comparación y sensibilidad

| Concepto | Propuesta 1 | Propuesta 2 |
| :--- | ---: | ---: |
| Hardware | $2.959.940 | $1.320.978 |
| Mano de obra | $2.455.600 | $1.426.000 |
| **Inversión inicial (con contingencia)** | **$5.957.094** | **$3.021.676** |
| **Costo anual de operación** | **$1.123.842** | **$722.525** |
| Licencias | $0 | $0 |

**Si el desarrollo se externaliza** a $22.000/h en lugar de $8.900/h:

- Propuesta 1: 136 h de desarrollo pasan de $1.210.400 a $2.992.000 (+$1.781.600). La inversión inicial queda en unos **$7.917.000** con contingencia.
- Propuesta 2: 116 h pasan de $1.032.400 a $2.552.000 (+$1.519.600). La inversión inicial queda en unos **$4.693.000** con contingencia.

Los factores que más cambian el resultado son:

- **Propuesta 1:** la capacidad de los discos y la cantidad de títulos a migrar.
- **Propuesta 2:** el modelo de tótem y si el desarrollo es interno o externo.

## 6. Limitaciones

- El precio del NAS DS923+ es una estimación a partir del precio en dólares, porque no se encontró en tiendas chilenas.
- Las horas de cada tarea son estimaciones del equipo, no mediciones.
- La cantidad de títulos (1.000) es un supuesto hasta que se cuantifique el Drive.
- Algunos precios son de vendedores externos en marketplaces (Paris, Falabella) y pueden variar.
- No se incluyen costos de licitación ni de despacho a Punta Arenas.

## Fuentes

- [S1] Redimin, "Dólar escala... mayor nivel desde enero de 2025" (dólar observado $1.001,17 el 17-11-2026): https://www.redimin.cl/dolar-escala-a-1-015-95-en-chile-y-alcanza-su-mayor-nivel-desde-enero-de-2025
- [S2] Banco Central de Chile, serie Dólar Observado: https://si3.bcentral.cl/Siete/ES/Siete/Cuadro/CAP_TIPO_CAMBIO/MN_TIPO_CAMBIO4/TCB_532_IND_TCM/TCB_532
- [S3] ChileAtiende, "Aportes del empleador al sistema de pensiones": https://www.chileatiende.gob.cl/fichas/130987-aportes-del-empleador-al-sistema-de-pensiones
- [S4] Ministerio del Trabajo y Previsión Social, presentación Reforma de Pensiones para empleadores: https://previsionsocial.gob.cl/wp-content/uploads/2025/09/PPT_REFORMA_EMPLEADOR.pdf
- [S5] Buk, "Costo por contratación en Chile": https://www.buk.cl/blog/costo-por-contratacion-chile-calculo-empresa
- [S6] Diario Oficial, resolución CNE (17-03-2026), cargos de energía Edelmag: https://www.diariooficial.interior.gob.cl/publicaciones/2026/03/17/44402/01/2779232.pdf
- [S7] Chiletrabajos, sueldo programador fullstack: https://www.chiletrabajos.cl/sueldos/programador/fullstack
- [S8] Chiletrabajos, sueldo programador senior: https://www.chiletrabajos.cl/sueldos/programador/senior
- [S9] Portal Innova, "Salarios de especialistas en Desarrollo llegan hasta 4,8 millones de pesos" (Guía Salarial TI 2026, IT Hunters): https://portalinnova.cl/salarios-de-especialistas-en-desarrollo-llegan-hasta-48-millones-de-pesos/
- [S10] Redimin, "Cuánto gana un informático en Chile" (Estudio de Mercado TI 2024-2025): https://www.redimin.cl/cuanto-gana-un-informatico-en-chile-estos-son-los-sueldos-minimos-y-maximos-para-59-puestos-de-trabajo-en-2024
- [S11] Paylab Chile, Systems administrator: https://paylab.com/cl/salaryinfo/information-technology/systems-administrator
- [S12] SalaryExpert, IT Systems Administrator Chile: https://www.salaryexpert.com/salary/job/information-technology-systems-administrator/chile
- [S13] Indeed Chile, empleos de biblioteca: https://cl.indeed.com/q-biblioteca-empleos.html
- [S14] WageIndicator, empleados de bibliotecas Chile: https://wageindicator.org/es-cl/trabajo-en-chile/funcion-y-salario/empleados-de-biblioteca
- [S15] Freelancermap, "Freelance en Chile": https://www.freelancermap.com/blog/es/freelance-chile/
- [S16] 2x3.cl, desarrollo de software a medida: https://www.2x3.cl/servicios/articulo/ST41ZXG-desarrollo-software-medida
- [S17] StorageReview, reseña Synology DS923+ (599 USD sin discos): https://www.storagereview.com/es/review/synology-ds923-review
- [S18] n1g.cl, Synology: https://n1g.cl/Home/brand/77-synology
- [S19] naStor, Servidor NAS DiskStation DS423: https://www.nastor.cl/producto/servidor-nas-diskstation-ds423-synology-2/
- [S20] Paris.cl, Seagate IronWolf Pro 8 TB: https://www.paris.cl/disco-duro-interno-seagate-ironwolf-pro-8tb-dvr-nas-35in-MKS472GTB4.html
- [S21] Paris.cl, WD Red Plus 8 TB: https://www.paris.cl/disco-duro-interno-western-digital-red-plus-nas-8-tb-35-MKGSECV3NB.html
- [S22] Lider.cl, WD D10 Game Drive 8 TB: https://www.lider.cl/ip/mundo-gamer/disco-duro-externo-d10-game-drive-8-tb/00071803787094
- [S23] Paris.cl, UPS Ablerex 1500 VA: https://www.paris.cl/ups-interactive-ablerex-220v-avr-1500va900w-MKRZKYMRI9.html
- [S24] Synology, ficha técnica DS923+ (consumo): https://cndl.synology.cn/download/Document/Hardware/DataSheet/DiskStation/23-year/DS923%2B/spn/Synology_DS923%2B_Data_Sheet_spn.pdf
- [S25] ECGROUP, Tótem de autoatención: https://www.ecgroup.cl/productos/kioscos-autoservicio/kioskos-autoatencion/totem-autoatencion.php
- [S26] Costatech, Kiosko / Tótem autoservicio: https://costatech.cl/collections/kiosko-totem-autoservicio
- [S27] Visualcore, Kiosko de autoatención: https://www.visualcore.cl/totem-kiosko-de-auto-consulta-con-pantalla-tactil-e-impresora-termica
- [S28] LEDFactory, Tótem autoatención: https://ledfactory.cl/totem-auto-atencion-con-impresora/
- [S29] Falabella.cl, lector de código de barras 1D USB: https://www.falabella.com/falabella-cl/product/133418505/Lector-Codigo-De-Barras-1d-Pistola-Laser-Usb-Alambrico
