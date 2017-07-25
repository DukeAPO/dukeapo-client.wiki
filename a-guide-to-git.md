> based on "git your shit together" powerpoint by jiawei and dev

# what is git?

## git gives you version control

What is version control? Well, version control lets you do two things:

1. Track changes over time (what did my code look like four days ago?)
2. Work with other people (we can all contribute to the same project)

## do we want everything under version control?

No! Git is also called "source control" because it gives you a "source" from which you can generate everything else you need. If you want to tell a friend how to make a cake, all you need to do is send them the recipe. You don't need to send them all the ingredients. 

## sharing

One of the key reasons we use Git is it lets us share our project. One way we do this is with **branches**. The first branch you should know about is the branch called "master". This is the "official recipe" for our website.

But let's say I want to try tweaking the recipe by adding a new icon. What I can do then is branch off from master and create a branch called "new icon" (you can name it whatever you want). It's a direct copy. I can then make my changes on my "new icon" branch without affecting what's on master (and what's shown on our website).

After I make my changes and test them, I can then merge them back into master. Now, master will be updated with my additions.

Of course, it can get tricky with a lot of people making changes at the same time. As such, here's our Git workflow:

# how to use it

## step 1: make some changes on a new branch 

### pull down updates

Start off by "pulling" down the most recent version of master. Git doesn't automatically sync like Google Drive, so you do this manually with the following command: `git pull origin master` 

Note: "origin" is just a shortcut for the entire URL of our repository. "master" is the name of the branch

### make a branch 

Next, make a new branch to work off of. We use "feature branches" where you create a temporary branch named after the fix or feature you're adding to the project: `git branch -b <enterNameOfBranchHere>`

If at anytime you want to change branches, type `git branch` to list out the branches you have (an asterisk will appear next to the one you're on)

And then type `git checkout <nameOfBranch>` to switch. If you have errors, message Brian. 

### make changes

Now, you're on your branch and can make any changes you want.

### check your changes

Now that you're done making changes. Type the following to see what they look like: `git st` (short for `git status`) will list what files you changed. 

> Note: M = modified, A = added, D = deleted

If you want to look at what you did specifically to each file, type `git diff` 

> It'll open up changes in Vim (an 'interesting' text editor). To scroll, use the `J` key to go down and `H` to go up. To scroll even faster, do `CTRL + F` to go down and `CTRL + B` to go up. To exit, type `:q!`. If anything weird happens, ask Brian.

Ok, if your changes look good, you are ready to commit them. 

Basically, the process is:

1. Make some changes
2. Add the changes to the staging area
3. Commit these staged changes to our shared history

![git flow](http://i.imgur.com/6Zd7Bth.png)

So you already did (1) by changing stuff. On to (2):

### adding changes

You add changes with the `git add <stuff>` command. There's a few variations: `git add <nameOfFile` will add a file and only that file. `git add .` will add any files in the current folder or folders inside this one (the `.` always mean this folder). `git add -A` will add ANY file in your entire repo that you changed

### committing changes

Finally, you can commit your changes (bundle them together) and store this. `git commit -m "type a message explaining what you just did"` 

> Always include a message so we can figure out what your change did while looking through the log!

### push changes

So right now, everything we've done has just affected your local computer. But we want to share this so everyone on the team can check it out. `git push origin <nameOfYourBranch>` will do that.

### make a pull request

So right now, your changes live on the remote (ie on GitHub) branch. But not on master, where they should eventually go if they're ok. 

What you do next is make a pull request on GitHub's website from your branch into master.

Describe what you did and assign a reviewer (someone else on the team to take a look).

### squash and merge

Finally, if it looks good, you can hit `squash and merge` on GitHub's website. Squash means that if you made multiple commits, they'll all get combined into one (so we don't have a huge amount of commits) and merge means merging your branch into master.

### clean up

You can now delete your branch and start a new one for whatever else you work on. Also delete any issues you solved.


