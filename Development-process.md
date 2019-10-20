## The Process

GitHub projects (like our [Rover Project](https://github.com/WWU-Robotics-Club/Rover/projects/1)) are made to support a [KanBan](https://kanbanize.com/kanban-resources/getting-started/what-is-kanban/) type development process (alternatives include agile and waterfall). Basically, it is a way a to organize a project and keep track of work that's being done. Here is how we'll use it:

* Everything that needs to be done is turned into an [issue](https://github.com/WWU-Robotics-Club/Rover/issues). That list of issues is the called the backlog.
    - Issues can be tasks, bugs, requests, etc
    - Issues are grouped into larger [milestones](https://github.com/WWU-Robotics-Club/Rover/milestones)
* When we decide to work on an issue, it is added to the [project board](https://github.com/WWU-Robotics-Club/Rover/projects/1). This makes it easy to keep track of what everyone is doing and what needs to happen next.
    - Move issues between columns on the board as appropriate
    - Assign yourself to an issue while working it
    - Use comments on the issue for relevant discussion. User can be tagged (e.g. @johndoe) or other issues linked (e.g. #7 or WWU-Robotics-Club/Rover#4 if in another repository)
* After all work is finished and reviewed for an issue, it is marked as closed and taken off the board.

## Workflow & Guidelines

We will use the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow). This is a way of using git to allow multiple people to work on the same git repository and lets changes be reviewed before they are added to the master branch. Here are the basics of how code gets into the master branch and some guidelines:

* Make a branch to put your changes on
    - Name the branch after what it is for working on, e.g. "issue-15"
    - Branches can be deleted after they are merged
* Make your changes and commit them
    - Commits should always be linked to an issue, for example if the issue number is 24, put #24 at the end of your commit message. This makes commits show up on the issue's page, and makes it easy to find why changes to code were made. Useful with [git blame](https://git-scm.com/docs/git-blame).
    - Each commit should be for a single issue or logical change. See [this page](https://github.com/agis/git-style-guide#commits) for more info.
* Push the changes to the branch
    - Do this often so you have a backup of your code and other people can see it
* Update documentation. Previous steps might cover this (comments, commit messages, and issue descriptions) so it might not be needed. Update relevant wiki pages.
* Submit a pull request to origin master
* The changes will get reviewed and merged

The [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) page has a step by step example of this process in action. The [git style guide](https://github.com/agis/git-style-guide#table-of-contents) is a good reference good and bad git practices.

## Coding Style
- Try to make code readable and self explanatory and explain the rest with comments
- Try to follow the generally accepted style for what you are working on
    - Use 4 spaces for indentation
        - Exception: use 2 spaces in Arduino code
    - [Python](http://google.github.io/styleguide/pyguide.html)
        - Todo: summarize
    - [C++](https://gist.github.com/lefticus/10191322)
        - Todo: summarize