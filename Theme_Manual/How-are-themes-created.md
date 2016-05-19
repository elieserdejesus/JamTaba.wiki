the basic structure a new theme needs in order to appear in the theme menu is:

1.- Create a new prefix right clicking the Jamtaba.qrc file and selecting Add Prefix:

[[/images/Theme_Manual/newprefix.jpg|new prefix]]

The new prefix must have the following syntax: /style/themes/YOUR THEME NAME:

[[/images/Theme_Manual/newprefix2.jpg|new prefix2]]

2.- Open the Jamtaba.qrc file with plain text editor and create an additional "alias" entry inside with all the path matching the previously created prefix:

[[/images/Theme_Manual/inside_QT_plain_text_editor.jpg|plain text editor]]

Now it's time to create the new .css files that will contain your specific changes.

***
* [[Previous: What is a theme?|What-is-a-theme]].

* [[NEXT: Where are .css files located?|Where-are-css-files-located]].

* [[Back to the Theme Developer's Manual|Theme Developer's Manual]].

* [[Back to Wiki|Home]]
