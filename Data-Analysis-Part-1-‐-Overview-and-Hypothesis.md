# Project 1: Evolution of databases creations and discontinuations
## Research Aim: Understand the evolution from 1995 to now of database creations and
discontinuations.
## Research Questions: 
1. What is the evolution over time of the number of new databases published each year?

**Hypothesis**: The number of new databases published each year increases.

**Methods**: Sort the column of first_publication from the latest year to the most current year and find the year with the most databases.

**Potential Visualizations**: Line plot

2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis**: The number of databases discontinued each year increases.

**Methods**: The FALSE currently_available databases vs the TRUE currently_available databases

**Potential Visualizations**: Area chart

3. NAR requires published databases to be maintained for at least 5 years after
publication. For databases that are currently discontinued, how long were these
databases available?

**Hypothesis**: The average lifespan of the currently discontinued databases is four years.

**Methods**: Sort the lifespan from largest number to smallest number and observe the most common number.

**Potential Visualizations**: Column chart or pie chart

## Dataset Description:
2091 entries (1 entry per databases in DB_JL dataset).
Databases never available online were excluded from the dataset.
## Variables Included:
* db_id: Unique identifier for the DB_JL dataset
* resource_name: Name of the database
* first_publication: Date of the first article publication of the database
* currently_available: TRUE if the database is available online, FALSE if not
* last_accessible_year: Date of when the discontinued database was last on online
* lifespan: How long the discontinued database was online

