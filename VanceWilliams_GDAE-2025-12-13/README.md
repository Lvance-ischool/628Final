  
\# The GDA(E) Rubric: Evaluating Metadata in Museums

Authors: Leon Vance and Milan Williams    
Institution Pratt Institute School of Information  

Github Repository: https://github.com/Lvance-ischool/628Final

Last Modified: 12/13/2025  

Data Usage License: CC BY-NC 4.0     
https://creativecommons.org/licenses/by-nc/4.0/deed.en 

Description: The GDA(E) (General, Descriptive, Administrative, Experiential) Rubric is a holistic tool for museums to evaluate completeness and interoperability of metadata. The rubric implements and synthesizes elements from the FAIR principles, Dublin Core metadata standards, and the DataCite metadata schema to produce an analysis of museum metadata records.   

We constructed this rubric based on our analysis of data we retrieved from the open-access API services from four museums:    
\* CHM \- Cooper-Hewitt Museum (Smithsonian) (New York, NY)    
\* CMA \- Cleveland Museum of Art (Cleveland, OH)    
\* MET \- Metropolitan Museum of Art (New York, NY)    
\* VA \- Victoria & Albert Museum (South Kensington, London, UK)  

\# Files 

\#\# VanceWilliams\_GDAE-YYYY-MM-DD    
This is the root folder for the project. All files and additional folders are contained within this one.   

\#\# API\_Call\_Construction.txt  
Created: 2025-11-04    
Description: Contains all of the information we used to interact with each API’s endpoints to return the data we used for this research.   

\#\# DMP-YYYY-MM-DD.odt  
Created: 2025-10-20    
Last Updated: 2025-12-13    
Description: Our data management plan for the entirety of the project. 

\#\# GDAE-Rubric\_Guide.odt  
Created: 2025-12-02    
Description: The GDA(E) rubric that we created for our evaluation, with additional information regarding our choices for and application of each evaluatory point. 

\#\# GDAE-Rubric\_Guide.docx  
Created: 2025-12-13    
Description: Alternate formatting of the GDA(E) rubric for Word and Google Docs. 

\#\# GDAE-Rubric.ods  
Created: 2025-12-02     
Description: Our evaluatory spreadsheet populated with data from each of the institutions in this research project.   

\#\# Vance-Williams\_Final-Report.odt  
Created: 2025-12-04    
Description: Our final report detailing our project’s subject and an analysis of our methodologies.

\#\# Poster\_Initial  
Created: 2025-12-09    
Description: Initial version of our poster presented as part of the assignment. 

\#\# Poster\_Final  
Created: 2025-12-10    
Description: Updated version of our poster, with revisions implemented based on feedback from presentation.

\#\# API\_Calls

This folder contains all of our API calls 

Part\_1 label indicates unchanged data downloaded directly from the API record search endpoint.    
Part\_2 label indicates data retrieved from the API using record information from Part\_1 files in conjunction with Python code.  

Call\_CHM\_Part1.json    
Created: 2025-11-05  

Call\_CHM\_Part2.json    
Created: 2025-11-12  

Call\_CMA\_Part1.json     
Created: 2025-11-10  

Call\_CMA\_Part2.json    
Created: 2025-11-12  

Call\_MET\_Part1.json    
Created: 2025-11-10  

Call\_MET\_Part2.json    
Created: 2025-11-14  

Call\_VA\_Part1.json    
Created: 2025-11-10  

Call\_VA\_Part2.json    
Created: 2025-11-17  

\#\# Codebooks

This folder contains the python code that we used to gather the data we used in our analysis.    
Codebooks for the CHM, CMA, and MET also have associated CSV files containing a list of the randomized ID records that we used in our analysis, for purposes of reproducibility.

CHM\_Hundred-Randomizer.ipynb  
Created: 2025-11-12  
Description: To randomize order and return the first 100 results from the CHM data as a separate JSON.

CHM\_Hundred-Randomized.csv  
Created: 2025-11-12  
Description: List of randomized record IDs returned.

CMA\_Hundred-Randomizer.ipynb  
Created: 2025-11-12  
Description: To randomize order and return the first 100 results from the CMA data as a separate JSON.

CMA\_Hundred-Randomized.csv  
Created: 2025-11-12  
Description: List of randomized record IDs returned.

MET\_Hundred-Randomizer.ipynb  
Created: 2025-11-14  
Description: To randomize order and return complete records for first 100 results from MET data as a separate JSON.

MET\_Hundred-Randomized.csv  
Created: 2025-11-14  
Description: List of randomized record IDs returned.

VA\_FullRecordCall.ipynb  
Created: 2025-11-17  
Description: To return the complete records from the VA call (already randomized and limited). 

\#\# JSON\_Tables

The JSON data we used in our analysis, cleaned for transformation into spreadsheet format. These spreadsheets additionally include equations which calculate the population percentage of fields for a specific element in the record. Each spreadsheet has been converted into both .xlsx and .ods format as a safeguard to preserve the integrity of the calculation formulas used.   

CHM\_Table.ods/.xlsx    
Created: 2025-11-18  

CMA\_Table.ods/.xlsx    
Created: 2025-11-19  

MET\_Table.ods/.xlsx    
Created: 2025-11-23  

VA\_Table.ods/.xlsx    
Created: 2025-12-08    
