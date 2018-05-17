If you want to help translate the bot's GUI to another language, here's
a little guidance.

- Files should be created as UTF-8 using UNIX-style line breaks.

- In the GUI's lang folder, copy lang.en.php to lang.xx.php, where xx is the
  two letter code of the language, you want to translate to. Ideally, this
  code is the same as the top level domain of your MFF game server.

- Translate all contained strings in the newly created lang.xx.php

- Change the lang.php file to reflect the new language code.

- Edit the install.sh and install-cygwin.sh files by adding the proper
  STRINGS_xx variable. You can use an online JSON Editor like
  https://jsoneditoronline.org/ for this task.

- TEST your new language files before transmitting them to me, for i won't be
  testing them!

- ZIP (or gzip) the new files and send'em to me. Don't forget to tell me what
  name you'd like to be credited with and if you wish for me to publish your
  eMail address or not.
