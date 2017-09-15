Static (to build the VST plugin):

**1.-** Download and install MSVC 2013 from here https://social.technet.microsoft.com/wiki/contents/articles/38006.visual-studio-how-to-download-older-versions.aspx

You should be able to see a bunch of options. Choose DESKTOP:

[msvc flavor]

and insall 

[msvc_express_screenshot}
***
**2.-** Download and install **QT** MSVC2013 from here http://download.qt.io/official_releases/qt/5.6/5.6.2/.

[qt_msvc2013]

***

**3.-** Download Qt Sources, but only submodules used by JamTaba. This will speed up the compilation. The sources are in http://download.qt.io/archive/qt/5.5/5.5.1/submodules/

`Download the files:`

`1 - qt5-opensource-src-5.5.1.zip
`2 - qtbase-opensource-src-5.5.1.zip`
`3 - qtmultimedia-opensource-src-5.5.1.zip`
`4 - qttools-opensource-src-5.5.1`

4 - Extract the dowloaded files in your preferred Qt folder, for example C:/MyQt. All files will be extracted inside 4 subfolders.

5 - Rename the extracted subfolders removing the suffix -opensource-src-5.5.1. The renamed folders will be qtbase, qtmultimedia and qttools. It's not necessary rename the folder qt-everywhere-opensource-src-5.5.1 (see the next step).

6 - Move all files inside the folder qt-everywhere-opensource-src-5.5.1 the your Qt folder and delete the folder qt-everywhere-opensource-src-5.5.1. The final folders/files layout will be:

[root_dir_qt_static]

***

* [[Back to Wiki|Home]]