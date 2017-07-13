Welcome to the AD-classification-via-PET-images wiki!
Alzheimer’s disease (AD) is the most general cause of degenerative dementia, characterized
by insidious onset early memory loss, language and visuospatial deficits (associated with
the destruction of the temporal and parietal lobes), a progressive course, and lack of early
neurological signs early in the course of disease. There is currently no absolute cure for AD
but some treatments can slow down the progression of the disease in early stages of AD. The
ability to diagnose AD at an early stage has a great impact on the clinical intervention and
treatment planning, and hence reduces costs associated with long-term care. In addition,
discrimination of different stages of dementia is crucial to slow down the progression of AD.
Distinguishing patients with AD, early mild cognitive impairment (EMCI), late mild cognitive
impairment (LMCI), and normal controls (NC) is an extremely active research area, which
has garnered significant attention in the past decade. Positron emission tomography (PET)
images are one of the best accessible ways to discriminate between different classes. From a
neuroimaging point of view, PET images of fluorodeoxyglucose (FDG) for cerebral glucose
metabolism and amyloid plaque images (AV45) are considered a highly powerful diagnostic
biomarker, but few approaches have investigated the efficacy of focusing on localized PETactive
areas for classification purposes.
The main research question of this work is to show the ability of using PET images to
achieve accurate classification results and to compare the results of two imaging methods of
PET (FDG and AV45). To find the best scenario to classify our subjects into AD, EMCI,
LMCI, and NC using PET images exclusively, we proposed a pipeline using learned features
from semantically labelled PET images to perform group classification using four classifiers.
Support vector machines (SVMs) are already applied in a wide variety of classifications,
and it is one of the most popular techniques in classification based on neuroimaging like
AD. Linear SVMs and radial basis function (RBF) SVMs are two common kernels used
in our classification. Principal component analysis (PCA) is used to reduce the dimension
of our data followed by linear SVMs, which is another method of classification. Random
forest (RF) is also applied to make our SVM results comparable. The general objective
of this work is to design a set of existing tools for classifying AD and different stages of
MCI. Following normalization and pre-processing steps, a multi-modal PET-MRI registration
method is proposed to fuse the Montreal Neurological Institute (MNI) atlas to PET images of
each patient which is registered to its corresponding MRI scan, developing a simple method of
segmentation based on a brain atlas generated from a fully labelled volume with 10 common
regions of interest (ROIs). This pipeline can be used in two ways: (1) using voxel intensities
viii
from specific regions of interest (multi-region approach), and (2) using voxel intensities from
the entire brain (whole brain approach).
The method was tested on 660 subjects from the Alzheimer’s Disease Neuroimaging Initiative
database and compared to a whole-brain approach. The classification accuracy of AD vs
NC was measured at 91.7 % and 91.2 % when using RBF-SVM and RF, respectively, on
combining both multi-region features from FDG-PET on cross-sectional and follow-up exams.
A considerable improvement compare to the similar works in the EMCI vs LMCI classification
accuracy was achieved at 72.5 %. The classification accuracy of AD versus NC using AV45-
PET on the combined data was measured at 90.8 % and 87.9 % using RBF-SVM and RF,
respectively. The pipeline demonstrates the potential of exploiting longitudinal multi-region
PET features to improve cognitive assessment. We can achieve high accuracy using only
PET images. This suggests that PET images are a rich source of discriminative information
for this task. We note that other methods rely on the combination of multiple sources.