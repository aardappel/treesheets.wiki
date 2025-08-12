# Installing TreeSheets
* As https://aur.archlinux.org/packages/treesheets-bin is outdated, also [Flatpak version](https://flathub.org/apps/com.strlen.TreeSheets) is often outdated, current scripts are created to install latest version.
* [Download](https://github.com/aardappel/treesheets/releases) latest version of TreeSheets as *.deb file, e.g. your downloads folder, you can create even subfolder to ensure you have only one *.deb in that folder, you just downloaded. e.g. `~/Downloads/treesheets/`
* Create following script e.g. `treesheets-install.sh` into same folder, where you downloaded *.deb file
```
#!/bin/sh

ar x *.deb
rm control.tar.gz debian-binary

tar -xzf data.tar.gz
rm data.tar.gz

sudo cp usr/bin/TreeSheets /usr/bin/TreeSheets
sudo chown root:root /usr/bin/TreeSheets

sudo cp usr/share/applications/com.strlen.TreeSheets.desktop /usr/share/applications/com.strlen.TreeSheets.desktop
sudo chown root:root /usr/share/applications/com.strlen.TreeSheets.desktop

sudo cp -R usr/share/doc/TreeSheets /usr/share/doc/
sudo chown -R root:root /usr/share/doc/TreeSheets/

sudo cp usr/share/icons/hicolor/scalable/apps/com.strlen.TreeSheets.svg /usr/share/icons/hicolor/scalable/apps/com.strlen.TreeSheets.svg
sudo chown root:root /usr/share/icons/hicolor/scalable/apps/com.strlen.TreeSheets.svg
sudo gtk-update-icon-cache -f -t /usr/share/icons/hicolor

# select following lines and uncomment in Geany with CTRL+E if prefer copy also languages, add new languages as they come out
#~ sudo cp usr/share/locale/de/LC_MESSAGES/ts.mo /usr/share/locale/de/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/de/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/fr_FR/LC_MESSAGES/ts.mo /usr/share/locale/fr_FR/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/fr_FR/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/it/LC_MESSAGES/ts.mo /usr/share/locale/it/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/it/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/ko/LC_MESSAGES/ts.mo /usr/share/locale/ko/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/ko/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/pt_BR/LC_MESSAGES/ts.mo /usr/share/locale/pt_BR/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/pt_BR/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/ru_RU/LC_MESSAGES/ts.mo /usr/share/locale/ru_RU/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/ru_RU/LC_MESSAGES/ts.mo
#~ sudo cp usr/share/locale/zh_CN/LC_MESSAGES/ts.mo /usr/share/locale/zh_CN/LC_MESSAGES/ts.mo
#~ sudo chown root:root /usr/share/locale/zh_CN/LC_MESSAGES/ts.mo

sudo cp -R usr/share/TreeSheets /usr/share/
sudo chown -R root:root /usr/share/TreeSheets/

sudo cp usr/share/mime/packages/com.strlen.TreeSheets.xml /usr/share/mime/packages/com.strlen.TreeSheets.xml
sudo chown root:root /usr/share/mime/packages/com.strlen.TreeSheets.xml
sudo update-mime-database /usr/share/mime

rm -r usr

sudo update-desktop-database /usr/share/applications 2>/dev/null
```
* Run that script in that folder: `sh treesheets-install.sh` - you will be asked also user password in sudo group.
* When it is finished, you can use TreeSheets from main menu

# Updating TreeSheets
* When new version of TreeSheets comes out, delete from download folder old version of *.deb file and download new one. Be careful to have only one *.deb file in your download folder, e.g. `~/Downloads/treesheets/` - it's good to have independent subfolder for TreeSheets to ensure you have only one *.deb in that folder before running installation script.
* Then run installation script again, this will overwrite old version.
No need to remove old version before updating to newer one - installation script will also upgrade and overwrite an old version.

# Uninstalling TreeSheets
Save following script as `treesheets-remove.sh` and run it whenever you need remove TreeSheets: `sh treesheets-remove.sh`
```
#!/bin/sh
sudo rm /usr/bin/TreeSheets /usr/share/applications/com.strlen.TreeSheets.desktop /usr/share/icons/hicolor/scalable/apps/com.strlen.TreeSheets.svg /usr/share/mime/packages/com.strlen.TreeSheets.xml ~/.config/TreeSheets.conf  2>/dev/null
sudo rm /usr/share/locale/de/LC_MESSAGES/ts.mo /usr/share/locale/fr_FR/LC_MESSAGES/ts.mo /usr/share/locale/it/LC_MESSAGES/ts.mo /usr/share/locale/ko/LC_MESSAGES/ts.mo /usr/share/locale/pt_BR/LC_MESSAGES/ts.mo /usr/share/locale/ru_RU/LC_MESSAGES/ts.mo /usr/share/locale/zh_CN/LC_MESSAGES/ts.mo  2>/dev/null
sudo rm -fr /usr/share/doc/TreeSheets/ /usr/share/TreeSheets/  2>/dev/null
sudo gtk-update-icon-cache -f -t /usr/share/icons/hicolor
sudo update-mime-database /usr/share/mime
```