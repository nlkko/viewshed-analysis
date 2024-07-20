# Viewshed Analysis with Ridge Detection and Visualization on Digital Elevation Models

Master's thesis in Computer Science

## Abstract

Viewshed analysis is a computationally intensive geospatial operation used to determine visible
terrain from a given observer point. This master's thesis investigates and compares three
foundational viewshed algorithms: R2, R3, and Reference Planes. To explore potential computational
optimizations, we extract topographical ridge structures from digital elevation models using the
steepest ascent method and integrate this spatial data into the R2 and R3 frameworks. Furthermore, a
dedicated prototype application is developed to render and visually inspect the resulting viewshed
outputs. The proposed algorithmic modifications are evaluated against baseline implementations to
assess their impact on computational performance and execution efficiency.

## Results

<br><br>
<p align="center" width="100%">
    <img width="70%" src="/report/visualization.png"> </br>
    Visualization of a viewshed analysis using the R3 Algorithm.
</p>

<br><br>

The resulting viewshed at 63.4162 degrees latitude, 10.3982 degrees longitude.

<table style="width: 100%; border-collapse: separate; border-spacing: 20px;">
    <tr>
        <td style="width: 30%; text-align: center;">
            <figure>
                <img src="/report/r2.png"
                    style="width: 100%; height: auto;"
                    alt="Brezovica">
                <figcaption>R2 Algorithm</figcaption>
            </figure>
        </td>
        <td style="width: 30%; text-align: center;">
            <figure>
                <img src="/report/r3.png"
                    style="width: 100%; height: auto;"
                    alt="Brezovica">
                <figcaption>R3 Algorithm</figcaption>
            </figure>
        </td>
        <td style="width: 30%; text-align: center;">
            <figure>
                <img src="/report/ref_planes.png"
                    style="width: 100%; height: auto;"
                    alt="Brezovica">
                <figcaption>Reference Planes Algorithm</figcaption>
            </figure>
        </td>
    </tr>
</table>

# Installation

Install dependencies: <br />
```conda install -f environment.yml```

Optional dependency installation for Anaconda environment: <br />
```conda install -c conda-forge geopandas``` <br />
```conda install -c conda-forge rasterio --freeze-installed``` <br />

Controls for inspection tool in Panda3D: <br />
https://docs.panda3d.org/1.10/python/debugging/inspection-tools/enhanced-mouse-navigation
