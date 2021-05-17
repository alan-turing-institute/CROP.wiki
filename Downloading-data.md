This page explains how to download data from the database.

# Requirements

- You need to be given access to the database by sharing your IP address with the platform administrators.
- You need the following packages installed on your machine:

psycopg2
datetime
os
pandas

# Accessing the data

The sample code for downloading data is available in the GitHub folder. The passwords are hidden from public view, so please contact the administrators for access to the usernames and passwords.

The code corresponds to the following steps:

1. Connect to the database. For this, you will need a username and password.
``` python
conn = psycopg2.connect(
    host=crop_host,     port=crop_port,    dbname=crop_dbname, user=crop_user, password=crop_password)

cur = conn.cursor()
```

2. Select the period for which you would like to access the data available
``` python
dt_to = datetime.now()
dt_from = dt_to + timedelta(days=-365*2)
```

> Note: the data period available will depend on the chosen data.

3. Make a query for the columns and time period desired

Example for accessing the energy data:
``` python
sql_command = """SELECT * FROM energy_data WHERE energy_data.timestamp >= '%s' AND energy_data.timestamp < '%s'""" % (dt_from, dt_to)


df_energy = pd.read_sql(sql_command, conn)
df_energy.head()
df_energy.tail()
```

4. Save the data as a csv file.

Change directory to "your_folder_location" (in our case LatestData folder in the OneDrive)

```python
os.chdir("your_folder_location")
df_energy.to_csv(data_folder +"\Energy_raw.csv")
```
You should now have a saved file on your computer with the latest data.

# Tables available

The database is organised by data tables. This section summarises the different tables available and the data they contain:

- 


