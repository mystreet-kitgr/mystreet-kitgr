# MyStreet KitGR

114 camera looks for the Ricoh GR III, GR IIIx, and GR IV. They run from the SD card, and you choose them in the camera.

## [Download MyStreet-KitGR.zip](https://github.com/mystreet-kitgr/mystreet-kitgr/raw/main/MyStreet-KitGR.zip)

**Please read first**

- This is not an official product of Ricoh or of any other brand. Use it at your own risk, without warranty.
- It was tried on **one real camera only: a GR IV HDF, firmware 1.21**. On the other models, it was only checked on a computer.
- Ricoh may refuse to repair a camera that runs unofficial software.

## What is inside

- **Youness** (My Street icon): Couleur, B&W, Nuit, Street 1, Street 2
- **Leica**: 14
- **Fujifilm**: 20
- **Ricoh**: 23
- **Hasselblad**: 1
- **Canon**: 4
- **Films** ("Pellicules" icon): 47, with CineStill, Portra, and more

## Cameras

| Camera | Firmware |
| --- | --- |
| GR III, GR III HDF | 2.10 to 2.22 |
| GR IIIx, GR IIIx HDF | 1.60 to 1.72 |
| GR IV, GR IV HDF | 1.11 to 1.21 |
| GR IV Monochrome | 1.00 to 1.11 (black and white looks only) |

The same zip is for all of them. It recognizes your camera. If it does not know your camera or its firmware, it loads nothing.

## Install

1. Put the SD card in your computer.
2. Open the zip and copy everything in it to the SD card. Your photos stay on the card.
3. Put the card back in the camera.
4. Hold **MENU** and switch on the camera. It switches off by itself.
5. Switch on as usual. It is installed.

To find the looks: press the **ADJ** lever, then choose **GRK**.

**GRKit is already on your card?** Before step 2, delete the `SCRIPT` folder only. Step 4 is not needed.

## Why does the camera restart?

The camera cannot hold all the looks at the same time. Some of them load in groups: Fujifilm, Ricoh, Films 1, and Films 2.

At the bottom of an icon's list, choose **"Charger ..."** ("Load ..."). Wait, and do not touch anything: the camera restarts by itself with the new group. If it stays off, switch it on.

## Remove it

Switch off and take the card out: the camera starts as before. To remove it from the card, delete the `SCRIPT` and `GRKIT` folders and the files that you copied from the zip.

## Credits and license

MyStreet KitGR is a modified version of [GRKit](https://github.com/ahonn/grkit) 1.9.0 by Yuexun Jiang and the GRKit contributors. Thank you to them. They do not endorse or support this version, so please do not report its problems to them.

It is licensed under the [GNU Affero General Public License v3.0](LICENSE), as GRKit is. The complete source code, with the build instructions, is in [MyStreet-KitGR-code-source.zip](https://github.com/mystreet-kitgr/mystreet-kitgr/raw/main/MyStreet-KitGR-code-source.zip). You do not need it to use the looks. [LICENSES.md](LICENSES.md) lists the other licenses, such as CC BY-SA 4.0 for the film looks made from spektrafilm.

Some Ricoh looks use color tables read from Ricoh firmware. Ricoh, Leica, Fujifilm, Hasselblad, Canon, Kodak, CineStill, and the other names are trademarks of their owners. They only say which look each filter approximates.
