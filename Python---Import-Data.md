## Import data through Python:
1. Import CSV
2. Import XLSX file
3. Import directly from database

### Import CSV
Reference: https://www.shanelynn.ie/python-pandas-read_csv-load-data-from-csv-files/
http://realpython.com/python-csv/
https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_excel.html
Data from: https://www.kaggle.com/jessemostipak/hotel-booking-demand

--- Sample Code from Reference----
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

-- Own code using Hotel Booking sample data from Kaggle --

`df = pd.read_csv('C:/Users/aliyah.misri/Downloads/hotel_bookings.csv', sep=',', quotechar='"', encodings='utf8')`

to define file path , separator, quotecharacter which by default is ", and encodings


Further learnings :
1. On the format of read_csv