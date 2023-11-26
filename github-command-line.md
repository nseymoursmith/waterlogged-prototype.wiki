# What?

Git is a command-line tool. It is good. Git*hub* is a web-based GUI for git.
The two are considered synonymous, but they are not (quite)

Someone created a tool that allows you to use git*hub* things on the
command-line - that is, as if they're native git commands.

# Why?

I prefer to stick to a context - if I'm working in *git* CLI, I would rather not
switch to a GUI for the last step.

# Is this not a little bit fussy?

Oh yeah.

# Installation

Available on most package managers - most platforms it's `sudo apt install gh`;
there's community versions elsewhere - eg `sudo pacman -S github-cli`

# How to use it

## Basic stuff

- `gh pr list` -> list pull requests
- `git pr create` -> create pr - leave blank for a walk through, or options:
  - `--base` -> the branch being pulled *into*; the code's new host (usually main)
  - `--head` -> branch being pulled *from*; usually the feature branch. defaults to current branch if none specified
  - `--title` -> Name for the PR
  - `--body` -> body text for the PR
  - `--assignee username_here`
  - `--reviewer username_here`
- `gh pr review n` -> review pull request (where n is PR reference)
  - will walk you through the review
- `git pr merge n` -> where n is the PR reference - options:
  - `--delete-branch` -> delete (local & remote) branch after merge
  - `--squash` -> squash commits on branch into one commit
  - `--body` -> body text for merge commit
  - `--subject` -> header for merge commit

## Example

```console
gh pr create --body main --head adding-bats-test --title "adding BATS testing to project" --reviewer nseymoursmith
```


