<p align="center"><img src="img/logo.svg" width="128" alt="Logo de CronosTeca"></p>

<h1 align="center">CronosTeca</h1>

<p align="center"><b>Todos tus sonidos. Una búsqueda.</b><br>
Busca, escucha, prepara y envía tus sonidos directo a Pro Tools o REAPER.<br>
App gratuita y nativa para macOS, que funciona sin internet.</p>

<p align="center"><a href="../../releases/latest/download/CronosTeca.dmg"><img src="img/download-es.svg" height="52" alt="Descargar para Mac"></a></p>

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/imdexuss/CronosTeca-descargas?label=versi%C3%B3n&style=flat-square&labelColor=232427&color=d9a85a" alt="Última versión"></a>
<img src="https://img.shields.io/badge/macOS-15%2B-7db6f2?style=flat-square&labelColor=232427&logo=apple&logoColor=white" alt="macOS 15 o superior">
<img src="https://img.shields.io/badge/chip-Apple%20M1%2B-7db6f2?style=flat-square&labelColor=232427" alt="Chip Apple, M1 o posterior">
<img src="https://img.shields.io/badge/precio-gratis-7db6f2?style=flat-square&labelColor=232427" alt="Gratis">
</p>

<p align="center"><a href="README.md">English</a> · <a href="https://cronosteca.com">Web</a> · <a href="https://cronosteca.com/#recorrido">Video de 5 minutos</a> · <a href="https://cronosteca.com/#preguntas">Preguntas</a> · <a href="../../releases">Versiones</a></p>

![CronosTeca con un sonido de puerta: la lista arriba y, abajo, su onda sobre el espectrograma con un tramo elegido](img/preparar.webp)

## Qué hace

- **Buscar.** Resultados al instante en tus hojas CSV y Excel, los metadatos y los nombres de archivo, con categorías UCS en español e inglés.
- **Escuchar.** Recorre la lista con el teclado y mira la onda sobre el espectrograma.
- **Preparar.** Elige un tramo, los canales, el volumen y el tono, y óyelo en tiempo real.
- **Enviar.** `⌘P` a la pista elegida de Pro Tools, `⌘R` a REAPER. A cualquier otro DAW, arrástralo.
- **Encontrar parecidos.** A partir de un sonido, los que más se le parecen de tu librería.

Solo lee tu librería: no mueve ni modifica tus sonidos, y no envía datos a ningún sitio.

<p align="center"><img src="img/parecidos.webp" width="640" alt="Sonidos parecidos a un golpe de metal, cada uno con su porcentaje"></p>

## Requisitos

- Mac con chip Apple y macOS 15 o superior. No funciona en los Mac con Intel ni en Windows.
- Para el envío directo: REAPER, o Pro Tools 2025.06 o posterior. En versiones anteriores de Pro Tools, arrastra el sonido a la pista.

## Instalar

1. Abre `CronosTeca.dmg` y arrastra CronosTeca a **Aplicaciones**.
2. Ábrela desde ahí y cierra el aviso de macOS con **Listo** (o **Aceptar**). No pulses *Mover al basurero* (o *Trasladar a la Papelera*): borraría la app.
3. En el menú Apple > **Configuración del Sistema** (o **Ajustes del Sistema**) > **Privacidad y seguridad**, baja hasta **Seguridad** y pulsa **Abrir de todos modos** (o **Abrir igualmente**). Solo se hace una vez.
4. Pulsa **Choose folder…** y elige la carpeta de tus sonidos.

macOS lo pide porque la app no está registrada en el programa de pago de desarrolladores de Apple. No significa que haya encontrado un problema. Hazlo solo si la descargaste de [cronosteca.com](https://cronosteca.com) o de este repositorio.

<details>
<summary><b>Actualizar a una versión nueva</b></summary>

Descarga la nueva y reemplaza la anterior en Aplicaciones: tus favoritos y proyectos se conservan. La app no avisa de versiones nuevas; para recibir un aviso, pulsa **Watch > Custom > Releases** en este repositorio.

</details>

<details>
<summary><b>Comprobar la descarga</b></summary>

Compara su huella SHA-256 con la que aparece en [Releases](../../releases/latest):

```bash
shasum -a 256 ~/Downloads/CronosTeca.dmg
```

</details>

## Ayuda

[Reporta un problema](../../issues/new/choose) o escribe a [lafinquitastudio@gmail.com](mailto:lafinquitastudio@gmail.com). Los Issues son públicos: no pongas en ellos datos privados.

## Apoyar

CronosTeca es gratis y [apoyarla](https://cronosteca.com/#apoyo) es opcional.

<a href="https://ko-fi.com/K2G02CXX6Z"><img src="img/kofi.png" height="44" alt="Apóyame en Ko-fi"></a> <a href="https://paypal.me/lafinquitastudio"><img src="img/paypal.svg" height="44" alt="Donar con PayPal"></a>

<details>
<summary><b>Desde Ecuador, con De Una!</b></summary>

Abre la app en tu teléfono y escanea este código. Antes de confirmar, comprueba el nombre de quien recibe.

<img src="img/deuna.png" width="200" alt="Código QR para donar con De Una!">

</details>

## Licencia

Freeware, para uso personal y comercial, también en trabajos cobrados. No es open source: este repositorio sirve para descargar la app y no contiene su código.

Al descargarla aceptas la [licencia](LICENSE.txt) y las [condiciones y la privacidad](https://cronosteca.com/legal.html). Componentes de otros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 La Finquita Studio, estudio de diseño sonoro y Foley en Quito, Ecuador.
