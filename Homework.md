| Week | Homework       | | | Due Date | 
|:----:|:---------------|:----  |:----:|:----:|
| 1    | Argument Map    | [GC Link](https://classroom.github.com/a/gTy6SpvX) | [Jan 25 Lab](Lab%3A-Argument-Map) | Feb 1 |
| 2    | Word Index      | [GC Link](https://classroom.github.com/a/a0-iwM9G) | [Feb 1 Lab](Lab%3A-Word-Index)    | Feb 8 |
| 3    | HTML Cleaner    | [GC Link](https://classroom.github.com/a/msLIFsJR) | [Feb 8 Lab](Lab%3A-HTML-Cleaner)  | Feb 16 |
| 4    | JSON Writer     | [GC Link](https://classroom.github.com/a/0ApiB6fE) | [Feb 15 Lab](Lab%3A-JSON-Writer)  | Feb 22 |
| 5    | *N/A*           |       | [Feb 22 Lab](Lab%3A-OOP)
| 6    | Book Sorter     | [GC Link](https://classroom.github.com/a/o_HZEmYR)| [Mar 1 Lab]() | Mar 10 |  
| 7    | *N/A*           |       |   
| 8    | *Spring Break*  |       |   
| 9    | Log4j2 Setup    | [GC Link](https://classroom.github.com/a/Qmm_NKXo) | [Mar 20 Lab](Lab%3A-Book-Sorter) | Mar 27 |
| 10   | *N/A*	         |       |
| 11   | Read Write Lock | [GC Link](https://classroom.github.com/a/HIVkHn2y) | [Apr 3 Lab](Lab%3A-Threads) | Apr 10 |
| 12   | Prime Finder    | [GC Link](https://classroom.github.com/a/TWrrohzh) | [Apr 12 Lab](Lab%3A-Work-Queue) | April 19 |
| 13   | Link Parser     | [GC Link](https://classroom.github.com/a/kbTBsTOh) | [Apr 19 Lab](Lab%3A-Link-Parser) | April 26 |
| 14   | *N/A*           |       |
| 15   | *N/A*           |       |
| 16   | *N/A*           |       |

## Homework Setup

1. **One-Time Setup:** You need to [[setup Java and Eclipse|Guides: Java and Eclipse Setup]], and [[configure your SSH keys|Guides: Configuring SSH Keys]] begin working on homework. You only need to follow these steps once.

2. **Repository Setup:** The above table contains GitHub Classroom links. Click these to automatically setup a private GitHub repository with the homework template and test code in the `usf-cs212-2018` organization for your homework. Only you, the TA, and the instructor will have access to this repository. You need to follow this step once per homework.

3. **Eclipse Setup:** Once your repository is setup, you must [[import the homework into Eclipse|Guides: Importing Eclipse Projects from Github]]. You need to follow this step once per homework.

At this point, you should have an Eclipse project tied to your homework submission repository with the homework template and test code. 

For each individual homework, you can find additional instructions in the `README.md` file or in the template code itself (look for Javadoc and `// TODO` comments in the code). 

:exclamation: _You will be able to start many of the homeworks during labs (usually held on Thursdays)._

## Local Testing

Before trying to submit your homework, you should run the JUnit tests provided with the homework template. Those can be found in the `test` subdirectory. It is important you only try to pass one test at a time, because the changes you make may affect other tests. 

If you are unsure how to run JUnit tests from Eclipse, please post on [Piazza](https://piazza.com/class/iwmqlv7bryz129), stop by office hours, or stop by the [CS Tutoring Center](http://tutoringcenter.cs.usfca.edu/).

## Remote Testing

Once you are passing all of the tests locally, it is time to test your homework remotely. There are two primary steps to this process: committing and pushing your changes to Github, and then logging into a CS Lab computer and running the `homework` script.

### Commit and Push

Before you can run the `homework` script, you must [commit and push your local changes](http://wiki.eclipse.org/EGit/User_Guide#Committing_Changes) to your remote Github repository. 

If you are unfamiliar with git, the "[commit](https://help.github.com/articles/github-glossary/#commit)" operation creates a checkpoint of your code (almost like a backup you can restore later if you want). The "[push](https://help.github.com/articles/github-glossary/#push)" operation pushes that checkpoint to your remote repository. You should commit your code often while you are coding, and push your commits at the end of each coding session.

### Run Homework Script

After you have updated your remote Github repository, [[login to a CS lab computer| Guides: Using CS Lab Computers]] and run the following command from a terminal:

  ```bash
  /home4/public/cs212/homework GitUser HomeworkName
  ```

Replace `GitUser` with your **GitHub** username (not your USF email name) and `HomeworkName` with the name of the homework you want to test. For example:


  ```bash
  /home4/public/cs212/homework cbryan2 ArgumentMap
  ```

  This script will clone your remote Github repository, fetch fresh test code (in case you changed anything) from the template repository, compile the Java code, and then run all of the JUnit tests and report how many tests passed or failed. This script is used for grading homework.

  ### Bonus: Aliases

You will be doing this quite a bit, so I recommend making an alias. For example, I can add the following line to my `~/.bashrc` file on a lab computer:

```bash
alias hw="/home4/public/cs212/homework cbryan2"
```

After logging out and in again, I can test the `ArgumentMap` homework using:

```bash
hw WordIndex
```

Not sure how to add an alias to your `~/.bashrc` file? There are lots of guides on the web, but you could run the following command from any lab computer:

```bash
echo "alias hw=\"/home4/public/cs212/homework username\"" >> ~/.bashrc; . ~/.bashrc
```

Do not forget to replace `username` with your **Github** username before pressing <kbd>Enter</kbd>. After running the above line, you should be able to use `hw` instead of `/home4/public/cs212/homework username` to run the homework script.

You only need to set the alias once. Every time you login again, the `.bashrc` file will re-add that alias for you.

❗️ _Note: This page originally had you reference `/home/` and not `/home4/'. If you previously set your alias using `/home/`, you'll need to update it._

## Submission

Homeworks are due at 11:59pm on the due date, generally one week after they are assigned.

You are essentially submitting your homework every time you commit and push to your homework repository (which you should do *often*). If you are able to successfully run the `homework` script on the CS Lab computers, then you can be assured your homework is properly submitted.

:warning: _If you commit to your repository after the deadline, your **submission will be considered late** and will be deducted points according to the [[Homework Late Policy|Syllabus#homework]] in the syllabus._