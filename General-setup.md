The code contains, a derivative of the PlotTwist App (see folder app/), python jupyter notebooks for meta analysis (see folder notebooks/) and python scripts for image segmentation and analysis.

To run the pipeline a local copy of the parameter file, located at /python-scripts/base/parameter.yml), has to be created in /python-scripts/local/parameter.yml.

In particular the local folder structure has to be specified
```
data_folder: "/folder/to/data/"
key_file_path: "/00_Extra/Details_imaging_data_3D.xls"
image_file_path_2D: "/03_Preprocessed_Data/01_2D/"
image_file_path_3D: "/03_Preprocessed_Data/02_3D/"
output_folder: "/folder/to/output/"

[...]

macrophage_input_path_1dpi : "/folder/to/cellpose/segmentations/"
macrophage_input_path_5dpi : "/folder/to/cellpose/segmentations/"

[...]
```