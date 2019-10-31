# DB Normalization
- Three main reasons to normalize your database: 1) Minimize duplicate data. 2) Avoid data modification issue. 3) Simplify queries.
- By breaking a table into multiple tables that serve singular purpose, it optimizes the data query process.
- There are three common forms of database normalization and they are progressive.
- This means that to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form, and 2nd normal form must adhere to those for 1st normal form. 
- The three forms:
1. First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
1. Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
1. Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key