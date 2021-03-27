[Windows using Cygwin](https://github.com/HackerHarry/mffbashbot/wiki/Installation#Windows-using-Cygwin)<br>
[Debian-based GNU/Linux distributions](https://github.com/HackerHarry/mffbashbot/wiki/Installation#Debian-based-GNULinux-distributions)<br>
[Windows 10 Subsystem for Linux](https://github.com/HackerHarry/mffbashbot/wiki/Installation#Windows-10-Subsystem-for-Linux)<br>

### Windows using Cygwin
Tested on Windows 7 SP1 x86 and Windows 10 x64

Donwload and start one of the [setup](https://github.com/HackerHarry/mffbashbot/releases) binaries.
Cygwin, the basis for the bot, will be installed during setup.
Windows might ask you if it's OK to allow `lighttpd.exe` through your Firewall. **Please permit that**.
After installation, you can tell the bot which farms to process.<br>
Using your browser. surf to [http://localhost/mffbashbot/](http://localhost/mffbashbot/) and<br>
simply use the `+ Farm` Button. You can also configure the bot using a browser.

You can start or control the bot using the appropriate icons on your desktop
or the start menu.

For manual configuration of the password, server-no. and language, see the
notes in the Linux install section.

The [manual](https://github.com/HackerHarry/mffbashbot/wiki/Manual) gives you a deeper insight on how to start the bot.
***
### Debian-based GNU/Linux distributions
You need at least basic Linux knowledge at this point.<br>
Please understand i can't explain here how to log on to Linux or
how to edit files.

Packages like sudo, sed, wget, (p)grep etc. should be already on your box.
And as the product name suggests, you'll also need the Bash ;)

Start a terminal and enter
```
wget https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/install.sh
chmod +x install.sh
./install.sh
```
or, if you're feeling keen today, paste this one-liner into your terminal
```
bash -c "$(wget https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/install.sh -O -)"
```
This script does most of the work for you. Please mind, the used web server **lighttpd** will be using port 80. If port 80 is already occupied by another servivce, let's hope you can relocate one of the services
.
After installation, use your browser to add farms using the localhost address mentioned below and the `+ Farm` button.

If you need to make manual changes to the config.ini, make sure to leave the
white spaces in front and behind the equal sign. Make also sure you don't use
the exclamation mark `!` for your first character of your password. Please also
don't use the single quote `'` _within_ your password.

Congrats: The bot is now installed.
Find info on how to start the bot in the [manual](https://github.com/HackerHarry/mffbashbot/wiki/Manual).

You can access the bots GUI where you've installed your web server.
Just use http://&lt;IP or Hostname&gt;/mffbashbot/ or, if it's running locally, 
http://localhost/mffbashbot/
***
### Windows 10 Subsystem for Linux
Tested on Windows 10 x64 Version 1703

The [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) installation won't be covered here.
There are several useful guides on the internet that'll help you install the
Bash on Windows, like [this](https://docs.microsoft.com/en-us/windows/wsl/install-win10) one.

The WSL version 1 should suffice.

Once WSL is installed, start it and follow the instructions from [here](https://github.com/HackerHarry/mffbashbot/wiki/Installation#Debian-based-GNULinux-distributions).

Hint: The lighttpd server will not automatically start, if you have to restart
the Bash shell. You might have to issue a<br>
`sudo service start lighttpd` command.
