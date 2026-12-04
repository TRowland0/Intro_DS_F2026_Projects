
# Final Project: When Chicago Food Inspections Fail
## Project Overview
This project explores food inspection outcomes at Chicago food establishments through exploratory data analysis and data visualization. 
The analysis focuses on how the reason for an inspection relates to its likelihood of failure,
while also examining seasonal trends, facility types, risk levels, and recorded violations.

### Research Question
*How do failure rates compare across routine inspections, complaint-driven inspections, and re-inspections at Chicago food establishments?*

## Dataset Information
- **Dataset:** Food Inspections
- **Source:** [Chicago Data Portal](https://data.cityofchicago.org/Health-Human-Services/Food-Inspections/4ijn-s7e5)
- **Date Downloaded:** November 23rd, 2026
- **Description:** This information is derived from inspections of restaurants and other food establishments in Chicago from January 1, 2010 to the present.
 Inspections are performed by staff from the Chicago Department of Public Health’s Food Protection Program using a standardized procedure. The results of the inspection are inputted into a database,
then reviewed and approved by a State of Illinois Licensed Environmental Health Practitioner (LEHP).
The original dataset contained 318,725 rows and 17 columns. After cleaning, the dataset contained 312,145 rows and 9 columns.

### Dataset Columns
| Column | Description |
|---| --- |
| Inspection ID | Unique identifier for each inspection |
| Facility Type | Indicates the type of establishment that was inspected and its services |
| Risk | Shows food-safety level risk depending on how food is handled and served |
| Inspection Date | The date the inspection was done |
| Inspection Type | The reason for the inspection |
| Results | The outcome of the inspection |
| Violations | Recorded issues regarding food-safety |
| Latitude | The latitude of the establishment |
| Longitude | The longitude of the establishment |

### Focused Inspection Types
| Inspection Type | Description |
| --- | --- |
| Canvass | Routine unannounced food inspections |
| Complaint | Inspections prompted by a food-safety complaint |
| Re-Inspection | Follow-up inspections done after a previous inspection |

## Tools Utilized
- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly Express
- Jupyter Notebook
## Key Findings
Complaint inspections had the highest failure rate: 29.9% of completed inspections failed, compared with 22.6% for Canvass and 9.7% for Re-Inspections.
Canvass accounted for the most failures: 29,850 of 47,115, or 63.4%, across the three groups.
Monthly failure rates varied across years, but December had the lowest median at 19.4%. Summer months generally had higher median failure rates.

## Repository Contents
| File Type | Description |
| --- | --- |
| Jupyter Notebook (.ipynb) | Contains the Python code, statistical summaries, data visualizations, and interpretations developed throughout the project. |
| HTML File (.html) | A rendered version of the Jupyter Notebook to showcase the output of the code. |
| Final Report (.pdf) | A detailed explanation of the work done for this project, its findings, visualizations, and takeaways. |
| Final Presentation (.pdf) | A visual summary of the research process and findings. |
| README.md | Provides an overview of the project and an explanation of its parts. |
| Cleaned Chicago Food Inspection CSV (.csv) | Contains the altered and cleaned Chicago Food Inspections dataset that
was used for this project's analysis. |

## Project Contributor
**Taylor Rowland:** Independently coded, cleaned, and analyzed the dataset. Created presentation, github, and web portfolio to demonstrate work.
