## The process

GitHub projects (like our [Rover Project](https://github.com/WWU-Robotics-Club/Rover/projects/1)) are made to support a [KanBan](https://kanbanize.com/kanban-resources/getting-started/what-is-kanban/) type development process (alternatives include agile and waterfall). Basically, it is a way a to organize a project and keep track of work that's being done. Here is how we'll use it:

* Everything that needs to be done is turned into an [issue](https://github.com/WWU-Robotics-Club/Rover/issues). That list of issues is the called the backlog.
    - Issues can be tasks, bugs, requests, etc
    - Issues are grouped into larger [milestones](https://github.com/WWU-Robotics-Club/Rover/milestones)
* When we decide to work on an issue, it is added to the [project board](https://github.com/WWU-Robotics-Club/Rover/projects/1). This makes it easy to keep track of what everyone is doing and what needs to happen next.
    - Move issues between columns on the board as appropriate
    - Assign yourself to an issue while working it
    - Use comments on the issue for relevant discussion. User can be tagged (e.g. @johndoe) or other issues linked (e.g. #7)
* After all work is finished and reviewed for an issue, it is marked as closed and taken off the board.

## Workflow & Guidelines

This is what a typical workflow for completing an issue looks like, along with some guidelines:

Todo: test this

* Make a branch or fork to put your changes on
    - Todo: Why? Branch per issue or per person? Naming conventions? Delete branches after?
* Make your changes and commit them
    - Try to make code readable and self explanatory and explain the rest with comments
    - Try to follow the generally accepted style for what you are working on
        - Use 4 spaces for indentation
        - [git](https://github.com/agis/git-style-guide)
            - Commits should always be linked to an issue, for example if the issue number is 24, put #24 at the end of your commit message. This makes commits show up on the issue's page, and makes it easy to find why changes to code were made. Useful with [git blame](https://git-scm.com/docs/git-blame).
        - [Python](http://google.github.io/styleguide/pyguide.html)
            - Todo: summarize
        - [C++](https://gist.github.com/lefticus/10191322)
            - Todo: summarize
* Push the changes to the branch
* Update documentation. Previous steps might cover this (comments, commit messages, and issue descriptions) so it might not be needed. Update relevant wiki pages.
* Submit a pull request to origin master
    - Todo: how?
* The changes will get reviewed and merged