A) [Debian-based distributions](https://github.com/HackerHarry/mffbashbot/wiki/Installation#a)<br>
B) [Windows (using Cygwin)](https://github.com/HackerHarry/mffbashbot/wiki/Installation#b)<br>
C) [Bash on Windows 10](https://github.com/HackerHarry/mffbashbot/wiki/Installation#c)<br>

### A)
You need at least basic Linux knowledge at this point.
If you don't know about basic Linux stuff, you can either try and learn it or
refrain from installing the bot. You surely understand i can't explain here how to log on to Linux or
how to edit files.

Packages like sudo, sed, wget, (p)grep etc. should be already on your box.
And as the product name suggests, you'll also need the Bash ;)

Start a terminal and enter
```
wget https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/install.sh
chmod +x install.sh
./install.sh
```
or, if you're feeling keen today, paste this into your terminal
```
bash -c "$(wget https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/install.sh -O -)"
```
This script does most of the work for you.
A wizard will guide you through the initial bot setup.

If you need to make manual changes to the config.ini, make sure to leave the
white spaces in front and behind the equal sign. Make also sure you don't use
the exclamation mark (!) for your first character of your password. Please also
don't use the single quote (') _within_ your password.

Congrats: The bot is now installed.
Find info on how to start the bot in the [manual](https://github.com/HackerHarry/mffbashbot/wiki/Manual).

You can access the bots GUI where you've installed your web server.
Just use http://IP-or-Hostname/mffbashbot/ or, if it's running locally, 
http://localhost/mffbashbot/

If you want to operate more than one farm, you can use an existing farm as a
template. The new farm's name in the example is 'inge05' :

```
harry@testbox:~$ cd ~/mffbashbot
harry@testbox:~/mffbashbot$ cp -a dummy/ inge05
```
***
### B)
Tested on Windows 7 SP1 x86 and Windows 10 x64

Donwload and start one of the [setup](https://github.com/HackerHarry/mffbashbot/releases) binaries.

Cygwin, the basis for the bot, will be installed during setup.
After that, the bot will be installed within Cygwin then a wizard will guide you
through the initial bot setup.

You can start or control the bot using the appropriate icons on your desktop
or the start menu.
Configure the bot using your web browser (I only support Mozilla Firefox).
The address is http://localhost/mffbashbot/

For manual configuration of the password, server-no. and language, see the
notes in the Linux-install section.

The [manual](https://github.com/HackerHarry/mffbashbot/wiki/Manual) gives you an insight on how to start the bot.

If you want to operate more than one farm, find some info on that in the
[manual](https://github.com/HackerHarry/mffbashbot/wiki/Manual) as well.
***
### C)
Tested on Windows 10 x64 Version 1703 Build 15063.0

The Bash installation won't be covered here.
There are several useful guides on the internet that'll help you install the
Bash on Windows, like this one:
www.windowscentral.com/how-install-bash-shell-command-line-windows-10

Once the Bash is installed, start it and follow the instructions from A).

Hint: The lighttpd server will not automatically start, if you have to restart
the Bash shell. You might have to issue a<br>
`sudo service start lighttpd` command.
