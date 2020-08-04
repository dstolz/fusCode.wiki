## `fus.Plane`
The Plane object is a handle class (don't worry if you don't know what this is exactly) that organizes a single two-dimensional dataset. In the context of fUS, a Plane would contain data acquired from equipment with the ultrasound probe fixed in one physical location. Data recorded from a second physical location after the probe has been moved would be a second, and separate, Plane object. And so on.

### `fus.Plane Properties`

## Dependent
- dataDimsStr
- dim
- dimOrder
- dimSizes
- eventDim
- nDims
- nFrames
- num
- repsDim
- timeDim

### `fus.Plane Methods`
arrange_data_by_event.m
explorer.m
explorer_update.m
expt_design.m
image.m
overlay.m
overlay_update.m
reconstruct.m
remove_outliers.m