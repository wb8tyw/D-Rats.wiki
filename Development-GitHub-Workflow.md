# Development GitHub Workflow

## General best practices

* Use a fork of the upstream repository.

* Never commit to the master branch directly after the initial commit to create the repository.

* Make a note of the commit message format used by the upstream.
There are tools to create change logs and release notes from the commit comments.

* Git has its own general assumptions about the commit message and generally the vim editor will let you know if you are not in compliance by highlighting the violation.


## Keeping fork up to date with upstream

Do not merge your development branches into any branch that is copied from what was maintained by the master.

This means that you can use a force push to make those branches in your fork to be identical to the upstream.

The GITHUB web UI will have a button to create a PR request to update your repository.  If you do that the branches will have the PR in addition to the updates so will not be the same.

See [Working with forks](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/working-with-forks) on the steps for managing fork from the command line.

Automation tools like Jenkins can be set to monitor the upstream for changes and automatically update the fork.

Triggering an such an update on a change to the upstream generally requires the administrator of the upstream to setup a web hook, which contains a URL to a web server that is visible on the public Internet.

For a project with a low change rate, a simpler poll of a few times a day should be sufficient for automation.

## The gitconfig File

This is assuming a Linux compatible git client.

You need the a minimum of the following in the .gitconfig file in your home directory

Todo, add the git commands that setup the file.  I just normally use a text editor.

~~~config
[user]
	email = you@example.com
	name = YourName Here
[core]
	editor = vim
[push]
	default = simple
~~~

## Creation of a Pull Request

* Create a branch in git for the change.  If a ticket is involved, it may be useful to put the ticket
  in the branch name.

* Make the edits and test them.  Make sure that you run lint checks.

* Commit the change to the branch.

* Push the change to the branch on your local fork.

~~~bash
[user]
	email = wb8tyw@gmail.com
	name = John E. Malmberg
[core]
	editor = vim
[push]
	default = simple
~~~

At this point ideally some automation will be run to do linting and some testing on the code.

For security, you should only allow automation to run code in pull requests from trusted contributors.

It generally takes an initial force push to create a branch for pull request.

Note, once a Human review has started on a Pull Request, you should not do a force push to the branch used for it.

Until a Human review has started on a Pull Request, you can update it with a force push.

If you need to experiment after a human review has started, use a new branch to test your changes and then when they work the way that you want, merge that change with the Pull request as one commit.


## Pull requests to my local fork

This fork is intended for my experimentation.  Unless your PR is specific to something that I am currently testing, it is probably better to submit it to the upstream repository.

### Automated tests on pull requests

Todo

## Submitting Pull requests to upstream

See [Creating a pull request from a fork](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork)

