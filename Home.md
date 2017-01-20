# LCC Modules for CellProfiler
Volker Hilsenstein

EMBL Advanced Light Microscopy Facility

Heidelberg, Germany

## Outline: 
* [Background: Creating an online feedback loop between image analysis and confocal microscopes](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#background-creating-an-online-feedback-loop-between-image-analysis-and-confocal-microscopes)
* [Application scenarios](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#application-scenarios) 
* [Getting Started](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#getting-started)
* [Module Overview](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#module-overview)
* [Step-by-Step Tutorial](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#step-by-step-tutorial)
* [Automating the image analysis](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#automating-the-image-analysis)

## Background: Creating an online feedback loop between image analysis and confocal microscopes

The LCC modules for Cellprofiler enable you to create an online feedback loop between a Leica microscope running [HCS-A software](http://www.leica-microsystems.com/products/confocal-microscopes/details/product/leica-hcs-a-2/) (we will call this Matrix Screener and/or CAM server in the remainder of this document) and the batch image analysis package [CellProfiler](http://cellprofiler.org/).

Creating such a feedback loop between microscope and image analysis can be useful if one wants to trigger complex and/or time-consuming confocal image acquisition protocols in response to detecting certain events (e.g. presence of certain phenotypes or cells of interest) in images captured with less complex acquisition patterns.

You can find an overview of this feedback loop concept with selected examples in the book chapter
C.Tischer, V.Hilsenstein, K.Hanson, R.Pepperkok, _Adaptive Fluorescence Microscopy by Online Feedback Image Analysis_, in _Quantitative Imaging in Cell Biology_, Methods Cell Biol. 2014;123:489-503. doi: 10.1016/B978-0-12-420138-5.00026-4. 
[Full text link - will only work if you have a subscription to Elsevier](http://www.sciencedirect.com/science/article/pii/B9780124201385000264).

Note that the modules have undergone some minor changes since the book chapter was written, in particular the naming is slightly different and the connection settings that were previously included in both modules have been moved to a separate, third module.

## Application scenarios

Most application scenarios at our facility can more or less be summarized as finding a rare (either in time or space) event and launching a complex acquisition pattern.
Here are some examples.

* Finding samples that are sparsely distributed on a coverslip and image them at high magnification. If you don't need oil immersion you can scan the coverslip with a low magnification objective e.g. (5x or 10x) or low confocal zoom, segment the overview images to find the objects of interest and launch a different job with higher confocal zoom setting or a higher magnification objective to capture a Z-stack with multiple channels. 
* Run a multi-position time lapse experiment, e.g. capture images of live cells expressing a nuclear marker every 5 minutes. Using an image analysis pipeline that can recognise cells entering mitosis, start a high-resolution time-lapse acquisition to follow individual cells through mitosis. 
* Scan a mixed population sample for certain phenotype in order to selectively photo-manipulate (e.g. FRAP or photoconvert) cells of this phenotype. 

## Getting Started

### Requirements

**Microscope:** You will need a Leica microscope that is capable of running the Leica Matrix Screener software/CAM server. You will also have to have the Matrix Screener software with CAM server installed. There are several different microsope hardware platforms and several versions/subversions of the Matrix Screener software, each with slightly different functionality. At the EMBL Advanced Light Microscopy Facility we have successfully used our modules on Leica SP5 and Leica SP8 confocal microscopes. However, be aware that your configuration may differ and things may not work. 
In particular, we have seen some missing functions on older versions of the Matrix Screener software. Even if some functions are missing it is often possible to find a workaround.

**Software:** A computer running CellProfiler version 2.0.11710. You can download this from the CellProfiler website for your operating system under the download/previous versions section [of the download page](http://cellprofiler.org/previousReleases.shtml). Note that the LCC modules are currently not compatible with the newer 2.1.x versions of Cellprofiler. We have tested our modules on Windows and Mac OS X but they should also run on Linux. You can run CellProfiler on the same computer that is also running the Leica software but we recommend using a separate computer.

**Network:** If you do run CellProfiler on a separate computer you need to make sure that it is on the same network as the computer running the Leica software and that there is a shared folder for storing the images. This shared folder must be accessible from both machines.

**Image analysis know-how:** You need some basic familiarity with using CellProfiler for image analysis, in particular you should know how to create a simple pipeline. Don't worry - this is easy and you can find plenty of  documentation on the CellProfiler website.

**Matrix Screener know-how:** You should have a basic familiarity with Leica Matrix Screener, in particular you should know how to set up a scan pattern and how to set up confocal scan/acquisition jobs. We will provide many details on how to use Matrix Screener in the remainder of this tutorial, but we can't provide the replacement for the missing Matrix Screener manual.

### Download and Install

**Make sure that under branches you select the branch _master_ before downloading**

* You can find the latest version of the LCC modules [on github in repository MatrixScreenerCellprofiler](https://github.com/VolkerH/MatrixScreenerCellprofiler). If you know how to use git you can clone the repository, otherwise look for the "Download ZIP" button (at the time of this writing the download button can be found on the right hand side of the page).
* copy all the `.py` files from the archive into a folder, e.g. named LCCModules
* start CellProfiler 2.0.11710
* in CellProfiler under "File -> Preferences" find the setting "CellProfiler plugins directory" and point it to the folder with your LCC module `.py` files, e.g. "LCCModules" as in the example above.
* quit CellProfiler and restart. When you add new modules to a pipeline you should see a new module category `MicroscopeAutomation` in the module palette.

## Module overview

**LCConnect**
The LCConnect module is used to set the essential connection parameters. It is invoked at the start and the end of an analysis run and establishes the connection to the CAM server. For a feedback microscopy experiment you must include exactly one instance of this module in your pipeline. Typically you would put it at the beginning of the pipeline.
![LCC Module Screenshot](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/ConnectModule.png)

Options:

`IP Adress:` Specify the IP address of the computer running Matrix Screener/CAM Server. If you're runnning CellProfiler on the same machine as Matrix Screener you can specify the loopback device ('127.0.0.1').

`Path to images:` Set the path of the Matrix Screener export folder here (this will often be a network share). Make sure that you specify the folder path under which this folder is accessible on the machine running CellProfiler.

`Leica /sys value:` New option (not shown in screenshot above) to set the /sys ID used in some matrix screener commands. This was previously hardcoded to be 0, as 0 is the correct ID for the majority of microscopes. However, on some recent microscope installations (SP8 STED) I have noticed that this value needs to be set to 1. So if communication doesn't work reliably, try using a value of one here"

**LCCwaitForImage** This module will await notifications from the Matrix Screener CAM server. When a new image with the specified job number has been captured by the microscope, the module will try to read the image. The path that it looks for the image is relative to the shared folder path in the the LCCconnect module. This module can only be present once in each pipeline.
![waitForImage screenshot](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/WaitForImageModule.png)

The `LCCwaitForImage` module has the following options:

`Job number:` In this field, you need to specify the job number of the prescan imaging job. This is important as we want to ignore autofocus or drift compensation images. If you specify -1 here, the module will try to guess the the job number by taking the number of the first image of which it receives a notification. However, if your first job is a drift compensation job, the guess will be wrong. 

`Flush pending messages:`  This will flush any pending communication between CellProfiler and the CAM server. It is recommended that you enable this option.

`Number of images:` Normally, CellProfiler runs offline in batch mode. In batch mode CellProfiler populates a list of images based on the file name pattern specified by the user in preparation for an analysis run. For our use case of providing online feedback to the microscope, we often won't know in advance how many images are to be analysed. Nevertheless, we need to prepare a dummy batch list for CellProfiler. This parameter specifies how many image sets are added to this dummy list. Unless you know exactly how many prescan images to analyse, we recommed to specify a large number here - such that CellProfiler effectively runs in a loop until you stop the processing manually.

`Channel Number:` Select the channel number of the image you want to read. This is useful if you have multichannel acquisitions and/or sequential imaging jobs.

`Output Image Name:` provide the name with which CellProfiler can identify the image in the downstream pipeline modules.

`Z-Stack handling:` this option allows for reading Z-stacks as projections. The projection is created on the fly and only the projection image is passed to the downstream pipeline while the individual slices are discarded.

`Read additional channel:` you can tick this box to reveal options for reading additional input channels.

**LCCimageObject** The LCCimageObject module sends the coordinates of objects identified with the Cellprofiler pipeline to the microscope and invokes an acquisition job/pattern on the microscope for each of these objects.
You can add several LCCimageObject module instances to a pipeline, allowing you to invoke separate imaging jobs for different object classes.
![LCCimageObject screenshot average](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/ImageObjectModule.png)

`Input object name:`  Specify the name of the CellProfiler object set. The centre coordinates of each object in the set are added to the CAM list.

`Name of CAM job:` Specify the name of the acquisition job or pattern (as defined in the Leica software) that should be triggered for the objects in question.
In many cases, setting these two options is all that is required. For more complicated cases, check the `Advanced Options` box and the GUI will reveal additional options:

![LCC imageObject screenshot with advanced options](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/Image_object_module_advanced.png)


`send StopWaitingForCAM command:` There are three options, you can 
* send the "stopwait" command, 
* not send the "stopwait" command, or
* send the "stopwait" command after all images have been analysed (postrun).

Matrix Screener provides a special job called "WaitForCAM" that can be added to a job pattern. This "WaitForCAM" job will halt the matrix scan until notified by a "stopwait" command.  This feature can be used to synchronize the acquisition of the prescan with the image analysis. In other words, with "WaitForCAM" job we can make sure that the low-resolution scan doesn't run faster than CellProfiler can't keep up with. Typically you would choose the option to send the stopwait command. However, if you have several `LCCimageObject` modules in the same pipeline you probably want to send the stopwait command only in the last `LCCimageObject` module of the pipeline. The third option is to support a special use case where the images are processed offline. This use case is currently not documented.

`send startcamjob command:` Sending the startcamjob command will trigger the execution of the jobs in the CAM list. The three different options correspond to the same use cases documented above for the `send StopWaitingForCAM command`.   

`delete existing CAM list:` Choose whether to send a command that will delete all entries from the CAM list before populating it with new entries. In most cases you will want to have this ticked to avoid re-imaging objects that have already been detected during a previous imaging cycle. However, if you use multiple `LCCimageObject` modules in a single pipeline you typically only want this ticked in the first `LCCimageObject` module of the pipeline.

`maximum number of objects:` The `LCCimageObject` module can keep track of how many CAM jobs for a particular object set have been triggered in a specific well. By entering a number in this field, you can set an upper limit on the number of objects per well for which an acquisition routine is called. This feature can be used to speed up the imaging for screening projects where a given number of objects will be sufficient to obtain significant statistics for a particular treatment. A value of -1 indicates that there is no limit.

`pixel offset:` you can specify a fixed pixel offset for both the X and Y coordinates. This is useful for correcting small displacements when invoking acquisition jobs that use a different objective. 

`invert and swap options:` sometimes the stage coordinates are in opposite directions of the image coordinates, or the axes are swapped around. Here, you can both flip any of the axes or swap x,y coordinates to correct for this.

`which measurement ...:` It is recommended to leave this at the default value. This feature is still experimental and relies on additional modules which are not yet documented.


## Step-by-Step Tutorial

The following sections should guide you through the steps to set up a simple experiment that pre-scans a sample by acquiring low-resoultion images at positions on a regular grid throughout the sample.
Note that the screenshots are taken on a Leica SP5 runnning version TODO of LASAF and Matrix Screener. The GUI on newer versions of Matrix Screener (such as the versions for the SP8) looks different and you may have to search for the options in different tabs, but the same concepts apply. 

### Overview
* [Starting Matrix Screener and launching auto-export]( https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#starting-matrix-screener-and-launching-auto-export)
* [Setting up a spatial layout](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#setting-up-a-spatial-layout)
* [Activate CAM server](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#activate-cam-server)
* [Setting up AF, Prescan job, and Hires Pattern](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#setting-up-af-prescan-job-and-hires-pattern)
* [Assigning jobs, creating a focus map, setting drift compensation points](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#assigning-jobs-creating-a-focus-map-setting-drift-compensation-points)
* [Figuring out the job number](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#figuring-out-the-job-number)
* [Setting up a CellProfiler pipeline](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#setting-up-a-cellprofiler-pipeline)
* [Starting an experiment](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#starting-an-experiment)
* [Troubleshooting](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#troubleshooting)


### Starting Matrix Screener and launching auto-export

* If you're using a separate machine to run CellProfiler, map the network drive on which you want to store the images for this experiment.
* Start LASAF. 
* In "Configuration" turn on the lasers that you need for your experiment. Do this before starting Matrix Screener, as it is not possible to turn lasers on in Matrix Screener. 
* Start Matrix screener. 
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/start_matrix_screener.png)
* Click on the spanner/wrench icon in the top right corner. This should open a settings panel where you can enable the data exporter and set the media path. Set the path to a folder on your mapped network drive and enable the data exporter. The data exporter is a process that runs in the background. As soon as an image is captured the data exporter will copy it from its temporary location to the media path. You can also enable an auto-delete feature that will erase files from the temporary location once they have been exported successfully. 
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/816ec6d18a10161160bb0f0c9527bd3ccfa4b275/doc/images/matrix_settings.PNG)
* Exit the configuration dialog by clicking on the matrix icon in the top right corner.

### Setting up a spatial layout

* Depending on your assay format, choose from one of the pre-defined application templates. A simple regular grid pattern is useful for scanning coverslip of slides, the multiple rectangular grids pattern is useful for multi-well plates. If you have a more complicated layout, choose one of the other pattern types.
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/select_app_crop.png)
* Once you have selected the type of Matrix Screener application most suited to your experiment, you can set up your template by clicking on "Setup Template" from the lower tab register.
Typically you will have to set the number and spacing of fields in x and y directions and additionally the number and spacing of wells for the "multiple regular grids" pattern. Centre the top left corner of your sample over the objective and press "Learn Start Coordinate". In the screenshot below these settings are shown on the top right. Note that the "Field Gap (pixel)" and "Field Diameter (pixel)" settings only affect the representation in the GUI and not the physical layout of the pattern.  
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/setup_template_crop.png)
There are also pre-defined templates for various plates/slides from different manufacturers but setting up your own template based on the actual dimensions allows for greater flexibility.  


### Activate CAM Server

Activate the CAM server within Matrix screener by ticking the CAM box in the following dialog of the "Setup Experiment" tab register:
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/checkboxCAM.png)


### Setting up AF, Prescan job, and Hires Pattern

**AF Job**:
* Click on "Setup Jobs" from the tab register at the bottom. 
* By default you should see an "AF Job" and another job. The pre-defined "AF Job" has special significance for synchronising Z-positions and therefore should not be deleted. Set the AF Job parameters (scanner speed, resolution, zoom, laser power, PMT voltage, spectral sliders and Z-search range) such that they work for your sample. In many cases a  small image, e.g. 64x64 pixels, will be completely sufficient for auto focus.
* With the AF Job selected move the stage to a position where you can see your sample. Focus the sample.
* Select "Setup Experiment" from the tab register at the bottom.
* Press the "Set all Z to zero" button and then right-click on an empty area and select "Synchronize all Z positions of all jobs" from the context menu. 

Every time you need to manually adjust focus, it is recommended to follow the last three steps of the sequence above. The reason is that each job in Matrix Screener stores its own, separate Z drive position. To avoid having to manually synchronise the Z-position of all jobs individually, you can use the "Synchronize all Z position ..." function. This function uses the preexisting "AF Job" as a reference for the Z position. Therefore, it is important to perform any focus adjustments with the AF Job selected. If you delete the "AF Job" and replace it with a different job with AF functionality you lose your ability to synchronise the Z-drives. In that case it is best to start setting up the jobs again from scratch. Newer Matrix Screener versions appear to allow specifying the job that is used as a Z reference.

**Prescan pattern:** The next step is to set up a prescan pattern. For this, select the "Setup Jobs" from the tab register. Click on "Add" and select "New Pattern".
![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/Insert_Add.png)

Now you should see a new empty pattern in the list of jobs as well as a new register tab next to the "collective pattern". Rename the pattern, you may want to assign a name such as "prescan". Select the prescan pattern from the register tab. Click on "Add" and select "New Sequential Job". The sequential imaging job should show up in your prescan pattern. Adjust the imaging parameters as required for your application. Click on "Add" and select "New Wait for CAM job" ("Wait for external command" on some newer systems). This "Wait for CAM" job will display a dialog box and wait until it receives a notification from the LCCimageObject Cellprofiler module or you click on the dialog box. 

Unfortunately, the "Wait for CAM job" option is not available on all versions of Matrix Screener. If your microscope can't be upgraded to a newer version of Matrix Screener, a possible workaround is to select the option "Add" -> "New Pause" and set the pause length to a time that is slightly longer than your CellProfiler image analysis pipeline requires to find the objects of interest.

**Hires Pattern:** Finally, you will have to set up one or more imaging jobs or patterns that are to be launched for the objects of interest.
For simplicity we call these  "Hires" jobs  as the common application scenario is to image objects of interest with higher resolution (in X,Y,Z, nr of channels etc.). However, you can also create jobs for tasks such as bleaching, photoconverting or FRAPing your sample.

From the collecting pattern, press "Add" and select "New Pattern". Give the new Pattern a meaningful name. 
Within the pattern, add one or several jobs for acquiring your sample. If your hires acquisition procedure can be placed in a single job you don't need to create a pattern. However, having the job in a pattern allows for greater flexibility later. For example you may want to insert a custom focus job that will focus on the part of the sample that you're zooming in on.
You can apply several hires pattern and call different patterns for different kinds of objects (assuming your image analysis pipeline can discriminate between the different kinds).

Once you have set up your prescan and hires patterns, select the AF Job, ensure the sample is in focus and then re-apply the "Set Z to zero" and "Synchronize all z positions ..." steps outlined above. This should ensure that there is no focus offset between your different jobs/patterns.

Once you have set up all jobs, it is a good idea to save your work. Select the "Setup Experiment" pattern and click on the floppy disk symbol. 

![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/load_save.png)

If you want to read your settings again, click on the folder symbol. 
Be aware that there are also "Load/Save"-icons in the "Setup Jobs" tab, but those will only save individual acquisition job settings but not the other acquisition jobs or the scan layout.

### Assigning jobs, creating a focus map, setting drift compensation points

**Assign jobs:** It is possible to assign different jobs to each field of the spatial layout previously created with "Setup Template". In most cases we want to assign the same prescan job to all fields.
For this select the "Setup Experiment Tab". Click-drag across the scanfields to highlight them with a rectangular lasso. Then click on the "prescan" pattern listed on the right and click on "Assign Scan Job". Note that autofocus jobs won't show up in the list of jobs that you can assign.

**Creating a focus map:**
Matrix Screener can create a so-called focus map by running the "AF Job" at several positions of the scan pattern.
It records the different focus Z positions at a number of positions (the exact positions can be configured) and interpolates the results for the remaining positions. The idea is to capture the topology of samples that are not flat or are not mounted perfectly level in the stage insert. You can start the focus scan by pressing on the matrix symbol to the left of the start button.

![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/startfocus_scan.png)

Once the focus map has been created, the Z-positions during the actual scan will be relative to the focus map at each position.

**Drift compensation points:** If the stage Z drive drifts during the acquisition, the focus map will no longer be accurate. Therefore you can assign drift compensation points to the scan fields. At a drift compensation point the AF Job will be triggered. If the position of best focus has shifted, the focus map will be adjusted for all positions. 

### Figuring out the job number

The CellProfiler pipeline is intended to analyze images from the prescan job. However, the `LCCwaitForImage` module receives all notifications from the CAM server, including those for auto focus, drift compensation jobs and CAM jobs. Therefore, `LCCwaitForImage` needs to be told for which images to analyse and which to ignore. 
The only reliable way to do this in all MatrixScreener versions is via the job number of the images. Unfortunately, this job number is assigned internally in the software and it is not visible anywhere in the Matrix Screener GUI. There are two ways to figure out the job number. Both rely on looking at the filename of the captured images. Assign your prescan job to the scan fields and start the scan using the "play" button.
Now you can either look in the media path folder and find an image captured by the prescan job. The filename will look something like this:

`.../Subfolder/experiment--2014_07_29_12_52_06/slide--S00/chamber--U00--V00/field--X01--Y00/image--L0000--S00--U00--V00--J25--E00--O01--X01--Y00--T0000--Z00--C01.ome.tif`

look for the `--Jnn--` part of the filename, where `nn` stands for the job number (in this example `nn` is 25). 
 
The second option to find the job number is to launch the program LeiCAMTester.exe that you may have received with your copy of Matrix Screener. LeiCAMTester will show you all notifications from the CAM server. You should see a notification including the file path when you run a scan with the prescan job. Look for the `--J` in the filename.

### Setting up a CellProfiler pipeline

Once you have configured everything in MatrixScreener, it is time to set up your CellProfiler pipeline.
We assume that you have a basic understanding of image analysis and CellProfiler.
Therefore the image analysis steps for segmenting and classifying your objects of interest automatically will not be covered in this tutorial. Also, these steps are likely to differ for each application.
Instead, we will rely on the CellProfiler module `IdentifyObjectsManually` which lets you draw around the objects of interest with the mouse.

Set up the following pipeline:

![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/pipeline_overview.png)

For an in-depth description of the individual modules, refer to the [Module Overview.](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#module-overview)

* In the `LCConnect` Module, enter the IP address of the CAM server and the path to the shared folder (Media Path in Matrix Screener settings).
* In the `LCCwaitForImage` module, set [the job number of your prescan job](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#figuring-out-the-job-number). 
Tick the `Flush pending messages` checkbox. Set `Output image name` to a meaningful name of your choice, e.g. "prescan". Leave the other settings at their default values.  
* In the `IdentifyObjectsManually` module, under `input image`, select the name that you assigned to the image in the `LCCwaitForImage` above, e.g. "prescan". Put in a meaningful name in the `Name the objects to be identified` dialog.
* In the `LCCImageObject` module, select the object name that you assigned in `IdentifyObjectsManually`. In the `Name of CAM job` field enter the name of the acquisition job or pattern that you want to execute for each object.

### Starting an experiment

If you followed the steps above, everything should be ready to start the experiment.

1. Start the CellProfiler pipeline by clicking the `Analyze images` button in the bottom right corner. The `LCConnect` module will set up a connection to the CAM server, this only happens on the first cycle of the pipeline, the network connection will remain open for successive image cycles. 
The `LCCwaitForImage` should now be waiting for notifications about new images from the CAM server. As the module remains in a loop until it receives a notification, the CellProfiler GUI may become unresponsive.
2. Start the Matrix Screener scan by pressing the play button (right arrow) in the Setup Experiment tab register: ![](https://github.com/VolkerH/MatrixScreenerCellprofiler/blob/master/doc/images/startfocus_scan.png)
3. Matrix Screener should now be taking a prescan image (after running a drift compensation if selected) and then show a dialog window "Waiting for a CAM notification". 
4. As soon as the prescan image has been captured and saved, the `LLCwaitForImage` module should have received a notification and loaded the image. The pipeline will progress to the `IdentifyObjectsManually` module.
5. In the `IdentifyObjectsManually` module you will see the prescan image (it may be rotated as CellProfiler and MatrixScreener do not use the same axis directions). You can use the mouse to draw outlines around one or several objects of interest. Click the OK button when you're finished. In a "real" experiment, you will typically replace the `IdentifyObjectsManually` module with a series of CellProfiler modules that can segment and classify the objects automatically, see ["Automating the image analysis"](https://github.com/VolkerH/MatrixScreenerCellprofiler/wiki#automating-the-image-analysis) for an introduction. Nevertheless, using  `IdentifyObjectsManually` is often a useful first step for testing and debugging the overall workflow before spending effort on the image analysis/classification.
6. The `LCCImageObject` module should now be starting the high-resolution scan pattern for each of the objects you identified.
7. When Matrix Screener has finished with the prescan, you can press CellProfiler's Stop button. Note that the pipeline may not stop immediately as the GUI can be unresponsive for several tens of seconds while waiting for notifications. 

Note: if you want to start another run and experience problems, it is recommended to close and restart CellProfiler as there are sometimes problems with the socket object in the `LCConnect` module that handles the network communication. 

### Troubleshooting 

**Tools**
There are two important tools for debugging problems with the `LCC...`-module suite.

1. LeiCAMTester: This is a windows program that can listen to the communication from the CAM server. If you don't have LeiCAMTester you can also use the telnet program from the command line (should be available on most operating systems). Type `telnet 127.0.0.1 8895` on the command line of your operating system. Replace `127.0.0.1` with the IP address of the computer running the CAM server unless you run `telnet` on the same computer.

2. CellProfiler console output: If you start CellProfiler on Windows, it opens a console (cmd.exe) window in the background. There, you should see diagnostic output and error messages from CellProfiler and its modules. The `LCC...`-Modules are particularly chatty and you should see information about new images, timeouts etc. Don't worry if you don't understand all of these messages, but some of them may help you to diagnose problems.

**Common problems**

* _CellProfiler doesn't show the `LCC...` modules:_ Did you set the plugin path correctly? Have you restarted CellProfiler for the new plugins path setting to take effect? Did you copy all the necessary `.py` files from the github repository into your plugins folder?
* _Cellprofiler produces an error message and stops the analysis run after you press "Analyze images":_ test your network settings. Did you set the correct IP address? Are the machine running Cellprofiler and the Machine running Matrix Screener on the same network and can they talk to each other? Try to ping the microscope computer.
Also check whether you ticked the CAM box in Matrix Screener to activate the server?
* _CellProfiler remains in an endless loop, even when prescan images appear:_ Did you set the job number correctly?
* _CellProfiler stops with an error message after the first prescan image:_ Check whether you specified the correct folder in both Matrix Screener and the `LCConnect` module. It must be the identical folder, but the paths may differ on the two machines. If the folder is correct, but you still receive an error message after acquiring the first image, try restarting CellProfiler.
* _CellProfiler receives the image correctly, but nothing happens when `LCCimageObject` is called:_ check whether you entered the correct name for the high resolution job. Display the advanced options and check whether the options `Send 'stopwait' command` and `send start CAM job` are set.
* _CellProfiler starts a high resolution job for each object, but the jobs are not centred on the object:_ Your stage and image coordinate systems may be inconsistent. In `LCCimageObject` under `advanced options` try different combinations of inverting and/or swapping coordinate axes. For this it is useful to call a job that has the same settings as your prescan job, in partiuclar the same zoom factor. This makes it easy to see whether the stage moved in the opposite direction (i.e. moving the object of interest further away from the centre) or along the wrong axis.

## Automating the image analysis

Without going into details of how to set up a pipeline, this section will give you some examples of what you can do  with CellProfiler to find your objects of interest automatically.

### Typical pipeline
A typical image analysis pipeline will start with the `IdentifyPrimaryObjects` module. This module gives you a number of different thresholding/segmentation algorithms to choose from. If you're doing cell biology this will usually be the function to use if you want to detect a marker for the cell nucleus.

If you have a second channel, you will typically want to use the `IdentifySecondaryObjects` module. This module uses the primary objects as seed points and you can choose among several algorithms to expand the region. In cell imaging, you would use this to find the cytoplasm using the nuclei as seeds.

Once you have segmented your objects, you can use the `MeasureObjectSizeShape` and `MeasureObjectIntensity` modules to measure a number of features of your objects in one or several channels. You can then filter based on these measurements using one or multiple instances of the `FilterObjects` module. 

In our experience, the majority of application scenarios can be automated following the steps outlined above.

###  Interfacing to ilastik

CellProfiler has an interface to the interactive machine learning program [ilastik](http://ilastik.org). Ilastik lets you assign different classes to different regions in your image interactively by drawing on the image. It will then train a classifier that can make predictions about class probabilities for each pixel for new images. You can apply such an ilastik classifier in CellProfiler using the `ClassifyPixels` module. This is often useful for difficult segmentation problems or to discriminate between object classes that differ in the texture while having similar shape and brightness.

### Interfacing to ImageJ/Fiji

CellProfiler comes with a module called `RunImageJ` that will invoke an ImageJ macro on your images. Thus, if you have an existing ImageJ macro that can find your objects of interest, you can use it for that purpose. CellProfiler with the LCC-Modules can provide the framework to talk to your microscope and run the macro.

# Disclaimer
Use this software at your own risk. We take no responsibility for broken coverslips, samples or microscope components. 

# Support 

If you followed the steps above and tried everything in the Troubleshooting section but you still can't get the modules to work, feel free to contact `volker dot hilsenstein at embl dot de`. You can also visit the Advanced Light Microscopy Facility at EMBL and get an introduction, see [the ALMF webpage for details.](http://www.embl.de/services/core_facilities/almf/visiting-the-almf/). 

Please do not direct questions relating to these modules to the CellProfiler team or Leica Microsystems because the LCC-Modules are developed at EMBL ALMF. 


# Acknowledgments

We are grateful for many helpful suggestions, bug reports and feature requests from ALMF users and visitors. 
Thanks to the CellProfiler team (in particular Lee) who are always very responsive and helpful with regards to Module support. Thanks also to Frank from Leica Microsystems in Mannheim for support with Matrix Screener.  