## 2.1 Translator
TATSSI allows converting to/from all [GDAL supported formats](https://www.gdal.org/formats_list.html). This is mainly an internal module that is used to translate input files into an Cloud Optimised GeoTIFF [COG](https://www.cogeo.org/) which is the default internal TATSSI format. It is possible to use the ```Translator``` module from a Python script, an example is provided on the TATSSI (Translator)[https://github.com/GerardoLopez/TATSSI/blob/master/TATSSI/notebooks/TATSSI_ImportExport.ipynb] Jupyter Notebook.

An example of how to use the module to convert the MOD13A2 EVI SubDataset product into a COG is shown below:

```python
# Import directly the TATSSI translate module
import os
from glob import glob
from TATSSI.input_output.translate import Translate
from TATSSI.input_output.utils import *

# Set data directory
DataDir = "/home/TATSSI/data/MOD13A2.006/"
# Get all HDF files into a list
fnames = os.path.join(DataDir, '*.hdf')
fnames = glob(fnames)
# Sort the list
fnames.sort()

for fname in fnames:
    # Get EVI QA SubDataset (SD) which is index 1
    sds = get_subdatasets(fname)
    vi_qa_sds = sds[1][0]
    
    # Set output file
    directory_name = os.path.dirname(os.path.abspath(fname))
    output_fname = os.path.join(directory_name,
                       os.path.basename(fname)[:-3] + 'EVI.tif')
    
    # Extract to a GeoTiff file
    Translate(vi_qa_sds, output_fname, 'GTiff')
```

# Time Series

All files available at the LP DAAC are available on a file per time step, either daily, 8-day, 16-day or monthly data. This is not the most efficient way to have the data when analyse time series where per-pixel operations for every time-step are required. In order to process time series TATSSI requires specific metadata to set the observation/acquisition time for every time set in the time series. Since all files 

TATSSI can create a time series for this dataset. The default behavior is:

1. For every file in the data directory that matches the product:
  - Will import each band or subdataset to the internal TATSSI format - Cloud Optimized GeoTiff [(COG)](https://www.cogeo.org/)


2. For each QA layer associated to the product:
  - Wil import it to the internal TATSSI format and perform the QA decoding
  
3. For each band or subdataset and associated QA layers
  - Will create [GDAL VRTs](https://www.gdal.org/gdal_vrttut.html) layer stacks

to loop evert each file and each band or subdatasets and create the corresponding time series. The required parameters are the location of the data and the product.