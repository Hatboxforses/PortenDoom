# PortenDoom
### A portable executable of Doom for linux with the power of... zip files?

This project relies on prebuilt libraries where I will provide the sources for here:
## ZDoom
* https://zdoom.org/downloads
    *  zdoom_[version] _ [arch].deb -> zdoom_[version] _ [arch].zip:
        * data.tar.xz:
            * /opt/zdoom/* -> [ZDoom-Folder]/
* https://koji.fedoraproject.org/koji/packageinfo?packageID=190
    * gtk2-[version].fc[version].[arch].rpm -> gtk2-[version].fc[version].[arch].zip:
        * /usr/lib64/libgdk-x11-2.0.so.0.2400.33 -> [ZDoom-Folder]/libgdk-x11-2.0.so.0
        * /usr/lib64/libgtk-x11-2.0.so.0.2400.33 -> [ZDoom-Folder]/libgtk-x11-2.0.so.0
* https://koji.fedoraproject.org/koji/packageinfo?packageID=667
    * bzip2-libs-[version].fc[version].[arch].rpm -> bzip2-libs-[version].fc[version].[arch].zip:
        * /usr/lib64/libbz2.so.1.0.8 -> [ZDoom-Folder]/libbz2.so.1.0

## LZDoom
* https://zdoom.org/downloads
    *  lzdoom_[version]_[arch].deb -> lzdoom_[version]_[arch].zip:
        * data.tar.xz:
            * /usr/games/lzdoom -> [LZDoom-Folder]/lzdoom
            * /usr/lib/[arch]-linux-gnu/lzdoom/* -> [LZDoom-Folder]/
            * /usr/share/games/lzdoom/* -> [LZDoom-Folder]/