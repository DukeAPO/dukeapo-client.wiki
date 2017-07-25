# Getting started

> The most annoying part of any project is getting things installed so I'll do a quick write-up of everything I had to do to get started. These instructions are for Mac.

## Downloading the project

First, open up Terminal. You can just do `CMD` + `Space` and type "Terminal" in the search bar. I recommend pinning Terminal to your dock.

![terminal](http://i.imgur.com/Y1o9O7T.png)

### Basic Terminal commands

You can look up entire sheets of these (they're super useful) but here's a few that I use a lot:

`ls` - lists what files are in your current folder
`open .` - opens the current folder in Finder 
`cd <name of folder>` - changes directory (ie folder) to whatever you specify
`cd ../` - changes directory to the parent folder (whatever folder is holding the one you're in now)
`cd` - goes to the root (highest) directory that contains all folders on your computer
`mkdir <name of folder>` - makes a new folder with desired name
`cat <text file>` - prints the contents of a text file in the Terminal

### Clone (download) the project

cd (change directory) to or make a new folder where you want to hold all your GitHub projects. I just make a `GitHub` folder somewhere and put all my stuff there. Once you're inside that folder, `clone` the project from our central GitHub repository down to your computer:

`git clone https://github.com/DukeAPO/dukeapo-client.git`

It should make a new folder called `dukeapo-client`. Type `ls` and see if it's there. If it is, `cd` into it with `cd dukeapo-client`.