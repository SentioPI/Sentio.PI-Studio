# Sentio.PI Studio

Downloads of the Sentio.PI Studio desktop app for Sentio.PI's tactile sensing products.
Each app is a single `.exe` for Windows 10/11 (64-bit): download it and double-click it, no installer.

## Sentio.PI Studio – Evaluation Unit

### [⬇ Download for Windows (version 1.7, build 115)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/evu-v1.7-115/SentioPI.Studio.EVU.1.7-115.exe)

📄 [User guide (PDF)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/evu-v1.7-115/SentioPI.Studio.EVU.User.Guide.v1.0.pdf)

- **USB driver:** the kit uses a Silicon Labs CP2102N USB chip. Windows Update usually installs its driver by itself.
  If the kit doesn't show up, install the
  [CP210x Universal Windows Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
  (unzip it, right-click `silabser.inf` → Install). The user guide shows each step.
- Older versions: [Releases](../../releases)

## Sentio.PI Studio – Sensing Glove

### [⬇ Download for Windows (version 0.1, build 31)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/glove-v0.1-31/SentioPI.Studio.Glove.0.1-31.exe)

📄 [User guide (PDF)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/glove-v0.1-31/SentioPI.Studio.Glove.User.Guide.pdf)

- **No driver needed.** The glove is a standard USB serial device, and Windows 10/11 sets it up by itself.
- Plug each glove into its own USB port on the computer, or into a powered USB hub.
- Older versions: [Releases](../../releases)

## First run on Windows

- **"Windows protected your PC":** the app file isn't code-signed yet. Click **More info → Run anyway**.
- The first start takes a little longer, because the app unpacks itself into `%LOCALAPPDATA%\Sentio`.

## Support

https://sentio-pi.com
