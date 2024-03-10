# TODO

## Repository Structure

Delete `.DS_Store` or add it to `.gitignore`.

Maybe get rid of image too? (insert it directly into the wiki page)

## Branching

Get rid of `Dev`. Use `dev` instead.

> We have created `dev` but we need Alex to make it our default branch so we can delete `Dev`.

Merge `metadata` into `main` with PR (see feedback below).

Deal with stale branches (`blank-app`, `design-concepts`): either we merge them into `dev` or we delete them. 

## Pull Requests

When doing pull requests, make sure there is actually a description of what has been done.

Make sure there is at least 1 reviewer who actually does review the changes.

## README

### User Stories

Add more conventional user stories:

> As a ____, I want ____ so that ____.

Do this for our three personas (beginner, intermediate and advanced (maybe rename them for the user stories)).

Have different user stories for MVP (MLP in our case), Beta and Final releases respectively.

### User Instructions

Start adding dev and user instructions. (right now we only say that Xcode is required, talk about how to do this, versions etc.)

Need to have dev instructions (for people who want to contribute to the project) and user instructions (how a normal user would be able to use it -- e.g. TestFlight w/ link).

## Development

Start working on a backend that will store enhancement data so we can connect it to the app.