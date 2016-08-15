## Compiling ShowdownBot ##

To compile or run ShowdownBot you will need the mono libraries.

      sudo apt-get install mono-devel
[See the the mono installation page for more information.](http://www.mono-project.com/docs/getting-started/install/linux/)

Then, to compile, navigate to the root directory and use

     make
To build the project into /ShowdownBot/bin/x86/Linux-release/.
Additionally you can use

      make exe
To only build the executable, but do note this does not build the libraries (found in /ShowdownBot/lib/) or extra data like botInfo.txt or the analytic files, and is thus not recommended.

## Running the Program ##

Once you have the program, whether you downloaded a release or compiled it yourself, navigate to the folder that contains ShowdownBot.exe and run it with

      mono ShowdownBot.exe
Thanks to the case sensitive filenames in linux, I would recommend renaming the file to something simpler.
The instructions from the [readme](../blob/master/README.md) still apply and you should configure botInfo.txt and set up your firefox profile if so desired.

###An important note###
The Selenium Webdriver does not work with FireFox version 47. If your distribution has this version, you must either upgrade or downgrade it for the bot to work properly.
