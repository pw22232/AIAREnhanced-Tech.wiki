# Git Workflow <!-- omit in toc -->

> **Disclaimer:** If you don't feel the need to read the whole thing, jump to [Workflow Summary](#workflow-summary).
>
> Would recommend reading the entire page once.

## Table of Contents <!-- omit in toc -->

- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Branching Out](#branching-out)
- [Adding Features](#adding-features)
  - [1. Keep Local Repo Up to Date](#1-keep-local-repo-up-to-date)
  - [2. Create Feature Branch](#2-create-feature-branch)
  - [3. Work on the Feature](#3-work-on-the-feature)
  - [4. Commit \& Push Changes for Feature](#4-commit--push-changes-for-feature)
  - [5. Make a Pull Request](#5-make-a-pull-request)
- [Cleaning Up](#cleaning-up)
- [Workflow Summary](#workflow-summary)

## Prerequisites

This guide assumes that you have:

- Git installed on local machine
- a GitHub account
- Git/GitHub linked & authenticated with ssh

## Getting Started

Initialise a repo on GitHub (in this example with a automatically generated README.md).  
Alternatively you could initialise a repo locally and push it to GitHub (add example of this).

![01-initialise-repo](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/e89df0bb-e3ad-4bdb-8d83-9ef3c8f68a6f)

If you made the repo online, clone it to your local machine with `git clone git@github.com:user/repo.git`.

> **Note:** This is using ssh to clone the repo. Alternatively you could use https (but this is **not** recommended):
>
> ```bash
> git clone https://github.com/user/repo.git
> ```

![02-clone-repo+extras](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/88cad735-448a-4662-a257-30c972c466c8)

## Branching Out

Create a new branch on the remote, in this case **_dev_**.

It is convention for branch names to be only lowercase letters.

![03-create-dev-branch-on-remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/4457a340-d9b2-44c9-9356-06be1161c809)

You will be able to see both branches, **_main_** and **_dev_** when you click on the _Switch branches/tags_ button.

![04-see-both-branches-on-remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/be8f12b2-2ed3-499a-91c5-61baa58f5d73)

When you use `git branch` in your local repo, it shows you call the branches. But here, we only see **_main_**, even though we just made **_dev_**.

![05-git-branch-only-shows-main-branch](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/90a05259-f72b-4ead-99c5-c2f00af229f3)

> **Note:** `git branch` is the same as `git branch -l`, both list local branches.

To resolve this, we have to make a _local_ branch that **tracks** the corresponding _remote_ branch.
We do this with the command:

```bash
git checkout -b local-branch-name remote-branch-name
```

In this case we will use:

```bash
git checkout -b dev origin/dev
```

This creates a new _local_ branch, **_dev_**, that **tracks** the remote branch.

> **Note:** The remote repo is (usually) called origin, so **_origin/dev_** is referring to the branch _dev_ on the remote _origin_.

When we try to do this, it doesn't work.

![try to create local branch to track origin/dev](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/1d6841b4-14b7-4122-aec5-06633399eef8)

This is because our local repo isn't aware of the dev branch we made on the remote.

To fix this, we use `git fetch`. When no particular branch is specified, this retrieves all changes from a remote repo without merging any changes into your current branch.

![fetch and create tracking branch](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/e842a428-c769-4396-a1c9-2019397fae25)

After using `git fetch`, you can see it finds a new branch, **_origin/dev_**.  
However, when you use `git branch`, it still only finds **_main_** in our local repo.  
Now we can use `git checkout -b dev origin/dev` to make a local branch that tracks the remote one, and automatically switch to it.  
Using `git branch` we now see that there are both the **_main_** and **_dev_** branches locally, and the `'*'` indicates which branch we are currently checking out.

> **Note:** You can use `git branch -r` to see all remote branches. Here the output would be:
>
> ```bash
> origin/HEAD -> origin/main
> origin/dev
> origin/main
> ```
>
> This is showing 2 remote branches **_origin/dev_** and **_origin/main_**.  
> **_origin/HEAD_** is a special reference that points to the **default** branch in the remote _origin_.  
> Usually, and this case, **_origin/HEAD_** points to **_origin/main_**.
>
> > `git branch -a` lists both local and remote branches

## Adding Features

The next thing to do it add some features to our repo. The way we do this is by creating **feature branches** and making **pull requests** to merge the changes into **_dev_**. Once we've added enough stuff to **_dev_** such that the software is stable and safe enough to be released, we make a **pull request** to merge the changes from **_dev_** into **_main_**.

### 1. Keep Local Repo Up to Date

To start, always make sure that your main branch and dev branch are up to date:

```bash
git checkout main
git pull origin main

git checkout dev
git pull origin dev
```

![update main and dev](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/46f330c2-365a-4b3e-860f-7c16d35d7b96)

> **Note:** In this case we didn't need to use `git pull origin <branch-name>` because when we checkout each branch it tells us it is up to date. You only need to use `git pull origin <branch-name>` if your branch is not up to date.

### 2. Create Feature Branch

Let's make a new local branch (since we'll be coding on our own machine) for our first feature. Branch names should be descriptive, but since this is a demonstration, we can just call it **_feature-1_**.

```bash
git checkout -b feature-1
```

This creates a new local branch called **_feature-1_** and switches to it.

![create feature branch](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/788810cc-bd4a-4885-94f2-450fc301c505)

This branch is not on the remote yet.

![feature branch is local, not on remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/c409affd-f5af-41d2-a8c1-bc783b795c20)

So the next thing to do is push the new branch to the remote repo:

```bash
git push origin feature-1
```

![push local feature to remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/2086534e-d130-4213-b20c-65eb01791bcd)

As you can see, on github.com a new branch was made, called **_feature-1_**.

![feature branch is now on remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/140d099e-8348-40b8-b762-eb53215fc252)

### 3. Work on the Feature

Now we need to work on the feature. Since this is a demo, we will simply create a file called `hello.txt` which contains the string "_hello_".

![work on local feature](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/3e942cc4-35e4-4af6-8000-6b41b8f69c4a)

> **Note:** `nano` is a terminal text editor. The command `nano hello.txt` opens the text editor, and when you add some text and then save and exit, it creates the file `hello.txt` with the contents you specifed.

### 4. Commit & Push Changes for Feature

> **Note:** Use `git status` to display the status of your working directory and staged changes in your local Git repository. It provides information about which files have been modified, which are staged for the next commit, and which are untracked.

![check git status to see untracked changes](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/4c667f1c-2d21-4f11-9230-b0f574cbb123)

Next we stage, commit and push our changes.

```bash
git add .
git commit -m "your commit message"
git push origin feature-1
```

![add commit and push changes](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/45ac89a1-74bb-41bc-a59e-6e85110feaa9)

> **Note:** Notice that these changes are unique to **_feature-1_**.  
> ![changes are only made on feature branch](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/67068bce-bd29-4322-9842-97ac7522cee2)

If we check the remote repo, we will see the changes made in **_feature-1_**, but **_main_** and **_dev_** should not have changed.

![changes visible on origin/feature-1](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/9d912472-848e-4dbe-997f-e27469786466)
![no changes to origin/dev](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/cbcfe3d1-16ba-4bf8-ba22-af564936e155)
![no changes to origin/main](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/74db2b67-2dce-422a-9212-54249974cec0)

### 5. Make a Pull Request

> From GitHub:
>
> Pull requests let you tell others about changes you've pushed to a branch in a repository on GitHub. Once a pull request is opened, you can discuss and review the potential changes with collaborators and add follow-up commits before your changes are merged into the base branch.

We want to merge all of our features onto the **_dev_** branch. So let's do that.
On GitHub, we can either click the _Compare & pull request_ button (as seen above) or go to the _Pull requests_ tab and make one there.

The _Compare & pull request_ option is only available right after you push the feature changes. There has been a time jump for me, so I will use _Pull requests_.

![Create new pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/f8cb0961-9599-4b1c-b4b1-f284c6e4a49c)

On this page, click on _New pull request_ in the top right.

![Create new pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/8f76e1a6-7379-4482-a3ee-91510e640e93)

At the top you will see:

![branch to merge](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/20944b11-3e4d-46ae-8c24-72ec02bab8de)

Right now this means _compare main to main_. This obviously makes no sense. There is no point comparing a branch to itself, we don't want to merge anything into **_main_** yet, and we don't want to merge **_main_** into anything either.

We want to compare **_feature-1_** with **_dev_**.

![branch to merge](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/c3dc628b-f78c-46f2-9a48-99f2816dc0bc)

GitHub compares the two branches and checks if **_feature-1_** can be merged into **_dev_**.

![able to merge](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/39157a45-34eb-43da-8426-d9bdccd36011)

You can see that it says _Able to merge_.

Now to propose this change, we create a pull request.

![Create pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/50fcfb1d-c99d-495a-9931-0fba50c31e0f)

Click _Create pull request_.

![Open a pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/52455a7f-2fb6-4e05-a59f-0b4afea1a700)

There's quite a lot going on here so lets break it down:

First we add a commit message and write any comments about the pull request/what we are proposing is merged.

![Add commit message and comments](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/d5f39fb2-e61e-4865-adad-f002ad23b9e1)

Underneath we see the changes we are proposing.

![Proposed changes](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/0961e1d4-7627-4cae-985f-2f27298c50c6)

On the right we can choose who will be assigned to the PR and who will be asked to review it. We can also add labels to describe the PR and add it to a Project (e.g. Kanban board).

![Assign roles](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/bc88a830-b02e-471b-8061-6b7e2c70adbd)

Since this is a demo there are no reviewers and no projects or milestones, but in practice the reviewers will be other members of your team and the project will be the Kanban board.

Now we can click _Create pull request_.

> **Note:** If you click the arrow on the right side of the button, there is the option to make a draft pull request.

This creates a pull request.

![Pull request opened](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/2a649376-110f-4fef-ad16-1926f34c69fd)

At the top there 4 tabs:

- Conversation
- Commits
- Checks
- Files changed

#### Conversation <!-- omit from toc -->

Here the team discusses the proposed changes. Changes can be made based on feedback. If everyone agrees that the propsed changes are okay, then click _Merge pull request_ to merge the changes into **_dev_** from **_feature-1_**.

#### Commits <!-- omit in toc -->

Here you can see all of the commits that have been made on **_feature-1_** that are potentially being merged into **_dev_**.

#### Checks <!-- omit in toc -->

Some type of automation using GitHub Actions.

#### Files changed <!-- omit in toc -->

Here you can look at the actual changes made to any files.

If the team decides the changes bad, then click _Close pull request_.

If the team decides the changes are good, then click _Merge pull request_.

> **Note:** We have some options here. If you click on the arrow on the right of _Merge pull request_, you will be presented with 3 options:
>
> - Merge pull request
> - Squash and merge
> - Rebase and merge
>
> Each of these have their own use cases:
>
> #### Merge pull request
>
> Use regular merge when you want to preserve a detailed history of individual commits on the feature branch. This is suitable for situations where you need transparency and when maintaining a granular history is essential, such as in larger teams or when working on complex features.
>
> #### Squash and merge
>
> Use squash and merge when you want a cleaner and more concise commit history on the main branch. This is suitable when you want to avoid cluttering the main branch with many small commits and prefer a single, well-documented commit for each feature. It's great for simplifying changelogs and code review.
>
> #### Rebase and merge
>
> Use rebase and merge when you want a clean, linear commit history on the main branch. This is beneficial when you want to ensure that feature branches are always based on the latest code and when maintaining a clean, straightforward history is important. It's often used in workflows with short-lived feature branches.
>
> > Given that in this project we are marked partly based on the commits we make, it is probably best we use _Merge pull request_ as it preserves all commits that we have made.

We get asked to confirm the merge.

![Confirm merge](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/b6f7192e-aa2f-40ec-a9f9-f2c1359411ff)

Click _Confirm merge_.

> **Note:** I also added a comment.

If all goes to plan, we should have a successful merge.

![Successful merge](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/046b311b-ff4f-4acc-af86-d619af7abad9)

Now we can checkout the 3 branches and see what has happened.

We see that **_main_** is still the same.

![main after pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/6db0786e-acea-4cb1-904f-a6bde8dfef30)

We see that **_feature-1_** is still 1 commit ahead of **_main_**.

![feature-1 after pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/4bebe01f-ede1-40e1-9934-03140692788a)

However **_dev_** is now 2 commits ahead of **_main_**.

![dev after pull request](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/aadcac22-ba8c-44e3-9346-5d8e3c0d7ad7)

If we click _2 commits ahead_ we can see why.

When we do a pull request using _Merge pull request_, all commits from the feature branch are added to dev, and another commit is made to describe the actual merge pull request itself.

![dev commits](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/b9558749-198a-4fa8-8d40-64f37013d70b)

## Cleaning Up

Since **_feature-1_** is a feature branch, it is no longer needed (one branch for one feature). Firstly we delete **_feature-1_** on the remote. This can be done in two ways:

1. Click _Delete branch_ on the pull request page
2. In a terminal, run the command `git push origin --delete feature-1`

![Delete remote feature branch](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/359ff37c-a978-4f7d-a518-d6eb6ea0227d)

Next we need to run `git fetch` to fetch the latest changes (i.e. the pull request and the branch being deleted) to ensure our local repo is up to date.

> No image for `git fetch`. Sorry.

Update our local **_dev_** branch with `git pull origin dev`

![Update dev](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/a887d460-b2ed-448a-88ac-0d9afdf915e8)

We can now see that **_feature-1_** is not on the remote, but it _is_ still on the local repo.

![Check local and remote branches](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/c93b1017-4331-43be-ac07-4d0a5e795509)

![Feature-1 not on remote](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/0ad825a7-a9aa-4819-a6a6-6fe5b89c10a6)

Finally we delete **_feature-1_** locally with `git branch -d feature-1`

![Delete feature-1 locally](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/4c566101-e75f-4be7-a86b-a57bfa7085d2)

> **Note:** If the not fully merged `git branch -d feature-1` won't work. If you are sure it is safe to do so, you can forcefully delete the branch with `git branch -D feature-1`.
>
> **Note:**
> We can use `git branch -a` and `git remote show origin` to see the status of our repo.
>
> ![Check status of repo](https://github.com/spe-uob/2023-AIAREnhancedTech/assets/123549235/8490c1ad-107b-4b64-8ce8-f9f4be40e52d)
>
> `git branch -a` shows all local and remote branches.
>
> `git remote show origin` provides information about the remote repo _origin_.

We can repeat the process of making feature branches, merging them into **_dev_** with pull requests and then cleaning up. Once we have a stable, releasable version of the project, a pull request can be made to merge all the new features into **_main_** from **_dev_**.

## Workflow Summary

Create a branch **_dev_** on the remote repo.

Then, on a terminal:

```bash
# fetch latest changes from remote (i.e. there is now a dev branch)
git fetch

# create local dev branch that tracks the remote dev branch
# (if you haven't already)
git checkout -b dev origin/dev
```

Start adding features:

```bash
# fetch any changes from remote repo to make sure local repo is up to date
git fetch

# make sure main is up to date
git checkout main
git pull origin main

# make sure dev is up to date
git checkout dev
git pull origin dev

# create feature branch locally
git checkout -b feature

# push feature branch to remote
git push origin feature

# work on the feature

# push changes on local feature to remote feature
git add .
git commit -m "commit message"
git push origin feature
```

Create a pull request to merge into **_dev_** from **_feature_**.

As a team, review the proposed changes. If they are good **merge the pull request** and then **confirm the merge**.

Next, delete the remote feature branch, either on the website or via the terminal, and delete the local feature branch:

```bash
# delete the remote feature branch
git push origin --delete feature

# fetch latest changes from remote
git fetch

# update local dev branch
git pull origin dev

# delete local feature branch
git branch -d feature
```

Keep adding features and merging them into **_dev_**.

When you want to release:

1. Make a pull request to merge into **_main_** from **_dev_**.
2. Review changes
3. Resolve any issues
4. Merge the pull request
5. Confirm the merge

Then repeat this process, merging features into **_dev_** before merging **_dev_** into **_main_** (all with pull requests).