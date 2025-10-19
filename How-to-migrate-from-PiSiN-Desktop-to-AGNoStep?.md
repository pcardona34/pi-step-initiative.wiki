With the Release 0.9.0 Stable, AGNoStep allows to install on Pi's from now on henceforth. So how to migrate from an existing already installed latest PiSiN Desktop?

1. Log out from the Graphic Desktop.
1. Open a console (CTRL+ALT+F2) and login...
1. Execute there:
````
rm -r ~/.config/pisin
rm -r ~/.config/dunst
rm ~/GNUstep/Library/WindowMaker/autostart
rm ~/.xsession
rm ~/.xinitrc
cd SOURCES
rm -fR pi-step-initiative
git clone https://github.com/pcardona34/agnostep
cd agnostep
cd install
./6_user_settings.sh
./7_install_DM.sh
````
After the reboot, you will have the latest AGNoStep desktop on your Pi.
Enjoy!