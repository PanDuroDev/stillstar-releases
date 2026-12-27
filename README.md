# Stillstar

Downloads of Stillstar, a stylized 3D open-world action game in development. The source code is not here.

## Play

1. Open [Releases](https://github.com/PanDuroDev/stillstar-releases/releases) and download `Stillstar-<version>-windows.zip`.
2. Unpack the whole folder and keep its files together.
3. Start `Stillstar.exe`.

It needs 64-bit Windows and a graphics card with Vulkan. Windows may warn of an unknown publisher, because the program is not signed.

Beside each download is a `.sha256` file to check it with:

```powershell
Get-FileHash .\Stillstar-0.1.0-windows.zip
```

To play songs, the MUSIC page needs [yt-dlp](https://github.com/yt-dlp/yt-dlp/releases), which is not included: put `yt-dlp.exe` into a folder `music_tools` beside `Stillstar.exe`. Everything else works without it.

The licences of the engine, the add-ons, the fonts, and the models are in the folder `licenses` of each download.
