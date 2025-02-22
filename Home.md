# Welcome to the Skills-based-career-navigator wiki!

## Overview
This Python program provides career recommendations based on the user's soft-skills. It processes data stored in CSV files, builds a career network, and suggests suitable occupations based on a user's input. The process includes data preprocessing, network creation, and scoring occupations based on the skills provided by the user.
The system leverages libraries such as pandas, networkx, and prettytable for data manipulation, network creation, and displaying results respectively.

## Prerequisites
To run the program, you need the following Python libraries:
* **pandas**: For data manipulation and CSV handling.
* **networkx**: For creating and manipulating the career network graph.
* **prettytable**: For displaying the results in a structured table format.
* **os**: For directory and file path handling.

You can install the required libraries via pip:
pip install pandas networkx prettytable

## File Structure
The code expects the input data to be in CSV format stored in a specific directory. The directory should contain .csv files where each file represents data for a specific soft skill. Each CSV file must contain the following columns:
* **Occupation**: Occupation names.
* **Code**: A code representing a specific category of skills.
* **Skills Covered**: A percentage representing the extent of the skill coverage for each occupation.

## Functions

* **load_and_preprocess_data(data_dir)**

**Description**: This function loads CSV files from the specified directory, cleans and preprocesses the data by converting the Skills Covered into a numeric format (as a float between 0 and 1).
**Parameters**: data_dir is a string representing the path to the directory where CSV files are stored.
**Returns**: data - a dictionary where keys are skill names, and values are DataFrames containing the data for each skill. soft_skills_list - a list of soft skills (CSV filenames without extension) found in the dictionary.

* **create_career_network(data)**

**Description**: This function creates a network graph (networkx graph) that connects occupations based on shared skill codes. Occupations that share the same code are considered connected.
**Parameters**: data is a dictionary where each key is a skill, and the corresponding value is a DataFrame containing occupation data for that skill.
**Returns**: G - a networkx graph where nodes represent occupations, and edges represent shared skill codes between occupations.

* **calculate_overall_match(G, user_skills, data)**

**Description**: This function calculates a match score for each occupation based on the user's selected skills. It computes the average skill coverage for each occupation across the user-provided skills.
**Parameters**: G is the networkx graph created by create_career_network. user_skills is a list of soft skills (CSV filenames) selected by the user. data is the same dictionary returned by load_and_preprocess_data, containing DataFrames for each soft skill.
**Returns**: ranked_careers - a sorted list of tuples where each tuple contains an occupation, its match score, and its skill code.

* **recommend_careers(ranked_careers, num_recommendations=10)**

**Description**: This function generates a list of top career recommendations based on the match score. The default number of recommendations is 10.
**Parameters**: ranked_careers is the list of tuples containing occupation names, match scores, and skill codes returned by calculate_overall_match. num_recommendations is an integer specifying how many top career recommendations to return (default is 10).
**Returns**: top_careers - a list of tuples where each tuple contains an occupation, its match score, and its skill code.

## Usage

1. Ensure you have the necessary CSV files in the correct directory structure (as mentioned above).
2. Run the python script, and it will prompt you to input your soft skills (comma-separated).
3. After inputting your soft skills (e.g., communication, teamwork), the system will calculate and display the top career recommendations based on those skills.
4. the output will look like this:

`Recommended Careers:`

`> +-------------------+-------+----------------------+`
`> | Occupation        | Code  | Avg. Skills Covered  |`
`> +-------------------+-------+----------------------+`
`> | Software Engineer | 001   | 0.85                 |`
`> | Data Scientist    | 002   | 0.78                 |`
`> | Product Manager   | 003   | 0.72                 |`
`> +-------------------+-------+----------------------+`


## Error Handling

* If the specified directory is not found, an error message will be printed:
Error: Directory not found: {data_dir}
* If any issues occur while loading data, and error message will indicate the issue:
Error loading data from {data_dir}: {error_message}
* If no matching careers are found based on the user's input, the system will print:
No matching careers found.
* If no careers are available to recommend, the system will print:
No careers to recommend. Check input data.

# Conclusion
This system provides career recommendations based on a user's input soft skills, leveraging data from CSV files and network analysis. It allows users to easily match their skills to suitable careers, helping them make more informed decisions regarding their career paths.


