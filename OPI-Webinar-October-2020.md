This page summarises factoids and discussion that took place in the 'chat' of the Zoom meeting that was the 10th Birthday Celebration of the OPI hosted by Melbourne 2nd October 2020.

## The OPInterface



## The visualFields package

Giovanni M & Ivan: RShiny is easy to get going for displaying results, but getting interactive pages working is a lot trickier. For example updating plots during a test or showing progress bars.

Herman : The documentation and vignettes are great, but R arranges documentation in alphabetical order. It would be great to have a 'cheat cheet' where things were arranged thematically.
> Allison M: It would be great if new users were involved here, as they know best what would help.

Andrew T: Does visualFields allow easy import of HFA data?
> Paul A: Yes, it can handle DICOM from Forum.

> Matthias M: HFA3 in German Speaking countries and Japan has the OPV IOD free of charge, in other countries it is a license.

## Machine specific features

### Octopus 900

Luke C: When testing the far periphery, the projector can physically take a long time to move from one location to another (they could be over 100 degrees apart). 
> Andrew T: While there is no hardware fix for this, it might be possible to alter test logic so that when randomly selecting subsequent locations they are "close".

> Robert H: The Octopus 900 can do: T/B/L/R: 60°/70°/85°/85°. Maybe a bit more, but also limited due to technical reasons. 

### Commodity VR hardware

Ivan M-F & Paul A: we are about to tackle calibration, but have not solved it yet. 
> Ben B: We can help.

## What about imaging?
### Useful tips
 
Giovanni M reports that he has had good results using the R package [RNiftyReg](https://cran.r-project.org/web/packages/RNiftyReg/index.html) for aligning Compass red-free images with the Spectralis infr-red images.

## List of attendees