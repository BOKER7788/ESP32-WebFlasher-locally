# ESP32 Web Flasher (locally)

A **single-file, fully offline** ESP32 flasher that runs entirely in your browser.
Pick a local `.bin`, connect over Web Serial, and flash. No server, no upload, no build step.

**Languages:** English · [中文](README.zh-CN.md)

**Open the tool:** <https://boker7788.github.io/ESP32-WebFlasher-locally/>

![English UI](preview-en.png)

## Features

- Local `.bin` picker and drag-and-drop
- ESP image header parsing (flash mode / size / frequency), file size and SHA-256
- Automatic flash address: `merged` → `0x0`, `app` → `0x10000`, or enter it manually
- Chip model, MAC and flash-size info after connecting
- Baud-rate selection, optional full-chip erase
- Live progress bar, run log, MD5 verification and clear error messages
- **中文 / EN** language switch in the top-right corner
- Fully offline after loading: no external assets, no API calls, nothing uploaded

## Quick start

1. Open the live page (or download `index.html` and double-click it) in **desktop Chrome / Edge**.
2. Choose your `.bin`:
   - merged full-flash image → `0x0`
   - app-only image → `0x10000`
3. Click **Connect ESP32** and pick the board's serial port.
4. Click **Flash firmware**.

If connection fails: hold **BOOT**, tap **RESET**, release **BOOT**, then click Connect again.

## Browser support

Web Serial is available in **desktop Chrome / Edge**. Firefox, Safari and mobile browsers are not supported; the page shows a warning automatically.

If Chrome blocks serial access on `file://`, run a local server in this folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Notes

- Flashing a merged image writes the region starting at `0x0`, including NVS on many layouts. Back up anything you need first.
- Do not unplug USB or close the page while flashing.
- The flasher is generic and works with any ESP32 `.bin`.
- The MG-OFFICE notes in the page are an example for `MG-OFFICE-AP.FULLFLASH.merged.bin`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Complete flasher (HTML + esptool-js + app, no external assets) |
| `preview-en.png` / `preview-zh.png` | UI screenshots |
| `THIRD_PARTY_NOTICES.txt` | Licenses of bundled libraries |

## License

MIT for this project. The HTML bundles [esptool-js](https://github.com/espressif/esptool-js) (Apache-2.0), [pako](https://github.com/nodeca/pako) (MIT AND Zlib) and [js-md5](https://github.com/emn178/js-md5) (MIT). See `THIRD_PARTY_NOTICES.txt`.
