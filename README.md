# Oyo State Land Cover Change

Measuring how farmland, forest and built-up area have changed in a watershed in Oyo State, Nigeria, by classifying Sentinel-2 satellite imagery with a random forest in Google Earth Engine.

## Question

How has land cover in the study area changed over the past several years?

1. How much farmland, forest, built-up area and water existed in each year?
2. Which land cover types grew and which shrank?
3. Where did the largest changes happen, and how might they affect erosion risk?

This project uses the same watershed as the [Oyo State Soil Erosion Risk Map](https://github.com/<your-username>/oyo-erosion-risk-map), so land cover change can be linked to changes in erosion risk.

## Data

| Dataset | Source | What it provides |
| :--- | :--- | :--- |
| Satellite imagery | Sentinel-2 surface reflectance, via Google Earth Engine | 10 m multispectral imagery (available from around 2017) |
| Cloud masking | Cloud Score+, via Google Earth Engine | Per-pixel cloud probability |
| Reference imagery | Google Earth Pro (free) | High-resolution imagery for checking training labels |
| Longer history (optional) | Landsat, via Google Earth Engine | For comparisons before 2017 |

## Methods

- Build cloud-free composites for two years at least five years apart, using the dry season to reduce cloud cover
- Calculate NDVI and other spectral indices
- Draw training samples by hand for each class (farmland, forest, built-up, water, bare land), checked against high-resolution imagery
- Classify each year with a random forest
- Assess accuracy with a confusion matrix on held-out validation samples
- Produce a change matrix showing what each land cover class became

## Project status

📋 Planned. MSc year 1.

- [x] Repository set up
- [ ] Define study area and years
- [ ] Cloud-free composites
- [ ] Training and validation samples
- [ ] Classification for each year
- [ ] Accuracy assessment
- [ ] Change analysis and maps
- [ ] Summary of findings

## Results

To be added as the analysis progresses.

## Repository structure

```
oyo-land-cover-change/
├── gee/                # Google Earth Engine scripts
├── notebooks/          # Python analysis (geemap)
├── training_data/      # Labelled sample points (GeoJSON)
├── figures/            # Maps, confusion matrices, charts
└── README.md
```

## How to run

1. Register for [Google Earth Engine](https://earthengine.google.com/) (free for non-commercial and academic use).
2. Clone the repository and install the dependencies:
   ```bash
   git clone https://github.com/<your-username>/oyo-land-cover-change.git
   cd oyo-land-cover-change
   conda create -n landcover -c conda-forge python geemap geopandas matplotlib jupyter
   conda activate landcover
   ```
3. Authenticate Earth Engine and open the notebooks:
   ```bash
   earthengine authenticate
   jupyter notebook
   ```

## Tools

Google Earth Engine, Python, geemap, scikit-learn, QGIS

## Author

Oladapo Ayodeji, Agricultural and Environmental Engineering graduate, University of Ibadan

## Data acknowledgement

Contains modified Copernicus Sentinel data, processed in Google Earth Engine.
