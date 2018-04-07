# How To Install kipi

1. Install Python 2.7 if not already installed. [Download Python](https://www.python.org/downloads/)
2. Install git. git is useful because many data providers use git to publish content. [Download git](https://git-scm.com/downloads)
3. Install kipi
   * open a command or terminal window
   * type "`pip install kipi`"
4. Before using kipi, you must configure a local data cache directory. kipi uses the data cache to store and unzip zip files, and to store cloned git repositories.
5. Configure kipi using the `--config` command and specify a directory that your user has write access to. The data cache must not be in a temporary location, the data needs to be present for KiCad to access it. e.g.
    * [Windows] `kipi --config c:\kicad_data`
    * [Unix]  `kipi --config ~\kicad_data`
    * [MacOS]  `kipi --config ~\kicad_data`
6. *NB* If you have data installed in KiCad that was not installed with kipi, for example symbols or footprints that were installed with KiCad, then kipi cannot update or
remove it. If the already installed data will conflict with kipi data packages, you must remove this data before installing with kipi. e.g. if you have symbols or footprints
already installed, then you must remove these manually in KiCad.

# Using kipi
1. Open a command or terminal window
2. kipi is a command line tool. Explore kipi options with `kipi -h`
3. Use the `-v` option with a command to get a log of what kipi does
4. Use the `-t` option with a command to get a preview of what kipi will do without actually performing the command
5. Before installing, updating or removing packages, you must close KiCad. kipi can not install, update or remove packages while KiCad is running.
6. Installing or updating packages requires network access

# Installing packages

1. Before installing packages, you must close KiCad. kipi can not install, update or remove packages while KiCad is running.
2. Packages are installed using the `--install` command. You need to specify the URL of the package file you want to install. 
3. Optionally you can specify a specific version of the package to install, otherwise the latest version is installed. Note that the latest version may be a git repository, which is cloned to your PC. This requires git to be installed.

4. Example command
    - `kipi --install https://github.com/bobc/kicad-getlibs/blob/master/packages/kicad-official-libraries-v5-no-3d.yml`


# Updating packages

1. Before updating packages, you must close KiCad. kipi can not install, update or remove packages while KiCad is running.
2. Packages are updated using the `--update` command. 
3. If updated packages are detected, you will be prompted if you want to update them.
4. If you reply "y" or "yes", the latest package data will be downloaded and installed. If the installed version is a git repository, a `git pull` will be performed.
5. Example command
    - `kipi --update`

# Removing packages

1. Before removing packages, you must close KiCad. kipi can not install, update or remove packages while KiCad is running.
2. Packages are removed using the `--remove` command. You need to specify the name the package you want to remove. Use `kipi --list` to see which packages are installed.

3. Example command
    - `kipi --remove kicad-official-libraries-v5-no-3d`

# Where to find packages

1. There is a list of packages at [Package Index](https://github.com/bobc/kicad-getlibs/blob/master/package_index.md)
2. Copy the URL of the .yml
3. Type `kipi --install ` and then paste the link, then hit return
