# CronosTeca

[English](README.en.md) · [cronosteca.com](https://cronosteca.com)

Busca, escucha, prepara y envía tus sonidos directo a Pro Tools o REAPER. App gratuita y nativa para macOS, que funciona sin internet.

**[Descargar CronosTeca 1.0 Beta](../../releases/latest/download/CronosTeca.dmg)** · Mac con chip Apple (M1 o posterior) y macOS 15 o superior

![CronosTeca con un sonido de puerta: la lista arriba y, abajo, su onda sobre el espectrograma con un tramo elegido](img/preparar.webp)

> CronosTeca es gratuita, pero no es open source. Este repositorio sirve para descargarla; no contiene su código.

## Qué hace

- **Buscar.** Búsqueda instantánea en tus hojas CSV y Excel, los metadatos y los nombres de archivo, con categorías UCS en español e inglés.
- **Escuchar y ver.** Recorre la lista con el teclado y mira la onda sobre el espectrograma.
- **Preparar.** Elige un tramo, los canales, el volumen y el tono, y óyelo en tiempo real.
- **Enviar.** `⌘P` lo manda a la pista elegida de Pro Tools y `⌘R` a REAPER. A cualquier otro DAW, arrástralo.
- **Encontrar parecidos.** A partir de un sonido, los que más se le parecen de tu librería.

Solo lee tu librería: no mueve ni modifica tus sonidos, y a tu DAW le entrega siempre una copia. No envía datos a ningún sitio.

![Lista de sonidos parecidos a un golpe de metal, con el porcentaje de parecido de cada uno](img/parecidos.webp)

[Video: aprende a usarla en 5 minutos](https://cronosteca.com/#recorrido)

## Requisitos

- Mac con chip Apple y macOS 15 o superior. No funciona en los Mac con Intel ni en Windows.
- Para el envío directo: REAPER, o Pro Tools 2025.06 o posterior. En versiones anteriores de Pro Tools, arrastra el sonido a la pista.

## Instalar

macOS te pedirá confirmar que quieres abrirla, porque la app no está registrada en el programa de pago de desarrolladores de Apple. No significa que haya encontrado un problema.

1. Abre `CronosTeca.dmg` y arrastra CronosTeca a **Aplicaciones**.
2. Ábrela desde ahí y cierra el aviso con **Listo** (o **Aceptar**). No pulses *Mover al basurero* (o *Trasladar a la Papelera*): borraría la app.
3. En el menú Apple > **Configuración del Sistema** (o **Ajustes del Sistema**) > **Privacidad y seguridad**, baja hasta **Seguridad** y pulsa **Abrir de todos modos** (o **Abrir igualmente**). Solo se hace una vez.
4. Pulsa **Choose folder…** y elige la carpeta de tus sonidos.

Hazlo solo si la descargaste de [cronosteca.com](https://cronosteca.com) o de este repositorio. Si macOS dice que **está dañada** o que **contiene software malicioso**, no la abras: bórrala, descárgala otra vez y, si se repite, escríbenos.

Para comprobar la descarga, compara su huella con la que aparece en [Releases](../../releases/latest):

```bash
shasum -a 256 ~/Downloads/CronosTeca.dmg
```

La app no avisa de versiones nuevas. Para actualizarla, descarga la nueva y reemplaza la anterior en Aplicaciones: tus favoritos y proyectos se conservan. Para saber cuándo sale una, pulsa **Watch > Custom > Releases** en este repositorio.

## Ayuda y errores

Abre un [Issue](../../issues) o escribe a [lafinquitastudio@gmail.com](mailto:lafinquitastudio@gmail.com). Cuenta qué hacías, qué pasó y si se repite, con la versión de CronosTeca, la de macOS y el modelo de tu Mac. Los Issues son públicos: no pongas en ellos datos privados.

Hay más respuestas en las [preguntas frecuentes](https://cronosteca.com/#preguntas).

## Apoyar

CronosTeca es gratis y apoyarla es opcional: [cómo donar](https://cronosteca.com/#apoyo).

<a href="https://ko-fi.com/K2G02CXX6Z"><img src="img/kofi.png" height="44" alt="Apóyame en Ko-fi"></a> <a href="https://paypal.me/lafinquitastudio"><img src="img/paypal.svg" height="44" alt="Donar con PayPal"></a>

**Desde Ecuador, con De Una!** Abre la app en tu teléfono y escanea este código. Antes de confirmar, comprueba el nombre de quien recibe.

<img src="img/deuna.png" width="200" alt="Código QR para donar con De Una!">

## Licencia

Freeware, para uso personal y comercial, también en trabajos cobrados. Al descargarla aceptas la [licencia](LICENSE.txt) y las [condiciones y la privacidad](https://cronosteca.com/legal.html). Los componentes de otros están en [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 La Finquita Studio, estudio de diseño sonoro y Foley en Quito, Ecuador.
