# Description

Covers full processing pipeline.

# Steps

1. Log in.
2. No datasets are available: upload a dataset.
3. Select uploaded dataset.
4. Upload an optical image.
5. Match digital data with optical image.
6. Apply peak alignment using PAFFT method.
7. Select derived dataset with peaks aligned.
8. Apply baseline removal.
9. Select derived dataset with baseline removed.
10. Estimate and apply Gaussian Mixture Model.
11. Select derived GMM-modelled dataset.
12. Perform DiviK with limit of 3 steps.
13. Select an automatically found ROI which visually best overlaps optically
found tumor.
14. Calculate coverage statistics.
15. Create classifier distinguighing selected ROI and the rest of preparation.
16. Select GMM-modelled dataset.
17. Perform DiviK compression.
18. Select compressed dataset.
19. Load ROI from step 13.
20. Use compressed data for classifier training.
21. Compare classifiers from steps 15 and 20.
22. Upload second preparation.
23. Repeat steps 3-9 for this preparation.
24. Apply GMM model estimated for first preparation.
25. Classify spectra using classifiers from steps 15 and 20 and score them.
26. Mark tumor regions.
27. Create classification report basing on automatically found regions and
manually selected ROIs.
28. Log out.
