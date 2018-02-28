### :cinema: [View Sophie's Video Walkthrough (YouTube, 12:46 min)](https://youtu.be/n3159AmZV2M)

Testing Locally
-------------------------------------------------

Several JUnit tests are provided in the `project-tests` repository (when clonsed, the default name is `Project Tests` in Eclipse) to test the functionality of your code. These tests only examine the final output of your code &ndash; you are still responsible for writing your own test code while developing and debugging your project.

### Using JUnit

Make sure you have already followed the [[Project Setup|Guides: Project Setup]] guide and have both the `Project` and `Project Tests` projects in Eclipse, and that both of these Eclipse projects are open.

  1. Open the `src` directory in the `Project Tests` folder.

  2. Open the appropriate test class and run the JUnit tests.

:bulb: *While developing, focus on only 1 test at a time. For example, when you start working on [[Project 1]], first focus only on the `IndexTest.OutputTest.test01Hello()` test at first. Once that passes, consider running all of the `IndexTest.OutputTest` tests. Only after you pass those should you worry about running the entire `IndexTest` test class or the `Project1Test.java` test suite.*

  3. If a test fails, you can usually find the output produced by your code in the `Project Tests` project in the `out` subdirectory. You may have to right-click the project and select "Refresh" for the files to become visible.

:bulb: *To save space, the tests automatically delete your output files if they match the expected output. Only output files for failing tests will be kept.*

You can also add your own JUnit test code, but you are advised to place these in your `Project` Eclipse project, and not the `Project Tests` project. You do not have access to commit and push to the test project repository!

### Using Run Configurations

It is possible to run `Driver.java` directly with your own command-line arguments using "Run Configurations" in Eclipse. The tricky part is getting the paths right, since the test files are not in the same project as your code.

On a Mac or Linux system, assuming the `Project` and `Project Tests` Eclipse projects are in the same parent folder (_they should be!_), you can add the following command-line arguments:

```
-path "../project-tests/html/simple/hello.html" -index hello.json
```

If your `project-tests` folder is named something else on your hard drive (such as `Project Tests`), the quotation marks are *very* important since there is a space in the path. Once you have your project set to accept command-line arguments (see [[Project 1: Input|Project 1#Input]]), this *should* generate a file `hello.json` in your `Project` Eclipse project (right-click and select "Refresh" if you do not see the file at first).

On a Windows system, the path separators `/` should be `\` instead.

<img src="https://github.com/usf-cs212-2018/lectures/wiki/imgs/project-runconfig-main.png"><br/>
<img src="https://github.com/usf-cs212-2018/lectures/wiki/imgs/project-runconfig-args.png">

Testing Remotely
-------------------------------------------------

You must test your code remotely before you can earn credit for the functionality of your project and before you can sign up for a code review appointment. This is a two part process: first you must create a release, and second you must run the `project` script on the CS Lab computers.

### Creating Releases

You must [create a new release](https://help.github.com/articles/creating-releases/) of your project before you can test your code remotely. When creating releases, name your release `v#.#.#` where the first `#` is the project number (`1`, `2`, `3`, or `4`), the second `#` is the number of code reviews you've had, and the last `#` is the number of releases you have created since the last code review.

<div><table><tr><td>
Your first release should be `v1.0.0` because it is for project 1, you have not had any code reviews yet, and you have not had any releases yet. If your code does not pass the tests remotely, then you have to fix your code and re-release your project as `v1.0.1` since you now have 1 prior release. After your first code review, the next release will be `v1.1.0`. The release `v2.3.4` means this release is for project 2, you have had 3 code reviews so far, and this is the 4th release since your last code review.
</td></tr></table></div>

<p>:bulb: _There is no need to delete a release if you get the name wrong. Instead, <a href="https://help.github.com/articles/editing-and-deleting-releases/">edit the release</a> to have the correct name._

:warning: *All releases should have the "This is a pre-release" option checked unless otherwise instructed by the professor. (Your final release for each project will NOT have this option checked.)*

### Project Script

Now that you have created a release, you can run the `project` script remotely on the CS Lab computers. First, you need to [[connect remotely|Guides: Using CS Lab Computers#remote-access]] to one of the CS Lab computers. The `project` script will NOT run properly on `stargate.cs.usfca.edu`!

Then, you can run the script as follows:

```
/home4/public/cs212/project GitHubUserName v#.#.#
```

Replace `GitHubUserName` with your GitHub username (not your USF/CS username), and `v#.#.#` with your release number. The script will output which tests you passed or failed. If all of the tests passed, you are ready for project verification and code review! If not, you can view a detailed report of what went wrong in your home directory.

<div><table><tr><td>
Running the command `project chrisbryan v1.0.0` will fetch the `v1.0.0` release from the `project-chrisbryan` repository, and run the `Project1Test.java` test suite. It will generate a report file located at `~/cs212-chrisbryan-project-v1.0.0.txt` with the test results.
</td></tr></table></div>
