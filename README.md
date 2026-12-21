# Cybersecurity-project
This project uses MySQL to analyse cybersecurity activities across multiple organizations. The dataset contains information about organizations, users, systems, security incidents, login activities and network events.
# Cybersecurity Incident Analysis Using MySQL

The main objective was to explore the data, identify patterns in reported security incidents and examine how security activities vary across organizations, industries, systems and user roles.

 Business Requirements and Analysis

The analysis began by examining the overall distribution of security incidents across different severity levels to understand the volume of reported incidents and how they were classified. I then explored incident activity across industries to identify which sectors recorded the highest number of security incidents.

To understand how incidents changed over time, I analysed monthly incident trends using date functions in MySQL. I also examined the different types of incidents and calculated their percentage contribution to the overall number of reported cases.

At the organizational level, I identified the ten organizations with the highest number of reported incidents. I further examined systems associated with security incidents, considering their operating system types and criticality levels.

Another important part of the analysis focused on login activities. I calculated the total number of login attempts, separated successful and failed attempts, and determined their respective percentages. I also examined failed login activities across different user roles to understand how unsuccessful authentication attempts were distributed.

Finally, I analysed network events by event type and severity and identified organizations with the highest number of Critical and High-severity incidents.

 Tools and Technologies

- MySQL
- MySQL Workbench
- SQL

 SQL Techniques Applied

Throughout the project, I applied several SQL techniques to extract and analyse information from the relational datasets. These included INNER JOIN operations to combine related tables, aggregate functions such as COUNT and SUM, GROUP BY and ORDER BY for summarising and organizing results, and CASE statements for conditional calculations.

I also used subqueries to calculate incident percentages, DATE_FORMAT to analyse monthly incident trends, DISTINCT to avoid counting the same incident more than once in system-level analysis, and ROUND to present percentage calculations clearly.

 Business Value and Insights

The analysis provides a structured view of cybersecurity activities across different organizations. By examining incident severity, industry distribution and monthly trends, the project helps highlight patterns in reported security incidents.

The login analysis provides an overview of authentication activities, while the network event analysis helps identify the distribution of network events across different severity levels. Examining incidents at the organizational and system levels also provides a basis for identifying areas that may require further security investigation.

These findings can support management in prioritizing security reviews, improving monitoring processes and making more informed cybersecurity decisions.


This project demonstrates how MySQL can be used to address practical business requirements through relational database analysis. By combining multiple datasets and applying SQL techniques, I transformed raw cybersecurity records into structured information that can support security monitoring and organizational risk assessment.

