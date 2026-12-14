<h1 align="center">
<img src="src/icons/icon.svg" height="48" width="48" alt="">
<br>
ChalaReader
</h1>

<p align="center">
Modo lectura limpio, privado y 100% offline para Google Chrome, Microsoft Edge, Opera y Mozilla Firefox.<br>
Extracción heurística local, aislamiento en Shadow DOM, exportación a Markdown, PDF y lectura guardada sin rastreadores.
</p>

***

## Qué es

ChalaReader elimina anuncios, barras laterales, popups y ruido visual con un solo clic en el icono de la barra o presionando **`Alt+R`**. Funciona 100% offline con Manifest V3: sin servidores externos, sin telemetría y sin permisos invasivos (`activeTab`, `scripting` y `storage` únicamente).

- **Sitio oficial (Suite Chala):** [chaladev.site](https://chaladev.site/)
- **Autor y mantenimiento:** Joel Chala ([info@chaladev.site](mailto:info@chaladev.site))
- **Licencia:** [MIT](LICENSE.txt)
- **Privacidad:** [no recopila ningún dato](PRIVACY.md) · [chaladev.site/#privacidad](https://chaladev.site/#privacidad)
- **Tiendas** (estado al 14/12/2026): [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/chalareader/llnnfldggaifiiklbbmdamjimongmgkf) (publicada, `1.0.0`) · [Mozilla Firefox Add-ons](https://addons.mozilla.org/firefox/addon/chalareader/) (publicada, `1.0.0`) · [Opera Add-ons](https://addons.opera.com/developer/) *(`1.0.0` enviada, en moderación)* · Chrome Web Store *(sin enviar (cupo de la cuenta lleno))*

## Características

- **Activación instantánea sin popup (`Alt+R` o clic):** alterna de forma idempotente el visor `#chalareader-host` sin volver a parsear la página y restaurando exactamente el scroll original al salir (`Esc` o botón Salir).
- **Motor heurístico local (`lib/readability.js`):** clona el DOM sin mutar la web original, promueve imágenes lazy-loaded (`data-src`, `data-lazy-src`, `data-original`) y extrae el artículo limpio puntuando bloques DOM y densidad de enlaces.
- **Aislamiento total con Shadow DOM (`mode: 'open'`):** la hoja `reader-theme.css` vive encapsulada dentro del ShadowRoot para que los estilos de la web anfitriona nunca rompan la lectura.
- **Tres temas instantáneos:** **Oscuro Chala** («Escudo Cibernético» `#0F172A` / `#1E293B` / `#F1F5F9` con acentos `#10B981` y `#06B6D4`), **Sepia** y **Claro**.
- **Tipografía persistente:** familia Sans-Serif, Serif o Alta legibilidad (`OpenDyslexic`), tamaño (`14px`–`28px`), interlineado y ancho de columna (`60ch`–`85ch`) guardados en `chrome.storage.local`.
- **Métricas de lectura y barra de progreso:** conteo de palabras, tiempo estimado a 220 palabras/minuto y progreso de scroll en tiempo real.
- **Exportar Markdown (`.md`):** conversor puro en JavaScript que genera y descarga el artículo limpio en local mediante `Blob` y `URL.createObjectURL`.
- **Imprimir / Guardar PDF:** inyecta temporalmente reglas `@media print` que ocultan la página anfitriona para imprimir o exportar un PDF limpio.
- **Guardar para leer luego:** almacena título, URL, fecha y contenido limpio en `chrome.storage.local` con un panel lateral integrado en el Shadow DOM.
- **Bilingüe (`_locales`):** español (`es`, predeterminado) e inglés (`en`).

## Instalación

1. Descarga una versión compilada desde las [versiones publicadas](https://github.com/joelchala/ChalaReader/releases) o genera la carpeta localmente (ver más abajo).
2. **En Google Chrome / Microsoft Edge / Opera:** abre `chrome://extensions`, `edge://extensions` u `opera://extensions`, activa el **Modo de desarrollador**, pulsa **Cargar descomprimida** y elige `dist/build/ChalaReader.chromium` (o `src/`). Para [Opera Add-ons](https://addons.opera.com/developer/) se usa el paquete `store/paquetes/ChalaReader_1.0.0.chromium.zip`.
3. **En Mozilla Firefox (carga temporal):** abre `about:debugging#/runtime/this-firefox`, pulsa **Cargar complemento temporal…** y selecciona `store/paquetes/ChalaReader_1.0.0.firefox.zip`.

## Compilar / Empaquetar

Requisitos: Node.js 22 o superior (cero dependencias externas).

```bash
git clone https://github.com/joelchala/ChalaReader.git
cd ChalaReader
npm run build
```

También puedes usar el script Bash:

```bash
bash tools/make-mv3.sh
```

Para regenerar los iconos PNG y piezas de tienda:

```bash
node tools/generate-assets.mjs
node tools/generate-promo-banner.mjs
```

Para ejecutar las 8 verificaciones automatizadas (DOM + VM + manifiesto Firefox AMO):

```bash
npm test
```

La extensión desempaquetada queda en `dist/build/ChalaReader.chromium/` y los paquetes listos para subir a tiendas quedan en `store/paquetes/` (con copia en `dist/build/`):

- `ChalaReader_1.0.0.chromium.zip` — Chrome Web Store y Opera Add-ons (`https://addons.opera.com/developer/`)
- `ChalaReader_1.0.0.edge.zip` — Microsoft Edge Add-ons
- `ChalaReader_1.0.0.firefox.zip` — Mozilla Firefox Add-ons / AMO (transforma dinámicamente el manifiesto con `browser_specific_settings.gecko.id = "chalareader@chaladev.site"`, `strict_min_version: "113.0"`, `data_collection_permissions` y `background.scripts` sin duplicar `src/`)

El código fuente único de la extensión está en [`src/`](src/).

## Estructura del Proyecto

```text
ChalaReader/
├── .github/workflows/build.yml   # Compilación, verificación y release en GitHub Actions
├── dist/
│   ├── README.md                 # Guía rápida de carga desde dist/
│   ├── version                   # Versión actual (1.0.0)
│   └── build/                    # Carpeta descomprimida y paquetes .zip generados
├── docs/
│   ├── index.html                # Documentación local
│   └── README.md
├── publish-extension/            # Utilidades de publicación para tiendas
├── src/
│   ├── _locales/{es,en}/         # Traducciones en español (por defecto) e inglés
│   ├── content/
│   │   ├── reader-engine.js      # Visor Shadow DOM, barra de herramientas, Markdown y PDF
│   │   └── reader-theme.css      # Temas Oscuro Chala, Sepia y Claro encapsulados
│   ├── icons/                    # Logotipo SVG e iconos PNG (16, 32, 48, 128)
│   ├── lib/readability.js        # Motor heurístico local de extracción de artículos
│   ├── background.js             # Service worker / background script MV3 (Alt+R y clic)
│   ├── config.js                 # Paleta Escudo Cibernético, WPM y enlaces de la Suite Chala
│   └── manifest.json             # Manifiesto V3 (activeTab, scripting, storage)
├── store/
│   ├── ficha-tienda.md           # Ficha para Microsoft Edge Add-ons
│   ├── ficha-chrome-web-store.md # Ficha para Chrome Web Store
│   ├── logo-300x300.png          # Logo de tienda (300×300)
│   ├── promo-440x280.png         # Mosaico promocional (440×280)
│   ├── destacada-1400x560.png    # Banner destacado (1400×560)
│   ├── captura-*.png             # Capturas de pantalla (1280×800)
│   └── paquetes/                 # Paquetes .zip para Chrome Web Store, Edge Add-ons y Firefox AMO
├── tests/verify.mjs              # Suite de 8 verificaciones integrales (DOM + VM + AMO ZIP)
└── tools/                        # Empaquetador MV3 multi-tienda (make-mv3.mjs) y activos
```

## Apoyar el proyecto

ChalaReader es 100% gratuito y de código abierto. Si te resulta útil, puedes hacer una [donación opcional por PayPal](https://www.paypal.com/ncp/payment/VSWPSS7D4ZRH2). Donar no desbloquea ninguna función.

## Suite Chala y licencia

**ChalaReader** forma parte de la **Suite Chala** ([chaladev.site](https://chaladev.site/)) de herramientas para navegador enfocadas en privacidad, rendimiento y productividad:

- **[Chalablock](https://github.com/joelchala/Chalablock)** — Bloqueador de anuncios y rastreadores ligero (Manifest V3)
- **[ChalaCookiesEdit](https://github.com/joelchala/ChalaCookiesEdit)** — Editor de cookies local con soporte CHIPS, incógnito, bloqueo e inspector JWT
- **[ChalaDev](https://github.com/joelchala/ChalaDev)** — Suite de utilidades locales en el Side Panel para desarrolladores y diseñadores UI/UX
- **[ChalaReader](https://github.com/joelchala/ChalaReader)** — Modo lectura limpio con Shadow DOM, temas visuales, Markdown, PDF y guardado offline
- **[ChalaScrape](https://github.com/joelchala/ChalaScrape)** — Extractor visual de tablas, listas y tarjetas web a Excel (`.xlsx`) y CSV
- **[ChalaTabs](https://github.com/joelchala/ChalaTabs)** — Gestor de pestañas en espacios de trabajo, ahorro de RAM y buscador instantáneo
- **[ChalaVoice](https://github.com/joelchala/ChalaVoice)** — Lector en voz alta 100% local con Popup, Mini Barra Flotante, Modo Inspector y lector de libros (`.epub`, `.md`, `.txt`)
- **[ChalaVPN](https://github.com/joelchala/ChalaVPN)** — Proxy PAC seguro por país con rotación automática y protección WebRTC

Todo el proyecto se distribuye bajo la [Licencia MIT](LICENSE.txt): puedes usarlo, estudiarlo, modificarlo y redistribuirlo libremente.
