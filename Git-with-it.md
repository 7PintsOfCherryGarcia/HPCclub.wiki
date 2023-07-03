This page will cover the basics of using Git, and how to navigate and contribute to the [**HPCclub GitHub repo**](https://github.com/7PintsOfCherryGarcia/HPCclub)

# Git basics

**Step zero**: Make a GitHub account and install `git` on your machine**

- Go to [https://github.com/](https://github.com/) and sign up
- [System-specific git installation instructions](https://github.com/git-guides/install-git)
- [Git configuration instructions](https://docs.github.com/en/get-started/quickstart/set-up-git)

***💡 “But wait, what is the difference between GitHub and `git`?”***

GitHub is where all of our code is ‘hosted’, and `git` is the program/protocol we use to perform operations on GitHub-hosted code.

A central hub, where all code managed by `git` is stored, is called a ‘repository’ (repo for short)

In general, we operate git with the following syntax:

`git function <options>`

The most fundamental operation, is to download a repo to your local machine.

To to do this, we `git clone` it:

```bash
git clone https://github.com/7PintsOfCherryGarcia/HPCclub 
```

This will create a directory called `HPCclub` containing the contents of the repo. The operation should yield terminal readouts that look something like this:

<img width="1061" alt="Untitled" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/6a5f1a07-89c9-4498-9d29-ee3070162650">

***💡 Ok, I’ve cloned the repo - now what?***

You’ve now set up possibly the most powerful code managing tool on the planet…

But we’ll start of with the simplest operations, in the following section.

## Rules of thumb

- `cd` into the repo, and every time you want to perform a `git` action on a repo.
- Always `git pull` before you start working on a repo.
    
    This is to make sure that you aren’t working on an outdated version of the repo. 
    
    You can manually check whether you’re up-to-date or behind, using `git status`
    
- Make sure you are working on the ‘development’ branch
Change what branch you’re working on with:`git checkout <branch_name>`
Example, if you are working on an exercise, you would perform

```bash
git checkout exercises
```

- If you want to add code to the repo, always follow the **The Central Dogma of Git (CDoG)**
    1. Add 
    `git add file.c` for specific file
    `git add .` for entire directory
    2. Commit
    `git commit -m "Added awesome function"`
    3. Push
    `git push`

---

# Working on the repo

This guide will focus on an overview of working on code on the HPCclub repo.

For general navigation instructions, please view the README section on the repo website (underneath the directories pane). 

## Repo structure

In general, code that we’re working on is stored in the `src` directory (which stands for ‘source’).

At the time of writing there are two folders: 

```bash
exercises
libraries
```

Note: in the future, every project will have its own folder. 

While we’re still in the ‘learning’ phase, code we cover in sessions, along with the optional take-home tasks we received are contributed to in the `exercises` directory. 

***💡 See the ‘I volunteer as tribute!’ section, for how to submit code to the repo.***

Libraries contain frequently-used code, which can be imported into other projects for re-use - similar to how one would import or load modules in Python or R.  

Libraries consist of 3 types of files 

- Header (`file.h`)
- Definitions (`functions.c`)
- Makefile (compilation instructions)

The definition file contains all of the functions and code we have written.

The header file is a neat way of displaying the contents of our main functions file. Typically, it will contain a DECLARATION of each function, along with a descriptive comment for what said function does:  

<img width="897" alt="Untitled 1" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/
121201280/ca7e0cb4-d2ab-4f70-bf9b-23f766bd0d93">

***💡 The function declaration needed to complete the exercise will usually be contained in the respective library header file***

---

## ”I volunteer as tribute!”

Contributing code on a large-scale git project operates on two fundamental operations:

1. **Creating a fork (or forking) the repo and cloning it** 
2. **Creating a pull request, to submit your contribution**

We’ll go through these operations. But first:

***💡 What’s the forking difference between a fork and clone?***

A fork, allows for any user to contribute to a repo while:

- not having ownership of the repo
- still receiving credit for their contributions

**Problem:** When you clone a repo not created by you, you can’t push changes to it - since you don’t have ownership. 

**Solution:** create a fork. 

Essentially, a fork is a special type of repo ‘clone’ - but when you push changes to it, you are pushing to your own unique copy of it. Once you make a contribution that you want to add to the repo, you can  submit your code for the repo admin/owner to review. 

Ok.

With that out of the way - let’s forking get on with it. ~~This is the last time I make that pun I promise~~

**STEP 1: FORK REPO**

- Access repo through browser
- Click the ‘fork’ button, in the top right

<img width="1636" alt="Untitled 2" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/a997cc32-18fe-4069-ab1e-e05d83ae455d">

- **UNCHECK** the ‘only fork main’ branch checkbox
- **Protip:** add a unique identifier (e.g. your name) to the end of the fork title, so you can distinguish it from the main repo (remember a fork is your own personal COPY of the repo).

**STEP 2: Clone fork to local machine**

- Copy URL to your fork (example):
`github.com/your_github_username/HPCclub_unique_ID`
- Open Terminal, and `cd` to the desired location of your fork
- Clone the fork
`git clone <URL_to_fork>`

**STEP 3: Switch to ‘development’ branch**

- In general, ALWAYS work on a designated branch for development
    
    Exercises for example has its own branch
    Switch to a branch with:
    `git checkout <branch_name>`
    
<img width="1009" alt="Untitled 3" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/d4eeb8a5-7323-413a-8d13-6731e0a70689">    

**STEP 4: Work on your awesome code to submit 😎**

**STEP 5: Perform CDoG**

Example: 

<img width="786" alt="Untitled 4" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/3fb649f6-38bd-48cb-8b4b-0c1947c63c5c">

**STEP 6: Create Pull request**

- Go to your fork’s website, click the buttons: Contribute → Open pull request:

<img width="1246" alt="Untitled 5" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/676692d9-d56c-45ec-81d3-ac087b7d3e5b">

- Provide a helpful 1) Title and 2) description for your contribution, and 3) Create pull request

<img width="1289" alt="Untitled 6" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/3f341857-14c2-4af1-a16f-1c2711041a06">

**EPILOGUE:**

- Upon creating a pull request, the code you contributed will be submitted to the repo’s owner (i.e. Julian), for review
- The repo owner can choose to ‘accept’ your changes. Once this happens, you’ll receive a message, and your changes will be ‘merged’

***💡 Note that even though we worked on and submitted from the `exercises` branch, the owner can merge the changes with whatever branch they want - for example `main` in this case***

<img width="1146" alt="Untitled 7" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/97fe8525-10e4-4a74-8727-b388675a6423">

The coolest part about this? Your contributions are documented, so you’ll receive credit for the parts you added. 🙌 Inspect the list of contributions by navigating to the file in question, and clicking the **‘Blame’** button:

<img width="655" alt="Untitled 8" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/86e88cdf-6816-4c6b-81a9-82f61d9e0b85">

<img width="1381" alt="Untitled 9" src="https://github.com/7PintsOfCherryGarcia/HPCclub/assets/121201280/c9f6c7f0-f2f5-45eb-9384-cfa23a1a3b74">

With that, **Congratulations - you are now fully equipped to go forth and Contribute to Free Open-source Software!!! 😎**