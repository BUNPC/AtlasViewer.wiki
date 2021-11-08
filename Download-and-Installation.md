## Installing and running AtlasViewer if you do NOT have MATLAB:
### Windows:
* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Windows from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime environment are not supported!
* Download the latest release for Windows, **atlasviewer_install_v2_16_0_win_R2017b.zip** [AtlasViewer release](https://github.com/BUNPC/AtlasViewer/releases) release from GitHub. 
* In File Explorer, navigate to folder containing the downloaded zip file, right click on it and select the zip tool to unzip it.
* Go into the newly unzipped atlasviewer_install folder and **double click on the file setup.bat** (DO NOT click on setup.exe). This should start the installation process. When it finishes you should see an AtlasViewer icon on your Desktop.
* You can now execute the AtlasViewer by double-clicking the AtlasViewer shortcut on the Desktop.
### Mac:
Modern MacOS security features may prevent you from running the AtlasViewer installation executable. To circumvent them:
* Open Terminal and execute the following command:
```bash
sudo spctl --master-disable
```
* Open System Preferences and navigate to System & Privacy / General
* Click the lock symbol at the bottom of the dialog and enter administrator password, then select "Anywhere" option at the bottom of the dialog.

You will need administrator privileges on the Mac you are using to do this. If you cannot get them, you will need to run AtlasViewer from source in MATLAB or install it via a Windows virtual machine.

* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Mac from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime environment are not supported!
* Download the latest release for Windows, **atlasviewer_install_v2_16_0_mac_R2017b.zip** [AtlasViewer release](https://github.com/BUNPC/AtlasViewer/releases) release from GitHub. 
* In Finder, navigate to folder containing the downloaded zip file and double click on it to unzip it.
* Go into the newly unzipped atlasviewer_install folder and **double click on the file setup.command** (DO NOT click on setup with the matlab icon). This should start the installation process. When it finishes you should see an AtlasViewer icon on your Desktop.
* You can now execute the AtlasViewer by double-clicking the AtlasViewer.command shortcut on the Desktop.

## Installing and running AtlasViewer from source in MATLAB:
AtlasViewer is open-source MATLAB software and can easily be run from source with the MATLAB application. It is highly recommended that you use MATLAB version R2017b because some AtlasViewer display features do not work as well in later MATLAB version. 
* Download the latest AtlasViewer source release, **atlasviewer_install_v2_16_0_src.zip** [AtlasViewer release](https://github.com/BUNPC/AtlasViewer/releases). 
* Use a folder navigation tool, such as File Explorer (Windows) or Finder (MAC), to navigate to the folder containing the downloaded zip directory. Unzip it.
* Open MATLAB and in the Command Window or Current Folder window change the current folder to the unzipped AtlasViewer root folder. Then in the Command Window, type

<pre> >> setpaths</pre>

This will set all the required Matlab search paths for AtlasViewer. Note: this step is required each time the MATLAB application is closed and restarted. (That is, this step needs to be done only once in an ongoing MATLAB session.)

At this point you should be ready to start AtlasViewer from the MATLAB command window by running 
<pre> >> AtlasViewerGUI</pre>
Then, navigate to a folder and select it to open it.
