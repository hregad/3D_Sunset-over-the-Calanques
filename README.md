# Sunset over the Calanques

A lightweight 3D web viewer that recreates an autumn sunset over the Calanques of Marseille (France), built with accessible geospatial data.

![Sunset over the Calanques — 3D view](preview.webp)

## Demo / Run locally

This is a static project (no build step). Because the viewer fetches local assets (`.npy`, textures, JSON), serve it over HTTP (not `file://`):

```bash
# from the project folder
python -m http.server 8000
# then open http://localhost:8000/
```

You can also host it on any static host (GitHub Pages, Netlify, Cloudflare Pages, etc.).

Optional: `?data=<url>` sets a custom data prefix (default: `./assets/`).

## Project structure

```text
.
├── index.html      # self-contained 3D viewer (Three.js + SunCalc via CDN)
├── preview.webp    # preview image
├── assets/
│   ├── dem.npy           # elevation grid (Copernicus GLO-30)
│   ├── meta.json         # scene metadata
│   ├── satellite_hq.jpg  # satellite imagery drape
│   ├── shore_dist.png    # shoreline distance mask
│   ├── shore_mask.png    # shoreline mask
│   └── waternormals.jpg  # water normal map
├── README.md
└── LICENSE
```

## Data sources & credits

- **Elevation**: [Copernicus GLO-30 DEM](https://dataspace.copernicus.eu/explore-data/data-collections/copernicus-contributing-missions/collections-description/COP-DEM) (ESA / Copernicus). See Copernicus terms of use.
- **Imagery**: [Esri World Imagery](https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer). See Esri terms of use.
- **Sun position**: [SunCalc](https://github.com/mourner/suncalc) (BSD-2-Clause).
- **3D rendering**: [Three.js](https://threejs.org/) (MIT).

The source datasets remain under their respective licences/terms.

## Author

**Hugo Regad** (Strasbourg, France)  
- Website: https://hugoregad.com  
- GitHub: https://github.com/hregad

Please credit the author when reusing or adapting this work.

## Licence

This project is released under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE).

Third-party data and libraries remain under their own licences/terms (Copernicus/ESA, Esri, Three.js MIT, SunCalc BSD-2-Clause).
