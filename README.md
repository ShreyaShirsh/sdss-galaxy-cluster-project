# Estimating the Dynamical Mass of a Galaxy Cluster using SDSS Data

## Overview
This project focuses on identifying a galaxy cluster and estimating its **dynamical mass** using spectroscopic data from the **Sloan Digital Sky Survey (SDSS)**. The analysis applies observational astronomy 
concepts and data-driven methods to study galaxy cluster dynamics and infer the presence of dark matter.

The project was completed as part of a **Summer School Internship at the India Space Academy**.

## Objectives
- Identify member galaxies of a galaxy cluster using redshift dispersion
- Compute the mean cluster redshift
- Calculate velocity dispersion of cluster galaxies
- Estimate the physical size of the galaxy cluster
- Estimate the **dynamical mass** using the virial theorem
- Compare dynamical mass with luminous mass to study dark matter dominance


## Data Source
- **Sloan Digital Sky Survey (SDSS)**
- Spectroscopic galaxy data (CSV format)
- Key parameters used:
  - Right Ascension (RA)
  - Declination (Dec)
  - Spectroscopic redshift (specz)
  - Apparent magnitudes (u, g, r bands)


## Tools & Technologies
- Python
- NumPy
- Matplotlib
- SciPy
- Pandas
- Jupyter Notebook


## Methodology
1. Loaded and cleaned SDSS spectroscopic data
2. Visualized spatial distribution of galaxies (RA vs Dec)
3. Identified cluster members using redshift dispersion
4. Converted redshift values to radial velocities
5. Calculated velocity dispersion of cluster galaxies
6. Estimated cluster size using angular diameter distance
7. Computed dynamical mass using the virial theorem
8. Estimated luminous mass and compared results

---

## Key Results
- **Number of cluster galaxies:** ~100  
- **Cluster redshift:** ~0.083  
- **Velocity dispersion:** ~690 km/s  
- **Cluster size (radius):** ~0.94 Mpc  
- **Dynamical mass:** ~5.61 × 10¹⁵ solar masses  
- **Luminous mass:** ~1 × 10¹³ solar masses  

The large discrepancy between dynamical and luminous mass strongly indicates the presence of **dark matter**.


## Project Report
  [View Full Project Report (PDF)](https://raw.githubusercontent.com/ShreyaShirsh/sdss-galaxy-cluster-project/main/Report_Estimating%20the%20Dynamical%20Mass%20of%20a%20Galaxy%20Cluster_854040.pdf)


## Author
**Shreya Shirsh**  
B.Tech Information Technology  
Vellore Institute of Technology  

---

## 📚 References
- Sloan Digital Sky Survey (SDSS): https://www.sdss.org  
- Indian Space Academy – Summer School Program
