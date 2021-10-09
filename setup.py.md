`Setup.py` file is used to create `config.py` file when launching bot for the first time.

Information to be entered are:
* Client prefix
* Client Secret
* Owner ID
* Database Name
* Database Host
* Database Username
* Database Password
* Debug channel (Optional)

After entering all the information correctly, It creates a `config.py` file containing all this information. After which `main.py` can be run without any errors popping up.

***

prefix: str -> Any string works here. This will be the bot trigger word.
secret:str -> Discord bot secret which is obtained from Discord.
owner:int -> ID of owner of bot. This can be turned into a list of IDs if `config.py` is changed.

db_name:str -> Name of database that was set during it's creation.
db_host:str -> Host of the database. If yours is locally hosted then its `localhost`.
db_user:str -> Your username that you use to login to database.
db_pass:str -> Your password that you use to login to database.

debug:int -> A channel ID where the bot will send logs and error messages. Bot must be in the server for this to work.

Optional questions:
Asks the user if they have a database setup. If yes the lets them enter database information. If no, then asks them to setup one and exits.

Another question asked is they want to setup a debug channel. If no then continuous without it. If yes then asks for channel ID and updates the `config.py`.

#### To-Do
* Make it so that it deletes the contents of previous before writing a new one.
* Make it so that it asks again for some questions instead of exiting.
* A local JSON document for ATKs so that users can skip the need of a database.
* Make debug channel actually receive logs.