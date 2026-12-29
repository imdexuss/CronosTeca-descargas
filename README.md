# CronosTeca

[Español](README.es.md) · [cronosteca.com](https://cronosteca.com/en.html)

Find, hear, prep and send your sounds straight to Pro Tools or REAPER. A free native app for macOS that works without internet.

**[Download CronosTeca 1.0 Beta](../../releases/latest/download/CronosTeca.dmg)** · Mac with an Apple chip (M1 or later) and macOS 15 or later

![CronosTeca with a door sound: the list on top and, below, its waveform over the spectrogram with a region selected](img/preparar-en.webp)

> CronosTeca is free, but it is not open source. This repository is for downloading it; it does not contain its code.

## What it does

- **Search.** Instant search across your CSV and Excel sheets, metadata and file names, with UCS categories in English and Spanish.
- **Listen and see.** Move through the list with your keyboard and see the waveform over the spectrogram.
- **Prep.** Pick a region, channels, volume and pitch, and hear it in real time.
- **Send.** `⌘P` sends it to the selected Pro Tools track and `⌘R` to REAPER. For any other DAW, drag it.
- **Find similar sounds.** Start from one and get its closest matches in your library.

It only reads your library: it does not move or change your sounds, and it always gives your DAW a copy. It does not send data anywhere.

![List of sounds similar to a metal hit, with the match percentage of each one](img/parecidos-en.webp)

[Video: learn to use it in 5 minutes](https://cronosteca.com/en.html#recorrido)

## Requirements

- Mac with an Apple chip and macOS 15 or later. It does not work on Intel Macs or on Windows.
- To send directly: REAPER, or Pro Tools 2025.06 or later. In earlier versions of Pro Tools, drag the sound to the track.

## Install

macOS will ask you to confirm that you want to open it, because the app is not registered in Apple's paid developer program. It does not mean it found a problem.

1. Open `CronosTeca.dmg` and drag CronosTeca to **Aplicaciones** (Applications).
2. Open it from there and close the warning with **Done**. Do not click *Move to Trash*: it would delete the app.
3. In the Apple menu > **System Settings** > **Privacy & Security**, scroll down to **Security** and click **Open Anyway**. You only do this once.
4. Click **Choose folder…** and pick the folder with your sounds.

Do this only if you downloaded it from [cronosteca.com](https://cronosteca.com/en.html) or from this repository. If macOS says it **is damaged** or **contains malware**, do not open it: delete it, download it again and, if it happens again, write to us.

To check the download, compare its SHA-256 with the one shown in [Releases](../../releases/latest):

```bash
shasum -a 256 ~/Downloads/CronosTeca.dmg
```

The app does not tell you about new versions. To update it, download the new one and replace the old one in Applications: your favorites and projects are kept. To know when one comes out, click **Watch > Custom > Releases** in this repository.

## Help and problems

Open an [Issue](../../issues) or write to [lafinquitastudio@gmail.com](mailto:lafinquitastudio@gmail.com). Tell us what you were doing, what happened and whether it happens again, with your CronosTeca version, your macOS version and your Mac model. Issues are public: do not put private information in them.

There are more answers in the [frequently asked questions](https://cronosteca.com/en.html#preguntas).

## Support

CronosTeca is free and supporting it is optional: [how to donate](https://cronosteca.com/en.html#apoyo).

<a href="https://ko-fi.com/K2G02CXX6Z"><img src="img/kofi.png" height="44" alt="Support me on Ko-fi"></a> <a href="https://paypal.me/lafinquitastudio"><img src="img/paypal.svg" height="44" alt="Donate with PayPal"></a>

**From Ecuador, with De Una!** Open the app on your phone and scan this code. Before confirming, check the recipient’s name.

<img src="img/deuna.png" width="200" alt="QR code to donate with De Una!">

## License

Freeware, for personal and commercial use, including paid work. By downloading it you accept the license ([Spanish](LICENSE.txt), which is the one that applies, and [English translation](LICENSE.en.txt)) and the [terms and privacy policy](https://cronosteca.com/legal-en.html). Third-party components are listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

© 2026 La Finquita Studio, a sound design and Foley studio in Quito, Ecuador.
