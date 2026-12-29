# App de Monitoreo de Planes de Manejo · ProNEFor

Aplicación para cargar en campo la **planilla digital de monitoreo de planes** (Ley 26.331), desde el celular y sin necesidad de conexión. Los monitoreos se envían a una planilla de Google Sheets y las fotos y archivos a Google Drive.

- **Dirección de la app:** https://pronefor.github.io/app/
- **Consulta de los monitoreos cargados:** https://pronefor.github.io/campo/

Este documento tiene dos partes: la **Parte A** es para quienes usan la app en campo (instalación y carga de la planilla) y la **Parte B** para quien administra el sistema (planilla de Google, publicación y actualizaciones).

---

# Parte A · Uso en campo

## 1. Instalar la app en Android

Hace falta **Google Chrome** y conexión a internet solo para este primer paso.

1. Abrí Chrome y entrá a `https://pronefor.github.io/app/`. Escribí la dirección completa, con la barra final.
2. Esperá a que cargue el formulario verde "Monitoreo de Planes".
3. Tocá los **tres puntos (⋮)** arriba a la derecha.
4. Elegí **"Instalar app"**. Si no aparece, elegí "Agregar a pantalla de inicio" y después "Instalar".
5. Confirmá. El ícono verde con el árbol queda en la pantalla de inicio.
6. La primera vez que uses el GPS o la cámara, **permití** el acceso a la ubicación y a la cámara cuando Chrome lo pida.

**Antes de salir al campo:** abrí la app una vez con conexión, para que quede guardada en el teléfono. Después funciona sin señal.

> No instales desde la página de GitHub del repositorio: esa dirección ofrece instalar GitHub, no la app.

## 2. Cómo está organizada la app

- **Formulario:** donde se carga el monitoreo.
- **Monitoreos guardados:** lista de todo lo cargado en este teléfono, con su estado.
- **Indicador "En línea / Sin conexión":** arriba a la derecha.
- **Barra inferior del formulario:** Guardar borrador, Finalizar, Word y Nuevo.

**Estados de un monitoreo**

| Estado | Qué significa |
|---|---|
| Borrador | Se está cargando. Se guarda solo en el teléfono mientras escribís. |
| Pendiente | Está finalizado y espera conexión para enviarse. |
| Enviado | Ya llegó a la planilla. |

## 3. Cómo cargar la planilla

Al abrir la app se muestra el último borrador, o uno nuevo si no hay. Cada sección se despliega al tocar su título. Las preguntas que dependen de una respuesta anterior aparecen solas (por ejemplo, "¿De cuánto tiempo fue la demora?" aparece al marcar "Demora en recibir los fondos" como motivo de readecuación).

### Pautas generales
- **Guardado:** lo que escribís se guarda automáticamente en el teléfono. Igual, tocá **Guardar borrador** antes de cerrar la app.
- **Obligatorios para finalizar:** el **código del plan en el SIIF (1.A)** y la **fecha de monitoreo (1.E)**. El resto se puede dejar en blanco.
- **Fecha, hora de inicio y estación del año:** se completan solas al empezar un monitoreo. La estación (hemisferio sur) se recalcula si cambiás la fecha, y se puede corregir a mano.
- **Coordenadas:** tocá **Ubicación** y esperá unos segundos, preferentemente al aire libre. Se completa como `latitud, longitud (±precisión en metros)`. Si no hay señal de GPS, podés escribirlas a mano en grados decimales, por ejemplo `-54.608132, -67.605338`.
- **Nombres de especies:** nombre común y/o científico.
- **Dictado por voz:** en cada campo de texto y de texto largo (y en las celdas de las tablas) hay un botón con un **micrófono**. Tocalo, hablá y el texto se agrega al final de lo que ya estaba escrito; mientras escucha, el botón se pone rojo. Cada toque dicta una frase y se corta con una pausa: para seguir, volvé a tocarlo. No agrega puntos ni comas, así que escribilos a mano. La primera vez, Chrome pide permiso para el micrófono. **Necesita conexión a internet**; sin señal, usá el micrófono del teclado del teléfono (según el modelo, con el idioma descargado, puede funcionar sin conexión).
- **Varios POA:** en 1.B escribí todos los códigos separados por coma.
- **Tablas con filas repetibles** (actividades por POA, técnicos ALA, otros accesos): usá **+ Agregar** para sumar una fila y **Quitar** para borrarla.

### Guía por sección

**1. Datos generales**
Código y POA del plan en el SIIF, datos del plan documento (inventario, planificación e indicadores), cobertura, fecha y hora, técnico/a ANA, presencia del titular, del Responsable Técnico y de técnicos ALA (nombre, apellido y cargo de cada uno), localización (localidad, departamento, coordenadas de la tranquera y otros accesos), región fitogeográfica, clima, altitud, parcela del inventario nacional cercana y si cae dentro del polígono del plan.
- Si elegís **Yungas**, aparecen los ambientes (Selva Pedemontana, Selva Montana, Bosque Montano, Pastizales de Altura). Se puede marcar más de uno.
- Si elegís **Otras**, escribí el nombre de la región.

**2. Actividades**
- **2.A:** una fila por actividad planificada en el SIIF, con su estado de ejecución y cómo impacta en el bosque.
- **2.B Incendios:** indicá si las actividades son de prevención o de combate.
- **2.C Readecuación:** si marcás "Sí" se abren las preguntas sobre presentación a la ALA, autorización, motivo y observaciones. Después están la pregunta sobre las áreas de intervención y los indicadores ambientales (con "Sí" se abre la descripción).

**3.A Estado del bosque: sitios de fotos**
Hay cuatro sitios. Los dos primeros son los mínimos: **Sitio 1 bien conservado** y **Sitio 2 donde se realizan las actividades**. Los sitios 3 y 4 son opcionales, para fotos de más.
Cada sitio tiene:
- **Fotos panorámicas:** tocá **Sacar foto** (abre la cámara) o **Elegir de galería** (permite elegir varias a la vez). Se pueden cargar todas las fotos que hagan falta; cada una se ve como miniatura y se borra con la **×**.
- **Coordenadas GPS** y **descripción** del sitio.
- **Estructura:** hojarasca, herbáceo, sotobosque, regeneración y dosel.
- **Altura dominante promedio:** menos de 3 m, entre 3 y 7 m, entre 7 y 15 m o más de 15 m.

> Las fotos se reducen automáticamente de tamaño. Cuantas más fotos cargues, más tarda el envío; conviene enviar con wifi.

**3.B Estado del bosque: predio en general**
Composición florística; fauna (de alto valor de conservación y fauna asociada, con observación directa o rastros); regeneración natural; carbono; sanidad forestal; alteraciones e impactos antrópicos (tala, ganado, infraestructuras y residuos, con la opción formal o informal; caza furtiva, incendios y otras presiones); especies exóticas invasoras (con especies y observaciones); degradación del suelo; disponibilidad de agua (fuentes naturales y artificiales); producción actual y productos forestales no maderables; servicios culturales y recreativos; observaciones adicionales.

**4. Modalidad**
Marcá las modalidades que se aplican en el plan. Se abre solo el bloque de cada una: Aprovechamiento forestal, Silvopastoril y MBGI, Recuperación, Conservación y Productos no maderables.

**5. Aspectos sociales y económicos**
Acceso y asistencia técnica (5.A), empleo y trabajo local (5.B), ingresos y actividades económicas (5.C), relación con la comunidad (5.D) y condiciones de vida en el campo (5.E).

**Mapa o track del plan**
**Cargar archivo** admite shapefile, KMZ y KML (también GPX y GeoJSON). Para un shapefile, lo mejor es subirlo **en un solo archivo `.zip`**; también se aceptan sus archivos sueltos (`.shp`, `.shx`, `.dbf` y `.prj`). Cada archivo puede pesar hasta **5 MB**.

**Comentarios finales**
Comentarios específicos de cada área o de la totalidad del POA o del Plan.

## 4. Finalizar y enviar

1. Revisá el monitoreo y tocá **Finalizar**. Pasa a estado *pendiente*.
2. Si hay conexión, se envía solo. Primero van los datos y después las fotos y archivos, **de a uno**. Aparece un aviso como "Enviando foto 3 de 14…".
3. Si no hay conexión, queda pendiente. Cuando recupere señal, el envío se hace solo; también podés tocar **Sincronizar pendientes** en "Monitoreos guardados".
4. Cuando termina, el estado pasa a **Enviado**.

**Si el envío se corta**, no se pierde nada: queda pendiente y retoma desde la última foto enviada. Si aparece un mensaje de error, anotalo o sacale una captura y avisá al administrador.

**Importante**
- **No elimines** un monitoreo hasta que figure como *Enviado*.
- Una vez que el envío empezó, los cambios que hagas después no se actualizan en la planilla de Google. Si necesitás corregir un monitoreo ya enviado, avisá al administrador.

## 5. Word, copias y otras funciones

- **Word:** el botón **Word** (en el formulario o en cada monitoreo guardado) genera un documento con todas las preguntas y respuestas, en el orden de la app. En el celular abre el menú de compartir para mandarlo por **WhatsApp, e-mail** o guardarlo en Drive. Las fotos no se incluyen en el Word, solo su cantidad.
- **Recuperar un monitoreo enviado:** sigue guardado en el teléfono. Podés volver a generar su Word, descargar su copia (.json) o tocar **Duplicar**, que crea un borrador nuevo con los mismos datos.
- **Pasar un borrador de la PC al celular:**
  1. En la PC (con la app abierta en el navegador), entrá a **Monitoreos guardados** y tocá **Copia (.json)** del borrador. Se descarga un archivo.
  2. Mandalo al celular por WhatsApp, e-mail o Drive, y guardalo en el teléfono.
  3. En el celular, entrá a **Monitoreos guardados**, tocá **Importar desde archivo** y elegí el archivo. Aparece como borrador.

## 6. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| No aparece "Instalar app" | Usá Chrome, abrí la dirección de la app (no la de GitHub), esperá a que cargue y probá de nuevo desde el menú ⋮. |
| El GPS no da la ubicación | Activá la ubicación del teléfono, permitila para Chrome y salí al aire libre. Si no, escribí las coordenadas a mano. |
| Quedó "pendiente" y no se envía | Abrí la app con buena señal o wifi y tocá **Sincronizar pendientes**. Si aparece un error, avisá al administrador. |
| El dictado no funciona | Permití el micrófono para Chrome (candado de la barra de direcciones) y revisá que haya conexión a internet. Sin señal, usá el micrófono del teclado del teléfono. |
| La app no muestra los cambios nuevos | Cerrala por completo (sacala de las apps recientes) y volvé a abrirla con conexión. A veces hay que hacerlo dos veces. |
| Un archivo de mapa no se carga | Revisá que sea shapefile (.zip), KMZ o KML, y que pese menos de 5 MB. |

---

# Parte B · Administración

## 1. Qué hay en el sistema

| Pieza | Dónde está | Para qué sirve |
|---|---|---|
| App de campo | `pronefor.github.io/app/` | Carga de monitoreos en el celular |
| Página de consulta | `pronefor.github.io/campo/` | Muestra los monitoreos cargados (solo datos no sensibles) |
| Dashboard de Monitoreo | `pronefor.github.io/monitoreo/` | Seguimiento por provincia y año (hoja "Datos") |
| Planilla de Google Sheets | Google Drive | Recibe los datos |
| Apps Script (`Code.gs`) | Dentro de la planilla | Recibe los envíos de la app y guarda las fotos |
| Carpeta de fotos | Drive: "Monitoreos ProNEFor - fotos" | Fotos y archivos de mapa |

**Archivos de la app** (carpeta `app/` del repositorio `pronefor.github.io`): `index.html`, `manifest.json`, `sw.js`, `icon-192.png` e `icon-512.png`.

## 2. Cómo llegan los datos a la planilla

El Apps Script crea solo la pestaña **"Monitoreos_App"** y agrega **una fila por monitoreo**.

- **Primeras columnas:** `ID` (identificador del monitoreo) y `Recibido` (fecha de llegada).
- **Resto de las columnas:** una por pregunta; el encabezado es el **código de la pregunta** (por ejemplo `1A` es el código del plan en el SIIF). Si se agrega una pregunta nueva a la app, la columna se crea sola.
- **Opciones múltiples:** los valores van separados por punto y coma.
- **Tablas** (actividades por POA `T2A`, técnicos ALA `T1K`, otros accesos `T1L`): una línea por fila, con los campos separados por ` | `.
- **Fotos** (`F1f` a `F4f`) y **mapa o track** (`MAPA`): enlaces a Drive, uno por línea.
- **Preguntas condicionales** que no correspondían: celda vacía.
- **Diccionario:** la pestaña **"Diccionario"** traduce cada código a su pregunta, con el tipo de respuesta, las opciones y la condición para que aparezca. Se carga importando `Diccionario_Monitoreos_App.xlsx` (Archivo → Importar → Insertar hoja nueva). Si se cambian las preguntas de la app, hay que regenerarlo.

La pestaña **"Datos"** es la del seguimiento trimestral por URE y la usa el dashboard. No se mezcla con la de la app.

> **No renombrar** las pestañas "Datos" ni "Monitoreos_App", ni la carpeta de fotos de Drive: el código las busca por ese nombre. El nombre del archivo de la planilla sí se puede cambiar.

## 3. Configurar el Apps Script (primera vez)

1. Abrí la planilla y entrá a **Extensiones → Apps Script**.
2. Borrá el contenido de `Code.gs` y pegá el archivo `Code.gs` completo.
3. Verificá la constante `CLAVE_SECRETA` y guardá.
4. **Implementar → Nueva implementación → Aplicación web**:
   - Ejecutar como: **Yo**.
   - Quién tiene acceso: **Cualquier usuario**.
5. Aceptá los permisos que pide Google. Para el permiso de **Drive**, elegí la función `carpetaFotos` en la barra superior, tocá **Ejecutar** y autorizá (si dice "Google no verificó esta aplicación": Configuración avanzada → Ir al proyecto).
6. Copiá la dirección **/exec** que se genera.

**Cada vez que se cambie `Code.gs`:** Implementar → Gestionar implementaciones → lápiz → **Nueva versión** → Implementar. La dirección `/exec` no cambia.

## 4. Conectar la app y la página de consulta

- En `app/index.html`, la línea `const CFG={URL:'...',CLAVE:'...'}` debe tener la dirección `/exec` y la misma clave que `CLAVE_SECRETA`.
- En `campo/index.html`, la línea `const URL_SCRIPT='...'` debe tener la misma dirección `/exec`.

## 5. Publicar y actualizar

1. Entrá a GitHub con una cuenta que tenga **permiso de escritura** en el repositorio (si aparece el aviso de "fork" o "pull request", estás con otra cuenta).
2. Subí o reemplazá los archivos en `app/` (**Add file → Upload files** o el lápiz de cada archivo) y confirmá con **Commit changes**.
3. **Cada vez que se cambie `index.html`, subí también la versión de `sw.js`:** en la primera línea, `const C='pronefor-monitoreo-vN'`, sumá 1 al número. Si no, los teléfonos siguen usando la copia vieja.
4. Esperá 1 o 2 minutos. En los teléfonos, abrir la app con conexión, cerrarla por completo y volver a abrirla (a veces dos veces).

## 6. Privacidad y límites

- La página `campo/` es pública y recibe solo las columnas listadas en `PUBLICOS` dentro de `Code.gs`: plan, POA, fecha, localidad, departamento, región, presencia del titular y del responsable técnico, readecuación, algunas alertas y modalidades. **No muestra** nombres de personas, coordenadas, fotos ni textos libres. Se puede ajustar esa lista.
- La clave del script está en el código público de la app: sirve para evitar envíos casuales, **no protege** datos sensibles.
- Las fotos y archivos están en el Drive de la cuenta dueña del script; los enlaces de la planilla solo los abre quien tenga acceso a esa carpeta.
- Cada archivo de mapa admite hasta 5 MB. No hay un límite fijo de fotos, pero con muchas el envío demora.
- La planilla **no actualiza** filas ya cargadas: si un monitoreo se reenvía con el mismo ID, no se duplica, pero tampoco se modifica. Las correcciones sobre lo ya enviado se hacen a mano en la planilla.
- Hacer una **copia** de la planilla genera otro script con otra dirección `/exec`; habría que actualizar la app y la página de consulta.

---

*ProNEFor · Coordinación de Bosques Nativos · Ley 26.331*
