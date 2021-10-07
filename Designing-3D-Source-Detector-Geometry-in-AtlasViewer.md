* In AtlasViewer,  a probe can be edited  or designed from the scratch.
* To edit a probe which was already designed, open AtlasViewer in the folder that contains the probe.
* To design a new probe, open AtlasViewer in an empty folder.
* Then in AtlasViewer, go to Tools > Probe > Create/Edit. Create/Edit panel will replace Image Display panel. Tools available in this panel will be used to create/edit a probe.

{ image here }

## Adding Optodes

* To add an optode, select Add optode radio button on Create/Edit Probe panel. Also select Optode Type (dropdown menu), Grommet Type (dropdown menu), and Grommet Rot (edit box). Then left click on head surface at an approximate location where you want to add an optode. Below image shows Create/Edit Probe panel for adding Source Type optode, #NIRX2 grommet type, and 20-degree grommet rotation.

{ image here }

* This will add a source optode and add spring connections with other optodes that are between 0 and 30mm. This [0 30] can be edited by editing Spring List Dist.
* This will also add measurement lists between 0 and 30mm. This [0 30] can edited by editing Measurement List Dist.
* Adding source type optode will add measurement list with detector optodes and vice versa.
* Edit Spring List Dist before adding an optode.

{ image here }

* Above images are after adding one source optode and six detector optodes. Center image shows automatic measurement list and right image shows automatic spring list. This measurement and spring list can be edited.
* In general, we want to maintain certain distance between sources and detectors. But while adding optodes by clicking on the head surface, but it is difficult select a point exactly at some distance from other optodes. 
* So, to move optodes to desired locations we edit spring distance between optodes and register probe to surface.

## Editing Spring and Measurement List
* To edit measurement/spring list for an optode, select Edit Optode radio button on the Create/Edit Probe panel
* Then left click near an optode for which you want to edit this lists. This will display Edit Optode panel like below.

{ image here }

* In Edit Optode panel, we can toggle between Spring List and Meas List radio buttons. 
* Distance column in the table is editable, so we can edit distance the distance between the optodes to desired distance.
* Table in the image is only showing measurement list for current selected optode.
* Select All Optodes check box to see all measurement/sping list.
* It is useful to see all measurement/sping list when the probe is small but once probe has large measurement/sping list then visualizing for selected optode is useful.

{ image here }

* Above image is displaying spring connections between all optodes. There are some unnecessary spring connections between some optodes (ex. Between 6 and 5, 6 and 2, 7 and 2 etc) and need to maintain 17mm distance between neighboring optodes for this probe.

* To delete spring/measurement connection between two optodes select Edit Mode check box. 
* Left click near first optode, the GUI will display spring/measurement list for the selected optode. Then right click near the optode for which spring/measurement connection needs to be deleted/added.
* This will remove if there is already connection between optodes otherwise it will cerate a connection between optodes.

{ image here }

* This image after removing unnecessary optodes and editing the distance between optodes to 17mm.
* If the spring color is black, then optodes are close to specified distance otherwise they are not.
Insert color coding system here*
* We are almost ready to register probe to surface to move optodes to desired locations.
* For historical reasons, we need to assign at least 3 optodes to anchor points. 













