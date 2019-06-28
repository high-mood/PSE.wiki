1. Download the project https://github.com/high-mood/PSE-WEB
2. [Create a Spotify application](https://developer.spotify.com/dashboard/applications)
3. Create a MYSQL database 
4. [Create an Influx database](https://docs.influxdata.com/influxdb/v1.7/introduction/installation/)
4. Modify `example_config.py` and rename to `config.py` 
5. Setup a cronjob or supervisor for the workers within the root directory of the project
6. Test the application using the built-in flask server (Do not use this for production, use something such as uWSGI + NGINX)