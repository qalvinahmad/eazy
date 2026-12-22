<p align="center"><img src="assets/icon.png" width="128" alt="Eazy icon"></p>

<h1 align="center">Eazy</h1>

<p align="center">Send files from one screen to another camera as animated QR codes. No network needed.</p>

<p align="center"><img src="promo.gif" width="300" alt="Eazy preview"></p>

## Features

- Send files or text with only a screen and a camera
- Works offline after the first load
- Optional passphrase encryption (Argon2id and XChaCha20-Poly1305)
- Every file is verified with SHA-256 before it can be saved
- Speed presets, plus custom QR size, error correction and frame rate
- English and Indonesian, light and dark theme

## Screens

Taken from the web app with sample files.

| | | |
| --- | --- | --- |
| ![Home](assets/previews/preview-1.png) | ![Send](assets/previews/preview-2.png) | ![Sending](assets/previews/preview-3.png) |
| ![Received](assets/previews/preview-4.png) | ![Dark home](assets/previews/preview-5.png) | ![Dark send](assets/previews/preview-6.png) |

[Promo video](assets/promo.mp4) · [Live app](https://eazy-ten.vercel.app)

## Built with

React, TypeScript, Rust compiled to WebAssembly and Tailwind CSS. The Android app uses React Native and shares the Rust core.

The source code is private.

![Private repository](assets/source/private-repo.png)
