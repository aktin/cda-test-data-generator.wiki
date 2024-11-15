1. Navigate to the `src` directory:
    ```sh
    cd src
    ```

2. Run the main script with the required command line argument for the number of rows:
    ```sh
    python main.py --n <number_of_CDAs> --xslt <xslt_file> --xlsx <excel_file> [--o <output_dir>] [--cleanup]
    ```

    - `--n <number_of_CDAs>`: Number of CDAs to generate.
    - `--xslt <xslt_file>`: Path to the XSLT file.
    - `--xlsx <excel_file>`: Path to the Excel file.
    - `--o <output_dir>`: [optional] Output directory for the generated CDAs (default: <repository-directory>/output).
    - `--cleanup`: [optional] Remove the generated CSV file.

Standard files:
**XSLT File:** ../resources/EmergencyNote.xslt
**Excel File:** ../resources/CDAVariables_short.xlsx

   
3. Check <output_dir>/cda for the generated CDAs


###  