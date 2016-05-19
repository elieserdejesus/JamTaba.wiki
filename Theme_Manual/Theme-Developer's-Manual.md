In this section we will explain what Themes are for, what structure they use inside QT and how to build them.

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

These files are distributed in two folders:Common and Themes. The common folder is loaded first with all the basic instructions for a blank theme. Now if you want to change any parameter, this is done in the specific "theme" folder that contains a second set of this same files. This ones will override the "common" settings if this are the same.

 [[/images/Theme_Manual/overview.jpg|overview]]

***
*[[Back to Wiki|Home]]