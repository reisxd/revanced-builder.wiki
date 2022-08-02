Firstly, you have to install Termux. To do this, you have to install [F-Droid](https://f-droid.org/).

After that, you have to run these commands:

```bash
termux-setup-storage
pkg update
pkg install wget nodejs-lts openjdk-17 -y
wget https://github.com/reisxd/revanced-builder/archive/refs/heads/android-gui.zip
unzip android-gui.zip
cd revanced-builder-android-gui
npm i
node .
```

After running `node .`, open up `http://localhost:8080` in your browser!

If you want to reinstall it, here's the commands you need to run: 
```bash
rm -r revanced-builder-android-gui/
rm android-gui.zip
wget https://github.com/reisxd/revanced-builder/archive/refs/heads/android-gui.zip
unzip android-gui.zip
cd revanced-builder-android-gui
npm i
node .
```
After running `node .`, revanced-builder will install aapt2. 

If you want to use the old CLI, change `android-gui` with `cli` for every line.

You now can build ReVanced with revanced-builder!