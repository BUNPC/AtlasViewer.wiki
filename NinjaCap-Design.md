
# Create your "probe.SD" using the newest AtlasViewer GUI (ver. May2020 or newer).

To generate ninjaCaps, appropriate grommet type needs to be added to the probe SD file. 

# AtalasViewer 3D prode deisgn

If you are designing a probe with AtlasViewer 3D probe design tool then while adding the optode select appropriate grommet type.

If you didn't add grommet type while adding the probe then you can select using the edit optode radio button and switch grommet type with grommet type dropdown menu.

# SDgui probe design

Follow the typical process to generate a probe with the AtlasViewer SDgui. Then, for each source, detector AND dummy optode, select the Grommet Type of that optode. The Grommet Type is an identifier that is used in the cap generation to place the desired element (holder, grommet, …) at the position of the corresponding optode. Selecting the type “#NONE” will skip the placement of a holder/ an element for this optode. You can assign any Grommet Type identifier to any optode (source, detector, and dummy optodes)!  
Please see the table below for grommet codes and [this link](https://github.com/BUNPC/AtlasViewer/wiki/Grommet-Type) for more details.

![grommetType](https://user-images.githubusercontent.com/55856917/88954763-dcbc9680-d268-11ea-8261-b9cd409a3c57.png)

Please note for Short Separation (SS) channels: Depending on the type of grommet you choose, short separation channels (holes for a SS fiber) are typically already included. In your SD probe layout, you might have added dedicated SS optodes. If you did, just give those a “#NONE” ID to skip the placement of a dedicated element at the SS optode location.

Please make sure you follow the keep out guidelines: If you place grommets in the keep out region, they will overlap with the ear slits. 

![keepout](https://user-images.githubusercontent.com/55856917/88954085-d843ae00-d267-11ea-9b55-b62873537c05.png)
