I. Introduction
Based on Sentinel-2 time-series images and the unique topping agricultural signals of cotton, the Topping-Induced Phenological Index (CTI) index was constructed. On the GEE platform, multi-regional unsupervised/ supervised cotton high-precision mapping was achieved in the northern and southern Xinjiang regions, supporting the joint features of multiple indices (NDVI/EVI/NDRE) and time-series intermediate asset caching. The 2019–2024 verification was conducted in the entire area of Aksu, Kashgar, and Tacheng-Changji. The random forest classification OA reached 92.54%–96.05%.
II. Algorithm Principle
In mid-to-late July in Xinjiang, manual topping of cotton forms a unique NDVI flat decline platform, while corn and wheat do not have this time-series feature. This algorithm adaptively detects the start and end DOY of topping (T1/T2) per pixel, calculates CTI_amp = NDVI (T2) - NDVI (T1) as the core topping amplitude; expands the two sets of homologous 7-dimensional phenological features of EVI and NDRE, with a maximum of 21 dimensions as input to the random forest. It also comes with two types of classifications:
Unsupervised: Otsu global threshold + modified Sauvola local adaptive segmentation;
Supervised: Smile random forest, integrating multiple index topping features to improve the separation degree between crop classes.
III. Data Dependency
Remote sensing data source (built-in in GEE)
Sentinel-2 SR Harmonized (5-day revisit, 10m)
SRTM DEM 30m, ESA WorldCover 10m land cover
Private assets (need to replace project paths)
Sample points: projects/wangyiyao/assets/ Lower Aksu / Kashgar / Changji cotton / non-cotton vector samples;
True value base map: 10m cotton reference images from 2019–2021 in Xinjiang;
Time-series cached assets: smoothed NDVI/EVI/NDRE multi-band images.
Research area
Southern Xinjiang Aksu, Kashgar; Northern Xinjiang Tacheng-Changji three typical cotton-growing areas.
IV. Running Process
Step 1 Shared Preprocessing
Step 1 Load S2: Filter Sentinel images by year from April to October, and synthesize the median of 10 days;
Step 2 Interpolate + SG: Time-series interpolation to fill cloud gaps, SG filtering for noise reduction;
Step 3 Detect T1/T2: Adaptively extract the start and end DOY of topping;
Step 4 Compute CTI: Generate the complete set of topping phenological features of NDVI/EVI/NDRE.
Step 2 Asset Caching
Export the smoothed time-series to Assets / Load from Assets, skipping Steps 1-2;
Checkboxes control whether EVI and NDRE participate in feature construction.
Step 3 Two Classification Pipelines
Method A (random forest RF, high accuracy)
A1 Training classification → A2 Accuracy assessment (OA/Kappa/F1) → A3 Result export
Method B (unsupervised Otsu-Sauvola, no need for a large number of samples)
B1 Calculate global Otsu threshold → B2 Sauvola local segmentation → B3 Accuracy assessment → B4 Export
Step 4 Diagnostic Tools
D1 T1/T2 Phenological Distribution Histogram; D2 Cotton/Non-cotton Feature Distribution Comparison; D3 Quantitative Calculation of JM/M Inter-Class Separation Degree;
Interactive Function Click on any pixel on the map, and a pop-up window will display the complete NDVI time series curve + T1/T2 + CTI feature values.
V. Accuracy Indicators
Unsupervised Otsu-Sauvola: Overall accuracy 78.19%–85.98%;
Random Forest Fusion of Multiple Index Features: Overall accuracy 92.54%–96.05%;
The quantitative proof of the JM and M separation index indicates that CTI significantly widens the gap between cotton and corn, as well as wheat.
VI. Pre-requisites for Use
Have a GEE account, replace projects/wangyiyao/assets in the code with your own project asset path;
Upload cotton and non-cotton sample vectors to the corresponding asset folder in advance;
When exporting in large areas, increase tileScale to avoid the error of maxPixels exceeding the limit.
VII. References Wang Yiyao, Liu Mengxi, Zhang Qingnian. Automated Cotton Mapping in Xinjiang Driven by a Topping-Induced Phenological Index. Remote Sensing, 202X.
VIII. License
This code is provided solely for academic research and non-commercial use. If you wish to publish it again, please cite the corresponding paper.
