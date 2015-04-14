Welcome to the wikimedia-bot wiki!

How to set up the wm-bot
==========================

You will need a server with any operating system that can run mono, in this example we use ubuntu:

* Download mono (you can install only few parts, but mono-complete is best as it contains everything needed):
 * `sudo apt-get install mono-complete make git`
* Create a user account for a bot:
 * `sudo useradd -m -r wm-bot`
* Switch to newly created user and get a source code of bot

```
    sudo su - wm-bot
    git clone http://github.com/benapetr/wikimedia-bot src
    cd src
    make
```

* Now create a folder for bot, for example ~/prod
```
    mkdir ~/prod
    cd ~/prod
    mkdir modules
    cp -r ../src/scripts ../src/bin/configuration ../src/bin/*dll ../src/bin/*exe .
    cp ../src/bin/modules_debug/* modules
```
* Update configuration file
```
    cd configuration
    vim wmib.conf
```
* Now you can start the bot by running:
```
    cd ~/prod
    mono wmib.exe
```

## Setting up user accounts
Create file `<bot-home>/configuration/admins` (for example `~/prod/configuration/admins`) that contain list of global users in following format:
* Simple format
```
regex of hostname|group
```
For example:
```
.*|root
```
Would give everyone root permissions

* Password format

```
.*|root|password|username
```
Create also a login for telnet interface
