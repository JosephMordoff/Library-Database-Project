Construction of a working relational database for a small public library. Three CSV data files — one for books, one for members, and one for book loans — are available in the GitHub repository. The notebook will download those files, create the appropriate SQLite tables, load the data, and then answer a set of analytical questions using SQL queries.

Designs a normalized three-table relational schema from CSV source files.
Implements PRIMARY KEY and FOREIGN KEY constraints in SQLite using Python's sqlite3 module.
Loads CSV data into SQLite tables using the csv module or pandas.
Writes SQL queries that span multiple tables using JOIN, WHERE, GROUP BY, and HAVING.
Identifies and handles data quality issues (nullable columns, date formatting).
