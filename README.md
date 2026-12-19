# Programa Nacional de Extensión Forestal — Sitio web

Herramientas internas de gestión y seguimiento del ProNEFor (Dirección de Bosques Nativos, Ley 26.331), publicadas con GitHub Pages.

| Página | Dirección | Qué muestra |
|---|---|---|
| Inicio | https://pronefor.github.io/ | Portada con acceso a las dos herramientas |
| Unidades Regionales | https://pronefor.github.io/ures/ | Mapa de las 8 URE y Oficina Central: provincias, equipo y vehículos |
| Monitoreo de Planes | https://pronefor.github.io/monitoreo/ | Tablero de planes monitoreados, con filtros, gráficos y exportación |

## Estructura del repositorio

```
pronefor.github.io/
├── index.html            Portada (los dos botones)
├── README.md             Este documento
├── ures/
│   ├── index.html        Mapa de Unidades Regionales
│   └── datos_ures.js     Geometría del mapa (provincias e Islas Malvinas)
└── monitoreo/
    └── index.html        Tablero de Monitoreo de Planes
```

Los nombres de archivo y carpeta deben respetarse **exactamente** (todo en minúsculas, `index.html`). Un error de tipeo (por ejemplo `index.thml`) hace que la página dé error 404.

## Cómo funciona

Las páginas son HTML, CSS y JavaScript sin librerías externas. Los datos **no están en el repositorio**: viven en planillas de Google Sheets y cada página los consulta en vivo a través de un Apps Script.

```
Google Sheets  →  Apps Script (aplicación web)  →  página en GitHub Pages
```

- **Unidades Regionales** (solo lectura): planilla con tres pestañas llamadas exactamente `Personal`, `Vehiculos` y `Regionales`. El personal y los vehículos se editan directamente en la planilla.
- **Monitoreo de Planes**: planilla con los registros de monitoreo. La página permite además cargar nuevos monitoreos con un formulario, que exige una clave de carga.

> Nunca se escriben claves ni datos personales en este repositorio. La clave de carga del Monitoreo se guarda solo en el Apps Script.

## Tareas habituales

### Actualizar datos
Editar la planilla de Google Sheets correspondiente. La página muestra los cambios al recargarla (o con el botón «Actualizar» en Monitoreo). No hay que tocar GitHub.

### Cambiar una página
1. Entrar a GitHub con una cuenta **con permiso de escritura** sobre `PRONEFOR/pronefor.github.io`. Con una cuenta sin permiso, GitHub crea un fork y un pull request en lugar de guardar el cambio.
2. Abrir el archivo, editarlo (ícono del lápiz) y confirmar el cambio directamente sobre la rama `main`.
3. Esperar uno o dos minutos y verificar en una ventana de incógnito.

### Modificar o volver a publicar un Apps Script
1. En la planilla: Extensiones → Apps Script.
2. Editar el código y guardar.
3. Implementar → Administrar implementaciones → lápiz → Versión: «Nueva versión» → Implementar. La URL no cambia.
4. Si se agrega un permiso nuevo (por ejemplo leer la fecha de edición con Drive), ejecutar una vez la función desde el editor y aceptar el permiso.

La aplicación web debe estar publicada con «Ejecutar como: yo» y «Quién tiene acceso: cualquier usuario».

## Configuración dentro del código

| Qué | Dónde | Descripción |
|---|---|---|
| `URL_APPS_SCRIPT_URE` | `ures/index.html` | URL de la aplicación web del Apps Script de URE (termina en `/exec`) |
| `API_URL` | `monitoreo/index.html` | URL de la aplicación web del Apps Script de Monitoreo |
| `CAMPOS_OBLIGATORIOS` | `monitoreo/index.html` | Campos que se marcan como «Falta» si están vacíos |
| `NOMBRES_OFICINA_CENTRAL` | `ures/index.html` | Personas asignadas a Oficina Central (no tienen URE en la planilla) |

## Criterios de datos de Unidades Regionales

- Catamarca pertenece solo a la URE 1; La Rioja a la URE 6.
- Capital Federal figura como «Oficina Central», que no es una URE de campo.
- Las Islas Malvinas se muestran con el color de la URE 8, junto con Tierra del Fuego (provincia de Tierra del Fuego, Antártida e Islas del Atlántico Sur).
- No se publican CUIT, fecha de nacimiento, dirección, teléfono, correo personal ni datos de tarjetas. De los vehículos se muestran marca, modelo, año, dominio, ciudad, responsable, kilometraje y estado.

## Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Error 404 en una carpeta | El archivo no se llama exactamente `index.html`, o está en otra carpeta | Revisar el nombre en GitHub (copiarlo, no leerlo a ojo) |
| Página en blanco que titila | Un archivo de redirección quedó en lugar de la página real | Reemplazar su contenido por el de la página correcta |
| Los cambios no aparecen | Caché del navegador o publicación en curso | Esperar 2 minutos y probar en ventana de incógnito |
| Los cambios quedan en una rama «patch-N» | Se editó con una cuenta sin permisos (fork) | Aceptar el pull request con la cuenta propietaria, o dar permiso a la cuenta |
| «No se pudieron cargar los datos» | Apps Script no publicado para «cualquier usuario», falta una pestaña, o URL incorrecta | Leer el mensaje que muestra la página; revisar la URL y las pestañas |
| Falta la fecha «Planilla actualizada» | El Apps Script no tiene el permiso de Drive | Ejecutar `ultimaModificacion` en el editor y publicar nueva versión |

Los repositorios anteriores (`Unidades_Regionales` y `monitoreo_planes_26331`) conservan una página de redirección hacia las direcciones actuales, para que sigan funcionando los enlaces ya compartidos.

## Identidad visual

Paleta: verde monte `#223A2C`, tierra `#8A5A34`, papel `#F1EFE4`. Tipografías: Fraunces (títulos) e IBM Plex Sans (texto).

## Responsables

- Mantenimiento del sitio: _(PRONEFOR - PPICCHIO)_
- Propietario de las planillas y los Apps Script: _(PRONEFOR - PPICCHIO)_
- Cuentas con permiso de escritura en el repositorio: _(PRONEFOR - PPICCHIO)_

> Recomendación: que las planillas, los Apps Script y el repositorio pertenezcan a una cuenta institucional o tengan al menos dos responsables, para que el sistema no dependa de una sola persona.
