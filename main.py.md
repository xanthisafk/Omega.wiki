Main file of bot. Running this runs the bot.


***


#### Imports
* discord, discord.ext (commands, tasks)
* os
* asyncio
* loggers.logger
* os (path)
* config


***


### change_presence() function
##### task loop (60 seconds)
Used to change presence activity of bot every 60 seconds.

There are 3 different activities built in but more can be added. 


***



### on_ready() event
Triggers when bot is ready.

Checks if debug channel exist. If it does, sends a message about where it is hosted. *Check `exists` for more*,

Prints `Ready to go` and starts the `change_presence` task.


***



### load() command
args:
* ctx : discord.Context -> Default context that discord sends.
* extenstion : str -> Name of extension to be loaded. By default it is set to `None`.

If no extension parameter is passed then it loads all available cogs in `cogs/` folder. 
If there is an extension parameter then it only loads the given cog.

Reacts with `👍` if cog was successfully loaded.

Puts a message on terminal as well.
Logs use to `admin_logger`


***



### load() error
args:
* ctx: discord.Context -> Default context that Discord sends.
* error: Exception -> Information of what error occured.

If error is `CommandInvokeError`, `ExtensionNotLoaded` or `ExtensionAlreadyLoaded` then it prints the simple text to terminal. Also reacts with `👎`.

If error is different than those than it raises it. 
PS. Support for more errors will be added once I start getting them.

Logs the error to `admin_logger`


***



### unload() command
args:
* ctx : discord.Context -> Default context that discord sends.
* extenstion : str -> Name of extension to be unloaded. By default it is set to `None`.

If no extension parameter is passed then it unloads all available cogs in `cogs/` folder. 
If there is an extension parameter then it only lunoads the given cog.

Reacts with `👍` if cog was successfully unloaded.

Puts a message on terminal as well.
Logs use to `admin_logger`


***



### load() error
args:
* ctx: discord.Context -> Default context that Discord sends.
* error: Exception -> Information of what error occured.

If error is `CommandInvokeError`, `ExtensionNotLoaded` or `ExtensionAlreadyLoaded` then it prints the simple text to terminal. Also reacts with `👎`.

If error is different than those than it raises it. 
PS. Support for more errors will be added once I start getting them.

Logs the error to `admin_logger`


***



### reload() command
args:
* ctx : discord.Context -> Default context that discord sends.
* extenstion : str -> Name of extension to be reloaded. By default it is set to `None`.

To reload, it unloads the cog and then loads them again.

If no extension parameter is passed then it reloads all available cogs in `cogs/` folder. 
If there is an extension parameter then it only reloads the given cog.

Reacts with `👍` if cog was successfully reloaded.

Puts a message on terminal as well.
Logs use to `admin_logger`


***



### reload() error
args:
* ctx: discord.Context -> Default context that Discord sends.
* error: Exception -> Information of what error occured.

If error is `CommandInvokeError`, `ExtensionNotLoaded` or `ExtensionAlreadyLoaded` then it prints the simple text to terminal. Also reacts with `👎`.

If error is different than those than it raises it. 
PS. Support for more errors will be added once I start getting them.

Logs the error to `admin_logger`


***




_A for loop is set here to load all cogs when starting the bot_


***



### on_command_error() event
This gets triggered when there is an error.
args:
* ctx: discord.Context -> Default context given by discord
* error: Exception -> Instance of error

If error is an instance of `commands.CommandNotFound` then it prevents it from getting to terminal.
If error is an instance of `commands.MemberNotFound` it is highly likely that it was triggered by the command in `cogs/emotes.py`. So it sends a text to chat saying `Member "member" not found."`
If error is an instance of `commands.MissingRequiredArgument` then it sends a message saying `"Invalid arguments. Please try again."`.

Each error prints out a succint error message to terminal.

If error is none of these then it raises it.
PS. I will add support for more errors once i encounter them.

Each error is logged to `error_logger`

