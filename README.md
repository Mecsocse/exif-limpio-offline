# 📍 Limpiador EXIF/GPS + Pixelar Matrículas y Caras Offline (1 HTML · MIT)

> Utilidad **100% offline y open-source** en un único archivo [`index.html`](index.html) sin librerías externas, sin CDNs ni peticiones de red para **ver si una foto lleva coordenadas GPS y metadatos EXIF ocultos**, **pixelar matrículas de coche o caras de forma irreversible** y descargar una copia limpia antes de enviarla o publicarla online.

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2563eb)](https://mecsocse.github.io/exif-limpio-offline/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0_(Pure_JS)-16a34a)](index.html)

---

## Documentación en Español

### ¿Por qué existe esta herramienta?

Cuando sacas una foto con un iPhone o Android y la envías por **correo electrónico, WhatsApp (como documento), Telegram (como archivo), AirDrop, Google Drive o foros**, la cabecera binaria JPEG suele guardar **tu ubicación GPS exacta (latitud y longitud)**, modelo de teléfono, objetivo y fecha exacta.

Y aunque portales como Wallapop, Coches.net, Milanuncios o Idealista suelen re-codificar la foto al publicarla, **el archivo original pasa primero por sus servidores** y **nunca ocultan matrículas, rostros ni números de portal**.

### Características técnicas y garantías de privacidad

- **1 archivo HTML auditable (~270 líneas, 0 dependencias):** sin `fetch()`, sin Google Fonts, sin librerías externas ni telemetría. Puedes abrir DevTools (`F12 → Network`) o desconectar el Wi-Fi y comprobar que hace **0 peticiones de red**.
- **Lector binario EXIF/GPS en JavaScript puro (`DataView`):** analiza directamente los segmentos `APP1 (0xFFE1)` del JPEG, el bloque TIFF (`II`/`MM`), IFD0, SubIFD EXIF (`0x8769`) y GPS IFD (`0x8825`) en la memoria RAM del navegador.
- **Pixelado y caja negra irreversibles en Canvas:** a diferencia de las capas de dibujo editables de muchos editores, cada rectángulo se reduce a bloques de mosaico y se reescribe directamente en los píxeles del lienzo HTML5, destruyendo la información original.
- **Limpieza total de cabeceras:** la re-exportación mediante `canvas.toBlob()` genera un archivo JPEG nuevo sin EXIF, GPS, IPTC ni XMP.
- **Bilingüe `ES / EN` automático** según `navigator.language` con selector en un clic.

### Uso rápido

1. Descarga [`index.html`](index.html) (doble clic para usar sin internet) o abre la **[Demo en GitHub Pages](https://mecsocse.github.io/exif-limpio-offline/)**.
2. Arrastra una foto (`JPG`, `PNG` o `WebP`) y comprueba al instante si aparece alerta roja de **coordenadas GPS ocultas**.
3. Arrastra directamente sobre **matrículas, caras o direcciones** para pixelarlas o taparlas con caja negra.
4. Pulsa **Descargar Limpia (0 EXIF)**.

### Versión minimalista (1 HTML) vs. Versión web completa (también 100% local)

Este repositorio es deliberadamente minimalista (1 archivo, 1 foto cada vez, cero librerías) para que cualquiera pueda leer el código en 2 minutos. Si necesitas **limpiar varias fotos en lote a la vez** (p. ej. las 10–20 fotos de un coche o piso), elegir salida **JPG / WebP / PNG** o consultar la **tabla de qué apps conservan o borran el GPS** (WhatsApp foto vs documento, Telegram, Gmail, Wallapop, foros), tienes la versión web completa —**también 100% local en navegador, sin subir archivos**:

| Característica | Este repo (`1 HTML · GitHub Pages`) | [MiniTools Web (`getminitools.com`)](https://getminitools.com/es/quitar-metadatos-exif/) |
| :--- | :---: | :---: |
| **100% local en navegador (0 subidas)** | ✅ | ✅ |
| **Inspección EXIF/GPS + pixelado irreversible** | ✅ (1 foto) | ✅ (1 foto o **lotes de hasta 30 fotos**) |
| **Selector de formato (`JPG / WebP / PNG`)** | JPEG fijo | ✅ `JPG / WebP / PNG` |
| **Tabla de apps que borran/conservan EXIF** | — | ✅ [Ver tabla de apps](https://getminitools.com/es/quitar-metadatos-exif/#plataformas) |
| **Herramientas extra (HEIC iPhone, compresión KB, DNI)** | — | ✅ [HEIC a JPG](https://getminitools.com/es/heic-to-jpg/) · [DNI Seguro PDF](https://getminitools.com/es/dni-dos-caras-en-pdf/) |

- **Español:** [MiniTools Quitar Metadatos EXIF y Matrículas (Modo Lote)](https://getminitools.com/es/quitar-metadatos-exif/)
- **English:** [MiniTools Remove EXIF Metadata & Blur Plates (Batch Mode)](https://getminitools.com/remove-exif-metadata/)
- **Português:** [MiniTools Remover Metadados EXIF e Placas (Modo Lote)](https://getminitools.com/pt/remover-metadados-exif/)

---

## English Documentation

Zero-server, zero-dependency single-file HTML utility (`index.html`, MIT License) to **inspect hidden GPS coordinates & EXIF camera tags** inside photos via pure JavaScript `DataView` binary parsing, **irreversibly pixelate license plates or faces** on HTML5 Canvas, and export a 100% metadata-free image completely offline.

- **Launch Live Demo:** [GitHub Pages](https://mecsocse.github.io/exif-limpio-offline/) or save [`index.html`](index.html) locally.
- **Need Batch Mode (clean 10–30 photos at once), `JPG/WebP/PNG` export, or the app-by-app EXIF privacy table?** Use the free client-side web edition at **[MiniTools Remove EXIF Metadata & Blur Plates](https://getminitools.com/remove-exif-metadata/)**.

---

## Otros proyectos hermanos en 1 HTML (MIT)

- 🪪 **[dni-seguro-pdf](https://github.com/Mecsocse/dni-seguro-pdf)** — Pasar el DNI/NIE a blanco y negro, cruzar marca de agua ajustada y tapar/pixelar el CAN o firma 100% offline.
- ⚡ **[minitools-mcp](https://github.com/Mecsocse/minitools-mcp)** — Servidor MCP público y gratuito de calculadoras deterministas (días hábiles, hipoteca, IVA, nómina/IRPF, SEPE y actualización de alquiler IRAV/IPC).

## License

MIT License — see [`LICENSE`](LICENSE).
