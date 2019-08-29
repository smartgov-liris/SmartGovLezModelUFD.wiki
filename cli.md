The provided command line interface provides a way to manage model inputs and
outputs.

The [last
build](https://github.com/smartgov-liris/SmartGovLezModel/blob/master/SmartGovLez-MASTER.jar)
can be found at the root of the repository, as `SmartGovLez-MASTER.jar`.

# Launch

The .jar can be run using the following command (make sure you have a JRE 8+
installed on your system) :

`java -jar SmartGovLez-MASTER.jar`

An important option to use is the maximum memory allocated to the JVM. If your
model has relatively heavy inputs (especially because of OSM data), you might
need to increase this memory size, otherwise the JVM will crash with memory
errors.

To to so, add the `-Xmx<size>` option to the Java command, depending on your
system resources. For example, to allow 6GB RAM usage :

`java -Xmx6g -jar SmartGovLez-MASTER.jar`

From now, the command above will be mentionned simply as `smartgov-lez`.

So running `smartgov-lez`, `smartgov-lez -h` or `smartgov-lez --help` will
display an help message about available tasks.

# Tasks

## Roads
```
usage: smartgovlez roads -f <file> [-h] -n <file> -w <file>

Build JSON nodes and ways input file from the specified osm node.
 -f,--osm-file <file>     Input OSM file
 -h,--help                Displays this help message
 -n,--nodes-file <file>   JSON nodes output file
 -w,--ways-file <file>    JSON ways output file

 Process :
- Loads the input .osm file.
- Filters ways to keep required highways.
- Filters tags to keep 'highway', 'name', 'ref', 'oneway' and 'service'
tags.
- Writes the output nodes and ways files to [nodes-file] and [ways-file]
```

The first required task is the `road` tasks. It allows you to build the `nodes`
and `ways` file from a preprocessed .osm file (see the [SmartGovSimulator
documentation](https://github.com/smartgov-liris/SmartGovSimulator/wiki/Osm-Data#preprocess-data)
for details).

more precisely, the following *highways* are kept :
- "motorway"
- "trunk"
- "primary"
- "secondary"
- "tertiary"
- "unclassified"
- "residential"
- "motorway_link"
- "trunk_link"
- "primary_link"
- "secondary_link"
- "tertiary_link"
- "living_street"

In addition, "service" ways are also kept, but only if they have a defined
"service" tag that corresponds to "alley", "parking-aisle" or "driveway".

See the [OSM documentation](https://wiki.openstreetmap.org/wiki/Highways) for
more details about highways.

The generated files might then be used as an input for the following processes.
