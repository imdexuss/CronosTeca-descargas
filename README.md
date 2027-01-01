<p align="center"><img src="img/logo.svg" width="128" alt="CronosTeca logo"></p>

<h1 align="center">CronosTeca</h1>

<p align="center"><b>All your sounds. One search.</b><br>
Find, hear, prep and send your sounds straight to Pro Tools or REAPER.<br>
A free native app for macOS that works without internet.</p>

<p align="center"><a href="../../releases/latest/download/CronosTeca.dmg"><img src="img/download-en.svg" height="52" alt="Download for Mac"></a></p>

<p align="center">
<a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/imdexuss/CronosTeca-descargas?label=version&style=flat-square&labelColor=232427&color=d9a85a" alt="Latest version"></a>
<img src="https://img.shields.io/badge/macOS-15%2B-7db6f2?style=flat-square&labelColor=232427&logo=apple&logoColor=white" alt="macOS 15 or later">
<img src="https://img.shields.io/badge/chip-Apple%20M1%2B-7db6f2?style=flat-square&labelColor=232427" alt="Apple chip, M1 or later">
<img src="https://img.shields.io/badge/price-free-7db6f2?style=flat-square&labelColor=232427" alt="Free">
</p>

<p align="center"><a href="README.es.md">Español</a> · <a href="https://cronosteca.com/en.html">Website</a> · <a href="https://cronosteca.com/en.html#recorrido">5-minute video</a> · <a href="https://cronosteca.com/en.html#preguntas">FAQ</a> · <a href="../../releases">Versions</a></p>

![CronosTeca with a door sound: the list on top and, below, its waveform over the spectrogram with a region selected](img/preparar-en.webp)

## What it does

- **Search.** Instant results across your CSV and Excel sheets, metadata and file names, with UCS categories in English and Spanish.
- **Listen.** Move through the list with your keyboard and see the waveform over the spectrogram.
- **Prep.** Pick a region, channels, volume and pitch, and hear it in real time.
- **Send.** `⌘P` to the selected Pro Tools track, `⌘R` to REAPER. For any other DAW, drag it.
- **Find similar.** Start from one sound and get its closest matches in your library.

It only reads your library: it does not move or change your sounds, and it does not send data anywhere.

<p align="center"><img src="img/parecidos-en.webp" width="640" alt="Sounds similar to a metal hit, each with its match percentage"></p>

## Requirements

- Mac with an Apple chip and macOS 15 or later. It does not work on Intel Macs or on Windows.
- To send directly: REAPER, or Pro Tools 2025.06 or later. In earlier versions of Pro Tools, drag the sound to the track.

## Install

1. Open `CronosTeca.dmg` and drag CronosTeca to **Aplicaciones** (Applications).
2. Open it from there and close the macOS warning with **Done**. Do not click *Move to Trash*: it would delete the app.
3. In the Apple menu > **System Settings** > **Privacy & Security**, scroll down to **Security** and click **Open Anyway**. You only do this once.
4. Click **Choose folder…** and pick the folder with your sounds.

macOS asks for this because the app is not registered in Apple's paid developer program. It does not mean it found a problem. Do it only if you downloaded the app from [cronosteca.com](https://cronosteca.com/en.html) or from this repository.

<details>
<summary><b>Update to a new version</b></summary>

Download the new version and replace the old one in Applications: your favorites and projects are kept. The app does not tell you about new versions; to get a notice, click **Watch > Custom > Releases** in this repository.

</details>

<details>
<summary><b>Check the download</b></summary>

Compare its SHA-256 with the one shown in [Releases](../../releases/latest):

```bash
shasum -a 256 ~/Downloads/CronosTeca.dmg
```

</details>

## Help

[Report a problem](../../issues/new/choose) or write to [lafinquitastudio@gmail.com](mailto:lafinquitastudio@gmail.com). Issues are public: do not put private information in them.

## Support

CronosTeca is free and [supporting it](https://cronosteca.com/en.html#apoyo) is optional.

<a href="https://ko-fi.com/K2G02CXX6Z"><img src="img/kofi.png" height="44" alt="Support me on Ko-fi"></a> <a href="https://paypal.me/lafinquitastudio"><img src="img/paypal.svg" height="44" alt="Donate with PayPal"></a>

<details>
<summary><b>From Ecuador, with De Una!</b></summary>

Open the app on your phone and scan this code. Before confirming, check the recipient’s name.

<img src="img/deuna.png" width="200" alt="QR code to donate with De Una!">

</details>

## License

Freeware, for personal and commercial use, including paid work. It is not open source: this repository is for downloading the app and does not contain its code.

By downloading it you accept the license ([Spanish](LICENSE.txt), which is the one that applies, and [English translation](LICENSE.en.txt)) and the [terms and privacy policy](https://cronosteca.com/legal-en.html). Third-party components: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 La Finquita Studio, a sound design and Foley studio in Quito, Ecuador.
