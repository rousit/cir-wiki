---
title: 3T CIR Protocol
---

## Introduction 
The brain imaging protocol for CIR was developed in synergy between several large scale projects such as UK Biobank, ADNI-4, GENFI and HCP-Aging. The main goal for the standard protocol at Karolinska CIR is to enable multi-modality and cross-subject, cross-disease research of human brain. The MRI methods used have been demonstrated to be repeatable and reproducible for generating quantitative tissue metrics in the brain and consitute a consensus among ISMRM experts.
Hereby, we provide details of the acquisition protocols and suggestions how to use the data.

## MRI scanner
The protocol was developed on the General Electric (GE) 3 Tesla scanner, Signa-PremierXT, 70 cm bore, 80 mT/m max gradient strength, 200 T/m/s slew rate, and a 48 channels RF receive head-neck coil. 

## MRI acquisition protocol
The protocol contains 5 MRI contrasts that constitute a protocol “core”.
The others MR contrasts are optional add-ons and project dependent.
The total experimental time is ca. 34 min.
## CORE:
* **T1-weighted** (4:45 min)
* **T2-weighted FLAIR** (4:15 min)
* **Functional MRI** (Resting-state, eyes open, 6:00 min)
* **FieldMap fmri** (0:40 min)
* **Diffusion Tensor Imaging** (8:30 min)
* **Correction for DTI** (0:40 min)
## Optional:
* **Arterial Spin Labeling**
* **Susceptibility-weighted imaging** 
* **T2-weighted structural imaging**
* **Quantitative Relaxometry 3D** 
* **Quantitative single voxel MR spectroscopy**
* **Quantitative  Neuromelanin - sensitive MRI**
* **EEG-FMRI dual modality**

## T1-weighted (4:46 min)
3D structural imaging provides T1- relaxation time contrast between grey and white matter while CSF is nulled. It is used for (i) medical assessment, (ii) inter-subject, cross-modality alignments, and (iii) brain segmentation.

3D MPRAGE Sagittal, resolution 1 mm3. Coil Intensity Corrections and Gradwarp applied. Prospective motion correction PROMO™ is used. 

## T2-weighted FLAIR (4:15 min)
3D structural imaging provides a transverse-relaxation time contrast between GM, WM, while CSF is nulled. It is used for (i) medical assessment (ii) inter-subject, cross-modality alignments, and (iii) brain segmentation.

3D IR - Fast Spin Echo (CUBE), sagittal, resolution 1 mm3, Coil Intensity Corrections and Gradwarp applied. Prospective motion correction PROMO™ is possible but not used by default. 

## Functional MRI (Resting-state, eyes open, 6:07 min)
Time series data provides contrast sensitive to blood oxygenation associated with intrinsic brain activity of GM. It is used for functional connectivity mapping as well as other derivative metrics of tissue oxygenation are produced.

2D Gradient Echo EPI, axial phase encoding direction P>>A, resolution 3 mm3, TR=720 ms, TE=28 ms, Parallel Imaging: ARC R=1, MultiBand R=4 (11 bands)
Dataset: number of volumes=500, num.dummy scans =3 - excluded from dataset (!).

### FieldMap fmri (0:40 min)
is used to combat geometrical distortion correction specific for EPI-type pulse sequencies. 
This is a legacy Field Map: 3D Gradient Echo (2 echos TE=4.6, 6.8 ms). Output: pre-computed field map in Hz and a magnitude image from the shortest echo. 
Output data structure: magnitude Image (all slices) / computed field map in Hz (all slices).

## Diffusion Tensor Imaging (8:30 min)
Provides contrast based on diffusion properties of intra and extra cellular water. 
Local diffusivity metrics are sensitive to the integrity of tissue compartments hence, amenable to physical modelling where the multiple b-values are required (multi-shell).
Anisotropic diffusion probed along multiple directions is sensitive to structural connectivity between brain regions, that requires data from one shell only as well as the standard DTI analysis.  
The diffusion prepraration is a standard (“monopolar”) Stejskal-Tanner pulse sequence that enables higher SNR due to a shorter echo time.
distortion along phase enc. direction P>>A.
Output: two datasets: geometry & eddy current corrected DTI (serie 9) and uncorrected (ORIG) serie 910.

### Correction DTI  (0:40 min)
creates additional data that is used for geometrical distortion correction and provides an input to FSL EDDY. The same setting as for DTI but reverse phase view order (blips polarity, distortion along phase enc. direction A>>P). To reconstruct the fieldmaps the “FSL Topup” should be used or similar. Output: dataset contains 2 volumes: a “b0” and a high b-value image, where only b0 is used for correction that is to be applied on uncorrected (ORIG) serie.

2D Spin Echo EPI, axial (no tilt), resolution 2 mm3, two diffusion shells b1=1250 s/mm2 50 dir’s and b2=2500 s/mm2 50 dir’s, # b0=6, gradient directions adopted from UK Biobank project.

## OPTIONAL:

## Arterial Spin Labeling (5:02 min)
3D pcASL is a quantitative imaging of blood perfusion weighted contrast that uses arterial blood water as an endogenous tracer to measure blood flow through brain parenchyma ( mainly GM).
The setting of post-labelling delay is age (arterial blood flow) dependent.
To get more objective CBF maps covering different ages the measurements with at least 2 post-labelling delays may be required. 
Dataset contains: M0, PW (difference image label-control) and computed CBF map.

## Susceptibility-weighted imaging (3:41 min)
Quantitative susceptibility imaging (QSM) provides contrast sensitive to magnetic susceptibility differences between tissue constituents (e.g., iron, myelin, calcium). It is used for characterization of iron, myelin, micro-bleeds, plucks etc. QSM is also utilized to study imbalances in neurotransmitter levels or metabolism in psychiatric disorders such as psychosis and depression and to investigate neural mechanisms through which alcohol affects the brain.
We have two equivalent pulse sequencies:
### a) 3D Gradient Echo mono-polar (in ISMRM rec.) , ca. 6 min, axial, resolution 1 mm^3, number of echos 5. Output: Magn. Imaginary, Real for each slice.
### b) 3D EPI Gradient Echo bi-polar (in-house designed by S. Skare) , 3:41 min, axial, resolution 1 mm^3, number of  echos 4. Output:Magn. Imaginary, Real for each slice. NB! Limitation: Only for “Iron” not for diamagnetic.

## T2-weighted structural imaging (2:30 min): T2-relaxation time weighted contrast (TE=90 ms).

## Quantitative Relaxometry (ca 7 min.): T1, T2, PD mapping by 3D QALAS, 1mm^3. The maps  are field strength dependent.

## Quantitative single voxel MR spectroscopy: LASER voxel localisation. 3:30 min for voxels 2x2x2 cm , 4:30 min 1.5x1.5x1.5 cm respectively (in ISMRM rec.)

## Neuromelanin -sensitive MRI, brain stem limited coverage, (ca 4 min)  2D FSE resolution 0.5x0.5x2 mm, result T1w, T2w, PDw  imaging.

## FMRI  with synchronised paradigm. The shortest time resolution TR at full brain coverage by 3 mm^3 resolution is 720 ms . At partial brain coverage the shortest TR can be 50 ms. Normal spatial resolution at 3T that minimize physiological noise is between 2.4 and 3 mm ^3.

## EEG-FMRI dual modality. Choice of TR, number of slices is limited to the choice of EEG sampling rates.

