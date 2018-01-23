This guide will walkthrough the steps necessary to install the latest versions of Java and Eclipse on your local system.

## Install Java 9

You need to make sure you have the latest version of **Java Standard Edition (SE) Development Kit 8** (JDK 9) installed on your system. When downloading, keep in mind:

  - Do NOT download Java 7 or 8. We will be using Java 9 in class. There are significant differences between Java 7 and Java 8 (less so between 8 and 9), and the lecture code may not compile on your system. 

  - Do NOT download Java Enterprise Edition (EE). We will be using the Standard Edition (SE) in class. Java EE is used to create enterprise applications.

  - Do NOT download just the Java Runtime Environment (JRE). The Java Development Kit (JDK) includes the JRE, which is necessary to run Java code. The JDK also includes the Java compiler, which we will need in class.

To install JDK 9, go to: 

  > <http://www.oracle.com/technetwork/java/javase/downloads/index.html> 

Click the JDK download link, accept the license agreement, and download the appropriate file for your system. Run the installer and follow the prompts.

Once done, open a terminal window and verify the version using `java -version` and `javac -version`. The output will be similar to:

```
$ java -version
java version "1.8.0_111"
Java(TM) SE Runtime Environment (build 1.8.0_111-b14)
Java HotSpot(TM) 64-Bit Server VM (build 25.111-b14, mixed mode)
$ javac -version
javac 1.8.0_111
```

Note that `$` above indicates the command prompt, and the lines below that are the output.

## Install Eclipse Oxygen

You need to make sure you have the Java 9 version of **Eclipse Oxygen (v4.7.1a) IDE for Java Developers** installed on your system. When downloading, keep in mind:

  - Make sure you download Eclipse Oxygen version 4.7.1a, not 4.7.2. We want the version with Java 9 support.

To install Eclipse Oxygen 4.7.1.a, go to:

  > <http://download.eclipse.org/eclipse/downloads/drops4/R-4.7.1a-201710090410/>

Find the "Eclipse SDK" area and click on the appropriate platform link to download the file to your system. 

*Mac Users: I recommend you move the `Eclipse.app` file into your Applications folder.*

## Setup Folders

I recommend you create a `CS 212` folder, and within it create these subfolders:

  - `Workspace`: This will be the folder for your CS 212 Eclipse workspace.
  - `Libraries`: This will be the folder for your CS 212 User Libraries that will be installed in Eclipse.
  - `Repositories`: This will be the folder for your CS 212 GitHub Repositories that will be used for homework and project submission (and in Eclipse).

Eclipse does not behave well when you combine or nest the `Workspace` and `Repositories` folders. Please keep these separate!

## Configure Eclipse

Eclipse is a free, powerful, and configurable IDE. I recommend you spend some time configuring Eclipse to meet your needs. For example:

  - Change the fonts used in the editor ([reference](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/reference/ref-fonts.htm)). You can find several options on [Google Fonts](https://fonts.google.com/?category=Monospace). My favorites are [Source Code Pro](https://fonts.google.com/specimen/Source+Code+Pro) Light, [Anonymous Pro](https://fonts.google.com/specimen/Anonymous+Pro), and [Incosolata](https://fonts.google.com/specimen/Inconsolata). There are many fans of [Input](http://input.fontbureau.com/) as well.

  - Customize the autocomplete code templates ([reference](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-templates.htm), [tutorial](http://www.ibm.com/developerworks/opensource/tutorials/os-eclipse-code-templates/), [examples](http://stackoverflow.com/questions/1028858/useful-eclipse-java-code-templates)). I usually create one for `printf` myself.

  - Change your save actions ([reference](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-save-actions.htm), [tutorial](http://www.ibm.com/developerworks/library/os-eclipse-clean/)). I usually remove unused imports and fix indentation at least.

  - Change the layout. I usually add the [Tasks view](http://help.eclipse.org/neon/topic/org.eclipse.platform.doc.user/reference/ref-31.htm), and move several of the other views around so I can navigate a little easier.

  - Change the code formatter ([reference](http://help.eclipse.org/neon/topic/org.eclipse.jdt.doc.user/reference/preferences/java/codestyle/ref-preferences-formatter.htm)). You can set the brace style, where newlines and spaces are used, and fix how Eclipse formats try-with-resources code blocks.

:information_source: *Close projects in Eclipse when you are no longer working on them. This can improve performance.*