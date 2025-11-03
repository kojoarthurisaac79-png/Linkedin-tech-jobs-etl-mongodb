 LinkedIn Tech Jobs ETL Pipeline (MongoDB)

 Project Overview

This project demonstrates a complete ETL (Extract, Transform, Load) process performed on a dataset containing LinkedIn Tech Jobs. The goal was to clean and structure job data for analysis and storage in MongoDB, a NoSQL database.

The project highlights practical data engineering steps — from raw CSV data to a clean and queryable NoSQL dataset.



 Data Source

The dataset used:
final_data.csv
It contains LinkedIn job listings with the following key columns:
	•	Company_name
	•	Designation
	•	Location
	•	Total_applicants
	•	Employee_count
	•	Industry
	•	Skills such as PYTHON, SQL, MONGODB, DJANGO, TENSORFLOW, etc.



 ETL Process

1. Extract

The raw CSV file final_data.csv was imported into Pandas for initial exploration and inspection.

2. Transform

Data cleaning steps included:
	•	Handling missing or inconsistent values
	•	Removing duplicates
	•	Applying RegEx (Regular Expressions) to clean text fields (e.g., removing unwanted characters or symbols)
	•	Normalizing company names and job titles
	•	Converting numerical fields to proper data types
	•	Resetting index after data cleaning for consistency

3. Load

The cleaned dataset was loaded into MongoDB under the collection name:
linkedin_tech_jobs_cleaned



 Tools & Technologies Used
	•	Python 
	•	Pandas – data manipulation
	•	NumPy – handling missing values
	•	Regular Expressions (RegEx) – pattern-based data cleaning
	•	MongoDB – data storage and querying
	•	MongoDB Compass – visualization and validation of the loaded data



 Database Info
	•	Database Name: tech_jobs_db
	•	Collection Name: linkedin_tech_jobs_cleaned



 Project Outcome

After the ETL process:
	•	The dataset became fully structured and ready for analysis.
	•	The data was successfully stored in MongoDB, enabling flexible queries such as job filtering by skills, location, or experience level.



 Next Steps
	•	Automate the pipeline for regular data updates
	•	Integrate data visualization dashboards
	•	Perform job trend analysis across technologies



 Author

Isaac Arthur
Data Engineering Enthusiast | Python | SQL | MongoDB | ETL Pipelines

 Ghana