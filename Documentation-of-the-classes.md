The `DataDownloader` class is responsible for downloading the images and masks from Google Drive (a link must be provided for the reference images and masks, and another link for the test images and masks). The URL must point to a zip file containing the MRI images and the corresponding masks, both in NIfTI format. The `Dataloader` class converts the images and masks to the necessary configuration for further analysis. 

The `MetricsEvaluator` class calculates all the metrics for one patient's image slices. The `TraditionalMetrics` class finds the Dice index, Jaccard index, and average Hausdorff distance for an image slice. The `analysis.py` file accommodates the functions necessary for visualization purposes.

The `BLDCalculator` class implements the calculation steps for BLD. The `DistanceCalculator` class finds the pairwise distances between reference and test contour points. The `MSICalculator` class computes the MSI values for all slices corresponding to a patient. The `EvaluationMetrics` class stores the metrics data.

The `utils` folder carries further functions for visualization and implementation of the mask splitting algorithm.