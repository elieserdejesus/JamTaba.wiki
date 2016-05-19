A theme is a set of instructions using the QT framework to customize the specific aspects that modify the look of each window (colors, fonts, etc.)

This instructions are contained inside .css files that can added to existing ones. Each theme is constituted of two sets of nine .css files:

* [[BaseTrack.css|BaseTrack]].

* [[NinjamWindow.css|NinjamWindow]].

* [[LocalTrack.css|LocalTrack]].

* [[Dialogs.css|Dialogs]].

* [[General.css|General]].

* [[MainWindow.css|MainWindow]].

* [[PublicRooms.css|PublicRooms]].

* [[Chat.css|Chat]].

* [[Chords.css|Chords]].

 These nine files are distributed in two folders:Common and Themes, for a total of 18. The common folder is loaded first with all the basic instructions to create a blank theme.

 Now if you want to change some parameters, this is done in the specific "theme" folder that contains a second set of this same files. This ones will override the "common" settings if they are the same.

More information about QT stylesheets here: http://doc.qt.io/qt-5/stylesheet.html

***
* [[NEXT: How are themes created?|How-are-themes-created]].

* [[Back to the Theme Developer's Manual|Theme Developer's Manual]].

* [[Back to Wiki|Home]]

