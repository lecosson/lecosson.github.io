<!-- guide.es.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — guía del usuario

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html" selected>Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Las ilustraciones muestran la interfaz en inglés.*

*Versión breve: [quick-start.es.md](quick-start.es.md)*

Green π es una extensión de Chrome que busca en todas las páginas de un sitio a la vez: por texto visible, por código fuente HTML, por selector CSS o por XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Contenido

1. [Cómo funciona](#cómo-funciona)
2. [Abrir el panel](#abrir-el-panel)
3. [El panel de un vistazo](#el-panel-de-un-vistazo)
4. [Escanear un sitio](#escanear-un-sitio)
5. [Buscar](#buscar)
6. [Trabajar con los resultados](#trabajar-con-los-resultados)
7. [Buscar desde el menú de la página](#buscar-desde-el-menú-de-la-página)
8. [Auditoría SEO](#auditoría-seo)
9. [Informe y eliminación de páginas guardadas](#informe-y-eliminación-de-páginas-guardadas)
10. [Ajustes](#ajustes)
11. [Consultas útiles](#consultas-útiles)
12. [Privacidad](#privacidad)
13. [Si algo va mal](#si-algo-va-mal)

## Cómo funciona

![Escanea una vez y busca todas las veces que quieras](images/how-it-works.svg)

1. **Escanear.** La extensión lee el sitemap del sitio y descarga todas las páginas que figuran en él.
2. **Guardar.** El HTML de las páginas se guarda en el navegador, en tu dispositivo.
3. **Buscar.** Cada búsqueda revisa las páginas guardadas, por eso es rápida y no vuelve a cargar el sitio.

Vuelve a escanear el sitio cuando su contenido haya cambiado: un escaneo nuevo sustituye las páginas guardadas.

## Abrir el panel

Haz clic en el icono de Green π en la barra de herramientas de Chrome. El panel lateral se abre junto a la página. Si el icono está oculto, abre el menú Extensiones (el icono del rompecabezas) y fija Green π.

De forma predeterminada, la extensión está en inglés. Para cambiar el idioma, pulsa el botón del engranaje en la esquina del panel y elígelo en la lista **Idioma**.

¿Falta tu idioma o has encontrado un error en una traducción? Las propuestas para traducir Green π a cualquier otro idioma son bienvenidas: escribe a [lecosson@gmail.com](mailto:lecosson@gmail.com).

El panel siempre trabaja con el sitio de la pestaña activa. Si cambias de pestaña, la fila **Sitio** cambia con ella.

## El panel de un vistazo

![El panel lateral](images/panel.svg)

| # | Parte | Para qué sirve |
|---|-------|----------------|
| 1 | **Acciones** | `Escanear sitio`, `Auditoría SEO`, `Informe`, `Limpiar registro`, `Interrumpir` |
| 2 | **Estado**, **Sitio**, **Último escaneo**, **Escaneadas** | Qué está haciendo la extensión, el sitio de la pestaña activa, cuándo se escaneó y cuántas páginas hay guardadas |
| 3 | **Búsqueda** | La lista de tipos de búsqueda, el campo de consulta y el botón `Buscar` |
| 4 | Consola | Mensajes de progreso, páginas encontradas y, tras una búsqueda con resultados, al final los botones de los resultados |
| 5 | Ajustes | El botón del engranaje en la esquina |

En un panel estrecho, los controles están arriba y la consola, debajo. Si ensanchas el panel, se colocan uno al lado del otro.

Mientras se ejecuta un escaneo o una búsqueda, los controles están desactivados. Solo siguen disponibles `Limpiar registro` e `Interrumpir`.

## Escanear un sitio

1. Abre cualquier página del sitio.
2. Pulsa **Escanear sitio**.

La extensión lee `https://your-site/sitemap.xml`, recorre los sitemaps anidados y después descarga las páginas una a una. La fila **Escaneadas** muestra el progreso, por ejemplo `57 / 128`. La consola muestra cada página y, al final, `✅ Listo, páginas guardadas: 128 / 128`.

Conviene saber:

- **Solo se escanean las páginas del sitemap.** Una página que no figura en él no se guarda y no se puede encontrar.
- **El HTML se guarda tal como lo envía el servidor.** El contenido que JavaScript añade después en el navegador no está incluido.
- **Un escaneo nuevo sustituye las páginas anteriores** de ese sitio. Si el sitemap está vacío o no se puede leer, las páginas anteriores se conservan.
- **El escaneo es respetuoso.** Hay una pausa entre páginas (consulta [Ajustes](#ajustes)). Si el sitio responde «demasiadas solicitudes» (HTTP 429), la extensión espera y lo intenta de nuevo. Una solicitud sin respuesta se cancela a los 30 segundos.
- **Puedes detenerlo.** Pulsa `Interrumpir`. Las páginas guardadas hasta ese momento se conservan.
- Se admiten sitemaps comprimidos (`.xml.gz`).

## Buscar

Elige el tipo de búsqueda en la lista que está junto a la etiqueta **Búsqueda**, escribe la consulta y pulsa Enter o el botón `Buscar`.

![Tipos de búsqueda](images/search-types.svg)

| Tipo | Dónde se busca | Consulta de ejemplo | Encuentra páginas donde |
|------|----------------|---------------------|-------------------------|
| **texto** | El texto de la página, sin etiquetas | `free shipping` | el visitante ve estas palabras |
| **texto Regex** | El mismo texto, con una expresión regular | `\d+ items? left` | el texto coincide con el patrón |
| **código** | El HTML sin procesar: etiquetas, atributos, comentarios, scripts | `gtm.js` | el HTML contiene esta cadena |
| **código Regex** | El HTML sin procesar, con una expresión regular | `<meta name="robots"[^>]*noindex` | el HTML coincide con el patrón |
| **CSS** | Elementos, igual que `document.querySelectorAll()` | `img:not([alt])` | al menos un elemento coincide con el selector |
| **XPath** | Elementos, con una expresión XPath 1.0 | `//h2[not(preceding::h1)]` | la expresión selecciona al menos un nodo |

Detalles:

- **texto** y **código** no distinguen mayúsculas de minúsculas: `Price` encuentra `price` y `PRICE`. Las expresiones regulares tampoco las distinguen.
- **La consulta se comprueba mientras escribes.** Un selector CSS, una expresión XPath o una expresión regular incorrectos se resaltan en rojo con una explicación, y la búsqueda no se inicia.
- **La consulta permanece en el campo al cambiar de tipo.** ¿Escribiste un texto y quieres buscarlo en el código? Solo cambia el tipo.
- **Cada página encontrada ocupa dos líneas en la consola**: el enlace y, debajo, el título y el número de coincidencias entre paréntesis. Un enlace o un título largo se corta con puntos suspensivos. Un clic en el enlace abre la página en una pestaña nueva. Después de una búsqueda de tipo **texto**, el enlace desplaza la página abierta hasta las palabras encontradas.
- **CSS y XPath pueden mostrar los propios elementos.** Es una función experimental, véase [Funciones experimentales](#funciones-experimentales). Si está activada, aparece la casilla **Buscar nodos** debajo de la fila de búsqueda.
- **Mantén el panel abierto durante la búsqueda.** Si lo cierras, la búsqueda se detiene.

### Historial de búsqueda

Haz clic en el campo de consulta para ver tus consultas anteriores de ese tipo de búsqueda; empieza a escribir para filtrarlas. Las teclas de flecha recorren la lista y Enter elige.

Para quitar una consulta, haz clic en la cruz de su fila o resalta la fila y pulsa Shift+Delete. Para quitarlas todas, usa los [Ajustes](#ajustes).

## Trabajar con los resultados

Cuando una búsqueda encuentra algo, aparecen los botones de los resultados al final de la consola, bajo las páginas encontradas:

| Botón | Qué hace |
|-------|----------|
| `Abrir todas (N)` | Abre cada página encontrada en una pestaña nueva. Si son más de 10 páginas, antes pide confirmación. |
| `Copiar URL` | Copia las direcciones, una por línea. |
| `Copiar tabla` | Copia una tabla: título, coincidencias, dirección. Pégala en un documento o en una hoja de cálculo y seguirá siendo una tabla. |
| `Exportar CSV` | Descarga `search-results.csv`. |
| `copiar nodos` | Solo después de una búsqueda con **Buscar nodos** activado: copia todos los nodos encontrados de todas las páginas, uno por línea. |
| `copiar resultado` | Solo después de una búsqueda con **Postprocesado** activado: copia el resultado de tu código, un elemento por línea. |

Los botones se mantienen al final de la consola hasta la siguiente búsqueda, el siguiente escaneo, un clic en `Limpiar registro` o un cambio a otro sitio.

## Funciones experimentales

Hay dos funciones experimentales. Ambas están desactivadas de forma predeterminada. Actívalas en [Ajustes](#ajustes), en la sección **Funciones experimentales**:

- **Buscar nodos**: la casilla **Buscar nodos** debajo de la fila de búsqueda, solo para CSS y XPath;
- **Postprocesado**: la casilla **Postprocesado**, que solo puede activarse cuando **Buscar nodos** está activado. Al desactivar **Buscar nodos**, también se desactiva **Postprocesado**.

Las funciones experimentales pueden cambiar o eliminarse en versiones posteriores.

### Buscar nodos

Con la casilla **Buscar nodos** activada, la consola muestra los elementos encontrados (nodos) debajo de cada página encontrada:

- un elemento se muestra como su HTML, por ejemplo `<a href="/about">About</a>`;
- en XPath, un atributo muestra su valor, por ejemplo `https://example.com` para `//a/@href`, y un nodo de texto muestra su texto;
- cada elemento ocupa una línea; uno largo se corta con puntos suspensivos en la consola y se muestra completo en `copiar nodos`, `Copiar tabla` y en el archivo CSV;
- la consola muestra los primeros 10 elementos de una página y dice cuántos más hay.

**Límites: léelos.** Una búsqueda puede encontrar muchísimos nodos (por ejemplo, `div` en una página grande), así que la extensión mantiene el resultado dentro de estos límites:

- **hasta 1000 nodos por página**: el resto de nodos de una página no se guarda;
- **cada nodo tiene hasta 10000 caracteres**: un nodo más largo se corta con puntos suspensivos;
- en la consola se muestran los primeros 10 nodos de una página, cada uno cortado a 500 caracteres.

Con la casilla activada, `Copiar tabla` y el archivo CSV contienen una fila por nodo, y los datos de la página se repiten en cada fila.

### Postprocesado

**Postprocesado** te permite escribir tu propio JavaScript que procesa todos los nodos encontrados a la vez, después de que la búsqueda haya revisado todas las páginas. Su resultado sustituye la lista de nodos.

Escribe solo el cuerpo de la función en el campo de texto. La extensión lo envuelve así:

```
function postprocess(found) {
    ...your code...
}
```

`found` es un array de objetos `{ url, node }`: la dirección de la página y un nodo encontrado en ella. El array contiene los nodos de todas las páginas encontradas, en el orden de las páginas. Lo que devuelve la función (`return`) es el resultado. Un resultado que no es un array cuenta como un elemento.

Ejemplos:

```
return found.map(({url, node}) => url + " " + node.outerHTML);
```

```
return [...new Set(found.map(({node}) => node.outerHTML))];
```

```
return found.map(({url}) => url);
```

Conviene saber:

- **El código se ejecuta una vez**, cuando la búsqueda ha terminado, sobre los nodos de todas las páginas.
- **Compara cadenas, no nodos.** Dos nodos con el mismo HTML son dos objetos distintos para el código, así que un `Set` de nodos no elimina duplicados. Usa `node.outerHTML` (o `node.value` para un atributo).
- **El resultado se muestra después de la lista de páginas**: la consola muestra las primeras 10 líneas y la línea `✅ Resultado del postprocesado: N` indica el total. `copiar resultado` copia todas las líneas, hasta 100000 líneas de hasta 10000 caracteres cada una.
- **Los mismos límites** que en **Buscar nodos** se aplican a los nodos: hasta 1000 nodos por página.
- **El código se comprueba mientras escribes.** Un error de sintaxis se muestra debajo del campo, y la búsqueda no se inicia mientras siga ahí.
- **Un error durante la ejecución** (por ejemplo, `found[0].node.foo.bar`) detiene la búsqueda y se muestra en la consola.
- **El código puede ejecutarse como máximo 30 segundos.** Una ejecución más larga se detiene con un mensaje.
- **Memoria.** Los nodos de cada página encontrada se guardan en memoria hasta que termina la búsqueda. En un sitio muy grande con una consulta que coincide con casi todas las páginas, esto puede consumir mucha memoria; en ese caso usa una consulta más restrictiva.
- **El código no puede acceder a la red.** Se ejecuta en una página aparte de la extensión, sin acceso a internet ni al sitio.

## Buscar desde el menú de la página

![Búsqueda desde el menú contextual de la página](images/context-menu.svg)

Haz clic derecho en una página de un sitio escaneado:

| Clic derecho sobre | Opción del menú | Qué se busca |
|--------------------|-----------------|--------------|
| Un texto seleccionado | `Buscar "…" en este sitio` | El texto, como búsqueda de tipo **texto** |
| Un enlace | `Buscar páginas que enlazan aquí` | La dirección del enlace, como búsqueda de tipo **código** |
| Una imagen | `Buscar páginas con esta imagen` | La dirección de la imagen, como búsqueda de tipo **código** |

El panel se abre, el tipo de búsqueda y la consulta se rellenan y la búsqueda comienza. Para un enlace al mismo sitio solo se busca la ruta (`/about`), porque un mismo enlace puede escribirse en el HTML de distintas maneras.

## Auditoría SEO

Pulse **Auditoría SEO** para comprobar de una vez todas las páginas escaneadas del sitio actual en busca de problemas habituales. No se descarga nada: la auditoría lee las páginas guardadas por el último escaneo.

La consola muestra una línea por comprobación con el número de páginas que tienen el problema:

- falta el título, está vacío o tiene más de 60 caracteres;
- falta la meta descripción o está vacía;
- no hay encabezado H1 o hay más de uno;
- la página está cerrada a la indexación (noindex);
- no hay enlace canonical, no se indica el idioma de la página (`html lang`) o falta la metaetiqueta viewport;
- imágenes sin texto alt, enlaces sin texto, recursos cargados por `http://`.

El botón `ver páginas` de una línea ejecuta la búsqueda habitual de ese problema: las páginas aparecen en la consola, donde los botones al final le permiten abrirlas, copiarlas o exportarlas. La consulta de la comprobación se coloca en el campo de búsqueda, así puede ver cómo funciona y cambiarla.

## Informe y eliminación de páginas guardadas

Pulsa **Informe** para ver todos los sitios guardados: la dirección, el número de páginas y la fecha del último escaneo.

Cada línea empieza con el botón `✕ Eliminar`. Este elimina de tu dispositivo las páginas guardadas de ese sitio.

## Ajustes

El botón del engranaje en la esquina del panel abre los ajustes:

- **Idioma**: el idioma del panel, de las opciones del menú de la página y de esta guía cuando se abre desde el panel. El predeterminado es el inglés.
- **Pausa entre páginas durante el escaneo (ms)**: la pausa entre páginas. El valor predeterminado es 100. Auméntalo si el sitio es lento o empieza a rechazar solicitudes.
- **Avisar cuando termine el escaneo**: muestra una notificación del sistema al final del escaneo. Chrome te pide permiso una sola vez, al activar la opción.
- **Ocultar el mensaje de bienvenida**: la guía rápida deja de mostrarse en la consola al abrir el panel. Lo mismo hace el botón **No volver a mostrar este mensaje**, situado debajo de la guía rápida.
- **Historial de búsqueda**: el botón `Borrar` elimina todas las consultas recordadas.
- **Funciones experimentales**: los interruptores de [Buscar nodos y Postprocesado](#funciones-experimentales). Ambas están desactivadas de forma predeterminada.
- Enlaces a esta guía, a la Política de privacidad y a la lista de cambios.

## Consultas útiles

**Contenido**

| Tarea | Tipo | Consulta |
|-------|------|----------|
| Páginas que mencionan el nombre antiguo de un producto | texto | `Old Name` |
| Páginas con un número de teléfono en cualquier formato | texto Regex | `\+?\d[\d\s().-]{8,}\d` |
| Páginas con un «lorem ipsum» olvidado por error | texto | `lorem ipsum` |

**SEO**

| Tarea | Tipo | Consulta |
|-------|------|----------|
| Imágenes sin texto alternativo | CSS | `img:not([alt])` |
| Páginas cerradas a la indexación | CSS | `meta[name="robots"][content*="noindex"]` |
| Páginas con más de un h1 | XPath | `//h1[2]` |
| Páginas donde un h2 aparece antes que cualquier h1 | XPath | `//h2[not(preceding::h1)]` |
| Enlaces que se abren en una pestaña nueva sin `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Desarrollo y control de calidad**

| Tarea | Tipo | Consulta |
|-------|------|----------|
| Páginas que cargan un script | código | `analytics.js` |
| Páginas que todavía usan una clase CSS antigua | CSS | `.old-banner` |
| Páginas con estilos en línea | CSS | `[style]` |
| Páginas que enlazan a una página | código | `/old-page` |
| Formularios sin action | CSS | `form:not([action])` |

## Privacidad

Las páginas guardadas, el historial de búsqueda y los ajustes se almacenan solo en tu navegador. La extensión no tiene servidor y no envía nada a ninguna parte: solo descarga las páginas del sitio que escaneas.

Detalles: [Política de privacidad](https://lecosson.github.io/001-green-pi-policy/) (en inglés). Novedades de cada versión: [Novedades](https://lecosson.github.io/002-green-pi-changes/) (en inglés).

## Si algo va mal

| Qué ves | Qué hacer |
|---------|-----------|
| `No hay páginas escaneadas de este sitio, primero ejecuta el escaneo.` | Pulsa `Escanear sitio` y vuelve a buscar. |
| `❌ No se pudo cargar: HTTP 404` justo después de iniciar el escaneo | El sitio no tiene `/sitemap.xml`. Por ahora, un sitio así no se puede escanear. |
| `Nada que escanear, se conservan las páginas guardadas anteriormente` | El sitemap no contiene páginas. |
| Una página existe, pero nunca aparece en los resultados | No está en el sitemap, o su contenido lo añade JavaScript. |
| La fila **Sitio** está vacía | La pestaña activa no es un sitio web (por ejemplo, es una página de configuración del navegador). Abre una página del sitio. |
| El campo de consulta está en rojo | El selector, la expresión o el patrón tienen un error: lee el mensaje que aparece debajo del campo. |
| `⚠ Ocupado: …` | Hay otra operación en curso. Espera a que termine o pulsa `Interrumpir`. |
| Muchas líneas `⚠ HTTP 429` durante un escaneo | El sitio limita las solicitudes. Aumenta la pausa en [Ajustes](#ajustes) y vuelve a escanear. |
| `❌ Error en el código de postprocesado: …` | El código tiene un error. El mensaje indica cuál. Corrígelo y vuelve a buscar. |
| `❌ El código de postprocesado se ejecutó más de 30 s y se detuvo` | El código tarda demasiado, normalmente por un bucle que no termina. Simplifícalo. |
| La casilla **Postprocesado** en Ajustes está en gris | Activa primero **Buscar nodos**. |
