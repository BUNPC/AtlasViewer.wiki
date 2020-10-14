# Download
To download go to the [AtlasViewer home page](https://github.com/BUNPC/AtlasViewer) and click the green "**Clone or download**" button on the right. Then click "**Download ZIP**" right below the green button. Once you have downloaded the zip file, unzip it. 

# Installation
## Installing and running AtlasViewer if you do NOT have MATLAB:
### Windows:
* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Windows from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime environment are not supported!
* Download the latest [AtlasViewer release](https://github.com/BUNPC/AtlasViewer/releases) release from GitHub. Be sure to download the .zip file that matches your platform!
* Navigate to the AtlasViewer root folder you have just downloaded.
* Go into the Install folder and find and unzip the file atlasviewer_install_win.zip. Please make sure that the unzipped folder is called “atlasviewer_install”. If this folder already existed because of an older version, then you must rename that folder before unzipping this new install file.
* Go into the newly created atlasviewer_install folder and double click on the file setup.bat. This should start the installation process. When it finishes you should see an AtlasViewer icon on your Desktop.
* You can now execute AtlasViewer by double-clicking the AtlasViewer icon on the desktop.
### Mac:
* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Mac from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime environment are not supported!
* Download the latest [AtlasViewer release](https://github.com/BUNPC/AtlasViewer/releases) release from GitHub. Be sure to download the .zip file that matches your platform!
* In Finder, navigate to the AtlasViewer root folder you have just downloaded.
* Go into the Install folder and find and unzip the file atlasviewer_install_mac.zip. Please make sure that the unzipped folder is called “atlasviewer_install”. If this folder already existed because of an older version, then you must rename that folder before unzipping this new install file. 
* Go into the newly created atlasviewer_install folder and double click on the file setup.command. This should start the installation process. When it finishes you should see an AtlasViewer.command icon on your desktop.
* You can now execute the AtlasViewer by double-clicking the AtlasViewer .command icon on the desktop.

## Installing and running AtlasViewer if you have MATLAB:
* Clone the repository via Git or via the the green "**Clone or download**" button on the right of the [AtlasViewer repository home page](https://github.com/BUNPC/AtlasViewer).
* Open MATLAB and change the current folder to the AtlasViewer root folder that you downloaded. In the command window, type

<pre> >> setpaths</pre>

This will set all the required Matlab search paths for AtlasViewer. Note: this step is required each time the MATLAB application is started.  
At this point you should be ready to start AtlasViewer from the MATLAB command window by running 
<pre> >> AtlasViewerGUI</pre>
Then, navigate to a folder and select it to open it.
