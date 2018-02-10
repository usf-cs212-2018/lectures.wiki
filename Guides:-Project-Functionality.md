Each project grade is split into two components: functionality and design. This page details the process for testing the **functionality** of your projects.

You should only request project verification to earn credit for project functionality (or to sign up for code review) if you are [[passing all of the necessary tests|Guides: Project Testing]] locally and remotely.

❗️ _Note that simply passing tests locally and remotely does not mean you have completed the functionality checkpoint. Your project functionality must be verified by an instructor or TA, as described below._

### :cinema: [View Sophie's Video Walkthrough (YouTube, 12:46 min)](https://youtu.be/n3159AmZV2M)

Project Verification
-------------------------------------------------

To earn credit for project functionality, you must successfully complete the following project verification process:

  1. Make sure you have a properly named release and have already tested that release remotely (see the "[Testing Remotely](#testing-remotely)" section).

  2. [Create an issue in GitHub](https://guides.github.com/features/issues/) titled `Project v#` where `v#` is the release number to verify. You can leave the body blank. Assign the issue to our TA, Priyam Patel (`@PriyamJPatel` on GitHub), and to the `Project #` milestone where `#` is the project number (either `1`, `2`, `3`, or `4`).

  5. GitHub has a recent feature called "[Projects](https://help.github.com/articles/about-projects/)" (_how ironic!_) that we are going to try out in this class. Add this issue to the appropriate GitHub project as follows:

      1. Click on the "Projects" tab. If you do not yet have a GitHub project named `Project #` where `#` is the project number, create one. Add two columns titled `Functionality` and `Design`.

      2. Click on the "Add Card" and located the issue you just created. Drag it to the `Functionality` column.
 
The TA will remotely test your project. If everything passes *and* you created the issue correctly, he will update your grade on Canvas and enter instructions on how to sign up for a code review appointment. Otherwise, you will be asked to fix the issues and resubmit.

❗️ _Do not sign up for a code review before Priyam has verified you pass the functionality checkpoint and Priyam has given you the okay._

### Changes Before Code Review

Consider cleaning up your code in preparation of code review. This includes making sure your code is properly formatted and your variable/member, function/method, and class names follow the naming conventions ([link1](http://www.oracle.com/technetwork/java/index-135089.html),[link2](https://google.github.io/styleguide/javaguide.html)), as well as making sure all classes and methods have Javadoc comments ([link3](http://www.oracle.com/technetwork/articles/java/index-137868.html)). 

However, if you clean up your code *after* making a release, please make a new release before your code review appointment. **If you made significant changes (changes to the functionality), please re-request verification.** 

## Functionality Grading

After the first time you successfully complete the verification process, the TA will update your functionality grade in Canvas. This grade will be based on the date you created the issue that passed verification. If the issue date is before the checkpoint deadline, you will earn between 100% to 105% (depending on how early). If the issue date is after the checkpoint deadline, your grade will be deducted 10% (up to a maximum of 30%) per week.

The *tentative* functionality checkpoint grade schedule is as follows:

| Project       | 105%  | 100%      | 90%   | 80%   | 70%   | 0% (Cutoff) |
|:--------------|:-----:|:---------:|:-----:|:-----:|:-----:|:------------|
| [[Project 1]] | 02/13 | **02/20** | 02/27 | 03/06 | 03/13 | *After* 04/10&#42; |
| [[Project 2]] | 03/13 | **03/20** | 03/27 | 04/03 | 04/10 | *After* 04/10&#42; |
| [[Project 3]] | 04/10 | **04/17** | 04/24 | 05/01 | 05/08 | *After* 05/15&#42;&#42; |
| [[Project 4]] | 05/08 | **05/15** | N/A   | N/A   | N/A   | *After* 05/15&#42;&#42; |

For example, if you create an issue that passes verification for project 1 on 02/12, then you will earn 105% for functionality. If your issue date is 02/14, then you will earn 100% for functionality. If your issue date is 02/21, then you will earn 90% for functionality. If you do not pass functionality by 04/10, then you failed to meet one of the pass requirements for the course. In that case, you will receive an F letter grade for the entire course regardless of your current percentage grades.

<sub>&#42; Both projects 1 and 2 are subject to the [[project cutoff deadline|Syllabus#project-cutoff]].   
&#42;&#42; The final project requirements are due during your [[final code review|Guides: Final Code Review]].</sub>
