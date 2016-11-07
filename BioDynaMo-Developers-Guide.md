# BioDynaMo Developers Guide

by Lukas Breitwieser - [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Welcome to BioDynaMo!

A very warm welcome to BioDynaMo and thank you for your interest! This guide will help you get started. It introduces you to the project, the community and our software development approach. It was inspired by the [OpenMRS Developers Guide](https://flossmanuals.net/openmrs-developers-guide/) as well as  conventions and best practices used in the software industry.

### Who Should Read This Guide?
The target audience for this document is anyone who wants to build, contribute or learn more about BioDynaMo. Everyone has a different background, you might be new to C++ programming, simulation software or software development in general. This doesn't mean you cannot be a valuable contributer! This guide will help you fill in the blanks.

We did our best to be as concise as possible. If you make it to the end of this guide you will…
* understand the vision of BioDynaMo
* understand the basic architecture of BioDynaMo
* have a working development environment
* know the workflow to contribute code
* know where to ask for help

### Feedback
This guide is an evolving resource. If you have difficulties in some steps and feel that parts could be described better or any other kind of comment please reach out to `lukas.johannes.breitwieser _at_ cern.ch`.  Thank you for your feedback!

### 98% Finished Projects
In the open source world sometimes it happens that people work on a feature for weeks or month and leave after it has been finished for 98%. Although this 2% don't look like a big issue, usually that means that all your work doesn't make it into the production code. Normally, other developers are busy and don't have the time to dive into your work and find the pieces that are missing or not working yet. This situation would be a waste of your precious time. We bet that it is way more satisfying if your contribution makes it into production and will be used by scientists around the world.

For a contribution to be considered 100% complete, it must (be)
* comply to our coding guidelines,
* unit tested,
* well documented
* include a demo / screencast in certain cases.

Therefore, we want to encourage you to reserve enough time in the end where you don't code. We do our best to support you!

## Project

* What is it?
* Our vision
* Why simulation software?
* Who is involved?

BioDynaMo is a developmental biological tissue simulation software. More precisely, it is possible to grow sophisticated structures emerging from simple rules. This rules represent the genetic code of our virtual cell. Simulation software has established itself as another pillar of science. The possibility to carry out virtual experiments has many advantages. It is possible to get results quickly, more cost efficient and enables testing a vast amount of parameters.

CERN openlab brought together partners from academia and industry:
 * Newcastle University, UK
 * Innopolis University
 * Kazan Federal University
 * Intel

Together we strive to create the leading simulation software for biological developmental processes.

## Community
Our Team is spread across the world. Therefore we need tools that enable us to efficiently
communicate and collaborate.

###	Communication
* Mailing List - community discussion that everybody sees = speak to the community -  [biodynamo-dev](biodynamo-dev@cern.ch),  [biodynamo-talk](biodynamo-talk@cern.ch)
*	Development [Chat](https://cernopenlab.slack.com/messages/biodynamo/) on Slack - real time communication
* Skype calls - discussions for subgroup - presentations
* [Gitbooks](https://biodynamo.gitbooks.io/biodynamo-development-documentation/content/) - Documentation

### Collaboration
* [GIT](https://github.com/BioDynamo/biodynamo) - code repository, issue tracker, wiki

## Architecture
to be added soon

## Start Contributing

### Code Quality
At BioDynaMo we are aiming to develop a high quality software product. The following practices help us to achieve this goal:

* C++ Style Guide
* Doxygen Documentation
* Git Conventions
* Test driven development (TDD)
* Continues Integration (CI)

A coding standard is a set of guidelines and best practices which improve readability and maintainability of a code base. Code is more often read than rewritten. Therefore it is important that a developer quickly understands a piece of code even if it was written by someone else. A coding standard helps to achieve that. We are using the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)

Doxygen is used to generate documentation from comments in the source code.

TDD and CI are two practices from agile development. Test Driven Development is a special way of using unit tests. A unit test is a piece of code that tests a certain functionality of our application. If we make some changes in the code and at the end all unit tests pass, we most likely did not break something. This increases confidence in the code and reduces the fear to "touch" others code.
Continues Integration takes all this automated tests and executes them on every change to the code repository. We are using [Travis-CI](https://travis-ci.org/BioDynaMo/biodynamo)

More information:
* [Intro to TDD](https://www.youtube.com/watch?v=QCif_-r8eK4)
* Beck, Kent. Extreme programming explained: embrace change. addison-wesley professional, 2000.

### Git Conventions

**Git Workflow:**

We are following the Git Workflow proposed by Vincent Driessen in his blog post: [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) with the modification that his `develop` branch is our `master` branch and his `master` branch will be replaced with `release`

**Git Commit Message Guide:**

Taken from a great blog post from [Chris Beams](http://chris.beams.io/posts/git-commit/)

1. Separate subject from body with a blank line
2. Capitalize the subject line
3. Do not end the subject line with a period
4. Use the imperative mood in the subject line
5. Use the body to explain what and why vs. how
6. Limit the subject line to 50 characters
7. Wrap the body at 72 characters

```
Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequenses of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```

Use `git commit` without the `-m` switch to write a commit body.

**Master Branch**

Each commit of the master branch should pass the CI build. Therefore all development should be carried out in a feature/hotfix branch. Once development has been finished and the build passes, it can be merged back into `master`.

Merging should always be done without fast-forwarding to preserve history
```
git merge --no-ff
```

**Branch Name Convention**

Name the branch after the ticket you are working on (e.g. `123`).

### Setting-Up the Development Environment - Ubuntu

This section will help you to set-up the development environment. Please also have a look at [README.md](https://github.com/BioDynamo/biodynamo) which contains the most up to date information.

1. Install prerequisites

    ```
    sudo apt-get install git g++ cmake valgrind doxygen
    ```
    This command installs `git` code repository client, `g++` compiler, `cmake` build tool, `valgrind` a tool to debug and profile programs and `doxygen` used to generate documentation from source code comments.

    ```
    wget https://root.cern.ch/download/root_v6.06.04.Linux-ubuntu14-x86_64-gcc4.8.tar.gz 2> /dev/null
    tar zxf root_v6.06.04.Linux-ubuntu14-x86_64-gcc4.8.tar.gz > /dev/null
    cd root
    . bin/thisroot.sh  
    ```
    Download, unzip and set environment variables for ROOT

2. Set-up git

    ```
    git config --global user.name "Awesome Developer"
    git config --global user.email awesome.developer@example.com
    ```
3. Get the code

    ```
    git clone https://github.com/BioDynaMo/biodynamo.git
    cd biodynamo
    ```
4. Compile it

    ```
    mkdir build && cd build
    cmake ..
    make
    ```
5. Execute all tests (this step will take ~30 min)

    ```
    make check
    ```
    Most of the time is spent on valgrind which tests if BioDynaMo is leaking memory. If you are only interested if the unit tests produce the required results run:
    ```
    ./runBiodynamoTests
    ```
    But: before you commit you must run `make check`!

### Development Workflow

Finally, we are ready to get some work done!

1. Go to "Issues" and select a ticket that you want to work on and assign it to yourself

    Let's assume it is `123`

2. Checkout your `master` branch

    ```
    git checkout master
    ```
3. Get latest version of `master`

    ```
    git pull --rebase origin master
    ```
4. Create the feature branch

    ```
    git checkout -b 123
    ```
5. Make your changes
6. Get updates from the remote `master` branch that have been added in the meantime

    ```
    git pull --rebase origin master
    ```
7. Run the tests

    ```
    make check
    ```
8. Commit (have a look at the commit message convention)

    ```
    git add -i
    git commit
    ```
9. Push your changes or go back to point 5

    ```
    git push origin 123
    ```
10. If Travis-CI reports a passing build it is ready to be merged into `master`. Therefore ping me on our dev chat.

## Checklist:
- [ ] [Sign up](https://simba3.web.cern.ch/simba3/SelfSubscription.aspx?groupName=biodynamo-dev) for the `biodynamo-dev@cern.ch` mailing list
- [ ] Request membership for our git repository
- [ ] Bookmark the [development chat](https://cernopenlab.slack.com/messages/biodynamo/) on Slack
- [ ] Introduce yourself - short bio and picture
- [ ] Participate in discussions
- [ ] Start contributing on introductory tickets