# Welcome to the Waveform Roughness wiki!
This project is a study into the characteristics of ICESat waveforms and how they relate to physical topography within a single footprint.
Waveform properties we have chosen to study include:
1. Waveform width
2. Waveform standard deviation about the x-axis
3. Waveform standard deviation about the y-axis
4. Maximum waveform return energy
5. Total waveform return energy

All data used in this project is from NSIDC, and is in HDF5 format. Matlab is used to 1) extract the data 2) combine data from the GLAH01 data set with data from the GLAH14 data set 3) Cclculate various waveform properties mentioned above and 4) generate plots / measure correlation between surface slope and these properties.

The ultimate goal is to select one of these properties and / or combine these properties into a definition of single waveform "roughness" that will characterize both the waveform properties and surface topography (i.e. slope).

![ICESat](http://www.csr.utexas.edu/glas/graphics/is_bot200.jpg)