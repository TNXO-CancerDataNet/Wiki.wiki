- development of a project independent TNXO data model
	- standardized tables defining TNXO parameters 
	- standardized analysis functions
	- standardized error functions 
	- LOINC codes for lab values?
## Typing Conventions an Data Formats

| Variable       | Table    | Example                                                                                                                                                                                                                                              | Data format    | Description                                                                   |
| -------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------- |
| parameter type | outcomes | last_response                                                                                                                                                                                                                                        | str            | no capital letters, underscore between words                                  |
| methods        | outcomes | {'method_biomarker': 0, 'method_blood_count': 0, 'method_ct': 0, 'method_echocard': 0, 'method_examination': 0, 'method_mammography': 0, 'method_mri': 0, 'method_other': 0, 'method_pet': 0, 'method_skel_scintigraphy': 0, 'method_ultrasound': 0} | dict[str, int] | one key for each method, value is binary 1 if method was applied and 0 if not |
