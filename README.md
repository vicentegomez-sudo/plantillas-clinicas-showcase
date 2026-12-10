# Plantillas Ficha Clínica — Extensión para Chrome y Edge

**Proyecto freelance · 2026**

Extensión de navegador que agrega un menú **"📋 Insertar plantilla…"** sobre la casilla de anamnesis de una ficha
clínica electrónica web. Con un clic, completa la anamnesis y, si corresponde, las indicaciones, a partir de
plantillas que la propia médica edita en un Google Doc.

La hice a pedido de una médica del sistema público de salud, para ahorrarle reescribir los mismos textos en cada atención.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Chrome](https://img.shields.io/badge/Chrome_Extension-Manifest_V3-4285F4?logo=googlechrome&logoColor=white)
![Edge](https://img.shields.io/badge/Microsoft_Edge-0078D7?logo=microsoftedge&logoColor=white)
![Google Docs](https://img.shields.io/badge/Google_Docs-4285F4?logo=googledocs&logoColor=white)

> 🔒 **Repositorio de presentación.** El código es privado porque es un trabajo para una clienta.

---

![Demostración: plantilla insertada con un clic](img/demo-insertar-plantilla.png)
<sub>El código real de la extensión funcionando sobre una página de prueba con datos ficticios. No es la ficha real.</sub>

## Cómo funciona

1. La médica escribe sus plantillas en un **Google Doc**, con un formato simple:
   ```
   PLANTILLA: Control cardiovascular
   [ANAMNESIS]
   -Motivo consulta:
   ...
   [INDICACIONES]
   ...
   ```
2. La extensión lee el documento con la sesión de Google del navegador. Si se edita el documento, el cambio
   aparece solo en la ficha.
3. En la ficha, el menú **Insertar plantilla** completa las casillas y deja el cursor listo para escribir.

## Detalles pensados para el uso real

- **Privacidad por diseño:** no lee ni envía datos de pacientes, solo escribe texto en dos casillas. Pide los
  permisos mínimos y solo se activa en el dominio de la ficha.
- **Deshacer:** cada inserción se puede revertir, y si ya se escribió encima, pide confirmación antes.
- **Valida antes de tocar nada:** si el texto superaría el límite de caracteres de la casilla, no inserta nada y
  avisa.
- **Funciona con la página dinámica de la ficha:** un `MutationObserver` detecta cuándo aparece o se habilita la
  casilla, incluso dentro de *iframes*.
- **Copia local:** si Google no responde (por ejemplo, por la red del trabajo), usa la última copia guardada y lo
  indica.
- **Avisa a la página del cambio:** dispara los eventos `input`/`change` para que los contadores y el guardado de la
  ficha reconozcan el texto insertado.

## Stack

JavaScript (sin dependencias), Manifest V3 (service worker, content scripts, `chrome.storage`), exportación de texto
de Google Docs y un script en Python que genera el documento de plantillas inicial.

## Mi rol

Todo el proyecto: levanté los requerimientos con la usuaria, desarrollé la extensión y documenté la instalación y
el uso.
