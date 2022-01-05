 The function used to calculate EEG points in AtlasViewer is

    Refpts / calcRefpts1.m

All the supporting functions are also under Refpts folder

The function inputs/outputs look like this

     [eeg_curves, err] = calcRefpts1(mesh, Nz, Iz, RPA, LPA, Czi, stepsizes);


INPUTS:

     mesh                   :    faces and vertices
     Nz, Iz, RPA, LPA, Czi  :    location of 5 landmark positions in mesh.vertices
     stepsizes              :    Known step sizes as percentage of curve lengths for 10-5 points

                                 stepsizes(1) = 5;
                                 stepsizes(2) = 12.5;
                                 stepsizes(3) = 4.5455;


