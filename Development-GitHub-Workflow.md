# Development GitHub Workflow

## General best practices

* Use a fork of the upstream repository.

* Never commit to the master branch directly after the initial commit to create the repository.

* Make a note of the commit message format used by the upstream.
There are tools to create change logs and release notes from the commit comments.

https://www.conventionalcommits.org/en/v1.0.0/
https://mokkapps.de/blog/how-to-automatically-generate-a-helpful-changelog-from-your-git-commit-messages/

* Git has its own general assumptions about the commit message and generally the vim editor will let you know if you are not in compliance by highlighting the violation.

TODO: find a link for formatting a git commit message properly.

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

## Tickets to my local fork

All feedback is welcome.
Please try to describe if possible how to best to reproduce the issue in the case of a bug.

Fixes are only being done to my experimental fork and are not being also done to the official upstream of d-rats by me.

Priority is to fixing broken items in my fork over adding new features.

I have labels for setting the status and class of tickets.
Important ones are "Waiting Verification" and "Verified"

A ticket waiting for verification is waiting for someone other than me to confirm that it is fixed.
Then the "Verified" label should be put on it, and the "Waiting Verification" label removed.

I would be prefer to be the one that closes tickets, even though it may look like the work is done, there may be a reason to keep the ticket open.

## Pull requests to my local fork

This fork is intended for my experimentation.  Unless your PR is specific to something that I am currently testing, it is probably better to submit it to the upstream repository.

The python_tyw branch is the branch that I am maintaining for my fork.

The master branch is tracking the https://github.com/maurizioandreotti/D-Rats and is periodically synced to it, so any changes made directly to it that are not in Maurizio's repo will be erased.

Also I am trying to maintain my fork in to close to the same standards that I have been held to on professional standards.  Some of this stuff is new to me, and some is stuff that I am trying to remember, so please bear with me.

This is also practice for working things out for [Planing for a D-Rats Organization Project](https://github.com/wb8tyw/D-Rats/issues/77)

### Merging or landing a Pull Requests

I am the only one that should merging or landing a Pull Request to my repository even through people added to the project also get the ability to merge PRs, please do not merge any Pull Requests, even if you think they are complete.

### Commit messages

I would like the commit messages to be able to be automatically scanned to create a changelog per the general practices above.
As I have not yet tested doing so, the format below may be changed in the future, once I get the process running.

See: https://www.conventionalcommits.org/en/v1.0.0/

I think the title line must be less than 68 characters, but need to look up the exact number.
I currently rely on VIM to tell me when the line is too long.

There must be a blank like after the title line.

Lines should not be longer than about 70 characters, at some point I need to look up the
reference for that.

I do not have a list of sections yet.
In general it is either module name with out the file type for the majority of the changes, or the directory name that most of the modules are in.  Example "(map)" "(config)"

```text
fix:(section) Summary of change

More detailed explanation of change.
Issue number if there is an issue filed for it.

dir/filenme.py:
  Any global changes
  in module foo, make sure bar is of bytes type
```

### DocStrings

All new classes/functions/methods should have DocStrings in the following the Sphinx format:

https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html

And some great help from what have not found else where.

https://samnicholls.net/2016/06/15/how-to-sphinx-readthedocs/

It is nice to add DocStrings when you can to changed code.

If you are mostly fixing DoCstrings or fixing pylint noise, then it is better for that to be in a separate pull request with no other coding changes.   Just a guideline to help reviewers.

If you are changing actual code and DocStrings/pylint at the same time, reviewers might miss new bugs accidentally introduced into the code.

With recent commits to my fork the HTML documentation can now be easily generated.

You need the python-sphinx package to be installed.

The HTML document tree in the `docs/_build` directory can be generated with:

```bash
cd docs
make html
```

Currently the make procedure is generating warnings as I just got it running, and of course it is finding
bugs in the existing doc-strings and modules.

Short term goal is not to add any more warnings.
Long term goal is get all the warning messages to be resolved and to add additional helpful documentation.
And eventually have this published by a github action.

You should be able use `file:///absolute/path/to/d-rats/source/docs/_build` from a web browser to inspect the
generated documentation.

### All Pull Requests should be scanned by pylint first.

PRs should have pass a pylint scan before submission.

Pylint is a tool that scans programs for errors and style.
It has found many existing bugs in d-rats so far.
Some of the style checks can be customized to the project, but in general I am trying to leave most of them at the defaults for now.

Even better if they are also scanned by pyright also known as pylance.

In general we want to fix all pylint messages possible.
Unfortunately some pylint diagnostics can not be easily fixed at this time and must be suppressed with a line similar
to the one below, with the messages below.
`# pylint: disable=message-one, message-two`

Pylint suppressions are currently acceptable for otherwise unchanged code if unrelated to the change.

New code should pass pylint as much as practical.

If a lot of pylint changes are needed, it is better to split up into two Pull Requests, with the first Pull Request just being the changes silence the pylint messages.  As with Docstrings, this is just a guideline.

See https://github.com/wb8tyw/D-Rats/wiki/Conversion-to-Python3-Notes#pylint


### Automated tests on pull requests

Todo

* Want to run a spelling checker.
* Want to run pylint and other linters.
* Want to run the setup.py script
* Want to generate Sphinx documentation
* want to run module unit tests

## Submitting Pull requests to upstream

See [Creating a pull request from a fork](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork)

