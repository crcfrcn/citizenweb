<!-- readme-language-menu:start -->
<div align="right">
<details>
<summary><img src="../../language.svg" width="18" height="18" alt="Idioma"> <strong>Español</strong></summary>

<p>
<a href="../../../../README.md" lang="zh-CN" hreflang="zh-CN">简体中文</a><br>
<a href="../zh-TW/README.md" lang="zh-TW" hreflang="zh-TW">繁體中文</a><br>
<a href="../en/README.md" lang="en" hreflang="en">English</a><br>
<a href="../es/README.md" lang="es" hreflang="es">Español ✓</a><br>
<a href="../fr/README.md" lang="fr" hreflang="fr">Français</a><br>
<a href="../de/README.md" lang="de" hreflang="de">Deutsch</a><br>
<a href="../it/README.md" lang="it" hreflang="it">Italiano</a><br>
<a href="../pt/README.md" lang="pt" hreflang="pt">Português</a><br>
<a href="../ru/README.md" lang="ru" hreflang="ru">Русский</a><br>
<a href="../ar/README.md" lang="ar" hreflang="ar">العربية</a><br>
<a href="../hi/README.md" lang="hi" hreflang="hi">हिन्दी</a><br>
<a href="../ja/README.md" lang="ja" hreflang="ja">日本語</a><br>
<a href="../ko/README.md" lang="ko" hreflang="ko">한국어</a><br>
<a href="../id/README.md" lang="id" hreflang="id">Bahasa Indonesia</a><br>
<a href="../vi/README.md" lang="vi" hreflang="vi">Tiếng Việt</a><br>
<a href="../th/README.md" lang="th" hreflang="th">ไทย</a><br>
<a href="../tr/README.md" lang="tr" hreflang="tr">Türkçe</a><br>
</p>
</details>
</div>
<!-- readme-language-menu:end -->

<p align="center"><img src="../../../../frontend/assets/favicon.png" width="88" alt="Logotipo CitizenWeb"></p>

# CiudadanoWeb · CitizenWeb

**Conozca sobre CitizenChain, lea las reglas públicas y encuentre la entrada del producto que más le convenga.**

CitizenWeb es la introducción pública, la lectura del documento técnico y la constitución ciudadana y el portal de descarga de software para la serie ciudadana. Ayuda a los visitantes a comprender la visión del proyecto sobre identidad, activos y gobernanza, y a encontrar nodos, CitizenApp, billeteras fuera de línea y otros productos de soporte.

[Acceso y uso](#start) · [Navegación de página](#pages) · [Fuente del contenido](#content) · [Desarrollo nativo](#development) · [Despliegue y entrega](#deploy)

![CitizenChain proporciona la fuente principal del texto, la página web oficial organiza los puntos de lectura pública y de entrada al producto, permitiendo a los visitantes seguir trabajando en el producto correspondiente](overview.svg)

<a id="start"></a>

## Cómo utilizar el sitio web oficial

La entrada del público es [www.crcfrcn.com](https://www.crcfrcn.com/).

1. Conozca el posicionamiento de CitizenChain en la página de inicio e ingrese a la introducción de tecnología, gobernanza y sistemas monetarios.
2. Lea el Libro Blanco o la Constitución de los Ciudadanos y utilice el índice del capítulo para localizar el contenido.
3. Seleccione el producto y la plataforma de soporte en la página de ecología e ingrese a la entrada de descarga o tienda actualmente abierta.
4. Después de la instalación, cree una cuenta en el producto correspondiente, conéctese a la red o maneje negocios; la lectura pública no requiere el envío de claves privadas ni frases mnemotécnicas.

![Entiende el proyecto, lee las reglas, selecciona el producto, obtén el software y entra en el proceso correspondiente de los productos](workflow.svg)

<a id="pages"></a>

## Navegación de página

| camino | Leer contenido |
|---|---|
| `/` | Página de inicio del proyecto y entrada principal. |
| `/about` | Antecedentes del proyecto |
| `/technology` | Introducción a la arquitectura técnica. |
| `/governance` | diseño de gobernanza pública |
| `/tokenomics` | Introducción a la moneda y al sistema de emisión. |
| `/whitepaper` | Lector de papel blanco con índice e ilustraciones. |
| `/constitution` | Lector de Constitución Ciudadana |
| `/ecosystem` | Serie de productos y entrada de software. |
| `/privacy`、`/terms`、`/support` | Privacidad, términos y soporte |

El canal de tienda abierta en la página de uso de productos móviles; el nodo CitizenChain obtiene el archivo adjunto de plataforma correspondiente del lanzamiento oficial de GitHub. Cuando no se proporcione una entrada disponible, prevalecerán los registros de lanzamiento del producto y los anuncios oficiales.

<a id="content"></a>

## ¿De dónde viene el contenido?

- Documento técnico **:**. El único texto es `CitizenChainWhitepaper.md` en el directorio raíz del almacén CitizenChain, y las imágenes están ubicadas en el almacén `assets/icons/`. Vite está empaquetado bajo el alias `@citizenchain` y no mantiene una copia separada del texto del sitio web oficial.
- **Constitución Civil:** La página lee los datos del Trabajador sustentante a través de `/constitution/data`. El trabajador es responsable de su propio proceso de lectura de cadena y almacenamiento en caché, y el front-end muestra los resultados; la introducción estática y el texto real de la cadena se procesan por separado.
- Descarga del producto **:** proporciona enlaces de tiendas según la configuración de la página o archivos adjuntos de plataforma de consulta del lanzamiento oficial de CitizenChain.

El sitio web oficial es responsable de la explicación y lectura. Los resultados efectivos reales de la identidad, los activos y la gobernanza en la cadena están determinados por CitizenChain, y las operaciones de fondos y firmas se completan en el producto correspondiente.

<a id="development"></a>

## Desarrollo nativo y construcción front-end.

Utilice Node.js `25.2.1`, presione `package-lock.json` para instalar dependencias. El front-end es React, TypeScript, Vite y Tailwind; el Trabajador de Constitución está ubicado en `constitution/`.

Primero prepare la caja `citizenchain/` adyacente o configure `CITIZENCHAIN_WHITEPAPER_ROOT` en la ruta absoluta de CitizenChain que contiene el documento técnico y la imagen original.

```sh
npm ci
export CITIZENCHAIN_WHITEPAPER_ROOT="/absolute/path/citizenchain"
node node_modules/vite/bin/vite.js --config config/vite.config.ts --host 127.0.0.1
```

Vite genera la dirección de acceso local real. El desarrollo de front-end por sí solo no ensamblará automáticamente el trabajador `/constitution/data`, y las interfaces relevantes requieren el entorno de servicio local correspondiente.

Cree recursos estáticos de front-end:

```sh
node node_modules/vite/bin/vite.js build --config config/vite.config.ts
```

El catálogo de productos es `target/build/dist/`. Esta es solo una compilación estática de front-end, la entrega oficial completa también incluye los trabajadores de constitución, el enrutamiento y los manifiestos de publicación.

El límite de entrada de compilación para el pago actual de **:** `package.json`, las declaraciones de productos y los flujos de trabajo aún hacen referencia a `scripts/build.mjs`, pero este archivo falta en el almacén actual, por lo que `npm run dev`, `npm test` y el ensamblaje automático completo no se pueden ejecutar directamente de acuerdo con sus declaraciones. Arriba se enumeran las entradas reales de Vite; el script de compilación completo debe completarse en tareas de implementación posteriores. Este documento está completo y su implementación no será modificada.

<a id="deploy"></a>

## Entrega formal y despliegue

La implementación oficial está dirigida a las páginas de Cloudflare y contiene el Constitution Worker mantenido por este producto. El paquete de lanzamiento existente se puede obtener en la página de lanzamiento oficial [Página oficial de lanzamiento](https://github.com/crcfrcn/citizenweb/releases). El archivo de soporte, la lista JSON y el archivo SHA-256 deben pertenecer a la misma versión y envío.

1. Compruebe que los recursos del sitio web, el trabajador de constitución, `_routes.json` y las etiquetas de la versión de lanzamiento estén incluidos en la entrega oficial.
2. Presione [`scripts/config.mjs`](../../../../scripts/config.mjs) para preparar la configuración y autorización reales correspondientes a `CLOUDFLARE_ACCOUNT`, `PAGES_DEPLOY` y `COLDSIGN_PUBLICKEY`.
3. Prepare candidatos de lanzamiento precisos, autorización de firma en frío, implementación de carga y lectura a través de [`scripts/publish.mjs`](../../../../scripts/publish.mjs) y los procesos de consola existentes; no guarde tokens en la documentación o el código fuente.
4. Verifique el nombre de dominio personalizado, HTTPS, enrutamiento de página, texto del cuerpo, imágenes, datos constitucionales, marca de versión pública y enlace de descarga real.

Actualmente, la reconstrucción completa del código fuente todavía está limitada por los scripts faltantes mencionados anteriormente; La capacidad de implementación del paquete de lanzamiento será verificada por el portal de lanzamiento en función de los activos reales.

El selector de descarga de nodo actual para macOS todavía coincide con `.dmg`, mientras que el archivo adjunto oficial existente para CitizenChain usa `.zip`. Si encuentra un elemento de descarga que no puede coincidir con el sitio web oficial, puede ingresar [CitizenChain lanzamiento oficial](https://github.com/crcfrcn/citizenchain/releases) para seleccionar el archivo adjunto real según la plataforma; las reglas de coincidencia del código fuente deben ser reparadas y sincronizadas por funciones posteriores.

## Navegación del código fuente

| camino | Responsabilidades |
|---|---|
| [`frontend/App.tsx`](../../../../frontend/App.tsx) | Enrutamiento de páginas y estructura compartida |
| [`frontend/pages/`](../../../../frontend/pages/) | Introducción del proyecto, ecología, libro blanco, constitución y página pública. |
| [`frontend/components/`](../../../../frontend/components/) | Componentes de encabezado, pie de página, descarga y visualización compartida |
| [`config/vite.config.ts`](../../../../config/vite.config.ts) | Alias de código fuente, cachés y directorios de compilación estática |
| [`constitution/`](../../../../constitution/) | Trabajador de datos constitucionales de Rust/WASM |
| [`scripts/config.mjs`](../../../../scripts/config.mjs) | Requisitos de configuración y declaración de entrada de entrega. |
| [`scripts/publish.mjs`](../../../../scripts/publish.mjs) | Verificación formal de paquetes, autorización de lanzamiento e implementación de páginas |
| [`.github/workflows/`](../../../../.github/workflows/) | Declaración formal del proceso de construcción y entrega |

## Documentación y Licencia

Descripción de la función del sitio web oficial [Descripción de la característica del sitio web oficial](../../../../CitizenWeb.md) · [CitizenChain y documentos técnicos](https://github.com/crcfrcn/citizenchain) · [CitizenApp](https://github.com/crcfrcn/citizenapp) · [CitizenWallet](https://github.com/crcfrcn/citizenwallet)

El código propio independiente adopta [MIT](../../../../LICENSE), y las dependencias de terceros conservan sus respectivas licencias.

---

Esta traducción es una traducción automática; los comandos, rutas y nombres de interfaces siguen siendo los mismos y el significado técnico está sujeto al texto original en chino simplificado. [简体中文](../../../../README.md)
