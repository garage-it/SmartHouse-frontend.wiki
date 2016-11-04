# Working with git

## Branches

* master - represent the latest development changes for the next release

## Configuration

* Open the **Terminal** application.
* Go to the project root.
* Setup your name and email address.   
 
    Your name will be used to label all your git commits. 
    To specify it type everything after the `$` here:
    ```bash
    $ git config user.name "Name Surname"
    ```
    Configure the email address that will be associated with your git commits.
    ```bash
    $ git config user.email "name@company.com"
    ```
    For Windows users, set core.autocrlf to false to not change end of lines automatically ([refresh the repository after changing](https://help.github.com/articles/dealing-with-line-endings/#refreshing-a-repository-after-changing-line-endings)):
    ```bash
    $ git config core.autocrlf false
    ```

## Commit comments

**Format:** `[TG-%ticket number%][%type%] %subject%`

1. Message should start with Taiga **ticket number** within square brackets.
2. Then should be specified **type** of commit within square brackets.
3. And finally should be added message **subject**.

Commit subject should represent actual changes done by this commit in past tense.

Prefer small commits, dedicated to a single problem. Changesets of 45 files are difficult to review and merge.

**:exclamation: General rule:** No commits without Taiga ticket ID in a commit message

**:grey_exclamation: Note:** If your commit is not related to any ticket (e.g. refactoring, code cleaning, minor bug fixing), use `TG-TECH` placeholder.

### Type

Must be one of the following:

* **feat:** A new feature
* **fix:** A bug fix
* **docs:** Documentation only changes
* **style:** Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
* **refactor:** A code change that neither fixes a bug nor adds a feature
* **perf:** A code change that improves performance
* **test:** Adding missing tests
* **chore:** Changes to the build process or auxiliary tools and libraries such as documentation generation

For example:

>`[TG-XXXXX]``[feat]` Implemented some feature.

>`[TG-YYYYY, TG-ZZZZZ]``[fix]` Fixed some bugs that related to few tasks.

## Rules

* Use `--no-ff` flag when performing a merge.
* Use `git pull --rebase` when you need to merge with remote

## Workflow

We are using the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow):
* No direct commits to master are allowed!
* The `master` branch serves as an integration branch for features. 
* Each new feature should be branched off from `master` and should be pushed to the central repository.
* After task is finished, create merge request for the feature.
* Technical tasks, hotfixes and refactoring can be made in `master` without branching off

### Naming Convention
* Name of feature should be lowercased story number
* Prefix your task with story type (story, bug etc.)

For example: 

>`story/TG-12345` 

>`bug/TG-12345`

For more details see [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) and [GitLab Flow](https://about.gitlab.com/2014/09/29/gitlab-flow/).

## Changing elements status via commit message

The status of any issue, task or user story can be changed via commit message

Just add to your commit message something like:

```
TG-REF #STATUS-slug
```

REF: US/Issue/Task reference of the element you want to modify
STATUS: New status slug to set, you can find all of them in: US STATUSES

Read the [doc](https://tree.taiga.io/support/integrations/changing-elements-status-via-commit-message/) to find all possible statuses

An example, please!

```
TG-12345 #closed
```

In this example, 12345 is an issue reference and with this command, the issue will change its status to closed.
