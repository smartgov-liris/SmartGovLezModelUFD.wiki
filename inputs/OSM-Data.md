The first base input of the SmartGovLez model is the osm data, that will be
used to compute rounds trajectories and establishments locations.

This input is constituted by two files : a `nodes` file and a `ways` file.
Details about the input formats are available in the [SmartGovSimulator
documentation](https://github.com/smartgov-liris/SmartGovSimulator/wiki/Osm-Data).

The model provides a way to convert a .osm file to those input json files :
check the [roads task
documentation](https://github.com/smartgov-liris/SmartGovLezModel/wiki/The-SmartGovLez-CLI#roads).

Generated files should then be used in the [input configuration
file](Configuration-File).
