Frequently Asked Questions about WindNinja
==============================================

How do I install WindNinja?
---------------------------

Installing WindNinja is very simple.  First, download the installer from [firelab.org](http://www.firelab.org/windninja) and save it to your computer.  Then, double-click on the installer in this saved location.  Follow the installation instructions in the window that opens.  Once installed, use the Start menu to start WindNinja.

Where can documentation about running WindNinja be found?
---------------------------------------------------------

Much of the available documentation is included in the WindNinja installation.  To find this, first install WindNinja.  Next, go to Start->Programs->WindNinja 2.0.0.  Here you will find links to the included documentation, which includes tutorials, elevation file download instructions, wind vector viewing instructions, and example elevation files.

Another place to find WindNinja documentation is on WindNinja's distribution web site:  http://www.firelab.org/windninja

What is the difference between WindNinja and WindWizard?
--------------------------------------------------------

[WindWizard](http://www.firelab.org/project/windwizard) is no longer available, the text below remains for historical reference.

There many differences between the 2 models.  One of the major differences is in the physics simulated.  WindWizard accounts for both conservation of mass and conservation of momentum, while WindNinja only includes conservation of mass.  The effect of not including conservation of momentum in the simulation in WindNinja is mainly that accuracy is reduced on the lee sides of hills/mountains.  WindNinja cannot account for eddies downwind of hills/mountains.  Another difference in physics between the 2 models is that WindNinja includes a diurnal flow contribution, but WindWizard doesn't.  The diurnal flow contribution is most important when the ambient wind is slow.  The differences in physics between the two models also lead to other differences, most notably simulation time.  WindNinja runs typically take 10 seconds to run, while WindWizard runs take 1-2 hours.  Another difference is cost.  WindNinja is free, and WindWizard costs $950 since it is sold by a commercial company.

Is WindNinja faster than WindWizard? How much?
----------------------------------------------
[WindWizard](http://www.firelab.org/project/windwizard) is no longer available, the text below remains for historical reference. 

WindNinja is MUCH faster than WindWizard.  A typical WindWizard run might take 1-2 hours, while a typical WindNinja run should be in the 8-45 second range.

How do I view WindNinja outputs?
--------------------------------

There are several ways to view WindNinja outputs.  Probably the most convenient is to use Google Earth and WindNinja's KMZ output file (*.kmz).  Another way, if you have a FARSITE landscape file (*.lcp), is to use FlamMap with WindNinja's fire behavior output files (*.asc).  Last, you could use a GIS such as ArcView or ArcMap with WindNinja's shape file output files (*.shp, *.shx, *.dbf).  Instructions for plotting wind vectors using ArcView and ArcMap can be found within the help menu of WindNinja.

What elevation file formats does WindNinja accept?
--------------------------------------------------
 
Starting with WindNinja 2.0.0, several common file formats can be used.  They are:
* Arc/Info ASCII Raster (*.asc)
* FARSITE landscape file (*.lcp)
* GeoTiff (*.tif)
* ERDAS IMAGINE (*.img)

WindNinja can now (as of 2.3.x) download dem files for you, and properly project the file.

How do I obtain an elevation file?
----------------------------------

There are many different ways to obtain elevation files for WindNinja. WindNinja can now download a file for you with the best-fit UTM projection.

If you already have an elevation file, it can be used in WindNinja so long as it meets WindNinja's requirements.  See the FAQ question about elevation file requirements.

What happens if I don't have GIS projection information with my elevation file?
-------------------------------------------------------------------------------

### Pre-2.3.0:

Without projection information, you can still use WindNinja but some options will not be available.  Specifically, you won't be able to make Google Earth output files (*.kmz).  Also, if you want to do a diurnal simulation, you will have to manually enter a latitude and longitude for your area (with projection information WindNinja can automatically find the latitude and longitude for you).

### 2.3.0 and after

WindNinja *requires* projection information with your DEM.

What are the requirements for elevation files?
----------------------------------------------

First, the elevation file must be one of the allowable file formats (Arc/Info ASCII Raster (*.asc), FARSITE landscape file (*.lcp), GeoTiff (*.tif), ERDAS IMAGINE (*.img)).  Second, the elevation file must not have any areas without data (NO_DATA values).  See WindNinja Tutorial 1 in the help menu for more information about common reasons for having NO_DATA values and ways to fix these problems.  Third, elevation files must not be too large in extent.  We generally recommend that elevation files should be less than 50x50 km (about 30x30 miles).  Fourth, elevation files must be in units of meters.  This means both the horizontal and vertical units.  Last, if WindNinja 2.3.0 or newer is used, it must be georeferenced in a projected coordinate system.

If I use a coarse (say 90m) DEM, can I simulate a larger area?
--------------------------------------------------------------
 
The DEM resolution is really not so much the issue, it is the computational resolution of the wind simulation.  [WindWizard](http://www.firelab.org/project/windwizard) and WindNinja both resample the DEM to build their internal computational resolution, which is the resolution of the actual wind simulation.  This computational resolution is the limiting factor in simulations when it comes to computational time and computational memory (running out of computer RAM).  The choice of computational resolution should be such that the terrain is adequately resolved for the wind simulation, meaning that the scale of terrain that you want to resolve is resolved.  For example, if you want to resolve all terrain features of a certain size, say hills of horizontal size of around 100 meters, then the computational resolution should probably be at least 10 to 30 meters so that there are several cells on the 100 meter hills.  And so the computational resolution choice is probably really a function of the terrain.  "Smoother" terrains with large average distances between hills/ridges could use larger cell sizes than "rougher" terrain.

Through experience, we've found that 100 to 300 meter computational (mesh) resolutions are usually adequate for most terrains.  In WindWizard and WindNinja this can be obtained by choosing "fine" for mesh resolution and keeping the DEM extent to less than 40-50 km on a side.  In WindNinja, the user can choose "custom" for resolution and manually enter a computational cell size in meters.  Since WindNinja uses significantly less memory than WindWizard, you could play around with a larger DEM (say 100 km by 100 km) and manually set the computational (mesh) resolution.  The limiting factor will be computer RAM, at some point you'll run out (more specifically, you'll probably run into the Windows 32-bit operating system imposed limit of 2 Gb).  On our list of WindNinja upgrades is to build a 64-bit version, which would allow users to simulate very large terrains, over the 2 Gb limit on a computer with a 64-bit operating system.

Have you compared results with different grid resolutions to know if it markedly changes wind behavior?
------------------------------------------------------------------------------------------------------- 

We have.  For an example and discussion, you could look at the images on pages 30-31 of Jason Forthofer's master's thesis available [here](http://www.firelab.org/document/forthofer-thesis).  Note that this terrain is fairly gentle though...  The appropriate grid resolution is dependent on the specific terrain and what winds you want to resolve.
Probably one of the best things to do is to experiment with different computational (mesh) resolutions for your terrain to see how much difference there is (sensitivity).

Is WindNinja accurate along the borders of the modeling domain?
---------------------------------------------------------------
 
As with most numerical models of this type, winds along the border of the modeling domain may have some error.  This is because, in reality, terrain features outside the modeling domain may affect the wind flow inside the domain.  But since these terrain features are not modeled, the simulation results do not reflect them.  There is a simple solution to deal with this problem.  Use an elevation file that is slightly larger than the area you want to model so there is a buffer around your desired area.  We recommend a 10-20% buffer size.

Are there any issues about using the model at fine scales?
----------------------------------------------------------

*Say I'd like to use it to model the wind over a lot of about 100 hectares which has a fairly complex topography - is WindNinja ok to use with (say) 10m grid DEMs?*
 
There shouldn't be any issues, although WindNinja hasn't been tested much at this scale.

Any insights on how well WindNinja captures flow eddies?
--------------------------------------------------------

Because of how WindNinja simulates momentum, it cannot capture eddies (reversed flow) at all.  Instead you will just see very low wind speeds in these areas, but not reversed direction.

How should I cite the model in a publication?
---------------------------------------------
 
The best peer-reviewed reference is:

Forthofer, J.M., Butler, B.W., Wagenbrenner, N.S., 2014. [A comparison of three approaches for simulating fine-scale surface winds in support of wildland fire management. Part I. Model formulation and comparison against measurements] (http://www.fs.fed.us/rm/pubs_other/rmrs_2014_forthofer_j001.pdf). Int. J. Wildland Fire. 23:969-981. 

Additional publications:
---------------------------------------------

Wagenbrenner, N.S., Forthofer, J.M., Lamb, B.K., Shannon, K.S., Butler, B.W., 2016. [Downscaling surface wind predictions from numerical weather prediction models in complex terrain with WindNinja] (http://www.atmos-chem-phys-discuss.net/acp-2015-761/acp-2015-761.pdf). Atmos. Chem. Phys. Discuss., doi:10.5194/acp-2015-761.

Forthofer, J.M., Butler, B.W., McHugh, C.W., Finney, M.A., Bradshaw, L.S., Stratton, R.D., Shannon, K.S., Wagenbrenner, N.S., 2014. [A comparison on three approaches for simulating fine-scale surface winds in support of wildland fire management. Part II. An exploratory study of the effect of simulated winds on fire growth simulations] (https://www.researchgate.net/profile/Natalie_Wagenbrenner/publication/264824467_A_comparison_of_three_approaches_for_simulating_fine-scale_surface_winds_in_support_of_wildland_fire_management._Part_II._An_exploratory_study_of_the_effect_of_simulated_winds_on_fire_growth_simulations/links/53f249070cf2bc0c40e74781.pdf). Int. J. Wildland Fire. 23:982-994.

Forthofer, J.M., Shannon, K.S., Butler, B.W., 2009. [Simulating diurnally driven slope flow winds with WindNinja](https://ams.confex.com/ams/8Fire/techprogram/paper_156275.htm). In: Eighth Symposium on Fire and Forest Meteorology, 13-15 October, Kalispell, MT, 166275.

Forthofer, J.M. and Butler, B.W., 2007. [Differences in Simulated Fire Spread over Askervein Hill using Two Advanced Wind Models and a Traditional Uniform Wind Field] (http://www.fs.fed.us/rm/pubs/rmrs_p046/rmrs_p046_123_127.pdf). In: B.W. Butler and W. Cook (Editors), The Fire Environment - innovation, management, and policy. U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station, Fort Collins, CO.

Forthofer, J.M., 2007. [Modeling wind in complex terrain for use in fire spread prediction] (http://www.firelab.org/document/forthofer-thesis) (thesis). Colorado State University. _Note: In the thesis WindNinja is referred to as the "mass-consistent" model._