(**This section is intended for developers only that want to create new themes to be included in future releases. If you just want to tweak some theme parameters you can skip directly to** [[css syntax|css-syntax]])

The basic structure a new theme needs in order to appear in the theme menu is:

1.- Create a new prefix right clicking the Jamtaba.qrc file and selecting Add Prefix:

[[/images/Theme_Manual/newprefix.jpg|new prefix]]

The new prefix must have the following syntax: /style/themes/YOUR THEME NAME:

[[/images/Theme_Manual/newprefix2.jpg|new prefix2]]

2.- Open the Jamtaba.qrc file with plain text editor and create an additional "alias" entry inside with all the path matching the previously created prefix:

[[/images/Theme_Manual/inside_QT_plain_text_editor.jpg|plain text editor]]

Now it's time to create the new .css files that will contain your specific changes. The recommendation for this is to use another already created theme as a template and copy the files to the new folder using a file manager (i.e. windows explorer).

If you want to create this files from scratch, then be sure all files have the .css extension and are inside your newly created folder. Once you do this, right click on the new prefix and select "add existing files".

[[/images/Theme_Manual/newprefix4.jpg|new prefix4]]

The process is now complete and you should see all the files inside the new prefix this way:

[[/images/Theme_Manual/newprefix3.jpg|new prefix3]]

If you followed carefully this steps, then the compiler should add a new entry to the theme menu like this:

[[/images/Theme_Manual/theme_new_entry.jpg|theme new entry]]

 At this point it is recommended that the new files are committed and pushed to the remote repository. See next section to edit the contents of this last .css files. 

***
* [[PREVIOUS: What is a theme?|What-is-a-theme]].

* [[NEXT: The basic syntax of a .css file|css-syntax]].

* [[Back to: Chords.css|Chords]].

* [[Back to the Theme Developer's Manual|Theme Developer's Manual]].

* [[Back to Wiki|Home]]
