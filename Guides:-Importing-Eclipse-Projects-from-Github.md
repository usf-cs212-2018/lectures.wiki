Follow these steps to import an Eclipse project from your Github repository. These steps assume you have already followed the [[Guides: Configuring SSH Keys]] guide.

## Import Projects into Eclipse

1. Copy the SSH link to clone your repository in Github.

  ![](https://usf-cs212-2016.github.io/images/clone-with-ssh.png)

2. In Eclipse, select "Import..." from the "File" menu. Select "Projects from Git" in the dialog window and click the "Next" button.

  ![](https://usf-cs212-2016.github.io/images/import-project.png)

3. Select "Clone URI" and click the "Next" button. Copy the SSH link into the "URI" field. 

  *The remaining fields will auto-populate based on your URI!* You do not need to change anything else. Keep in mind your values may differ from the image below.

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository.png)

4. Make sure the "master" branch is selected and click the "Next" button.

5. Modify the "Directory" field if you want (optional). 

:exclamation: If you have have set up Eclipse folders (such as `CS 212/Repositories`, see [[Guides: Java and Eclipse Setup]]), you can set the directory field to point inside there.

  ![](https://usf-cs212-2016.github.io/images/clone-git-repository-destination.png)

6. Make sure "Import existing Eclipse projects" is selected and click the "Next" button.

  ![](https://usf-cs212-2016.github.io/images/import-existing-project.png)

7. Make sure the projects you wish to import is selected and click the "Finish" button.

  ![](https://usf-cs212-2016.github.io/images/import-projects-finish.png)

8. Double-check the project setup and try running the code. If you see errors, use the troubleshooting steps below. Otherwise, your project is ready!

## Troubleshooting

1. If you notice several errors (similar to below), it is likely something isn't quite right with the build path setup for your Eclipse project. This happens when your setup is different from expected (either you have a different version of Eclipse, Java, or named your third-party libraries differently).

  ![](https://usf-cs212-2016.github.io/images/build-path-errors.png)

2. To fix this, right-click your project folder and select "Build Path" and "Configure Build Path" from the menus. On the following window, click the "Libraries" tab. Remove everything that has a red "x" icon or is listed as "unbound" in the label.

  ![](https://usf-cs212-2016.github.io/images/unbound-libraries.png)

3. Now, we have to re-add the necessary libraries. Click the "Add Library..." button and follow these steps:

  ![](https://usf-cs212-2016.github.io/images/add-library.png)

  - Select "JRE System Library" to re-add Java 8 (if necessary). I recommend you select "Workspace default JRE" unless the default is NOT Java 8. 

    ![](https://usf-cs212-2016.github.io/images/jre-system-library.png)

  - Select "JUnit" to re-add JUnit 4 (if necessary). Make sure "JUnit 4" is selected in the dropdown, **not** JUnit 5 or JUnit 3 (despite what the pic below shows).

    ![](https://usf-cs212-2016.github.io/images/junit-library.png)

  - Select "User Library" to add a third-party user library (if necessary). This could be log4j2, StringTemplate, Apache Commons, etc. depending on the assignment. See [[Guides: Adding User Libraries in Eclipse]] for more details on how to set those up. 

4. Click "Apply" and "OK" when done. You should see all of the scary red icons disappear. If not, ask on Piazza or during office hours for help!

