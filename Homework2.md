Methods:

    Simulator: 
>>> Sphere simulator from homework1 was modified to draw only a circle with M points, rather than a sphere and creating the elliptical distortion by multiplying the x and y coordinates by randomly selected values between (1-Emax) and (1+Emax)
>>>The source is 75cm above the object plane ([0,0,0]) so the coordinates of the source when the C-arm is in the home position are [0,750,0] (75cm = 750mm)
>>>detector is 75cm below the object plane and is given by the point [1,-750,0] that is on the plane and the normal vector [0,1,0]
>>> use the lineAndPlane module from homework1 to find the intersection of the line from the source to the simulated points with the detector plane
>>> multiply image points by matrix ([1,0,0],[0,0,1],[0,0,0]) to get points in (u,v,0) coordinates

    Reconstructor: see ReconstructorMethods.pdf
    Method for generating a surface on the reconstruction modified from LumpNav
    Method for constructing a chart modified from http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Charts

Questions:

1. See Homework2Q1.pdf

2. See Homework2Q2.pdf

3. One main source of error in target reconstruction is that we cannot reconstruct small concave areas on the target surface     or holes within the target. In this manner we will always overestimate the volume of the target. Another source of error with a mobile C-arm is that the patient is able to move, also since the C-arm is very heavy there is a slight wobble when the arm moves. This means that the beams from different angles do not all converge exactly at a single point, meaning that some images are offset from others.

How to run: 

    logic = slicer.modules.SimulateAndReconstructWidget.logic
    Simulator:
        Simulator = logic.Simulator(N,Emax)
    Reconstructor:
        Volume,SurfaceArea = logic.ReconstructTumour(N, angles, contours)

    Test Simulator with 1 image: 

        logic.SimulatorWithOneImage()

    Test Simulator with 2 images:

        logic.SimulatorWithTwoImages()

Analysis:

    logic = slicer.modules.AnalysisWidget.logic

1. Best possible reconstruction of a sphere

    (volumeRatio, surfaceAreaRatio) = logic.BestReconstructionOfSphere()

    where:

        volumeRatio = volume of the reconstruction / volume of a sphere with 5cm diameter

        surfaceAreaRatio = surface area of the reconstruction / surface area of a sphere with 5cm diameter

    Results:

>>both volumeRatio and surfaceAreaRatio are consistently very close to 1 meaning that the reconstruction is a good approximation of the tumour. It is also clear from the plot of the two models (green = reconstruction, black = ground truth) that the reconstruction is a close fit to the tumour.

"2. Only Rotate about z axis"

    (volumeRatio, surfaceAreaRatio) = logic.OnlyZRotation()

    Prediction:

>>The reconstruction will have a smaller volume and surface area than the ground truth. See onlyZPrediction.pdf for sketch.

    Results:

>>The results were as predicted. Both volumeRatio and surfaceAreaRatio were less than 1 meaning that the reconstruction had a lower surface area and volume than the ground truth sphere

"3. Observe how the volume ratio and the surface area ratio changes with increasing Emax"

    results = logic.ReconstructionWithContourErrors()

    (or reload and test displays the values for surfaceAreaRatio and volumeRatio for each value of Emax)

    Results:

>>both the surface area ratios and the volume ratios increase exponentially as Emax increases. This means that as the 
contour error increases the size of the reconstruction also increases, when Emax is relatively low this is not an issue 
because an extra margin for safety is needed anyway when removing tumours. When Emax was zero there were some regions of the 
tumour that were underestimated, as Emax increased there were fewer of these regions. 