Bot's secrets keys and configurations are stored here. It will be created after you successfully run `setup.py`.

***

### General
* PREFIX -> A string that is used to trigger the  bot.
* SECRET -> Bot's secret key found in your bot's application page.
* OWNER ->  ID of Discord users who can give admin level commands such as `load` and `unload`. Can be a list.

### Database
* DB_NAME -> String containing name of database.
* DB_HOST -> String containing host URL. If you are self hosting then it is `localhost`
* DB_USER -> String containing the username used to log in to database.
* DB_PASS-> String containing the password used to log in to database.

### Debug
* DEBUG -> ID of channel where logs are sent to. 
    * Where slash commands appear first (future feature).