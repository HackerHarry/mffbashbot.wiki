A) [Debian-basierte Distributionen](https://github.com/HackerHarry/mffbashbot/wiki/DE:Installation#a)<br>
B) [Windows (mit Cygwin)](https://github.com/HackerHarry/mffbashbot/wiki/DE:Installation#b) **Die GUI funktioniert momentan mit Cygwin nicht**<br>
C) [Bash auf Windows 10](https://github.com/HackerHarry/mffbashbot/wiki/DE:Installation#c)<br>

### A)
Grundsätzliches Linux-Wissen wird an dieser Stelle vorausgesetzt.
Solltest Du über dieses Wissen nicht verfügen, ist es empfehlenswert, sich
dieses anzueignen oder im Zweifel von einer Installation des Bots abzusehen.
Erklärungen darüber, wie man sich z.B. anmeldet, oder Dateien editiert sind
nicht Teil dieser Dokumentation.

Pakete wie sudo, sed, wget, (p)grep und so weiter sollten schon installiert
sein. Und wie der Name schon vermuten lässt, muss auch die Bash an Bord sein. ;)

Starte ein Terminal und setze folgende Befehle ab:
```
wget https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/install.sh
chmod +x install.sh
./install.sh
```
Ab hier erledigt das heruntergeladene Skript einige Arbeit.
Ein Assistent führt durch die Ersteinrichtung des Bots.

Solltest Du die config.ini von Hand anpassen ist darauf zu achten, dass die
Leerschritte vor und nach dem Gleichheitszeichen erhalten bleiben. Das erste
Zeichen des Passwortes darf kein Ausrufezeichen (!) sein! Auch das Hochkomma (')
sollte innerhalb des Passwortes vermieden werden.

Im Prinzip ist der Bot nun fertig installiert.
Wie man den Bot startet, steht im [Manual](https://github.com/HackerHarry/mffbashbot/wiki/DE:Manual).

Die GUI zum steuern des Bots erreichst Du dort, wo Dein lighttpd Webserver
läuft. Dort unter http://IP-oder-Hostname/mffbashbot/ oder wenn er auf Deinem
lokalen Rechner läuft http://localhost/mffbashbot/

Wenn Du mehr als eine Farm betreiben möchtest, kannst Du das selbstverständlich
tun. Dazu kopierst Du einfach eine vorhandene Farm als Vorlage für die neue
Farm. Im folgenden Beispiel ist der Name der neuen Farm 'inge05' :
```
harry@testbox:~$ cd ~/mffbashbot
harry@testbox:~/mffbashbot$ cp -a dummy/ inge05
```
***
### B)
Getestet unter Windows 7 SP1 x64

Lade das [Setup-Programm](https://github.com/HackerHarry/mffbashbot/raw/master/mffbashbot-setup.exe) oder das [64 bit Setup](https://raw.githubusercontent.com/HackerHarry/mffbashbot/master/mffbashbot-setup-x64.exe) herunter und starte es.<br>
Im Verlauf der Installation wird Cygwin heruntergeladen und installiert.
Anschliessend wird der Bot innerhalb Cygwin installiert dann führt ein Assistent
durch die Ersteinrichtung des Bots.

Über die passenden Ikonen im Startmenü oder auf dem Desktop kann der Bot
gestartet und gesteuert werden.
Deinen Bot kannst Du nun mit Deinem Browser (unterstützt wird meinerseits nur
Firefox) konfigurieren. Die Adresse lautet http://localhost/mffbashbot/

Zum manuellen Einstellen von Passwort, Servernummer, etc. siehe Hinweise im
Linux-Installationsbereich.

Hinweise zum Starten des Bots stehen im [Manual](https://github.com/HackerHarry/mffbashbot/wiki/DE:Manual).

Wer mehrere Farmen betreiben will, findet ebenfalls im [Manual](https://github.com/HackerHarry/mffbashbot/wiki/DE:Manual) wertvolle Infos.
***
### C)
Getestet unter Windows 10 x64 Version 1703 Build 15063.0

Die Installation der Bash wird hier nicht erklärt.
Es gibt zahlreiche Anleitungen im Internet, welche die Installation
anschaulich darstellen. Zum Beispiel diese:
www.pcwelt.de/ratgeber/Windows-10-Linux-Bash-Powershell-10026342.html

Sobald die Bash installiert ist, starte sie und fahre fort bei [A)](https://github.com/HackerHarry/mffbashbot/wiki/DE:Installation#a).

Hinweis: Der lighttpd server startet nicht automatisch zusammen mit der Bash.
Du mußt also ggf. einen Befehl wie<br>
`sudo service start lighttpd` absetzen, damit der Webserver gestartet wird.
