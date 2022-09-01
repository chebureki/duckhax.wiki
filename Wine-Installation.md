me liek loonix, so here is a small guide

Here is small installation, it will:
 - create a wineprefix within your installation
 - create a launch-script

```console
#create prefix
export WINEARCH=win32
export WINEPREFIX=$(realpath ./duckhax-wine)
wine wineboot
winetricks mfc42 #needed to run

#create a launch script
echo '#! /bin/sh' >> launch.sh
echo 'export WINEARCH=win32' >> launch.sh
echo 'export WINEPREFIX=$(realpath ./duckhax-wine)' >> launch.sh
echo 'wine overlay.exe' >> launch.sh
chmod +x launch.sh
```
It is strongly recommended to enable a virtual desktop via `winecfg`

Now launch it!
```console
./launch.sh
```