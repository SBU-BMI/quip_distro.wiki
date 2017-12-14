### For instructions, click here:
### [Writing-Tests-for-the-QuIP-Stack.md](https://github.com/SBU-BMI/quip_distro/wiki/Writing-Tests-for-the-QuIP-Stack)

<br>

<hr>

<br>

**Content below is from commit # :
[5bf8a887bb72b4134fa091e8e8a9dbfb59e7bb46](https://github.com/SBU-BMI/quip_distro/wiki/Writing-tests-QuIP-stack/5bf8a887bb72b4134fa091e8e8a9dbfb59e7bb46)**
<br>
<br>

test the OSD latest version for Camicroscope app and camicro segment curation app:

update /var/www/html/camicroscope/osdCamicroscope_sc.php

 <script src="js/openseadragon/openseadragon-bin-2.3.1/openseadragon.js"></script>
 <script src="js/openseadragon/openseadragon-imaginghelper.min.js"></script>
 <script src="js/openseadragon/openseadragon-scalebar.js"></script>
 <script src="js/openseadragon/openseadragonzoomlevels.js"></script>



 update /var/www/html/camicroscope/osdCamicroscope.php

 <script src="js/openseadragon/openseadragon-bin-2.3.1/openseadragon.js"></script>
 <script src="js/openseadragon/openseadragon-imaginghelper.min.js"></script>
 <script src="js/openseadragon/openseadragon-scalebar.js"></script>
 <script src="js/openseadragon/openseadragonzoomlevels.js"></script>

 

 
 But I find this error from browser:
 openseadragon-imaginghelper.min.js:5 Uncaught TypeError: Cannot read property 'x' of null
    at b.ImagingHelper.c (openseadragon-imaginghelper.min.js:5)
    at Object.handler (openseadragon.js:1238)
    at eventsource.js:162
    at $.Viewer.raiseEvent (eventsource.js:184)
    at checkCompletion (viewer.js:581)
    at Object.options.success (viewer.js:633)
    at processReadyItems (viewer.js:1460)
    at event.options (viewer.js:1472)
    at $.TileSource.success (viewer.js:2268)
    at Object.handler (tilesource.js:135)
AND the small  navigation window at right lower corner does NOT show up!!!	