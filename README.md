# Maker & Seller Reference Datasets (CC BY 4.0)

Twelve clean, verified **CSV & JSON** open reference datasets for **3D printing**, **Gridfinity**, **laser cutting**, **candle making**, **fuse beads (Perler/Hama/Artkal)**, **US marketplace seller fees**, and **2026 US 1099 self-employment taxes**.

- **Web Catalog & Interactive Charts:** [https://solosaas.top/data/](https://solosaas.top/data/)
- **Machine-Readable Catalog (`index.json`):** [`data/index.json`](data/index.json) · [Live JSON](https://solosaas.top/data/index.json)
- **Full LLM / RAG Markdown Digest (`llms-full.txt`):** [`llms-full.txt`](llms-full.txt) · [Live Digest](https://solosaas.top/llms-full.txt)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)

---

## Included Datasets (12 CSV + 12 JSON)

| # | Dataset | Rows | CSV | JSON | Interactive Reference Chart |
|---|---|---:|---|---|---|
| 1 | **3D Printing Filament Temps, Density & Cost (2026)** | 9 | [CSV](data/3d-printing-filament-chart.csv) | [JSON](data/3d-printing-filament-chart.json) | [3D Filament Chart](https://solosaas.top/3d-printing-filament-chart/) |
| 2 | **Gridfinity Dimensions & Tolerances (mm & in)** | 10 | [CSV](data/gridfinity-dimensions.csv) | [JSON](data/gridfinity-dimensions.json) | [Gridfinity Dimensions Chart](https://solosaas.top/gridfinity-dimensions-chart/) |
| 3 | **Brass Heat-Set Insert Hole Sizes (M2–M6 & UNC)** | 11 | [CSV](data/heat-set-insert-sizes.csv) | [JSON](data/heat-set-insert-sizes.json) | [Heat-Set Insert & Nozzle Chart](https://solosaas.top/heat-set-insert-nozzle-chart/) |
| 4 | **3D Printer Nozzle Size & Layer Heights (0.2–1.0 mm)** | 5 | [CSV](data/3d-printer-nozzle-sizes.csv) | [JSON](data/3d-printer-nozzle-sizes.json) | [Heat-Set Insert & Nozzle Chart](https://solosaas.top/heat-set-insert-nozzle-chart/) |
| 5 | **Laser Cutter Settings & Kerf (CO2 & Diode)** | 8 | [CSV](data/laser-cutter-settings-kerf.csv) | [JSON](data/laser-cutter-settings-kerf.json) | [Laser Settings & Kerf Chart](https://solosaas.top/laser-cutter-settings-chart/) |
| 6 | **Plywood & Acrylic Nominal vs Actual Thickness** | 12 | [CSV](data/plywood-acrylic-thickness.csv) | [JSON](data/plywood-acrylic-thickness.json) | [Plywood & Acrylic Thickness Chart](https://solosaas.top/plywood-acrylic-thickness-chart/) |
| 7 | **Candle Wick Size by Container Diameter (2026)** | 7 | [CSV](data/candle-wax-wick-chart.csv) | [JSON](data/candle-wax-wick-chart.json) | [Candle Wick & Wax Chart](https://solosaas.top/candle-wick-size-chart/) |
| 8 | **Candle Wax Melt Point, Pour Temp & Max FO%** | 4 | [CSV](data/candle-wax-properties.csv) | [JSON](data/candle-wax-properties.json) | [Candle Wick & Wax Chart](https://solosaas.top/candle-wick-size-chart/) |
| 9 | **5 mm Fuse Bead Pegboard Dimensions** | 7 | [CSV](data/fuse-bead-pegboard-sizes.csv) | [JSON](data/fuse-bead-pegboard-sizes.json) | [Fuse Bead Color & Pegboard Chart](https://solosaas.top/perler-bead-color-pegboard-chart/) |
| 10 | **Generic 48-Color Fuse Bead Hex & RGB Palette** | 48 | [CSV](data/fuse-bead-48-palette.csv) | [JSON](data/fuse-bead-48-palette.json) | [Fuse Bead Color & Pegboard Chart](https://solosaas.top/perler-bead-color-pegboard-chart/) |
| 11 | **US Marketplace Seller Fees Comparison (2026)** | 8 | [CSV](data/marketplace-seller-fees-2026.csv) | [JSON](data/marketplace-seller-fees-2026.json) | [Marketplace Seller Fees Guide](https://solosaas.top/marketplace-seller-fees/) |
| 12 | **2026 US 1099 Self-Employment Tax Table** | 8 | [CSV](data/us-self-employment-tax-2026.csv) | [JSON](data/us-self-employment-tax-2026.json) | [2026 1099 Tax Rate Table](https://solosaas.top/self-employment-tax-rates-2026/) |

---

## Free Client-Side Tools Built on These Specs

All tools run 100% locally in your browser with no sign-up or uploads:

- **3D Printing:**
  - [Gridfinity Bin & Baseplate STL Generator](https://solosaas.top/gridfinity-bin-generator/) (no OpenSCAD required)
  - [Photo to Lithophane STL Generator (Flat & Curved)](https://solosaas.top/lithophane-stl-generator/)
  - [Wi-Fi & URL QR Code STL Generator (Single + Split AMS)](https://solosaas.top/wifi-qr-code-stl-generator/)
  - [Cookie Cutter STL Generator](https://solosaas.top/cookie-cutter-stl-generator/)
  - [Custom Name Keychain STL Generator](https://solosaas.top/name-keychain-stl-generator/)
  - [3D Printing Cost & Filament Calculator (STL + Etsy Profit)](https://solosaas.top/3d-printing-cost-calculator/)
- **Laser Cutting:**
  - [Laser Cut Box Generator (SVG & DXF, Kerf + Sliding Lid + Dividers)](https://solosaas.top/laser-cut-box-generator/)
- **Candle Making & Crafts:**
  - [Candle Cost & Fragrance Load Calculator](https://solosaas.top/candle-cost-calculator/)
  - [Perler & Fuse Bead Pattern Generator](https://solosaas.top/perler-bead-pattern-generator/)
- **Solo Sellers & Freelancers:**
  - [eBay](https://solosaas.top/ebay-fee-calculator/) · [Etsy](https://solosaas.top/etsy-fee-calculator/) · [Poshmark](https://solosaas.top/poshmark-fee-calculator/) · [Mercari](https://solosaas.top/mercari-fee-calculator/) · [Depop](https://solosaas.top/depop-fee-calculator/) · [Whatnot](https://solosaas.top/whatnot-fee-calculator/) Fee Calculators
  - [2026 1099 Self-Employment Tax Calculator](https://solosaas.top/self-employment-tax-calculator/)

---

## Quick Usage (Python / Node / curl)

```bash
# Fetch the full JSON catalog directly
curl -s https://solosaas.top/data/index.json | jq '.datasets[].id'

# Or fetch any CSV directly from GitHub raw or solosaas.top
curl -s https://solosaas.top/data/3d-printing-filament-chart.csv
```

## Citation & License

All datasets are published under **CC BY 4.0**. If you use them in a project, blog post, spreadsheet, or AI pipeline, please attribute:

> SideLedger Tools (2026). *Open Maker & Seller Reference Datasets*. https://solosaas.top/data/
