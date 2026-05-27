# Generador de contratos de locación — Vendimia Propiedades

Formulario web para generar contratos de locación habitacional con cláusulas adaptadas a la legislación argentina (Código Civil y Comercial de la Nación) y prácticas habituales de la Provincia de Santa Fe.

## ¿Qué hace?

- Carga interactiva de los datos del contrato (locador, locatario, inmueble, plazo, precio, garantías, depósito y firma).
- Hasta 3 garantes personales solidarios (variables): los bloques de garantes no cargados se eliminan automáticamente del documento final.
- Guarda los datos en el navegador (`localStorage`) y permite exportarlos / importarlos como JSON para portar entre dispositivos o respaldar.
- Genera y descarga el `.docx` ya completado, listo para firmar.

Todo corre en el navegador del usuario. No hay backend, no se envían datos a ningún servidor.

## Estructura del repositorio

```
.
├── index.html            # Formulario y lógica de generación del .docx
├── contrato-modelo.docx  # Plantilla del contrato con placeholders [entre corchetes]
└── README.md             # Este archivo
```

## Cláusulas incluidas

El contrato modelo cubre las cláusulas estándar de una locación habitacional, con foco en una **cláusula OCTAVA de Garantías ampliada** (10 sub-cláusulas) que abarca:

- Garantía real propietaria con obligaciones del titular del inmueble.
- Garantes personales solidarios (hasta 3), con carácter de fiadores, lisos, llanos y principales pagadores.
- Renuncia expresa a los beneficios de excusión (art. 1583 CCyCN), división (art. 1589 CCyCN) e interpelación previa.
- Conformidad anticipada para prórrogas, renovaciones y modificaciones (arts. 1582, 1596, 1597 CCyCN).
- Enumeración no taxativa de obligaciones garantizadas.
- Vigencia hasta la efectiva restitución del inmueble.
- Renuncia expresa al derecho de liberación del art. 1225 CCyCN.
- Domicilio especial y electrónico de los garantes.
- Declaración jurada UIF (Res. UIF 127/2012).
- Aceptación íntegra del contrato.

Y una **cláusula NOVENA de Sustitución de garantías ampliada** con 9 supuestos enunciativos y procedimiento de reemplazo.

## Cómo usar (usuario final)

1. Abrir el sitio en cualquier navegador moderno.
2. Llenar las secciones de a una. El progreso se guarda automáticamente.
3. (Opcional) Agregar uno o más garantes personales con el botón "Agregar garante".
4. Hacer clic en **Descargar contrato**.
5. El navegador descarga un archivo `.docx` ya completado con los datos cargados.

Si un campo se deja vacío, el placeholder correspondiente (`[nombre del campo]`) queda visible en el documento como recordatorio para completarlo manualmente.

## Cómo desplegar (administrador)

El sitio es estático: solo `index.html` + `contrato-modelo.docx`. Funciona en cualquier hosting estático.

**Opción recomendada — GitHub Pages:**

1. Crear un repositorio público en GitHub.
2. Subir los tres archivos (`index.html`, `contrato-modelo.docx`, `README.md`) a la rama `main`.
3. Ir a **Settings → Pages**.
4. En "Build and deployment", seleccionar:
   - Source: **Deploy from a branch**
   - Branch: **main** / Folder: **/ (root)**
5. Hacer clic en **Save**. En 1–2 minutos el sitio queda publicado en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Para actualizar el contrato modelo, basta con reemplazar `contrato-modelo.docx` en el repo. Los cambios se reflejan automáticamente en el sitio.

## Cómo editar la plantilla

El archivo `contrato-modelo.docx` es un Word común con placeholders `[entre corchetes]`. Cada placeholder mapea a un campo del formulario. Para agregar nuevos:

1. Abrir `contrato-modelo.docx` en Word/LibreOffice.
2. Insertar el nuevo placeholder con un nombre único, ej: `[nuevo dato]`.
3. Editar `index.html` y agregar el campo correspondiente en la sección `SECTIONS` (campo `ph` = el texto exacto del placeholder).

**Importante:** los placeholders deben tener nombres únicos en TODO el documento. Si un placeholder aparece dos veces, ambas ocurrencias se reemplazan con el mismo valor (útil para datos que se repiten, como el correo electrónico del locador).

## Marco legal

El contrato está confeccionado conforme:

- **Código Civil y Comercial de la Nación** (Ley 26.994), arts. 1187 y ss. (locación), 1574 y ss. (fianza), 1208 (vía ejecutiva), 1225 (continuación de la locación concluida).
- **Decreto de Necesidad y Urgencia N° 70/2023** — desregulación del mercado de alquileres, libertad de configuración contractual.
- **Código Procesal Civil y Comercial de Santa Fe** (Ley 5531) — vía ejecutiva, desalojo.
- **Resoluciones UIF** aplicables al sector inmobiliario, en particular Res. UIF 127/2012.

## Licencia

Uso interno de Vendimia Propiedades. Modificable y adaptable a casos particulares; verificar siempre con asesoramiento legal específico antes de firmar.
