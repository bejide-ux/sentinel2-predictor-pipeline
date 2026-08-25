# Sentinel-2 Predictor Pipeline

An API-based Sentinel-2 processing pipeline developed for geospatial
modelling using Google Colab and the Copernicus Data Space Ecosystem.

## Overview

This pipeline provides an alternative to relying exclusively on
Google Earth Engine for Sentinel-2 predictor extraction.

The workflow uses the Copernicus Data Space Processing API to:

- Define a user-supplied Area of Interest (AOI)
- Query Sentinel-2 L2A imagery
- Apply cloud and pixel-level masking
- Generate temporal median composites
- Calculate spectral indices
- Build a multi-band predictor stack
- Process large AOIs using spatial tiles
- Generate GeoTIFF predictor datasets
- Upload outputs to Google Cloud Storage

## Sentinel-2 Predictors

The current predictor stack contains 15 predictors:

### Spectral bands

- B02
- B03
- B04
- B05
- B06
- B07
- B08
- B8A
- B11
- B12

### Spectral indices

- NDVI
- EVI
- NDMI
- NBR
- NDBI

## Processing

The workflow supports configurable:

- AOI
- Date range
- Cloud threshold
- Spatial resolution
- Processing tile size

The pipeline is designed for large-area geospatial modelling and
processes imagery tile-by-tile rather than requiring the complete
study area to be loaded into memory.

## Data Source

Sentinel-2 Level-2A data are accessed through the
Copernicus Data Space Ecosystem Processing API.

## Environment

The workflow was developed and tested in Google Colab using Python.

## Output

Predictor stacks are generated as multi-band GeoTIFF files suitable
for downstream geospatial and machine-learning modelling.

## Status

Development version.
