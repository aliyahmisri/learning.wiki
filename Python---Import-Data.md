## Import data through Python:
1. Import CSV
2. Import XLSX file
3. Import directly from database

### Import CSV
Reference: https://www.shanelynn.ie/python-pandas-read_csv-load-data-from-csv-files/

--- Sample Code----
***
`# Load the Pandas libraries with alias 'pd' `

`import pandas as pd `

`# Read data from file 'filename.csv' `

`# (in the same directory that your python process is based)`

`# Control delimiters, rows, column names with read_csv (see later) `

`data = pd.read_csv("filename.csv") `

`# Preview the first 5 lines of the loaded data `
`data.head()`
***

