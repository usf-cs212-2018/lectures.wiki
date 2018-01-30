This guide will walk through getting your `Project` and `Project Tests` projects imported into Eclipse. It assumes you already [[setup Java and Eclipse|Guides: Java and Eclipse Setup]] and [[configured your SSH keys|Guides: Configuring SSH Keys]].

### :cinema: [View Sophie's Video Walkthrough (YouTube, 12:46 min)](https://youtu.be/n3159AmZV2M)

## Folder Setup

Please make sure you have [[setup your folders|Guides: Java and Eclipse Setup#setup-folders]] as recommended. This includes creating a `CS 212` folder with a `Repositories` and `Workspace` subfolders. It is important for this setup that your `Project` and `Project Test` repositories are in the same folder.

<img src="https://github.com/usf-cs212-2018/lectures/wiki/folder-setup.png">

:exclamation: _You can put the `CS212` folder where you like on your own system. It doesn't have to be under `/home/Users/[yourname]/Desktop/`._

## Import Project Repository

You must first setup and import your project repository. This is the repository that will contain your solution code for *all* projects. To start, click the following GitHub Classroom link and accept the assignment:

<https://classroom.github.com/assignment-invitations/186dc6bf18e7eb062be29c25206e904a>

This will create you a repository named something similar to:

```
https://github.com/usf-cs212-2017/project-username
```

Replace `username` with your GitHub (not USF/CS) username. If your repository name does not match (for example, it has an extra number at the end), please let the instructor know. 

Assuming your SSH keys are already setup, you want to copy the "Clone with SSH" URI/link in GitHub and then switch to Eclipse.

<details><summary><b>View Screenshot</b></summary><img src="https://usf-cs212-2017.github.io/lectures/project-repository-clone.png"></details>

Under the "File" menu select "Import..." and then in the dialog window that opens up, select "Projects from Git" within the "Git" folder. Click the "Next" button.

<details><summary><b>View Screenshot</b></summary><img src="https://usf-cs212-2017.github.io/lectures/import-projects-from-git.png"></details>

Select "Clone URI" and click the "Next" button. Eclipse will automatically paste the Clone URI you copied from GitHub, so you should not need to change anything. Click the "Next" button.

<details><summary><b>View Screenshot</b></summary><img src="https://usf-cs212-2017.github.io/lectures/import-projects-from-git-uri.png"></details>
 
When prompted, change the location (if necessary) of where the project will be downloaded. Remember, you want this repository and the test repository (imported next) in the same parent folder. Then, follow the remaining prompts until the project is imported into Eclipse.

## Import Test Repository

Follow the same steps as above, except for the `Project Test` repository instead. This repository is located at:

<https://github.com/usf-cs212-2017/project-tests>

You can use the following clone URI:

```
git@github.com:usf-cs212-2017/project-tests.git
```

Make sure when you import this repository, that you store it in the same folder as the `Project` repository. When you are done, you should see something like this in Eclipse:

<img src="https://usf-cs212-2017.github.io/lectures/eclipse-project-files.png">

## Testing Locally

You should test your setup works by running the provided JUnit tests. See the [[Project Testing|Guides: Project Testing]] guide for step-by-step instructions.

If you run into any issues being able to run those tests, please post on Piazza or stop by office hours.

