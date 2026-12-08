# Scova

**Windows search, done right.** A free search bar for Windows 10 and 11 that finds your files by what is written inside them, and understands what you mean.

### [Download for Windows](https://github.com/troopppp/scova-aggiornamenti/releases/latest/download/Scova-Setup.exe) · [Website](https://scova.onrender.com) · [Privacy](https://scova.onrender.com/privacy/)

![Scova preview: typing a search and getting the right file](scova-demo.gif)

*Preview from the website.*

## What it does

- **Type like you talk.** `electricity bill march` finds `scan_0042.pdf`, even if those words are not in the file name, or the file is in another language.
- **Ask, get the answer.** `when does my licence expire` shows the date, with the sentence it came from.
- **Looks inside photos.** `dog at the beach` finds the picture your phone called `IMG_4127.jpg`.
- **PDF, Word, Excel, scans, photos.** Narrow things down by typing: `pdf blood test`.
- **Apps, settings, maths.** Opens programs and Windows settings, does `200 - 15%`, runs `shutdown in 30 min`.
- **Maniac mode** for developers: source code, configs and logs too.

Press the Windows key (or `Alt` + `Space`) and type.

## It all stays on your PC

Reading your files, the index, the search and the AI models all run on your computer, also with no Internet. No account, no telemetry, no ads.

The [privacy page](https://scova.onrender.com/privacy/) lists every connection the app makes (model download, update check, and what you choose to send), with a virus scan of the installer.

## Measured against Windows search

118 everyday questions on 259 documents, the same for both, on one Windows 11 PC (December 2026):

| | Scova | Windows search |
|---|---|---|
| Right file in first place | 97% | 8% |
| Memory at rest | about 120 MB | about 300 MB |

One machine and my own test set: take it as an indication, not a benchmark.

## Installing

1. Download [`Scova-Setup.exe`](https://github.com/troopppp/scova-aggiornamenti/releases/latest/download/Scova-Setup.exe) and run it.
2. The installer is not code-signed yet, so Windows may show a "Windows protected your PC" notice: choose **More info › Run anyway**.
3. Scova downloads its search models once (715 MB to 1 GB). Photo search is optional and adds about 750 MB.

Scova speaks English and Italian, and understands searches in other languages too.

## About this repository

This repository hosts the installers, under [Releases](https://github.com/troopppp/scova-aggiornamenti/releases): it is where the website's download button and the app's update check point to. The source code is not public.

Scova is free and built by one person in their spare time. If it saves you a few minutes every day, you can [buy me a coffee](https://ko-fi.com/scova).

---

*In italiano: Scova è una barra di ricerca gratuita per Windows che trova i file da quello che c'è scritto dentro. Scarica `Scova-Setup.exe` dall'ultima release e aprilo. Tutto quello che Scova legge e cerca resta sul tuo PC.*
