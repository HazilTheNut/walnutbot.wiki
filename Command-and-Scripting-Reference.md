[Back to Main Page](https://github.com/HazilTheNut/walnutbot/wiki)

# Command and Scripting Reference

Walnutbot supports a wide range of commands used to manage almost all aspects of the bot. Accordingly, the UI mirrors the behaviors of these commands to provide a unified functionality regardless if you are running the bot through the UI, or through sending commands to the bot.

## Running Commands

When running commands through Discord, commands take the following format:

`?<command> [subcommands..] [args..]`

Otherwise, in all other cases, commands take the following format:

`<command> [subcommands..] [args..]`

Where `?` is replaced with `command_char`, and each subcommand and argument is separated with a space.

### Quotation-Wrapping and Character Escaping

For command arguments containing spaces, you can wrap the whole input string in quotation marks to keep them from being separated. Accordingly, to include quotation marks in an argument, you can use backslashes to escape quotation marks and other backslashes. For example, the command below adds a sound called `"air quotes"` to the Soundboard:

`sb add "air quotes" ~~\sounds\air quotes.mp3`

But for it to run correctly, it would have to look like this:

`sb add "\"air quotes\"" "~~\\sounds\\air quotes.mp3"`

### Relative File Paths

Walnutbot does not inherently parse relative file paths, and instead includes the macros `~~/` and `~~\`, which will automatically expand themselves into the folder in which the .jar is running from. The demonstration above used the relative file paths to access the `sounds` directory , which occupied the same directory as the .jar executable.

## Command Permissions

### User Permission Levels

Discord users may be of three types of users when running commands accepted by Walnutbot:

* User : The default state for all Discord users. 
* Admin : Administrators of the bot, who are typically granted the ability to run more commands. Commands `perms admin add USER#1234` and `perms admin remove USER#1234` manage who has Admin permissions.
* Blocked : Users who have blocked access from the bot, and cannot run any commands. Commands `perms blocked add USER#1234` and `perms blocked remove USER#1234` manage who is blocked from using the bot.

### Command Permission Bytes

Each command is associated with a byte that encodes which user permissions are satisfactory for running the command. Accordingly, the value of `perm_COMMAND` in `settings.ini` is the byte associated with a particular command (Where `COMMAND` is replaced with the command in question).

The byte is arranged as follows:

| Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| *Unused* | *Unused* | *Unused* | *Unused* | *Unused* | INTERNAL* | ADMIN | USER |

Setting a bit to a 1 means users of that type may run the command. For example, setting the byte to a `2` means only admins may run the command, while a `3` allows anyone to run the command. Bit 2, called `INTERNAL`, is always treated as a one, and is exclusively used to describe commands the bot sends to itself.

## Command Reference

The following are the commands supported by Walnutbot:

| Command | Arguments | Description |
| ------- | --------- | ----------- |
| `connect` | `<server> <channel>` | Makes the bot connect to a particular voice channel
| `connect list` |  | Lists all voice channels available to the bot
| `disconnect` |  | Makes the bot disconnect from its connected voice channel
| `help` | `[command]` | Displays the help message
| `jb` | `<url>` | Requests a song, putting it on the Jukebox queue
| `jb clearqueue` |  | Clears the Jukebox Queue
| `jb deque` | `<pos>` | Removes the song at pos in the Jukebox Queue
| `jb dfl` | `<page>` | Lists the songs in the Jukebox Default List
| `jb dfl add` | `<url>` | Adds a song to the Jukebox's Default List
| `jb dfl disable` |  | Sets the Default List to nothing, disabling it.
| `jb dfl load` | `<uri>` | Loads a playlist, either online or a local file, as the Default List
| `jb dfl modify` | `<pos> [args..]` | Modifies the properties of a Soundboard sound
| `jb dfl new` | `<path>` | Creates a new Jukebox playlist and sets the Default List to that new list
| `jb dfl remove` | `<pos>` | Remove a song from the Default List
| `jb list` | `<page>` | Lists the songs in the Jukebox Queue
| `jb loop` | `<true\|false>` | Sets whether the Jukebox should loop the currently-playing song.
| `jb pause` |  | Pauses the Jukebox player
| `jb play` |  | Starts / unpauses the Jukebox player
| `jb postpone` | `<pos>` | Moves queued song at pos to the end of the Jukebox Queue
| `jb shuffle` |  | Shuffles the Jukebox Queue
| `jb skip` |  | Skips the current song in the Jukebox
| `perms` | `<admin\|blocked> <add\|remove> <user>` | Manages user permissions
| `sb` | `<sound name>` | Plays a sound from the Soundboard
| `sb add` | `<sound name> <url>` | Adds a sound to the Soundboard
| `sb list` |  | Lists the available sounds in the Soundboard
| `sb modify` | `<sound name> [args..]` | Modifies the properties of a Soundboard sound
| `sb remove` | `<sound name>` | Removes a sound from the Soundboard
| `sb sort` |  | Sorts the Soundboard list with an A-Z ordering
| `sb stop` |  | Forcibly stops the Soundboard player.
| `sb url` | `<url>` | Play audio from a url as a Soundboard sound
| `script` | `<file>` | Reads a text file as a series of commands
| `status` |  | Prints out the current status of the bot.
| `vol` | `<channel> <volume>` | Changes the volume settings.