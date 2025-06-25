It is recommended to use a Python IDE (e.g. PyCharm) to run and work with the code.

There are three main scripts to run in the `olaf` directory:
1. `main.py` - This is the main script to process INS (or Ice Spectometer, i.e. "IS") data and run the application.
2. `main_for_blanks.py` - This script is used to average the blank data and apply it to the processed ice nucleating particle (INP) data.
3. `main_final_combine.py` - This script combines the different treatments for the same sample into one `.csv` file in a format that is preferred for further processing by Atmopheric Radiation Measurement (ARM).

We'll explain each `main` below.

### File Structure
In order for the scripts to work, adherence to below file structure needs to be followed.

OLAF/  
├── data/  
├── olaf/  
│   ├── __init__.py  
│   ├── CONSTANTS.py  
│   ├── main.py                &nbsp;# main script to process IS data and run the application  
│   ├── main_for_blanks.py     &nbsp;# 2nd script to average the blank data and apply to the processed INP data  
│   ├── main_final_combine.py  &nbsp;# combines all the treatments into one .csv file  
│   ├── utils/                 &nbsp;# Folder with utility/helper classes and functions  
│   │   ├── __init__.py  
│   │   ├── data_handler.py  
│   │   ├── df_utils.py <br>
│   │   ├── path_utils.py <br>
│   │   ├── plot_utils.py <br>
│   │   ├── type_utils.py <br>
│   │   └── math_utils.py <br>
│   ├── processing/ <br>
│   │   ├── __init__.py <br>
│   │   ├── blank_correction.py <br>
│   │   ├── final_file_creation.py <br>
│   │   ├── graph_data_csv.py <br>
│   │   └── spaced_temp_csv.py <br>
│   └── image_verification/ <br>
│       ├── __init__.py <br>
│       ├── button_handler.py <br>
│       ├── data_loader.py <br>
│       └── freezing_reviewer.py <br>
├── tests/ <br>
│   └── ... <br>
├── docs/  <br>
├── pyproject.toml <br>
└── README.md <br>


### Running the `main.py` script
This script is used to process the data from a single experiment. 

#### Prepare the file structure: name variables and location of the data
With the above file structure, create folders for your experiments in the *data* directory. 
Make sure you use the sample start date in the name of the experiment folder. 
> The sample folder needs to contain a *.dat* file, and a folder with *images* in the name.  

The program expects the .dat file to have the following headers:

| Time     |              | Avg_Temp | Sample_0 | Sample_1 | Sample_2 | Sample_3 | Sample_4 | Sample_5 | Sample_6 | Sample_7 | Sample_8 | Sample_9 | Sample_10 | TC_1  | TC_2  | Picture |
|----------|--------------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|----------|-----------|-------|-------|---------|
| 12/17/24 | 11:48:47:.63 | 25.096   |  0       |  0       |  0       |  0       |  0       |  0       |  0       |  0       |  0       |  0       |  0        | 25.19 | 25.01 |         |


In `main.py` change the `test_folder` variable to the name of your experiment folder in the `data` directory.
In addition, specify all other variables in the `main.py` file, such as `site`, `start_time`, `end_time`, `filter_color`, etc.

NOTE: Make sure to keep your experiment folder and `start_time` and `end_time` in the format shown below. The date in the experiment folder name needs to be the same as the date in `start_time`.

```python
test_folder = (
    Path.cwd().parent / "data" / "Path" / "To" / "YOUR {mm.dd.yyyy} experiment FOLDER"
)
site = "YOUR LOCATION" # If this is ARM data use the official, full site site
start_time = "yyyy-MM-DD HH:MM:SS"
end_time = "2025-02-22 22:08:00"
filter_color = "Write a color"
notes = "NOTES HERE"

user = "JOHN DOE"
IS = "IS3a"
num_samples = 6  # In the file
vol_air_filt = 620.48  # L
wells_per_sample = 32
proportion_filter_used = 1.0  # between 0 and 1.0
vol_susp = 10  # mL
treatment = (  # Type of treatment, e.g. "base", "heat", "peroxide", etc.
     "enclosed as string", # Keep the comma - it needs to be a tuple!
    # 
)  # uncomment the one you want to use

# Specify the dilution factors for each sample
dict_samples_to_dilution = {
    "Sample_0": 1,
    "Sample_1": 11,
    "Sample_2": 121,
    "Sample_3": 1331,
    "Sample_4": 1,
    "Sample_5": float("inf"),
}

# IF applicable, specify the following variables
lower_altitude = 300 # m agl
upper_altitude = 575 # m agl
```
These variables will be used to calculate INPs per Liter (INPS_L) from frozen well data.
They will also be added as a header to the output files.

After you have specified all the variables, you can run the `main.py` script to process the data.

#### Using the GUI to validate the number of frozen wells
After running the `main.py` script, a GUI will open where you can validate the number of frozen wells.
It is a simple user interface where you can increase or decrease the number of frozen wells for each sample.

<img width="483" alt="image" src="https://github.com/user-attachments/assets/9db6ada7-c542-4a77-a287-00e0f33ae621" />


Note: the *back* button is greyed out because we're looking at _image 0_.

If every sample looks correct, you can move to the next image by clicking `good`.
If the frozen well numbers displayed in the box above each sample are incorrect, use the `-1` and `+1` buttons for each sample that requires a change.
If you made a mistake you can click on `back` to go back to the previous image.

Once you've validated all the images, the program will continue and will save files in the `data` directory with the processed data.

NOTE: the number of frozen wells is capped between 0 and the maiximum wells specified in `wells_per_sample`. Using +1 or -1 buttons will not affect the number of frozen wells beyond that range.
NOTE2: if you click the +1 or -1 button, all time/temperature points will reflect that change.

#### Files created after successfully running `main.py`
The `main.py` script creates the following files in the `specified experiment folder` inside the `data` directory:
1. `reviewed_(original filename).dat` - This file contains the original data, with the corrections made in the GUI.
2. `frozen_at_temp_reviewed_(original filename).csv` - This file contains the number of frozen wells at every half degree for each sample, including the first instance of freezing in the least dilute sample to the nearest 0.1 degree.
3. `INPS_L_frozen_at_temp_reviewed_(original filename).csv` - This file contains the computed Ice Nucleating Particles per Liter at relevant temperatures. 
4. `plot_{site}_{start_time}_{treatment}_INPs_L.png` - This file is an optional plot of the INP spectrum and can be toggled on/off on `main.py` by designating `show_plot = True` or `False` when `graph_data_csv` is called.
   ```
   graph_data_csv.convert_INPs_L(header, show_plot = True)
   ```


### Correcting the blank data and applying
The `main_for_blanks.py` script is used to average the blank data and apply it to the processed data.
While `main.py` works on the level per experiment, this script works on the level of the project.

#### Files created after successfully running `main_for_blanks.py`
1. `combined_blank_YYYY-MM-DD.csv` - Located in the project folder. This file contains the averaged blank data for a Date range of experiments. The *start date* is in the file name. The *end date* is specified in the header.
2. `extrap_comb_b_correction_range_YYYYMMDD(start_date)_000000_YYYYMMDD(end_date)_000000_created_on-YYYYMMDD_HHMMSS` - Located in the project folder. This file contains the extrapolated blank data for a Date range of experiments. The *start_date* and *end_date* are in the filename. It also specifies the creation date
   - Note: this file is only created to check. It will be recreated every time you run the `main_for_blanks.py` script.
3. `blank_corrected_INPS_L_frozen_at_temp_reviewed_(original filename).csv` - In each experiment folder within the date rate of the blanks. This file contains the corrected Ice Nucleating Particles per Liter at relevant temperatures, after applying the blank correction.
4. `blank_corrected_comp_plot_{ERROR THRESHOLD}_{site}_{start_time}_{treatment}_INPs_L_created_on_{current datetime}.png` - This file is an optional plot comparing the pre and post-correction INP spectra and can be toggled on/off by designating `show_comp_plot = True` or `False`.
   ```
   corrector.apply_blanks(show_comp_plot=True)
   ```


### Combining the data
The last *main* to run is the `main_final_combine.py` script. This script combines the different treatments into one `.csv` file.

#### Files created after successfully running `main_final_combine.py`
This script creates a new directory in the project folder called `final_files`.
In this directory, it creates the following files:
1. `(project name)_YYYY-MM-DD_HHMMSS.csv` - With the date (and time) being the start {check} date of data collection.