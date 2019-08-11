# Setup Checkstyle
The difference between our custom configuration and google-checks is an identity size, which in google version is 2, in our – 4.

If you use **Inteliij IDEA** I will explain what you need to do.
***
1. Setup your editor

Go to _Settings/Editor/CodeStyle_
Firstly click to dublicate default scheme
	
[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/1.png|alt=checkstyle_setting_1]]

And set it a name, E.g. “_greenCity_checkstyle_”

[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/2.png|alt=checkstyle_setting_2]]
Then click here to import scheme

And choose a file in our project - _GreenCity\checkstyle\greenCity_checkstyle.xml_

If you did everything right the custome checkstyle will be set to your IDEA editor, and you can simply edit code by using hotkeys, in **Intellij** it is **Ctrl + Alt + L**

***

2. Setup your checkstyle

Firstly download Checkstyle plugin for your IDEA, google how to do it if you don’t know.

Go to checkstyle plugin, click to add configuration file
[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/3.png|alt=checkstyle_setting_3]]
and chose configuration file in our project - _GreenCity\checkstyle\greenCity_checkstyle.xml_

Enter description, e.g "_Checkstyle_", and go next. You successfully add custom cofiguration to Checkstyle plugin.

Then activate him by click in checkbox and select a scope like in the screenshot.
[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/4.png|alt=checkstyle_setting_4]]

Now yo can check your file by right click in editor -> **Check current file**

[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/5.png|alt=checkstyle_setting_5]]

And you will see something like this if there are checkstyle errors

[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/6.png|alt=checkstyle_setting_6]]

Also you will see and errors in your code while developing if there will be wrong format of your code.

[[https://github.com/SoftServe-Social-Projects/GreenCity/blob/%236_Add_checkstyle/checkstyle/img/7.png|alt=checkstyle_setting_7]]

If you want to check all project using maven tools, just call **_mvn checkstyle:check_** or build SpringBoot application wiht **_mvn springboot:run_**
