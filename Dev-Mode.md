# Dev Mode (Developer Mode)

## Usage

Dev Mode is only for game developers and activated this features:

  - cheating
  - editor
  - full debugging log

## HowTo active Dev Mode

To activate the "**Dev Mode**" you have to find the "**general.pref**" in your <user.home>/.leeks-and-dragons/pref directory.\
On windows you can find this file here: **C:/Users/<Username>/.leeks-and-dragons/prefs**\
\
**Important**: Game should not be running, else this file will be overriden!\
Open and edit this file with a text editor.\
This file is saved in [JSON format](https://de.wikipedia.org/wiki/JavaScript_Object_Notation).\
\
Example Content:\
```json
{"logo_splash_screen":true,"dev_mode":false,"engine_version":1,"engine_splash_screen":true}
```

You have to change value of "dev_mode" from false to true. Then start the game and dev mode is activated now.