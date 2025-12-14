# Programming for Psychologists - Home Assignment on Mental Imagery fMRI Data

### Liz Endecott

Date completed: December 5, 2025

Neurosynth link: https://neurosynth.org/analyses/terms/mental%20imagery/

---

This home assignment involved writing Python code in a Jupyter Notebook to visualize fMRI data. In this case, fMRI data related to mental imagery. Data is visualized first by using Nilearn to create 3 cuts of related brain regions, then by using Nibabel to create a histogram of the uniformity data distribution. 


---

### Table of Contents
1. **Jupyter notebook**: MRI_home_project.ipynb
2. **Anatomical data zip file**: anatomical.nii.gz 
3. **Uniformity data zip file**: mental imagery_uniformity-test_z_FDR_0.01.nii.gz


Ensure both .nii files are in the same folder in your current working directory. 


---

**Python version:** 3.12.4

### Python packages used:
- `nilearn`
- `nibabel`
- `matplotlib`
- `glob`
- `pathlib`
### Reviewer comments:
### 👍 I like how clearly you described the overall workflow of the code,
### including the required data and packages.
### 🔧 For the step "Create file paths for the anatomical and uniformity files":
### Instead of printing the results of `Path.exists()`, it would be more robust
### to raise an informative error if a file is missing (e.g., using `FileNotFoundError`).
### This would make debugging easier and prevent the script from silently continuing
### when required input files are not found.
