# Introduction
fusCode uses an object oriented approach to handling functional ultrasound (fUS) data which consists of one or more 2D planes. Really, this object can handle any data that can be described as one or more 2D planes, but the focus has been on fUS applications. 

See this website for an introduction to object oriented programming in Matlab: [https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html](https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html)

## Basic Scheme
There are two main objects (classes) in the +fus toolbox: `fus.Plane` (aka "Plane") and `fus.Volume` (aka "Volume"). Other objects are included in the fus toolbox, but are mainly utilized by the Plane and Volume objects and will be described later. 

### `fus.Plane`
The Plane object is a handle class that organizes a single two-dimensional dataset. In the context of fUS, a Plane would contain data acquired from equipment with the ultrasound probe fixed in one physical location. Data recorded from a second physical location after the probe has been moved would be a second, and separate, Plane object. And so on.

### `fus.Volume`
An instance of the Volume object is designed to be used with an array of Plane objects.