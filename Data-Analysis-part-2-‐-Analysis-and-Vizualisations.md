## Research Aims: 
Understand the evolution from 1995 to now of database creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

What did you calculate? How did you calculate it? I calculated how many databases have been published in one year for every year from 1991 to 2022. I calculated this by using the function: =COUNTIF(dataset_project1!C$2:C$2091, 'RQ1-2'!A2). 

What are your main results? There has been an increase in the number of new databases published each year.

What are your conclusions/final observations? Over time people have evolved technology into more simple formats, which allows for easier access to research and knowledge.

2. What is the evolution over time of the number of databases discontinued each year? 

What did you calculate? How did you calculate it? I calculated how many databases have been discontinued in one year for every year from 1991 to 2022. I calculated this by using the function: =COUNTIF(dataset_project1!E$2:E$916,'RQ1-2'!A2).

What are your main results? There has been an increase in the number of databases discontinued each year.

What are your conclusions/final observations? As people have evolved technology for more research and knowledge, people realized of how many past databases were false.

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available?

What did you calculate? How did you calculate it? I calculated the lifespan with the number of discontinued databases. I calculated this by using: =COUNTIF(dataset_project1!F$2:F$916, 'RQ3'!A2)

What are your main results? The discontinued databases that had a lifespan of more than 10 years had the highest proportion.

What are your conclusions/final observations? As people become more knowledgeable, they realized of how many things in past were incorrect.

## Dataset description:

2091 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- currently_available: TRUE if the database is available online in 2024, FALSE if not
- last_accessible_year : If the database is not accessible in 2024, date of the last accessible year archived in the wayback machine
- lifespan: Difference between creation date and last accessible date
