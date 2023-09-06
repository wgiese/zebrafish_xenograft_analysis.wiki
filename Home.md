# Image data analysis of zebrafish avatars


This repository is related to the manuscript Finotto, Lise, et al. "Single-cell profiling and zebrafish avatars reveal LGALS1 as immunomodulating target in glioblastoma." bioRxiv (2023): 2023-04, https://doi.org/10.1101/2023.04.27.538517.

2D projections of the generated movies of zebrafish avatars can be found in the BioImage Archive:
https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD770

3D imaging data is available upon reasonable request.

A detailed description of the analysis will follow soon.


***

The analysis pipeline contained the following steps:

## 0. [General setup](https://github.com/wgiese/zebrafish_xenograft_analysis/wiki/General-setup)**

## 1. Autofluorescence removal (not part of this repository)**

**2. [Tumor Analysis](https://github.com/wgiese/zebrafish_xenograft_analysis/wiki/Tumor-analysis)**

_2.1 Tumor segmentation_

_2.2 Obtain tumor properties_

**3. Macrophage analysis**

_3.1 2D macrophage segmentation_

_3.2 Find 3D macrophage position from 2D segmentation_

_3.3 Obtain macrophage properties_

**4. Visualisation**

_4.1 Merge tumor and macrophage properties_

_4.2 Plot data using PlotTwist_

_4.3 Correlation matrix_

