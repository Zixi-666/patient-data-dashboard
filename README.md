# Patient Data Dashboard

**Individual university coursework case study | Java web development | 2026**

An educational web application for exploring, managing and summarising structured patient records. Developed as an individual first-year Object-Oriented Programming coursework project at UCL. This portfolio case study describes the project at a high level rather than distributing an assessed solution.

## Project features

- Dashboard with summary statistics and a paginated record list.
- Keyword search across records and a patient-detail view.
- Create, update and delete operations.
- Data visualisation using charts and categorical summaries.
- Export of records in CSV and JSON formats.

## Technical stack

Java 21 · Jakarta Servlets · JSP · Maven · Embedded Apache Tomcat · Chart.js · HTML/CSS

## Architecture

The application separates data processing and object-oriented models from request-handling controllers and presentation views. The model layer represents tabular data, loads CSV records and supports search, aggregation and export; servlets connect these operations to JSP pages.

## Learning and further development

The project illustrates object-oriented design, server-side Java, web-layer separation and structured-data processing. Potential follow-up work includes CSV parsing edge cases, automated regression tests, input validation, and a demo using entirely fictional records.

## Privacy and academic integrity

This is a documentation-only portfolio case study. Original assessed coursework, supplied datasets, private feedback, and generated build artifacts are intentionally excluded. No patient records are included. The application has not been independently rebuilt or tested for this portfolio review, and it is not intended for clinical or production use.

Portfolio documentation was prepared with AI assistance from the original submitted project; this does not imply new functionality or test results.
