# 🗺️ Bibungo Village — Interactive Map

An interactive web map displaying the boundaries and spatial data of **Bibungo Village**, located in **Nzove Cell, Kanyinya Sector, Nyarugenge District, Kigali City, Rwanda**.

Built with [Leaflet.js](https://leafletjs.com/) and [shpjs](https://github.com/calvinmetcalf/shapefile-js) — no backend required, runs entirely in the browser.

---

## 🌍 Live Demo

> 🔗 [View Map](https://yourusername.github.io/your-repo-name/)  
> *(Replace with your actual GitHub Pages URL after publishing)*

---

## 📍 Location

| Level        | Name              |
|--------------|-------------------|
| Village      | Bibungo           |
| Cell         | Nzove             |
| Sector       | Kanyinya          |
| District     | Nyarugenge        |
| City         | Kigali            |
| Country      | Rwanda 🇷🇼        |

---

## ✨ Features

- 🛰️ **Multiple basemaps** — Satellite, OpenStreetMap, and Topographic
- 📂 **Shapefile upload** — load any zipped `.shp` file directly in the browser
- 🖱️ **Feature inspection** — hover over features to view attribute data
- 🔍 **Auto-zoom** — map fits to the loaded shapefile extent automatically
- 📏 **Scale bar** — metric scale control for spatial reference
- 📌 **Reference marker** — pinpoints Bibungo / Nzove location by default

---

## 🚀 Getting Started

### Option 1 — Open locally

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
   ```
2. Open `index.html` directly in your browser — no server needed.

### Option 2 — GitHub Pages (live website)

1. Push the repo to GitHub
2. Go to **Settings → Pages → Source → main branch → Save**
3. Your map will be live at:
   ```
   https://yourusername.github.io/your-repo-name/
   ```

---

## 🗂️ Project Structure

```
your-repo/
├── index.html          # Main map application
├── README.md           # Project documentation
├── LICENSE             # MIT License
├── .gitignore          # Git ignore rules
└── data/
    └── bibungo.zip     # Shapefile data (add your file here)
```

---

## 📦 How to Load Shapefiles

### Manual upload (browser)
1. Open the map in your browser
2. Click **"Load Shapefile (.zip)"** in the top-right
3. Select your zipped shapefile (must contain `.shp`, `.dbf`, `.shx`, `.prj`)
4. The boundaries will render automatically

### Auto-load from repo
Place your shapefile zip in the `data/` folder:
```
data/bibungo.zip
```
The map will load it automatically on page open.

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| [Leaflet.js v1.9.4](https://leafletjs.com/) | Interactive map rendering |
| [shpjs v3.6.3](https://github.com/calvinmetcalf/shapefile-js) | Shapefile parsing in the browser |
| [Esri World Imagery](https://www.arcgis.com/) | Satellite basemap tiles |
| [OpenStreetMap](https://www.openstreetmap.org/) | Street basemap tiles |
| [OpenTopoMap](https://opentopomap.org/) | Topographic basemap tiles |

---

## 📋 Data Sources

- Shapefile data: *[Add your data source here — e.g. RNRA, NISR, or field survey]*
- Coordinate system: *[e.g. WGS 84 / EPSG:4326]*
- Data collected: *[Add date]*

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 📬 Contact

For questions or feedback about this project, please open an [issue](https://github.com/yourusername/your-repo-name/issues) on GitHub.

---

*Made with ❤️ for Bibungo Village, Kigali, Rwanda*
