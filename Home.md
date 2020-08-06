## Table of Contents
1. [Introduction](#intro)
1. [Installation](#installation)
1. [Basic Scheme](#basic_scheme)
1. [Examples](#examples)
1. [Brief Note on Object Syntax and Usage](#usage_note)
---
## Introduction<a name="#intro"></a>
fusCode uses an object oriented approach to handling functional ultrasound (fUS) data which consists of one or more 2D planes. Really, this object can handle any data that can be described as one or more 2D planes, but the focus has been on fUS applications. 

This toolbox was designed to decrease code redundancy and increase usability, while providing a common format for manipulating this type of data. The objects are designed to allow for flexibility in the dimensions of the data.

This software was created using Matlab version 2020a and uses features from the following toolboxes:
- *Required*
    -  [Statistics and Machine Learning toolbox](https://www.mathworks.com/products/statistics.html)
    -  [Image Processing toolbox](https://www.mathworks.com/products/image.html)
- *Optional, but useful*
    -  [Parallel Computing toolbox](https://www.mathworks.com/products/parallel-computing.html)

Here are a few resources for more information on object oriented programming in Matlab: 
- https://www.mathworks.com/help/matlab/object-oriented-design-with-matlab.html
- https://www.mathworks.com/company/newsletters/articles/inside-matlab-objects-in-r2008a.html
- https://uglyduckling.nl/blog/software/matlab/demo-how-to-create-objects-using-oop-in-matlab-in-under-10-minutes/

---

## Installation <a name="#installation"></a>
You can grab the latest version of the fusCode toolbox from Github (https://github.com/dstolz/fusCode). There are two ways you can access the code: 1a. Using git (recommended) or 1b. download files as a zip.

#### 1a. Using git (recommended)
- If you don't already have a git client installed, you will need to get one. Choose one of the following (or the million other options on the web):
    - Basic git client: https://git-scm.com/
    - GitHub desktop is good graphical interface for new users who are uncomfortable with the command line: https://desktop.github.com/
    - SmartGit is a more powerful graphical interface for more advanced users. It is free for non-commercial users: https://www.syntevo.com/smartgit/
- Use your git client to clone the fusCode repository: https://github.com/dstolz/fusCode.git
    - If using the git command line use:
    ```cmd
    cd c:/path_to/software/
    git clone https://github.com/dstolz/fusCode.git
    ```

#### 1b. Download files as a zip
- This is the easiest option for those unfamiliar with git, but has the drawback of not being able to keep up-to-date with developments and not being able to contribute code to the repository.
- Click here to download the code in a zip file: [https://github.com/dstolz/fusCode/archive/master.zip](https://github.com/dstolz/fusCode/archive/master.zip)

#### 2. Adding to Matlab's path
- Launch Matlab as you normally would.
- In Matlab's command window or, better yet, in your `startup` script (use: `edit startup`), enter the following:
    ```matlab
    addpath(genpath('C:\path_to\the\toolbox\fusCode\'))
    ```
- You may save the path for future sessions using `savepath`, or just keep it in the `startup` script and the toolbox paths will be set each time you launch Matlab.

#### 3. Make sure everything's working
- Run the following in Matlab's command window:
    ```matlab
    which fus.Volume
    ```
- You should see something like the following printed in response:
    ```matlab
    C:\path\to\the\toolbox\fusCode\obj\+fus\@Volume\Volume.m  % fus.Volume constructor
    ```

---

## Basic Scheme <a name="basic_scheme"></a>
There are two main objects (classes) in the +fus toolbox: `fus.Plane` (aka "Plane") and `fus.Volume` (aka "Volume"). Other objects are included in the fus toolbox, but are mainly utilized by the Plane and Volume objects and will be described later. 

### `fus.Plane`
The Plane object is a handle class (don't worry if you don't know what this is exactly) that organizes a single two-dimensional dataset. In the context of fUS, a Plane would contain data acquired from equipment with the ultrasound probe fixed in one physical location. Data recorded from a second physical location after the probe has been moved would be a second, and separate, Plane object. And so on.

* [View fus.Plane properties and methods, and their descriptions](fus_Plane)

### `fus.Volume`
The Volume object is itself a handle class (again, don't worry) and is designed to be used with an array of Plane objects. You can think of the Volume object as a container for multiple Planes.

---
## Some quick examples <a name="examples"></a>
### <u>Creating a new Volume from data</u>
```matlab
    % This file would contain a variable called 'data' with 6 dimensions
    filename = 'C:\Wherever\my\file\is\stored\My_fUS_Data.mat'    
    load(filename);
    
    % We need to define the data dimensions, 'Y' and 'X' must be the first two dims
    dimData = {'Y','X','Planes','Time','Reps','Events'};

    % Create an new Volume object
    V = fus.Volume(data,dimData);

    % optionally set the Volume's name
    [~,V.Name,~] = fileparts(filename);
```

### <u>View object properties</u>
You can view the new Volume object's properties:
```matlab
> disp(V)

Volume with properties:

  Volume with properties:

           UserData: []
              Plane: [21×1 fus.Plane]
               Name: "My_fUS_Data"
    realworldCoords: [0 0 0]
       spatialTform: [1×1 affine3d]
       spatialUnits: "mm"
    useSpatialTform: 1
             active: [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21]
               nYXP: [63 128 21]
            nPlanes: 21
            nFrames: 18
              nDims: 6
        volDimSizes: [63 128 21 5 10 18]
        volDimOrder: {'Y'  'X'  'Planes'  'Events'  'Reps'  'Time'}
               Time: [0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17]
```
You can view the properties of Planes within the Volume:
```matlab
> disp(V.Plane(1))
  Plane with properties:

                  id: 1
            UserData: []
                Name: 'plane'
                Mask: [1×1 fus.Mask]
               Event: [0×1 fus.Event]
          Structural: [63×128 single]
             bgPlane: [1×1 fus.Plane]
             fgPlane: [1×1 fus.Plane]
     useSpatialTform: 1
                role: 'plane'
       dataThreshold: 1
                  Fs: 1
    dispTransparency: 0
            colormap: [256×3 double]
         spatialDims: [0.1000 0.1000 0.3000]
       spatialCoords: [0 0 0]
        spatialUnits: "mm"
        spatialTform: [1×1 affine2d]
             useMask: 1
         timeDimName: 'Time'
        eventDimName: 'Events'
         repsDimName: 'Reps'
                 dim: [1×1 struct]
                 num: [1×1 struct]
            dimSizes: [63 128 5 10 18]
            dimOrder: {'Y'  'X'  'Events'  'Reps'  'Time'}
               nDims: 5
                Time: [0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17]
             nFrames: 18
            FullName: "Boubenec_Data_Bright_AC - Plane 1"
             timeDim: 5
            eventDim: 3
             repsDim: 4
                Data: [5-D single]
            dataDims: {'Y'  'X'  'Events'  'Reps'  'Time'}
                 Log: [15×1 struct]
                 nYX: [63 128]
      transformState: 0
              Parent: [1×1 fus.Volume]
```

### <u>Volume Montage</u>
Quickly view the overall mean (over all samples) for all Planes within a Volume.
```matlab
>> V.montage
```
![Volume montage example](V_montage.png)


### <u>Batch Process Planes within a Volume</u>
Convenient syntax allows for batch processing of all Planes within a Volume. For example, use the `baseline_correct` function to compute the percent change from a pre-stimulus activity (here 0 to 8 seconds).
```matlab
>> baselineWindow = [0 8]; % seconds
>> V.batch(@baseline_correct,baselineWindow);
```
If you have Matlab's Parallel Computing Toolbox, then you can run batch processing jobs on multiple workers using `batch_parallel`.


### <u>View the Analysis Log</u>
Each Plane has a log that gets updated when data is manipulated, so you know if and when analysis steps were applied.
```matlab
>> V.Plane(1).print_log

plane - Log
 01. Aug.06,2020 11:38:19: Plane created
 02. Aug.06,2020 11:38:19: Data updated [63 128 5 10 18]; dims: Y,X,Events,Reps,Time
 03. Aug.06,2020 11:38:19: ROI mask initialized
 04. Aug.06,2020 11:40:19: Data updated [63 128 5 10 18]; dims: Y,X,Events,Reps,Time
 05. Aug.06,2020 11:40:19: Baseline correction, baselineWindow = [0 8]
```


### <u>Update the Log Yourself</u>
You can also update a Plane's log using `update_log`. 
```matlab
>> V.Plane(1).update_log('Data log updated!')
>> V.Plane(1).print_log

plane - Log
 01. Aug.06,2020 11:38:19: Plane created
 02. Aug.06,2020 11:38:19: Data updated [63 128 5 10 18]; dims: Y,X,Events,Reps,Time
 03. Aug.06,2020 11:38:19: ROI mask initialized
 04. Aug.06,2020 11:40:19: Data updated [63 128 5 10 18]; dims: Y,X,Events,Reps,Time
 05. Aug.06,2020 11:40:19: Baseline correction, baselineWindow = [0 8]
 06. Aug.06,2020 11:49:38: Data log updated!
```
The `update_log` function accepts syntax like `sprintf`:
```matlab
>> V.Plane(1).update_log('Applied function ''%s'' to data %d times','my_function',12)
>> V.Plane(1).print_log(1)

plane - Log
 07. Aug.06,2020 11:52:14: Applied function 'my_function' to data 12 times
```

### <u>Save/Load Volume object</u>
You can of course save and load the object using standard Matlab syntax.
```matlab
>> save(strcat(V.Name,'-Preprocessed.mat'),'V')
```

### <u>Volume Explorer</u>
You can use the data explorer method to visualize all Planes in a Volume and see the underlying average data within a region of interest (ROI). You can move and manipulate the ROI and the time plot will update immediately. The explorer window will also update when the object's underlying data is updated during analysis. Multiple Volumes can be compared by launching an independent explorer for each. Right-click plots for options.
```matlab
>> V.explorer % launches volume data explorer
```
![Volume explorer example](V_explorer_example.png)

### <u>Reshaping Data</u>
Use `reshape_data` to manipulate Plane data into a different shape using dimension labels. Note that this function does not alter the actual data. Use `set_Data` to do that. 

The function can also combine dimensions using an asterisk, `'*'`, joining multiple dimension labels; for example: reshape `'Y'` and `'X'` dimensions into a single dimension with all voxels using `'Y*X'`. Using an empty label, `''`, will combine all unspecified dimensions. Here's an example:
```matlab
>> V.Plane(1).dimOrder

ans =

  1×5 cell array

    {'Y'}    {'X'}    {'Events'}    {'Reps'}    {'Time'}

>> V.Plane(1).dimSizes

ans =

    63   128     5    10    18

>> d = V.Plane(1).reshape_data({'Y*X','','Time'});
>> whos d
  Name         Size                  Bytes  Class     Attributes

  d         8064x50x18            29030400  single              
```
---
## Brief Note on Object Syntax and Usage <a name="#usage_note"></a>
Those familiar with Matlab syntax should be accustomed to calling a function using the following syntax:
```matlab
    data = rand([10, 20, 12]); % random 3D data for example
    s = some_function(data); % run some function on the data
```
Working with objects can use similar syntax (i.e. `some_function(data)`), but can also use a 'dot notation' syntax:
```matlab
    V.some_function % not really a function, but just an example
```

The dot-notation syntax is primarily used in this toolbox to differentiate a class-specific (uses dot-notation) from a general function (dot-notation not allowed).


### *Example*: Visualze the Volume Planes as a montage
```matlab
    figure;
    V.montage
```
---