1. Navigate to your `working directory` directory.


2. Run the main.py script with the required command line arguments:

    ```sh
    python <path_to_main.py> --number <number_of_CDAs> --xslt <xslt_file> --xlsx <excel_file> [--o <output_dir>] [--cleanup]
    ```
**Arguments:**

    - `<path_to_main>`: Path to main.py
    - `--n <number_of_CDAs>`: Number of CDAs to generate.
    - `--xslt <xslt_file>`: Path to the XSLT file.
    - `--xlsx <excel_file>`: Path to the Excel file.
    - `--o <output_dir>`: [optional] Output directory for the generated CDAs (default: `working directory`).
    - `--cleanup`: [optional] If cleanup is set remove the generated CSV file.

Required files:
**XSLT File:** /resources/EmergencyNote.xslt
**Excel File:** /resources/CDAVariables_short.xlsx
**value sets:** /resources/valuesets

   
3. Check <output_dir> for the generated CDAs


### Example

To generate 10 CDA files and save them in your current directory, run in the that directory:

```sh
python src/main.py --number 10 --xlsx resources/CDAVariables_short.xlsx --xslt resources/EmergencyNote.xslt --output /output
```