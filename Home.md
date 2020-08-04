# Introduction
fusCode uses an object oriented approach to handling functional ultrasound (fUS) data which consists of one or more 2D planes. Really, this object can handle any data that can be described as one or more 2D planes, but the focus has been on fUS applications. 

This software was created using Matlab version 2020a and uses features from the following toolboxes:
- *Required*
    -  Statistics and Machine Learning toolbox: https://www.mathworks.com/products/statistics.html
- *Optional*
    -  Parallel Computing toolbox: https://www.mathworks.com/products/parallel-computing.html

Here are a few resources for more information on object oriented programming in Matlab: 
- [https://www.mathworks.com/help/matlab/object-oriented-design-with-matlab.html](https://www.mathworks.com/help/matlab/object-oriented-design-with-matlab.html)
- [https://www.mathworks.com/company/newsletters/articles/inside-matlab-objects-in-r2008a.html](https://www.mathworks.com/company/newsletters/articles/inside-matlab-objects-in-r2008a.html)
- [https://uglyduckling.nl/blog/software/matlab/demo-how-to-create-objects-using-oop-in-matlab-in-under-10-minutes/](https://uglyduckling.nl/blog/software/matlab/demo-how-to-create-objects-using-oop-in-matlab-in-under-10-minutes/)

---
## Installation
You can grab the latest version of the fusCode toolbox from Github ([https://github.com/dstolz/fusCode](https://github.com/dstolz/fusCode)). There are two ways you can access the code: 1. Using git (recommended) or 2. download files as a zip.

#### 1a. Using git (recommended)
- If you don't already have a git client installed, you will need to get one. Choose one of the following (or the million other options on the web):
    - Basic git client: https://git-scm.com/
    - GitHub desktop is good graphical interface for new users who are uncomfortable with the command line: https://desktop.github.com/
    - SmartGit is a more powerful graphical interface for more advanced users. It is free for non-commercial users: https://www.syntevo.com/smartgit/
- Use your git client to clone the fusCode repository: https://github.com/dstolz/fusCode.git
    - If using the git command line use:
        >`cd c:/path/to/software/`<br>
        >`git clone https://github.com/dstolz/fusCode.git`

#### 1b. Download files as a zip
- This is the easiest option for those unfamiliar with git, but has the drawback of not being able to keep up-to-date with developments and not being able to contribute code to the repository.
- Click here to download the code in a zip file: [https://github.com/dstolz/fusCode/archive/master.zip](https://github.com/dstolz/fusCode/archive/master.zip)

#### 2. Adding to Matlab's path
- Launch Matlab as you normally would.
- 

---
## Basic Scheme
There are two main objects (classes) in the +fus toolbox: `fus.Plane` (aka "Plane") and `fus.Volume` (aka "Volume"). Other objects are included in the fus toolbox, but are mainly utilized by the Plane and Volume objects and will be described later. 


### `fus.Plane`
The Plane object is a handle class (don't worry if you don't know what this is exactly) that organizes a single two-dimensional dataset. In the context of fUS, a Plane would contain data acquired from equipment with the ultrasound probe fixed in one physical location. Data recorded from a second physical location after the probe has been moved would be a second, and separate, Plane object. And so on.



### `fus.Volume`
An instance of the Volume object is designed to be used with an array of Plane objects.