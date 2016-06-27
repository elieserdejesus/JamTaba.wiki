....under construction....

 There are many different instructions that can be used to create themes. In Jamtaba we'll use a limited set and this manual will focus on specific commands used to change fonts, backgrounds and text colors. For more information about the syntax or if you want to learn advanced features not explained here, please check this link http://doc.qt.io/qt-5/stylesheet-syntax.html

 Common examples are buttons. Basically here you have text, background and border colors and the syntax in these cases is:

`FxPanelItem QPushButton
{
    color: rgb(20, 20, 20);
    border: 1px outset rgb(40, 40, 40);
    background-color: rgb(140, 140, 140);
}`

 Now you need to know is what part of Jamtaba you want to customize. In the previous example you are modifying the FxPanelItem button. This label is reference to the code, as you can see in line....

 Now you have to locate the .css file that contains the code the is related and finally, change or add the corresponding instructions. To check the changed result you'll have to use "rebuild" and wait for the code to compile.

 Specific code:

***
* [[Previous: How themes are created?|How-themes-are-created]].

* [[NEXT: Show graphically where the changes apply|graphic-summary]].

* [[Back to the Theme Developer's Manual|Theme Developer's Manual]].

* [[Back to Wiki|Home]]
