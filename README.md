# Principal component Regression (PCR)

Principal component Regression (PCR) is a model that uses the Principal Component Analysis (PCA) reducing the X (spectral data/absorbance) matrix into Principal Components (PCs) by maximizing it's covariance. Then the regression is made between the reduced X matrix and the Y (concentrations) matrix. PCR is especially effective when dealing with highly collinear and noisy spectral data obtained with chemical spectroscopy (UV, vis, infrared, etc). 

![Image Alt](https://github.com/JLfernandes11/Principal-Component-Regression-Chemistry/blob/9c3a9636f306786dfed55835b207ab5c3186b48a/Screenshot_PCR.png)

To use the model, run the "PCR.py" file. Then select the standards absorbances, wavelength/wavenumber values, known standards concentrations and sample absorbances (all must be .csv files!). 

The program will output the raw spectra, the first and second derivative plot, the mean squared error plot for each latent variables or PC by cross-validation, the regression plot for each analyte and the model's performance parameters (R² from calibration, R² from Cross-validation, MSE from calibration and MSE from Cross-validation). 

You can test the program with the files: 
- standards_spectral.csv
- wavelength.csv
- standard_concentrations.csv
- sample_simulation.csv
