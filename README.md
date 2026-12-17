# LGA1851 Pin Explorer

Interactive, image-free LGA1851 pin map with:
- Click-to-inspect pads, zoom, rotate, and CPU-bottom/socket-top views.
- Two dropdowns at the top for **Group** and **Subgroup**; selection highlights matching pins and dims the rest.
- DDR0–DDR3, power, display, PCIe, DMI/PCH, and inspection groups.
- AM13/AM14 marked for inspection.
- Source labels without a question mark and **inferred** functions marked with **?**.

Open `index.html` in a browser, or publish through GitHub Pages:

1. In this repository, go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source: Deploy from a branch**.
3. Choose **main**, folder **/(root)**, and click **Save**.
4. After deployment succeeds, the site URL will be [autobot64.github.io/lga1851pinout/](https://autobot64.github.io/lga1851pinout/).

**Accuracy warning:** The geometry currently reconstructs 1,845 selectable pads, not a validated 1,851-contact ballout. Exact electrical functions and inferred PCIe/HDMI/DP regions are **not verified**. This is an inspection aid, not a repair-grade schematic; do not use it to identify live electrical connections or shorted power nets.

Reference sources are the user-provided color pinout image and an Intel LGA1851 mechanical illustration. Intel's Arrow Lake-S datasheet 832586 and its separately embedded ballout spreadsheet are required to verify the complete coordinate-to-signal mapping.
