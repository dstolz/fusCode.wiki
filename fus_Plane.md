## `fus.Plane`
The Plane object is a handle class (don't worry if you don't know what this is exactly) that organizes a single two-dimensional dataset. In the context of fUS, a Plane would contain data acquired from equipment with the ultrasound probe fixed in one physical location. Data recorded from a second physical location after the probe has been moved would be a second, and separate, Plane object. And so on.

## User-Modifiable Properties
- `id`
    - scalar, positive, finite integer (uint16)
    - default = 1
    - Numerical id for each plane. Must be unique when used in a Volume.
- `Name`
    - 1xN character string
    - default = 'plane'
    - Optionally gives a name to the plane
- `Fs`
    - scalar, positive, finite double
    - default = 1
    - Sets the sampling frequency (rate) of the time dimension. Specified in Hz.
- `timeDimName`
    - 1xN character string
    - default = 'Time';
    - Indicate which named dimension contains time.
- `eventDimName`
    - 1xN character string
    - default = 'Time';
    - Indicate which named dimension contains time.
- `repsDimName`
- `Mask`
- `useMask`
- `Event`
- `bgPlane`
- `fgPlane`
- `useSpatialTform`
- `UserData`

## Dependent Properties - computed on return
- `dataDimsStr`
- `dim`
- `dimOrder`
- `dimSizes`
- `eventDim`
- `nDims`
- `nFrames`
- `num`
- `repsDim`
- `timeDim`

## Methods
- `set_Data`
- `reshape_data`
- `permute_data`
_ `ipermute_data`
- `find_dim`
- `reconstruct`
- `explorer`
- `overlay`
- `remove_outliers`
- `detrend`
- `set_Background`
- `set_Foreground`
- `update_log`
- `print_log`
- `addprop`