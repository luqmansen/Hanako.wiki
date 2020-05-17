## Heroku (Deprecated)

This deployment method no longer supported since Hanako is walking towards microservice architecture
___
##### Prequites
1. Heroku-cli installed on your machine 
    ```
    curl https://cli-assets.heroku.com/install-ubuntu.sh | sh
    ```
2. Create your app name
    ```
    heroku create <your_app_name>
    ```
3. Heroku will do its job, then push it
    ```
    git push heroku master
    ```
4. Add Postgresql addons on heroku
    ```
    heroku addons:create heroku-postgresql:hobby-dev
    ```
   
5. Now open heroku on the browser, go to setting -> Reveal Config vars
![](https://github.com/luqmansen/Hanako/raw/master/docs/assets/heroku-config-vars.png) <br>
Look at the ```DATABASE_URL```
The format is 
    ```
    postgres://username:password@host/dbName
    ```

6. Add the config key and value <br>
 ![](https://github.com/luqmansen/Hanako/raw/master/docs/assets/create-config.png)
___
##### Importing the database
In case you working with local database and want to import it to the remote

###### Postgres
1. Dump your local database
    ```
    $ PGPASSWORD=yourpassword pg_dump -Fc --no-acl --no-owner -h localhost -U <your_db_username>  <your_dbname> > database.dmp
    ```
2. Restore it to remote database
    ``` 
    pg_restore --verbose --clean --no-owner --no-acl -h <hostname> -U <username> -d <database_name> -p 5432 database.dump
    ```
3. Enter the password on prompted line
4. Cool :D

###### MongoDB
1. Enter this command
```
mongoimport -h hostname:port -d db_name -c anime -p your_password -u your_username --file anime-offline-database-modified.json --jsonArray
```
2. Cool :D
