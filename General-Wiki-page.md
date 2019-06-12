# Back-end
## InfluxDB - time series database
This database holds song data per user per timestamp, which makes it possible to request song data over time. The main use for this database is of the data which will be used for analysis.
### Database - songs  --  (format)
The database holds several measurements of listened songs per user:
- time 
- acousticness 
- artistid 
- danceability 
- duration_ms 
- energy 
- genres 
- intrumetalness 
- key 
- liveness 
- loudness 
- mode 
- songid 
- speechiness 
- tempo 
- time_signature 
- valence

Below you can see a screenshot of a time series of a user and sample measurements.

![InfluxDB songs example](https://i.ibb.co/4m3nYgm/influxdb-example.png)

### Database - moods - (format)

Like the other database, this one holds measurements as well. These measurements are also the userid's of the users. 

The use of this database is to track the average mood of a user over time. The mood is currently determined using two metrics forming a 2-d vector space:

- excitedness
- happiness

as such, these two are columns in the database. For processing purposes the amount of songs used for this average is stored as well in the column
- songcount

Finally, a timestamp is also stored of the moment when the average is taken. This average is calculated periodically, which at this moment is every 15 minutes.

Below we can see sample entries:

![InfluxDB moods example](https://i.ibb.co/JyN77J6/image.png)

### InfluxDB usage
This database can either be accessed using `influx` in the command-line and follow steps as show at the [getting started](https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/) page of InfluxDB. Some useful queries:
- `show databases`
- `use <database name>`
- `show measurements`
- `select <selection> from <measurement>`
This is useful for quick checking of the database.

However the main usage of the database is through the [python client](https://github.com/influxdata/influxdb-python). There is a good getting started guide [here](https://www.influxdata.com/blog/getting-started-python-influxdb/). 
A client is made:
`client = InfluxDBClient(host, port)`

A database is selected:
`client.switch_database('database')`

Data is written using the **JSON** format
`client.write_points(json_data)`

Data is queried and returned in **JSON** format:
`client.query(query).raw`

## SQL DB - Relational Database
The SQL database is mainly used for storage of user data which the front-end queries. This includes items such as usernames, userid's, previous analysis results, songids and their corresponding names etc.

### Database design
WIP voorlopige database design
![asd](https://i.ibb.co/w0ZSDQX/image.png)

### Database usage


# Front-end

# Analysis
