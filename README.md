<p align="center">
  <img src="assets/logo.svg" width="96" alt="">
</p>

<h1 align="center">Sentio.PI Studio</h1>

<p align="center">
  <b>See touch, live.</b> The desktop app for Sentio.PI's tactile sensors:<br>
  the force on every taxel in real time, in 3D and as live curves.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-7E5D4A?style=flat-square" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/install-none%2C%20one%20.exe-7E5D4A?style=flat-square" alt="No install, one .exe">
  <a href="https://sentio-pi.com"><img src="https://img.shields.io/badge/sentio--pi.com-F4ECE1?style=flat-square" alt="sentio-pi.com"></a>
</p>

<br>

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/evu-3d-view.jpg" alt="Sentio.PI Studio – Evaluation Unit: the kit in 3D with live force curves">

### Evaluation Unit

Nine force-sensing taxels on the Sentio.PI evaluation kit, shown on a 3D model of the pad (or on a humanoid fingertip
and a gripper) and as live force curves.

<a href="https://github.com/SentioPI/Sentio.PI-Studio/releases/download/evu-v1.7-115/SentioPI.Studio.EVU.1.7-115.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20Download%20for%20Windows-v1.7%20%C2%B7%20build%20115-7E5D4A?style=for-the-badge" alt="Download for Windows, v1.7 build 115"></a>

📄 [User guide (PDF)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/evu-v1.7-115/SentioPI.Studio.EVU.User.Guide.v1.0.pdf)
&nbsp;·&nbsp; 🔌 [USB driver](#usb-drivers)

</td>
<td width="50%" valign="top">

<img src="assets/glove-view.jpg" alt="Sentio.PI Studio – Sensing Glove: both hands with live taxel pads">

### Sensing Glove

45 taxels, nine on every fingertip, on a realistic 3D hand. One glove or a left and a right one at once, with live
curves per finger or per taxel.

<a href="https://github.com/SentioPI/Sentio.PI-Studio/releases/download/glove-v0.1-31/SentioPI.Studio.Glove.0.1-31.exe"><img src="https://img.shields.io/badge/%E2%AC%87%20Download%20for%20Windows-v0.1%20%C2%B7%20build%2031-7E5D4A?style=for-the-badge" alt="Download for Windows, v0.1 build 31"></a>

📄 [User guide (PDF)](https://github.com/SentioPI/Sentio.PI-Studio/releases/download/glove-v0.1-31/SentioPI.Studio.Glove.User.Guide.pdf)
&nbsp;·&nbsp; 🔌 [No driver needed](#usb-drivers)

</td>
</tr>
</table>

## Get started in three steps

1. **Plug in** your evaluation kit or glove.
2. **Download** its app above and **double-click** it. There's nothing to install.
3. The first time, Windows may say *"Windows protected your PC"* because the app isn't code-signed yet.
   Click **More info → Run anyway**.

The app finds your device by itself. With nothing plugged in it opens with demo data and connects as soon as you plug
in. The first start takes a few seconds longer while the app unpacks.

## USB drivers

| | Windows 10 / 11 |
|---|---|
| **Evaluation Unit** | Uses a Silicon Labs CP2102N USB chip. Windows Update usually installs its driver within a minute. If the kit doesn't show up, install the [CP210x Universal Windows Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads): unzip it, right-click `silabser.inf` → **Install**. |
| **Sensing Glove** | **None needed.** The glove is a standard USB serial device and Windows has its driver built in. Plug each glove into its own USB port, or into a powered hub. |

## A closer look

<table>
<tr>
<td width="50%"><img src="assets/evu-gripper.jpg" alt="Evaluation Unit: the sensor on an industrial gripper"><br><sub><b>Evaluation Unit</b> · the same sensor on a gripper</sub></td>
<td width="50%"><img src="assets/glove-pads.jpg" alt="Sensing Glove: 15 × 15 interpolated pads"><br><sub><b>Sensing Glove</b> · up to 15 × 15 pads per fingertip</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/evu-live-graph.jpg" alt="Evaluation Unit: live graph of nine taxels"><br><sub><b>Evaluation Unit</b> · live graph, all nine taxels</sub></td>
<td width="50%"><img src="assets/glove-live-graph.jpg" alt="Sensing Glove: one finger's nine taxels over time"><br><sub><b>Sensing Glove</b> · one finger's nine taxels</sub></td>
</tr>
</table>

## Older versions and support

Every version is in [Releases](../../releases). When you contact us, quote the app version and build from
**Settings → Version**.

**Support:** [sentio-pi.com](https://sentio-pi.com)
