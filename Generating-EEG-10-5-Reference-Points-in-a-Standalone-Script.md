******** The function used to calculate EEG points in AtlasViewer is

    Refpts / calcRefpts1.m

All the supporting functions are also under Refpts folder. The function inputs/outputs look like this

     [eeg_curves, err] = calcRefpts1(mesh, Nz, Iz, RPA, LPA, Czi, stepsizes);

INPUTS:

     mesh                   :    faces and vertices
     Nz, Iz, RPA, LPA, Czi  :    location of 5 landmark positions in mesh.vertices
     stepsizes              :    Known step sizes as percentage of curve lengths for 10-5 points

                                 stepsizes(1) = 5;
                                 stepsizes(2) = 12.5;
                                 stepsizes(3) = 4.5455;
EXAMPLE:
<br></br>
<br></br>
%<br></br>
% 6-STEP DEMO SHOWING HOW TO USE THE FUNCTION  calcRefpts1() TO<br></br>
% CALCULATE 10-5 EEG REFERENCE POINTS IN THE ATLASVIEWER<br></br>
% CONTEXT (THAT IS AFTER RUNNING setpaths)<br></br>
%<br></br>
<br></br>
<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 1. Change current folder to AtlasViewer root folder and run 
% setpaths (need to do this only once in a given matlab session)
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
<br></br>
<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 2. Change current folder to subject folder
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
<br></br>
<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 3. Get mesh, first input to calcRefpts1(). NOTE: We get both 
% headvol and headsurf to demonstrate that either can be used. 
% HOWEVER Getting the mesh from volume is better because it 
% generates a denser mesh than headsurf.mesh. A denser mesh 
% is better for calculating 10-5 points
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
<br></br>
headsurf = initHeadsurf();
headsurf = getHeadsurf(headsurf, pwd);
<br></br>
<br></br>
headvol = initHeadvol();
headvol = getHeadvol(headvol, pwd);
<br></br>
<br></br>
if ~isempty(headvol)
    fv = isosurface(headvol.img,.9);
    fv.vertices = [fv.vertices(:,2) fv.vertices(:,1) fv.vertices(:,3)];
else
    fv = headsurf.mesh;
end

surf = fv;


%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 4. Get landmarks positions in the mesh, inputs 2-5 to 
% calcRefpts1()
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
<br></br>
refpts = initRefpts();<br></br>
refpts = getRefpts(refpts, pwd);<br></br>
Nz  = refpts.pos(1,:);<br></br>
Iz  = refpts.pos(2,:);<br></br>
RPA = refpts.pos(3,:);<br></br>
LPA = refpts.pos(4,:);<br></br>
Cz  = refpts.pos(5,:);<br></br>
<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%<br></br>
% 5. Get last input: known step sizes as percentage of curve <br></br>
% lengths used for calculating 10-5 points.<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%<br></br>
<br></br>
stepsizes(1) = 5;<br></br>
stepsizes(2) = 12.5;<br></br>
stepsizes(3) = 4.5455;<br></br>
<br></br>
<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%<br></br>
% 6. Call calcRefpts1()<br></br>
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%<br></br>
[eeg_curves, err] = calcRefpts1(surf, Nz, Iz, RPA, LPA, Cz, stepsizes);<br></br>






