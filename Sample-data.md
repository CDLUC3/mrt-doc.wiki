Sample data is available to use as you try out the service. In some cases samples such as manifest and erc files may be useful as examples for formatting your own Merritt files. All of the sample files below are available as a zip file from http://merritt.cdlib.org/samples/samples.zip

Sample Files

| Sample type | File name |
|-------------|-----------|
| Single-file objects | [goldenDragon.jpg](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/4blocks.jpg?raw=true) <br/> [tumbleBug.jpg](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/tumbleBug.jpg?raw=true) <br/> [generalDrapery.jpg](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/generalDrapery.jpg?raw=true) |
| Container file objects | [huskyChicken.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/huskyChicken.zip?raw=true) (object has 3 files) <br/> [outdoorStore.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/outdoorStore.zip?raw=true) (object has 8 files) <br/> [souvenirs.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/souvenirs.zip?raw=true) (object has 2 files) <br/> [brain_v1.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v1.zip?raw=true) (object has 4 files) <br/> [brain_v1.tar](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v1.tar?raw=true) (object has 4 files) <br/>  [brain_v1.tar.gz](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v1.tar.gz?raw=true) (object has 4 files) <br/> [brain_v2.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v2.zip?raw=true) (object has 5 files)  <br/> [brain_v2.tar](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v2.tar?raw=true) (object has 5 files) <br/> [brain_v2.tar.gz](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/brain_v2.tar.gz?raw=true) (object has 5 files) <br/> [jazzbears.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/jazzbears.zip?raw=true) (object has 2 files) |
| Object manifests <br/> (pointing to multi-file objects) | [4blocks.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/4blocks.checkm?raw=true) <br/> [bigHunt.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/bigHunt.checkm?raw=true) <br/> [call911.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/call911.checkm?raw=true) |
| Batch manifests | [sampleBatchOfContainers.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/sampleBatchOfContainers.checkm?raw=true) <br/> [sampleBatchOfFiles.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/sampleBatchOfFiles.checkm?raw=true) <br/> [sampleBatchOfManifests.checkm](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/sampleBatchOfManifests.checkm?raw=true) |

## Using the Sample Files to Demonstrate Manifests
The [merrittManifest.xls](https://github.com/CDLUC3/mrt-doc/blob/master/doc/merrittManifest.xls?raw=true) file that contains the macros needed to generate a manifest also contains sample worksheets for objects and each kind of manifest. The objects referenced in those worksheets are all included in the samples.zip file and are posted on Merritt for you to use. (If you run the macro to produce a manifest from the sample worksheets, the sample objects are already posted on a server to add).

## Using the Sample Files to Demonstrate ERC files
The **[jazzbears.zip](https://github.com/CDLUC3/mrt-doc/blob/master/sampleFiles/jazzbears.zip?raw=true)** file contains both a .tif image and a mrt-erc.txt file. The mrt-erc file contains the following metadata:
```
erc:
who: (:unkn) unknown
what: Jazz for the bears
when: 1920-1932
where: 2001697390
```
Submit this object as a container file to see that Merritt extracts the mrt-erc-txt metadata.

## Using the Sample Files to Demonstrate Versioning
The "brain_v1" and "brain_v2" sample files will demonstrate both object versioning and will show you how different kinds of container files can be used to submit content to Merritt. The .tar, .zip and .tar.gz file sets are independent of one another; they each include the same files:
* brain_398.tif
* brain_492.tif
* brain_508.tif
* brain_604.tif

v2 of the tar, gz and zip containers add another file: **brain.tif**

To demonstrate container formats, submit any of the files to see that they are unpacked upon ingest.

To test versioning, be sure to provide a **local identifier**, for version 1, then provide the same local identifier for version 2.



