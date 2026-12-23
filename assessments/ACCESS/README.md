* **Title**: WIDA ACCESS for ELLs Assessment Results - API 3.X
* **Description**: This template includes the WIDA ACCESS Summative and WIDA Alternate ACCESS assessment results. 
* **API version**: 5.3
* **Submitter name**: Susan Xiong
* **Submitter organization**: Education Analytics

To run this bundle, please add your own source file(s):
* <code>data/ACCESS_Results_File.csv</code>

then run the following command:
```bash
earthmover run -c earthmover.yaml -p '{
"STATE_FILE": "./runs.csv",
"INPUT_FILE": "data/sample_anonymized_file_ACCESS.csv",
"OUTPUT_DIR": "output",
"STUDENT_ID_NAME": "StateStudentID",
"API_YEAR" : "2024",
"FORMAT": "Standard" }'
```

Runtime notes:
- The <code>FORMAT</code> parameter must be set to "Standard" for Summative/Standard files and "Alternate" for Alternate results files.
- The optional <code>EDFI_DS_VERSION</code> parameter is the major version of the Ed-Fi Data Standard of the target ODS. Supported values are `5` (default; also correct for earlier data standards) and `6`.

Once you have inspected the output JSONL for issues, check the settings in `lightbeam.yaml` and transmit them to your Ed-Fi API with
```bash
lightbeam validate+send -c lightbeam.yaml -p '{
"DATA_DIR": "output/",
"API_YEAR": "2024",
"EDFI_API_CLIENT_ID": "yourID",
"EDFI_API_CLIENT_SECRET": "yourSecret" }'
```
