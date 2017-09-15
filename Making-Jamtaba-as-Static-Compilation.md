(to build the VST plugin):

NOTE: if you already hve MSVC and QT compiling the standalone version, you can skip to step 3.
***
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
***
**4** - Extract the dowloaded files in your preferred Qt folder, for example C:/MyQt. All files will be extracted inside 4 subfolders.
***
**5** - Rename the extracted subfolders removing the suffix -opensource-src-5.5.1. The renamed folders will be qtbase, qtmultimedia and qttools. It's not necessary rename the folder qt-everywhere-opensource-src-5.5.1 (see the next step).
***
**6** - Move all files inside the folder qt-everywhere-opensource-src-5.5.1 the your Qt folder and delete the folder qt-everywhere-opensource-src-5.5.1. The final folders/files layout will be:

[root_dir_qt_static]
***
**7** - In your Qt folder create a file named qt5vars.cmd using a text editor (notepad). Paste these script lines in this file, but REMEMBER to change the _ROOT from "C:/MyQt" to your real "Qt folder" path:

`CALL "C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat" x86_amd64
	SET _ROOT=C:/MyQt

	SET PATH=%_ROOT%\qtbase\bin;%_ROOT%\gnuwin32\bin;%PATH%

	SET QMAKESPEC=win32-msvc2013
	SET _ROOT=`
***
**8** - Open the windows prompt (cmd) and navigate to your Qt folder. The command to navigate is cd C:/QtMyQt
***
**9** - Run the script file created in the step 5 to setup MSVC. In the command prompt type qt5vars.cmd and press ENTER. After some seconds you will see 2 lines in the prompt, and the prompt will be waiting for new commands. IMPORTANT: This script is setuping MSVC to compile in 64 bits.
***
**10** - Now, copy and paste these scripts line in your prompt and press ENTER to execute (this script will configure Qt just with the modules used in JamTaba):

`configure -debug-and-release -opensource -confirm-license -static -no-sql-psql -no-sql-mysql -no-sql-odbc -no-sql-tds -no-sql-oci -no-sql-db2 -no-sql-sqlite -no-sql-sqlite2 -no-sql-ibase -no-audio-backend -no-cups -no-nis -no-dbus -nomake examples -nomake tests`

`After some seconds you will see **2 messages**:

	Qt is now configured for building. Just run nmake.
	To reconfigure, run nmake confclean and configure.`
***
**11** - Just follow the message, type the command nmake in your prompt and press ENTER. Drink a coffee, the compilation lasted 90 minutes here.
***
**12** - After 90 min the job is done, check your Qt folder, inside the qtbase folder you have all Qt static libs compiled.
***
**13** - Now configure QT to compile with the static version.
***

* [[Back to Wiki|Home]]