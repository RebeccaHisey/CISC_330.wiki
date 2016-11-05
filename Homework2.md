Questions:

1. See Homework2Q1.pdf

2. See Homework2Q2.pdf

3. One main source of error in target reconstruction is that we cannot reconstruct small concave areas on the target surface     or holes within the target. In this manner we will always overestimate the volume of the target. Another source of error with a mobile C-arm is that the patient is able to move, also since the C-arm is very heavy there is a slight wobble when the arm moves. This means that the beams from different angles do not all converge exactly at a single point, meaning that some images are offset from others.

How to run simulator: 

logic = slicer.modules.SimulateAndReconstructWidget.logic

Simulator = logic.Simulator(N,Emax)

Volume,SurfaceArea = logic.ReconstructTumour(N, angles, contours)


test with 1 image: 

    logic.SimulatorWithOneImage()

test with 2 images:

    logic.SimulatorWithTwoImages()

test best possible reconstruction with sphere:

    use reload and test button on widget