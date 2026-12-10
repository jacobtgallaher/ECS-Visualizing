# Eddy Covariance System (ECS) O2 Flux Visualization
Project Title: Visualizing Oxygen Fluxes In a Seagrass Meadow Using Aquatic Eddy Covariance

*Some files were too large to be uploaded to GitHub so they have been put on Google Drive.*
Data Access Link (Google Drive): https://drive.google.com/drive/folders/1Jd4VycE-q8piV5HZQ9jDSJtaXiuPyDQX?usp=sharing
*Access is permitted as a commentor and viewer, not as an editor.*
To use files, simply download them into a folder and direct pieces to the correct path, using the 2nd block of code in "ECS_#_O2_Flux_Visualization.ipynb".

## ECS Project READ ME File:

Data Description: The data collected for this project was collected in August 2026 in South Bay, Virginia just inshore of Wreck Island using an eddy covariance system. The site of this instrument was South Bay Site #3, SB03 (Seagrass meadow).
Data includes that from FireSting O2 sensors, Nortek Acoustic Doppler Velocimeter (ADV), and internal sensors of pressure, temperature, etc. 

Project Goal: To visualize the raw data collected over 3 days containing millions of datapoints.
I want to make a figures similar what make up Long et al., 2015 (Figure 2), showing directional velocities (cm/s), O2 Concentration (umol/L), and average O2 flux (mmol m^-2 d^-1 (or h^-1)) over the 72 hours the instruments was deployed for. 
I also would like to make a Geographical figure mapping the study sites and meadow extent identified by the closest date that could be mapped using remote sensing.

## Question: Can I quantify O2 flux in a seagrass ecosystem across a 3-day time series using high-frequency aquatic eddy covariance data?

Hypotheses: Using aquatic eddy covariance will highlight daily patterns of daytime (+) flux and nighttime (-) flux
and matching high solar elevation and low depth will correspond with increasing (+) fluxes.

## Repository Structure:

```text
ECS_Visualizing/
├── README.md
├── ECS_Visualizing.yml
├── ECS_Visualizing.txt
├── .gitignore
├── CREDIT
│   └── AI_Citation
└── CODE
	├── ECS_1_O2_Flux_Visualization.ipynb
	├── FIGURES
	│   └── Etc.
	└── Eddy1_Calibrated_With_Timestamp.txt

```

File Description: This folder contains a CODE, CREDIT, FIGURES folders, environment description files (.yml/.txt) and a README.md file.
	- CODE folder contains a notebook for EDA and data analysis combined
		- It also holds the FIGURES folder which has most figures created in the code
	- CREDIT folder contains a file citing A.I. use
	- ECS_Visualizing.yml/.txt are files that describe the top-level packages included in the ECS_Visualizing Python environment
	- README.md (This file) contains descriptive information for the entire project 
	- DATA folder (In Google Drive) holds the raw data files for the ECS system, CTD (For temperature), BHR (For radiometer data), and shapefiles showing SAV coverage around the site
		- The .hdr file for ECS lays out the headers for each column in all the other individual ECS files (This file can be found in RAW_DATA)
		- There are raw and adjusted data in each folder for the ECS instrument we collected data with
		- Adjusted data includes files that have been calibrated and this will mostly be the data that I use in processing

## Setting Up The Environment
The environment that runs with this code is the "ECS_Visualizing (Python 3.14.7)".
To create same environment upon download write the following commands in 'Command Prompt' or similar application:
conda env create -f ECS_Visualizing.yml (If using .yml file)
OR
conda create -n ECS_Visualizing -c conda-forge --file ECS_Visualizing.txt (If using .txt file)
To run the environment open 'Command Prompt' or similar application and write:
conda activate ECS_Visualizing

## Running The Script
1. Download what has been pushed to the GitHub repository and the data in Google Drive
2. Keep the file structure the same as listed above, adding the complete DATA folder to the primary path
3. Create your own ECS_Visualizing Python environment following the directions
4. Before running the Jupyter Notebook replace any paths within the code with relevant ones
	Use ctrl + f "C:" to find where these paths exist
5. Set Kernel to "ECS_Visualizing"
6. Run code, look at figures, read markdowns

This folder has been added as a separate repository on GitHub under the path jacobtgallaher/ECS-Visualizing.
It can also be found using this link: https://github.com/jacobtgallaher/ECS-Visualizing

Many of these figures will be modeled after those found in Berger et al., 2020 (https://doi.org/10.1002/lno.11397) & Long et al., 2015 (https://doi.org/10.3354/meps11314).